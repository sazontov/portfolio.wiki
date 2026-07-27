<p align="right"><a href="C3-Слой-витрин-данных">РУС</a></p>

The Data Marts Layer transforms core data into application-oriented data products optimized for specific consumption patterns: BI and scheduled analytics, operational queries, search and RAG, graph analysis, file delivery, ultra-low-latency profile reads, and streaming delivery of enriched events.

[![C3 — Data Marts Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DM-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DM-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DM-C3.svg)

## Layer Purpose

A data mart is a managed data representation prepared for a defined set of scenarios and consumers. It establishes the business semantics of metrics, aligns reference data and grain, hides the technical complexity of Data Vault, and provides a predictable access contract.

The layer performs four tasks:

- transforms Raw Vault and Business Vault into understandable business models;
- creates specialized projections of the same dataset for SQL, search, graph, key-value, and streaming scenarios;
- publishes data through controlled APIs and topics of the Data Delivery Layer;
- applies access policies, masking, auditing, metadata, and observability at the point of consumption.

The data core remains the source of truth. ClickHouse, OpenSearch, Neo4j, and Redis contain derived representations that can be rebuilt from data marts and events.

## Analytical Data Mart Models

### Kimball Star Schema

A fact table is located at the center of the star, surrounded by denormalized dimensions. Each fact row has a predefined grain: for example, one transaction, one application, one contact, or the state of an object at the end of a day.

Main entities:

- **fact** — a measurable business event or state;
- **dimension** — the context of a fact: customer, organization, product, channel, geography, date, and other attributes;
- **degenerate dimension** — a business identifier stored inside the fact without a separate table, such as an order number;
- **bridge** — an auxiliary table for many-to-many relationships or hierarchies;
- **aggregate** — a precomputed table for common BI queries.

The star schema is used for most BI data marts: it is straightforward for users, reduces the number of joins, and works well with filtering, aggregation, and BI semantic models.

### Snowflake and Normalized Model

A snowflake schema keeps the fact table at the center but decomposes dimensions into related normalized entities. For example, an organization dimension may reference industry, region, and legal form.

This option is appropriate for complex hierarchies and reusable reference data when consistency and reduced duplication are more important than minimizing joins. In the architecture, it can also serve as a normalized integration layer in the spirit of the Inmon approach, on top of which consumer-facing star schemas are built.

### Profile 360 Data Mart

Profile 360 is organized around a central entity rather than an event:

- **Person 360** — a person or user;
- **Organization 360** — an enterprise or organization.

A single profile record combines identifiers, core attributes, segments, consents and restrictions, behavioral aggregates, related organizations and persons, product relationships, quality metrics, and ML features. Nested multivalued sets should either be moved to child tables or represented as a separate projection to avoid mixing grains.

Profile 360 serves as the foundation for:

- analytical and operational profiles in Trino;
- hot denormalized profiles in ClickHouse;
- ultra-fast key-value projections in Redis;
- search profiles in OpenSearch;
- nodes and relationships in the Neo4j graph model.

### Fact Table Types

| Type | Grain | Core attributes | Use |
|---|---|---|---|
| Transaction fact | One completed event | Dimension keys, event time, business number, quantity, amount, status | Payment, order, encounter, user action |
| Event fact | One observed event | `event_id`, type, event time, ingestion time, subject, object, channel, payload attributes | Clickstream, telemetry, audit, communications |
| Periodic snapshot | One entity for a fixed period | Snapshot date, balance, state, cumulative metrics | End-of-day or end-of-month balances and portfolios |
| Accumulating snapshot | One process from start to completion | Milestone dates, current stage, durations, outcome, overdue indicators | Funnel, application, delivery, case handling |
| Factless fact | Existence or coverage fact | Dimension keys, date, relationship or event type | Participation, assignment, availability, absence of an event |
| Aggregate fact | Result for a defined slice and period | Grouping keys, sums, counts, minima, maxima, sketches | BI and reporting acceleration |
| State fact | Entity state at a point in time or over an interval | Subject, status, `valid_from`, `valid_to`, state indicators | Statuses, limits, activity, lifecycle stage |
| Time-series fact | Metric value at a point in time or over an interval | Timestamp, series key, value, unit, quality, source | Telemetry and operational metrics |

Common fact attribute groups:

- **technical row key** — a unique record identifier;
- **dimension foreign keys** — references to conformed dimensions;
- **time** — event date, ingestion time, period start and end;
- **measures** — additive, semi-additive, or non-additive metrics;
- **business identifiers** — transaction, order, or case number;
- **control attributes** — source, batch/run ID, calculation version, publication date, quality indicator.

Measures are designed according to their aggregation rules. Additive measures can be summed across all dimensions, semi-additive measures cannot be summed across time, while non-additive ratios and shares must be recalculated from the numerator and denominator.

### Dimension Table Types

| Type | Purpose | Typical attributes |
|---|---|---|
| Conformed dimension | Common interpretation across multiple data marts | Surrogate key, business key, standardized name and classifiers |
| Denormalized dimension | Fast navigation in a star schema | Descriptive attributes and hierarchy levels in one row |
| Normalized dimension | Reusable snowflake reference data | Parent entity keys, code, name, hierarchy level |
| Role-playing dimension | One entity in multiple roles | One physical reference table with different logical references, such as creation date and closure date |
| SCD dimension | History of descriptive attribute changes | Surrogate key, business key, `valid_from`, `valid_to`, `is_current`, version |
| Mini-dimension | Compact set of frequently changing attributes | Class, segment, range, attribute combination |
| Junk dimension | Combination of small flags and codes | Set of indicators, codes, and categories without an independent business entity |
| Date and time | Common calendar context | Date, day of week, week, month, quarter, year, holiday, working day |
| Profile dimension | Person/Enterprise 360 context | Identifiers, segments, status, consents, aggregates, and profile features |

Common dimension attribute groups:

- **surrogate key** — technical key of a record version;
- **business key** — stable business identifier;
- **descriptive attributes** — names, categories, statuses, and indicators;
- **hierarchies** — parent key, level, path, or tree code;
- **history attributes** — version start and end, current-version flag, version number;
- **governance attributes** — source, ingestion date, quality, sensitivity, domain, and owner.

The following SCD strategies are used:

| SCD type | Behavior |
|---|---|
| Type 0 | The value does not change after its initial insertion |
| Type 1 | The old value is overwritten without history |
| Type 2 | A new version row is created with a validity interval |
| Type 3 | A limited number of previous values is stored in the row |
| Type 4 | Current and historical data are physically separated |
| Type 6 | Techniques from Types 1, 2, and 3 are combined |

Type 2 is used by default for reproducible historical analytics. The selected strategy is defined in the contract of the specific data mart.

## Main Pipelines

All main flows of the Data Marts Layer are listed below. Dagster participates only in the four orchestration relationships defined in the C3 diagram description:

| Relationship code | Launched component | Action |
|---|---|---|
| 101 | Graph Loader | Launch graph loading and retrieve execution status |
| 102 | Search & RAG Builder | Launch search and RAG construction and retrieve execution status |
| 103 | Data Mart Builder | Launch analytical data mart construction and retrieve execution status |
| 104 | AI Enrichment Processor | Launch ML/AI enrichment and retrieve execution status |

The remaining flows are event-driven.

### 1. Building Analytical Data Marts

**Flow:** Raw Vault / Business Vault → Data Mart Builder → Analytical Data Marts.

On a schedule, readiness sensor, or manual trigger, Dagster creates a Kubernetes job for Data Mart Builder and retrieves its status. Within the job, `dbt Core` and `dbt-trino` execute models in sequence: they read Raw Vault and Business Vault through Trino, apply business rules, test keys and relationships, and write star schemas, snowflake schemas, Profile 360, and aggregates to Apache Iceberg on MinIO. A rerun must be idempotent; calculation boundaries and the model version are recorded in technical attributes.

Data Mart Builder can also read previously built Analytical Data Marts when a downstream data mart depends on conformed dimensions or an intermediate business data product.

### 2. Building Hot Data Marts in ClickHouse

**Flow:** Kafka Ingestion Topics + ClickHouse Export Tables from Business Vault + flat Analytical Data Marts → Hot Storage.

ClickHouse continuously consumes events from Kafka through Kafka Engine. Materialized Views transform the stream and write data to tables in the MergeTree family. Historical and batch data are loaded from prepared ClickHouse Export Tables and flat analytical tables in Iceberg/S3.

Hot data marts are denormalized and optimized for frequent filters, sorting, aggregations, and a small set of predictable queries. They are used for real-time event and time-series analytics, operational views, and as a high-performance BI source. Updates are performed through Kafka Engine, Materialized Views, and loading of prepared export datasets.

### 3. File Upload

**Flow:** File Uploader → Secure File Store; File Uploader → Ingestion Topics.

File Uploader receives a file, validates technical constraints, generates an identifier, and stores the object in MinIO through the S3 API. After a successful write, it publishes a file-upload event to Kafka containing the object identifier, version, checksum, owner, processing purpose, and a reference to metadata. The event decouples file reception from subsequent processing.

### 4. File Anonymization

**Flow:** Ingestion Topics → File Anonymization Service ↔ Secure File Store.

The service consumes file-upload and consent-withdrawal events from Kafka. For an uploaded object, it reads the original from MinIO, extracts the content using an appropriate handler, detects personal data, creates an anonymized version, and updates processing metadata and tags. When consent is withdrawn, the service deletes the corresponding versions according to the retention policy.

The original and anonymized objects are stored separately; only the permitted version is delivered to a consumer.

### 5. Building RAG and Loading Profiles into OpenSearch

**Flow:** Analytical Data Marts + Secure File Store + Computational Services Runtime → Search & RAG Builder → OpenSearch.

Dagster launches Search & RAG Builder as a Kubernetes job and retrieves its execution status. The Builder reads business profiles and metrics through Trino and permitted files through the S3 API. For documents, it performs text and structure extraction, OCR when required, chunking, entity and relationship extraction, and embedding generation through Computational Services Runtime.

Two groups of representations are written to OpenSearch:

- **search Profile 360** — a profile document with fields for full-text search, filtering, facets, and geospatial search;
- **RAG index** — documents, chunks, embeddings, source references, provenance metadata, access restrictions, and relationships between fragments.

Deletion or reindexing is performed when a profile, file, consent, or retention policy changes. OpenSearch is not limited to RAG here: it also serves as the search projection of Profile 360.

### 6. Building Graph Data Marts

**Flow:** Analytical Data Marts → Graph Loader → Neo4j Community Edition.

Dagster launches Graph Loader and retrieves the job status. The Loader reads relational data through Trino, maps it to the graph schema, and performs batch or incremental upsert operations through Bolt. Nodes represent people, organizations, accounts, devices, addresses, and other domain objects; edges represent ownership, participation, contact, transactional, or other business relationships. Nodes and relationships contain a stable identifier, type, source, validity interval, technical update timestamp, and domain properties.

The graph is used to analyze Profile 360 relationships, search for paths and communities, identify indirect relationships, and perform other graph analytics. It is a derived projection of analytical data marts rather than an independent source of truth.

### 7. ML Enrichment of Analytical Data Marts

**Flow:** Analytical Data Marts ↔ AI Enrichment Processor ↔ Computational Services Runtime.

Dagster launches AI Enrichment Processor and retrieves the job status. The processor selects objects from the data marts for calculation, sends data or protected references to it to Computational Services Runtime through Kafka or REST, and receives predictions, classifications, embeddings, and other results.

Results are written back to Analytical Data Marts with the object identifier, model name and version, calculation time, value, confidence, feature version, and validation status. ML attributes do not overwrite source facts and must be reproducible from the model version and input data.

### 8. Data Retrieval by the Data Delivery Layer

**Flow:** consumer → Access Layer / Data Delivery Layer → specialized API → corresponding storage.

The Data Delivery Layer does not copy data; it proxies authorized requests to their destination:

| Delivery interface | Source | Protocol | Response type |
|---|---|---|---|
| Analytical Data Marts API | Trino / Analytical Data Marts | Trino REST/HTTPS | Business data, reference data, facts, and dimensions |
| Hot Marts API | ClickHouse | HTTP/HTTPS | Events, aggregates, operational snapshots |
| Search & RAG API | OpenSearch | REST/HTTPS | Search results and RAG context |
| Graph Marts API | Neo4j | Bolt/TLS | Nodes, relationships, and results of permitted traversals |
| Secure File Store API | MinIO | S3 API/HTTPS | Protected originals or anonymized objects |
| In-Memory Store API | Redis | RESP/TLS through Webdis | Prepared key-value records |
| Streaming Delivery Topics | Kafka | Kafka protocol/TLS | Stream of enriched events |

Access Layer provides a single network entry point. Authorization is performed before the storage is accessed and, where possible, repeated by the storage system itself.

### 9. Loading and Updating In-Memory Data

**Flow:** Analytical Data Marts → Trino Connector → Cache Topics → Redis Connector → Redis.

Trino Connector reads prebuilt records through JDBC and publishes them to Kafka Cache Topics. Redis Connector consumes the messages and idempotently updates keys, values, and TTLs in Redis. A typical key includes the domain, profile type, and profile identifier, while the value contains a compact projection ready for delivery.

Redis is intended for applications that require ultra-fast profile reads by key without SQL, joins, or calculations at request time. Updates are performed by the Kafka Connect pipeline.

### 10. Data Stream Enrichment

**Flow:** Ingestion Topics + Lookup Topics → Stream Enrichment Processor → Streaming Delivery Topics.

Trino Connector publishes compact reference records from analytical data marts to Lookup Topics. Apache Flink simultaneously reads source events from Ingestion Topics and reference-data updates, maintains the required state, and adds profile, segment, reference-data, or risk attributes to events. The result is published to Kafka Streaming Delivery Topics for consumers of the Data Delivery Layer.

Enrichment accounts for event time, late-arriving events, reference-data version, and reprocessing rules. Processing runs as a continuous Flink/Kafka stream.

## Technology Rationale and Access Control

The capabilities described below apply specifically to open-source editions. **RBAC** assigns permissions through roles or equivalent policy sets. **ABAC** makes decisions based on user, resource, and context attributes. Fine-grained access restricts individual catalogs, tables, rows, columns, documents, fields, topics, keys, or objects. When a mechanism is absent from the engine, the restriction is moved to an API, a view, or a separate physical projection, and this is stated explicitly.

### Trino and Apache Iceberg

**Rationale.** Trino provides unified distributed SQL access to Iceberg data marts on MinIO, supports `dbt-trino`, and separates compute from storage. This makes it the primary SQL entry point for reading and transforming analytical data marts.

**RBAC.** Apache Ranger assigns users, groups, and roles to policies and checks access to catalogs, schemas, tables, and columns through the Trino Ranger plugin.

**ABAC.** Ranger supports user and group attributes, resource ownership, classification tags, and request context. A policy can, for example, allow only rows for the user’s region or hide fields tagged `PII`.

**Fine-grained access and masking.** Row filters, column allow/deny rules, and column masks are applied during query execution. Physical Iceberg files in MinIO are not directly accessible to end users, otherwise SQL policies could be bypassed. Decisions and access attempts are recorded in Ranger audit logs.

Documentation: [Trino Ranger access control](https://trino.io/docs/current/security/ranger-access-control.html), [Apache Ranger policy model](https://ranger.apache.org/blogs/policy_model.html), [Trino Iceberg connector](https://trino.io/docs/current/connector/iceberg.html).

### ClickHouse

**Rationale.** Columnar storage, MergeTree tables, high insertion throughput, Kafka Engine, and incremental Materialized Views match denormalized events, time series, operational aggregates, and low-latency BI queries.

**RBAC.** In self-managed open-source ClickHouse, users and roles are created, while `GRANT` restricts operations on databases, tables, views, and individual columns. Separate read, ingest, and administration roles are issued to services.

**ABAC.** ClickHouse has no universal native ABAC engine. IdP attributes are mapped at the gateway to a role, while dynamic context is mapped to an authorized view or parameterized query. This is a managed mapping of ABAC into RBAC and row policies, not an independent ClickHouse ABAC capability.

**Fine-grained access and masking.** Row policies filter rows for users and roles; column permissions are defined through `GRANT SELECT(column...)`. In an open-source deployment, masking is implemented through protected views or pre-anonymized columns. A row policy is safe for a read-only consumer; permission to modify a table cannot be combined with a row restriction calculated on that table.

Documentation: [ClickHouse access control](https://clickhouse.com/docs/operations/access-rights), [row- and column-level restrictions](https://clickhouse.com/docs/knowledgebase/row-column-policy), [MergeTree](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree), [Kafka table engine](https://clickhouse.com/docs/integrations/kafka/kafka-table-engine).

### Neo4j Community Edition

**Rationale.** A property graph naturally represents Profile 360 as nodes, typed relationships, and properties. Cypher is convenient for multi-hop traversals, path finding, neighbor searches, and related contexts that are inefficient to express through repeated SQL joins.

**Open-source limitation.** Neo4j Community Edition does not provide roles: according to the documentation, all created users have implied administrative privileges. Enterprise RBAC and fine-grained `GRANT` capabilities for graphs, labels, relationship types, and properties are neither claimed nor used in this architecture.

**RBAC and ABAC.** The consumer role and attributes are checked by Access Layer and Graph Marts API on Envoy. Only defined routes, methods, and query contracts are permitted; Neo4j itself receives a dedicated service account that is inaccessible to end clients. This is external control rather than RBAC/ABAC inside Community Edition.

**Fine-grained access and masking.** Restrictions on visible nodes, edges, and properties are enforced through permitted Cypher templates, Graph Marts API filters, and separate graph projections for different data classes. Sensitive properties are excluded or masked before the response is produced. Direct Bolt access is prohibited for consumers because Community Edition does not provide the required fine-grained controls within the database.

Documentation: [Neo4j graph database concepts](https://neo4j.com/docs/getting-started/graph-database/), [Community Edition user limitations](https://neo4j.com/docs/operations-manual/current/authentication-authorization/manage-users/), [Envoy RBAC filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rbac_filter).

### OpenSearch

**Rationale.** OpenSearch combines full-text search, structured filters and facets, geospatial search, and vector k-NN search. One technology therefore supports both the Profile 360 search projection and RAG documents, chunks, and embeddings.

**RBAC.** Users and backend roles are mapped to OpenSearch roles. A role contains cluster permissions, index permissions, allowed actions, and index patterns.

**ABAC.** Document-level security supports substitution of user information, roles, and custom attributes from JWT, a proxy, LDAP, or the internal directory into a policy query. This can restrict, for example, tenant, region, owner, or profile class.

**Fine-grained access and masking.** Index permissions restrict indices and operations; DLS restricts documents; FLS restricts accessible fields; field masking replaces string values with a cryptographic hash. DLS and FLS apply to read operations and do not restrict writes or deletions, so indexing service roles are separated from reader roles and are not issued to end consumers.

Documentation: [users and roles](https://docs.opensearch.org/latest/security/access-control/users-roles/), [document-level security](https://docs.opensearch.org/latest/security/access-control/document-level-security/), [field-level security](https://docs.opensearch.org/latest/security/access-control/field-level-security/), [field masking](https://docs.opensearch.org/latest/security/access-control/field-masking/), [vector search](https://docs.opensearch.org/latest/vector-search/).

### Apache Kafka

**Rationale.** Kafka is a durable distributed event log that decouples producers and consumers and allows File Anonymization Service, ClickHouse, Flink, Kafka Connect, and the Data Delivery Layer to be connected independently. Partitioning preserves order within a key and scales processing.

**RBAC.** Apache Kafka has no separate role entity, so RBAC is implemented through standard ACL bundles for service principals or principal groups. An ACL defines `Allow`/`Deny` for a principal, operation, source address, resource, and literal/prefixed pattern.

**ABAC.** The standard authorizer uses the limited context of principal, host, operation, resource, and resource pattern; there is no general policy mechanism for arbitrary business attributes. Richer attributes must be mapped by the gateway or IdP to a principal and an authorized topic namespace.

**Fine-grained access and masking.** ACLs restrict cluster, topic, consumer group, and transactional ID, but not individual messages or payload fields. Separate topics or anonymized projections are created for different access classes, while filtering and masking are performed before publication. Schema Registry and the event contract do not replace authorization, but they prevent uncontrolled structural changes.

Documentation: [Kafka authorization and ACLs](https://kafka.apache.org/43/security/authorization-and-acls/), [Kafka introduction](https://kafka.apache.org/documentation/).

### MinIO

**Rationale.** Open-source MinIO provides S3-compatible object storage. It is suitable both for Iceberg files and for Secure File Store containing originals, anonymized versions, metadata, and processing tags.

**RBAC.** Named IAM policies are assigned to users, groups, and service accounts. Architecture roles are implemented as standard policy sets: uploader, anonymizer, indexer, reader of permitted files, and administrator.

**ABAC.** S3/IAM policy conditions can use request and resource attributes, key prefix, transport security, and claims from temporary STS/OIDC sessions. Business attributes that are not represented in the IAM context, including file-processing status, are checked by Secure File Store API before MinIO is accessed.

**Fine-grained access and masking.** Permissions are defined by bucket, prefix/object key, and S3 action. Rows and columns do not exist for an object. Selection of the original or anonymized version and content masking are performed by File Anonymization Service and Secure File Store API before the object is delivered. Direct bucket access that bypasses the API is granted only to technical services.

Documentation: [open-source MinIO Server](https://github.com/minio/minio), [MinIO WebIdentity and IAM policies](https://github.com/minio/minio/blob/master/docs/sts/web-identity.md), [MinIO LDAP groups and policies](https://github.com/minio/minio/blob/master/docs/sts/ldap.md).

### Redis

**Rationale.** Redis stores compact, precomputed Profile 360 and other data by key and provides minimal read latency without SQL or joins.

**Access.** Redis ACLs restrict users by commands, command categories, key patterns, and Pub/Sub channels. Application roles are mapped to ACL users. There is no universal ABAC or restriction on individual fields inside a value; when required, separate keys or projections are created, while request attributes are checked by In-Memory Store API. Sensitive fields are removed or masked before being written to the cache.

Documentation: [Redis Open Source ACL](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/).

## Cross-Cutting Functions

### Metadata and Data Lineage

Metadata Layer extracts information about Trino and ClickHouse catalogs, schemas, and tables; OpenSearch indices and mappings; Neo4j labels and relationship types; MinIO bucket/prefix/object metadata; Kafka topics; and in-memory objects. For each product, the owner, domain, description, grain, SLA, classification, quality, and lineage from the core to the API are recorded.

### Secrets

Passwords, tokens, certificates, S3 credentials, Kafka credentials, and service-account keys are retrieved from the external secrets management system through Vault API/HTTPS. Secrets are not stored in dbt models, job configurations, or source code; they are issued for the minimum required duration and with the minimum required permissions.

### Logging, Audit, and Metrics

Components send structured logs to the centralized logging service and expose metrics to Prometheus. At a minimum, the following are monitored: job status and duration, data-mart freshness, number of processed and rejected rows, Kafka lag, connector errors, query duration, index and object volume, cache hit/miss, quality-check results, and access-policy denials. Grafana is used for dashboards and diagnostics.

## Diagram Objects

| #  | Code   | Name                                | Type               | Description                                                                                                                                                                                                                                           | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | ------ | ----------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 3      | Enterprise Data, ML and AI Platform | Software System    | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities.                                                                 | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2  | 3.1    | Metadata Layer                      | Container          | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata.                                                                                                       | DataHub                                                                                                                                                                                                                                                                                                                                             |
| 3  | 3.2    | Data Ingestion Layer                | Container          | Ingests data from source systems.                                                                                                                                                                                                                     | Python, dlt, Debezium, Kafka, Snowplow, Iglu, Vector                                                                                                                                                                                                                                                                                                |
| 4  | 3.2.7  | File Uploader                       | Component          | Receives files, stores them in object storage and publishes upload events.                                                                                                                                                                            | Python, FastAPI,  S3 API Client, Kafka Producer                                                                                                                                                                                                                                                                                                     |
| 5  | 3.2.10 | Ingestion Topics                    | Component          | Provides guaranteed data delivery.                                                                                                                                                                                                                    | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 6  | 3.4    | Data Core Layer                     | Container          | Loads raw data from Landing, builds and stores the historized core data model in Raw Vault and Business Vault structures.                                                                                                                             | Apache Iceberg, S3/MinIO, Hive Metastore, Trino, dbt, automate_dv, Data Vault 2.0                                                                                                                                                                                                                                                                   |
| 7  | 3.4.2  | Raw Vault                           | Component          | Stores Hub, Link, Satellite, and Reference tables.                                                                                                                                                                                                    | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0                                                                                                                                                                                                                                                                                     |
| 8  | 3.4.3  | Business Vault                      | Component          | Stores PIT, Bridge, derived Links, calculated Satellites, status Satellites, and ClickHouse Export Tables.                                                                                                                                            | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0                                                                                                                                                                                                                                                                                     |
| 9  | 3.5    | Data Marts Layer                    | Container          | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption.                                                                                                             | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger                                                                                                                                                                                       |
| 10 | 3.5.1  | Data Mart Builder                   | Component          | Builds business data marts through sequential dbt transformations of data from Business Vault and Analytical Data Marts.                                                                                                                              | Dagster Runtime / K8s Jobs, dbt, dbt-trino                                                                                                                                                                                                                                                                                                          |
| 11 | 3.5.2  | Apache Ranger                       | Component          | Manages access to data mart catalogs, schemas, tables, rows, and columns through Trino; applies RBAC/ABAC policies, row filtering, column masking, and audit.                                                                                         | Apache Ranger, Trino Ranger Plugin                                                                                                                                                                                                                                                                                                                  |
| 12 | 3.5.3  | AI Enrichment Processor             | Component          | Updates data marts with AI/ML enrichment results.                                                                                                                                                                                                     | Dagster Runtime / K8s Jobs, Python, dbt, Trino Connector, Kafka Producer, Iceberg Sink                                                                                                                                                                                                                                                              |
| 13 | 3.5.4  | Analytical Data Marts               | Component          | Store business data marts.                                                                                                                                                                                                                            | Apache Iceberg, S3/MinIO, Hive Metastore, Trino                                                                                                                                                                                                                                                                                                     |
| 14 | 3.5.5  | Trino Connector                     | Component          | Loads prepared data.                                                                                                                                                                                                                                  | Kafka Connect                                                                                                                                                                                                                                                                                                                                       |
| 15 | 3.5.6  | Cache Topics                        | Component          | Delivers cache records.                                                                                                                                                                                                                               | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 16 | 3.5.7  | Redis Connector                     | Component          | Updates In-Memory Store.                                                                                                                                                                                                                              | Kafka Connect, Redis Sink Connector                                                                                                                                                                                                                                                                                                                 |
| 17 | 3.5.8  | Lookup Topics                       | Component          | Delivers lookup records.                                                                                                                                                                                                                              | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 18 | 3.5.9  | In-Memory Store                     | Component          | Stores data for low-latency access.                                                                                                                                                                                                                   | Redis                                                                                                                                                                                                                                                                                                                                               |
| 19 | 3.5.10 | Stream Enrichment Processor         | Component          | Enriches events with data mart attributes.                                                                                                                                                                                                            | Apache Flink                                                                                                                                                                                                                                                                                                                                        |
| 20 | 3.5.11 | Hot Storage                         | Component          | Stores events from Kafka and hot data from Iceberg.                                                                                                                                                                                                   | ClickHouse, Kafka Engine, Materialized View, MergeTree, Iceberg/S3 Engine                                                                                                                                                                                                                                                                           |
| 21 | 3.5.12 | Search & RAG Builder                | Component          | Builds online documents, search indexes and multimodal RAG knowledge structures, deletes indexed data upon consent withdrawal.                                                                                                                        | Dagster Runtime / K8s Jobs, S3 / Trino / OpenSearch connectors, RAG-Anything, MinerU, LightRAG, LibreOffice                                                                                                                                                                                                                                         |
| 22 | 3.5.13 | File Anonymization Service          | Component          | Anonymizes file data and metadata, deletes files after consent withdrawal.                                                                                                                                                                            | Python, MinIO/S3 API, LibreOffice headless, Presidio, OCR, PyMuPDF, OpenCV, pydicom/deid, Kafka                                                                                                                                                                                                                                                     |
| 23 | 3.5.14 | Search & RAG Store                  | Component          | Stores online profiles, search documents, RAG indexes, chunks, embeddings, metadata, graph relations, and geo indexes.                                                                                                                                | OpenSearch, full-text search, k-NN/vector search, graph/RAG metadata, geo indexes, OpenSearch API                                                                                                                                                                                                                                                   |
| 24 | 3.5.15 | Graph Loader                        | Component          | Extracts relational data from the analytical datamart, maps it to a graph schema, and performs batch and incremental upserts of nodes and relationships into the graph database.                                                                      | Dagster Runtime / K8s Jobs, dlt, Trino connector, Neo4j Bolt driver                                                                                                                                                                                                                                                                                 |
| 25 | 3.5.16 | Graph Store                         | Component          | Stores interconnected 360-degree profiles of persons and organizations as a native graph structure to enable fast multi-hop relationship traversal, network analytics, and contextual data retrieval for AI agents.                                   | Neo4j, Cypher, APOC, Graph Data Science (GDS), Node Embeddings                                                                                                                                                                                                                                                                                      |
| 26 | 3.5.17 | Secure File Store                   | Component          | Stores original and anonymized files, metadata and processing tags.                                                                                                                                                                                   | MinIO/S3 API, bucket encryption, Vault API/HTTPS                                                                                                                                                                                                                                                                                                    |
| 27 | 3.7    | Artificial Intelligence Layer       | Container          | Provides secure production runtime for adaptive enterprise agents, AI workflows, ML/DL/LLM services, controlled MCP access, isolated execution contexts, protected session credentials, dual-context RBAC, pre-validation and post-validation chains. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models                                                                                                                                                                                                                                                                                    |
| 28 | 3.7.5  | Computational Services Runtime      | Component          | Hosts, executes, proxies  ML/DL/LLM/deterministic services.                                                                                                                                                                                           | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy                                                                                                                                                                                                                                                                                                       |
| 29 | 3.8    | Data Delivery Layer                 | Container          | Provides reverse proxy APIs, cache access and streaming topics for controlled traffic, access and data delivery to consumer systems.                                                                                                                  | Envoy, Webdis, Kafka                                                                                                                                                                                                                                                                                                                                |
| 30 | 3.8.1  | Analytical Data Marts API           | Component          | Proxies requests to analytical marts.                                                                                                                                                                                                                 | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 31 | 3.8.2  | In-Memory Store API                 | Component          | Provides HTTP access to cache records.                                                                                                                                                                                                                | Webdis                                                                                                                                                                                                                                                                                                                                              |
| 32 | 3.8.3  | Streaming Delivery Topics           | Component          | Store and deliver streaming data.                                                                                                                                                                                                                     | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 33 | 3.8.4  | Hot Marts API                       | Component          | Proxies requests to hot analytical data.                                                                                                                                                                                                              | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 34 | 3.8.5  | Search & RAG API                    | Component          | Proxies requests to search and RAG context.                                                                                                                                                                                                           | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 35 | 3.8.6  | Graph Marts API                     | Component          | Proxies requests to graph data.                                                                                                                                                                                                                       | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 36 | 3.8.7  | Secure File Store API               | Component          | Proxies requests to files.                                                                                                                                                                                                                            | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 37 | 3.11   | Orchestration Layer                 | Container          | Manages triggering, scheduling, monitoring, execution of data pipelines, dbt models, dlt pipelines, assets, jobs, sensors and orchestration code synchronization.                                                                                     | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python                                                                                                                                                                                                                                                                                                |
| 38 | 3.12   | Access Layer                        | Container          | Provides a unified entry point to platform services and controls network access.                                                                                                                                                                      | L4–L7 Proxy / Gateway                                                                                                                                                                                                                                                                                                                               |
| 39 | 4      | Logging and Monitoring Service      | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                                                                                        | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 40 | 17     | Secrets Management System           | External System    | Manages secrets, certificates, and credentials.                                                                                                                                                                                                       | HashiCorp Vault                                                                                                                                                                                                                                                                                                                                     |

## Diagram Relationships

| #  | Relation codes | Source code | Source object                       | Target code | Target object                  | Description                                                                                                                                                                                                                                                                    | Technology                                                                                                                              |
| -- | -------------- | ----------- | ----------------------------------- | ----------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 5              | 3           | Enterprise Data, ML and AI Platform | 17          | Secrets Management System      | Retrieval of access secrets for platform services                                                                                                                                                                                                                              | Vault API / HTTPS                                                                                                                       |
| 2  | 12             | 3.1         | Metadata Layer                      | 3.5         | Data Marts Layer               | Extracts analytical and hot marts databases, schemas, tables metadata; search and RAG indexes, mappings,  fields metadata; graph labels, relationship types, properties metadata; file store buckets, prefixes, object metadata; streaming topics and in-memory store metadata | (Trino JDBC, ClickHouse HTTP Interface, OpenSearch REST API,  S3 API, Webdis HTTP interface) / HTTPS , Kafka Protocol / TLS, Bolt / TLS |
| 3  | 29             | 3.2.7       | File Uploader                       | 3.2.10      | Ingestion Topics               | Publishes file upload events                                                                                                                                                                                                                                                   | Kafka protocol / TLS                                                                                                                    |
| 4  | 30             | 3.2.7       | File Uploader                       | 3.5.17      | Secure File Store              | Uploading files                                                                                                                                                                                                                                                                | S3 API / HTTPS                                                                                                                          |
| 5  | 42             | 3.5.1       | Data Mart Builder                   | 3.4.2       | Raw Vault                      | Retrieves Raw Vault data                                                                                                                                                                                                                                                       | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS                                                                                    |
| 6  | 43             | 3.5.1       | Data Mart Builder                   | 3.4.3       | Business Vault                 | Retrieves Bisiness Vault data                                                                                                                                                                                                                                                  | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS                                                                                    |
| 7  | 44             | 3.5.1       | Data Mart Builder                   | 3.5.4       | Analytical Data Marts          | Reading and writing business mart data                                                                                                                                                                                                                                         | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS                                                                                    |
| 8  | 45             | 3.5.3       | AI Enrichment Processor             | 3.7.5       | Computational Services Runtime | Sending computation requests, data and data links; receiving computation results and forecasts                                                                                                                                                                                 | Kafka protocol / TLS, REST API / HTTPS                                                                                                  |
| 9  | 46             | 3.5.3       | AI Enrichment Processor             | 3.5.4       | Analytical Data Marts          | Receiving data for forecasts and computations, writing results                                                                                                                                                                                                                 | Trino SQL / HTTPS, Hive Metastore / Thrift, S3 API / HTTPS                                                                              |
| 10 | 47             | 3.5.4       | Analytical Data Marts               | 3.5.2       | Apache Ranger                  | Applying access policies                                                                                                                                                                                                                                                       | Ranger Policy REST API / HTTPS                                                                                                          |
| 11 | 48             | 3.5.5       | Trino Connector                     | 3.5.6       | Analytical Data Marts          | Reads prepared data                                                                                                                                                                                                                                                            | Trino JDBC / HTTPS                                                                                                                      |
| 12 | 49             | 3.5.5       | Trino Connector                     | 3.5.8       | Cache Topics                   | Publishes cache records                                                                                                                                                                                                                                                        | Kafka protocol / TLS                                                                                                                    |
| 13 | 50             | 3.5.5       | Trino Connector                     | 3.5.6       | Lookup Topics                  | Publishes lookup records                                                                                                                                                                                                                                                       | Kafka protocol / TLS                                                                                                                    |
| 14 | 51             | 3.5.7       | Redis Connector                     | 3.5.8       | Cache Topics                   | Reads cache records                                                                                                                                                                                                                                                            | Kafka protocol / TLS                                                                                                                    |
| 15 | 52             | 3.5.7       | Redis Connector                     | 3.5.9       | In-Memory Store                | Writes cache records                                                                                                                                                                                                                                                           | RESP/TLS                                                                                                                                |
| 16 | 53             | 3.5.10      | Stream Enrichment Processor         | 3.2.10      | Ingestion Topics               | Reads source events                                                                                                                                                                                                                                                            | Kafka protocol / TLS                                                                                                                    |
| 17 | 54             | 3.5.10      | Stream Enrichment Processor         | 3.5.8       | Lookup Topics                  | Reads lookup records                                                                                                                                                                                                                                                           | Kafka protocol / TLS                                                                                                                    |
| 18 | 55             | 3.5.10      | Stream Enrichment Processor         | 3.8.3       | Streaming Delivery Topics      | Publishes enriched events                                                                                                                                                                                                                                                      | Kafka protocol / TLS                                                                                                                    |
| 19 | 56             | 3.5.11      | Hot Storage                         | 3.2.10      | Ingestion Topics               | Receiving business application events, external system events, behavioral and medical telemetry                                                                                                                                                                                | Kafka protocol / TLS                                                                                                                    |
| 20 | 57             | 3.5.11      | Hot Storage                         | 3.4.3       | Business Vault                 | Reading data from ClickHouse Export Tables                                                                                                                                                                                                                                     | Thrift, S3 API / HTTPS                                                                                                                  |
| 21 | 58             | 3.5.11      | Hot Storage                         | 3.5.4       | Analytical Data Marts          | Receiving flat analytical tables data                                                                                                                                                                                                                                          | Thrift, S3 API / HTTPS                                                                                                                  |
| 22 | 59             | 3.5.12      | Search & RAG Builder                | 3.5.4       | Analytical Data Marts          | Receiving business data, profiles, and metrics                                                                                                                                                                                                                                 | Trino Client REST API / HTTPS,  Thrift, S3 API / HTTPS                                                                                  |
| 23 | 60             | 3.5.12      | Search & RAG Builder                | 3.7.5       | Computational Services Runtime | Sends LLM, VLM and embedding requests, receives generated text, extracted entities, relations, vector embeddings                                                                                                                                                               | Model Inference API / HTTPS                                                                                                             |
| 24 | 61             | 3.5.12      | Search & RAG Builder                | 3.5.14      | Search & RAG Store             | Writing profiles, search/RAG indexes, chunks, embeddings, graph relations, metadata, and geo indexes                                                                                                                                                                           | OpenSearch REST API / HTTPS                                                                                                             |
| 25 | 62             | 3.5.12      | Search & RAG Builder                | 3.5.17      | Secure File Store              | Retrieves objects, updates tags                                                                                                                                                                                                                                                | S3 API / HTTPS, mTLS                                                                                                                    |
| 26 | 63             | 3.5.13      | File Anonymization Service          | 3.2.10      | Ingestion Topics               | Receiving consent withdrawal and file upload events                                                                                                                                                                                                                            | Kafka protocol / TLS                                                                                                                    |
| 27 | 64             | 3.5.13      | File Anonymization Service          | 3.5.17      | Secure File Store              | Reads original files, writes  anonymized versions, updates metadata/tags, deletes files after consent withdrawal                                                                                                                                                               | S3 API / HTTPS                                                                                                                          |
| 28 | 65             | 3.5.15      | Graph Loader                        | 3.5.4       | Analytical Data Marts          | Extracting relational data for graph mapping                                                                                                                                                                                                                                   | Trino SQL / HTTPS, Thrift                                                                                                               |
| 29 | 66             | 3.5.15      | Graph Loader                        | 3.5.16      | Graph Store                    | Writing nodes, relationships and graph properties                                                                                                                                                                                                                              | Neo4j Bolt / HTTPS                                                                                                                      |
| 30 | 67, 129        | 3           | Enterprise Data, ML and AI Platform | 4           | Logging and Monitoring Service | Sending platform logs, metrics and component status                                                                                                                                                                                                                            | OpenSearch Bulk API / HTTPS, Prometheus scrape / HTTPS                                                                                  |
| 31 | 76             | 3.8.1       | Analytical Data Marts API           | 3.5.4       | Analytical Data Marts          | Retrieval of business data, reference data, and dimensions                                                                                                                                                                                                                     | Trino Client REST API / HTTPS                                                                                                           |
| 32 | 77             | 3.8.2       | In-Memory Store API                 | 3.5.9       | In-Memory Store                | Retrieves cache records                                                                                                                                                                                                                                                        | RESP/TLS                                                                                                                                |
| 33 | 78             | 3.8.4       | Hot Marts API                       | 3.5.11      | Hot Storage                    | Retrieval of events, aggregates, and operational snapshots                                                                                                                                                                                                                     | ClickHouse HTTP interface / HTTPS                                                                                                       |
| 34 | 79             | 3.8.5       | Search & RAG API                    | 3.5.14      | Search & RAG Store             | Retrieves search and RAG context                                                                                                                                                                                                                                               | OpenSearch API / HTTPS                                                                                                                  |
| 35 | 80             | 3.8.6       | Graph Marts API                     | 3.5.16      | Graph Store                    | Retrieves graph data                                                                                                                                                                                                                                                           | Bolt / TLS                                                                                                                              |
| 36 | 81             | 3.8.7       | Secure File Store API               | 3.5.17      | Secure File Store              | Retrieves protected objects                                                                                                                                                                                                                                                    | S3 API / HTTPS                                                                                                                          |
| 37 | 101            | 3.11        | Orchestration Layer                 | 3.5.15      | Graph Loader                   | Triggers graph loading job and retrieves job execution status                                                                                                                                                                                                                  | Kubernetes API / HTTPS                                                                                                                  |
| 38 | 102            | 3.11        | Orchestration Layer                 | 3.5.12      | Search & RAG Builder           | Triggers search and RAG building job and retrieves job execution status                                                                                                                                                                                                        | Kubernetes API / HTTPS                                                                                                                  |
| 39 | 103            | 3.11        | Orchestration Layer                 | 3.5.1       | Data Mart Builder              | Triggers data mart building job and retrieves job execution status                                                                                                                                                                                                             | Kubernetes API / HTTPS                                                                                                                  |
| 40 | 104            | 3.11        | Orchestration Layer                 | 3.5.3       | AI Enrichment Processor        | Triggers AI enrichment processing job and retrieves job execution status                                                                                                                                                                                                       | Kubernetes API / HTTPS                                                                                                                  |
| 41 | 113            | 3.12        | Access Layer                        | 3.5.2       | Apache Ranger                  | Requests to UI and API for managing access policies, masking, row-level filtering                                                                                                                                                                                              | HTTPS, REST API / HTTPS                                                                                                                 |

---

<p align="center"><a href="C3-Data-Core-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-File-Anonymization-Service">Next →</a></p>
