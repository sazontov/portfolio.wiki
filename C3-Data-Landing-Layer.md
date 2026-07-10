<p align="right"><a href="C3-Слой-приземления-данных">РУС</a></p>

This page describes the C3-level architecture of the Data Landing Layer within the Enterprise Data, ML and AI Platform of MedIntegra, a fictional healthcare service integrator.

The Data Landing Layer receives raw tabular data from the Data Ingestion Layer, stores it while preserving the source semantics and the technical delivery context, and provides the data for loading into Raw Vault and for controlled extraction into the Data & AI Lab.

[![C3 — Data Landing Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Landing-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Landing-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Landing-C3.svg)

## Layer Purpose

Landing Tables form the first persisted tabular area of the platform. Data is stored here in a structure that remains as close as possible to the source contract: fields of source tables, CDC event contents, datasets received from APIs, and events produced by application services.

The layer is built on Apache Iceberg over MinIO/S3. Hive Metastore stores the table catalog, while Trino provides SQL and JDBC access. This separation preserves an open data format, decouples storage from compute, and gives multiple platform processes consistent access to the same tables.

Only technical preparation is performed in Landing: mapping source types to Apache Iceberg, adding descriptive fields, schema validation, deduplication of redelivered records, and placement of data into the target table. Business rules, integration of data from different sources, and construction of the enterprise historical model are performed in the Data Core Layer.

## Pipeline Overview

DB Batch Loader, orchestrated by Dagster, extracts data from databases using dlt and writes either full snapshots or increments to Landing Tables. API Loader uses the same approach to load datasets received from APIs.

For CDC, Debezium reads database transaction logs and publishes change events to Ingestion Topics in Kafka. Iceberg Sink consumes the events from Kafka and writes them to CDC tables in Apache Iceberg. The same mechanism delivers backend application events and flattened client telemetry events prepared by Snowplow Event Flattener into Landing.

Raw Vault Loader reads Landing Tables through Trino and loads Hubs, Links, Satellites, and References into Raw Vault. User ETL extracts permitted raw data through Trino JDBC and transfers it to Sandboxes and artifacts for engineering work in the Data & AI Lab.

The Metadata Layer registers tables, columns, data types, schemas, partitions, and technical properties of Landing Tables. The Logging and Monitoring Service receives logs, metrics, and component statuses, while credentials for access to MinIO/S3, Trino, and catalogs are issued by the Secrets Management System.

## Data Landing Table Organization

All Landing Tables use common naming and technical description rules. A table is identified by its source, source object, and data delivery mode:

```text
iceberg.landing_<source_system>.<source_schema>__<source_object>__<table_type>
```

For example:

```text
iceberg.landing_crm.public__customer__cdc
iceberg.landing_crm.public__customer__mirror
iceberg.landing_billing.public__invoice__snapshot
```

Source field names are normalized to `snake_case`, while their original spelling is retained in metadata. Technical descriptive fields use the `_` prefix, which separates them from source entity fields and prevents naming conflicts.

| Table type | Purpose | Write mode | Primary identifier |
|---|---|---|---|
| `__cdc` | Complete sequence of changes to the source table | Append | CDC event identifier |
| `__increment` | Row versions received through consecutive incremental extractions | Append | Source key, watermark, record hash |
| `__snapshot` | Complete state of the source table at a specified point in time | Append by snapshot | Snapshot identifier and source key |
| `__mirror` | Current state of the source table | `MERGE` by source key | Primary key or stable business key |
| `__service` | Datasets and events produced by source services | Append or `MERGE` according to the contract | Service record or event identifier |

### Common Field Set

Core fields contain the data of the source entity or event. Their names, meaning, and value precision are preserved relative to the source. Descriptive fields identify record origin, delivery method, contract version, and processing stages within the platform.

| Field | Type | Purpose |
|---|---|---|
| `<source_primary_key>` | Iceberg-compatible source type | Primary key or stable business key of the source record |
| `<source_columns>` | Iceberg-compatible source types | Core attributes of the source entity |
| `_record_source` | `string` | Stable identifier of the source system |
| `_source_database` | `string` | Name of the source database or logical dataset |
| `_source_schema` | `string` | Source schema or namespace |
| `_source_object` | `string` | Name of the table, endpoint, dataset, or event type |
| `_schema_version` | `string` | Version of the table schema, API contract, or event schema |
| `_ingestion_run_id` | `string` | Identifier of an ingestion run or continuous process |
| `_loaded_at` | `timestamp with time zone` | Time when the record was successfully committed to the Landing Table |
| `_record_hash` | `string` | Deterministic hash of the key and significant fields used to detect duplicates and changes |

Each Landing Table type extends this common set with its own descriptors.

### Debezium CDC Tables

A CDC table stores one event for every change to a source row. The complete Debezium envelope is retained in Landing: `before` contains the state before the operation, `after` contains the state after the operation, and `op` identifies the change type. A flattened current-state representation is built separately in a mirror table. This contract preserves the original operation sequence and the data required to interpret updates and deletions.

The architecture contains three related schemas for a single entity: the source database table schema, the CDC message schema in Schema Registry, and the Landing Table schema in Apache Iceberg. The Metadata Layer registers these objects separately and links their lineage from the source through the Kafka topic to the Landing Table.

| Group | Field | Type | Purpose |
|---|---|---|---|
| Core data | `key` | `struct` | Primary key of the source row from the Kafka message key |
| Core data | `before` | `struct` | Row values before the change; populated for updates and deletions when supported by the source |
| Core data | `after` | `struct` | Row values after a read, insert, or update |
| Operation | `_op` | `string` | Debezium operation type: `r` — snapshot read, `c` — insert, `u` — update, `d` — delete |
| Operation | `_snapshot_mode` | `string` | Indicator and mode used to obtain the record during a Debezium snapshot |
| Operation | `_is_tombstone` | `boolean` | Indicator of a technical Kafka tombstone message following a deletion |
| Source | `_record_source` | `string` | Source system identifier |
| Source | `_source_database` | `string` | Source database |
| Source | `_source_schema` | `string` | Source table schema |
| Source | `_source_object` | `string` | Source table name |
| Source | `_source_commit_at` | `timestamp with time zone` | Time of the change or transaction commit in the source |
| Source | `_source_position` | `map<string,string>` | Source log coordinates: LSN, SCN, binlog file/position, or equivalent |
| Source | `_transaction_id` | `string` | Source transaction identifier, when available |
| Delivery | `_captured_at` | `timestamp with time zone` | Time when the change was processed by the Debezium connector |
| Delivery | `_kafka_topic` | `string` | Kafka topic from which the event was received |
| Delivery | `_kafka_partition` | `integer` | Kafka partition |
| Delivery | `_kafka_offset` | `long` | Message offset within the partition |
| Delivery | `_schema_version` | `string` | Message schema identifier or version in Schema Registry |
| Landing | `_event_id` | `string` | Stable event identifier derived from the source, log position, and key |
| Landing | `_ingestion_run_id` | `string` | Identifier of the Iceberg Sink instance or ingestion cycle |
| Landing | `_loaded_at` | `timestamp with time zone` | Time when the event was committed to Apache Iceberg |
| Landing | `_record_hash` | `string` | Hash of the key, `before`, `after`, and operation type |

The `(_kafka_topic, _kafka_partition, _kafka_offset)` tuple defines the technical position of the message in Kafka. `_event_id` is used as an independent idempotency key for redelivery or repeated reads of an event range.

### Incremental Extraction Tables

An incremental table stores row versions received through consecutive DB Batch Loader or API Loader runs. The extraction boundary is defined by a watermark: a monotonically increasing identifier, modification timestamp, API cursor, or another field agreed in the ingestion contract.

| Group | Field | Type | Purpose |
|---|---|---|---|
| Core data | `<source_primary_key>` | Source type | Source record key |
| Core data | `<source_columns>` | Source types | Row values received in the current increment |
| Source | `_record_source` | `string` | Source system identifier |
| Source | `_source_schema` | `string` | Source object schema |
| Source | `_source_object` | `string` | Table, endpoint, or dataset |
| Extraction | `_watermark_column` | `string` | Field or cursor used to determine the increment |
| Extraction | `_watermark_from` | `string` | Lower boundary of the extraction range |
| Extraction | `_watermark_to` | `string` | Upper boundary of the extraction range |
| Extraction | `_source_updated_at` | `timestamp with time zone` | Record modification time in the source, when available |
| Extraction | `_extract_run_id` | `string` | dlt/Dagster run identifier |
| Extraction | `_batch_id` | `string` | Identifier of the written data batch |
| Extraction | `_extracted_at` | `timestamp with time zone` | Time when the record was retrieved from the source |
| Landing | `_schema_version` | `string` | Extraction schema version |
| Landing | `_loaded_at` | `timestamp with time zone` | Time when the record was committed to the Landing Table |
| Landing | `_record_hash` | `string` | Hash of the key and significant row fields |
| Deletion | `_is_deleted` | `boolean` | Deletion indicator received from the source or a separate deletion registry |

Ingestion jobs read watermark ranges with a controlled overlap. Duplicate rows are identified by the source key, watermark value, and `_record_hash`, allowing a failure after extraction to be recovered by rerunning the same range. Deletions are received through a source indicator, a separate deletion registry, or subsequent reconciliation against a full snapshot.

### Snapshot Tables

A snapshot table stores the complete state of a source object at a specific point in time. Each run adds a new logical snapshot, and rows from different snapshots are distinguished by `_snapshot_id`. This format is used for sources without reliable CDC or a watermark, for periodic reconciliation of dataset composition, and for restoring a baseline state before applying subsequent changes.

| Group | Field | Type | Purpose |
|---|---|---|---|
| Core data | `<source_primary_key>` | Source type | Row key within the snapshot |
| Core data | `<source_columns>` | Source types | Complete set of row values at the snapshot time |
| Source | `_record_source` | `string` | Source system identifier |
| Source | `_source_schema` | `string` | Source object schema |
| Source | `_source_object` | `string` | Name of the source table or dataset |
| Snapshot | `_snapshot_id` | `string` | Unique logical snapshot identifier |
| Snapshot | `_snapshot_at` | `timestamp with time zone` | Point in time represented by the source state |
| Snapshot | `_extract_run_id` | `string` | Extraction run identifier |
| Snapshot | `_extracted_at` | `timestamp with time zone` | Time when the row was read from the source |
| Landing | `_schema_version` | `string` | Source object schema version |
| Landing | `_loaded_at` | `timestamp with time zone` | Time when the row was committed to Apache Iceberg |
| Landing | `_record_hash` | `string` | Hash of the key and significant row fields |

Snapshot completeness is controlled through the ingestion manifest: expected and written row counts, time boundaries, completion status, and checksum. The snapshot becomes available to consumers after the entire ingestion is committed atomically.

### Mirror Tables

A mirror table contains one current row for each key of the source table. It is built from CDC events or from the latest version of an increment or snapshot. Inserts, updates, and deletions are applied through `MERGE` using the primary key or a stable business key.

| Group | Field | Type | Purpose |
|---|---|---|---|
| Core data | `<source_primary_key>` | Source type | Row key used in `MERGE` |
| Core data | `<source_columns>` | Source types | Latest applied state of the row |
| Source | `_record_source` | `string` | Source system identifier |
| Source | `_source_schema` | `string` | Source table schema |
| Source | `_source_object` | `string` | Source table name |
| State | `_last_op` | `string` | Last applied operation: insert, update, delete, snapshot |
| State | `_source_last_changed_at` | `timestamp with time zone` | Time of the most recent row change in the source |
| State | `_last_change_id` | `string` | `_event_id`, increment identifier, or snapshot identifier that produced the current state |
| State | `_is_deleted` | `boolean` | Indicator of logical deletion of the row in the source |
| Landing | `_schema_version` | `string` | Schema version of the current row |
| Landing | `_synced_at` | `timestamp with time zone` | Time when the latest change was applied to the mirror |
| Landing | `_record_hash` | `string` | Hash of the current row state |

The long-term change sequence is read from `__cdc`, `__increment`, and `__snapshot`. Apache Iceberg snapshots support technical time travel and rollback operations for the mirror table within the defined retention policy.

### Service-Generated Tables

Source services can deliver ready-made datasets to the platform through APIs or publish application and technical events to Kafka. The core fields of such tables are defined by a versioned service contract. Descriptors link the record to the producing service, request, event, and contract version.

| Group | Field | Type | Purpose |
|---|---|---|---|
| Core data | `<service_record_key>` | Contract type | Service entity or event identifier |
| Core data | `<contract_fields>` | Contract types | Dataset or event attributes |
| Core data | `_raw_payload` | `string` or `struct` | Original message body retained for tracing and reprocessing |
| Producer | `_producer_service` | `string` | Stable name of the producing service |
| Producer | `_dataset_name` | `string` | Name of the published dataset or event type |
| Producer | `_contract_version` | `string` | Version of the API, Avro, Protobuf, or JSON Schema contract |
| Producer | `_event_type` | `string` | Service event or operation type |
| Tracing | `_event_id` | `string` | Event identifier created by the producer or the platform |
| Tracing | `_request_id` | `string` | API request or batch invocation identifier |
| Tracing | `_correlation_id` | `string` | Identifier of an end-to-end business or technical operation |
| Time | `_produced_at` | `timestamp with time zone` | Time when the service produced the data |
| Time | `_received_at` | `timestamp with time zone` | Time when the data was received by API Loader or Ingestion Topics |
| Delivery | `_delivery_mode` | `string` | Delivery mode: API batch, event, snapshot, increment |
| Delivery | `_batch_id` | `string` | Batch identifier for batch delivery |
| Delivery | `_kafka_topic` | `string` | Kafka topic for event delivery |
| Delivery | `_kafka_partition` | `integer` | Kafka partition for event delivery |
| Delivery | `_kafka_offset` | `long` | Kafka offset for event delivery |
| Landing | `_ingestion_run_id` | `string` | Ingestion identifier or sink process instance identifier |
| Landing | `_loaded_at` | `timestamp with time zone` | Time when the record was committed to the Landing Table |
| Landing | `_record_hash` | `string` | Hash of the key and significant contract fields |

Service event tables are written in append mode. A batch service dataset uses a snapshot or increment contract. A service that publishes the current state of entities produces a mirror table through `MERGE` using the contract key.

### Ingestion Manifest

Row-level descriptors are complemented by the `landing_load_manifest` table, which contains one record for each run, batch, snapshot, or CDC range. The manifest is used to control completeness, reruns, row-count reconciliation, and lineage.

| Field | Type | Purpose |
|---|---|---|
| `_load_id` | `string` | Unified ingestion identifier |
| `_target_table` | `string` | Fully qualified Landing Table name |
| `_record_source` | `string` | Source system |
| `_source_object` | `string` | Source table, endpoint, or event type |
| `_load_mode` | `string` | CDC, increment, snapshot, mirror, or service |
| `_status` | `string` | Run status: started, committed, rejected, failed |
| `_started_at` | `timestamp with time zone` | Ingestion start time |
| `_committed_at` | `timestamp with time zone` | Time when the result was atomically committed |
| `_watermark_from` | `string` | Start boundary of the increment or CDC range |
| `_watermark_to` | `string` | End boundary of the increment or CDC range |
| `_snapshot_at` | `timestamp with time zone` | Logical snapshot time |
| `_received_rows` | `long` | Number of received records |
| `_written_rows` | `long` | Number of committed records |
| `_rejected_rows` | `long` | Number of rejected records |
| `_schema_version` | `string` | Version of the applied schema |
| `_checksum` | `string` | Checksum of the dataset or source manifest |
| `_error_reference` | `string` | Reference to the log or rejected-record dataset |

### Partitioning and Maintenance

CDC, event, and incremental tables use Apache Iceberg hidden partitioning by source event day or ingestion time. Snapshot tables are partitioned by `_snapshot_at` when their volume and frequency justify partitioning. Small mirror tables remain unpartitioned, while large mirrors use a bucket transform on the stable key.

Streaming writes create a large number of small data files, so Landing Tables undergo regular file compaction, delete-file rewriting, expiration of obsolete snapshots, and orphan-file cleanup. The retention period for physical Iceberg snapshots is configured separately from the retention period for logical history in `__cdc`, `__increment`, and `__snapshot`.

Apache Iceberg supports schema evolution without rewriting previously stored data. Compatible fields are added to the current table, while an incompatible change to semantics, key, or contract type is implemented as a new table version. The source version is recorded in `_schema_version`, and lineage between the old and new structures is retained in the Metadata Layer.

### Data Integrity Control

Before an ingestion is committed, the platform validates schema conformance, presence of the mandatory key, validity of technical timestamps, uniqueness of the event identifier, and consistency between row counts and the manifest. CDC processing additionally checks Kafka offset continuity within each partition; snapshot processing checks dataset completeness; mirror processing checks the order in which changes are applied based on source position or time.

Records that fail technical validation are stored in a separate rejection table with the original payload, rule code, schema version, ingestion identifier, and a reference to the processing log. After the contract or data is corrected, the records can be reprocessed without extracting them from the source again.

## Diagram Objects

| #  | Code   | Name                                | Type               | Description                                                                                                                                                                           | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | ------ | ----------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 3      | Enterprise Data, ML and AI Platform | Software System    | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2  | 3.1    | Metadata Layer                      | Container          | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata.                                       | DataHub                                                                                                                                                                                                                                                                                                                                             |
| 3  | 3.2    | Data Ingestion Layer                | Container          | Ingests data from source systems.                                                                                                                                                     | Python, dlt, Debezium, Kafka, Snowplow, Iglu, Vector                                                                                                                                                                                                                                                                                                |
| 4  | 3.2.1  | DB Batch Loader                     | Component          | Loads snapshot and incremental data from DB-DSS into Iceberg.                                                                                                                         | Dagster Runtime / K8s Jobs, Python, dlt                                                                                                                                                                                                                                                                                                             |
| 5  | 3.2.2  | API Loader                          | Component          | Loads batch data from external DSS directly into Iceberg.                                                                                                                             | Dagster Runtime / K8s Jobs, Python, dlt                                                                                                                                                                                                                                                                                                             |
| 6  | 3.2.9  | Iceberg Sink                        | Component          | Writes events from Kafka to Apache Iceberg tables.                                                                                                                                    | Java, Kafka Connect, Iceberg Sink Connector                                                                                                                                                                                                                                                                                                         |
| 7  | 3.2.10 | Ingestion Topics                    | Component          | Provides guaranteed data delivery.                                                                                                                                                    | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 8  | 3.3    | Data Landing Layer                  | Container          | Receives and stores raw tabular data.                                                                                                                                                 | MinIO/S3, Apache Iceberg, Trino, Hive Metastore                                                                                                                                                                                                                                                                                                     |
| 9  | 3.3.1  | Landing Tables                      | Component          | Store raw tabular data.                                                                                                                                                               | Apache Iceberg, Trino, S3/MinIO, Hive Metastore                                                                                                                                                                                                                                                                                                     |
| 10 | 3.4    | Data Core Layer                     | Container          | Loads raw data from Landing, builds and stores the historized core data model in Raw Vault and Business Vault structures.                                                             | Apache Iceberg, S3/MinIO, Hive Metastore, Trino, dbt, automate_dv, Data Vault 2.0                                                                                                                                                                                                                                                                   |
| 11 | 3.4.1  | Raw Vault Loader                    | Component          | Loads data from Landing Tables into Raw Vault.                                                                                                                                        | Dagster Runtime / k8s Jobs, dbt, automate_dv, dbt-trino                                                                                                                                                                                                                                                                                             |
| 12 | 3.4.2  | Raw Vault                           | Component          | Stores Hub, Link, Satellite, and Reference tables.                                                                                                                                    | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0                                                                                                                                                                                                                                                                                     |
| 13 | 3.10   | Data & AI Lab                       | Container          | Provides DE/ML/AI lifecycles.                                                                                                                                                         | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks                                                                                                                                                                                                                                                        |
| 14 | 3.10.1 | User ETL                            | Component          | Loads data from production layers into sandboxes.                                                                                                                                     | Apache NiFi                                                                                                                                                                                                                                                                                                                                         |
| 15 | 3.10.4 | Sandboxes and artifacts             | Component          | Stores development data and models.                                                                                                                                                   | MinIO/S3, Iceberg/Trino, ClickHouse, Neo4j, OpenSearch, MongoDB, Redis                                                                                                                                                                                                                                                                              |
| 16 | 3.11   | Orchestration Layer                 | Container          | Manages triggering, scheduling, monitoring, execution of data pipelines, dbt models, dlt pipelines, assets, jobs, sensors and orchestration code synchronization.                     | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python                                                                                                                                                                                                                                                                                                |
| 17 | 4      | Logging and Monitoring Service      | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                        | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 18 | 17     | Secrets Management System           | External System    | Manages secrets, certificates, and credentials.                                                                                                                                       | HashiCorp Vault                                                                                                                                                                                                                                                                                                                                     |

## Diagram Relationships

| #  | Relation codes | Source code | Source object                       | Target code | Target object                  | Description                                                                                       | Technology                                                  |
| -- | -------------- | ----------- | ----------------------------------- | ----------- | ------------------------------ | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1  | 5              | 3           | Enterprise Data, ML and AI Platform | 17          | Secrets Management System      | Retrieval of access secrets for platform services                                                 | Vault API / HTTPS                                           |
| 2  | 10, 67, 129    | 3           | Enterprise Data, ML and AI Platform | 4           | Logging and Monitoring Service | Sending platform logs; providing metrics and component status. retrieval components services logs | OpenSearch Bulk API / HTTPS, Prometheus scrape / HTTPS      |
| 3  | 14             | 3.1         | Metadata Layer                      | 3.3.1       | Landing Tables                 | Retrieval of metadata for tables, columns, data types, partitions, and technical properties       | Trino JDBC / HTTPS                                          |
| 4  | 20             | 3.2.1       | DB Batch Loader                     | 3.3.1       | Landing Tables                 | Writing snapshot and incremental tabular data                                                     | Iceberg API, S3 API / HTTPS                                 |
| 5  | 22             | 3.2.2       | API Loader                          | 3.3.1       | Landing Tables                 | Writing batch data from APIs                                                                      | Iceberg API, S3 API / HTTPS                                 |
| 6  | 32             | 3.2.9       | Iceberg Sink                        | 3.3.1       | Landing Tables                 | Writing CDC, backend, and flattened events                                                        | Iceberg API, S3 API / HTTPS                                 |
| 7  | 33             | 3.2.9       | Iceberg Sink                        | 3.2.10      | Ingestion Topics               | Receiving CDC events                                                                              | Kafka protocol / TLS                                        |
| 8  | 38             | 3.4.1       | Raw Vault Loader                    | 3.3.1       | Landing Tables                 | Retrieval of raw tabular data                                                                     | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 9  | 39             | 3.4.4       | Raw Vault Loader                    | 3.4.2       | Raw Vault                      | Loading data for Hubs, Links, Satellites, References                                              | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 10 | 84             | 3.10.1      | User ETL                            | 3.3.1       | Landing Tables                 | Extracts raw DSS data                                                                             | JDBC / HTTPS                                                |
| 11 | 87             | 3.10.1      | User ETL                            | 3.10.4      | Sandboxes and artifacts        | Uploading data                                                                                    | S3 API / HTTPS, JDBC                                        |

---

<p align="center"><a href="C3-Data-Ingestion-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Data-Core-Layer">Next →</a></p>