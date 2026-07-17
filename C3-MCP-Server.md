<p align="right"><a href="C3-MCP-Сервер">РУС</a></p>

MCP Server provides enterprise AI agents and AI automations with a single secure access point to platform capabilities. Through it, clients discover and invoke MCP tools (`tools`), resources (`resources`), and prompts (`prompts`) for working with data, metadata, memory, knowledge, skills, computations, and platform services.

The component is implemented on FastMCP as a federated MCP Gateway. It maintains secure client connections, verifies user and agent access to the requested capability, validates the request and result, determines the target route, and proxies the call to a specialized MCP server.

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

LLM output validation is performed in Computational Services Runtime and described in the article (C3 Computational Services Runtime)[C3-Computational-Services=-untime].

## Diagram Objects

> **Placeholder:** the separately prepared C3 diagram objects table will be placed here.

## Diagram Relationships

> **Placeholder:** the separately prepared C3 diagram relationships table will be placed here.

---

<p align="center"><a href="C3-Artificial-Intelligence-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Computational-Services=-untime">Next →</a></p>
