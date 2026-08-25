<p align="right"><a href="C3-Слой-загрузки-данных">РУС</a></p>

This page describes the C3-level architecture of the Data Ingestion Layer within the Data and AI Platform for the fictional healthcare service integrator MedIntegra.

The C3 diagram shows how the Data Ingestion Layer provides controlled data inflow from source systems into the platform's internal services and storage.

## Architectural Diagram

[![C3 — Data Ingestion Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Ingets-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Ingets-C3.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Ingets-C3.svg)

The data ingestion pipeline starts with retrieving data from source systems. Tabular data from databases is loaded through DB Batch Loader, and data from APIs is loaded through API Loader. These services perform batch and incremental loading and pass the result to data landing tables.

Transactional data changes are ingested through Debezium. The service reads changes from database logs and publishes CDC events to Kafka topics. Iceberg Sync then reads these events from Kafka and writes them to Iceberg tables in the Data Landing Layer.

Events from applications and application systems enter the platform through specialized ingestion services. Snowplow Collector receives client and device events, External Event Loader receives external events, and Vector Event Gateway receives backend events from internal applications. After ingestion, these events are published to Kafka topics and become available for further processing, enrichment and writing to target stores.

Client and device events come from web applications, mobile applications, SDKs and connected devices through Snowplow Collector. Such events include user sessions, page and screen views, UI actions, SDK events, telemetry and device metrics. Snowplow Collector publishes raw events to Kafka. Snowplow Enrichment Processor then reads them from Kafka, validates and enriches them using schemas from Iglu Schema Registry. After enrichment, Snowplow Event Flattener transforms enriched events into a flat JSON structure and publishes the result back to Kafka for further processing and writing to target stores.

Events published to Kafka are also used by the Data Marts Layer. ClickHouse reads events from Kafka and stores them in hot storage for real-time analytics. The event enrichment service receives events from Kafka, enriches them with data mart data and publishes a prepared stream for further delivery to external applications.

Files are ingested through File Uploader. The service receives files from file sources, stores them in object storage and publishes file upload events to Kafka. These events are used by downstream services for file processing, anonymization, consent withdrawal accounting and storing results in secure file storage.

All main ingestion flows use common platform services: 

- the external secrets management service provides credentials, tokens and certificates for access to sources and storage; 
- the orchestration layer starts and controls ingestion jobs; 
- the metadata layer receives information about topics, schemas, event producers and consumers; 
- the external logging and monitoring service collects logs, metrics and statuses of ingestion components.

## Diagram Objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 | Data Source Systems (DSS) Layer | Container | Delivers data to the data store. | External systems |
| 2 | 2.1 | Direct-load DB DSS | Container | Provides operational data for batch and incremental loading without Kafka. | MySQL, PostgreSQL, MongoDB |
| 3 | 2.2 | Direct-load API DSS | Container | Provides reporting and reference data for direct loading through APIs. | REST API, HTTPS |
| 4 | 2.3 | CDC DB DSS | Container | Provides data through CDC. | Postgres, MySQL, MongoDB |
| 5 | 2.4 | Client and device DSS | Container | Sends events, telemetry, health metrics. | Web app, Mobile app, SDK, device integrations |
| 6 | 2.5 | External event DSS | Container | Generates external events, logs, frequent updates. | Webhooks / Streaming API |
| 7 | 2.6 | Backend DSS | Container | Publishes internal application business events. | Backend applications, REST clients |
| 8 | 2.7 | File DSS | Container | Provides uploaded files. | File upload via HTTPS |
| 9 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 10 | 3.1 | Metadata Layer | Container | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata. | DataHub |
| 11 | 3.2 | Data Ingestion Layer | Container | Ingests data from source systems. | Python, dlt, Debezium, Kafka, Snowplow, Iglu, Vector |
| 12 | 3.2.1 | DB Batch Loader | Component | Loads snapshot and incremental data from DB-DSS into Iceberg. | Dagster Runtime / K8s Jobs, Python, dlt |
| 13 | 3.2.2 | API Loader | Component | Loads batch data from external DSS directly into Iceberg. | Dagster Runtime / K8s Jobs, Python, dlt |
| 14 | 3.2.3 | Debezium | Component | Reads changes from database transaction logs and publishes CDC events to Kafka. | Java, Kafka Connect, Debezium connectors |
| 15 | 3.2.4 | Snowplow Collector | Component | Receives HTTPS events from trackers and publishes raw events to Kafka. | Scala / JVM |
| 16 | 3.2.5 | External Event Loader | Component | Retrieves data from External Event DSS and publishes it to Kafka. | Dagster Runtime / K8s Jobs, Python, dlt, Kafka Producer |
| 17 | 3.2.6 | Vector Event Gateway | Component | Receives events from backend applications via REST/HTTP and sends them to Kafka. | L7 Proxy (Envoy), Vector, HTTP source, Kafka sink |
| 18 | 3.2.7 | File Uploader | Component | Receives files, stores them in object storage and publishes upload events. | Python, FastAPI,  S3 API Client, Kafka Producer |
| 19 | 3.2.8 | Schema registry | Component | Stores Kafka message schemas. | Kafka |
| 20 | 3.2.9 | Iceberg Sink | Component | Writes events from Kafka to Apache Iceberg tables. | Java, Kafka Connect, Iceberg Sink Connector |
| 21 | 3.2.10 | Ingestion Topics | Component | Provides guaranteed data delivery. | Kafka |
| 22 | 3.2.11 | Snowplow Enrichment Processor | Component | Reads raw events from Kafka, validates them, and enriches them using Iglu schemas. | Snowplow Enrich, Scala / JVM |
| 23 | 3.2.12 | Iglu Schema Registry | Component | Stores Snowplow event schemas for validation and enrichment. | Scala / JVM, HTTP API, JSON Schema |
| 24 | 3.2.13 | Snowplow Event Flattener | Component | Reads enriched events from Kafka and transforms them into flat JSON. | Scala / JVM, HTTP API, JSON Schema |
| 25 | 3.3 | Data Landing Layer | Container | Receives and stores raw tabular data. | MinIO/S3, Apache Iceberg, Trino, Hive Metastore |
| 26 | 3.3.1 | Landing Tables | Component | Stores raw tabular data. | Apache Iceberg, Trino, S3/MinIO, Hive Metastore |
| 27 | 3.5 | Data Marts Layer | Container | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 28 | 3.5.10 | Stream Enrichment Processor | Component | Enriches events with data mart attributes. | Apache Flink |
| 29 | 3.5.11 | Hot Storage | Component | Stores events from Kafka and hot data from Iceberg. | ClickHouse |
| 30 | 3.5.13 | File Anonymization Service | Component | Anonymizes file data and metadata, deletes files after consent withdrawal. | Python, MinIO/S3 API, LibreOffice headless, Presidio, OCR, PyMuPDF, OpenCV, pydicom/deid, Kafka |
| 31 | 3.5.17 | Secure File Store | Component | Stores original and anonymized files, metadata and processing tags. | MinIO/S3, bucket encryption |
| 32 | 3.11 | Orchestration Layer | Container | Orchestrates data pipelines, dbt/dlt jobs, assets, schedules, sensors, orchestration code synchronization. | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python |
| 33 | 4 | Logging and Monitoring Service | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 34 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |


## Diagram Relations

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2.4 | Client and device DSS | 3.2.4 | Snowplow Collector | Sending client events, device telemetry, sessions, page/screen views, user actions | HTTPS / Snowplow Tracker Protocol |
| 2 | 2 | 2.5 | External event DSS | 3.2.5 | External Event Loader | Sending events and streaming data: product analytics, call tracking, voice communication, support, CRM | REST API / HTTPS, Webhooks |
| 3 | 3 | 2.6 | Backend DSS | 3.2.6 | Vector Event Gateway | Publishing internal business events of aplications | HTTP POST / HTTPS, JSON |
| 4 | 4 | 2.7 | File DSS | 3.2.7 | File Uploader | Sending files | HTTPS, mTLS |
| 5 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Retrieval of access secrets for platform services | Vault API / HTTPS |
| 6 | 15 | 3.1 | Metadata Layer | 3.2 | Data Ingestion Layer | Retrieval of metadata for topics, subjects, schema versions, message schemas, producers, and consumers | Kafka Admin API, Schema Registry REST API / HTTPS |
| 7 | 19 | 3.2.1 | DB Batch Loader | 2.1 | Direct-load DB DSS | Retrieval of snapshot and incremental tabular data | JDBC / HTTPS |
| 8 | 20 | 3.2.1 | DB Batch Loader | 3.3.1 | Landing Tables | Writing snapshot and incremental tabular data | Iceberg API, S3 API / HTTPS |
| 9 | 21 | 3.2.2 | API Loader | 2.2 | Direct-load API DSS | Retrieval of batch data from ads, app stores,  issue tracking, HR, spreadsheets | REST API / HTTPS |
| 10 | 22 | 3.2.2 | API Loader | 3.3.1 | Landing Tables | Writing batch data from APIs | Iceberg API, S3 API / HTTPS |
| 11 | 23 | 3.2.3 | Debezium | 2.3 | CDC DB DSS | Ingestion of CDC events from transaction logs | JDBC / MongoDB Wire Protocol |
| 12 | 24 | 3.2.3 | Debezium | 3.2.8 | Schema registry | Registration and retrieval of CDC event schemas | Schema Registry REST API / HTTPS |
| 13 | 25 | 3.2.3 | Debezium | 3.2.10 | Ingestion Topics | Publishing CDC events | Kafka protocol / mTLS |
| 14 | 26 | 3.2.4 | Snowplow Collector | 3.2.10 | Ingestion Topics | Publishing Snowplow raw events | Kafka protocol / mTLS |
| 15 | 27 | 3.2.5 | External Event Loader | 3.2.10 | Ingestion Topics | Publishing external service events | Kafka protocol / mTLS |
| 16 | 28 | 3.2.6 | Vector Event Gateway | 3.2.10 | Ingestion Topics | Publishing backend events | Kafka protocol / mTLS |
| 17 | 29 | 3.2.7 | File Uploader | 3.2.10 | Ingestion Topics | Publishes file upload events | Kafka protocol / mTLS |
| 18 | 30 | 3.2.7 | File Uploader | 3.5.17 | Secure File Store | Uploading files | S3 API / HTTPS |
| 19 | 31 | 3.2.9 | Iceberg Sink | 3.2.8 | Schema registry | Retrieval of Kafka message schemas | Schema Registry REST API / HTTPS |
| 20 | 32 | 3.2.9 | Iceberg Sink | 3.3.1 | Landing Tables | Writing CDC, backend, and flattened events | Iceberg API, S3 API / HTTPS |
| 21 | 33 | 3.2.9 | Iceberg Sink | 3.2.10 | Ingestion Topics | Receiving CDC events | Kafka protocol / mTLS |
| 22 | 34 | 3.2.11 | Snowplow Enrichment Processor | 3.2.10 | Ingestion Topics | Receiving and enriching Snowplow raw events | Kafka protocol / mTLS |
| 23 | 35 | 3.2.11 | Snowplow Enrichment Processor | 3.2.12 | Iglu Schema Registry | Retrieval of Snowplow schemas for validation and enrichment | HTTP API / HTTPS |
| 24 | 36 | 3.2.13 | Snowplow Event Flattener | 3.2.12 | Iglu Schema Registry | Retrieval of Snowplow schemas for flattening | HTTP API / HTTPS |
| 25 | 37 | 3.2.13 | Snowplow Event Flattener | 3.2.10 | Ingestion Topics | Receiving enriched Snowplow events and publishing flattening events | Kafka protocol / mTLS |
| 26 | 53 | 3.5.10 | Stream Enrichment Processor | 3.2.10 | Ingestion Topics | Reads source events | Kafka protocol / mTLS |
| 27 | 56 | 3.5.11 | Hot Storage | 3.2.10 | Ingestion Topics | Receiving business application events, external system events, behavioral and medical telemetry  | Kafka protocol / mTLS |
| 28 | 63 | 3.5.13 | File Anonymization Service | 3.2.10 | Ingestion Topics | Receiving consent withdrawal and file upload events | Kafka protocol / mTLS |
| 29 | 64 | 3.5.13 | File Anonymization Service | 3.5.17 | Secure File Store | Reads original files, writes  anonymized versions, updates metadata/tags, deletes files after consent withdrawal | S3 API / HTTPS |
| 30 | 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Sending platform logs, metrics and component status | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 31 | 107 | 3.11 | Orchestration Layer | 3.2.2 | API Loader | Triggers API data loading job and retrieves job execution status | Kubernetes API / HTTPS |
| 32 | 108 | 3.11 | Orchestration Layer | 3.2.1 | DB Batch Loader | Triggers batch, snapshot, and incremental data loading jobs and retrieves job execution status | Kubernetes API / HTTPS |


---

<p align="center"><a href="C3-Metadata-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Data-Landing-Layer">Next →</a></p>
