<p align="right"><a href="C3-Слой-аналитических-инструментов">РУС</a></p>

The Analytical Tools Layer provides users with working interfaces to prepared platform data. Business users receive dashboards and reports, analysts receive interactive SQL, and data and AI specialists receive notebooks and specialized tools for exploring search, graph, and object data.

The layer supports two operating modes. Production marts are available through governed interfaces of the [Data Delivery Layer](C3-Data-Delivery-Layer), while experimental data is accessed directly in isolated sandboxes of the [Data & AI Lab](C3-Data-&-AI-Lab). This separation preserves consistent access rules for production data while providing specialists with an environment for analysis, hypothesis testing, and development.

## Architectural Diagram

[![C3 Analytical Tools Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ATL-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ATL-C3.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ATL-C3.svg)

## Purpose and Layer Boundaries

The layer maps each user work pattern to an appropriate data representation:

- metrics, reports, and recurring analysis are performed in the BI interface;
- ad hoc queries and data validation are performed in a browser-based SQL client;
- programmatic analysis, exploratory calculations, and prototyping are performed in notebooks;
- full-text and vector search and the exploration of RAG context, graphs, and files are performed in specialized web clients.

The tools do not change the meaning of published data products. Business terms, metric composition, granularity, and quality rules are defined in the [Data Marts Layer](C3-Data-Marts-Layer), while the delivery contract defines permitted operations, protocol, limits, and service level. The Analytical Tools Layer constructs the request, propagates user context, and presents the authorized result in a form suitable for analysis.

Production and experimental sources are registered as separate connections. They have separate addresses, identities, permissions, limits, and access logs. A connection to a production mart provides read access by default, while a project role in its own sandbox may create and modify tables, indexes, graphs, collections, and objects.

## Analytical Work Modes

### Production Data Analysis

Production data is obtained only from published marts. An analytical tool accesses the appropriate Data Delivery Layer interface: Trino SQL marts, ClickHouse hot data, the OpenSearch search and RAG representation, a graph projection, or protected objects. The user works with a stable contract, while the physical location and scaling of the store remain hidden behind the service boundary.

This mode is intended for reproducible analytics and decision-making. Requests operate on governed metrics and reference data, while access policies are applied consistently to dashboards, SQL sessions, and notebooks. Exporting a result, copying data, and reading a protected file are treated as separate permissions rather than automatic consequences of the right to open the tool.

### Sandbox Analysis and Development

A sandbox contains project data, experimental datasets, and development artifacts. An SQL client, notebook, or specialized web client connects to a dedicated Trino, ClickHouse, OpenSearch, Neo4j, MongoDB, or S3 space. Permissions are restricted to the project, while compute resources are constrained by environment quotas and limits.

A user can explore data, create temporary views, test queries, and prototype a consumption method. The result of such an experiment becomes the basis for changing code, the data model, or a production pipeline in the Data & AI Lab. Objects are not transferred automatically from a sandbox to a production mart: publication proceeds through versioning, validation, and a governed deployment process.

## Technology Foundation

### Business Analytics in Apache Superset

[Apache Superset](https://superset.apache.org/) is used for dashboards, reports, visual exploration, and OLAP analysis. In Superset, a source is represented as a dataset over which dimensions, calculated metrics, charts, and dashboards are defined. A business user works with a published model without recreating technical joins and formulas in every report.

The choice of Superset is consistent with the platform’s open-source approach and separates the visualization layer from the compute engines. Heavy joins, filtering, and aggregation are performed in Trino or ClickHouse, while Superset manages the analytical representation and user interaction.

The [Superset security model](https://superset.apache.org/admin-docs/security/) includes roles, permissions for application functions, access to databases and datasets, and Row Level Security. In the platform architecture, Superset roles restrict access to dashboards, charts, and datasets, while final row filters and column masking are reapplied by the data source. This principle avoids making data protection dependent only on BI interface configuration.

### Interactive SQL in CloudBeaver

[CloudBeaver Community](https://dbeaver.com/docs/cloudbeaver/) provides a browser-based SQL Editor, catalog and schema navigation, metadata browsing, and a tabular result view. Users can save and rerun SQL scripts without installing a desktop client. Connections to Trino and ClickHouse are separated into production and sandbox profiles.

Production connections allow only operations defined by the mart contract. In a sandbox, the available SQL operations are determined by the project role. CloudBeaver manages user and team access to connections and separately restricts SQL execution, editing, import, export, and data copying. [Connection permissions](https://dbeaver.com/docs/cloudbeaver/Create-Connection/#manage-access-permissions) are supported in Community Edition.

An authenticated identity can be propagated from a trusted reverse proxy; the corresponding capability is [configured in CloudBeaver Community](https://dbeaver.com/docs/cloudbeaver/Reverse-proxy-header-authentication/). The Access Layer removes incoming user identity headers and recreates them only after JWT validation, so the client cannot assign itself another role or team. Permissions for catalogs, schemas, tables, rows, and columns remain in Trino, ClickHouse, and Data Delivery Layer policies.

### Programmatic Analysis in JupyterHub

[JupyterHub](https://jupyterhub.readthedocs.io/) creates a separate notebook server for each user and provides a governed environment for Python, SQL, and other languages. A notebook combines code, queries, explanations, visualizations, and execution results, making it suitable for exploratory analysis, data-quality validation, statistical experiments, and algorithm prototyping.

In Kubernetes, the user server runs in a separate Pod with a defined image, ServiceAccount, CPU and memory limits, volumes, and network policy. JupyterHub creates and routes these servers, while its [RBAC scopes](https://jupyterhub.readthedocs.io/en/latest/rbac/scopes.html) restrict access to users, groups, services, servers, and the Hub API. Notebook access to data is configured separately through a user or delegated identity, authorized Data Delivery Layer endpoints, and project sandbox credentials.

Kubernetes NetworkPolicy restricts the network destinations available to a user Pod. A production profile can access only published data services, while a sandbox profile can access the resources assigned to its project. The `singleuser.networkPolicy` parameters and resource settings are part of the official [Zero to JupyterHub](https://z2jh.jupyter.org/en/latest/resources/reference.html) configuration.

### Specialized Data Exploration

**Search and RAG.** [OpenSearch Dashboards](https://docs.opensearch.org/latest/dashboards/) is used for interactive search, filtering, aggregation, and inspection of documents, chunks, embeddings, and RAG metadata. The Discover application shows fields, matching documents, and their distribution over time, while visualizations help analyze index quality and composition. For production search, the web client accesses Search & RAG API; for development, it accesses OpenSearch Sandbox. The index-building architecture is described in [C3 Search & RAG Builder](C3-Search-&-RAG-Builder).

**Graph analysis.** [Neo4j Browser](https://github.com/neo4j/neo4j-browser) provides a Cypher console and a visual representation of nodes, relationships, and paths. In production mode, users explore a published graph projection through Graph Marts API, while unrestricted modeling is performed in a separate Neo4j Sandbox. In the selected Neo4j Community configuration, users have administrative privileges within an instance, so the unit of isolation is a separate sandbox or dedicated projection, service identity, network rules, and a governed Graph Marts API boundary. User credentials for the shared production instance are not distributed.

**Object data.** [OpenMaxIO Object Browser](https://github.com/OpenMaxIO/openmaxio-object-browser) provides a web interface to S3-compatible storage: bucket and prefix navigation, metadata viewing, and object upload and retrieval. For the production Secure File Store, authorization is determined by the API policy and the object’s S3 policy; S3 Sandbox uses a separate project account and bucket or prefix. The interface receives only the operations and objects permitted to the associated technical identity.

## Security Model

### Authentication and Trusted Identity Propagation

The user authenticates with Identity Provider through OpenID Connect and receives a JWT. The [Access Layer](C3-Access-Layer) accepts only secure connections, validates the token signature and expiration through JWKS, terminates TLS, and routes the request to the selected analytical tool. The internal route from the gateway to the application is protected with TLS or mTLS.

Depending on product capabilities, the tool either performs the OIDC/OAuth flow itself or accepts identity from a trusted gateway. In the latter case, the gateway removes external identity headers and adds validated user, group, and role values. Service credentials for data sources are issued from Secrets Management System and are not exposed to the user.

### Three Authorization Levels

Authorization is applied sequentially at three levels:

1. **Application access.** The Access Layer verifies the right to open a BI, SQL, notebook, search, graph, or object interface.
2. **Tool capability access.** Local RBAC governs dashboards, datasets, connections, notebooks, workspaces, saved queries, export, and administrative functions.
3. **Data access.** The Data Delivery Layer and the target store validate the data product and permitted operation down to a row, column, document, field, graph projection, bucket, prefix, or object.

RBAC maps Identity Provider groups to stable roles such as dashboard consumer, report author, SQL analyst, or sandbox project member. ABAC uses JWT attributes and request context—business unit, data domain, project, environment, processing purpose, and sensitivity level. The attribute-based decision selects the authorized route, connection, or data product and is propagated to the source as a role, row filter, column mask, or restricted technical identity.

Hiding a field or button in the interface is not considered data protection. The policy must be enforced when the request is executed:

- Trino and ClickHouse restrict catalogs, schemas, tables, rows, and columns;
- OpenSearch applies roles, index permissions, [Document Level Security](https://docs.opensearch.org/latest/security/access-control/document-level-security/), [Field Level Security](https://docs.opensearch.org/latest/security/access-control/field-level-security/), and field masking;
- graph access is restricted by the published projection and Graph Marts API operations;
- an S3 policy restricts actions, buckets, prefixes, and object keys;
- protected-file delivery additionally considers consent and selects an authorized version, including an anonymized version where required.

### Sandbox Isolation

Each project receives its own namespace, credentials, and resource quotas. Tabular catalogs and schemas, OpenSearch indexes, Neo4j instances or projections, MongoDB databases, and S3 prefixes do not share a common technical identity across projects. NetworkPolicy allows connections only from assigned notebooks and web clients.

Data-modification permissions are granted within the sandbox boundary. Access to production endpoints remains read-only and preserves the original row filters, column masks, and export rules. Revoking a project role terminates access to the tool, notebook server startup, and use of project credentials.

### Masking and Controlled Export

Masking is applied before the result is sent to the analytical interface. An SQL source returns already filtered rows and masked columns, OpenSearch returns authorized documents and fields, the graph API returns permitted properties, and Secure File Store API returns an authorized object version.

Export from Superset or CloudBeaver, downloading notebook results, and retrieving an object from S3 have separate permissions and limits. A policy may prohibit export while preserving interactive viewing rights, limit the number of rows and file size, add a watermark, or require an anonymized copy.

## Basic Pipelines

### 1. Creating and Viewing a Business Report

**Flow:** user → Access Layer → Apache Superset → analytical or hot marts API → prepared data → dashboard.

The user opens a published dashboard. The gateway validates the JWT and route, while Superset verifies access to the dashboard and the datasets it uses. A request containing dashboard filters is sent through the Data Delivery Layer to Trino or ClickHouse. The source applies permissions, row filters, column masking, and load constraints. Superset receives the aggregated result, builds visualizations, and returns governed metrics to the user.

### 2. Interactive SQL Analysis

**Flow:** user → Access Layer → CloudBeaver → production or sandbox connection → SQL result.

The user selects a preregistered connection and executes SQL. For a production profile, CloudBeaver sends the request to Analytical Data Marts API or Hot Marts API under an authorized identity. For a sandbox profile, the request is sent directly to a dedicated Trino or ClickHouse instance. The engine validates the operation and returns the result to Data Editor; copying or export is performed only when separately authorized.

### 3. Analysis and Prototyping in a Notebook

**Flow:** user → Access Layer → JupyterHub → user Pod → production data APIs and/or sandbox store → notebook result.

JupyterHub starts a personal environment with an approved image and resource profile. The notebook receives short-lived credentials or a delegated access token and sends requests to authorized SQL, search, graph, and object interfaces. Experimental results are stored in the project sandbox or as notebook artifacts. Production stores remain read-only.

### 4. Exploring Search and RAG Context

**Flow:** user → Access Layer → OpenSearch Dashboards → Search & RAG API or OpenSearch Sandbox → documents and index analytics.

The user submits a full-text, filtered, vector, or hybrid request and explores chunks, metadata, and result distribution. For a production index, OpenSearch applies index permissions, DLS, FLS, and masking. In a sandbox, the specialist validates mappings, requests, visualizations, and the structure of a future index within the project boundary.

### 5. Exploring Relationships

**Flow:** user → Access Layer → Neo4j Browser → Graph Marts API or Neo4j Sandbox → graph result.

In production mode, the user executes an authorized Cypher scenario against a published projection and receives nodes, relationships, paths, or aggregates. In sandbox mode, the specialist can freely modify the experimental graph model and validate relationship directions and traversal complexity. In both cases, request duration, result size, and permitted exploration depth are limited.

### 6. Working with Files and Object Data

**Flow:** user → Access Layer → OpenMaxIO Object Browser → Secure File Store API or S3 Sandbox → object list, metadata, or content.

For a production file, the API validates the processing purpose and access to the specific object key, then returns metadata or an authorized version of the object. In a sandbox, the user can upload, retrieve, and organize project objects within an assigned bucket or prefix. All operations use S3 API/HTTPS and are recorded in the access log.

## Load and Session Management

An interactive request is constrained not only by access permissions but also by a resource profile. BI and SQL profiles define maximum execution time, row count, result size, concurrency, and request rate. The Data Delivery Layer and the engine apply their own queues and quotas; ending a user session cancels the running request where the protocol supports cancellation.

JupyterHub creates a Pod with CPU and memory requests and limits and restricts idle time and the number of concurrent servers. Search requests are limited by the number of matches and aggregation size, graph requests by execution time and traversal depth, and object operations by transfer size and rate. Separate limits for production sources and sandboxes prevent exploratory workloads from affecting recurring analytics.

## Secrets, Audit, and Observability

Source passwords, API credentials, certificates, and S3 keys are stored in Secrets Management System and issued to services with the minimum required permissions. Short-lived tokens and separate identities for each application, project, and environment are preferred. Secrets are not embedded in notebooks, saved SQL scripts, or dashboard settings.

The gateway, analytical tools, and sources produce correlated logs using a correlation ID. Each operation records the user, tool, source, accessed object, action type, time, result code, latency, and response size. Long-running requests, authorization errors, quota violations, notebook server startup and shutdown, data exports, and object operations are monitored separately.

SQL and Cypher text, search parameters, result contents, and sensitive object names are logged according to data classification. Metrics and technical events retain diagnostic value without uncontrolled copying of personal data into Logging and Monitoring Service.

## Conclusion

The Analytical Tools Layer provides a consistent user experience across different data models while preserving their native analysis methods. Apache Superset serves governed business analytics, CloudBeaver provides interactive SQL, JupyterHub supports programmatic exploration, and specialized web clients expose OpenSearch, Neo4j, and S3 capabilities.

The separation of production and sandbox modes supports both reliability and development speed. Production data is delivered through governed Data Delivery Layer contracts, experimental changes remain in isolated Data & AI Lab spaces, and access is validated sequentially at the gateway, tool, and data-source levels.

## Diagram Objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2 | 3.5 | Data Marts Layer | Container | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 3 | 3.5.4 | Analytical Data Marts | Component | Stores prepared analytical data. | Apache Iceberg, S3/MinIO, Hive Metastore, Trino |
| 4 | 3.5.11 | Hot Storage | Component | Stores events from Kafka and hot data from Iceberg. | ClickHouse |
| 5 | 3.5.14 | Search & RAG Store | Component | Stores online profiles, search documents, RAG indexes, chunks, embeddings, metadata, graph relations, and geo indexes. | OpenSearch |
| 6 | 3.5.16 | Graph Store | Component | Stores data as a native graph structure. | Neo4j |
| 7 | 3.5.17 | Secure File Store | Component | Stores original and anonymized files, metadata and processing tags. | MinIO/S3, bucket encryption |
| 8 | 3.8 | Data Delivery Layer | Container | Provides reverse-proxy APIs, cache access, streaming topics for controlled data delivery to consumers. | Envoy, Webdis, Kafka |
| 9 | 3.8.1 | Analytical Data Marts API | Component | Proxies requests to analytical marts. | Envoy |
| 10 | 3.8.4 | Hot Marts API | Component | Proxies requests to hot analytical data. | Envoy |
| 11 | 3.8.5 | Search & RAG API | Component | Proxies requests to search and RAG context. | Envoy |
| 12 | 3.8.6 | Graph Marts API | Component | Proxies requests to graph data. | Envoy |
| 13 | 3.8.7 | Secure File Store API | Component | Proxies requests to files. | Envoy |
| 14 | 3.9 | Analytical Tools Layer | Container | Provides tools for dashboards, SQL, notebooks, graph analysis, search and object storage browsing. | Apache Superset, CloudBeaver, JupyterHub, Neo4j Browser, OpenSearch Dashboards, OpenMaxIO Object Browser |
| 15 | 3.9.1 | Business Intelligence | Component | Provides dashboards, reports, metrics and OLAP analysis. | Apache Superset |
| 16 | 3.9.2 | SQL Web Client | Component | Provides browser-based SQL querying and data exploration. | CloudBeaver |
| 17 | 3.9.3 | Jupyter Notebooks | Component | Provides notebook-based interactive analysis. | JupyterHub |
| 18 | 3.9.4 | Search & RAG Web Client | Component | Provides search, index inspection and RAG context analysis. | OpenSearch Dashboards |
| 19 | 3.9.5 | Graph Web Client | Component | Provides graph analytics and visualization. | Neo4j Browser |
| 20 | 3.9.6 | Object Storage Web Client | Component | Provides object storage access and operations. | OpenMaxIO Object Browser |
| 21 | 3.10 | Data & AI Lab | Container | Provides DE/ML/AI lifecycles. | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks |
| 22 | 3.10.4 | Sandboxes and artifacts | Container | Stores development data and models. | MinIO/S3, Iceberg/Trino, ClickHouse, Neo4j, OpenSearch, MongoDB, Redis |
| 23 | 3.10.4.1 | Trino Sandbox | Component | Stores Trino sandbox tabular data. | Iceberg, MinIO, Hive Metastore, Trino |
| 24 | 3.10.4.2 | ClickHouse Sandbox | Component | Stores ClickHouse sandbox tabular data. | ClickHouse |
| 25 | 3.10.4.3 | OpenSearch Sandbox | Component | Stores OpenSearch sandbox indexes and documents. | OpenSearch |
| 26 | 3.10.4.4 | Neo4j Sandbox | Component | Stores Neo4j sandbox graphs. | Neo4j |
| 27 | 3.10.4.5 | MongoDB Sandbox | Component | Stores MongoDB sandbox collections. | MongoDB |
| 28 | 3.10.4.6 | S3 Sandbox | Component | Stores S3 sandbox objects. | MinIO |
| 29 | 3.10.4.7 | PostgreSQL Sandbox | Component | Stores PostgreSQL sandbox tabular data. | PostgreSQL |
| 30 | 3.12 | Access Layer | Container | Provides a unified entry point to platform services and controls network access. | L4–L7 Proxy / Gateway |
| 31 | 3.12.1 | L4–L7 Proxy / Gateway | Component | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation. | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT |
| 32 | 4 | Logging and Monitoring Service | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 33 | 6 | Identity Provider | External System | Authenticates users, issues identity tokens and provides public keys for token validation by platform services. | Keycloak |
| 34 | 7 | Users | Container | Uses data and AI services directly or indirectly. | Uses Web Browser, Mobile / Desktop App, IDE, Git / SSH Clients |
| 35 | 7.2 | Data Engineer | Person | Develops, tests, and maintains ingestion, data pipelines, dbt models, dlt loaders, and orchestration code. | Uses Browser, IDE, Git, SSH |
| 36 | 7.3 | Data Analyst | Person | Analyzes data, writes, submits SQL queries, builds dashboards, reports, validates data marts, metrics, analytical slices. | Uses Browser |
| 37 | 7.4 | Data Scientist | Person | Prepares datasets, performs EDA, experiments, feature engineering, trains and evaluates models. | Uses Browser, IDE, Git, SSH |
| 38 | 7.5 | MLOps Engineer | Person | Prepares models for deployment, manages artifacts, serving endpoints, monitoring, and the ML lifecycle. | Uses Browser, IDE, Git, SSH |
| 39 | 7.6 | AI Engineer | Person | Develops and tests AI agents/assistents, MCP prompts, resources, tools, skills, and n8n workflows. | Uses Browser, IDE, Git, SSH |
| 40 | 7.8 | Business User | Person | Uses dashboards, reports, analytical views, and AI assistants for business analysis and decision-making. | Uses Browser |
| 41 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |


## Diagram Relationships

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Retrieval of access secrets for platform services | Vault API / HTTPS |
| 2 | 8.ATL | 3.9 | Analytical Tools Layer | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 3 | 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Sending platform logs, metrics and component status | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 4 | 76 | 3.8.1 | Analytical Data Marts API | 3.5.4 | Analytical Data Marts | Retrieval of business data, reference data, and dimensions | Trino Client REST API / HTTPS |
| 5 | 78 | 3.8.4 | Hot Marts API | 3.5.11 | Hot Storage | Retrieval of events, aggregates, and operational snapshots | ClickHouse / HTTPS |
| 6 | 79 | 3.8.5 | Search & RAG API | 3.5.14 | Search & RAG Store | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 7 | 80 | 3.8.6 | Graph Marts API | 3.5.16 | Graph Store | Retrieves graph data | Bolt / mTLS |
| 8 | 81 | 3.8.7 | Secure File Store API | 3.5.17 | Secure File Store | Retrieves protected objects | S3 API / HTTPS |
| 9 | 82.1 | 3.9.2 | SQL Web Client | 3.10.4.1 | Trino Sandbox | Retrieves Trino Sandbox data | Trino JDBC / HTTPS |
| 10 | 82.2 | 3.9.2 | SQL Web Client | 3.10.4.2 | ClickHouse Sandbox | Retrieves ClickHouse Sandbox data | ClickHouse JDBC / HTTPS |
| 11 | 82.3 | 3.9.3 | Jupyter Notebooks | 3.10.4.1 | Trino Sandbox | Retrieves Trino Sandbox data | Trino Client Protocol / HTTPS |
| 12 | 82.4 | 3.9.3 | Jupyter Notebooks | 3.10.4.2 | ClickHouse Sandbox | Retrieves ClickHouse Sandbox data | ClickHouse HTTPS |
| 13 | 82.5 | 3.9.3 | Jupyter Notebooks | 3.10.4.3 | OpenSearch Sandbox | Retrieves OpenSearch Sandbox data | OpenSearch API / HTTPS |
| 14 | 82.6 | 3.9.3 | Jupyter Notebooks | 3.10.4.4 | Neo4j Sandbox | Retrieves Neo4j Sandbox data | Bolt / mTLS |
| 15 | 82.7 | 3.9.3 | Jupyter Notebooks | 3.10.4.5 | MongoDB Sandbox | Retrieves MongoDB Sandbox data | MongoDB Wire Protocol / mTLS |
| 16 | 82.8 | 3.9.3 | Jupyter Notebooks | 3.10.4.6 | S3 Sandbox | Retrieves S3 Sandbox data | S3 API / HTTPS |
| 17 | 82.9 | 3.9.4 | Search & RAG Web Client | 3.10.4.3 | OpenSearch Sandbox | Retrieves OpenSearch Sandbox data | OpenSearch API / HTTPS |
| 18 | 82.10 | 3.9.5 | Graph Web Client | 3.10.4.4 | Neo4j Sandbox | Retrieves Neo4j Sandbox data | Bolt / mTLS |
| 19 | 82.11 | 3.9.6 | Object Storage Web Client | 3.10.4.6 | S3 Sandbox | Retrieves S3 Sandbox data | S3 API / HTTPS |
| 20 | 82.12 | 3.9.2 | SQL Web Client | 3.10.4.7 | PostgreSQL Sandbox | Retrieves PostgreSQL Sandbox data | PostgreSQL JDBC / mTLS |
| 21 | 83.1 | 3.9.1 | Business Intelligence | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino Client Protocol / HTTPS |
| 22 | 83.2 | 3.9.1 | Business Intelligence | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse HTTPS |
| 23 | 83.3 | 3.9.2 | SQL Web Client | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino JDBC / HTTPS |
| 24 | 83.4 | 3.9.2 | SQL Web Client | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse JDBC / HTTPS |
| 25 | 83.5 | 3.9.3 | Jupyter Notebooks | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino Client Protocol / HTTPS |
| 26 | 83.6 | 3.9.3 | Jupyter Notebooks | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse HTTPS |
| 27 | 83.7 | 3.9.3 | Jupyter Notebooks | 3.8.5 | Search & RAG API | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 28 | 83.8 | 3.9.3 | Jupyter Notebooks | 3.8.6 | Graph Marts API | Retrieves graph data | Bolt / mTLS |
| 29 | 83.9 | 3.9.3 | Jupyter Notebooks | 3.8.7 | Secure File Store API | Retrieves protected objects | S3 API / HTTPS |
| 30 | 83.10 | 3.9.4 | Search & RAG Web Client | 3.8.5 | Search & RAG API | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 31 | 83.11 | 3.9.5 | Graph Web Client | 3.8.6 | Graph Marts API | Retrieves graph data | Bolt / mTLS |
| 32 | 83.12 | 3.9.6 | Object Storage Web Client | 3.8.7 | Secure File Store API | Retrieves protected objects | S3 API / HTTPS |
| 33 | 118.1 | 3.12.1 | L4–L7 Proxy / Gateway | 3.9.1 | Business Intelligence | Sends web UI and API requests, receives dashboards, chart data, query results and operation responses | HTTPS, Superset REST API / HTTPS |
| 34 | 118.2 | 3.12.1 | L4–L7 Proxy / Gateway | 3.9.2 | SQL Web Client | Sends web UI and API requests containing SQL queries and database operations, receives UI assets, query results, database metadata and operation responses | HTTPS, CloudBeaver GraphQL API / HTTPS |
| 35 | 118.3 | 3.12.1 | L4–L7 Proxy / Gateway | 3.9.3 | Jupyter Notebooks | Sends UI, API and interactive requests, receives notebook content, execution results and session streams | HTTPS, JupyterHub REST API / HTTPS, WSS |
| 36 | 118.4 | 3.12.1 | L4–L7 Proxy / Gateway | 3.9.4 | Search & RAG Web Client | Sends UI and API requests for search, filtering and aggregation, receives matching documents, analytical results and visualizations | HTTPS, OpenSearch Dashboards REST API / HTTPS |
| 37 | 118.5 | 3.12.1 | L4–L7 Proxy / Gateway | 3.9.5 | Graph Web Client | Sends UI requests and Cypher queries, receives graph data, query results and visualizations | HTTPS, Neo4j Bolt / WSS |
| 38 | 118.6 | 3.12.1 | L4–L7 Proxy / Gateway | 3.9.6 | Object Storage Web Client | Sends UI and API requests for browsing and managing buckets and objects, receives object lists, metadata, files and operation results | HTTPS, OpenMaxIO REST API / HTTPS |
| 39 | 126 | 3.12.1 | L4–L7 Proxy / Gateway | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 40 | 131 | 7 | Users | 6 | Identity Provider | User authentication and retrieval of identity tokens for access to platform services | OpenID Connect / HTTPS |
| 41 | 135 | 7.2 | Data Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client GitLab, DE Environments, Dagster Control Plane, User ETL, ClickHouse UI, Schema Registry to develop and operate data pipelines, Data Engineering AI Agent for delegated data engineering work | VPN, HTTPS, WSS, SSH |
| 42 | 136 | 7.3 | Data Analyst | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence, SQL Web Client to analyze data and prepare reports, Data Analyst AI Agent for delegated analytical work | VPN, HTTPS, WSS |
| 43 | 137 | 7.4 | Data Scientist | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with  SQL Web Client, Graph Web Client, Object Storage Web Client, Jupyter Notebooks to analyze data and prototype models, Data Science AI Agent for delegated data science work | VPN, HTTPS, WSS |
| 44 | 138 | 7.5 | MLOps Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Object Storage Web Client, ML Factory, GitLab, ML Services to train, deploy, serve, monitor models, MLOps AI Agent for delegated MLOps work | VPN, HTTPS, WSS, SSH |
| 45 | 139 | 7.6 | AI Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with bject Storage Web Client, Search & RAG Web Client, GitLab, AI Automation Environments, AI Factory to develop AI agents, MCP artifacts, AI workflows, AI Engineering AI Agent for delegated AI engineering work | VPN, HTTPS,  SSH |
| 46 | 141 | 7.8 | Business User | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence to analyze business metrics and make decisions, Business Analysis and Decision AI Agent for delegated business analysis and  decision support | VPN, HTTPS, WSS |


---

<p align="center"><a href="C3-Data-Delivery-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Data-&-AI-Lab">Next →</a></p>
