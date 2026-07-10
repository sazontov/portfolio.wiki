<p align="right"><a href="C3-Слой-ядра">РУС</a></p>

This page describes the C3-level architecture of the Data Core Layer within the Enterprise Data, ML and AI Platform of MedIntegra, a fictional healthcare services integrator.

The Data Core Layer loads raw data from Landing Tables, builds a stable enterprise historical model in Raw Vault, and applies business rules in Business Vault. The core provides a common foundation for data marts, analytics, engineering work, machine learning, and AI-based solutions.

[![C3 — Data Core Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Core-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Core-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Core-C3.svg)

## Purpose of the Data Core Layer

Platform sources use different identifiers, structures, relationship models, update cycles, and history retention rules. The Data Core Layer transforms these heterogeneous deliveries into a unified integrated model in which business entities, relationships between them, their attributes, and changes are represented by standard structures.

The core preserves the detailed history of received facts, the origin of each record, and the time when it appeared on the platform. The model separates a technically accurate representation of source data from its business interpretation:

- **Raw Vault** stores business keys, relationships, descriptive attributes, and their history in a form close to the sources;
- **Business Vault** applies interpretation rules, calculates derived relationships and attributes, and builds statuses, temporal views, and query-acceleration structures.

This organization creates a stable integration point between data ingestion and consumption. A source change is localized within its ingestion contract, a business-rule change triggers recalculation of the corresponding Business Vault objects, and data marts use consistent history and reusable calculation results.

Physically, Raw Vault and Business Vault are implemented as Apache Iceberg Tables over MinIO/S3. Hive Metastore stores the table catalog, Trino executes SQL transformations, dbt manages models and their dependencies, AutomateDV generates standardized SQL for Data Vault 2.0 structures, and Dagster orchestrates ingestion execution.

## Data Vault 2.0 Methodology

Data Vault 2.0 is a methodology for building a scalable enterprise historical data core. It covers architecture, modeling, ingestion, and development practices. The model uses a small set of standard structures and separates data by role:

- **Hub** records the unique business keys of an entity;
- **Link** records persistent relationships between business entities;
- **Satellite** stores descriptive attributes and the history of their changes;
- specialized types of Links and Satellites represent transactions, relationship validity periods, simultaneously active values, and the technical sequence of ingestion;
- **PIT**, **Bridge**, and derived Business Vault objects accelerate temporal and multi-relationship queries, centralize business rules, and prepare data for data marts.

The integration foundation is the business key: an identifier with a stable meaning in a business process, such as a patient, contract, order, physician, clinic, or another object number. A hash key is calculated from it as a deterministic surrogate key of a consistent format. The same normalized business key produces the same hash key regardless of the source and ingestion time.

Changes in descriptive attributes are detected through `HASHDIFF`, a hash of the significant Satellite fields. A new version is inserted when `HASHDIFF` changes, replacing comparison of a large set of attributes with comparison of a single technical value.

Raw Vault primarily uses append-only ingestion. Previously stored source facts remain available for audit and reinterpretation. Business Vault creates new result versions when data or rules change, preserving links to Raw Vault objects and the version of the applied logic.

## Benefits of Data Vault 2.0

Separating business keys, relationships, and descriptive attributes reduces the impact of structural source changes. A new source, attribute, or relationship is added through a separate Hub, Link, or Satellite without rebuilding the entire core model.

Standard hash keys allow independent ingestion processes to calculate keys in advance. Hubs, Links, and Satellites are loaded in parallel, and their correspondence is determined by deterministic keys. This approach works well with distributed SQL execution through Trino and parallel execution of dbt models.

The `LOAD_DATETIME` and `RECORD_SOURCE` fields provide technical traceability: each record indicates when it appeared in the core and which source supplied it. `EFFECTIVE_FROM` complements technical time with business time, allowing the model to answer two different questions: which data was known to the platform at a given moment, and which state was effective in the actual business process.

Raw Vault preserves source history, while Business Vault concentrates changeable business logic. A new rule version can be calculated from already accumulated data without returning to the sources. Data marts receive consistent derived metrics and relationships, while auditability preserves the path from the result to the source Landing record and source system.

## Core-Building Technologies

### Dagster

Dagster manages Raw Vault Loader and Business Vault Loader as sets of related assets: software-defined data objects. The orchestrator determines execution order and parallelism, passes partition and time-range parameters, launches K8s Jobs, retrieves their statuses through the Kubernetes API, performs reruns, and records execution lineage.

For Raw Vault, Dagster waits until the corresponding Landing ingestion has been committed, then launches staging models and independent groups of Hubs, Links, and Satellites. For Business Vault, it waits until the required Raw Vault objects are ready, then launches the calculation of As of Date, PIT, Bridge, derived Links, calculated Satellites, status Satellites, and ClickHouse Export Tables.

### dbt and dbt-trino

dbt stores SQL models, YAML metadata, tests, and the dependency graph. The `source()` and `ref()` references connect Landing Tables, staging models, Raw Vault, Business Vault, and export tables. dbt compiles Jinja templates, builds the DAG, executes models with `incremental` materialization, runs key and integrity checks, and generates technical documentation and lineage.

The dbt-trino adapter sends compiled SQL to Trino. Trino reads Landing Tables and core tables through Hive Metastore, executes transformations, and commits the result to Apache Iceberg over MinIO/S3.

### AutomateDV

AutomateDV is a dbt macro package that generates Data Vault 2.0 ingestion SQL from model metadata. For each structure, the developer specifies the source, keys, payload, technical time fields, and record source. The macro transforms these parameters into standardized incremental ingestion SQL, and dbt executes it according to dependencies.

The main advantage of AutomateDV is replacing a large volume of repetitive SQL with a common set of tested templates. The package centralizes:

- normalization and calculation of hash keys and `HASHDIFF`;
- deduplication of records within an ingestion batch;
- detection of new Hubs and Links by hash key;
- detection of new Satellite versions by `HASHDIFF`;
- processing of multiple sources for the same entity;
- `incremental` materializations and standard ingestion rules;
- a common contract for `LOAD_DATETIME`, `EFFECTIVE_FROM`, and `RECORD_SOURCE`;
- generation of SQL, dependencies, lineage, and documentation through dbt.

Common macros reduce manual differences between models. A fix to hashing, deduplication, or incremental-ingestion logic in an adaptation macro applies to all objects that use it. The model becomes metadata-driven: the entity composition and field mappings are read from YAML, while the repeatable technical implementation is generated automatically.

AutomateDV accelerates onboarding of new sources and development of new core objects. The engineer describes business keys, relationships, and attribute groups, then focuses on model and data correctness. Ingestion code retains a consistent structure, passes shared dbt tests, and runs in parallel within the generated DAG.

### AutomateDV Compatibility with Trino

The official AutomateDV matrix lists Snowflake, Google BigQuery, Microsoft SQL Server, Databricks, and PostgreSQL; Trino support is implemented in the platform through a project-specific compatibility layer for dbt-trino. It adapts the SQL dialect, hash-key types, `incremental` materializations, and write operations for Apache Iceberg. Versions of dbt, dbt-trino, and AutomateDV are pinned together, and generated SQL is verified by regression tests on Trino.

The AutomateDV `pit()` and `bridge()` macros are marked as deprecated in the current documentation starting with version 0.11.0. In the platform, PIT and Bridge are implemented as project-specific dbt models and materializations using the same AutomateDV metadata contracts. This preserves a unified approach to describing Data Vault while providing a controlled implementation for Trino and Apache Iceberg.

## General Data Vault Ingestion Pipeline

Raw Vault Loader reads committed Landing Tables through Trino. Within the loader, dbt staging models align field names and types with the core contract, identify business keys, generate technical fields, and calculate hash keys and `HASHDIFF`. These staging models are materialized as dbt `view` or `ephemeral` models within Raw Vault Loader.

AutomateDV generates incremental ingestion SQL for Hubs, Links, Transactional Links, Satellites, Effectivity Satellites, Multi-Active Satellites, Extended Tracking Satellites, and Reference Tables. dbt builds dependencies and sends SQL to Trino, while Trino writes the result to Raw Vault Iceberg Tables.

After Raw Vault is successfully committed, Dagster launches Business Vault Loader. dbt models read Hubs, Links, Satellites, and References, apply versioned business rules, build As of Date, PIT, Bridge, derived Links, calculated Satellites, status Satellites, and ClickHouse Export Tables, and then write them to Business Vault.

Each run is associated with a Landing partition or data range, Dagster run identifier, dbt project version, rule version, and target-table Iceberg snapshot. This association supports reruns, result reconciliation, and lineage reconstruction from Business Vault to Raw Vault and Landing.

## Preparing Data from Landing Tables

Raw Vault Loader creates a separate staging model for each input contract. It expands the source structure, selects the row version, converts types, and generates Data Vault fields. The preparation mode depends on the Landing Table type.

| Landing Table type | Preparation for Raw Vault |
|---|---|
| Debezium CDC table | `after` is used for reads, inserts, and updates, while `before` and the delete operation are used to build deletion history or status; `_source_commit_at` is converted to `EFFECTIVE_FROM`, `_loaded_at` to `LOAD_DATETIME`, and `_record_source` to `RECORD_SOURCE` |
| Incremental extraction table | The business key and payload are read from source fields; `_source_updated_at` is used as `EFFECTIVE_FROM`, `_loaded_at` as `LOAD_DATETIME`; repeated ranges are eliminated using the key, watermark, and record hash |
| Snapshot table | The complete row set is used for initial ingestion and periodic reconciliation; `_snapshot_at` defines the business time of the snapshot, while a Satellite change is detected by comparing `HASHDIFF` with the previous version |
| Mirror table | The current state is used for initial ingestion, recovery, and reconciliation of the key set; subsequent change history is received from CDC, increments, or consecutive snapshots |
| Service-generated table | The key and payload are defined by the service contract version; `_produced_at` is converted to `EFFECTIVE_FROM`, `_loaded_at` to `LOAD_DATETIME`, while `_producer_service` and `_contract_version` are included in `RECORD_SOURCE` and lineage |

The staging model establishes a common order for composite-key components, applies centralized normalization, and calculates hash keys and `HASHDIFF`. The source ingestion identifier, Kafka topic/partition/offset, snapshot identifier, and other Landing descriptors are passed as additional technical fields or retained in run lineage.

## Common Data Vault Attributes

| Attribute | AutomateDV parameter | Purpose |
|---|---|---|
| Business Key / Natural Key | `src_nk` | Stable identifier of a business entity stored in a Hub |
| Primary Key / Hash Key | `src_pk` | Deterministic surrogate key of a Hub, Link, or parent Satellite object |
| Foreign Hash Key | `src_fk` | Hash key of a related Hub stored in a Link |
| Hashdiff | `src_hashdiff` | Hash of the key and payload used to detect a new Satellite version |
| Payload | `src_payload` | Descriptive or transactional attributes of the record |
| Extra Columns | `src_extra_columns` | Additional technical or project-specific fields passed to the target table |
| Effective From | `src_eff` | Time when the record became effective in the business process |
| Load Date/Timestamp | `src_ldts` | Time when the record first arrived in the corresponding platform area |
| Record Source | `src_source` | Stable identifier of the system, table, API, or business rule that produced the record |
| Source Model | `source_model` | dbt staging model or Raw Vault object from which the target structure is built |

`LOAD_DATETIME` represents technical ingestion time, while `EFFECTIVE_FROM` represents the business time of an event or state. Storing both fields supports bitemporal analysis and correct handling of late-arriving data.

In AutomateDV, `EFFECTIVE_FROM` is an optional additional attribute useful for subsequent business-time processing. `src_extra_columns` is also specified when needed and carries project-specific technical fields that are absent from the base structure template into the target table.

## Hash Keys and HASHDIFF

AutomateDV calculates hash keys in staging models. Values are cast to strings, trimmed, normalized by case, empty strings are converted to `NULL`, composite-key components are concatenated with a common delimiter, and the result is then hashed. The algorithm, component order, delimiter, and `NULL` marker are defined centrally for the entire project.

A Hub hash key is calculated from the business key. A Link hash key is calculated from the ordered set of business keys of participating Hubs. `HASHDIFF` is calculated from the business key and Satellite payload; it serves as the technical fingerprint of an attribute version.

AutomateDV supports MD5, SHA-1, and SHA-256. The selected algorithm remains consistent across all models because changing it changes the keys and requires a controlled migration. Hash keys solve identification and ingestion-optimization tasks, while protection of sensitive data is handled by separate security controls.

When sensitive values are included in the hashed field set, a persistent salt is used. It is stored in the Secrets Management System and passed to dbt at runtime. The salt is separated from data and model configuration, while using the same value across all runs preserves key determinism.

## Raw Vault Structures

Raw Vault preserves a technically accurate and historized model of received data. All primary structures are loaded incrementally. Hubs and Links receive new unique keys, Satellites receive new attribute versions, and specialized Satellites receive changes in relationship composition or validity periods.

### Hub

A Hub contains the unique list of business keys for one business entity. A single Hub combines keys with the same business meaning received from one or more sources.

| Attribute | Role |
|---|---|
| `<ENTITY>_HK` / `src_pk` | Hub primary key; hash key calculated from the business key |
| `<BUSINESS_KEY>` / `src_nk` | Natural key / business key in its source value |
| `src_extra_columns` | Additional project-specific fields when required |
| `LOAD_DATETIME` / `src_ldts` | Time when the business key first appeared in Raw Vault |
| `RECORD_SOURCE` / `src_source` | Source that first supplied the key |

**Ingestion.** The staging model reads the business key from the Landing Table, normalizes it, and calculates `<ENTITY>_HK`. The `automate_dv.hub()` macro combines aligned sources, removes duplicates within the batch, and compares hash keys with the Hub. Trino adds only keys that were not previously present. Dagster runs different Hubs in parallel and records the result of each dbt model.

### Link

A Link stores unique relationships between two or more business entities. A relationship is represented by a set of hash keys for the corresponding Hubs.

| Attribute | Role |
|---|---|
| `<RELATION>_HK` / `src_pk` | Link primary key; hash key of the ordered set of participating business keys |
| `<ENTITY_1>_HK`, `<ENTITY_2>_HK`, ... / `src_fk` | Foreign hash keys of related Hubs |
| `src_extra_columns` | Additional project-specific relationship attributes |
| `LOAD_DATETIME` / `src_ldts` | Time when the relationship first appeared in Raw Vault |
| `RECORD_SOURCE` / `src_source` | Relationship source |

**Ingestion.** The staging model calculates the hash keys of participating Hubs and `<RELATION>_HK` using a consistent component order. The `automate_dv.link()` macro combines data from multiple Landing sources, deduplicates relationships, and adds missing Link hash keys. Deterministic keys allow the Link to be loaded in parallel with its parent Hubs; dbt tests verify the presence of the corresponding Hub keys after ingestion.

### Transactional Link

A Transactional Link stores a separate record for each transaction or event between entities: an encounter, order, payment, message, or another fact with its own grain. Unlike a standard Link, it represents every event rather than only the unique fact that a relationship exists.

| Attribute | Role |
|---|---|
| `<TRANSACTION>_HK` / `src_pk` | Primary hash key of the transaction or event |
| `<ENTITY>_HK`, ... / `src_fk` | Foreign hash keys of related Hubs |
| `<TRANSACTION_ATTRIBUTES>` / `src_payload` | Optional payload: number, amount, type, and other transaction attributes |
| `src_extra_columns` | Additional project-specific fields |
| `EFFECTIVE_FROM` / `src_eff` | Business time when the transaction occurred |
| `LOAD_DATETIME` / `src_ldts` | Time when the transaction arrived in Raw Vault |
| `RECORD_SOURCE` / `src_source` | Transaction source |

**Ingestion.** Raw Vault Loader receives event, CDC, or incremental records from Landing, determines the transaction grain, and calculates the event hash key together with the participant hash keys. The `automate_dv.t_link()` macro generates incremental-ingestion SQL and adds new transactions by `src_pk`. When the payload is large, descriptive fields are moved to one or more Satellites linked to the Transactional Link.

### Satellite

A Satellite stores descriptive attributes of a Hub or Link and the sequence of their changes. Attribute groups with different sources, meaning, sensitivity, or rates of change are placed in separate Satellites.

| Attribute | Role |
|---|---|
| `<PARENT>_HK` / `src_pk` | Hash key of the parent Hub or Link |
| `LOAD_DATETIME` / `src_ldts` | Part of the logical primary key; version ingestion time |
| `HASHDIFF` / `src_hashdiff` | Hash of the business key and payload that identifies a version change |
| `<DESCRIPTIVE_ATTRIBUTES>` / `src_payload` | Descriptive fields of the entity or relationship |
| `src_extra_columns` | Additional project-specific fields |
| `EFFECTIVE_FROM` / `src_eff` | Optional business time when the version became effective |
| `RECORD_SOURCE` / `src_source` | Source of the attribute version |

The logical Satellite primary key consists of the parent hash key and `LOAD_DATETIME`. `HASHDIFF` is used to compare payloads, not as the primary key.

**Ingestion.** The staging model receives the parent key values, payload, source time, and ingestion descriptors from Landing, then calculates the parent hash key and `HASHDIFF`. The `automate_dv.sat()` macro orders records for the same key within the batch, removes consecutive duplicate `HASHDIFF` values, and compares the first batch version with the latest version in the Satellite. Trino adds each actual attribute change. The `src_eff` parameter helps correctly order multiple changes for the same key and late-arriving records.

### Effectivity Satellite

An Effectivity Satellite is linked to a Link and stores the relationship validity period. It distinguishes the driving key, the stable side of the relationship, from the secondary key, the side that can change.

| Attribute | Role |
|---|---|
| `<LINK>_HK` / `src_pk` | Hash key of the parent Link |
| `<DRIVING_ENTITY>_HK` / `src_dfk` | Driving foreign key retained when the other side of the relationship changes |
| `<SECONDARY_ENTITY>_HK` / `src_sfk` | Secondary foreign key whose value changes |
| `START_DATE` / `src_start_date` | Start of the relationship validity period |
| `END_DATE` / `src_end_date` | End of the relationship validity period; an open period receives the maximum date |
| `src_extra_columns` | Additional project-specific fields |
| `EFFECTIVE_FROM` / `src_eff` | Business time when the relationship change was recorded |
| `LOAD_DATETIME` / `src_ldts` | Time when the period version was loaded |
| `RECORD_SOURCE` / `src_source` | Source of the relationship change |

**Ingestion.** The staging model reads the relationship sequence from Landing and calculates the Link HK, driving Hub HK, and secondary Hub HK. The `automate_dv.eff_sat()` macro identifies new combinations, opens a new period, and, when auto end-dating is enabled, creates a record that closes the previous relationship. Dagster runs the Effectivity Satellite after the corresponding Link is ready and controls tests ensuring that only one relationship remains open for a given driving key.

### Multi-Active Satellite

A Multi-Active Satellite stores multiple values of one attribute set that are simultaneously active for a single Hub or Link, such as multiple phone numbers, addresses, roles, or communication channels.

| Attribute | Role |
|---|---|
| `<PARENT>_HK` / `src_pk` | Hash key of the parent Hub or Link |
| `<CHILD_DEPENDENT_KEY>`, ... / `src_cdk` | One or more child dependent keys distinguishing simultaneously active records |
| `LOAD_DATETIME` / `src_ldts` | Part of the logical primary key for the set version |
| `HASHDIFF` / `src_hashdiff` | Hash of the parent key, child dependent keys, and payload |
| `<DESCRIPTIVE_ATTRIBUTES>` / `src_payload` | Descriptive attributes of the simultaneously active record |
| `src_extra_columns` | Additional project-specific fields |
| `EFFECTIVE_FROM` / `src_eff` | Business time when the version became effective |
| `RECORD_SOURCE` / `src_source` | Source of the value set |

Logical uniqueness is defined by the combination of the parent hash key, child dependent keys, and `LOAD_DATETIME`.

**Ingestion.** The staging model identifies the complete set of simultaneously active records for the parent key, determines child dependent keys, and calculates `HASHDIFF`. The `automate_dv.ma_sat()` macro compares the composition and values of the set with the latest loaded version and writes the changed elements. Dagster groups ingestion by an atomic Landing batch so that one point in time represents a consistent set of active values.

### Extended Tracking Satellite

An Extended Tracking Satellite, or XTS, stores a technical log of versions sent to one or more Satellites. It is used for late and out-of-order records, reconstruction of ingestion sequence, CDC auditing, and history reconstruction.

| Attribute | Role |
|---|---|
| `<PARENT>_HK` / `src_pk` | Hash key of the parent Hub or Link |
| `SATELLITE_NAME` / `src_satellite.sat_name` | Name of the Satellite for which the version was registered |
| `HASHDIFF` / `src_satellite.hashdiff` | Hashdiff of the corresponding Satellite version |
| `src_extra_columns` | Additional tracing fields |
| `LOAD_DATETIME` / `src_ldts` | Version ingestion time |
| `RECORD_SOURCE` / `src_source` | Version source |

The combination of parent hash key, Satellite name, `HASHDIFF`, and `LOAD_DATETIME` identifies the registered version.

**Ingestion.** Staging models pass to XTS the same parent hash keys, hashdiffs, timestamps, and sources used when loading Satellites. The `automate_dv.xts()` macro combines streams from multiple Satellites and adds previously absent combinations. Dagster associates XTS with the same source Landing partitions, supporting sequence reconstruction and mapping of a record to a specific run.

### Reference Table

A Reference Table stores shared codes and classifications that describe context rather than an independent business entity: countries, categories, types, statuses, calendar values, and other reference datasets.

| Attribute | Role |
|---|---|
| `<REFERENCE_CODE>` / `src_pk` | Primary natural key of the reference record; in an AutomateDV Reference Table it is stored as an unhashed code |
| `<REFERENCE_ATTRIBUTES>` / `src_extra_columns` | Name, description, language, URL, order, and other attributes |
| `LOAD_DATETIME` / `src_ldts` | Optional ingestion time |
| `RECORD_SOURCE` / `src_source` | Optional source of reference data |

AutomateDV distinguishes between non-historised and historised Reference Tables. The historised version consists of a base Reference Table and an associated Satellite containing `HASHDIFF`, payload, `LOAD_DATETIME`, `EFFECTIVE_FROM`, and `RECORD_SOURCE`.

**Ingestion.** The `automate_dv.ref_table()` macro reads the code and attributes from Landing, deduplicates records by natural key, and materializes the reference table. For a changing reference dataset, Dagster launches a standard Satellite after the base table, and `automate_dv.sat()` writes new versions of descriptive attributes.

## Technical System Records

AutomateDV supports ghost records for Satellites. Such a system record uses a zero hash key and `HASHDIFF`, an empty payload, fixed initial dates, and a special `RECORD_SOURCE`. It provides PIT models with a coordinate for an equi-join when a Hub key already exists but a specific Satellite does not yet contain a version.

The use of ghost records is controlled through centralized configuration. A system source distinguishes them from real supplier data, while dbt tests exclude them from business metrics.

## Business Vault Structures

Business Vault is built from Raw Vault and stores the results of versioned rules. The source of each derived record specifies the rule identifier and version, while dbt dependencies link the result to source Hubs, Links, Satellites, and References.

AutomateDV documentation defines separate metadata contracts for As of Date, PIT, and Bridge. Derived Links use the Link structure and hashing rules, calculated Satellites and status Satellites use the Satellite structure, and ClickHouse Export Tables are created as standard dbt models. The project macro layer adds rule-version fields to these structures and adapts them for Trino and Apache Iceberg.

### As of Date Table

An As of Date Table defines the sequence of time points for which PIT and Bridge are built. The table contains one `AS_OF_DATE` attribute of type date or timestamp. Granularity is defined by the `datepart` parameter, and boundaries by `start_date` and `end_date`.

**Ingestion.** Business Vault Loader creates or updates the date range through `dbt_utils.date_spine`. Dagster passes the reporting period and required granularity, dbt materializes the table, and dependent PIT and Bridge models are then launched.

### Point-In-Time Table

PIT is a query-support structure that precomputes the current version of each Satellite for a given Hub and each date from the As of Date Table.

| Attribute | Role |
|---|---|
| `<HUB>_HK` / `src_pk` | Hash key of the parent Hub |
| `AS_OF_DATE` | Point in time for which Satellite versions are selected |
| `<SATELLITE>_HK` | Hash key of the corresponding Satellite record, usually equal to the Hub HK |
| `<SATELLITE>_LDTS` | `LOAD_DATETIME` of the Satellite version current at `AS_OF_DATE` |
| `<HUB>_LDTS` / `src_ldts` | Parent Hub ingestion time used in incremental calculation |

The logical PIT primary key consists of the Hub HK and `AS_OF_DATE`. For each connected Satellite, PIT stores a pair of hash-key and `LOAD_DATETIME` coordinates, allowing subsequent queries to join tables by key equality instead of repeatedly searching for the latest version over a time range.

**Ingestion.** The dbt model reads the Hub, its Satellites, the As of Date Table, and the maximum processed `LOAD_DATETIME` values of staging sources. For each Hub HK and `AS_OF_DATE` pair, it determines the latest available version of each Satellite. Dagster launches PIT after the corresponding Satellites and As of Date have been updated. Trino uses a project-specific model with `incremental` materialization that follows the AutomateDV metadata contract.

### Bridge Table

Bridge is a query-support structure that pre-expands a path from a Hub through one or more Links and their Effectivity Satellites. It represents the valid relationship set for each date from the As of Date Table.

| Attribute | Role |
|---|---|
| `<START_HUB>_HK` / `src_pk` | Hash key of the starting Hub |
| `AS_OF_DATE` | Point in time for which the relationship set is determined |
| `<LINK>_HK` | Hash key of each Link along the Bridge path |
| `<RELATED_HUB>_HK` | Hash keys of related Hubs defining the result grain |
| `<LINK>_LOAD_DATETIME` | Ingestion time of the corresponding Link |
| `<EFFECTIVITY_END_DATE>` | Relationship end date from the Effectivity Satellite |
| `<EFFECTIVITY_LOAD_DATETIME>` | Version time of the Effectivity Satellite |

Bridge logical uniqueness is defined by the starting Hub HK, `AS_OF_DATE`, and the grain of the relationship path.

**Ingestion.** The dbt model receives the starting Hub, the `bridge_walk` description, participating Links, their foreign keys, Effectivity Satellites, and the As of Date Table. For each time point, it selects valid relationships and stores the hash keys and temporal coordinates of the path. Dagster launches Bridge after Hubs, Links, Effectivity Satellites, and As of Date. Trino uses a project-specific `bridge_incremental` model that conforms to the AutomateDV metadata contract.

### Derived Link

A Derived Link stores a relationship derived by a business rule from existing Hubs, Links, Satellites, and References. Its physical structure follows a Link, while its provenance identifies the calculation rule.

| Attribute | Role |
|---|---|
| `<DERIVED_RELATION>_HK` | Primary hash key of the derived relationship |
| `<ENTITY>_HK`, ... | Foreign hash keys of participating Hubs |
| `EFFECTIVE_FROM` | Business time when the derived relationship became effective |
| `LOAD_DATETIME` | Time when the version was calculated |
| `RECORD_SOURCE` | Business-rule identifier |
| `RULE_VERSION` | Version of the rule that produced the relationship |

**Ingestion.** The dbt model reads the required Raw Vault objects, applies the relationship-creation condition, and calculates the hash key using the same rules as a standard Link. AutomateDV hashing and Link macros are used through the project adaptation layer. Dagster launches the model when input objects or the rule version change and adds new derived relationships to Business Vault.

### Calculated Satellite

A Calculated Satellite stores calculated attributes of a Hub or Link: classifications, normalized features, aggregates, segments, and other business-rule results. Its structure follows a standard Satellite.

| Attribute | Role |
|---|---|
| `<PARENT>_HK` | Hash key of the parent Hub or Link |
| `LOAD_DATETIME` | Part of the logical primary key of the calculation version |
| `HASHDIFF` | Hash of the calculated payload |
| `<CALCULATED_ATTRIBUTES>` | Calculated attributes |
| `EFFECTIVE_FROM` | Business time when the result is effective |
| `RECORD_SOURCE` | Business-rule identifier |
| `RULE_VERSION` | Version of the calculation logic |

**Ingestion.** The dbt model reads source Satellites, Links, PIT, and References and calculates the payload and its `HASHDIFF`. `automate_dv.sat()` or a compatible project macro adds a new version when the result changes. Dagster ties the calculation to the readiness of all source data objects and supports a full recalculation when a new rule version is released.

### Status Satellite

A Status Satellite stores the calculated state of a Hub or Link over time: activity, closure, deletion at the source, relationship availability, or another status derived from multiple facts.

| Attribute | Role |
|---|---|
| `<PARENT>_HK` | Hash key of the Hub or Link whose state is tracked |
| `LOAD_DATETIME` | Part of the logical primary key of the status version |
| `HASHDIFF` | Hash of the state fields |
| `STATUS_CODE` | Calculated status |
| `IS_ACTIVE` | Current-activity indicator |
| `VALID_FROM`, `VALID_TO` | Status validity period |
| `EFFECTIVE_FROM` | Business time when the state changed |
| `RECORD_SOURCE` | Status-rule identifier |
| `RULE_VERSION` | Rule version |

**Ingestion.** The dbt model receives CDC deletion indicators, Effectivity Satellites, transactional facts, and other Raw Vault objects that determine the state. After calculating `HASHDIFF`, a compatible Satellite macro adds only changed versions. Dagster launches Status Satellites after all input Raw Vault objects and checks that status periods do not overlap.

### ClickHouse Export Table

A ClickHouse Export Table is a flat Business Vault table prepared for efficient loading into Hot Storage. It combines the required business keys, descriptive attributes, derived metrics, and temporal slice at the grain of the target ClickHouse table.

| Attribute | Role |
|---|---|
| `<BUSINESS_KEY>` | Row identifier of the target analytical dataset |
| `<DIMENSION_ATTRIBUTES>` | Flat descriptive attributes |
| `<MEASURES>` | Calculated metrics and facts |
| `AS_OF_DATE` | Date or time of the data state |
| `EXPORT_BATCH_ID` | Export batch identifier |
| `LOAD_DATETIME` | Time when the row was generated |
| `RECORD_SOURCE` | Export-model or rule version |
| `RECORD_HASH` | Row hash used to detect changes during delivery |

**Ingestion.** The dbt model uses PIT, Bridge, calculated Satellites, status Satellites, and, when required, detailed Raw Vault objects, builds a flat dataset, and writes it to Apache Iceberg. Hot Storage reads ClickHouse Export Tables through Trino and the S3 API, then loads the data into ClickHouse for fast aggregations and analytical queries.

## Use of Data by the Data Marts Layer

Data Mart Builder reads Raw Vault and Business Vault through Trino SQL. Raw Vault provides detailed historical facts, business keys, source relationships, and attributes. Business Vault provides temporal coordinates, valid relationships, calculated attributes, statuses, and reusable business rules.

dbt models in the Data Marts Layer combine these objects into analytical facts, dimensions, wide tables, and other data products. Dagster launches data-mart builds after the dependent core objects have been successfully committed. Trino executes SQL and writes Analytical Data Marts to Apache Iceberg over MinIO/S3.

Hot Storage receives two types of data: events from Kafka for real-time analytics, and flat tables from Business Vault or Analytical Data Marts for consistent historical analytics. ClickHouse Export Tables reduce the amount of transformation within Hot Storage and connect fast queries to the same rules and temporal slices used in the other data marts.

## Use of Data in the Data & AI Lab

User ETL on Apache NiFi extracts authorized Raw Vault and Business Vault datasets through Trino JDBC. Raw Vault is used to investigate detailed history, source quality, change sequences, and the development of new rules. Business Vault provides consistent features, statuses, derived relationships, and temporal slices for analytical, ML, and AI experiments.

The data passes approved selection and required anonymization, after which User ETL loads it into Sandboxes and artifacts through the S3 API or JDBC. In the lab, engineers and researchers validate hypotheses and develop dbt models, new Business Vault rules, data marts, and features. Validated code passes through GitLab CI/CD and is included in managed Dagster pipelines.

## Data Vault Metadata

The Metadata Layer receives information about Raw Vault and Business Vault tables, their columns, types, partitions, and properties through Trino JDBC. The dbt manifest and execution results enrich the catalog with model dependencies, tests, owners, and descriptions.

Lineage links a Landing Table to a staging model, Hub, Link, or Satellite, then to a Business Vault object, analytical data mart, and final data product. For derived objects, the business-rule identifier and version are retained, making it possible to explain the result composition and determine the recalculation scope when logic changes.

## Secrets and Credentials

The Secrets Management System on HashiCorp Vault stores credentials for Trino, MinIO/S3, Hive Metastore, Kubernetes API, and other loader integrations. A sidecar container retrieves secrets through the Vault API / HTTPS and passes them to Raw Vault Loader or Business Vault Loader during K8s Job execution.

Vault also stores the persistent salt used to hash sensitive business keys. It is passed to dbt through an environment variable, preserves hash-key determinism, and remains separate from SQL models, YAML metadata, and Iceberg data.

## Logging, Metrics, and Monitoring

Raw Vault Loader, Business Vault Loader, dbt, Trino, and Dagster generate run logs, test results, data-object statuses, SQL errors, and information about written Iceberg snapshots. Telemetry Collector enriches logs with Dagster run, K8s Job, dbt invocation, model, and partition identifiers, then sends them to the external Logging and Monitoring Service.

Components expose Prometheus metrics: ingestion duration, number of rows read and written, number of new keys and versions, latency relative to Landing, number of errors and reruns, Trino query execution time, and Iceberg data-file volume and count. Grafana displays pipeline state, Raw Vault and Business Vault freshness, SLA violations, and compute-load trends.

Linking logs, metrics, and technical identifiers provides a single diagnostic path from a Dagster run to a dbt model, Trino query, and Iceberg snapshot. Dagster uses dbt test results and ingestion control metrics to decide whether dependent Business Vault and Data Marts Layer objects can be launched.

## Related Technologies and Documentation

- [AutomateDV](https://automate-dv.readthedocs.io/en/latest/)
- [AutomateDV: Hubs](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_hubs/)
- [AutomateDV: Links](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_links/)
- [AutomateDV: Transactional Links](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_t_links/)
- [AutomateDV: Satellites](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_satellites/)
- [AutomateDV: Effectivity Satellites](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_eff_satellites/)
- [AutomateDV: Multi-Active Satellites](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_multi_active_satellites/)
- [AutomateDV: Extended Tracking Satellites](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_xts/)
- [AutomateDV: As of Date Tables](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_as_of_date/)
- [AutomateDV: Point-In-Time Tables](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_point_in_time/)
- [AutomateDV: Bridge Tables](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_bridges/)
- [AutomateDV: Reference Tables](https://automate-dv.readthedocs.io/en/latest/tutorial/tut_ref_tables/)
- [AutomateDV: hashing](https://automate-dv.readthedocs.io/en/latest/best_practises/hashing/)
- [AutomateDV: loading](https://automate-dv.readthedocs.io/en/latest/best_practises/loading/)
- [AutomateDV: platform support](https://automate-dv.readthedocs.io/en/latest/platform_support/)

## Diagram Objects

| #  | Code   | Name                                | Type               | Description                                                                                                                                                                           | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | ------ | ----------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 3      | Enterprise Data, ML and AI Platform | Software System    | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2  | 3.1    | Metadata Layer                      | Container          | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata.                                       | DataHub                                                                                                                                                                                                                                                                                                                                             |
| 3  | 3.3    | Data Landing Layer                  | Container          | Receives and stores raw tabular data.                                                                                                                                                 | MinIO/S3, Apache Iceberg, Trino, Hive Metastore                                                                                                                                                                                                                                                                                                     |
| 4  | 3.3.1  | Landing Tables                      | Component          | Store raw tabular data.                                                                                                                                                               | Apache Iceberg, Trino, S3/MinIO, Hive Metastore                                                                                                                                                                                                                                                                                                     |
| 5  | 3.4    | Data Core Layer                     | Container          | Loads raw data from Landing, builds and stores the historized core data model in Raw Vault and Business Vault structures.                                                             | Apache Iceberg, S3/MinIO, Hive Metastore, Trino, dbt, automate_dv, Data Vault 2.0                                                                                                                                                                                                                                                                   |
| 6  | 3.4.1  | Raw Vault Loader                    | Component          | Loads data from Landing Tables into Raw Vault.                                                                                                                                        | Dagster Runtime / k8s Jobs, dbt, automate_dv, dbt-trino                                                                                                                                                                                                                                                                                             |
| 7  | 3.4.2  | Raw Vault                           | Component          | Stores Hub, Link, Satellite, and Reference tables.                                                                                                                                    | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0                                                                                                                                                                                                                                                                                     |
| 8  | 3.4.3  | Business Vault                      | Component          | Stores PIT, Bridge, derived Links, calculated Satellites, status Satellites, and ClickHouse Export Tables.                                                                            | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0                                                                                                                                                                                                                                                                                     |
| 9  | 3.4.4  | Business Vault Loader               | Component          | Loads data from Raw Vault into Business Vault and creates ClickHouse Export Tables.                                                                                                   | Dagster Runtime / K8s Jobs, dbt, automate_dv, dbt-trino                                                                                                                                                                                                                                                                                             |
| 10 | 3.5    | Data Marts Layer                    | Container          | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption.                                             | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger                                                                                                                                                                                       |
| 11 | 3.5.1  | Data Mart Builder                   | Component          | Builds business data marts through sequential dbt transformations of data from Business Vault and Analytical Data Marts.                                                              | Dagster Runtime / K8s Jobs, dbt, dbt-trino                                                                                                                                                                                                                                                                                                          |
| 12 | 3.5.4  | Analytical Data Marts               | Component          | Store business data marts.                                                                                                                                                            | Apache Iceberg, S3/MinIO, Hive Metastore, Trino                                                                                                                                                                                                                                                                                                     |
| 13 | 3.5.11 | Hot Storage                         | Component          | Stores events from Kafka and hot data from Iceberg.                                                                                                                                   | ClickHouse, Kafka Engine, Materialized View, MergeTree, Iceberg/S3 Engine                                                                                                                                                                                                                                                                           |
| 14 | 3.10   | Data & AI Lab                       | Container          | Provides DE/ML/AI lifecycles.                                                                                                                                                         | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks                                                                                                                                                                                                                                                        |
| 15 | 3.10.1 | User ETL                            | Component          | Loads data from production layers into sandboxes.                                                                                                                                     | Apache NiFi                                                                                                                                                                                                                                                                                                                                         |
| 16 | 3.10.4 | Sandboxes and artifacts             | Component          | Stores development data and models.                                                                                                                                                   | MinIO/S3, Iceberg/Trino, ClickHouse, Neo4j, OpenSearch, MongoDB, Redis                                                                                                                                                                                                                                                                              |
| 17 | 3.11   | Orchestration Layer                 | Container          | Manages triggering, scheduling, monitoring, execution of data pipelines, dbt models, dlt pipelines, assets, jobs, sensors and orchestration code synchronization.                     | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python                                                                                                                                                                                                                                                                                                |
| 18 | 4      | Logging and Monitoring Service      | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                        | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 19 | 17     | Secrets Management System           | External System    | Manages secrets, certificates, and credentials.                                                                                                                                       | HashiCorp Vault                                                                                                                                                                                                                                                                                                                                     |

## Diagram Relationships

| #  | Relation codes | Source code | Source object                       | Target code | Target object                  | Description                                                                                       | Technology                                                  |
| -- | -------------- | ----------- | ----------------------------------- | ----------- | ------------------------------ | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1  | 5              | 3           | Enterprise Data, ML and AI Platform | 17          | Secrets Management System      | Retrieval of access secrets for platform services                                                 | Vault API / HTTPS                                           |
| 2  | 10, 67, 129    | 3           | Enterprise Data, ML and AI Platform | 4           | Logging and Monitoring Service | Sending platform logs; providing metrics and component status. retrieval components services logs | OpenSearch Bulk API / HTTPS, Prometheus scrape / HTTPS      |
| 3  | 13             | 3.1         | Metadata Layer                      | 3.4         | Data Core Layer                | Retrieval of Data Vault tables metadata                                                           | Trino JDBC / HTTPS                                          |
| 4  | 38             | 3.4.1       | Raw Vault Loader                    | 3.3.1       | Landing Tables                 | Retrieval of raw tabular data                                                                     | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 5  | 39             | 3.4.4       | Raw Vault Loader                    | 3.4.2       | Raw Vault                      | Loading data for Hubs, Links, Satellites, References                                              | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 6  | 40             | 3.4.2       | Business Vault Loader               | 3.4.2       | Raw Vault                      | Receiving data of Hubs, Links, Satellites, References                                             | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 7  | 41             | 3.4.2       | Business Vault Loader               | 3.4.3       | Business Vault                 | Loading data for PIT, Bridge, derived Links, calculated Satellites, status Satellites             | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 8  | 42             | 3.5.1       | Data Mart Builder                   | 3.4.2       | Raw Vault                      | Retrieves Raw Vault data                                                                          | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS        |
| 9  | 43             | 3.5.1       | Data Mart Builder                   | 3.4.3       | Business Vault                 | Retrieves Bisiness Vault data                                                                     | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS        |
| 10 | 44             | 3.5.1       | Data Mart Builder                   | 3.5.4       | Analytical Data Marts          | Reading and writing business mart data                                                            | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS        |
| 11 | 57             | 3.5.11      | Hot Storage                         | 3.4.3       | Business Vault                 | Reading data from ClickHouse Export Tables                                                        | Thrift, S3 API / HTTPS                                      |
| 12 | 58             | 3.5.11      | Hot Storage                         | 3.5.4       | Analytical Data Marts          | Receiving flat analytical tables data                                                             | Thrift, S3 API / HTTPS                                      |
| 13 | 85             | 3.10.1      | User ETL                            | 3.4         | Data Core Layer                | Extracts Data Vault data                                                                          | JDBC / HTTPS                                                |
| 14 | 87             | 3.10.1      | User ETL                            | 3.10.4      | Sandboxes and artifacts        | Uploading data                                                                                    | S3 API / HTTPS, JDBC                                        |
| 15 | 105            | 3.11        | Orchestration Layer                 | 3.4.2       | Business Vault Loader          | Triggers Business Vault loading job and retrieves job execution status                            | Kubernetes API / HTTPS                                      |
| 16 | 106            | 3.11        | Orchestration Layer                 | 3.4.4       | Raw Vault Loader               | Triggers Raw Vault loading job and retrieves job execution status                                 | Kubernetes API / HTTPS                                      |

---

<p align="center"><a href="C3-Data-Landing-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Data-Marts-Layer">Next →</a></p>
