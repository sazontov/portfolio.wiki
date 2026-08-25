<p align="right"><a href="C3-MCP-Сервер">РУС</a></p>

MCP Server provides enterprise AI agents and AI automations with a single secure access point to platform capabilities. Through it, clients discover and invoke MCP tools, resources, and prompts for working with data, metadata, memory, knowledge, skills, computations, and platform services.

The component is implemented on FastMCP as a federated MCP Gateway. It maintains secure client connections, verifies user and agent access to the requested capability, validates the request and result, determines the target route, and proxies the call to a specialized MCP server.

## Architectural Diagram

[![C3 MCP Server](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MCP-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MCP-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MCP-C3.svg)

## MCP Server Purpose

Enterprise AI Agents Runtime and AI Automation Runtime connect to MCP Server. Clients use MCP Streamable HTTP/SSE with mTLS and work with a unified catalog of tools, resources, and prompts.

Connected MCP servers specialize in individual subject areas. Some provide access to data and analytical services, while others serve metadata, memory, knowledge, skills, computations, and laboratory operations. The federated gateway combines these capabilities under a common access point and routes each request to its owner.

MCP Server performs the following functions:

- receives MCP requests from agent runtimes and automations;
- validates Bearer JWT and creates an authenticated context;
- maps the user and agent to the requested MCP capability;
- executes pre-validation and post-validation chains;
- routes tools, resources, and prompts by namespace;
- proxies requests and responses between clients and specialized MCP servers;
- sends logs, metrics, and component status to the observability service.

## Federation of MCP Capabilities with FastMCP

[FastMCP](https://gofastmcp.com/getting-started/welcome) provides MCP server and client primitives, server composition, Proxy Provider, and a middleware mechanism. These capabilities form the technology foundation of the federated gateway.

Each connected MCP server is mounted by URL and assigned its own namespace. Generalized example:

```python
from fastmcp import FastMCP
from fastmcp.server import create_proxy

gateway = FastMCP("Enterprise MCP Gateway")
gateway.mount(
    create_proxy("https://service.platform.example/mcp"),
    namespace="service",
)
```

The `.mount()` method includes the connected server’s tools, resources, and prompts in the federated model. `create_proxy(URL)` creates a proxy to the remote MCP endpoint, while `namespace` adds a prefix to capability names. MCP Request Router uses this prefix to select the route.

The MCP Proxy Clients container contains a separate FastMCP ProxyClient for each connected MCP server. The clients maintain connections, send namespaced requests, and return MCP responses and errors. The mapping between specific clients and servers is provided in the diagram object and relationship tables.

Documentation: [FastMCP server composition](https://gofastmcp.com/servers/composition), [FastMCP Proxy Provider](https://gofastmcp.com/servers/providers/proxy), [FastMCP Server components](https://gofastmcp.com/servers/server).

## Core Components

The internal MCP request path consists of five sequentially connected components:

`HTTP/SSE Transport Server → Capability Auth → Tool Guard Middleware → MCP Request Router → MCP Proxy Clients`

The execution result or error returns in the reverse direction and passes post-validation before being sent to the client.

### HTTP/SSE Transport Server

HTTP/SSE Transport Server serves connections from Enterprise AI Agents Runtime and AI Automation Runtime. The component is built on FastAPI and Uvicorn and accepts MCP Streamable HTTP/SSE traffic with mTLS.

For each call, the transport server creates an internal context and passes the following to Capability Auth:

- Bearer JWT;
- user context;
- agent context;
- requested capability;
- MCP request data.

After processing is complete, the component serializes the MCP response or controlled error and sends the result to the client.

Documentation: [deploying FastMCP over HTTP](https://gofastmcp.com/deployment/http), [FastMCP integration with FastAPI](https://gofastmcp.com/integrations/fastapi), [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25).

### Capability Auth

Capability Auth validates JWT and authorizes tools, resources, and prompts for the user–agent combination. The component uses FastMCP `JWTVerifier`, PyJWT, SQLAlchemy, and asyncpg.

Public keys for JWT validation are retrieved from Keycloak through JWKS/HTTPS. After validating the token, Capability Auth accesses the Capability RBAC database in Agent Data Store over PostgreSQL Wire Protocol/TLS. The database contains mappings of users and agents to roles and permitted tools, resources, and prompts.

Capability Auth maps the user and agent context to the requested capability and produces an `allow/deny` decision. An `allow` decision is accompanied by the authenticated user–agent context and passed to Tool Guard Middleware. A `deny` decision is returned to the client as a controlled rejection.

Documentation: [FastMCP authentication](https://gofastmcp.com/servers/auth/authentication), [token validation](https://gofastmcp.com/servers/auth/token-verification), [FastMCP and Keycloak](https://gofastmcp.com/integrations/keycloak), [PyJWT](https://pyjwt.readthedocs.io/).

### Tool Guard Middleware

Tool Guard Middleware is a custom platform component implemented in Python using the FastMCP middleware mechanism. It validates MCP capability input and output.

The component receives the authenticated user–agent context, requested capability, Capability Auth decision, and request data. It then accesses the Validations database in Agent Data Store over PostgreSQL Wire Protocol/TLS. The database stores bindings of pre-validation and post-validation chains to MCP capabilities, validator configurations, and execution order.

The pre-validation chain validates the request before routing. A successful result is passed to MCP Request Router, while a controlled rejection is returned to the client. After capability execution, the post-validation chain validates the result or error before the response is produced for the agent.

Documentation for the extension mechanism: [FastMCP Middleware](https://gofastmcp.com/servers/middleware).

### MCP Request Router

MCP Request Router receives the validated request together with the user–agent context. The component analyzes the prefix of the tool, resource, or prompt and selects the corresponding client in MCP Proxy Clients.

The router passes the request to the selected client, receives an MCP response or error, and sends the result to Tool Guard Middleware for post-validation.

### MCP Proxy Clients

MCP Proxy Clients contains dedicated client implementations based on FastMCP ProxyClient. The selected client sends the request to a specialized MCP server using MCP over HTTPS and returns the result to MCP Request Router.

The specialized MCP server converts the MCP call into a request to the corresponding platform interface: a Data Delivery Layer API, metadata service, Agent Data Store database, laboratory service, or Computational Services Runtime.

## MCP Request Processing Use Case

1. Enterprise AI Agents Runtime or AI Automation Runtime creates a request to a tool, resource, or prompt.
2. HTTP/SSE Transport Server receives the request over MCP Streamable HTTP/SSE with mTLS.
3. The transport server passes the Bearer JWT, user and agent context, requested capability, and request data to Capability Auth.
4. Capability Auth validates the JWT using Keycloak public keys retrieved through JWKS/HTTPS.
5. Capability Auth reads the user and agent mapping to the requested capability from the Capability RBAC database.
6. An `allow` decision creates an authenticated context and continues processing; a `deny` decision terminates the request with a controlled rejection.
7. Tool Guard Middleware reads the pre-validation and post-validation chains, validator configurations, and execution order from the Validations database.
8. Tool Guard Middleware performs pre-validation of the input request.
9. MCP Request Router determines the route by namespace and selects an MCP Proxy Client.
10. MCP Proxy Client sends the request to a specialized MCP server using MCP over HTTPS.
11. The specialized MCP server performs the domain operation and returns a result or error.
12. MCP Proxy Client passes the response to MCP Request Router, after which the result is sent to Tool Guard Middleware.
13. Tool Guard Middleware performs post-validation of the result or error.
14. HTTP/SSE Transport Server returns the validated MCP response or controlled rejection to the client.
15. MCP Server sends logs, metrics, and component status to Logging and Monitoring Service.

## Access Control for MCP Capabilities

Access is based on the sequential application of transport protection, authentication, and capability authorization.

**mTLS** protects the connection between the client runtime and HTTP/SSE Transport Server. Certificates and the trusted chain confirm the identity of the network communication participants.

**Bearer JWT** contains the user context and is validated in Capability Auth. Keycloak publishes public keys through JWKS/HTTPS, while FastMCP `JWTVerifier` and PyJWT perform technical token validation.

**Capability RBAC** stores mappings of users and agents to roles and permitted MCP capabilities. Capability Auth reads these data and makes a decision for a specific combination of user, agent, and tool, resource, or prompt.

**Vault** provides platform services with secrets, certificates, and credentials through Vault API/HTTPS.

**Logging and Monitoring Service** collects MCP Server logs and metrics. OpenSearch is used for logs, Prometheus for metrics and component status, and Grafana for operational dashboards.

## MCP Call Validation

Tool Guard Middleware executes two assigned chains around a capability call:

```text
authenticated request
    → pre-validation
    → capability routing and execution
    → result post-validation
    → response to the agent
```

The Validations database contains the association between an MCP capability and validation chains, the configuration of each validator, and execution order. Tool Guard Middleware loads this configuration and executes the validators sequentially.

Pre-validation operates on the user–agent context, requested capability, and input data. The validation result determines whether the request is passed to MCP Request Router or a controlled rejection is produced.

Post-validation operates on the result or error received from the specialized MCP server. Successful validation passes the response to HTTP/SSE Transport Server, while rejection produces a controlled result for the agent.

Validation of LLM requests and LLM outputs is performed in Computational Services Runtime. Its architecture will be described in the article **“C3 Computational Services Runtime”**.

## Agent Data Store Usage

Agent Data Store is built on PostgreSQL and contains the agent system state databases: User Memory, Agent Memory, Interaction History, Session Memory, Knowledge Base, Base Skills, Shared Skills, User Skills, Evolution, Capability RBAC, and Validations.

The MCP system uses Agent Data Store in two ways:

- Capability Auth and Tool Guard Middleware read control data for authorization and validation of the current call;
- specialized MCP servers provide agents with tools, resources, and prompts for working with memory, knowledge, skills, and evolution data.

All MCP component access to Agent Data Store uses PostgreSQL Wire Protocol/TLS.

### User, Agent, and Session Memory

Agent Memory MCP Server provides tools, resources, and prompts for four databases:

- **User Memory** stores long-term user facts, preferences, settings, goals, and persistent personal context;
- **Agent Memory** stores agent observations, decisions, execution experience, learned context, and persistent internal state;
- **Interaction History** stores conversations, tool calls, responses, events, and other interactions among users, agents, and platform services;
- **Session Memory** stores temporary context, working state, and intermediate results for active sessions.

Agent Memory MCP Server reads and updates these databases. Enterprise AI Agents Runtime works with memory through MCP capabilities, while the PostgreSQL connection is handled by the specialized server.

### Knowledge Base

Knowledge Base stores structured facts, entities, relations, rules, hypotheses, and the current model of the domain. Knowledge Base MCP Server provides tools, resources, and prompts for reading and updating these data.

The agent retrieves domain context through MCP, applies it when planning and performing operations, and stores validated changes through Knowledge Base MCP Server capabilities.

### Base Skills, Shared Skills, and User Skills

Skills MCP Server provides governed access to three skill databases:

- **Base Skills** stores the platform’s initial trusted skill set, its versions, and execution parameters;
- **Shared Skills** stores governed reusable skills, versions, publication states, and sharing rules;
- **User Skills** stores user-specific skill instances, adaptations, configurations, and activation settings.

A new Shared Skill version is applied when the skill is installed for new users. An existing User Skill retains its current version until an explicit update, reset, disable, or deletion command is issued. Skills MCP Server handles reading, installation, and management of these objects.

### Evolution

Evolution stores accumulated execution evidence, change proposals, evaluations, approval states, and promotion history. Evolution MCP Server provides tools, resources, and prompts for analyzing experience, preparing proposals, evaluating changes, and promoting approved versions to shared skills and agent knowledge models.

### Capability RBAC and Validations

The **Capability RBAC** database contains mappings of users and agents to roles and permitted tools, resources, and prompts. Capability Auth reads these data when processing each request.

The **Validations** database contains bindings of pre-validation and post-validation chains to MCP capabilities, validator configurations, and execution order. Tool Guard Middleware reads these data before executing validations.

## Agent Data Store in the Agent Process

A typical agent process uses Agent Data Store databases as follows:

1. the agent retrieves user, agent, and session memory through Agent Memory MCP Server;
2. Knowledge Base MCP Server provides structured knowledge and domain context;
3. Skills MCP Server provides base, shared, and user skills;
4. the agent invokes platform tools, resources, and prompts through the federated MCP Server;
5. Agent Memory MCP Server updates Session Memory and Interaction History;
6. validated facts are stored in User Memory, Agent Memory, or Knowledge Base through the corresponding MCP capabilities;
7. Evolution MCP Server records execution evidence and supports the evolution of shared skills and knowledge models.

Each call passes through Capability Auth, pre-validation, routing, and post-validation. Agent Data Store provides the agent system with governed state throughout the process.

## Core Integrations

Internal and external integrations are grouped by purpose:

- **Enterprise AI Agents Runtime and AI Automation Runtime** receive tools, resources, prompts, and proxied capabilities through HTTP/SSE Transport Server;
- **specialized data MCP servers** access Data Delivery Layer APIs and analytical tools;
- **Agent Data Store MCP servers** work with memory, knowledge, skills, and evolution data in PostgreSQL;
- **platform MCP servers** provide metadata, computational, and laboratory capabilities;
- **Keycloak** provides public keys for JWT validation;
- **HashiCorp Vault** provides secrets, certificates, and credentials;
- **Logging and Monitoring Service** receives logs, metrics, and component status;
- **GitLab CI/CD** deploys MCP Server, tools, resources, and prompts through Kubernetes API/HTTPS.

## Technologies

| Technology | Usage |
|---|---|
| [FastMCP](https://gofastmcp.com/getting-started/welcome) | Federated MCP Gateway, server composition, Proxy Provider, routing, and middleware extension points |
| [FastAPI](https://fastapi.tiangolo.com/) and [Uvicorn](https://www.uvicorn.org/) | HTTP/SSE Transport Server and asynchronous processing of client connections |
| FastMCP `JWTVerifier` and [PyJWT](https://pyjwt.readthedocs.io/) | Bearer JWT validation in Capability Auth |
| [SQLAlchemy asyncio](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html) and [asyncpg](https://magicstack.github.io/asyncpg/current/) | Asynchronous access by MCP components to PostgreSQL |
| [PostgreSQL](https://www.postgresql.org/docs/current/) | Agent Data Store databases |
| [Pydantic](https://docs.pydantic.dev/latest/concepts/models/) | Typed data models for internal MCP servers |
| MCP Streamable HTTP/SSE and mTLS | Secure connection between agent runtimes and HTTP/SSE Transport Server |
| MCP over HTTPS | Proxying between MCP Proxy Clients and specialized MCP servers |

FastMCP provides the protocol and composition foundation. Capability Auth implements platform authorization for the user and agent, Tool Guard Middleware performs assigned validation of MCP capability input and output, and specialized MCP servers encapsulate interaction with domain services and stores.

## Conclusion


MCP Server combines enterprise MCP capabilities into a federated access point. A request sequentially passes through HTTP/SSE Transport Server, Capability Auth, Tool Guard Middleware, MCP Request Router, and MCP Proxy Clients. The response returns through the same path and passes post-validation before being sent to the agent.

Capability Auth uses the Capability RBAC database to validate the mapping of the user and agent to a capability. Custom Tool Guard Middleware uses the Validations database to execute request and result validation chains. Agent Data Store provides memory, knowledge, skills, history, session state, and evolution data through specialized MCP servers.

LLM output validation is performed in Computational Services Runtime and described in the article [C3 Computational Services Runtime](C3-Computational-Services-Runtime).

## Diagram Objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2 | 3.1 | Metadata Layer | Container | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata. | DataHub |
| 3 | 3.1.2 | DataHub MCP Server | Component | Exposes tools, prompts and resources for agent access to metadata. | FastMCP, DataHub |
| 4 | 3.5 | Data Marts Layer | Container | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 5 | 3.5.4 | Analytical Data Marts | Component | Stores prepared analytical data. | Apache Iceberg, S3/MinIO, Hive Metastore, Trino |
| 6 | 3.5.9 | In-Memory Store | Component | Stores data for low-latency access. | Redis |
| 7 | 3.5.10 | Stream Enrichment Processor | Component | Enriches events with data mart attributes. | Apache Flink |
| 8 | 3.5.11 | Hot Storage | Component | Stores events from Kafka and hot data from Iceberg. | ClickHouse |
| 9 | 3.5.14 | Search & RAG Store | Component | Stores online profiles, search documents, RAG indexes, chunks, embeddings, metadata, graph relations, and geo indexes. | OpenSearch |
| 10 | 3.5.16 | Graph Store | Component | Stores data as a native graph structure. | Neo4j |
| 11 | 3.5.17 | Secure File Store | Component | Stores original and anonymized files, metadata and processing tags. | MinIO/S3, bucket encryption |
| 12 | 3.7 | Artificial Intelligence Layer | Container | Provides secure production runtime environments for AI agents, AI assistants, AI automation, ML/DL/LLM model deployment and computing services, an MCP server, and agentic memory. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models |
| 13 | 3.7.1 | Agent Data Store | Container | Serves DBs: User Memory, Agent Memory, Knowledge Base, Interaction History, Session Memory, Base Skills, User Skills, Shared Skills, Capability RBAC, Validations, Evolution, AI Automation. | PostgreSQL |
| 14 | 3.7.1.1 | User Memory | Component | Stores long-term user facts, preferences, settings, goals and persistent personal context. | PostgreSQL |
| 15 | 3.7.1.2 | Agent Memory | Component | Stores agent observations, decisions, execution experience, learned context and persistent internal state. | PostgreSQL |
| 16 | 3.7.1.3 | Interaction History | Component | Stores conversations, tool calls, responses, events and other interactions between users, agents and platform services. | PostgreSQL |
| 17 | 3.7.1.4 | Session Memory | Component | Stores temporary context, working state and intermediate results for active sessions. | PostgreSQL |
| 18 | 3.7.1.5 | Knowledge Base | Component | Stores structured facts, entities, relationships, rules, hypotheses and the agent’s current model of the domain and environment. | PostgreSQL |
| 19 | 3.7.1.6 | Base Skills | Component | Stores immutable platform skills supplied as the initial trusted skill set for agents. Agents can read and install them but cannot modify them. | PostgreSQL |
| 20 | 3.7.1.7 | Shared Skills | Component | Stores governed reusable skills created or evolved from successful usage patterns and shared across agents of a defined type or domain. New versions are installed for new users by default and do not overwrite existing adapted User Skills unless an explicit update, reset, disable or deletion command is issued. | PostgreSQL |
| 21 | 3.7.1.8 | User Skills | Component | Stores mutable skill instances installed or created for a specific user. Agents may adapt these copies after validation without changing the source Base or Shared Skill. | PostgreSQL |
| 22 | 3.7.1.9 | Evolution | Component | Stores accumulated execution evidence, change proposals, evaluations, approval states and promotion history used to evolve shared skills and agent knowledge models. | PostgreSQL |
| 23 | 3.7.1.10 | Validations | Component | Stores declarative bindings of pre-execution and post-execution validation chains to MCP capabilities, including validator configuration and execution order. | PostgreSQL |
| 24 | 3.7.1.11 | Capability RBAC | Component | Stores mappings of users and agents to roles and permitted capabilities, including tools, resources and prompts. | PostgreSQL |
| 25 | 3.7.2 | Enterprise AI Agents Runtime | Component | Provides an execution environment for AI agents and AI teams. | Hermes, Paperclip |
| 26 | 3.7.3 | AI Automation Runtime | Component | Provides secure production execution of AI pipelines and AI automation of AI assistants built into business applications. | n8n, Supabase |
| 27 | 3.7.4 | MCP Server | Container | Provides unified access to MCP tools, prompts, and platform resources, applying RBAC validation for agent and user credentials, along with pre- and post-validation chains for requests and response results. | FastMCP |
| 28 | 3.7.4.1 | Trino MCP Server | Component | Exposes tools, resources and prompts for catalog exploration, schema inspection and analytical SQL queries. | tuannvm/mcp-trino |
| 29 | 3.7.4.2 | Superset MCP Server | Component | Exposes tools, resources and prompts for dataset exploration, SQL queries, charts and dashboards. | Apache Superset MCP Service, FastMCP |
| 30 | 3.7.4.3 | ClickHouse MCP Server | Component | Exposes tools, resources and prompts for OLAP queries, schema exploration and analytical data access. | ClickHouse/mcp-clickhouse |
| 31 | 3.7.4.4 | Kafka MCP Server | Component | Exposes tools, resources and prompts for topic management, message operations and broker monitoring. | confluentinc/mcp-confluent |
| 32 | 3.7.4.5 | Redis MCP Server | Component | Exposes tools, resources and prompts for key-value data, JSON documents, TTL management and vector search. | redis/mcp-redis |
| 33 | 3.7.4.6 | RAG-Anything MCP Server | Component | Exposes tools, resources and prompts for multimodal indexing, knowledge retrieval and RAG operations. | jesse-merhi/rag-anything-mcp |
| 34 | 3.7.4.7 | OpenSearch MCP Server | Component | Exposes tools, resources and prompts for index discovery, mappings, Query DSL and vector search, cluster diagnostics. | opensearch-project/opensearch-mcp-server-py |
| 35 | 3.7.4.8 | Neo4j MCP Server | Component | Exposes tools, resources and prompts for graph exploration, Cypher queries and graph search. | neo4j-contrib/mcp-neo4j |
| 36 | 3.7.4.9 | S3 MCP Server | Component | Exposes tools for bucket discovery, object browsing, metadata retrieval, reading, writing, copying, deletion, presigned URL generation. | txn2/mcp-s3, MCP Go SDK, AWS SDK for Go v2 |
| 37 | 3.7.4.10 | Computational Services MCP Server | Component | Exposes tools, resources and prompts for discovering and invoking ML, DL, LLM and deterministic computational services. | FastMCP, HTTPX, LiteLLM Python SDK, Kafka Client, Kubernetes Python Client, Pydantic |
| 38 | 3.7.4.11 | MCP Proxy Clients | Container | Contains a dedicated client implementation for each connected MCP server, maintains connections, routes namespaced tool, resource, prompt requests. | FastMCP ProxyClient |
| 39 | 3.7.4.11.1 | Trino MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 40 | 3.7.4.11.2 | Superset MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 41 | 3.7.4.11.3 | ClickHouse MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 42 | 3.7.4.11.4 | Kafka MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 43 | 3.7.4.11.5 | Redis MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 44 | 3.7.4.11.6 | RAG-Anything MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 45 | 3.7.4.11.7 | OpenSearch MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 46 | 3.7.4.11.8 | Neo4j MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 47 | 3.7.4.11.9 | S3 MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 48 | 3.7.4.11.10 | Computational Services MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 49 | 3.7.4.11.11 | DataHub MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 50 | 3.7.4.11.12 | Data & AI Lab MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 51 | 3.7.4.11.13 | Evolution MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 52 | 3.7.4.11.14 | Skills MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 53 | 3.7.4.11.15 | Knowledge Base MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 54 | 3.7.4.11.16 | Agent Memory MCP Client | Component | Proxies MCP requests and responses. | FastMCP ProxyClient |
| 55 | 3.7.4.12 | HTTP/SSE Transport Server | Component | Maintains persistent network SSE connections with AI clients. | FastAPI, Uvicorn |
| 56 | 3.7.4.13 | Capability Auth | Component | Validates JWT tokens and authorizes tools, resources and prompts for the user–agent combination. | FastMCP JWTVerifier, PyJWT, SQLAlchemy, asyncpg |
| 57 | 3.7.4.14 | Tool Guard Middleware | Component | Executes validators chains BEFORE and AFTER tool execution. | FastMCP, Python |
| 58 | 3.7.4.15 | MCP Request Router | Component | Analyzes prefixes in tool names and routes calls accordingly. | FastMCP Core Orchestrator |
| 59 | 3.7.4.16 | Evolution MCP Server | Component | Exposes tools, resources and prompts for analyzing execution evidence, creating and evaluating improvement proposals, tracking approvals, promoting approved changes to agent knowledge models and shared skills. | FastMCP, SQLAlchemy, asyncpg, Pydantic |
| 60 | 3.7.4.17 | Skills MCP Server | Component | Exposes tools, resources and prompts for base, user-specific and shared skills. | FastMCP, SQLAlchemy, asyncpg, Pydantic |
| 61 | 3.7.4.18 | Knowledge Base MCP Server | Component | Exposes tools, resources and prompts for structured facts, entities, relationships, rules, hypotheses and the agent’s current model of the domain and environment. | FastMCP, SQLAlchemy, asyncpg, Pydantic |
| 62 | 3.7.4.19 | Agent Memory MCP Server | Component | Exposes tools, resources and prompts for user memory, agent memory, interaction history, session memory and evolution data. | FastMCP, SQLAlchemy, asyncpg, Pydantic |
| 63 | 3.7.5 | Computational Services Runtime | Component | Hosts, executes, proxies ML/DL/LLM/deterministic services. | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy |
| 64 | 3.8 | Data Delivery Layer | Container | Provides reverse-proxy APIs, cache access, streaming topics for controlled data delivery to consumers. | Envoy, Webdis, Kafka |
| 65 | 3.8.1 | Analytical Data Marts API | Component | Proxies requests to analytical marts. | Envoy |
| 66 | 3.8.2 | In-Memory Store API | Component | Provides HTTP access to cache records. | Webdis |
| 67 | 3.8.3 | Streaming Delivery Topics | Component | Stores and delivers streaming data. | Kafka |
| 68 | 3.8.4 | Hot Marts API | Component | Proxies requests to hot analytical data. | Envoy |
| 69 | 3.8.5 | Search & RAG API | Component | Proxies requests to search and RAG context. | Envoy |
| 70 | 3.8.6 | Graph Marts API | Component | Proxies requests to graph data. | Envoy |
| 71 | 3.8.7 | Secure File Store API | Component | Proxies requests to files. | Envoy |
| 72 | 3.9 | Analytical Tools Layer | Container | Provides tools for dashboards, SQL, notebooks, graph analysis, search and object storage browsing. | Apache Superset, CloudBeaver, JupyterHub, Neo4j Browser, OpenSearch Dashboards, OpenMaxIO Object Browser |
| 73 | 3.9.1 | Business Intelligence | Component | Provides dashboards, reports, metrics and OLAP analysis. | Apache Superset |
| 74 | 3.10 | Data & AI Lab | Container | Provides DE/ML/AI lifecycles. | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks |
| 75 | 3.10.7 | Gitlab | Component | Stores research, model, data-pipeline repositories; supports change management, review, CI/CD configuration, artifact publishing. | GitLab, Git,  CI/CD, Container Registry |
| 76 | 3.10.8 | Data & AI Lab MCP Server | Component | Exposes tools, resources and prompts for working with laboratory. | FastMCP and others |
| 77 | 4 | Logging and Monitoring Service | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 78 | 6 | Identity Provider | External System | Authenticates users, issues identity tokens and provides public keys for token validation by platform services. | Keycloak |
| 79 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |


## Diagram Relationships

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Retrieval of access secrets for platform services | Vault API / HTTPS |
| 2 | 8 | 3 | Enterprise Data, ML and AI Platform | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 3 | 55 | 3.5.10 | Stream Enrichment Processor | 3.8.3 | Streaming Delivery Topics | Publishes enriched events | Kafka protocol / mTLS |
| 4 | 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Sending platform logs, metrics and component status | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 5 | 68 | 3.7.2 | Enterprise AI Agents Runtime | 3.7.4.12 | HTTP/SSE Transport Server | Retrieval of MCP prompts, resources and tools | MCP over HTTPS / SSE, mTLS |
| 6 | 69 | 3.7.3 | AI Automation Runtime | 3.7.4.12 | HTTP/SSE Transport Server | Retrieves MCP prompts,  resources, tools and proxied MCP capabilities | MCP over HTTPS / SSE, mTLS |
| 7 | 70.1 | 3.7.4.1 | Trino MCP Server | 3.8.1 | Analytical Data Marts API | Sends metadata and analytical SQL requests, receives query results | Trino Client Protocol / HTTPS |
| 8 | 70.2 | 3.7.4.2 | Superset MCP Server | 3.9.1 | Business Intelligence | Sends dataset, chart, dashboard and query requests, receives  metadata and results | Superset REST API / HTTPS |
| 9 | 70.3 | 3.7.4.3 | ClickHouse MCP Server | 3.8.4 | Hot Marts API | Sends schema metadata and analytical SQL requests, receives schemas, query status and query results | ClickHouse / HTTPS |
| 10 | 70.4 | 3.7.4.4 | Kafka MCP Server | 3.8.3 | Streaming Delivery Topics | Sends topic and message operation requests, receives topic metadata, messages and operation results | Kafka protocol / mTLS |
| 11 | 70.5 | 3.7.4.5 | Redis MCP Server | 3.8.2 | In-Memory Store API | Sends key-value, JSON, TTL and vector search requests, receives values, metadata and search results | RESP / mTLS |
| 12 | 70.6 | 3.7.4.6 | RAG-Anything MCP Server | 3.8.5 | Search & RAG API | Sends indexing, knowledge graph and retrieval requests, receives indexing status and search results | OpenSearch REST API / HTTPS |
| 13 | 70.7 | 3.7.4.7 | OpenSearch MCP Server | 3.8.5 | Search & RAG API | Sends search, filtering and ranking requests for Person & Organization 360 profiles, receives ranked profiles and search metadata | OpenSearch REST API / HTTPS |
| 14 | 70.8 | 3.7.4.8 | Neo4j MCP Server | 3.8.6 | Graph Marts API | Sends graph traversal and Cypher requests, receives entities, relationships, paths and query results | Bolt / mTLS |
| 15 | 70.9 | 3.7.4.9 | S3 MCP Server | 3.8.7 | Secure File Store API | Sends bucket, object and metadata requests, receives object data, metadata and operation results | S3 API / HTTPS |
| 16 | 71 | 3.7.4.11.11 | DataHub MCP Client | 3.1.2 | DataHub MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 17 | 72.1 | 3.7.4.19 | Agent Memory MCP Server | 3.7.1.1 | User Memory | Reads and updates user facts, preferences, settings, goals, persistent context | PostgreSQL Wire protocol / mTLS |
| 18 | 72.2 | 3.7.4.19 | Agent Memory MCP Server | 3.7.1.2 | Agent Memory | Reads and updates agent  observations, decisions, execution experience, learned context, persistent state | PostgreSQL Wire protocol / mTLS |
| 19 | 72.3 | 3.7.4.19 | Agent Memory MCP Server | 3.7.1.3 | Interaction History | Writes and retrieves conversations, tool calls, responses, interaction events | PostgreSQL Wire protocol / mTLS |
| 20 | 72.4 | 3.7.4.19 | Agent Memory MCP Server | 3.7.1.4 | Session Memory | Reads and updates session context, working state, intermediate results | PostgreSQL Wire protocol / mTLS |
| 21 | 72.5 | 3.7.4.18 | Knowledge Base MCP Server | 3.7.1.5 | Knowledge Base | Reads and updates structured facts, entities, relationships,  rules, hypotheses, domain models | PostgreSQL Wire protocol / mTLS |
| 22 | 72.6 | 3.7.4.17 | Skills MCP Server | 3.7.1.6 | Base Skills | Retrieves immutable platform skill definitions, versions, execution parameters | PostgreSQL Wire protocol / mTLS |
| 23 | 72.7 | 3.7.4.17 | Skills MCP Server | 3.7.1.7 | Shared Skills | Reads and manages governed reusable skills, versions, publication states, sharing rules | PostgreSQL Wire protocol / mTLS |
| 24 | 72.8 | 3.7.4.17 | Skills MCP Server | 3.7.1.8 | User Skills | Reads and manages user-specific skill instances, adaptations, configurations, activation settings | PostgreSQL Wire protocol / mTLS |
| 25 | 72.9 | 3.7.4.16 | Evolution MCP Server | 3.7.1.9 | Evolution | Writes and retrieves execution evidence, change proposals,  evaluations, approval states, promotion history | PostgreSQL Wire protocol / mTLS |
| 26 | 72.10 | 3.7.4.13 | Capability Auth | 3.7.1.11 | Capability RBAC | Reads user–agent capability mappings and permissions for tools, resources and prompts | PostgreSQL Wire protocol / mTLS |
| 27 | 72.11 | 3.7.4.14 | Tool Guard Middleware | 3.7.1.10 | Validations | Reads pre-validation and post-validation chains, validator configurations and execution order | PostgreSQL Wire protocol / mTLS |
| 28 | 73 | 3.7.4.11.12 | Data & AI Lab MCP Client | 3.10.8 | Data & AI Lab MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 29 | 74 | 3.7.4.10 | Computational Services MCP Server | 3.7.5 | Computational Services Runtime | Retrieval of inference, LLM responses, computations | REST API/HTTPS,  Kafka protocol / mTLS |
| 30 | 76 | 3.8.1 | Analytical Data Marts API | 3.5.4 | Analytical Data Marts | Retrieval of business data, reference data, and dimensions | Trino Client REST API / HTTPS |
| 31 | 77 | 3.8.2 | In-Memory Store API | 3.5.9 | In-Memory Store | Retrieves cache records | RESP/mTLS |
| 32 | 78 | 3.8.4 | Hot Marts API | 3.5.11 | Hot Storage | Retrieval of events, aggregates, and operational snapshots | ClickHouse / HTTPS |
| 33 | 79 | 3.8.5 | Search & RAG API | 3.5.14 | Search & RAG Store | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 34 | 80 | 3.8.6 | Graph Marts API | 3.5.16 | Graph Store | Retrieves graph data | Bolt / mTLS |
| 35 | 81 | 3.8.7 | Secure File Store API | 3.5.17 | Secure File Store | Retrieves protected objects | S3 API / HTTPS |
| 36 | 83.1 | 3.9.1 | Business Intelligence | 3.8.1 | Analytical Data Marts API | Retrieves analytical data | Trino Client Protocol / HTTPS |
| 37 | 83.2 | 3.9.1 | Business Intelligence | 3.8.4 | Hot Marts API | Retrieves hot analytical data | ClickHouse HTTPS |
| 38 | 97 | 3.10.7 | Gitlab | 3.7.4 | MCP Server | CI/CD deploy of MCP server, tools, resources and prompts | GitLab CI/CD, Kubernetes API / HTTPS |
| 39 | AI1 | 3.7.3 | AI Automation Runtime | 3.7.5 | Computational Services Runtime | Sends inference requests from AI Agent nodes used by  assistants, receives model responses and usage metadata | LiteLLM Proxy API / HTTPS |
| 40 | AI2 | 3.7.2 | Enterprise AI Agents Runtime | 3.7.5 | Computational Services Runtime | Sends inference requests for agent base models, receives model responses and usage metadata | LiteLLM Proxy API / HTTPS |
| 41 | M1 | 3.7.4.11.1 | Trino MCP Client | 3.7.4.1 | Trino MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 42 | M2 | 3.7.4.11.2 | Superset MCP Client | 3.7.4.2 | Superset MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 43 | M3 | 3.7.4.11.3 | ClickHouse MCP Client | 3.7.4.3 | ClickHouse MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 44 | M4 | 3.7.4.11.4 | Kafka MCP Client | 3.7.4.4 | Kafka MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 45 | M5 | 3.7.4.11.5 | Redis MCP Client | 3.7.4.5 | Redis MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 46 | M6 | 3.7.4.11.6 | RAG-Anything MCP Client | 3.7.4.6 | RAG-Anything MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 47 | M7 | 3.7.4.11.7 | OpenSearch MCP Client | 3.7.4.7 | OpenSearch MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 48 | M8 | 3.7.4.11.8 | Neo4j MCP Client | 3.7.4.8 | Neo4j MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 49 | M9 | 3.7.4.11.9 | S3 MCP Client | 3.7.4.9 | S3 MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 50 | M10 | 3.7.4.11.10 | Computational Services MCP Client | 3.7.4.10 | Computational Services MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 51 | M11 | 3.7.4.11.16 | Agent Memory MCP Client | 3.7.4.19 | Agent Memory MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 52 | M12 | 3.7.4.11.15 | Knowledge Base MCP Client | 3.7.4.18 | Knowledge Base MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 53 | M13 | 3.7.4.11.14 | Skills MCP Client | 3.7.4.17 | Skills MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 54 | M14 | 3.7.4.11.13 | Evolution MCP Client | 3.7.4.16 | Evolution MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 55 | M15 | 3.7.4.12 | HTTP/SSE Transport Server | 3.7.4.13 | Capability Auth | Sends Bearer JWT, user and agent  context, requested capability, receives authorization decision and authenticated context | FastMCP Auth Middleware / In-process |
| 56 | M16 | 3.7.4.13 | Capability Auth | 3.7.4.14 | Tool Guard Middleware | Sends authenticated user–agent context, requested capability and authorization decision, receives the validated request or rejection | FastMCP Middleware / In-process |
| 57 | M17 | 3.7.4.14 | Tool Guard Middleware | 3.7.4.15 | MCP Request Router | Sends validated tool, resource and prompt requests with user–agent context, receives execution results and errors | FastMCP / In-process |
| 58 | M18 | 3.7.4.15 | MCP Request Router | 3.7.4.11 | MCP Proxy Clients | Sends routed tool, resource and prompt requests, receives MCP responses and errors | FastMCP ProxyClient / In-process |


---

<p align="center"><a href="C3-Artificial-Intelligence-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Computational-Services-Runtime">Next →</a></p>
