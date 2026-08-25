<p align="right"><a href="C3-Слой-Метаданных">РУС</a></p>

This page describes the C3-level architecture of the Metadata Layer within the Enterprise Data, ML and AI Platform for MedIntegra, a fictional medical services integrator.

The C3 diagram reveals the internal structure of the metadata layer: metadata sources, ingestion components, message broker, event processors, DataHub GMS, metadata stores, user interface, embedded MCP server.

## Architectural Diagram

[![C3 — Metadata Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DataHub-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DataHub-C3.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DataHub-C3.svg)

Metadata Layer forms an enterprise-wide understanding of data and its movement across the entire company scope: from sources, stores, streams, APIs, files, business applications, analytical tools to AI services and infrastructure components. The layer collects and links metadata about data origin, processing flows, created structures, derived representations, usage locations, consumers, data exchange at the boundaries of the corporate scope.

The technological foundation of the layer is [DataHub](https://github.com/datahub-project/datahub), an open-source metadata management platform.

The metadata layer answers questions about data origin, loading processes, built structures, downstream dependencies, consuming services, applications, AI scenarios, owners, domains, access policies, governance rules.

In addition, the Metadata Layer acts as an enterprise semantic layer. It links technical platform objects with business entities, domains, glossary, owners, data lineage, contracts, schemas, tags, documentation, execution statuses, runtime metadata, technical observability.

This semantic layer is needed by practitioners.

- A Data Engineer uses it to understand sources, data loading and transformation flows, assets, jobs, dbt models, dlt processes, dependencies.
- A Data Analyst uses it to find prepared data, understand the composition of marts, dimensions, metrics, data lineage.
- A Data Scientist uses it to analyze the lineage of datasets, features, data versions, models, computational artifacts.
- A Data Steward uses it to manage the glossary, owners, domains, descriptions, quality, governance context.
- An AI Engineer uses it to connect MCP resources, prompts, tools, workflows, agents, platform data into a single managed environment.

The same layer is needed by AI systems. AI agents, assistants, MCP services use machine-readable context: what data exists, what it means, how it is related, where it is located, what constraints it has, who owns it, which downstream consumers depend on the result, which tools are available, which MCP capabilities can be invoked, which data is suitable for a specific scenario. Metadata Layer provides this context through the MCP server embedded into DataHub.

Ingestion Sources components extract metadata from connected metadata sources and publish events to the message broker.

Event processors receive metadata change events, Metadata Change Proposal events, from the message broker and send them to the DataHub GMS service.

DataHub GMS validates Metadata Change Proposal events, maps them to the internal DataHub model, performs the initial write of metadata to the Metadata Store based on PostgreSQL. After metadata is persisted, GMS forms change log events, Metadata Change Log events, and publishes them to Kafka.

Next, event processors use Metadata Change Log events to update derived metadata representations. For the graph representation, they extract relationships between objects, data lineage, dependencies, then write graph nodes, relationships, properties to the Graph Store based on Neo4j.

For the search and semantic representation, event processors prepare textual descriptions of metadata objects, request embeddings from AI computation services in the AI layer, then store the received vectors together with search documents in the Search Index based on OpenSearch. This is how the metadata layer forms an index for text and semantic search over objects.

DataHub GMS is the core for processing metadata and requests to it. Requests come from DataHub Frontend and from the MCP Server embedded into DataHub. GMS processes requests to the catalog, metadata objects, lineage, graph relationships, search index.

For semantic search, DataHub GMS accepts a search query, sends the query text to AI computation services in the AI layer, receives the query embedding and uses it to search for relevant objects in OpenSearch. Results are returned to the calling component: DataHub Frontend or the embedded DataHub MCP Server.

DataHub Frontend provides a user interface for working with metadata.

MCP Server provides AI systems with controlled access to metadata, MCP prompts, resources, tools for performing related actions.

Developers extend the metadata layer through additional ingestion components, event processors, MCP resources, MCP tools, MCP prompts, integrations with new platform services. This extension connects new stores, runtime services, pipeline tools, AI components, business applications to the shared semantic scope of the platform.

Access Layer and Identity Provider provide controlled access to the user interface.

Thus, the Metadata Layer creates a foundation for managing company data.

## Diagram objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2 | 3.1 | Metadata Layer | Container | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata. | DataHub |
| 3 | 3.1.1 | DataHub Services | Container | Provides UI, API, metadata graph, ingestion, actions, search, lineage, semantic search, storage, and processing of metadata events. | DataHub, OpenSearch, Neo4j, Kafka, PostgreSQL |
| 4 | 3.1.1.1 | Ingestion Sources | Container | Extracts metadata and publishes MCP events. | Python, DataHub Ingestion Framework (DIF), DataHub Kafka Emitter (DKE) |
| 5 | 3.1.1.1.1 | MySQL ingest source | Component | Extracts MySQL metadata, pushes MCPs. | DIF, SQLAlchemy, PyMySQL, DKE |
| 6 | 3.1.1.1.2 | PostgreSQL ingest source | Component | Extracts PostgreSQL metadata, pushes MCPs. | DIF, SQLAlchemy, psycopg2-binary, DKE |
| 7 | 3.1.1.1.3 | MongoDB ingest source | Component | Extracts MongoDB metadata, pushes MCPs. | DIF, PyMongo, DKE |
| 8 | 3.1.1.1.4 | ClickHouse ingest source | Component | Extracts ClickHouse metadata, pushes MCPs. | DIF, SQLAlchemy, clickhouse-sqlalchemy, DKE |
| 9 | 3.1.1.1.5 | REST API ingest source | Component | Extracts OpenAPI metadata, pushes MCPs. | DIF, OpenAPI parser, DKE |
| 10 | 3.1.1.1.6 | Protobuf metadata emitter | Component | Extracts Protobuf metadata, pushes MCPs. | datahub-protobuf, DataHub Java Emitter, DKE |
| 11 | 3.1.1.1.7 | Iceberg ingest source | Component | Extracts Iceberg metadata, pushes MCPs. | DIF, PyIceberg, DKE |
| 12 | 3.1.1.1.8 | Trino ingest source | Component | Extracts Trino metadata, pushes MCPs. | DIF, SQLAlchemy, trino-sqlalchemy, DKE |
| 13 | 3.1.1.1.9 | Kafka ingest source | Component | Extracts Schema Registry metadata, pushes MCPs. | DIF, confluent-kafka, DKE |
| 14 | 3.1.1.1.10 | DLT ingest source | Component | Extracts dlt metadata, pushes MCPs. | DIF, dlt SDK, DKE |
| 15 | 3.1.1.1.11 | S3 ingest source | Component | Extracts MinIO metadata, pushes MCPs. | DIF, boto3, botocore, DKE |
| 16 | 3.1.1.1.12 | Superset ingest source | Component | Extracts Superset metadata, pushes MCPs. | DIF, requests, sqlglot, DKE |
| 17 | 3.1.1.1.13 | Custom Kubernetes ingest source | Component | Extracts Kubernetes metadata, pushes MCPs. | DIF, Kubernetes Python client, DKE |
| 18 | 3.1.1.1.14 | Elasticsearch ingest source | Component | Extracts OpenSearch metadata, pushes MCPs. | DIF, elasticsearch-py, DKE |
| 19 | 3.1.1.1.15 | Grafana ingest source | Component | Extracts Grafana metadata, pushes MCPs. | DIF, requests, sqlglot, DKE |
| 20 | 3.1.1.2 | Generalized Metadata Service (GMS) | Component | Stores metadata aspects, applies metadata changes, emits MCLs, serves metadata, search and graph queries. | Java, Spring Boot, Rest.li, GraphQL, OpenAPI, Apache Kafka Client, OpenAI REST Client |
| 21 | 3.1.1.3 | Metadata Store | Component | Stores metadata aspects, latest state, versioned records. | PostgreSQL |
| 22 | 3.1.1.4 | Graph Store | Component | Stores lineage graph, entity relationships, traversal indexes. | Neo4j |
| 23 | 3.1.1.5 | Search Index | Component | Stores keyword search indexes, vector search indexes, filtering indexes. | OpenSearch |
| 24 | 3.1.1.6 | DatHub Frontend | Component | Provides web UI for metadata search, discovery, lineage visualization, governance workflows and metadata management. | React, TypeScript |
| 25 | 3.1.1.7 | DataHub Message Broker | Component | Delivers MCPs, MCLs, metadata events, platform events. | Kafka |
| 26 | 3.1.1.8 | Event Processors | Component | Consume MCLs, update search indexes, update graph indexes. | Kafka Consumers, Java |
| 27 | 3.1.2 | DataHub MCP Server | Component | Exposes tools, prompts and resources for agent access to metadata. | FastMCP, DataHub |
| 28 | 3.7 | Artificial Intelligence Layer | Container | Provides secure production runtime environments for AI agents, AI assistants, AI automation, ML/DL/LLM model deployment and computing services, an MCP server, and agentic memory. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models |
| 29 | 3.7.2 | Enterprise AI Agents Runtime | Component | Provides an execution environment for AI agents and AI teams. | Hermes, Paperclip |
| 30 | 3.7.4 | MCP Server | Component | Provides unified access to MCP tools, prompts, and platform resources, applying RBAC validation for agent and user credentials, along with pre- and post-validation chains for requests and response results. | FastMCP |
| 31 | 3.7.5 | Computational Services Runtime | Component | Hosts, executes, proxies ML/DL/LLM/deterministic services. | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy |
| 32 | 3.12 | Access Layer | Container | Provides a unified entry point to platform services and controls network access. | L4–L7 Proxy / Gateway |
| 33 | 3.12.1 | L4–L7 Proxy / Gateway | Component | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation. | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT |
| 34 | 4 | Logging and Monitoring Service | External System | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 35 | 6 | Identity Provider | External System | Authenticates users, issues identity tokens and provides public keys for token validation by platform services. | Keycloak |
| 36 | 7 | Users | Container | Uses data and AI services directly or indirectly. | Uses Web Browser, Mobile / Desktop App, IDE, Git / SSH Clients |
| 37 | 7.2 | Data Engineer | Person | Develops, tests, and maintains ingestion, data pipelines, dbt models, dlt loaders, and orchestration code. | Uses Browser, IDE, Git, SSH |
| 38 | 7.3 | Data Analyst | Person | Analyzes data, writes, submits SQL queries, builds dashboards, reports, validates data marts, metrics, analytical slices. | Uses Browser |
| 39 | 7.4 | Data Scientist | Person | Prepares datasets, performs EDA, experiments, feature engineering, trains and evaluates models. | Uses Browser, IDE, Git, SSH |
| 40 | 7.7 | Data Steward | Person | Manages metadata, glossary, ownership, domains, documentation, data quality, and governance context. | Uses Browser |
| 41 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |
| 42 | DH | Metadata sources | External Container | Provides technical, structural, operational, lineage metadata to DataHub. | External systems |
| 43 | DH-1 | MySQL metadata source | External Container | Provides database metadata. | MySQL |
| 44 | DH-2 | PostgreSQL metadata source | External Container | Provides database metadata. | PostgreSQL |
| 45 | DH-3 | MongoDB metadata source | External Container | Provides database metadata. | MongoDB |
| 46 | DH-4 | ClickHouse metadata source | External Container | Provides database metadata. | ClickHouse |
| 47 | DH-5 | REST API metadata source | External Container | Provides API metadata. | OpenAPI / Swagger |
| 48 | DH-6 | Protobuf metadata source | External Container | Provides schema metadata. | Protobuf |
| 49 | DH-7 | Iceberg metadata source | External Container | Provides table schema, partitioning, property metadata. | Apache Iceberg |
| 50 | DH-8 | Trino metadata source | External Container | Provides catalog, schema, table, view metadata. | Trino |
| 51 | DH-9 | Schema Registry metadata source | External Container | Provides Debezium Avro and Protobuf event schema metadata. | Confluent Schema Registry |
| 52 | DH-10 | DLT metadata source | External Container | Provides data-load metadata for services and databases. | dlt |
| 53 | DH-11 | MinIO metadata source | External Container | Provides bucket, prefix, object metadata. | MinIO, S3 API |
| 54 | DH-12 | Superset metadata source | External Container | Provides dashboard, chart, dataset, lineage metadata. | Apache Superset, REST API |
| 55 | DH-13 | Kubernetes metadata source | External Container | Provides Kubernetes cluster resource metadata. | Kubernetes |
| 56 | DH-14 | OpenSearch metadata source | External Container | Provides index, field, template metadata. | OpenSearch, Elasticsearch-compatible API |
| 57 | DH-15 | Grafana metadata source | External Container | Provides dashboard, panel, data-source metadata. | Grafana |
| 58 | DH-16 | Dagster metadata source | External Container | Provides pipeline lineage metadata. | Dagster, dbt, dlt, dagster-datahub, DataHub Kafka Emitter |


## Diagram relationships

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5.DH1 | 3.1 | Metadata Layer | 17 | Secrets Management System | Retrieval of credentials, tokens and certificates for metadata  ingestion, storage access, Kafka access and API integrations | Vault API / HTTPS |
| 2 | 8.DH1 | 3.1.1.2 | Generalized Metadata Service (GMS) | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 3 | 8.DH2 | 3.7.2 | Enterprise AI Agents Runtime | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 4 | 18 | 3.1.2 | DataHub MCP Server | 3.1.1.2 | Generalized Metadata Service (GMS) | Retrieval and update of metadata for  MCP tools, prompts and resources | GraphQL API / HTTPS, REST API / HTTPS |
| 5 | 67.DH1, 129.DH1 | 3.1 | Metadata Layer | 4 | Logging and Monitoring Service | Sending logs, metrics and component status | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 6 | 68 | 3.7.2 | Enterprise AI Agents Runtime | 3.7.4 | MCP Server | Retrieval of MCP prompts, resources and tools | MCP over HTTPS / SSE, mTLS |
| 7 | 71 | 3.7.4 | MCP Server | 3.1.2 | DataHub MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 8 | 74 | 3.7.4 | MCP Server | 3.7.5 | Computational Services Runtime | Retrieval of inference, LLM responses, computations | Kafka protocol / mTLS |
| 9 | 114 | 3.12.1 | L4–L7 Proxy / Gateway | 3.7.2 | Enterprise AI Agents Runtime | Requests to AI Agent UI, sending user messages and receiving agent responses | HTTPS, WSS |
| 10 | 124.1 | 3.12.1 | L4–L7 Proxy / Gateway | 3.1.1.2 | Generalized Metadata Service (GMS) | Retrieval and update of  metadata content through DataHub UI | GraphQL API / HTTPS, REST API / HTTPS |
| 11 | 124.2 | 3.12.1 | L4–L7 Proxy / Gateway | 3.1.1.6 | DatHub Frontend | Retrieval of DataHub UI | HTTPS |
| 12 | 126 | 3.12.1 | L4–L7 Proxy / Gateway | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 13 | 131 | 7 | Users | 6 | Identity Provider | User authentication and retrieval of identity tokens for access to platform services | OpenID Connect / HTTPS |
| 14 | 135 | 7.2 | Data Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client GitLab, DE Environments, Dagster Control Plane, User ETL, ClickHouse UI, Schema Registry to develop and operate data pipelines, Data Engineering AI Agent for delegated data engineering work | VPN, WSS, DataHub GraphQL and REST APIs, HTTPS |
| 15 | 136 | 7.3 | Data Analyst | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence, SQL Web Client to analyze data and prepare reports, Data Analyst AI Agent for delegated analytical work | VPN, WSS, DataHub GraphQL and REST APIs, HTTPS |
| 16 | 137 | 7.4 | Data Scientist | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client, Jupyter Notebooks to analyze data and prototype models, Data Science AI Agent for delegated data science work | VPN, WSS, DataHub GraphQL and REST APIs, HTTPS |
| 17 | 140 | 7.7 | Data Steward | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with DataHub Services to manage metadata, ownership, documentation, data quality and governance, Data Governance AI Agent for delegated governance work | VPN, WSS, DataHub GraphQL and REST APIs, HTTPS |
| 18 | C1.1 | 3.1.1.2 | Generalized Metadata Service (GMS) | 3.7.5 | Computational Services Runtime | Retrieval of query embeddings from  embedding model for semantic search | OpenAI API / HTTPS |
| 19 | C1.2 | 3.1.1.8 | Event Processors | 3.7.5 | Computational Services Runtime | Retrieval of embeddings from  embedding model for metadata vector indexing | OpenAI API / HTTPS |
| 20 | DH1 | DH-16 | Dagster metadata source | 3.1.1.7 | DataHub Message Broker | Publishing of Metadata Change Proposal events for extracted metadata | Kafka protocol / mTLS |
| 21 | DH2 | 3.1.1.1.1 | MySQL ingest source | DH-1 | MySQL metadata source | Retrieval of metadata for databases, tables, views, columns, data types and profiling results | MySQL protocol / mTLS |
| 22 | DH3 | 3.1.1.1.2 | PostgreSQL ingest source | DH-2 | PostgreSQL metadata source | Retrieval of metadata for databases, schemas, tables, views, columns, data types and profiling results | PostgreSQL wire protocol / mTLS |
| 23 | DH4 | 3.1.1.1.3 | MongoDB ingest source | DH-3 | MongoDB metadata source | Retrieval of metadata for databases, collections, fields and document schemas | MongoDB wire protocol / mTLS |
| 24 | DH5 | 3.1.1.1.4 | ClickHouse ingest source | DH-4 | ClickHouse metadata source | Retrieval of metadata for databases, tables, views, dictionaries, columns and data types | ClickHouse HTTP API / HTTPS, ClickHouse Native Protocol / mTLS |
| 25 | DH6 | 3.1.1.1.5 | REST API ingest source | DH-5 | REST API metadata source | Retrieval of metadata for API specifications, endpoints, operations, request, response schemas | HTTPS, S3 API / HTTPS, Git HTTPS |
| 26 | DH7 | 3.1.1.1.6 | Protobuf metadata emitter | DH-6 | Protobuf metadata source | Retrieval of metadata for gRPC services, methods,  Protobuf messages, fields and types | gRPC / HTTP/2 / mTLS |
| 27 | DH8 | 3.1.1.1.7 | Iceberg ingest source | DH-7 | Iceberg metadata source | Retrieval of metadata for tables, schemas, partitions, snapshots, table properties | Iceberg REST Catalog API / HTTPS, Hive Metastore / Thrift, S3 API / HTTPS |
| 28 | DH9 | 3.1.1.1.8 | Trino ingest source | DH-8 | Trino metadata source | Retrieval of metadata for catalogs, schemas, tables, views, columns, connector relations | Trino HTTP API / HTTPS |
| 29 | DH10 | 3.1.1.1.9 | Kafka ingest source | DH-9 | Schema Registry metadata source | Retrieval of metadata for topics, key schemas, value schemas, schema subjects | Kafka protocol / mTLS, Schema Registry REST API / HTTPS |
| 30 | DH11 | 3.1.1.1.10 | DLT ingest source | DH-10 | DLT metadata source | Retrieval of metadata for pipelines, sources, destinations, datasets | File API |
| 31 | DH12 | 3.1.1.1.11 | S3 ingest source | DH-11 | MinIO metadata source | Retrieval of metadata for buckets, prefixes, objects, object properties | S3 API / HTTPS |
| 32 | DH13 | 3.1.1.1.12 | Superset ingest source | DH-12 | Superset metadata source | Retrieval of metadata for dashboards, charts, datasets, SQL queries | Superset REST API / HTTPS |
| 33 | DH14 | 3.1.1.1.13 | Custom Kubernetes ingest source | DH-13 | Kubernetes metadata source | Retrieval  of metadata for Kubernetes  namespaces, nodes, workloads,pods, services, ingress, labels, annotations and relations | Kubernetes API / HTTPS |
| 34 | DH15 | 3.1.1.1.14 | Elasticsearch ingest source | DH-14 | OpenSearch metadata source | Retrieval of metadata for indexes,  field mappings, templates and aliases | Elasticsearch REST API / HTTPS |
| 35 | DH16 | 3.1.1.1.15 | Grafana ingest source | DH-15 | Grafana metadata source | Retrieval of metadata for dashboards, panels, data sources, panel queries | Grafana HTTP API / HTTPS |
| 36 | DH17 | 3.1.1.1 | Ingestion Sources | 3.1.1.7 | DataHub Message Broker | Publishing of Metadata Change Proposal events for extracted metadata | Kafka protocol / mTLS |
| 37 | DH18 | 3.1.1.2 | Generalized Metadata Service (GMS) | 3.1.1.7 | DataHub Message Broker | Publishing of Metadata Change Log events after metadata changes are applied | Kafka protocol / mTLS |
| 38 | DH19 | 3.1.1.2 | Generalized Metadata Service (GMS) | 3.1.1.3 | Metadata Store | Reading and writing  metadata aspects | PostgreSQL JDBC / mTLS |
| 39 | DH20 | 3.1.1.2 | Generalized Metadata Service (GMS) | 3.1.1.4 | Graph Store | Submission of lineage traversal queries and retrieval of graph traversal results | Neo4j Bolt / mTLS |
| 40 | DH21 | 3.1.1.2 | Generalized Metadata Service (GMS) | 3.1.1.5 | Search Index | Submission of keyword and vector queries,retrieval of semantic search results | OpenSearch REST API / HTTPS |
| 41 | DH22 | 3.1.1.8 | Event Processors | 3.1.1.7 | DataHub Message Broker | Consumption of Metadata Change Proposal events and Metadata Change Log events | Kafka protocol / mTLS |
| 42 | DH23 | 3.1.1.8 | Event Processors | 3.1.1.2 | Generalized Metadata Service (GMS) | Submission of Metadata Change Proposal events for validation,  persistence and change log  emission | REST API / HTTPS |
| 43 | DH24 | 3.1.1.8 | Event Processors | 3.1.1.4 | Graph Store | Writing lineage metadata as graph relationships | Neo4j Bolt / mTLS |
| 44 | DH25 | 3.1.1.8 | Event Processors | 3.1.1.5 | Search Index | Writing metadata entities and vectors for search indexing | OpenSearch REST API / HTTPS |


---

<p align="center"><a href="C3-Overall-Platform-Component-Model">← Back</a> &nbsp;|&nbsp; <a href="C3-Data-Ingestion-Layer">Next →</a></p>