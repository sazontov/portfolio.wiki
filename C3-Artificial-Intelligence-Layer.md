<p align="right"><a href="C3-Слой-ИИ">РУС</a></p>

The AI Layer provides a secure production environment for enterprise AI agents, AI assistants, automated AI processes, models, and computational services. It connects user and agent interfaces to platform data, enterprise tools, metadata, RAG context, and models while maintaining common authentication, authorization, validation, and observability rules.

The architecture separates agent management, process execution, access to platform capabilities, and model execution. This separation localizes changes in rapidly evolving AI frameworks and preserves stable interfaces for applications, data, and access control mechanisms.

## Architectural Diagram

[![C3 AI Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/AI-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/AI-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/AI-C3.svg)

## Layer Purpose and Boundaries

The AI Layer concentrates five interconnected functions:

- storage of AI-agent memory, skills, interaction history, policies, and state;
- execution of specialized enterprise AI agents and coordination of their teams;
- execution of AI automations and AI assistants embedded in business applications;
- federated provision of MCP tools, resources, and prompts;
- execution of deterministic computations, ML/DL/LLM models, and calls to external model services.

The PostgreSQL-based **Agent Data Store** stores user, agent, and session memory, interaction history, the knowledge base, base, user, and shared skills, Capability RBAC, validation rules, and agent evolution history. Search & RAG Store remains a separate specialized store: access to its search documents and RAG context is provided through the Data Delivery Layer.

**Enterprise AI Agents Runtime** executes adaptive specialized agents.

**AI Automation Runtime** serves AI processes and AI assistants embedded in applications.

**MCP Server** provides a single managed access point to platform capabilities.

**Computational Services Runtime** executes models and computational services, serving synchronous requests through REST API and asynchronous interactions through Kafka.

## Main Integrations within the AI Layer

### AI Agents Obtain Capabilities through MCP Server

Enterprise AI Agents Runtime connects to MCP Server over MCP Streamable HTTP/SSE with mTLS and receives prompts, resources, and tools available to the agent. The agent uses this interface to read enterprise context and perform permitted actions in platform services. A stable MCP contract decouples agent logic from specific APIs and the locations of target services.

Hermes executes a specialized agent, its reasoning, tool calls, work with memory and skills, and child agents. Paperclip organizes agents into a managed enterprise structure by linking them to goals, roles, the organizational hierarchy, budgets, and coordination rules. Paperclip's Bring Your Own Agent approach matches this separation of responsibilities: Paperclip manages the team, while Hermes serves as the runtime for individual agents.

### AI Automations Use MCP Capabilities

The n8n-based AI Automation Runtime obtains tools, resources, prompts, and proxied capabilities through MCP Server. n8n connects model calls, platform APIs, events, and business-system actions into reproducible workflows. Such processes are suitable for embedded AI assistants and scenarios in which steps, conditions, approvals, and error handling must be explicitly defined in an n8n workflow.

The native n8n MCP Server publishes permitted workflows as MCP tools. The federated MCP Server proxies this server and applies common authentication, agent RBAC, and validation chains to its capabilities.

### MCP Server Uses Agent Data Store

MCP Server reads and modifies Agent Data Store data over PostgreSQL Wire Protocol with TLS. Before using a capability, it retrieves the hidden user and agent context, memory data, permissions, and assigned validation rules. After processing, the session state, interaction history, validation results, and data required for skill evolution may be stored.

PostgreSQL serves as the transactional source of state. Relational structures are suitable for users, agents, roles, permissions, and relationships, while `jsonb` supports versioned settings, context, validation results, and evolving skill schemas. Search & RAG Store serves a different purpose and handles full-text, vector, and graph-vector context retrieval.

### MCP Server Invokes Computational Services

For inference, generation, embeddings, reranking, and deterministic calculations, MCP Server calls Computational Services Runtime through REST API/HTTPS or Kafka Protocol/TLS. The computational environment selects an internal service or an external model endpoint, applies routing, restrictions, and observability, and returns the result to the calling agent or process.

The same computational environment is used by AI Enrichment Processor and Search & RAG Builder. The former receives predictions and AI/ML enrichment results for analytical data marts. The latter receives generated text, entities, relations, and embeddings for search documents and multimodal RAG.

## Main Integrations with Other Layers and External Systems

### Data and RAG Context Are Provided through the Data Delivery Layer

MCP Server calls services of the Data Delivery Layer to obtain analytical data, profiles, files, streams, graphs, search results, and RAG context. The Data Delivery Layer manages service capacity, access protocols, and protection of internal stores, while MCP Server adds agent authorization and checks for the specific capability.

The current C3 diagram leaves the relationship with Search & RAG Store outside its boundary. The logical path is as follows:

1. An AI agent or AI process invokes a search or RAG tool exposed by MCP Server.
2. MCP Server validates the JWT, effective user and agent permissions, and request parameters.
3. The tool calls Search & RAG API of the Data Delivery Layer.
4. The Data Delivery Layer queries the OpenSearch-based Search & RAG Store and returns permitted profiles, documents, chunks, entities, and relations.
5. MCP Server post-validates the result and passes the context to the agent.

The complete integration will be shown in a separate MCP Server C3 diagram.

### Metadata Is Provided through DataHub MCP Server

DataHub MCP Server publishes tools and resources for searching assets; reading schemas, documentation, owners, domains, quality data, and lineage; and making permitted metadata changes. The federated MCP Server proxies these capabilities and includes them in a unified catalog. The agent obtains metadata through the same protected access point used for other enterprise tools.

The complete federation includes DataHub MCP Server and n8n MCP Server. The detailed topology of their connections will be shown in the MCP Server diagram.

### User and Application Access Passes through the Access Layer

Users and application systems access Enterprise AI Agents Runtime, AI Automation Runtime, and Computational Services Runtime interfaces through L4–L7 Proxy / Gateway. Envoy performs routing, load balancing, TLS termination, mTLS, and initial JWT validation. Internal services revalidate tokens intended for them and apply their own authorization rules.

This path serves user messages and agent responses, n8n UI and workflow-management APIs, and computational REST APIs. Applications obtain embedded AI assistants through managed platform interfaces.

### External Models Are Connected through Computational Services Runtime

Computational Services Runtime accesses external LLMs, VLMs, embedding models, and reranking models through Provider Model API/HTTPS. LiteLLM Proxy provides a unified model interface, routing across providers and models, failover, rate limits, budgets, and centralized request accounting. External provider credentials are stored within the computational environment.

### Development and Delivery of Changes Are Performed from Data & AI Lab

GitLab CI/CD deploys MCP Server code, tools, resources, and prompts; n8n configurations and workflows; and AI-agent code. ML Factory publishes models and Computational Services. Artifact separation supports independent versions and separate validation for MCP capabilities, agents, workflows, and models.

### Secrets and Observability Are Connected as Shared Platform Services

Components obtain credentials, certificates, and access keys from HashiCorp Vault. Structured logs are sent to Logging and Monitoring Service through OpenSearch Bulk API/HTTPS, component metrics and state are collected by Prometheus, and Grafana is used for monitoring and diagnostics.

For MCP Server, monitoring covers at least the number of tool/resource/prompt calls, authorization decisions, pre-validation and post-validation duration, calls to proxied servers, schema errors, response volume, and final statuses. A correlation identifier links the agent request, capability call, data or model access, and returned result.

## MCP Server Serves as a Federated Capability Gateway

MCP Server is implemented with FastMCP and acts as an MCP Gateway — a single connection point from Enterprise AI Agents Runtime and AI Automation Runtime to distributed MCP servers and platform APIs. It aggregates tools, resources, and prompts, introduces namespaces, checks access, and routes each call to the capability owner.

MCP defines a standard method for publishing three main capability types:

- **tools** — executable operations with typed input parameters and results;
- **resources** — URI-addressable data and read-only context;
- **prompts** — parameterized prompts and model-interaction templates.

### Federation Combines Local and Remote MCP Servers

Custom MCP servers are deployed alongside the federated server as independent services. FastMCP creates a Proxy Provider for a remote URL and connects it to the gateway using `.mount()` with a separate `namespace`:

```python
from fastmcp import FastMCP
from fastmcp.server import create_proxy

gateway = FastMCP("Enterprise MCP Gateway")

gateway.mount(
    create_proxy("https://custom-mcp.platform.example/mcp"),
    namespace="custom",
)
gateway.mount(
    create_proxy("https://datahub-mcp.platform.example/mcp"),
    namespace="datahub",
)
gateway.mount(
    create_proxy("https://n8n.platform.example/mcp"),
    namespace="n8n",
)
```

For a child FastMCP server in the same process, `.mount()` accepts a server instance. For a separate service exposed at a URL, the documented composition is `mount(create_proxy(URL), namespace=...)`. The namespace prevents collisions between identical names and indicates the capability's origin. The proxy preserves a single external MCP access point when the addresses or implementations of internal servers change.

### JWT Confirms the Identity of the Calling Party

MCP Server operates as a protected resource server. FastMCP `JWTVerifier` retrieves Keycloak public keys through JWKS and validates the JWT signature, expiration time, issuer, and audience. Token claims contain the identifier of the user or service party, roles, and scopes required for the initial authorization decision.

Validation in MCP Server complements the Envoy check at the platform boundary. Envoy protects the network entry point, while FastMCP associates the confirmed identity with specific MCP components and capability business rules.

### Dual RBAC Restricts User and Agent Permissions

For each call, MCP Server determines two permission sets:

- permissions of the user or service party confirmed by the JWT and its claims;
- the agent's Capability RBAC retrieved from Agent Data Store by agent identifier.

The effective permission set is the intersection of these sets. The agent acts within both its own capabilities and the permissions of the user on whose behalf the operation is performed. Additional attributes — data domain, sensitivity class, consent, environment, operation type, and resource identifier — are passed to validation rules.

FastMCP supports authorization at the level of an individual tool, resource, or prompt through scopes and custom asynchronous authorization checks (`auth checks`). Capability RBAC validation is implemented through such a check or middleware that queries Agent Data Store.

### Pre-Validation Checks a Call before the Capability Is Used

FastMCP middleware intercepts requests at the `on_request`, `on_call_tool`, and `on_read_resource` levels. The pre-validation chain runs before control is passed to the target tool or proxied server and includes:

1. validation of the JWT, claims, user permissions, and agent Capability RBAC;
2. validation of input data against JSON Schema and capability business constraints;
3. validation of the data scope, owner, consent, and sensitivity class;
4. detection of dangerous parameter combinations, prompt injections, and attempts to broaden the operation scope;
5. application of quotas, size limits, execution-time limits, and permitted retry counts;
6. recording of the decision and call parameters in the audit log.

Each check returns permission, a normalized request, or a controlled error. The target capability receives an already validated user, agent, and operation context.

### Post-Validation Controls the Returned Result

After a tool has executed or a resource has been read, the same middleware chain processes the result in reverse order. The post-validation chain includes:

1. validation of the result structure and types;
2. matching returned objects against the user and agent access scope;
3. detection of personal, medical, and secret data;
4. masking, redaction, or blocking of fields according to the capability policy;
5. validation of source references, provenance, and completeness of service metadata;
6. response-size limitation and safe handling of target-service errors;
7. recording of status, duration, and the decision in audit logs and metrics.

Pre-validation and post-validation chains are stored and versioned as managed rules. This approach separates security and quality policy from the implementation of a specific tool and applies common requirements to both native and proxied MCP servers.

### Capability Usage Sequence

1. Enterprise AI Agents Runtime or AI Automation Runtime establishes a secure MCP connection and sends a JWT together with the agent identifier and call context.
2. FastMCP validates the token against Keycloak JWKS and constructs the authentication context.
3. MCP Server retrieves Capability RBAC and assigned validations from Agent Data Store.
4. The server calculates effective permissions and executes the pre-validation chain.
5. The federated router selects a local tool, resource, or prompt, a mounted MCP server, or a platform API adapter.
6. The target capability calls the Data Delivery Layer, DataHub MCP Server, n8n MCP Server, Data & AI Lab, or Computational Services Runtime.
7. MCP Server executes the post-validation chain and constructs the MCP response.
8. The result is returned to the agent or workflow, while logs, metrics, and correlation data are sent to Logging and Monitoring Service.

## Technologies Match the Layer's Separated Responsibilities

| Technology | Role in the architecture | Verified characteristic and rationale |
|---|---|---|
| [MCP](https://modelcontextprotocol.io/specification/2025-11-25) | Standard contract for tools, resources, and prompts | The open protocol decouples AI clients from the implementation of external capabilities and supports remote interaction over Streamable HTTP |
| [FastMCP](https://gofastmcp.com/getting-started/welcome) | Federated MCP Server | Supports Proxy Provider, composition through `.mount()`, HTTP deployment, JWT/OAuth, authorization of individual components, and middleware |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/) | Runtime for adaptive enterprise agents | Supports memory, skills, tools, child agents, and a built-in cycle for accumulating skills from experience |
| [Paperclip](https://github.com/paperclipai/paperclip) | Coordination of AI-agent teams | Organizes Bring Your Own Agent teams through goals, organizational relationships, budgets, governance, and execution control |
| [n8n](https://docs.n8n.io/) | AI automations and embedded assistants | Visual workflows connect AI and business integrations; [MCP Server Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcptrigger/) publishes workflows as MCP tools |
| [PostgreSQL](https://www.postgresql.org/docs/current/index.html) | Agent Data Store | The transactional model is suitable for memory, sessions, RBAC, validations, and history; `jsonb` supports evolving context structures |
| [Kubernetes](https://kubernetes.io/docs/concepts/workloads/) and [Kafka](https://kafka.apache.org/documentation/) | Execution and asynchronous exchange | Kubernetes manages isolated computational workloads, while Kafka connects long-running and event-driven computations |
| [LiteLLM Proxy](https://docs.litellm.ai/docs/simple_proxy) | Unified model gateway | Provides a unified Model API, routing, failover, budgets, rate limits, and centralized control of external and internal endpoints |
| [DataHub MCP Server](https://docs.datahub.com/docs/features/feature-guides/mcp) | Federated source of metadata context | Publishes tools for reading and modifying the catalog and marks operations with standard MCP attributes |
| [Keycloak and FastMCP JWT validation](https://gofastmcp.com/integrations/keycloak) | Token issuance and validation | JWKS validation covers the JWT signature, expiration time, issuer, scopes, and audience |

n8n uses the Sustainable Use License and is positioned as a self-hosted fair-code product. This licensing distinction from open-source components is recorded in the technology registry and considered when permitted operating scenarios are reviewed. The official terms are published in the [n8n documentation](https://docs.n8n.io/privacy-and-security/sustainable-use-license/).

Additional FastMCP documentation: [server composition](https://gofastmcp.com/servers/composition), [Proxy Provider](https://gofastmcp.com/servers/providers/proxy), [authentication](https://gofastmcp.com/servers/auth/authentication), [authorization](https://gofastmcp.com/servers/authorization), [middleware](https://gofastmcp.com/servers/middleware), [OpenTelemetry](https://gofastmcp.com/servers/telemetry).

## Conclusion

The stable boundary of the AI Layer is formed by the federated access gateway, allowing specific agent frameworks to evolve independently. FastMCP combines JWT, dual RBAC, and common pre-validation and post-validation chains. Hermes, Paperclip, and n8n serve as specialized runtimes behind this boundary; PostgreSQL stores managed state, the Data Delivery Layer provides data and RAG context, and Computational Services Runtime centralizes models and computations.

The selected technologies match their responsibilities. MCP reduces coupling between AI clients and enterprise services, FastMCP provides the required composition and protection mechanisms, Paperclip complements Hermes with team management, n8n covers reproducible processes, and LiteLLM and Kubernetes isolate model infrastructure from agent logic. For FastMCP, Hermes, and Paperclip, tested versions should be pinned, MCP contract tests should be maintained, and upgrades should be staged: these projects evolve rapidly, while production-platform stability is determined by controlled gateway interfaces and policies.

## Diagram Objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2 | 3.1 | Metadata Layer | Container | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata. | DataHub |
| 3 | 3.1.2 | DataHub MCP Server | Component | Exposes tools, prompts and resources for agent access to metadata. | FastMCP, DataHub |
| 4 | 3.5 | Data Marts Layer | Container | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 5 | 3.5.3 | AI Enrichment Processor | Component | Enriches data marts with AI/ML computation results. | Dagster Runtime / K8s Jobs, Python, dbt, Trino Connector, Kafka Producer, Iceberg Sink |
| 6 | 3.5.12 | Search & RAG Builder | Component | Builds online documents, search indexes and multimodal RAG knowledge structures, deletes indexed data upon consent withdrawal. | Dagster Runtime / K8s Jobs, S3 / Trino / OpenSearch connectors, RAG-Anything, MinerU, LightRAG, LibreOffice |
| 7 | 3.7 | Artificial Intelligence Layer | Container | Provides secure production runtime environments for AI agents, AI assistants, AI automation, ML/DL/LLM model deployment and computing services, an MCP server, and agentic memory. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models |
| 8 | 3.7.1 | Agent Data Store | Component | Serves DBs: User Memory, Agent Memory, Knowledge Base, Interaction History, Session Memory, Base Skills, User Skills, Shared Skills, Capability RBAC, Validations, Evolution, AI Automation. | PostgreSQL |
| 9 | 3.7.2 | Enterprise AI Agents Runtime | Component | Provides an execution environment for AI agents and AI teams. | Hermes, Paperclip |
| 10 | 3.7.3 | AI Automation Runtime | Component | Provides secure production execution of AI pipelines and AI automation of AI assistants built into business applications. | n8n, Supabase |
| 11 | 3.7.4 | MCP Server | Component | Provides unified access to MCP tools, prompts, and platform resources, applying RBAC validation for agent and user credentials, along with pre- and post-validation chains for requests and response results. | FastMCP |
| 12 | 3.7.5 | Computational Services Runtime | Component | Hosts, executes, proxies ML/DL/LLM/deterministic services. | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy |
| 13 | 3.8 | Data Delivery Layer | Container | Provides reverse-proxy APIs, cache access, streaming topics for controlled data delivery to consumers. | Envoy, Webdis, Kafka |
| 14 | 3.10 | Data & AI Lab | Container | Provides DE/ML/AI lifecycles. | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks |
| 15 | 3.10.2 | ML Factory | Component | Provides the ML lifecycle. | ClearML, AutoGluon, ML/DL/LLM frameworks |
| 16 | 3.10.7 | Gitlab | Component | Stores research, model, data-pipeline repositories; supports change management, review, CI/CD configuration, artifact publishing. | GitLab, Git,  CI/CD, Container Registry |
| 17 | 3.10.8 | Data & AI Lab MCP Server | Component | Exposes tools, resources and prompts for working with laboratory. | FastMCP and others |
| 18 | 3.12 | Access Layer | Container | Provides a unified entry point to platform services and controls network access. | L4–L7 Proxy / Gateway |
| 19 | 3.12.1 | L4–L7 Proxy / Gateway | Container | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation. | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT |
| 20 | 4 | Logging and Monitoring Service | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 21 | 5 | LDAP Service | External System | Stores user accounts, groups, and organizational structure; used for SSO and authentication in platform services and storage systems. | OpenLDAP |
| 22 | 6 | Identity Provider | External System | Authenticates users, issues identity tokens and provides public keys for token validation by platform services. | Keycloak |
| 23 | 7 | Users | Container | Uses data and AI services directly or indirectly. | Uses Web Browser, Mobile / Desktop App, IDE, Git / SSH Clients |
| 24 | 7.1 | DevOps Engineer | Person | Administers platform infrastructure, access, configurations, deployment, monitoring, and operational processes. | Uses Browser, IDE, Git, SSH |
| 25 | 7.2 | Data Engineer | Person | Develops, tests, and maintains ingestion, data pipelines, dbt models, dlt loaders, and orchestration code. | Uses Browser, IDE, Git, SSH |
| 26 | 7.3 | Data Analyst | Person | Analyzes data, writes, submits SQL queries, builds dashboards, reports, validates data marts, metrics, analytical slices. | Uses Browser |
| 27 | 7.4 | Data Scientist | Person | Prepares datasets, performs EDA, experiments, feature engineering, trains and evaluates models. | Uses Browser, IDE, Git, SSH |
| 28 | 7.5 | MLOps Engineer | Person | Prepares models for deployment, manages artifacts, serving endpoints, monitoring, and the ML lifecycle. | Uses Browser, IDE, Git, SSH |
| 29 | 7.6 | AI Engineer | Person | Develops and tests AI agents/assistents, MCP prompts, resources, tools, skills, and n8n workflows. | Uses Browser, IDE, Git, SSH |
| 30 | 7.7 | Data Steward | Person | Manages metadata, glossary, ownership, domains, documentation, data quality, and governance context. | Uses Browser |
| 31 | 7.8 | Business User | Person | Uses dashboards, reports, analytical views, and AI assistants for business analysis and decision-making. | Uses Browser |
| 32 | 8 | Patient Application | External System | Serves the patient web and mobile application, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 33 | 9 | Appointment Booking | External System | Provides scheduling for medical services, specialists, diagnostic procedures, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 34 | 10 | Medical Marketplace | External System | Supports sales, catalog management, recommendations, order placement, seller assistance for medical services, products, service packages, laboratory tests, with embedded Patient AI Assistant, Partner AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 35 | 11 | Telemedicine | External System | Provides online medical consultations, with embedded Doctor AI Assistant, Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 36 | 12 | Medical Documentation Management | External System | Provides patient medical history, documents, medical reports, lab test results, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 37 | 13 | Smart Device Health & Wellness | External System | Performs smart device-based health monitoring and recommendations, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 38 | 14 | Corporate Client Workspace | External System | Provides corporate reporting on programs, limits, SLAs, reconciliations, with embedded Corporate Client AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 39 | 15 | Partner Workspace | External System | Workspace for clinics and their personnel, with embedded Doctor AI Assistant, Partner AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 40 | 16 | Call Center & CRM | External System | Analytical CRM and contact center with embedded Marketer AI Assistant, Call Center Operator AI Assistant support. | REST API Client, Kafka Consumer/Producer, OpenSearch Client, ClickHouse Client, HTTPS Client |
| 41 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |
| 42 | 18 | External AI Model Services | External System | Provide external LLM, VLM, embedding and reranking model endpoints for platform components. | LLM API, VLM API, Embedding API, Reranking API |


## Diagram Relationships

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Retrieval of access secrets for platform services | Vault API / HTTPS |
| 2 | 7 | 3 | Enterprise Data, ML and AI Platform | 5 | LDAP Service | Retrieval of user accounts, groups and user attributes for authentication and authorization in platform services and storage systems | LDAP / mTLS |
| 3 | 8 | 3 | Enterprise Data, ML and AI Platform | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 4 | 45 | 3.5.3 | AI Enrichment Processor | 3.7.5 | Computational Services Runtime | Publishes computation request events, consumes computation response events | Kafka protocol / mTLS, REST API / HTTPS |
| 5 | 55, 76, 77, 78, 79, 80, 81 | 3.8 | Data Delivery Layer | 3.5 | Data Marts Layer | Retrieves Data Marts data | Kafka protocol / mTLS, Trino API HTTPS, ClickHouse HTTPS, OpenSearch API / HTTPS, Bolt / mTLS, S3 API / HTTPS |
| 6 | 60 | 3.5.12 | Search & RAG Builder | 3.7.5 | Computational Services Runtime | Sends embedding and model inference requests for RAG, receives embeddings and model responses | Model Inference API / HTTPS |
| 7 | 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Sending platform logs, metrics and component status | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 8 | 68 | 3.7.2 | Enterprise AI Agents Runtime | 3.7.4 | MCP Server | Retrieval of MCP prompts, resources and tools | MCP over HTTPS / SSE, mTLS |
| 9 | 69 | 3.7.3 | AI Automation Runtime | 3.7.4 | MCP Server | Retrieves MCP prompts,  resources, tools and proxied MCP capabilities | MCP over HTTPS / SSE, mTLS |
| 10 | 70 | 3.7.4 | MCP Server | 3.8 | Data Delivery Layer | Retrieves Delivery Services data | Kafka protocol / mTLS, Trino API HTTPS,  ClickHouse HTTPS,  OpenSearch API / HTTPS,  Bolt / mTLS, S3 API / HTTPS |
| 11 | 71 | 3.7.4 | MCP Server | 3.1.2 | DataHub MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 12 | 72 | 3.7.4 | MCP Server | 3.7.1 | Agent Data Store | Read and Write Data | PostgreSQL Wire protocol / mTLS |
| 13 | 73 | 3.7.4 | MCP Server | 3.10.8 | Data & AI Lab MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 14 | 74 | 3.7.4 | MCP Server | 3.7.5 | Computational Services Runtime | Retrieval of inference, LLM responses, computations | REST API/HTTPS,  Kafka protocol / mTLS |
| 15 | 75 | 3.7.5 | Computational Services Runtime | 18 | External AI Model Services | Sends external model requests, receives LLM, VLM, embedding and reranking responses | Provider model APIs / HTTPS |
| 16 | 90 | 3.10.2 | ML Factory | 3.7.5 | Computational Services Runtime | Retrieves deployment and execution tasks, sends execution status | GitLab CI/CD, Kubernetes API / HTTPS |
| 17 | 91 | 3.10.2 | ML Factory | 3.10.7 | Gitlab | Sending and receiving training code, pipeline definitions, training  configs and container images | Git over HTTPS, OCI HTTPS |
| 18 | 97 | 3.10.7 | Gitlab | 3.7.4 | MCP Server | CI/CD deploy of MCP server, tools, resources and prompts | GitLab CI/CD, Kubernetes API / HTTPS |
| 19 | 98 | 3.10.7 | Gitlab | 3.7.3 | AI Automation Runtime | CI/CD deploy of configs and workflows | GitLab CI/CD, n8n API / HTTPS |
| 20 | 99 | 3.10.7 | Gitlab | 3.7.2 | Enterprise AI Agents Runtime | CI/CD deploy of AI Agents code | GitLab CI/CD, Kubernetes API / HTTPS |
| 21 | 114 | 3.12.1 | L4–L7 Proxy / Gateway | 3.7.2 | Enterprise AI Agents Runtime | Requests to AI Agent UI, sending user messages and receiving agent responses | HTTPS, WSS, mTLS |
| 22 | 115 | 3.12.1 | L4–L7 Proxy / Gateway | 3.7.3 | AI Automation Runtime | Requests to n8n UI, workflow management API, receiving UI and API responses | REST API, HTTPS, mTLS |
| 23 | 116 | 3.12.1 | L4–L7 Proxy / Gateway | 3.7.5 | Computational Services Runtime | Requests to compution APIs and  receiving compution  API results | REST API, HTTPS, Kafka protocol, mTLS |
| 24 | 126 | 3.12.1 | L4–L7 Proxy / Gateway | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 25 | 130 | 6 | Identity Provider | 5 | LDAP Service | Retrieval of user accounts, groups and user attributes for SSO, authentication, and authorization | LDAP / mTLS |
| 26 | 131 | 7 | Users | 6 | Identity Provider | User authentication and retrieval of identity tokens for access to platform services | OpenID Connect / HTTPS |
| 27 | 132 | 7.1 | DevOps Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with GitLab and access to production environment to deploy infrastructure and DevOps AI Agent for delegated DevOps work | VPN, HTTPS, WSS, SSH |
| 28 | 135 | 7.2 | Data Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client GitLab, DE Environments, Dagster Control Plane, User ETL, ClickHouse UI, Schema Registry to develop and operate data pipelines, Data Engineering AI Agent for delegated data engineering work | VPN, HTTPS, WSS, SSH |
| 29 | 136 | 7.3 | Data Analyst | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence, SQL Web Client to analyze data and prepare reports, Data Analyst AI Agent for delegated analytical work | VPN, HTTPS, WSS |
| 30 | 137 | 7.4 | Data Scientist | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client, Jupyter Notebooks to analyze data and prototype models, Data Science AI Agent for delegated data science work | VPN, HTTPS, WSS |
| 31 | 138 | 7.5 | MLOps Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Object Storage Web Client, ML Factory, GitLab, ML Services to train, deploy, serve, monitor models, MLOps AI Agent for delegated MLOps work | VPN, HTTPS, WSS, SSH |
| 32 | 139 | 7.6 | AI Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with bject Storage Web Client, Search & RAG Web Client, GitLab, AI Automation Environments, AI Factory to develop AI agents, MCP artifacts, AI workflows, AI Engineering AI Agent for delegated AI engineering work | VPN, HTTPS, WSS, SSH |
| 33 | 140 | 7.7 | Data Steward | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with DataHub Services to manage metadata, ownership, documentation,  data quality and governance, Data Governance AI Agent for delegated governance work | VPN, HTTPS, WSS |
| 34 | 141 | 7.8 | Business User | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence to analyze business metrics and make decisions, Business Analysis and Decision AI Agent for delegated business analysis and decision support | VPN, HTTPS, WSS |
| 35 | 142 | 8 | Patient Application | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient and risk profiles, segments, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 36 | 143 | 9 | Appointment Booking | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of doctor and clinic profiles, matching recommendations, AI assistent data | (REST API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 37 | 144 | 10 | Medical Marketplace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of medical commerce profiles, segments, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 38 | 145 | 11 | Telemedicine | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient and doctor profiles, documents, consultation summaries, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 39 | 146 | 12 | Medical Documentation Management | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of digitized medical data, document summaries, OCR/parsing results, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 40 | 147 | 13 | Smart Device Health & Wellness | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient profiles, scores, alert scores, forecasts, monitoring  recommendations, AI assistent data | REST API, Kafka protocol, OpenSearch API, HTTPS, mTLS |
| 41 | 148 | 14 | Corporate Client Workspace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of reports on corporate programs, limit usage, service SLAs, reconciliations, AI assistent data | REST API, HTTPS, mTLS |
| 42 | 149 | 15 | Partner Workspace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of partner profiles, ratings, demand metrics, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 43 | 150 | 16 | Call Center & CRM | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of CRM profiles, interaction summaries,  scores, segments, recommendations, AI assistent data | REST API, Kafka protocol, OpenSearch API, ClickHouse HTTP API, HTTPS, mTLS |
| 44 | AI1 | 3.7.3 | AI Automation Runtime | 3.7.5 | Computational Services Runtime | Sends inference requests from AI Agent nodes used by  assistants, receives model responses and usage metadata | LiteLLM Proxy API / HTTPS |
| 45 | AI2 | 3.7.2 | Enterprise AI Agents Runtime | 3.7.5 | Computational Services Runtime | Sends inference requests for agent base models, receives model responses and usage metadata | LiteLLM Proxy API / HTTPS |


---

<p align="center"><a href="C3-Data-Mart-Using-Profile-360-as-an-Example">← Back</a> &nbsp;|&nbsp; <a href="C3-MCP-Server">Next →</a></p>
