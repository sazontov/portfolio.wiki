<p align="right"><a href="C3-Слой-поставки-данных">РУС</a></p>

This page describes the C3 level of the Data Delivery Layer—the service boundary through which prepared products of the [Data Marts Layer](C3-Data-Marts-Layer) become available to consumers. The layer provides a single access point to analytical and hot marts, search and RAG context, graphs, protected files, streaming events, and data for ultra-fast reads.

A single access point establishes common publication, security, load-limiting, audit, and observability rules. At the same time, each interface matches the nature of its data: SQL requests are transmitted through Trino and ClickHouse protocols, search through the OpenSearch REST API, graph queries through Bolt, objects through the S3 API, streaming events through Kafka, and in-memory data operations through Webdis and Redis.

## Architectural Diagram

[![C3 Data Delivery Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DDL-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DDL-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DDL-C3.svg)

## Purpose and Layer Boundaries

The Data Delivery Layer connects prepared representations to four classes of consumers:

- users work with data through BI, SQL clients, Jupyter Notebooks, and the search, graph, and file interfaces of the [Analytical Tools Layer](C3-Analytical-Tools-Layer);
- specialists in the [Data & AI Lab](C3-Data-&-AI-Lab) extract authorized production data through User ETL into isolated sandboxes;
- external business applications access published interfaces through the [Access Layer](C3-Access-Layer);
- agents and assistants obtain governed access to the same data products through [MCP Server](C3-MCP-Server) capabilities.

The Data Marts Layer prepares, calculates, and stores the marts. The Data Delivery Layer accepts a consumer request, applies publication rules and service limits, routes the request to the appropriate store, and returns the authorized result. Data remains in specialized mart stores, while delivery services form a governed boundary above them.

The Access Layer and the Data Delivery Layer address related but distinct concerns. The Access Layer serves as the external network entry point: it terminates TLS, validates JWTs, routes connections, and protects the platform at L4–L7. The Data Delivery Layer publishes a specific data contract, selects the target store, restricts permitted operations, and controls the load placed on data-serving components.

## Data Delivery Contract

Each published product receives a contract that can be consumed by an application or tool. The contract includes:

- the interface address or Kafka topic name;
- the protocol and authentication method;
- the request and response schema or event schema;
- permitted operations;
- RBAC rules and attribute-based constraints;
- freshness and latency requirements;
- execution-time, response-size, request-rate, and concurrency limits;
- versioning, audit, and error-handling rules.

This contract decouples the consumer from the physical location of the data. A mart store can be moved, a cluster can be scaled, or an internal route can be changed without modifying the user scenario as long as the published interface remains stable.

## Technology Foundation

### Envoy as the Service Boundary

Envoy is used for analytical, hot, search, graph, and file data APIs. It accepts a secure connection, selects the target service, balances requests across service instances, and applies timeouts, limits, retry policies, and circuit breaking. Envoy filters support [JWT validation](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/jwt_authn_filter), [RBAC for HTTP requests](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rbac_filter), and [request rate limiting](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rate_limit_filter).

The proxy preserves the native protocol of the target system. Trino Client Protocol, ClickHouse HTTP Interface, OpenSearch REST API, and S3 API operate over HTTPS; Bolt, Kafka Protocol, and RESP are protected with TLS. This model preserves compatibility with standard drivers, BI tools, SDKs, and existing applications.

### Webdis for In-Memory Data

Webdis provides an HTTP/JSON interface to Redis and translates permitted operations into Redis Protocol. The interface is published to consumers through Envoy over HTTPS, while the Redis connection uses a dedicated service account and RESP/TLS. Webdis ACLs restrict the available command set by client profile. [Webdis configuration](https://github.com/nicolasff/webdis) supports allowlists and denylists of commands, Redis username/password authentication, and access profiles.

The HTTP interface is intended for reading precomputed keys, JSON documents, TTL values, and search results. Administration, bulk deletion, and arbitrary execution commands are excluded from the published profile.

### Kafka for Streaming Delivery

Kafka supports asynchronous delivery of enriched events. Partitions provide scalability and ordering within a key, consumer groups distribute processing across application instances, and stored offsets allow reading to resume and events to be replayed. Unlike a synchronous API, a consumer can receive events independently of the temporary availability of its handler.

Connections use Kafka Protocol/TLS. Client identity is established through mTLS or SASL, while [Kafka ACLs](https://kafka.apache.org/43/security/authorization-and-acls/) define operations on topics, consumer groups, and other cluster resources.

## Access Security Model

Data protection is applied consistently at the network, application, and data levels.

### Identity and Trusted Context Propagation

Keycloak authenticates a user or application and issues a JWT. The Access Layer obtains public keys through JWKS/HTTPS and validates the token signature, issuer, audience, and expiration. Service-to-service connections use mTLS and a separate technical identity.

After validation, trusted context is passed to the Data Delivery Layer: the subject identifier, roles, groups, and authorized attributes. Incoming headers carrying such context are stripped at the boundary and regenerated after JWT validation. Internal connections are protected with TLS/mTLS, enabling the target service to distinguish validated context from data supplied by the client.

### RBAC and ABAC

RBAC determines whether a role may access a data product and perform an operation: read an analytical mart, search documents, retrieve an object, consume a topic, or read a defined key space.

ABAC refines the decision using attributes of the subject, request, and resource. Rules may use organization or tenant, data domain, processing purpose, sensitivity class, consent status, environment, and client application type. Attributes are taken from validated claims, product metadata, and request parameters.

The decision is enforced at two boundaries:

1. the API or Kafka authorizer verifies access to the published capability and restricts the operation;
2. the target store applies its own policies to tables, rows, columns, documents, fields, objects, topics, or keys.

Repeated enforcement in the store preserves protection in the event of a routing error or a direct service connection within the platform.

### Fine-Grained Access by Data Type

**Analytical marts.** Trino routes requests to Apache Iceberg and applies Apache Ranger policies. [Ranger access control for Trino](https://trino.io/docs/current/security/ranger-access-control.html) supports permissions for catalog, schema, table, and column, dynamic row filters, column masking, and audit. A role grants access to a set of marts, while row filters and masks are evaluated for the specific user or group.

**Hot marts.** ClickHouse uses users and roles, privileges for database, table, and column, `ROW POLICY`, settings profiles, and quotas. These mechanisms are described in the [ClickHouse access control documentation](https://clickhouse.com/docs/operations/access-rights). Row policies restrict operational records, column privileges define available attributes, and [`MASKING POLICY`](https://clickhouse.com/docs/sql-reference/statements/create/masking-policy) dynamically transforms sensitive values for assigned users and roles.

**Search and RAG.** OpenSearch maps backend roles to cluster and index permissions. [Document-Level Security](https://docs.opensearch.org/latest/security/access-control/document-level-security/) filters accessible documents, [Field-Level Security](https://docs.opensearch.org/latest/security/access-control/field-level-security/) restricts fields, and [field masking](https://docs.opensearch.org/latest/security/access-control/field-masking/) replaces sensitive string values with a cryptographic hash. Search and RAG requests receive only the context available to the calling subject.

**Graph marts.** In the open-source configuration, the Neo4j Community Graph Marts API publishes a secure Bolt/TLS channel only to identified platform services. The required domain granularity is enforced before entering this channel: an MCP capability or business application API selects an authorized graph operation and generates parameterized Cypher from a controlled template. The template restricts root entities, traversal depth, node and relationship types, returned properties, and query complexity. Trusted analytical tools operate in an isolated environment with a separate technical identity and a dedicated data projection. This approach accounts for the [Neo4j Community Edition user model](https://neo4j.com/docs/operations-manual/current/authentication-authorization/manage-users/) and places subgraph-level access control at the application boundary.

**Protected files.** MinIO applies S3-compatible policies to actions, buckets, prefixes, and objects. Application access uses temporary credentials obtained through [MinIO STS and OIDC](https://github.com/minio/minio/blob/master/docs/sts/web-identity.md). Product policy and processing metadata determine the key of the permitted version—original or anonymized—after which the Secure File Store API sends the S3 request to MinIO. The process for creating an anonymized copy is described in [C3 File Anonymization Service](C3-File-Anonymization-Service). Objects are encrypted at rest, and keys are managed through KMS/Vault; the corresponding mechanism is described in the [MinIO KMS documentation](https://github.com/minio/minio/blob/master/docs/kms/README.md).

**Streaming events.** Kafka ACLs permit `READ`, `DESCRIBE`, and use of a specific consumer group for a given topic. Authorization granularity corresponds to Kafka resources, so different access scopes are published through separate topics or prepared event projections. Sensitive fields are removed or masked before publication.

**In-memory data.** Webdis restricts HTTP commands, while [Redis ACLs](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/) define permitted commands, key patterns, and Pub/Sub channels. Each application receives its own Redis user and authorized key prefix; a read-only profile receives only read commands. Values are prepared in the Data Marts Layer in a form already authorized for the specific scenario.

### Masking on Delivery

Masking is applied before the result is serialized for the consumer. SQL data uses row filters and column masks in Trino/Ranger and ClickHouse; OpenSearch uses DLS, FLS, and field masking. Graphs, Kafka, and Redis publish projections containing only permitted properties, fields, and keys. File delivery selects an anonymized object version or denies access according to policy.

TLS protects the transmission channel, while masking restricts the content of the response. These mechanisms are applied together.

## Load Management and Consumer Isolation

The Data Delivery Layer uses dedicated execution resources, so growth in the number of users and applications is managed independently of mart-building processes. Envoy distributes requests across instances, limits connections and concurrent requests, and sets timeouts, circuit breakers, and rate limits for each route and consumer class.

Limits continue in the target system:

- [Trino resource groups](https://trino.io/docs/current/admin/resource-groups.html) define queues, concurrency, and compute-resource shares for BI, the lab, external applications, and MCP;
- ClickHouse uses quotas, query-complexity limits, and workload scheduling;
- Kafka distributes reads through consumer groups and limits client throughput;
- Redis restricts commands and key spaces, while TTL controls the lifetime of prepared values;
- S3 delivery uses streaming and ranged reads for large objects.

Result limits, pagination, maximum graph traversal depth, the number of search matches, and RAG context size are part of the contract for each interface. These constraints protect mart stores from unbounded requests and provide predictable latency for different service classes.

## Basic Delivery Pipelines

### 1. Analytical Data Delivery

**Flow:** consumer → Analytical Data Marts API → Trino → Analytical Data Marts → consumer.

The consumer sends an SQL request through Trino Client Protocol/HTTPS or through JDBC, which uses the same HTTP protocol. The API validates the route, applies limits, and forwards the request to Trino. Trino performs Ranger authorization, reads authorized Apache Iceberg tables, applies row filters and column masking, and returns result pages. Large requests enter a dedicated resource group where queuing and concurrency are managed.

This pipeline serves BI, interactive SQL, notebooks, User ETL, external analytical services, and governed MCP requests.

### 2. Hot Analytical Data Delivery

**Flow:** consumer → Hot Marts API → ClickHouse → Hot Storage → consumer.

A request arrives through ClickHouse HTTP Interface/HTTPS or JDBC. ClickHouse selects a denormalized event table, aggregate, or operational snapshot and applies the role, `ROW POLICY`, column privileges, and quota. The result is streamed back, while duration, read volume, and row count are limited by the request profile.

The channel is intended for time series, event analytics, operational dashboards, and low-latency BI scenarios.

### 3. Search and RAG Context Delivery

**Flow:** consumer → Search & RAG API → OpenSearch → Search & RAG Store → consumer.

The client sends a full-text, filtered, vector, or hybrid request through OpenSearch REST API/HTTPS. User context is mapped to an OpenSearch role; DLS restricts the document set, FLS restricts fields, and field masking restricts sensitive values. The API limits the number of results, fragment size, and context volume.

Search applications receive documents and profiles, while MCP Server receives authorized fragments, entities, relationships, and provenance metadata for subsequent RAG inference.

### 4. Graph Data Delivery

**Flow:** consumer → Graph Marts API → Neo4j → Graph Store → consumer.

The consumer selects a published graph operation. The calling service verifies the access scope and generates parameterized Cypher with an authorized root entity, traversal types, traversal depth, and returned-property set. Graph Marts API sends the request to Neo4j through Bolt/TLS, and the projection produced by the query is returned as entities, relationships, paths, or aggregates.

The pipeline supports Profile 360 analysis, multi-hop relationships, network patterns, and contextual search for AI agents.

### 5. Protected File Delivery

**Flow:** consumer → Secure File Store API → MinIO → Secure File Store → consumer.

The consumer requests an object or metadata through S3 API/HTTPS. Application policy maps the subject, processing purpose, and object identifier and selects the key of the permitted version. Secure File Store API forwards the request to MinIO, where the S3 policy revalidates the action and resource. The object is returned as a stream, while the read operation, version, volume, and outcome are recorded in the access log.

### 6. In-Memory Data Delivery

**Flow:** application → In-Memory Store API → Webdis → Redis → application.

The application requests a prepared value, JSON document, TTL, or search result. Webdis accepts the HTTP/JSON call, verifies that the command is permitted, and uses a service Redis identity. Redis ACL verifies the command and key prefix, after which the value is returned to the application.

The channel serves ultra-fast profile and reference-data reads where the request set is predefined and does not require analytical SQL.

### 7. Streaming Delivery of Enriched Events

**Flow:** Stream Enrichment Processor → Streaming Delivery Topics → application consumer group.

Stream Enrichment Processor publishes a prepared event to Kafka over a secure connection. The event schema and key define the contract and partitioning. The application authenticates, obtains `READ` permission for the topic and its consumer group, reads the event, and commits the offset after processing. Re-reading starts from the stored position within the retention policy.

The stream is used by external applications, User ETL, and platform services that need to receive changes without periodically polling an API.

## Layer Usage by Different Consumers

### Analytical Applications

A user signs in to an analytical application through the Access Layer. The tool uses the user context or its own delegated identity to access an authorized delivery API. BI receives analytical and hot data, an SQL client receives governed SQL access, and a notebook receives selected SQL, search, graph, and file products. The user interface and data delivery scale independently.

### Data & AI Lab

User ETL implemented with [Apache NiFi](https://nifi.apache.org/docs/nifi-docs/html/user-guide.html) reads only published production products and transfers them into an isolated sandbox. The NiFi flow records the source, route, and transfer outcome in data provenance. Each process is assigned a service identity, a list of authorized marts or objects, an extraction period, and limits. The experiment receives reproducible input, while production mart stores retain control over extraction volume and frequency.

### External Applications

An external application establishes a TLS/mTLS connection to the Access Layer and presents a JWT or technical identity. The gateway validates the request and routes it to the selected Data Delivery Layer interface. The application receives only the published contract: a synchronous API, protected object, in-memory value, or Kafka topic. Internal addresses of mart stores remain inside the platform network.

### AI Agents and Assistants

MCP Server accesses the same APIs under user-agent context. The Data Delivery Layer applies data policies after authorization for the MCP capability has been verified, so the agent receives the same authorized slice available to the user in an analytical application. The purpose of this integration is to provide a unified data-access model for human and agent consumers.

## Secrets, Audit, and Observability

Service credentials, certificates, and access keys are retrieved from HashiCorp Vault through Vault API/HTTPS and issued to individual components with the minimum required permissions. Secret rotation does not require a change to the client contract.

Envoy, Webdis, Kafka, and mart stores send logs, metrics, and component status to the Logging and Monitoring Service. For a synchronous request, the correlation ID, subject, interface, operation, result code, latency, response size, and target service are recorded. For Kafka, consumer group lag, publication and read rates, deserialization errors, and reprocessing are monitored.

Request text, key values, and document and file contents are logged according to the sensitivity policy. Metrics remain operationally useful without transferring personal data into the monitoring system.

## Conclusion

The Data Delivery Layer forms a unified governed boundary between prepared marts and their consumers. Envoy serves synchronous native interfaces, Webdis publishes controlled HTTP access to Redis, and Kafka delivers enriched events. The Access Layer protects the external entry point, while the Data Delivery Layer applies the product contract, load constraints, and data policies down to rows, columns, documents, fields, objects, topics, and keys.

Separating mart calculation from delivery provides each consumer class with its own resources, quotas, and service level. Analytical applications, lab ETL processes, external systems, and AI agents receive prepared data through consistently observable and controlled mechanisms.

## Diagram Objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2 | 3.5 | Data Marts Layer | Container | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 3 | 3.5.4 | Analytical Data Marts | Component | Stores prepared analytical data. | Apache Iceberg, S3/MinIO, Hive Metastore, Trino |
| 4 | 3.5.9 | In-Memory Store | Component | Stores data for low-latency access. | Redis |
| 5 | 3.5.10 | Stream Enrichment Processor | Component | Enriches events with data mart attributes. | Apache Flink |
| 6 | 3.5.11 | Hot Storage | Component | Stores events from Kafka and hot data from Iceberg. | ClickHouse |
| 7 | 3.5.14 | Search & RAG Store | Component | Stores online profiles, search documents, RAG indexes, chunks, embeddings, metadata, graph relations, and geo indexes. | OpenSearch |
| 8 | 3.5.16 | Graph Store | Component | Stores data as a native graph structure. | Neo4j |
| 9 | 3.5.17 | Secure File Store | Component | Stores original and anonymized files, metadata and processing tags. | MinIO/S3, bucket encryption |
| 10 | 3.7 | Artificial Intelligence Layer | Container | Provides secure production runtime environments for AI agents, AI assistants, AI automation, ML/DL/LLM model deployment and computing services, an MCP server, and agentic memory. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models |
| 11 | 3.7.4 | MCP Server | Container | Provides unified access to MCP tools, prompts, and platform resources, applying RBAC validation for agent and user credentials, along with pre- and post-validation chains for requests and response results. | FastMCP |
| 12 | 3.8 | Data Delivery Layer | Container | Provides reverse-proxy APIs, cache access, streaming topics for controlled data delivery to consumers. | Envoy, Webdis, Kafka |
| 13 | 3.8.1 | Analytical Data Marts API | Component | Proxies requests to analytical marts. | Envoy |
| 14 | 3.8.2 | In-Memory Store API | Component | Provides HTTP access to cache records. | Webdis |
| 15 | 3.8.3 | Streaming Delivery Topics | Component | Stores and delivers streaming data. | Kafka |
| 16 | 3.8.4 | Hot Marts API | Component | Proxies requests to hot analytical data. | Envoy |
| 17 | 3.8.5 | Search & RAG API | Component | Proxies requests to search and RAG context. | Envoy |
| 18 | 3.8.6 | Graph Marts API | Component | Proxies requests to graph data. | Envoy |
| 19 | 3.8.7 | Secure File Store API | Component | Proxies requests to files. | Envoy |
| 20 | 3.9 | Analytical Tools Layer | Container | Provides tools for dashboards, SQL, notebooks, graph analysis, search and object storage browsing. | Apache Superset, CloudBeaver, JupyterHub, Neo4j Browser, OpenSearch Dashboards, OpenMaxIO Object Browser |
| 21 | 3.9.1 | Business Intelligence | Component | Provides dashboards, reports, metrics and OLAP analysis. | Apache Superset |
| 22 | 3.9.2 | SQL Web Client | Component | Provides browser-based SQL querying and data exploration. | CloudBeaver |
| 23 | 3.9.3 | Jupyter Notebooks | Component | Provides notebook-based interactive analysis. | JupyterHub |
| 24 | 3.9.4 | Search & RAG Web Client | Component | Provides search, index inspection and RAG context analysis. | OpenSearch Dashboards |
| 25 | 3.9.5 | Graph Web Client | Component | Provides graph analytics and visualization. | Neo4j Browser |
| 26 | 3.9.6 | Object Storage Web Client | Component | Provides object storage access and operations. | OpenMaxIO Object Browser |
| 27 | 3.10 | Data & AI Lab | Container | Provides DE/ML/AI lifecycles. | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks |
| 28 | 3.10.1 | User ETL | Component | Loads data from production layers into sandboxes. | Apache NiFi |
| 29 | 3.12 | Access Layer | Container | Provides a unified entry point to platform services and controls network access. | L4–L7 Proxy / Gateway |
| 30 | 3.12.1 | L4–L7 Proxy / Gateway | Component | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation. | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT |
| 31 | 4 | Logging and Monitoring Service | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 32 | 6 | Identity Provider | External System | Authenticates users, issues identity tokens and provides public keys for token validation by platform services. | Keycloak |
| 33 | 7 | Users | Container | Uses data and AI services directly or indirectly. | Uses Web Browser, Mobile / Desktop App, IDE, Git / SSH Clients |
| 34 | 7.DD | User | Person | Uses company and platform services. | Uses Web Browser, Mobile App, IDE, Git, SSH |
| 35 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |
| 36 | DDEP | External application | External System | Uses platform data. | Frontend Services, Backend Services |


## Diagram Relationships

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Retrieval of access secrets for platform services | Vault API / HTTPS |
| 2 | 8, 126 | 3 | Enterprise Data, ML and AI Platform | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 3 | 55 | 3.5.10 | Stream Enrichment Processor | 3.8.3 | Streaming Delivery Topics | Publishes enriched events | Kafka protocol / mTLS |
| 4 | 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Sending platform logs, metrics and component status | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 5 | 70.1 | 3.7.4 | MCP Server | 3.8.1 | Analytical Data Marts API | Sends metadata and analytical SQL requests, receives query results | Trino Client Protocol / HTTPS |
| 6 | 70.3 | 3.7.4 | MCP Server | 3.8.4 | Hot Marts API | Sends schema metadata and analytical SQL requests, receives schemas, query status and query results | ClickHouse / HTTPS |
| 7 | 70.4 | 3.7.4 | MCP Server | 3.8.3 | Streaming Delivery Topics | Sends topic and message operation requests, receives topic metadata, messages and operation results | Kafka protocol / mTLS |
| 8 | 70.5 | 3.7.4 | MCP Server | 3.8.2 | In-Memory Store API | Sends key-value, JSON, TTL and vector search requests, receives values, metadata and search results | RESP / mTLS |
| 9 | 70.6, 70.7 | 3.7.4 | MCP Server | 3.8.5 | Search & RAG API | Sends index, search requests, receives indexing  status and search results | OpenSearch REST API / HTTPS |
| 10 | 70.8 | 3.7.4 | MCP Server | 3.8.6 | Graph Marts API | Sends graph traversal and Cypher requests, receives entities, relationships, paths and query results | Bolt / mTLS |
| 11 | 70.9 | 3.7.4 | MCP Server | 3.8.7 | Secure File Store API | Sends bucket, object and metadata requests, receives object data, metadata and operation results | S3 API / HTTPS |
| 12 | 76 | 3.8.1 | Analytical Data Marts API | 3.5.4 | Analytical Data Marts | Retrieval of business data, reference data, and dimensions | Trino Client REST API / HTTPS |
| 13 | 77 | 3.8.2 | In-Memory Store API | 3.5.9 | In-Memory Store | Retrieves cache records | RESP/mTLS |
| 14 | 78 | 3.8.4 | Hot Marts API | 3.5.11 | Hot Storage | Retrieval of events, aggregates, and operational snapshots | ClickHouse / HTTPS |
| 15 | 79 | 3.8.5 | Search & RAG API | 3.5.14 | Search & RAG Store | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 16 | 80 | 3.8.6 | Graph Marts API | 3.5.16 | Graph Store | Retrieves graph data | Bolt / mTLS |
| 17 | 81 | 3.8.7 | Secure File Store API | 3.5.17 | Secure File Store | Retrieves protected objects | S3 API / HTTPS |
| 18 | 83.1 | 3.9.1 | Business Intelligence | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino Client Protocol / HTTPS |
| 19 | 83.2 | 3.9.1 | Business Intelligence | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse HTTPS |
| 20 | 83.3 | 3.9.2 | SQL Web Client | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino JDBC / HTTPS |
| 21 | 83.4 | 3.9.2 | SQL Web Client | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse JDBC / HTTPS |
| 22 | 83.5 | 3.9.3 | Jupyter Notebooks | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino Client Protocol / HTTPS |
| 23 | 83.6 | 3.9.3 | Jupyter Notebooks | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse HTTPS |
| 24 | 83.7 | 3.9.3 | Jupyter Notebooks | 3.8.5 | Search & RAG API | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 25 | 83.8 | 3.9.3 | Jupyter Notebooks | 3.8.6 | Graph Marts API | Retrieves graph data | Bolt / mTLS |
| 26 | 83.9 | 3.9.3 | Jupyter Notebooks | 3.8.7 | Secure File Store API | Retrieves protected objects | S3 API / HTTPS |
| 27 | 83.10 | 3.9.4 | Search & RAG Web Client | 3.8.5 | Search & RAG API | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 28 | 83.11 | 3.9.5 | Graph Web Client | 3.8.6 | Graph Marts API | Retrieves graph data | Bolt / mTLS |
| 29 | 83.12 | 3.9.6 | Object Storage Web Client | 3.8.7 | Secure File Store API | Retrieves protected objects | S3 API / HTTPS |
| 30 | 86.1 | 3.10.1 | User ETL | 3.8.6 | Graph Marts API | Retrieves graph data | Bolt / mTLS |
| 31 | 86.2 | 3.10.1 | User ETL | 3.8.7 | Secure File Store API | Retrieves protected objects | S3 API / HTTPS |
| 32 | 86.3 | 3.10.1 | User ETL | 3.8.3 | Streaming Delivery Topics | Comsumes enriched events | Kafka protocol / mTLS |
| 33 | 86.4 | 3.10.1 | User ETL | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino JDBC / HTTPS |
| 34 | 86.5 | 3.10.1 | User ETL | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse JDBC / HTTPS |
| 35 | 86.6 | 3.10.1 | User ETL | 3.8.5 | Search & RAG API | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 36 | 117.1 | 3.12.1 | L4–L7 Proxy / Gateway | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino Client Protocol / HTTPS |
| 37 | 117.2 | 3.12.1 | L4–L7 Proxy / Gateway | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse HTTPS |
| 38 | 117.3 | 3.12.1 | L4–L7 Proxy / Gateway | 3.8.5 | Search & RAG API | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 39 | 117.4 | 3.12.1 | L4–L7 Proxy / Gateway | 3.8.6 | Graph Marts API | Retrieves graph data | Bolt / mTLS |
| 40 | 117.5 | 3.12.1 | L4–L7 Proxy / Gateway | 3.8.7 | Secure File Store API | Retrieves protected objects | S3 API / HTTPS |
| 41 | 117.6 | 3.12.1 | L4–L7 Proxy / Gateway | 3.8.3 | Streaming Delivery Topics | Comsumes enriched events | Kafka protocol / mTLS |
| 42 | 117.7 | 3.12.1 | L4–L7 Proxy / Gateway | 3.8.2 | In-Memory Store API | Retrieves cache records | RESP/mTLS |
| 43 | 118 | 3.12.1 | L4–L7 Proxy / Gateway | 3.9 | Analytical Tools Layer | Retrieves Apache Superset, CloudBeaver,  JupyterHub, OpenSearch Dashboards, Neo4j Browser, OpenMaxIO Object Browser UI;  analytical, search and RAG, graph, hot  analytical, file store, secure file store data | Superset, Jupyter, OpenSearch REST API/HTTPS, CloudBeaver GraphQL API/HTTPS,  Jupyter, Bolt WSS, HTTPS |
| 44 | 131 | 7 | Users | 6 | Identity Provider | User authentication and retrieval of identity tokens for access to platform services | OpenID Connect / HTTPS |
| 45 | DD.1 | 7.DD | User | DDEP | External application | Exchanges data with External application | HTTPS |
| 46 | DD.2 | 7.DD | User | 3.12.1 | L4–L7 Proxy / Gateway | Exchanges data with Analytical Tools | Superset, Jupyter, OpenSearch REST API/HTTPS, CloudBeaver GraphQL API/HTTPS, Jupyter, Bolt, WSS, HTTPS |
| 47 | DD.3 | DDEP | External application | 3.12.1 | L4–L7 Proxy / Gateway | Retrieves platform data | REST API, HTTPS, Kafka protocol, mTLS |


---

<p align="center"><a href="MedIntegra-AI-Products">← Back</a> &nbsp;|&nbsp; <a href="C3-Analytical-Tools-Layer">Next →</a></p>
