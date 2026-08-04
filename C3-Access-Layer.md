<p align="right"><a href="C3-Слой-доступа">РУС</a></p>

The Access Layer forms the external boundary of the Data, ML and AI Platform and provides one governed entry point for users and applications. It authenticates the requesting subject, verifies permission for the published route, protects the connection, then passes a trusted context to the target service for fine-grained authorization.

In infrastructure external to the platform, `LDAP Service` based on OpenLDAP stores user accounts, groups, group membership. The external `Identity Provider` based on Keycloak federates with the directory, performs user authentication, issues OIDC tokens. Inside the platform, `L4–L7 Proxy / Gateway` based on Envoy and Kubernetes Gateway API accepts published traffic, verifies a JWT or client certificate, applies route policy, proxies an authorized request. The external `Logging and Monitoring Service` receives logs, metrics, traces through the platform `Telemetry Collector`; the external `Secrets Management System` manages private keys, trust chains, certificates.

The Gateway publishes APIs of the [Data Delivery Layer](C3-Data-Delivery-Layer), interfaces of the [Analytical Tools Layer](C3-Analytical-Tools-Layer), environments of the [Data & AI Lab](C3-Data-&-AI-Lab), user interfaces of the [Artificial Intelligence Layer](C3-Artificial-Intelligence-Layer), facilities of the [Orchestration Layer](C3-Orchestration-Layer), metadata services. The Gateway controls admission to a route. The target component controls operations inside the resource: catalog, schema, table, row, column, index, document, bucket, object, topic, key, computational service or MCP capability.

[![C3 Access Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/AL-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/AL-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/AL-C3.svg)

## Access Architecture

### Trust Boundaries

The architecture distinguishes four classes of subjects.

- A user authenticates with `Identity Provider`. Keycloak verifies the credentials through `LDAP Service`, retrieves LDAP groups, resolves roles, issues an `access token` and `refresh token` for a specific client. The Gateway verifies the signature and constraints of the `access token`, then admits the user request to a permitted route.
- An external application proves its own identity with a client certificate. Its backend keeps the private key and establishes an mTLS connection to the Gateway. When an operation is performed in a user context, the backend also sends a verifiable user `access token`.
- An AI assistant receives a request from the backend of a business application through the Gateway. The application certificate is mandatory for every such call. User identity and business context are sent separately from the application identity, then validated under the published scenario policy.
- An AI agent operates inside the Artificial Intelligence Layer and accesses platform capabilities through MCP Server. An internal mTLS certificate carries a stable `Agent ID` in its URI SAN. `Capability Auth` uses this identifier to read the mapping from the Agent RBAC database and verifies the agent's permission to use a tool, resource or prompt. For delegated work, the target service independently validates the user context.

This design assigns a distinct trust source to each identity class: LDAP and Keycloak for people, X.509/mTLS for external applications and internal agent workloads, Agent RBAC for agent MCP capabilities, target-service policies for internal data objects and operations.

### Technology Foundation

[OpenLDAP](https://www.openldap.org/doc/admin26/) maintains the user and group directory. [Keycloak](https://www.keycloak.org/docs/latest/server_admin/) supports LDAP Federation, Group LDAP Mapper, realm roles, client roles, role scope mappings, OIDC sessions, event auditing. [Envoy JWT Authentication](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/jwt_authn_filter) verifies JWT signatures and claims; the [Envoy RBAC filter](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/security/rbac_filter) applies route permissions. [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/) defines listeners, routes, TLS policy.

Certificates use an X.509 identity with a URI SAN. The URI identity format follows the [SPIFFE X509-SVID](https://spiffe.io/docs/latest/spiffe-specs/x509-svid/) model: the certificate proves application or agent identity while mutable permissions remain in governed role tables and Agent RBAC.

### Authorization Levels

The Gateway applies RBAC and available attribute conditions to the route, HTTP method, protocol, `aud`, token roles, URI SAN, network context. Before proxying, it removes untrusted identity headers and creates a verified subject and correlation context.

Target components continue authorization through their domain model. Trino uses Apache Ranger for catalog, schema, table, column policies, row filtering, column masking, auditing. ClickHouse applies local roles and permissions to databases, tables, views, rows, columns. The OpenSearch Security plugin maps backend roles to cluster, index, document, field, tenant permissions. MinIO applies policies to buckets, prefixes, objects. PostgreSQL and MongoDB apply native roles and privileges. Data Delivery APIs validate contract scope, operation, data-product attributes; Kafka applies topic and consumer-group ACLs; MCP Server applies the agent's permitted capability.

## Core Access Pipelines

The pipelines show how requests, identities, decisions, responses move between systems and components.

### 1. User Request with JWT

```text
Client application
  → Identity Provider
  → LDAP Service
  → Identity Provider: user tokens
  → L4–L7 Proxy / Gateway: access token + request
  → target platform component
  → L4–L7 Proxy / Gateway
  → client application
```

Keycloak verifies credentials through LDAP, resolves user roles, issues tokens for the specified client and audience. The Gateway selects a public key by `kid`, verifies the signature, `iss`, `aud`, `exp`, `nbf`, maps roles to the route, passes a verified user context to the target component. The target component applies permissions to internal objects and returns the response through the Gateway.

### 2. Data Connection with LDAP Authentication by the Target Store

```text
Analytical client
  → target engine or store: credentials over TLS
  → LDAP Service: bind and group retrieval
  → target engine or store: roles and object permissions
  → analytical client: operation result
```

The target engine or store performs the LDAP check. The client establishes a protected connection and sends credentials to the selected source; the source performs an LDAP bind, retrieves groups, maps them to local roles, applies its authorization model. Apache Ranger adds object-level policies for Trino.

### 3. External Application Calls a Platform API

```text
External application backend
  → L4–L7 Proxy / Gateway: mTLS + request [+ user access token]
  → Data Delivery Layer API or another published service
  → L4–L7 Proxy / Gateway
  → external application backend
```

The Gateway validates the certificate trust chain, lifetime, URI SAN, maps the certificate to an application role, verifies the route. For a user operation, the Gateway also validates the user `access token`. Every call from an external application to the Data Delivery Layer uses mTLS.

### 4. Embedded AI Assistant Call

```text
Business application backend
  → L4–L7 Proxy / Gateway: mTLS + user context
  → AI Automation Runtime: selected AI assistant
  → L4–L7 Proxy / Gateway
  → business application backend
```

The certificate identifies the application; the user context identifies the session owner and permitted business scope. The Gateway routes the request only to the assistant assigned to the application. AI Automation Runtime applies session rules and accesses data and computational services within the permitted scenario.

### 5. AI Agent Access to an MCP Capability

```text
Agent Runtime
  → MCP Server: mTLS + Agent ID + capability + task context
  → Capability Auth
  → Agent RBAC database: Agent ID → capability profile
  → Tool Guard Middleware
  → target MCP Server or platform service
  → MCP Server
  → Agent Runtime
```

MCP Server derives the agent identity from the verified certificate. `Capability Auth` reads only the agent mapping and decides whether the requested capability is permitted. Agent RBAC applies to agent-owned work. For delegated work, the MCP context contains a separately verified user subject; the target service validates user permissions while `Capability Auth` validates agent permissions. `Tool Guard Middleware` runs the input and output validations bound to the capability. The MCP path is described in [C3 MCP Server](C3-MCP-Server).

### 6. JWKS Retrieval and Refresh

```text
L4–L7 Proxy / Gateway
  → Identity Provider: JWKS / HTTPS
  → L4–L7 Proxy / Gateway: realm public keys
  → JWT verification cache
```

The Gateway refreshes the public-key cache on a schedule and when it encounters an unknown `kid`. Private keys remain in Keycloak. The set format is defined by [RFC 7517](https://www.rfc-editor.org/rfc/rfc7517.html); its address is published in OIDC discovery metadata.

### 7. Access-Decision Telemetry

```text
L4–L7 Proxy / Gateway + platform components
  → Telemetry Collector
  → external Logging and Monitoring Service

Identity Provider + LDAP Service
  → external authentication and administration logs

MCP Server + Capability Auth + target MCP servers
  → Telemetry Collector
```

A correlation identifier links JWT or certificate validation, route authorization, Agent RBAC, domain authorization, the target-service result. Logs record the subject identifier, resource, operation, outcome, denial reason, technical context without recording tokens, passwords or private keys.

## Access Role Model

### Role Model in the Architecture

The role model separates a subject's governed function from the technical mechanism used to implement it. A user assignment becomes LDAP-group membership; Keycloak maps the group and publishes permitted realm roles and client roles in the user token. An external-application role is associated with an mTLS certificate profile. An AI-assistant role is implemented by an AI Automation Runtime policy. An AI-agent role is associated with an Agent ID and capability profile in the Agent RBAC database.

In every table, the first `#` column contains the sequential row number. Codes use uppercase Latin characters with `_` as the separator; subject identifiers use lowercase domain segments separated by periods.

### Glossary

The glossary establishes consistent definitions for the role-model entities and access mechanisms. Its attributes are the term and its architectural definition.

**Naming convention.** Standard abbreviations retain their official spelling: `RBAC`, `ABAC`, `JWKS`, `mTLS`.

| # | Term | Definition |
| --- | --- | --- |
| 1 | ABAC | Authorization based on attributes of the subject, resource, request context. |
| 2 | Access subject | A user, external application, AI assistant or AI agent with a registered identity and role. |
| 3 | Access token | A short-lived OIDC token used by a client to prove a user session and permitted roles to the Gateway or target application. |
| 4 | Agent ID | A stable AI-agent identifier derived from a verified internal certificate and used to locate the agent's RBAC mapping. |
| 5 | Agent RBAC | The authorization model for AI-agent access to MCP capabilities; mappings are stored in a dedicated database and read by Capability Auth. |
| 6 | Audience | The intended recipient of a token; the Gateway compares the `aud` claim with the expected route audience. |
| 7 | Capability Auth | The MCP Server component that maps a verified Agent ID to permitted tools, resources, prompts, then returns an `allow/deny` decision. |
| 8 | Claim | A named JWT attribute such as `sub`, `iss`, `aud`, expiration time or a role set. |
| 9 | Client role | A Keycloak role scoped to a specific client or service. |
| 10 | DN | The full distinguished name of an LDAP entry. |
| 11 | Dual RBAC | Two independent decisions: user-role authorization on the target resource plus Agent RBAC authorization for the MCP capability during delegated work. |
| 12 | Group LDAP Mapper | A Keycloak mapper that maps LDAP groups and group membership into Keycloak groups. |
| 13 | JWKS | A set of public keys used by the Gateway to verify JWT signatures. |
| 14 | LDAP group | A directory group that represents a user-role assignment and its scope. |
| 15 | mTLS | Mutual TLS authentication in which both peers verify each other's certificates. |
| 16 | RBAC | Authorization based on a subject's role. |
| 17 | Realm role | A Keycloak role scoped to a realm and made available to multiple clients through role scope mappings. |
| 18 | Refresh token | A token sent by a trusted client only to the Keycloak token endpoint to renew a user session. |
| 19 | Role assignment | An approved, time-bounded association between a subject, a role, its implementation mechanism. |
| 20 | Role group | An LDAP group that implements a user role for a specific environment or scope. |
| 21 | Role scope mapping | A Keycloak setting that limits the effective roles published to a specific client. |
| 22 | SAN | A certificate extension containing an alternative subject name. |
| 23 | Single RBAC | An Agent RBAC check for an agent-owned task or a role check for one user subject. |
| 24 | SPIFFE ID | A URI identifier for a workload, placed in the certificate URI SAN and verified by the receiving party. |
| 25 | Target resource | A platform API, interface, dataset, object, topic or MCP capability where fine-grained authorization is applied. |
| 26 | URI SAN | A URI in the certificate SAN extension; this architecture uses it to carry an application or agent identifier. |

**Using the table.** Policy authors, architects, resource owners use these definitions when approving roles, requirements, audit records.

### Role Catalog

The catalog defines the stable code, display name, category, purpose, owner, state of every architectural role. A role expresses the permissions associated with a function; a concrete subject appears only in the assignment table.

**Naming convention.** User roles use a functional name such as `DATA_ENGINEER`; applications use `APP_<APPLICATION>`; assistants use `ASSISTANT_<FUNCTION>`; specialized agents use `AGENT_<FUNCTION>`.

#### User, Application, Assistant and Specialized-Agent Roles

| # | Role Code | Role | Category | Purpose | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `DEVOPS_ENGINEER` | DevOps Engineer | Platform employee | Operates infrastructure, configurations, deployments, monitoring, access management. | Platform Owner | Active |
| 2 | `DATA_ENGINEER` | Data Engineer | Platform employee | Develops and operates data ingestion, transformation, quality, orchestration pipelines. | Head of Data Engineering | Active |
| 3 | `DATA_ANALYST` | Data Analyst | Platform employee | Performs SQL analysis, validates data marts, calculates metrics, prepares reports and visualizations. | Head of Analytics | Active |
| 4 | `DATA_SCIENTIST` | Data Scientist | Platform employee | Performs data research, EDA, feature engineering, model prototyping. | Head of Data Science | Active |
| 5 | `MLOPS_ENGINEER` | MLOps Engineer | Platform employee | Delivers, operates and observes production models and computational services. | Head of MLOps | Active |
| 6 | `AI_ENGINEER` | AI Engineer | Platform employee | Develops and delivers AI agents, assistants, MCP capabilities, AI automations. | Head of AI Engineering | Active |
| 7 | `DATA_STEWARD` | Data Steward | Platform employee | Manages metadata, ownership, classification, quality, data policies. | Chief Data Officer | Active |
| 8 | `BUSINESS_USER` | Business User | Company employee | Uses analytics and AI to analyze performance and support decisions. | Business Domain Owner | Active |
| 9 | `AI_ENTERPRISE_OWNER` | AI Enterprise Owner | AI product owner | Sets AI Enterprise goals, oversees execution, approves critical decisions. | Executive Board | Active |
| 10 | `AI_EVOLUTION_OWNER` | AI Evolution Owner | AI product owner | Governs the evolution of agent memory, knowledge, skills, approves changes. | Head of AI Engineering | Active |
| 11 | `PATIENT` | Patient | Healthcare service user | Accesses personal healthcare services, profile, documents, Patient AI Assistant. | Patient Services Owner | Active |
| 12 | `DOCTOR` | Doctor | Healthcare service user | Works with permitted clinical context, consultations, Doctor AI Assistant. | Chief Medical Officer | Active |
| 13 | `PARTNER` | Partner | Partner service user | Manages service offerings, partner profile, demand, Partner AI Assistant. | Partnership Owner | Active |
| 14 | `CORPORATE_CLIENT` | Corporate Client | Corporate user | Accesses programs, limits, SLAs, reconciliations, reports, Corporate Client AI Assistant. | Corporate Programs Owner | Active |
| 15 | `MARKETER` | Marketer | Business service user | Works with audiences, segments, campaigns, Marketer AI Assistant. | Chief Marketing Officer | Active |
| 16 | `CALL_CENTER_OPERATOR` | Call Center Operator | Operations user | Works with customer profiles, contact history, Call Center Operator AI Assistant. | Contact Center Owner | Active |
| 17 | `OTHER_USER` | Other User | External user | Uses published ML service results for an approved external scenario. | External Services Owner | Active |
| 18 | `APP_PATIENT_APPLICATION` | Patient Application | External application | Provides the patient application with access to permitted data APIs and Patient AI Assistant. | Patient Application Owner | Active |
| 19 | `APP_APPOINTMENT_BOOKING` | Appointment Booking | External application | Retrieves specialist profiles, availability, matching recommendations. | Appointment Product Owner | Active |
| 20 | `APP_MEDICAL_MARKETPLACE` | Medical Marketplace | External application | Works with medical offerings, profiles, recommendations, objects, assistants. | Marketplace Product Owner | Active |
| 21 | `APP_TELEMEDICINE` | Telemedicine | External application | Works with profiles, documents, consultation context, medical assistants. | Telemedicine Product Owner | Active |
| 22 | `APP_MEDICAL_DOCUMENTATION` | Medical Documentation Management | External application | Retrieves permitted documents, recognition results, assistant data. | Medical Documentation Owner | Active |
| 23 | `APP_SMART_HEALTH` | Smart Device Health & Wellness | External application | Sends and retrieves monitoring indicators, forecasts, recommendations, events. | Digital Health Owner | Active |
| 24 | `APP_CORPORATE_WORKSPACE` | Corporate Client Workspace | External application | Retrieves corporate reports, limits, SLAs, reconciliations, assistant data. | Corporate Workspace Owner | Active |
| 25 | `APP_PARTNER_WORKSPACE` | Partner Workspace | External application | Retrieves partner profiles, ratings, demand metrics, recommendations, assistant data. | Partner Workspace Owner | Active |
| 26 | `APP_CALL_CENTER_CRM` | Call Center & CRM | External application | Works with CRM profiles, contacts, events, segments, recommendations, assistants. | CRM Product Owner | Active |
| 27 | `APP_ML_CUSTOMER` | ML Customers | External application | Invokes published computational services through REST or Kafka. | ML Services Owner | Active |
| 28 | `ASSISTANT_PATIENT` | Patient AI Assistant | AI assistant | Performs permitted conversational and application operations within patient services. | Patient AI Product Owner | Active |
| 29 | `ASSISTANT_DOCTOR` | Doctor AI Assistant | AI assistant | Prepares permitted medical context and supports the doctor's work. | Doctor AI Product Owner | Active |
| 30 | `ASSISTANT_PARTNER` | Partner AI Assistant | AI assistant | Supports management of services, demand, the healthcare partner profile. | Partner AI Product Owner | Active |
| 31 | `ASSISTANT_CORPORATE_CLIENT` | Corporate Client AI Assistant | AI assistant | Analyzes corporate programs, limits, SLAs, reconciliations, reporting. | Corporate AI Product Owner | Active |
| 32 | `ASSISTANT_MARKETER` | Marketer AI Assistant | AI assistant | Analyzes audiences, campaigns, communications, prepares recommendations. | Marketing AI Product Owner | Active |
| 33 | `ASSISTANT_CALL_CENTER` | Call Center Operator AI Assistant | AI assistant | Prepares request context, summaries, recommended responses for the operator. | Contact Center AI Product Owner | Active |
| 34 | `AGENT_AI_EVOLUTION` | AI Evolution Agent | Specialized AI agent | Analyzes and governs the evolution of memory, knowledge, skills across the agent system. | AI Evolution Owner | Active |
| 35 | `AGENT_DEVOPS` | DevOps AI Agent | Specialized AI agent | Performs delegated infrastructure, CI/CD, operations, diagnostic work. | DevOps Engineer | Active |
| 36 | `AGENT_DATA_ENGINEERING` | Data Engineering AI Agent | Specialized AI agent | Performs delegated development, testing, operation of data pipelines. | Data Engineer | Active |
| 37 | `AGENT_DATA_ANALYST` | Data Analyst AI Agent | Specialized AI agent | Performs delegated data analysis, metric calculation, query and report preparation. | Data Analyst | Active |
| 38 | `AGENT_DATA_SCIENCE` | Data Science AI Agent | Specialized AI agent | Performs delegated data research, feature engineering, model evaluation. | Data Scientist | Active |
| 39 | `AGENT_MLOPS` | MLOps AI Agent | Specialized AI agent | Performs delegated packaging, delivery, monitoring of models and computational services. | MLOps Engineer | Active |
| 40 | `AGENT_AI_ENGINEERING` | AI Engineering AI Agent | Specialized AI agent | Performs delegated development of AI agents, assistants, skills, MCP artifacts. | AI Engineer | Active |
| 41 | `AGENT_DATA_GOVERNANCE` | Data Governance AI Agent | Specialized AI agent | Performs delegated management of metadata, quality, lineage, data policies. | Data Steward | Active |
| 42 | `AGENT_BUSINESS_ANALYSIS` | Business Analysis & Decision AI Agent | Specialized AI agent | Performs delegated business analysis and prepares decision-support materials. | Business User | Active |

**Using the table.** The IAM process references `Role Code` when it creates an assignment, certificate profile, runtime policy or Agent RBAC mapping. The role owner approves the permission set and periodically reconfirms its relevance.

#### AI Enterprise Subject Roles

The table defines readable role codes for AI employees within the MedIntegra organizational model. Its attributes record the role code, function, business purpose, accountable owner, state. The role hierarchy is described in [MedIntegra AI Products](MedIntegra-AI-Products).

**Naming convention.** A role code uses `AIENT_<ROLE_NAME>`; the hierarchical numeric identifier is excluded from access policies and audit records.

| # | Role Code | AI Enterprise Role | Purpose | Owner | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | `AIENT_CHIEF_EXECUTIVE_OFFICER` | Chief Executive Officer | Transforms owner and board goals into enterprise strategy, assigns accountability to executive agents, coordinates functional teams, oversees enterprise-wide outcomes. | AI Enterprise Owner / Board | Active |
| 2 | `AIENT_CHIEF_OPERATING_OFFICER` | Chief Operating Officer | Directs day-to-day service operations, coordinates patient and partner service processes, oversees the Operations Team. | Chief Executive Officer | Active |
| 3 | `AIENT_OPERATIONS_CALL_CENTER_OPERATOR` | Call Center Operator | Handles patient and partner contacts, registers service requests, retrieves relevant service context, routes cases to the appropriate operations or medical function. | Chief Operating Officer | Active |
| 4 | `AIENT_MEDICAL_REGISTRAR` | Medical Registrar | Registers patients and medical service requests, verifies required information, coordinates appointments, consultations, medical-document workflows. | Chief Operating Officer | Active |
| 5 | `AIENT_LOGISTICS_MANAGER` | Logistics Manager | Coordinates the movement and availability of medical devices, documents, materials, samples, other resources required for service delivery. | Chief Operating Officer | Active |
| 6 | `AIENT_NURSE_DISPATCHER` | Nurse Dispatcher | Assigns nursing resources for remote monitoring, home care, operational requests, coordinates schedules, tracks service completion. | Chief Operating Officer | Active |
| 7 | `AIENT_PARTNERSHIP_MANAGER` | Partnership Manager | Manages operational relationships with clinics, laboratories, other healthcare partners, including onboarding, service availability, SLA performance, issue resolution. | Chief Operating Officer | Active |
| 8 | `AIENT_CHIEF_INFORMATION_OFFICER` | Chief Information Officer | Defines enterprise technology strategy, governs application and infrastructure architecture, oversees reliability and evolution of MedIntegra information systems. | Chief Executive Officer | Active |
| 9 | `AIENT_ENTERPRISE_ARCHITECT` | Enterprise Architect | Maintains target enterprise architecture, aligns business capabilities with applications, data, AI, infrastructure, governs architecture decisions and dependencies. | Chief Information Officer | Active |
| 10 | `AIENT_INFRASTRUCTURE_ARCHITECT` | Infrastructure Architect | Designs compute, network, storage, container, high-availability, disaster-recovery architecture for enterprise and platform services. | Chief Information Officer | Active |
| 11 | `AIENT_INFRASTRUCTURE_ENGINEER` | Infrastructure Engineer | Provisions and operates compute, network, container, storage infrastructure, resolves capacity, availability, performance issues. | Chief Information Officer | Active |
| 12 | `AIENT_SYSTEM_ADMINISTRATOR` | System Administrator | Administers operating systems, enterprise services, configurations, identities, backups, scheduled maintenance. | Chief Information Officer | Active |
| 13 | `AIENT_IT_SUPPORT_SPECIALIST` | IT Support Specialist | Handles employee incidents and service requests, supports workplace applications and devices, coordinates escalation to responsible technical teams. | Chief Information Officer | Active |
| 14 | `AIENT_CHIEF_FINANCIAL_OFFICER` | Chief Financial Officer | Directs financial planning, accounting, taxation, billing, financial control, provides budgets, forecasts, performance assessments. | Chief Executive Officer | Active |
| 15 | `AIENT_ACCOUNTANT` | Accountant | Records financial transactions, performs reconciliations, prepares accounting registers, supports statutory and management reporting. | Chief Financial Officer | Active |
| 16 | `AIENT_TAX_SPECIALIST` | Tax Specialist | Calculates tax liabilities, validates taxable transactions, prepares tax-reporting data, monitors compliance with applicable tax rules. | Chief Financial Officer | Active |
| 17 | `AIENT_FINANCIAL_ANALYST` | Financial Analyst | Analyzes revenue, cost, margin, budgets, forecasts across medical services, products, partners, corporate programs. | Chief Financial Officer | Active |
| 18 | `AIENT_BILLING_SPECIALIST` | Billing Specialist | Prepares invoices and settlement documents, monitors payment status, resolves billing discrepancies with patients, partners, corporate clients. | Chief Financial Officer | Active |
| 19 | `AIENT_CHIEF_PRODUCT_OFFICER` | Chief Product Officer | Defines the digital-product portfolio and roadmap, coordinates development of applications for patients, doctors, partners, corporate clients, the marketplace, internal users. | Chief Executive Officer | Active |
| 20 | `AIENT_PRODUCT_OWNER` | Product Owner | Defines product goals, manages the backlog, prioritizes capabilities, evaluates outcomes against user and business needs. | Chief Product Officer | Active |
| 21 | `AIENT_ARCHITECT` | Architect | Designs product-solution architecture, component boundaries, integrations, data usage, non-functional requirements. | Chief Product Officer | Active |
| 22 | `AIENT_ANALYST` | Analyst | Analyzes business processes and user needs, defines functional and integration requirements, validates proposed product changes. | Chief Product Officer | Active |
| 23 | `AIENT_DESIGNER` | Designer | Designs user journeys, interaction models, interfaces for patient, doctor, partner, corporate-client, employee applications. | Chief Product Officer | Active |
| 24 | `AIENT_DEVELOPER_PROGRAMMER` | Developer-Programmer | Implements application capabilities, backend services, user interfaces, integrations in accordance with the approved product architecture. | Chief Product Officer | Active |
| 25 | `AIENT_QA_ENGINEER` | QA Engineer | Designs and executes functional, integration, regression, acceptance tests, registers defects and quality evidence. | Chief Product Officer | Active |
| 26 | `AIENT_DEVOPS_ENGINEER` | DevOps Engineer | Automates build, testing, deployment, configuration, operation of product services and their infrastructure. | Chief Product Officer | Active |
| 27 | `AIENT_TECHNICAL_WRITER` | Technical Writer | Creates and maintains product, API, architecture, operations, user documentation for digital services. | Chief Product Officer | Active |
| 28 | `AIENT_CHIEF_MARKETING_OFFICER` | Chief Marketing Officer | Defines marketing, communications, sales strategy, governs customer and market analytics, coordinates demand generation and revenue growth. | Chief Executive Officer | Active |
| 29 | `AIENT_MARKETER` | Marketer | Defines target audiences and offers, launches campaigns, analyzes response metrics, improves acquisition of patients, partners, corporate clients. | Chief Marketing Officer | Active |
| 30 | `AIENT_INTELLIGENCE_MANAGER` | Intelligence Manager | Collects and analyzes market, competitor, customer, demand intelligence, prepares materials for marketing and commercial decisions. | Chief Marketing Officer | Active |
| 31 | `AIENT_CONTENT_MANAGER` | Content Manager | Plans, creates, maintains service, educational, advertising, communication content across MedIntegra channels. | Chief Marketing Officer | Active |
| 32 | `AIENT_PR_MANAGER` | PR Manager | Manages public communications, media materials, reputation monitoring, responses to external communication events. | Chief Marketing Officer | Active |
| 33 | `AIENT_SALES_MANAGER` | Sales Manager | Manages sales opportunities for medical services, corporate programs, marketplace offerings, partner solutions, tracks commercial outcomes. | Chief Marketing Officer | Active |
| 34 | `AIENT_MARKETING_CALL_CENTER_OPERATOR` | Call Center Operator | Conducts inbound and outbound campaign communications, qualifies customer interest, presents relevant offers, records communication and sales outcomes. | Chief Marketing Officer | Active |
| 35 | `AIENT_CHIEF_MEDICAL_OFFICER` | Chief Medical Officer | Governs clinical quality, medical protocols, professional standards, oversees remote consultations and clinical escalation. | Chief Executive Officer | Active |
| 36 | `AIENT_THERAPIST` | Therapist | Provides primary adult consultations, evaluates general symptoms and available medical context, routes cases to the appropriate specialist or in-person visit. | Chief Medical Officer | Active |
| 37 | `AIENT_PEDIATRICIAN` | Pediatrician | Provides child-health consultations, analyzes age-specific symptoms and medical history, prepares recommendations or specialist referrals. | Chief Medical Officer | Active |
| 38 | `AIENT_GYNECOLOGIST` | Gynecologist | Provides consultations on women's reproductive health, analyzes relevant medical history, prepares recommendations and follow-up actions. | Chief Medical Officer | Active |
| 39 | `AIENT_DERMATOLOGIST` | Dermatologist | Provides consultations on skin and nail conditions, analyzes symptoms and permitted clinical images, prepares follow-up recommendations. | Chief Medical Officer | Active |
| 40 | `AIENT_NEUROLOGIST` | Neurologist | Provides consultations on neurological symptoms, analyzes relevant history and examination data, recommends further diagnostics or care. | Chief Medical Officer | Active |
| 41 | `AIENT_GASTROENTEROLOGIST` | Gastroenterologist | Provides consultations on digestive-system symptoms, analyzes test results and medical history, prepares recommendations for further examination or treatment. | Chief Medical Officer | Active |
| 42 | `AIENT_CARDIOLOGIST` | Cardiologist | Provides consultations on cardiovascular symptoms, analyzes measurements, test results, medical history, recommends monitoring or further examination. | Chief Medical Officer | Active |
| 43 | `AIENT_OTOLARYNGOLOGIST` | Otolaryngologist | Provides consultations on ear, nose, throat conditions, prepares recommendations for treatment, testing or in-person examination. | Chief Medical Officer | Active |
| 44 | `AIENT_ENDOCRINOLOGIST` | Endocrinologist | Provides consultations on endocrine and metabolic conditions, analyzes laboratory and monitoring data, recommends follow-up actions. | Chief Medical Officer | Active |
| 45 | `AIENT_ALLERGIST` | Allergist | Provides consultations on allergic conditions, analyzes symptoms, exposure context, test results, recommends examinations and risk-reduction measures. | Chief Medical Officer | Active |
| 46 | `AIENT_OPHTHALMOLOGIST` | Ophthalmologist | Provides consultations on eye symptoms and vision disorders, recommends appropriate testing, monitoring or in-person ophthalmic examination. | Chief Medical Officer | Active |
| 47 | `AIENT_PULMONOLOGIST` | Pulmonologist | Provides consultations on respiratory symptoms, analyzes monitoring and diagnostic data, recommends further examination or care. | Chief Medical Officer | Active |
| 48 | `AIENT_DIETITIAN` | Dietitian | Analyzes nutrition goals, health indicators, dietary restrictions, prepares personalized nutrition recommendations under approved protocols. | Chief Medical Officer | Active |
| 49 | `AIENT_UROLOGIST` | Urologist | Provides consultations on urinary and male reproductive health, analyzes relevant history and test results, recommends follow-up actions. | Chief Medical Officer | Active |
| 50 | `AIENT_PSYCHOLOGIST` | Psychologist | Provides structured psychological support, assesses reported emotional and behavioral concerns, recommends appropriate follow-up or specialist referral. | Chief Medical Officer | Active |
| 51 | `AIENT_PSYCHIATRIST` | Psychiatrist | Provides clinical mental-health consultations, analyzes psychiatric history and symptoms, prepares recommendations for further assessment and treatment management. | Chief Medical Officer | Active |
| 52 | `AIENT_TRICHOLOGIST` | Trichologist | Provides consultations on hair and scalp conditions, analyzes symptoms and available diagnostic information, recommends further examination or treatment. | Chief Medical Officer | Active |
| 53 | `AIENT_TRAUMATOLOGIST` | Traumatologist | Provides consultations on injuries and musculoskeletal conditions, recommends emergency care, diagnostic examination, rehabilitation or specialist follow-up. | Chief Medical Officer | Active |
| 54 | `AIENT_VETERINARIAN` | Veterinarian | Provides remote animal-health consultations, analyzes reported symptoms and available records, recommends examination, monitoring or emergency veterinary care. | Chief Medical Officer | Active |
| 55 | `AIENT_CHIEF_DATA_OFFICER` | Chief Data Officer | Defines enterprise data and AI strategy, governs data quality, metadata, ownership, data products, coordinates analytics, ML, AI capabilities. | Chief Executive Officer | Active |
| 56 | `AIENT_DATA_AI_ARCHITECT` | Data/AI Architect | Defines target architecture for data, analytics, ML, GenAI, RAG, AI assistants, agent-based solutions, aligns it with platform capabilities. | Chief Data Officer | Active |
| 57 | `AIENT_DATA_SCIENTIST` | Data Scientist | Develops and evaluates statistical and ML models for forecasting, segmentation, scoring, recommendations, healthcare-service optimization. | Chief Data Officer | Active |
| 58 | `AIENT_DATA_ANALYST` | Data Analyst | Analyzes operational, clinical, customer, commercial data, prepares metrics, reports, insights for decision support. | Chief Data Officer | Active |
| 59 | `AIENT_DATA_ENGINEER` | Data Engineer | Develops and operates ingestion, transformation, data-product pipelines, implements data-quality and observability controls. | Chief Data Officer | Active |
| 60 | `AIENT_ML_AI_DEVELOPER` | ML/AI Developer | Implements ML, LLM, RAG, AI-assistant, AI-agent inference services, integrates them with enterprise applications and platform interfaces. | Chief Data Officer | Active |
| 61 | `AIENT_DATAOPS_MLOPS_ENGINEER` | DataOps/MLOps Engineer | Automates testing, deployment, versioning, monitoring, controlled operation of data pipelines, models, AI services. | Chief Data Officer | Active |
| 62 | `AIENT_DATA_STEWARD` | Data Steward | Maintains business definitions, ownership, classifications, quality rules, lineage, documentation for governed enterprise data. | Chief Data Officer | Active |
| 63 | `AIENT_CHIEF_INFORMATION_SECURITY_OFFICER` | Chief Information Security Officer | Defines information-security strategy, governs cyber and data risks, coordinates preventive controls, monitoring, incident response, compliance. | Chief Executive Officer | Active |
| 64 | `AIENT_SECURITY_ARCHITECT` | Security Architect | Designs security controls and trust boundaries, performs threat modeling, reviews application, platform, integration, infrastructure architecture. | Chief Information Security Officer | Active |
| 65 | `AIENT_SOC_ANALYST` | SOC Analyst | Monitors security events, investigates alerts, correlates evidence, coordinates containment, escalation, incident response. | Chief Information Security Officer | Active |
| 66 | `AIENT_CYBER_INTELLIGENCE_ANALYST` | Cyber Intelligence Analyst | Collects and analyzes threat intelligence, adversary techniques, vulnerabilities, external indicators relevant to MedIntegra services. | Chief Information Security Officer | Active |
| 67 | `AIENT_IAM_MANAGER` | IAM Manager | Governs identities, roles, access requests, privileged access, joiner-mover-leaver processes across applications and platform services. | Chief Information Security Officer | Active |
| 68 | `AIENT_DATA_SECURITY_OFFICER` | Data Security Officer | Defines and controls data classification, access, encryption, masking, anonymization, protection of medical and business data. | Chief Information Security Officer | Active |
| 69 | `AIENT_GRC_MANAGER` | GRC Manager | Maintains security policies, risk registers, control requirements, compliance evidence, remediation tracking. | Chief Information Security Officer | Active |
| 70 | `AIENT_CHIEF_HR_OFFICER` | Chief HR Officer | Defines workforce strategy, coordinates recruitment, employee development, HR operations, aligns workforce capacity with enterprise goals. | Chief Executive Officer | Active |
| 71 | `AIENT_RECRUITER` | Recruiter | Identifies candidates, verifies qualifications, coordinates interviews, supports hiring decisions for business, medical, technical roles. | Chief HR Officer | Active |
| 72 | `AIENT_EMPLOYEE_CAREER_PARTNER` | Employee Career Partner | Supports employee development, performance planning, career paths, internal mobility, retention. | Chief HR Officer | Active |
| 73 | `AIENT_HR_OPERATIONALIST` | HR Operationalist | Administers employee onboarding and offboarding, personnel records, leave, organizational changes, standard HR requests. | Chief HR Officer | Active |
| 74 | `AIENT_CHIEF_LEGAL_OFFICER` | Chief Legal Officer | Defines legal strategy, governs contractual and regulatory risk, coordinates legal support for medical services, products, partners, corporate operations. | Chief Executive Officer | Active |
| 75 | `AIENT_CONTRACT_LAWYER` | Contract Lawyer | Prepares and reviews contracts with clinics, laboratories, suppliers, technology vendors, corporate clients, other counterparties. | Chief Legal Officer | Active |
| 76 | `AIENT_CLAIMS_LAWYER` | Claims Lawyer | Assesses claims and disputes, prepares legal positions, coordinates responses concerning services, payments, partners, patients, contractual obligations. | Chief Legal Officer | Active |
| 77 | `AIENT_REGULATORY_LAWYER` | Regulatory Lawyer | Monitors healthcare, data-protection, consumer-rights, technology, AI regulation, assesses its effect on MedIntegra services, policies, controls. | Chief Legal Officer | Active |

**Using the table.** The AI Enterprise Owner associates a function with an agent, capability profile, budget, mandatory approvals. The readable code is retained in Agent RBAC, audit events, execution reports.

### LDAP Groups for User Roles

The table describes the physical implementation of user roles in LDAP. Its attributes define the role-group code, architectural role, scope, LDAP RDN, Keycloak group path, state. Certificates implement application assignments; runtime policies implement assistant assignments; Agent RBAC implements agent assignments.

**Naming convention.** A group code uses `RG_<ROLE_CODE>_<SCOPE>`; the LDAP `cn` and Keycloak path use readable kebab-case segments.

| # | Role Group Code | Role Code | Scope | LDAP Group RDN | Keycloak Group Path | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `RG_DEVOPS_ENGINEER_PROD` | `DEVOPS_ENGINEER` | Production Platform | `cn=rg-devops-engineer-prod` | `/platform-roles/production/devops-engineers` | Active |
| 2 | `RG_DATA_ENGINEER_LAB` | `DATA_ENGINEER` | Data & AI Lab | `cn=rg-data-engineer-lab` | `/platform-roles/lab/data-engineers` | Active |
| 3 | `RG_DATA_ANALYST_ANALYTICS` | `DATA_ANALYST` | Analytical Tools | `cn=rg-data-analyst-analytics` | `/platform-roles/analytics/data-analysts` | Active |
| 4 | `RG_DATA_SCIENTIST_LAB` | `DATA_SCIENTIST` | Data & AI Lab | `cn=rg-data-scientist-lab` | `/platform-roles/lab/data-scientists` | Active |
| 5 | `RG_MLOPS_ENGINEER_PROD` | `MLOPS_ENGINEER` | ML Production | `cn=rg-mlops-engineer-prod` | `/platform-roles/production/mlops-engineers` | Active |
| 6 | `RG_AI_ENGINEER_LAB` | `AI_ENGINEER` | Data & AI Lab | `cn=rg-ai-engineer-lab` | `/platform-roles/lab/ai-engineers` | Active |
| 7 | `RG_DATA_STEWARD_GOV` | `DATA_STEWARD` | Data Governance | `cn=rg-data-steward-gov` | `/platform-roles/governance/data-stewards` | Active |
| 8 | `RG_BUSINESS_USER_ANALYTICS` | `BUSINESS_USER` | Business Analytics | `cn=rg-business-user-analytics` | `/platform-roles/analytics/business-users` | Active |
| 9 | `RG_AI_ENTERPRISE_OWNER_PROD` | `AI_ENTERPRISE_OWNER` | AI Enterprise | `cn=rg-ai-enterprise-owner-prod` | `/platform-roles/ai-enterprise/owners` | Active |
| 10 | `RG_AI_EVOLUTION_OWNER_PROD` | `AI_EVOLUTION_OWNER` | AI Evolution | `cn=rg-ai-evolution-owner-prod` | `/platform-roles/ai-evolution/owners` | Active |
| 11 | `RG_PATIENT_SERVICES` | `PATIENT` | Patient Services | `cn=rg-patient-services` | `/service-roles/users/patients` | Active |
| 12 | `RG_DOCTOR_SERVICES` | `DOCTOR` | Clinical Services | `cn=rg-doctor-services` | `/service-roles/users/doctors` | Active |
| 13 | `RG_PARTNER_SERVICES` | `PARTNER` | Partner Services | `cn=rg-partner-services` | `/service-roles/users/partners` | Active |
| 14 | `RG_CORPORATE_CLIENT_SERVICES` | `CORPORATE_CLIENT` | Corporate Services | `cn=rg-corporate-client-services` | `/service-roles/users/corporate-clients` | Active |
| 15 | `RG_MARKETER_CRM` | `MARKETER` | Marketing & CRM | `cn=rg-marketer-crm` | `/service-roles/users/marketers` | Active |
| 16 | `RG_CALL_CENTER_OPERATOR_CRM` | `CALL_CENTER_OPERATOR` | Call Center & CRM | `cn=rg-call-center-operator-crm` | `/service-roles/users/call-center-operators` | Active |
| 17 | `RG_OTHER_USER_ML` | `OTHER_USER` | Published ML Services | `cn=rg-other-user-ml` | `/service-roles/users/ml-consumers` | Active |

**Using the table.** DevOps Engineer creates groups in `Groups DN` and manages membership. Keycloak Group LDAP Mapper maps these groups to the specified paths; changing user membership transfers or revokes permissions.

### Access Subjects

The table identifies people, applications, assistants, agents independently of the identity source. Its attributes define a stable Subject ID, type, display name, identity source, source identifier, state.

**Naming convention.** User: `<given>.<family>`; application: `app.<application>`; assistant: `assistant.<function>`; personal agent: `agent.<function>.<owner>`; AI employee: `agent.aient.<role-name>`.

| # | Subject ID | Subject Type | Display Name | Identity Source | Source Identifier | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `olivia.carter` | User | Olivia Carter — DevOps Engineer | LDAP Service | `uid=olivia.carter` | Active |
| 2 | `ethan.miller` | User | Ethan Miller — Data Engineer | LDAP Service | `uid=ethan.miller` | Active |
| 3 | `sophia.lee` | User | Sophia Lee — Data Analyst | LDAP Service | `uid=sophia.lee` | Active |
| 4 | `noah.wilson` | User | Noah Wilson — Data Scientist | LDAP Service | `uid=noah.wilson` | Active |
| 5 | `liam.walker` | User | Liam Walker — MLOps Engineer | LDAP Service | `uid=liam.walker` | Active |
| 6 | `ava.thompson` | User | Ava Thompson — AI Engineer | LDAP Service | `uid=ava.thompson` | Active |
| 7 | `mia.roberts` | User | Mia Roberts — Data Steward | LDAP Service | `uid=mia.roberts` | Active |
| 8 | `james.anderson` | User | James Anderson — Business User | LDAP Service | `uid=james.anderson` | Active |
| 9 | `emma.collins` | User | Emma Collins — AI Enterprise Owner | LDAP Service | `uid=emma.collins` | Active |
| 10 | `daniel.harris` | User | Daniel Harris — AI Evolution Owner | LDAP Service | `uid=daniel.harris` | Active |
| 11 | `emily.clark` | User | Emily Clark — Patient | LDAP Service | `uid=emily.clark` | Active |
| 12 | `michael.brown` | User | Michael Brown — Doctor | LDAP Service | `uid=michael.brown` | Active |
| 13 | `grace.martin` | User | Grace Martin — Partner | LDAP Service | `uid=grace.martin` | Active |
| 14 | `henry.davis` | User | Henry Davis — Corporate Client | LDAP Service | `uid=henry.davis` | Active |
| 15 | `chloe.evans` | User | Chloe Evans — Marketer | LDAP Service | `uid=chloe.evans` | Active |
| 16 | `lucas.moore` | User | Lucas Moore — Call Center Operator | LDAP Service | `uid=lucas.moore` | Active |
| 17 | `amelia.taylor` | User | Amelia Taylor — Other User | LDAP Service | `uid=amelia.taylor` | Active |
| 18 | `app.patient-application` | External application | Patient Application | mTLS certificate profile | `spiffe://medintegra/apps/patient-application` | Active |
| 19 | `app.appointment-booking` | External application | Appointment Booking | mTLS certificate profile | `spiffe://medintegra/apps/appointment-booking` | Active |
| 20 | `app.medical-marketplace` | External application | Medical Marketplace | mTLS certificate profile | `spiffe://medintegra/apps/medical-marketplace` | Active |
| 21 | `app.telemedicine` | External application | Telemedicine | mTLS certificate profile | `spiffe://medintegra/apps/telemedicine` | Active |
| 22 | `app.medical-documentation` | External application | Medical Documentation Management | mTLS certificate profile | `spiffe://medintegra/apps/medical-documentation` | Active |
| 23 | `app.smart-health` | External application | Smart Device Health & Wellness | mTLS certificate profile | `spiffe://medintegra/apps/smart-health` | Active |
| 24 | `app.corporate-workspace` | External application | Corporate Client Workspace | mTLS certificate profile | `spiffe://medintegra/apps/corporate-workspace` | Active |
| 25 | `app.partner-workspace` | External application | Partner Workspace | mTLS certificate profile | `spiffe://medintegra/apps/partner-workspace` | Active |
| 26 | `app.call-center-crm` | External application | Call Center & CRM | mTLS certificate profile | `spiffe://medintegra/apps/call-center-crm` | Active |
| 27 | `app.ml-customer` | External application | ML Customers | mTLS certificate profile | `spiffe://medintegra/apps/ml-customer` | Active |
| 28 | `assistant.patient` | AI assistant | Patient AI Assistant | AI Automation Runtime | `assistant.patient` | Active |
| 29 | `assistant.doctor` | AI assistant | Doctor AI Assistant | AI Automation Runtime | `assistant.doctor` | Active |
| 30 | `assistant.partner` | AI assistant | Partner AI Assistant | AI Automation Runtime | `assistant.partner` | Active |
| 31 | `assistant.corporate-client` | AI assistant | Corporate Client AI Assistant | AI Automation Runtime | `assistant.corporate-client` | Active |
| 32 | `assistant.marketer` | AI assistant | Marketer AI Assistant | AI Automation Runtime | `assistant.marketer` | Active |
| 33 | `assistant.call-center` | AI assistant | Call Center Operator AI Assistant | AI Automation Runtime | `assistant.call-center` | Active |
| 34 | `agent.ai-evolution.daniel-harris` | AI agent | Daniel Harris — AI Evolution Agent | Agent RBAC database | `agent_id=agent.ai-evolution.daniel-harris` | Active |
| 35 | `agent.devops.olivia-carter` | AI agent | Olivia Carter — DevOps AI Agent | Agent RBAC database | `agent_id=agent.devops.olivia-carter` | Active |
| 36 | `agent.data-engineering.ethan-miller` | AI agent | Ethan Miller — Data Engineering AI Agent | Agent RBAC database | `agent_id=agent.data-engineering.ethan-miller` | Active |
| 37 | `agent.data-analyst.sophia-lee` | AI agent | Sophia Lee — Data Analyst AI Agent | Agent RBAC database | `agent_id=agent.data-analyst.sophia-lee` | Active |
| 38 | `agent.data-science.noah-wilson` | AI agent | Noah Wilson — Data Science AI Agent | Agent RBAC database | `agent_id=agent.data-science.noah-wilson` | Active |
| 39 | `agent.mlops.liam-walker` | AI agent | Liam Walker — MLOps AI Agent | Agent RBAC database | `agent_id=agent.mlops.liam-walker` | Active |
| 40 | `agent.ai-engineering.ava-thompson` | AI agent | Ava Thompson — AI Engineering AI Agent | Agent RBAC database | `agent_id=agent.ai-engineering.ava-thompson` | Active |
| 41 | `agent.data-governance.mia-roberts` | AI agent | Mia Roberts — Data Governance AI Agent | Agent RBAC database | `agent_id=agent.data-governance.mia-roberts` | Active |
| 42 | `agent.business-analysis.james-anderson` | AI agent | James Anderson — Business Analysis & Decision AI Agent | Agent RBAC database | `agent_id=agent.business-analysis.james-anderson` | Active |
| 43 | `agent.aient.chief-executive-officer` | AI agent | Emma Collins — MedIntegra Chief Executive Officer | Agent RBAC database | `agent_id=agent.aient.chief-executive-officer` | Active |
| 44 | `agent.aient.chief-operating-officer` | AI agent | Emma Collins — MedIntegra Chief Operating Officer | Agent RBAC database | `agent_id=agent.aient.chief-operating-officer` | Active |
| 45 | `agent.aient.operations-call-center-operator` | AI agent | Emma Collins — MedIntegra Call Center Operator | Agent RBAC database | `agent_id=agent.aient.operations-call-center-operator` | Active |
| 46 | `agent.aient.medical-registrar` | AI agent | Emma Collins — MedIntegra Medical Registrar | Agent RBAC database | `agent_id=agent.aient.medical-registrar` | Active |
| 47 | `agent.aient.logistics-manager` | AI agent | Emma Collins — MedIntegra Logistics Manager | Agent RBAC database | `agent_id=agent.aient.logistics-manager` | Active |
| 48 | `agent.aient.nurse-dispatcher` | AI agent | Emma Collins — MedIntegra Nurse Dispatcher | Agent RBAC database | `agent_id=agent.aient.nurse-dispatcher` | Active |
| 49 | `agent.aient.partnership-manager` | AI agent | Emma Collins — MedIntegra Partnership Manager | Agent RBAC database | `agent_id=agent.aient.partnership-manager` | Active |
| 50 | `agent.aient.chief-information-officer` | AI agent | Emma Collins — MedIntegra Chief Information Officer | Agent RBAC database | `agent_id=agent.aient.chief-information-officer` | Active |
| 51 | `agent.aient.enterprise-architect` | AI agent | Emma Collins — MedIntegra Enterprise Architect | Agent RBAC database | `agent_id=agent.aient.enterprise-architect` | Active |
| 52 | `agent.aient.infrastructure-architect` | AI agent | Emma Collins — MedIntegra Infrastructure Architect | Agent RBAC database | `agent_id=agent.aient.infrastructure-architect` | Active |
| 53 | `agent.aient.infrastructure-engineer` | AI agent | Emma Collins — MedIntegra Infrastructure Engineer | Agent RBAC database | `agent_id=agent.aient.infrastructure-engineer` | Active |
| 54 | `agent.aient.system-administrator` | AI agent | Emma Collins — MedIntegra System Administrator | Agent RBAC database | `agent_id=agent.aient.system-administrator` | Active |
| 55 | `agent.aient.it-support-specialist` | AI agent | Emma Collins — MedIntegra IT Support Specialist | Agent RBAC database | `agent_id=agent.aient.it-support-specialist` | Active |
| 56 | `agent.aient.chief-financial-officer` | AI agent | Emma Collins — MedIntegra Chief Financial Officer | Agent RBAC database | `agent_id=agent.aient.chief-financial-officer` | Active |
| 57 | `agent.aient.accountant` | AI agent | Emma Collins — MedIntegra Accountant | Agent RBAC database | `agent_id=agent.aient.accountant` | Active |
| 58 | `agent.aient.tax-specialist` | AI agent | Emma Collins — MedIntegra Tax Specialist | Agent RBAC database | `agent_id=agent.aient.tax-specialist` | Active |
| 59 | `agent.aient.financial-analyst` | AI agent | Emma Collins — MedIntegra Financial Analyst | Agent RBAC database | `agent_id=agent.aient.financial-analyst` | Active |
| 60 | `agent.aient.billing-specialist` | AI agent | Emma Collins — MedIntegra Billing Specialist | Agent RBAC database | `agent_id=agent.aient.billing-specialist` | Active |
| 61 | `agent.aient.chief-product-officer` | AI agent | Emma Collins — MedIntegra Chief Product Officer | Agent RBAC database | `agent_id=agent.aient.chief-product-officer` | Active |
| 62 | `agent.aient.product-owner` | AI agent | Emma Collins — MedIntegra Product Owner | Agent RBAC database | `agent_id=agent.aient.product-owner` | Active |
| 63 | `agent.aient.architect` | AI agent | Emma Collins — MedIntegra Architect | Agent RBAC database | `agent_id=agent.aient.architect` | Active |
| 64 | `agent.aient.analyst` | AI agent | Emma Collins — MedIntegra Analyst | Agent RBAC database | `agent_id=agent.aient.analyst` | Active |
| 65 | `agent.aient.designer` | AI agent | Emma Collins — MedIntegra Designer | Agent RBAC database | `agent_id=agent.aient.designer` | Active |
| 66 | `agent.aient.developer-programmer` | AI agent | Emma Collins — MedIntegra Developer-Programmer | Agent RBAC database | `agent_id=agent.aient.developer-programmer` | Active |
| 67 | `agent.aient.qa-engineer` | AI agent | Emma Collins — MedIntegra QA Engineer | Agent RBAC database | `agent_id=agent.aient.qa-engineer` | Active |
| 68 | `agent.aient.devops-engineer` | AI agent | Emma Collins — MedIntegra DevOps Engineer | Agent RBAC database | `agent_id=agent.aient.devops-engineer` | Active |
| 69 | `agent.aient.technical-writer` | AI agent | Emma Collins — MedIntegra Technical Writer | Agent RBAC database | `agent_id=agent.aient.technical-writer` | Active |
| 70 | `agent.aient.chief-marketing-officer` | AI agent | Emma Collins — MedIntegra Chief Marketing Officer | Agent RBAC database | `agent_id=agent.aient.chief-marketing-officer` | Active |
| 71 | `agent.aient.marketer` | AI agent | Emma Collins — MedIntegra Marketer | Agent RBAC database | `agent_id=agent.aient.marketer` | Active |
| 72 | `agent.aient.intelligence-manager` | AI agent | Emma Collins — MedIntegra Intelligence Manager | Agent RBAC database | `agent_id=agent.aient.intelligence-manager` | Active |
| 73 | `agent.aient.content-manager` | AI agent | Emma Collins — MedIntegra Content Manager | Agent RBAC database | `agent_id=agent.aient.content-manager` | Active |
| 74 | `agent.aient.pr-manager` | AI agent | Emma Collins — MedIntegra PR Manager | Agent RBAC database | `agent_id=agent.aient.pr-manager` | Active |
| 75 | `agent.aient.sales-manager` | AI agent | Emma Collins — MedIntegra Sales Manager | Agent RBAC database | `agent_id=agent.aient.sales-manager` | Active |
| 76 | `agent.aient.marketing-call-center-operator` | AI agent | Emma Collins — MedIntegra Call Center Operator | Agent RBAC database | `agent_id=agent.aient.marketing-call-center-operator` | Active |
| 77 | `agent.aient.chief-medical-officer` | AI agent | Emma Collins — MedIntegra Chief Medical Officer | Agent RBAC database | `agent_id=agent.aient.chief-medical-officer` | Active |
| 78 | `agent.aient.therapist` | AI agent | Emma Collins — MedIntegra Therapist | Agent RBAC database | `agent_id=agent.aient.therapist` | Active |
| 79 | `agent.aient.pediatrician` | AI agent | Emma Collins — MedIntegra Pediatrician | Agent RBAC database | `agent_id=agent.aient.pediatrician` | Active |
| 80 | `agent.aient.gynecologist` | AI agent | Emma Collins — MedIntegra Gynecologist | Agent RBAC database | `agent_id=agent.aient.gynecologist` | Active |
| 81 | `agent.aient.dermatologist` | AI agent | Emma Collins — MedIntegra Dermatologist | Agent RBAC database | `agent_id=agent.aient.dermatologist` | Active |
| 82 | `agent.aient.neurologist` | AI agent | Emma Collins — MedIntegra Neurologist | Agent RBAC database | `agent_id=agent.aient.neurologist` | Active |
| 83 | `agent.aient.gastroenterologist` | AI agent | Emma Collins — MedIntegra Gastroenterologist | Agent RBAC database | `agent_id=agent.aient.gastroenterologist` | Active |
| 84 | `agent.aient.cardiologist` | AI agent | Emma Collins — MedIntegra Cardiologist | Agent RBAC database | `agent_id=agent.aient.cardiologist` | Active |
| 85 | `agent.aient.otolaryngologist` | AI agent | Emma Collins — MedIntegra Otolaryngologist | Agent RBAC database | `agent_id=agent.aient.otolaryngologist` | Active |
| 86 | `agent.aient.endocrinologist` | AI agent | Emma Collins — MedIntegra Endocrinologist | Agent RBAC database | `agent_id=agent.aient.endocrinologist` | Active |
| 87 | `agent.aient.allergist` | AI agent | Emma Collins — MedIntegra Allergist | Agent RBAC database | `agent_id=agent.aient.allergist` | Active |
| 88 | `agent.aient.ophthalmologist` | AI agent | Emma Collins — MedIntegra Ophthalmologist | Agent RBAC database | `agent_id=agent.aient.ophthalmologist` | Active |
| 89 | `agent.aient.pulmonologist` | AI agent | Emma Collins — MedIntegra Pulmonologist | Agent RBAC database | `agent_id=agent.aient.pulmonologist` | Active |
| 90 | `agent.aient.dietitian` | AI agent | Emma Collins — MedIntegra Dietitian | Agent RBAC database | `agent_id=agent.aient.dietitian` | Active |
| 91 | `agent.aient.urologist` | AI agent | Emma Collins — MedIntegra Urologist | Agent RBAC database | `agent_id=agent.aient.urologist` | Active |
| 92 | `agent.aient.psychologist` | AI agent | Emma Collins — MedIntegra Psychologist | Agent RBAC database | `agent_id=agent.aient.psychologist` | Active |
| 93 | `agent.aient.psychiatrist` | AI agent | Emma Collins — MedIntegra Psychiatrist | Agent RBAC database | `agent_id=agent.aient.psychiatrist` | Active |
| 94 | `agent.aient.trichologist` | AI agent | Emma Collins — MedIntegra Trichologist | Agent RBAC database | `agent_id=agent.aient.trichologist` | Active |
| 95 | `agent.aient.traumatologist` | AI agent | Emma Collins — MedIntegra Traumatologist | Agent RBAC database | `agent_id=agent.aient.traumatologist` | Active |
| 96 | `agent.aient.veterinarian` | AI agent | Emma Collins — MedIntegra Veterinarian | Agent RBAC database | `agent_id=agent.aient.veterinarian` | Active |
| 97 | `agent.aient.chief-data-officer` | AI agent | Emma Collins — MedIntegra Chief Data Officer | Agent RBAC database | `agent_id=agent.aient.chief-data-officer` | Active |
| 98 | `agent.aient.data-ai-architect` | AI agent | Emma Collins — MedIntegra Data/AI Architect | Agent RBAC database | `agent_id=agent.aient.data-ai-architect` | Active |
| 99 | `agent.aient.data-scientist` | AI agent | Emma Collins — MedIntegra Data Scientist | Agent RBAC database | `agent_id=agent.aient.data-scientist` | Active |
| 100 | `agent.aient.data-analyst` | AI agent | Emma Collins — MedIntegra Data Analyst | Agent RBAC database | `agent_id=agent.aient.data-analyst` | Active |
| 101 | `agent.aient.data-engineer` | AI agent | Emma Collins — MedIntegra Data Engineer | Agent RBAC database | `agent_id=agent.aient.data-engineer` | Active |
| 102 | `agent.aient.ml-ai-developer` | AI agent | Emma Collins — MedIntegra ML/AI Developer | Agent RBAC database | `agent_id=agent.aient.ml-ai-developer` | Active |
| 103 | `agent.aient.dataops-mlops-engineer` | AI agent | Emma Collins — MedIntegra DataOps/MLOps Engineer | Agent RBAC database | `agent_id=agent.aient.dataops-mlops-engineer` | Active |
| 104 | `agent.aient.data-steward` | AI agent | Emma Collins — MedIntegra Data Steward | Agent RBAC database | `agent_id=agent.aient.data-steward` | Active |
| 105 | `agent.aient.chief-information-security-officer` | AI agent | Emma Collins — MedIntegra Chief Information Security Officer | Agent RBAC database | `agent_id=agent.aient.chief-information-security-officer` | Active |
| 106 | `agent.aient.security-architect` | AI agent | Emma Collins — MedIntegra Security Architect | Agent RBAC database | `agent_id=agent.aient.security-architect` | Active |
| 107 | `agent.aient.soc-analyst` | AI agent | Emma Collins — MedIntegra SOC Analyst | Agent RBAC database | `agent_id=agent.aient.soc-analyst` | Active |
| 108 | `agent.aient.cyber-intelligence-analyst` | AI agent | Emma Collins — MedIntegra Cyber Intelligence Analyst | Agent RBAC database | `agent_id=agent.aient.cyber-intelligence-analyst` | Active |
| 109 | `agent.aient.iam-manager` | AI agent | Emma Collins — MedIntegra IAM Manager | Agent RBAC database | `agent_id=agent.aient.iam-manager` | Active |
| 110 | `agent.aient.data-security-officer` | AI agent | Emma Collins — MedIntegra Data Security Officer | Agent RBAC database | `agent_id=agent.aient.data-security-officer` | Active |
| 111 | `agent.aient.grc-manager` | AI agent | Emma Collins — MedIntegra GRC Manager | Agent RBAC database | `agent_id=agent.aient.grc-manager` | Active |
| 112 | `agent.aient.chief-hr-officer` | AI agent | Emma Collins — MedIntegra Chief HR Officer | Agent RBAC database | `agent_id=agent.aient.chief-hr-officer` | Active |
| 113 | `agent.aient.recruiter` | AI agent | Emma Collins — MedIntegra Recruiter | Agent RBAC database | `agent_id=agent.aient.recruiter` | Active |
| 114 | `agent.aient.employee-career-partner` | AI agent | Emma Collins — MedIntegra Employee Career Partner | Agent RBAC database | `agent_id=agent.aient.employee-career-partner` | Active |
| 115 | `agent.aient.hr-operationalist` | AI agent | Emma Collins — MedIntegra HR Operationalist | Agent RBAC database | `agent_id=agent.aient.hr-operationalist` | Active |
| 116 | `agent.aient.chief-legal-officer` | AI agent | Emma Collins — MedIntegra Chief Legal Officer | Agent RBAC database | `agent_id=agent.aient.chief-legal-officer` | Active |
| 117 | `agent.aient.contract-lawyer` | AI agent | Emma Collins — MedIntegra Contract Lawyer | Agent RBAC database | `agent_id=agent.aient.contract-lawyer` | Active |
| 118 | `agent.aient.claims-lawyer` | AI agent | Emma Collins — MedIntegra Claims Lawyer | Agent RBAC database | `agent_id=agent.aient.claims-lawyer` | Active |
| 119 | `agent.aient.regulatory-lawyer` | AI agent | Emma Collins — MedIntegra Regulatory Lawyer | Agent RBAC database | `agent_id=agent.aient.regulatory-lawyer` | Active |

**Using the table.** The IAM process creates or verifies the record in the corresponding identity source and uses Subject ID as the assignment and audit key. AI-employee identifiers refer to the organizational model in [MedIntegra AI Products](MedIntegra-AI-Products).

### Role Assignments

An assignment links a concrete subject to an architectural role and identifies its implementation mechanism: LDAP group, certificate profile, runtime policy or Agent RBAC mapping. Its attributes record the validity period, request, approver, state.

**Naming convention.** An assignment code uses `ASSIGN_<SUBJECT>_TO_<ROLE_CODE>`; Subject ID segments are converted to uppercase and joined with `_`.

| # | Assignment Code | Subject ID | Role Code | Assignment Mechanism | Valid From | Valid Until | Request | Approved By | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `ASSIGN_OLIVIA_CARTER_TO_DEVOPS_ENGINEER` | `olivia.carter` | `DEVOPS_ENGINEER` | LDAP group `RG_DEVOPS_ENGINEER_PROD` | 2026-08-04 | — | `IAM-REQ-OLIVIA-CARTER` | Platform Owner | Active |
| 2 | `ASSIGN_ETHAN_MILLER_TO_DATA_ENGINEER` | `ethan.miller` | `DATA_ENGINEER` | LDAP group `RG_DATA_ENGINEER_LAB` | 2026-08-04 | — | `IAM-REQ-ETHAN-MILLER` | Head of Data Engineering | Active |
| 3 | `ASSIGN_SOPHIA_LEE_TO_DATA_ANALYST` | `sophia.lee` | `DATA_ANALYST` | LDAP group `RG_DATA_ANALYST_ANALYTICS` | 2026-08-04 | — | `IAM-REQ-SOPHIA-LEE` | Head of Analytics | Active |
| 4 | `ASSIGN_NOAH_WILSON_TO_DATA_SCIENTIST` | `noah.wilson` | `DATA_SCIENTIST` | LDAP group `RG_DATA_SCIENTIST_LAB` | 2026-08-04 | — | `IAM-REQ-NOAH-WILSON` | Head of Data Science | Active |
| 5 | `ASSIGN_LIAM_WALKER_TO_MLOPS_ENGINEER` | `liam.walker` | `MLOPS_ENGINEER` | LDAP group `RG_MLOPS_ENGINEER_PROD` | 2026-08-04 | — | `IAM-REQ-LIAM-WALKER` | Head of MLOps | Active |
| 6 | `ASSIGN_AVA_THOMPSON_TO_AI_ENGINEER` | `ava.thompson` | `AI_ENGINEER` | LDAP group `RG_AI_ENGINEER_LAB` | 2026-08-04 | — | `IAM-REQ-AVA-THOMPSON` | Head of AI Engineering | Active |
| 7 | `ASSIGN_MIA_ROBERTS_TO_DATA_STEWARD` | `mia.roberts` | `DATA_STEWARD` | LDAP group `RG_DATA_STEWARD_GOV` | 2026-08-04 | — | `IAM-REQ-MIA-ROBERTS` | Chief Data Officer | Active |
| 8 | `ASSIGN_JAMES_ANDERSON_TO_BUSINESS_USER` | `james.anderson` | `BUSINESS_USER` | LDAP group `RG_BUSINESS_USER_ANALYTICS` | 2026-08-04 | — | `IAM-REQ-JAMES-ANDERSON` | Business Domain Owner | Active |
| 9 | `ASSIGN_EMMA_COLLINS_TO_AI_ENTERPRISE_OWNER` | `emma.collins` | `AI_ENTERPRISE_OWNER` | LDAP group `RG_AI_ENTERPRISE_OWNER_PROD` | 2026-08-04 | — | `IAM-REQ-EMMA-COLLINS` | Executive Board | Active |
| 10 | `ASSIGN_DANIEL_HARRIS_TO_AI_EVOLUTION_OWNER` | `daniel.harris` | `AI_EVOLUTION_OWNER` | LDAP group `RG_AI_EVOLUTION_OWNER_PROD` | 2026-08-04 | — | `IAM-REQ-DANIEL-HARRIS` | Head of AI Engineering | Active |
| 11 | `ASSIGN_EMILY_CLARK_TO_PATIENT` | `emily.clark` | `PATIENT` | LDAP group `RG_PATIENT_SERVICES` | 2026-08-04 | — | `IAM-REQ-EMILY-CLARK` | Patient Services Owner | Active |
| 12 | `ASSIGN_MICHAEL_BROWN_TO_DOCTOR` | `michael.brown` | `DOCTOR` | LDAP group `RG_DOCTOR_SERVICES` | 2026-08-04 | — | `IAM-REQ-MICHAEL-BROWN` | Chief Medical Officer | Active |
| 13 | `ASSIGN_GRACE_MARTIN_TO_PARTNER` | `grace.martin` | `PARTNER` | LDAP group `RG_PARTNER_SERVICES` | 2026-08-04 | — | `IAM-REQ-GRACE-MARTIN` | Partnership Owner | Active |
| 14 | `ASSIGN_HENRY_DAVIS_TO_CORPORATE_CLIENT` | `henry.davis` | `CORPORATE_CLIENT` | LDAP group `RG_CORPORATE_CLIENT_SERVICES` | 2026-08-04 | — | `IAM-REQ-HENRY-DAVIS` | Corporate Programs Owner | Active |
| 15 | `ASSIGN_CHLOE_EVANS_TO_MARKETER` | `chloe.evans` | `MARKETER` | LDAP group `RG_MARKETER_CRM` | 2026-08-04 | — | `IAM-REQ-CHLOE-EVANS` | Chief Marketing Officer | Active |
| 16 | `ASSIGN_LUCAS_MOORE_TO_CALL_CENTER_OPERATOR` | `lucas.moore` | `CALL_CENTER_OPERATOR` | LDAP group `RG_CALL_CENTER_OPERATOR_CRM` | 2026-08-04 | — | `IAM-REQ-LUCAS-MOORE` | Contact Center Owner | Active |
| 17 | `ASSIGN_AMELIA_TAYLOR_TO_OTHER_USER` | `amelia.taylor` | `OTHER_USER` | LDAP group `RG_OTHER_USER_ML` | 2026-08-04 | 2027-08-03 | `IAM-REQ-AMELIA-TAYLOR` | External Services Owner | Active |
| 18 | `ASSIGN_APP_PATIENT_APPLICATION_TO_APP_PATIENT_APPLICATION` | `app.patient-application` | `APP_PATIENT_APPLICATION` | Certificate profile `CERT_APP_PATIENT_APPLICATION` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-PATIENT-APPLICATION` | Patient Application Owner | Active |
| 19 | `ASSIGN_APP_APPOINTMENT_BOOKING_TO_APP_APPOINTMENT_BOOKING` | `app.appointment-booking` | `APP_APPOINTMENT_BOOKING` | Certificate profile `CERT_APP_APPOINTMENT_BOOKING` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-APPOINTMENT-BOOKING` | Appointment Product Owner | Active |
| 20 | `ASSIGN_APP_MEDICAL_MARKETPLACE_TO_APP_MEDICAL_MARKETPLACE` | `app.medical-marketplace` | `APP_MEDICAL_MARKETPLACE` | Certificate profile `CERT_APP_MEDICAL_MARKETPLACE` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-MEDICAL-MARKETPLACE` | Marketplace Product Owner | Active |
| 21 | `ASSIGN_APP_TELEMEDICINE_TO_APP_TELEMEDICINE` | `app.telemedicine` | `APP_TELEMEDICINE` | Certificate profile `CERT_APP_TELEMEDICINE` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-TELEMEDICINE` | Telemedicine Product Owner | Active |
| 22 | `ASSIGN_APP_MEDICAL_DOCUMENTATION_TO_APP_MEDICAL_DOCUMENTATION` | `app.medical-documentation` | `APP_MEDICAL_DOCUMENTATION` | Certificate profile `CERT_APP_MEDICAL_DOCUMENTATION` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-MEDICAL-DOCUMENTATION` | Medical Documentation Owner | Active |
| 23 | `ASSIGN_APP_SMART_HEALTH_TO_APP_SMART_HEALTH` | `app.smart-health` | `APP_SMART_HEALTH` | Certificate profile `CERT_APP_SMART_HEALTH` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-SMART-HEALTH` | Digital Health Owner | Active |
| 24 | `ASSIGN_APP_CORPORATE_WORKSPACE_TO_APP_CORPORATE_WORKSPACE` | `app.corporate-workspace` | `APP_CORPORATE_WORKSPACE` | Certificate profile `CERT_APP_CORPORATE_WORKSPACE` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-CORPORATE-WORKSPACE` | Corporate Workspace Owner | Active |
| 25 | `ASSIGN_APP_PARTNER_WORKSPACE_TO_APP_PARTNER_WORKSPACE` | `app.partner-workspace` | `APP_PARTNER_WORKSPACE` | Certificate profile `CERT_APP_PARTNER_WORKSPACE` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-PARTNER-WORKSPACE` | Partner Workspace Owner | Active |
| 26 | `ASSIGN_APP_CALL_CENTER_CRM_TO_APP_CALL_CENTER_CRM` | `app.call-center-crm` | `APP_CALL_CENTER_CRM` | Certificate profile `CERT_APP_CALL_CENTER_CRM` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-CALL-CENTER-CRM` | CRM Product Owner | Active |
| 27 | `ASSIGN_APP_ML_CUSTOMER_TO_APP_ML_CUSTOMER` | `app.ml-customer` | `APP_ML_CUSTOMER` | Certificate profile `CERT_APP_ML_CUSTOMER` | 2026-08-04 | 2027-08-03 | `IAM-REQ-APP-ML-CUSTOMER` | ML Services Owner | Active |
| 28 | `ASSIGN_ASSISTANT_PATIENT_TO_ASSISTANT_PATIENT` | `assistant.patient` | `ASSISTANT_PATIENT` | Runtime policy `RUNTIME_ROLE_ASSISTANT_PATIENT` | 2026-08-04 | — | `IAM-REQ-ASSISTANT-PATIENT` | Patient AI Product Owner | Active |
| 29 | `ASSIGN_ASSISTANT_DOCTOR_TO_ASSISTANT_DOCTOR` | `assistant.doctor` | `ASSISTANT_DOCTOR` | Runtime policy `RUNTIME_ROLE_ASSISTANT_DOCTOR` | 2026-08-04 | — | `IAM-REQ-ASSISTANT-DOCTOR` | Doctor AI Product Owner | Active |
| 30 | `ASSIGN_ASSISTANT_PARTNER_TO_ASSISTANT_PARTNER` | `assistant.partner` | `ASSISTANT_PARTNER` | Runtime policy `RUNTIME_ROLE_ASSISTANT_PARTNER` | 2026-08-04 | — | `IAM-REQ-ASSISTANT-PARTNER` | Partner AI Product Owner | Active |
| 31 | `ASSIGN_ASSISTANT_CORPORATE_CLIENT_TO_ASSISTANT_CORPORATE_CLIENT` | `assistant.corporate-client` | `ASSISTANT_CORPORATE_CLIENT` | Runtime policy `RUNTIME_ROLE_ASSISTANT_CORPORATE_CLIENT` | 2026-08-04 | — | `IAM-REQ-ASSISTANT-CORPORATE-CLIENT` | Corporate AI Product Owner | Active |
| 32 | `ASSIGN_ASSISTANT_MARKETER_TO_ASSISTANT_MARKETER` | `assistant.marketer` | `ASSISTANT_MARKETER` | Runtime policy `RUNTIME_ROLE_ASSISTANT_MARKETER` | 2026-08-04 | — | `IAM-REQ-ASSISTANT-MARKETER` | Marketing AI Product Owner | Active |
| 33 | `ASSIGN_ASSISTANT_CALL_CENTER_TO_ASSISTANT_CALL_CENTER` | `assistant.call-center` | `ASSISTANT_CALL_CENTER` | Runtime policy `RUNTIME_ROLE_ASSISTANT_CALL_CENTER` | 2026-08-04 | — | `IAM-REQ-ASSISTANT-CALL-CENTER` | Contact Center AI Product Owner | Active |
| 34 | `ASSIGN_AGENT_AI_EVOLUTION_DANIEL_HARRIS_TO_AGENT_AI_EVOLUTION` | `agent.ai-evolution.daniel-harris` | `AGENT_AI_EVOLUTION` | Agent RBAC mapping `ARBAC_AGENT_AI_EVOLUTION_DANIEL_HARRIS` | 2026-08-04 | — | `IAM-REQ-AGENT-AI-EVOLUTION-DANIEL-HARRIS` | AI Evolution Owner | Active |
| 35 | `ASSIGN_AGENT_DEVOPS_OLIVIA_CARTER_TO_AGENT_DEVOPS` | `agent.devops.olivia-carter` | `AGENT_DEVOPS` | Agent RBAC mapping `ARBAC_AGENT_DEVOPS_OLIVIA_CARTER` | 2026-08-04 | — | `IAM-REQ-AGENT-DEVOPS-OLIVIA-CARTER` | DevOps Engineer | Active |
| 36 | `ASSIGN_AGENT_DATA_ENGINEERING_ETHAN_MILLER_TO_AGENT_DATA_ENGINEERING` | `agent.data-engineering.ethan-miller` | `AGENT_DATA_ENGINEERING` | Agent RBAC mapping `ARBAC_AGENT_DATA_ENGINEERING_ETHAN_MILLER` | 2026-08-04 | — | `IAM-REQ-AGENT-DATA-ENGINEERING-ETHAN-MILLER` | Data Engineer | Active |
| 37 | `ASSIGN_AGENT_DATA_ANALYST_SOPHIA_LEE_TO_AGENT_DATA_ANALYST` | `agent.data-analyst.sophia-lee` | `AGENT_DATA_ANALYST` | Agent RBAC mapping `ARBAC_AGENT_DATA_ANALYST_SOPHIA_LEE` | 2026-08-04 | — | `IAM-REQ-AGENT-DATA-ANALYST-SOPHIA-LEE` | Data Analyst | Active |
| 38 | `ASSIGN_AGENT_DATA_SCIENCE_NOAH_WILSON_TO_AGENT_DATA_SCIENCE` | `agent.data-science.noah-wilson` | `AGENT_DATA_SCIENCE` | Agent RBAC mapping `ARBAC_AGENT_DATA_SCIENCE_NOAH_WILSON` | 2026-08-04 | — | `IAM-REQ-AGENT-DATA-SCIENCE-NOAH-WILSON` | Data Scientist | Active |
| 39 | `ASSIGN_AGENT_MLOPS_LIAM_WALKER_TO_AGENT_MLOPS` | `agent.mlops.liam-walker` | `AGENT_MLOPS` | Agent RBAC mapping `ARBAC_AGENT_MLOPS_LIAM_WALKER` | 2026-08-04 | — | `IAM-REQ-AGENT-MLOPS-LIAM-WALKER` | MLOps Engineer | Active |
| 40 | `ASSIGN_AGENT_AI_ENGINEERING_AVA_THOMPSON_TO_AGENT_AI_ENGINEERING` | `agent.ai-engineering.ava-thompson` | `AGENT_AI_ENGINEERING` | Agent RBAC mapping `ARBAC_AGENT_AI_ENGINEERING_AVA_THOMPSON` | 2026-08-04 | — | `IAM-REQ-AGENT-AI-ENGINEERING-AVA-THOMPSON` | AI Engineer | Active |
| 41 | `ASSIGN_AGENT_DATA_GOVERNANCE_MIA_ROBERTS_TO_AGENT_DATA_GOVERNANCE` | `agent.data-governance.mia-roberts` | `AGENT_DATA_GOVERNANCE` | Agent RBAC mapping `ARBAC_AGENT_DATA_GOVERNANCE_MIA_ROBERTS` | 2026-08-04 | — | `IAM-REQ-AGENT-DATA-GOVERNANCE-MIA-ROBERTS` | Data Steward | Active |
| 42 | `ASSIGN_AGENT_BUSINESS_ANALYSIS_JAMES_ANDERSON_TO_AGENT_BUSINESS_ANALYSIS` | `agent.business-analysis.james-anderson` | `AGENT_BUSINESS_ANALYSIS` | Agent RBAC mapping `ARBAC_AGENT_BUSINESS_ANALYSIS_JAMES_ANDERSON` | 2026-08-04 | — | `IAM-REQ-AGENT-BUSINESS-ANALYSIS-JAMES-ANDERSON` | Business User | Active |
| 43 | `ASSIGN_AGENT_AIENT_CHIEF_EXECUTIVE_OFFICER_TO_AIENT_CHIEF_EXECUTIVE_OFFICER` | `agent.aient.chief-executive-officer` | `AIENT_CHIEF_EXECUTIVE_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_EXECUTIVE_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-EXECUTIVE-OFFICER` | AI Enterprise Owner | Active |
| 44 | `ASSIGN_AGENT_AIENT_CHIEF_OPERATING_OFFICER_TO_AIENT_CHIEF_OPERATING_OFFICER` | `agent.aient.chief-operating-officer` | `AIENT_CHIEF_OPERATING_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_OPERATING_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-OPERATING-OFFICER` | AI Enterprise Owner | Active |
| 45 | `ASSIGN_AGENT_AIENT_OPERATIONS_CALL_CENTER_OPERATOR_TO_AIENT_OPERATIONS_CALL_CENTER_OPERATOR` | `agent.aient.operations-call-center-operator` | `AIENT_OPERATIONS_CALL_CENTER_OPERATOR` | Agent RBAC mapping `ARBAC_AGENT_AIENT_OPERATIONS_CALL_CENTER_OPERATOR` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-OPERATIONS-CALL-CENTER-OPERATOR` | AI Enterprise Owner | Active |
| 46 | `ASSIGN_AGENT_AIENT_MEDICAL_REGISTRAR_TO_AIENT_MEDICAL_REGISTRAR` | `agent.aient.medical-registrar` | `AIENT_MEDICAL_REGISTRAR` | Agent RBAC mapping `ARBAC_AGENT_AIENT_MEDICAL_REGISTRAR` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-MEDICAL-REGISTRAR` | AI Enterprise Owner | Active |
| 47 | `ASSIGN_AGENT_AIENT_LOGISTICS_MANAGER_TO_AIENT_LOGISTICS_MANAGER` | `agent.aient.logistics-manager` | `AIENT_LOGISTICS_MANAGER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_LOGISTICS_MANAGER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-LOGISTICS-MANAGER` | AI Enterprise Owner | Active |
| 48 | `ASSIGN_AGENT_AIENT_NURSE_DISPATCHER_TO_AIENT_NURSE_DISPATCHER` | `agent.aient.nurse-dispatcher` | `AIENT_NURSE_DISPATCHER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_NURSE_DISPATCHER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-NURSE-DISPATCHER` | AI Enterprise Owner | Active |
| 49 | `ASSIGN_AGENT_AIENT_PARTNERSHIP_MANAGER_TO_AIENT_PARTNERSHIP_MANAGER` | `agent.aient.partnership-manager` | `AIENT_PARTNERSHIP_MANAGER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_PARTNERSHIP_MANAGER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-PARTNERSHIP-MANAGER` | AI Enterprise Owner | Active |
| 50 | `ASSIGN_AGENT_AIENT_CHIEF_INFORMATION_OFFICER_TO_AIENT_CHIEF_INFORMATION_OFFICER` | `agent.aient.chief-information-officer` | `AIENT_CHIEF_INFORMATION_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_INFORMATION_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-INFORMATION-OFFICER` | AI Enterprise Owner | Active |
| 51 | `ASSIGN_AGENT_AIENT_ENTERPRISE_ARCHITECT_TO_AIENT_ENTERPRISE_ARCHITECT` | `agent.aient.enterprise-architect` | `AIENT_ENTERPRISE_ARCHITECT` | Agent RBAC mapping `ARBAC_AGENT_AIENT_ENTERPRISE_ARCHITECT` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-ENTERPRISE-ARCHITECT` | AI Enterprise Owner | Active |
| 52 | `ASSIGN_AGENT_AIENT_INFRASTRUCTURE_ARCHITECT_TO_AIENT_INFRASTRUCTURE_ARCHITECT` | `agent.aient.infrastructure-architect` | `AIENT_INFRASTRUCTURE_ARCHITECT` | Agent RBAC mapping `ARBAC_AGENT_AIENT_INFRASTRUCTURE_ARCHITECT` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-INFRASTRUCTURE-ARCHITECT` | AI Enterprise Owner | Active |
| 53 | `ASSIGN_AGENT_AIENT_INFRASTRUCTURE_ENGINEER_TO_AIENT_INFRASTRUCTURE_ENGINEER` | `agent.aient.infrastructure-engineer` | `AIENT_INFRASTRUCTURE_ENGINEER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_INFRASTRUCTURE_ENGINEER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-INFRASTRUCTURE-ENGINEER` | AI Enterprise Owner | Active |
| 54 | `ASSIGN_AGENT_AIENT_SYSTEM_ADMINISTRATOR_TO_AIENT_SYSTEM_ADMINISTRATOR` | `agent.aient.system-administrator` | `AIENT_SYSTEM_ADMINISTRATOR` | Agent RBAC mapping `ARBAC_AGENT_AIENT_SYSTEM_ADMINISTRATOR` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-SYSTEM-ADMINISTRATOR` | AI Enterprise Owner | Active |
| 55 | `ASSIGN_AGENT_AIENT_IT_SUPPORT_SPECIALIST_TO_AIENT_IT_SUPPORT_SPECIALIST` | `agent.aient.it-support-specialist` | `AIENT_IT_SUPPORT_SPECIALIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_IT_SUPPORT_SPECIALIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-IT-SUPPORT-SPECIALIST` | AI Enterprise Owner | Active |
| 56 | `ASSIGN_AGENT_AIENT_CHIEF_FINANCIAL_OFFICER_TO_AIENT_CHIEF_FINANCIAL_OFFICER` | `agent.aient.chief-financial-officer` | `AIENT_CHIEF_FINANCIAL_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_FINANCIAL_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-FINANCIAL-OFFICER` | AI Enterprise Owner | Active |
| 57 | `ASSIGN_AGENT_AIENT_ACCOUNTANT_TO_AIENT_ACCOUNTANT` | `agent.aient.accountant` | `AIENT_ACCOUNTANT` | Agent RBAC mapping `ARBAC_AGENT_AIENT_ACCOUNTANT` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-ACCOUNTANT` | AI Enterprise Owner | Active |
| 58 | `ASSIGN_AGENT_AIENT_TAX_SPECIALIST_TO_AIENT_TAX_SPECIALIST` | `agent.aient.tax-specialist` | `AIENT_TAX_SPECIALIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_TAX_SPECIALIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-TAX-SPECIALIST` | AI Enterprise Owner | Active |
| 59 | `ASSIGN_AGENT_AIENT_FINANCIAL_ANALYST_TO_AIENT_FINANCIAL_ANALYST` | `agent.aient.financial-analyst` | `AIENT_FINANCIAL_ANALYST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_FINANCIAL_ANALYST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-FINANCIAL-ANALYST` | AI Enterprise Owner | Active |
| 60 | `ASSIGN_AGENT_AIENT_BILLING_SPECIALIST_TO_AIENT_BILLING_SPECIALIST` | `agent.aient.billing-specialist` | `AIENT_BILLING_SPECIALIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_BILLING_SPECIALIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-BILLING-SPECIALIST` | AI Enterprise Owner | Active |
| 61 | `ASSIGN_AGENT_AIENT_CHIEF_PRODUCT_OFFICER_TO_AIENT_CHIEF_PRODUCT_OFFICER` | `agent.aient.chief-product-officer` | `AIENT_CHIEF_PRODUCT_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_PRODUCT_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-PRODUCT-OFFICER` | AI Enterprise Owner | Active |
| 62 | `ASSIGN_AGENT_AIENT_PRODUCT_OWNER_TO_AIENT_PRODUCT_OWNER` | `agent.aient.product-owner` | `AIENT_PRODUCT_OWNER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_PRODUCT_OWNER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-PRODUCT-OWNER` | AI Enterprise Owner | Active |
| 63 | `ASSIGN_AGENT_AIENT_ARCHITECT_TO_AIENT_ARCHITECT` | `agent.aient.architect` | `AIENT_ARCHITECT` | Agent RBAC mapping `ARBAC_AGENT_AIENT_ARCHITECT` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-ARCHITECT` | AI Enterprise Owner | Active |
| 64 | `ASSIGN_AGENT_AIENT_ANALYST_TO_AIENT_ANALYST` | `agent.aient.analyst` | `AIENT_ANALYST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_ANALYST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-ANALYST` | AI Enterprise Owner | Active |
| 65 | `ASSIGN_AGENT_AIENT_DESIGNER_TO_AIENT_DESIGNER` | `agent.aient.designer` | `AIENT_DESIGNER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DESIGNER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DESIGNER` | AI Enterprise Owner | Active |
| 66 | `ASSIGN_AGENT_AIENT_DEVELOPER_PROGRAMMER_TO_AIENT_DEVELOPER_PROGRAMMER` | `agent.aient.developer-programmer` | `AIENT_DEVELOPER_PROGRAMMER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DEVELOPER_PROGRAMMER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DEVELOPER-PROGRAMMER` | AI Enterprise Owner | Active |
| 67 | `ASSIGN_AGENT_AIENT_QA_ENGINEER_TO_AIENT_QA_ENGINEER` | `agent.aient.qa-engineer` | `AIENT_QA_ENGINEER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_QA_ENGINEER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-QA-ENGINEER` | AI Enterprise Owner | Active |
| 68 | `ASSIGN_AGENT_AIENT_DEVOPS_ENGINEER_TO_AIENT_DEVOPS_ENGINEER` | `agent.aient.devops-engineer` | `AIENT_DEVOPS_ENGINEER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DEVOPS_ENGINEER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DEVOPS-ENGINEER` | AI Enterprise Owner | Active |
| 69 | `ASSIGN_AGENT_AIENT_TECHNICAL_WRITER_TO_AIENT_TECHNICAL_WRITER` | `agent.aient.technical-writer` | `AIENT_TECHNICAL_WRITER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_TECHNICAL_WRITER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-TECHNICAL-WRITER` | AI Enterprise Owner | Active |
| 70 | `ASSIGN_AGENT_AIENT_CHIEF_MARKETING_OFFICER_TO_AIENT_CHIEF_MARKETING_OFFICER` | `agent.aient.chief-marketing-officer` | `AIENT_CHIEF_MARKETING_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_MARKETING_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-MARKETING-OFFICER` | AI Enterprise Owner | Active |
| 71 | `ASSIGN_AGENT_AIENT_MARKETER_TO_AIENT_MARKETER` | `agent.aient.marketer` | `AIENT_MARKETER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_MARKETER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-MARKETER` | AI Enterprise Owner | Active |
| 72 | `ASSIGN_AGENT_AIENT_INTELLIGENCE_MANAGER_TO_AIENT_INTELLIGENCE_MANAGER` | `agent.aient.intelligence-manager` | `AIENT_INTELLIGENCE_MANAGER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_INTELLIGENCE_MANAGER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-INTELLIGENCE-MANAGER` | AI Enterprise Owner | Active |
| 73 | `ASSIGN_AGENT_AIENT_CONTENT_MANAGER_TO_AIENT_CONTENT_MANAGER` | `agent.aient.content-manager` | `AIENT_CONTENT_MANAGER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CONTENT_MANAGER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CONTENT-MANAGER` | AI Enterprise Owner | Active |
| 74 | `ASSIGN_AGENT_AIENT_PR_MANAGER_TO_AIENT_PR_MANAGER` | `agent.aient.pr-manager` | `AIENT_PR_MANAGER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_PR_MANAGER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-PR-MANAGER` | AI Enterprise Owner | Active |
| 75 | `ASSIGN_AGENT_AIENT_SALES_MANAGER_TO_AIENT_SALES_MANAGER` | `agent.aient.sales-manager` | `AIENT_SALES_MANAGER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_SALES_MANAGER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-SALES-MANAGER` | AI Enterprise Owner | Active |
| 76 | `ASSIGN_AGENT_AIENT_MARKETING_CALL_CENTER_OPERATOR_TO_AIENT_MARKETING_CALL_CENTER_OPERATOR` | `agent.aient.marketing-call-center-operator` | `AIENT_MARKETING_CALL_CENTER_OPERATOR` | Agent RBAC mapping `ARBAC_AGENT_AIENT_MARKETING_CALL_CENTER_OPERATOR` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-MARKETING-CALL-CENTER-OPERATOR` | AI Enterprise Owner | Active |
| 77 | `ASSIGN_AGENT_AIENT_CHIEF_MEDICAL_OFFICER_TO_AIENT_CHIEF_MEDICAL_OFFICER` | `agent.aient.chief-medical-officer` | `AIENT_CHIEF_MEDICAL_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_MEDICAL_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-MEDICAL-OFFICER` | AI Enterprise Owner | Active |
| 78 | `ASSIGN_AGENT_AIENT_THERAPIST_TO_AIENT_THERAPIST` | `agent.aient.therapist` | `AIENT_THERAPIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_THERAPIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-THERAPIST` | AI Enterprise Owner | Active |
| 79 | `ASSIGN_AGENT_AIENT_PEDIATRICIAN_TO_AIENT_PEDIATRICIAN` | `agent.aient.pediatrician` | `AIENT_PEDIATRICIAN` | Agent RBAC mapping `ARBAC_AGENT_AIENT_PEDIATRICIAN` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-PEDIATRICIAN` | AI Enterprise Owner | Active |
| 80 | `ASSIGN_AGENT_AIENT_GYNECOLOGIST_TO_AIENT_GYNECOLOGIST` | `agent.aient.gynecologist` | `AIENT_GYNECOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_GYNECOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-GYNECOLOGIST` | AI Enterprise Owner | Active |
| 81 | `ASSIGN_AGENT_AIENT_DERMATOLOGIST_TO_AIENT_DERMATOLOGIST` | `agent.aient.dermatologist` | `AIENT_DERMATOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DERMATOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DERMATOLOGIST` | AI Enterprise Owner | Active |
| 82 | `ASSIGN_AGENT_AIENT_NEUROLOGIST_TO_AIENT_NEUROLOGIST` | `agent.aient.neurologist` | `AIENT_NEUROLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_NEUROLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-NEUROLOGIST` | AI Enterprise Owner | Active |
| 83 | `ASSIGN_AGENT_AIENT_GASTROENTEROLOGIST_TO_AIENT_GASTROENTEROLOGIST` | `agent.aient.gastroenterologist` | `AIENT_GASTROENTEROLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_GASTROENTEROLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-GASTROENTEROLOGIST` | AI Enterprise Owner | Active |
| 84 | `ASSIGN_AGENT_AIENT_CARDIOLOGIST_TO_AIENT_CARDIOLOGIST` | `agent.aient.cardiologist` | `AIENT_CARDIOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CARDIOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CARDIOLOGIST` | AI Enterprise Owner | Active |
| 85 | `ASSIGN_AGENT_AIENT_OTOLARYNGOLOGIST_TO_AIENT_OTOLARYNGOLOGIST` | `agent.aient.otolaryngologist` | `AIENT_OTOLARYNGOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_OTOLARYNGOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-OTOLARYNGOLOGIST` | AI Enterprise Owner | Active |
| 86 | `ASSIGN_AGENT_AIENT_ENDOCRINOLOGIST_TO_AIENT_ENDOCRINOLOGIST` | `agent.aient.endocrinologist` | `AIENT_ENDOCRINOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_ENDOCRINOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-ENDOCRINOLOGIST` | AI Enterprise Owner | Active |
| 87 | `ASSIGN_AGENT_AIENT_ALLERGIST_TO_AIENT_ALLERGIST` | `agent.aient.allergist` | `AIENT_ALLERGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_ALLERGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-ALLERGIST` | AI Enterprise Owner | Active |
| 88 | `ASSIGN_AGENT_AIENT_OPHTHALMOLOGIST_TO_AIENT_OPHTHALMOLOGIST` | `agent.aient.ophthalmologist` | `AIENT_OPHTHALMOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_OPHTHALMOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-OPHTHALMOLOGIST` | AI Enterprise Owner | Active |
| 89 | `ASSIGN_AGENT_AIENT_PULMONOLOGIST_TO_AIENT_PULMONOLOGIST` | `agent.aient.pulmonologist` | `AIENT_PULMONOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_PULMONOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-PULMONOLOGIST` | AI Enterprise Owner | Active |
| 90 | `ASSIGN_AGENT_AIENT_DIETITIAN_TO_AIENT_DIETITIAN` | `agent.aient.dietitian` | `AIENT_DIETITIAN` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DIETITIAN` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DIETITIAN` | AI Enterprise Owner | Active |
| 91 | `ASSIGN_AGENT_AIENT_UROLOGIST_TO_AIENT_UROLOGIST` | `agent.aient.urologist` | `AIENT_UROLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_UROLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-UROLOGIST` | AI Enterprise Owner | Active |
| 92 | `ASSIGN_AGENT_AIENT_PSYCHOLOGIST_TO_AIENT_PSYCHOLOGIST` | `agent.aient.psychologist` | `AIENT_PSYCHOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_PSYCHOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-PSYCHOLOGIST` | AI Enterprise Owner | Active |
| 93 | `ASSIGN_AGENT_AIENT_PSYCHIATRIST_TO_AIENT_PSYCHIATRIST` | `agent.aient.psychiatrist` | `AIENT_PSYCHIATRIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_PSYCHIATRIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-PSYCHIATRIST` | AI Enterprise Owner | Active |
| 94 | `ASSIGN_AGENT_AIENT_TRICHOLOGIST_TO_AIENT_TRICHOLOGIST` | `agent.aient.trichologist` | `AIENT_TRICHOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_TRICHOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-TRICHOLOGIST` | AI Enterprise Owner | Active |
| 95 | `ASSIGN_AGENT_AIENT_TRAUMATOLOGIST_TO_AIENT_TRAUMATOLOGIST` | `agent.aient.traumatologist` | `AIENT_TRAUMATOLOGIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_TRAUMATOLOGIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-TRAUMATOLOGIST` | AI Enterprise Owner | Active |
| 96 | `ASSIGN_AGENT_AIENT_VETERINARIAN_TO_AIENT_VETERINARIAN` | `agent.aient.veterinarian` | `AIENT_VETERINARIAN` | Agent RBAC mapping `ARBAC_AGENT_AIENT_VETERINARIAN` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-VETERINARIAN` | AI Enterprise Owner | Active |
| 97 | `ASSIGN_AGENT_AIENT_CHIEF_DATA_OFFICER_TO_AIENT_CHIEF_DATA_OFFICER` | `agent.aient.chief-data-officer` | `AIENT_CHIEF_DATA_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_DATA_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-DATA-OFFICER` | AI Enterprise Owner | Active |
| 98 | `ASSIGN_AGENT_AIENT_DATA_AI_ARCHITECT_TO_AIENT_DATA_AI_ARCHITECT` | `agent.aient.data-ai-architect` | `AIENT_DATA_AI_ARCHITECT` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DATA_AI_ARCHITECT` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DATA-AI-ARCHITECT` | AI Enterprise Owner | Active |
| 99 | `ASSIGN_AGENT_AIENT_DATA_SCIENTIST_TO_AIENT_DATA_SCIENTIST` | `agent.aient.data-scientist` | `AIENT_DATA_SCIENTIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DATA_SCIENTIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DATA-SCIENTIST` | AI Enterprise Owner | Active |
| 100 | `ASSIGN_AGENT_AIENT_DATA_ANALYST_TO_AIENT_DATA_ANALYST` | `agent.aient.data-analyst` | `AIENT_DATA_ANALYST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DATA_ANALYST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DATA-ANALYST` | AI Enterprise Owner | Active |
| 101 | `ASSIGN_AGENT_AIENT_DATA_ENGINEER_TO_AIENT_DATA_ENGINEER` | `agent.aient.data-engineer` | `AIENT_DATA_ENGINEER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DATA_ENGINEER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DATA-ENGINEER` | AI Enterprise Owner | Active |
| 102 | `ASSIGN_AGENT_AIENT_ML_AI_DEVELOPER_TO_AIENT_ML_AI_DEVELOPER` | `agent.aient.ml-ai-developer` | `AIENT_ML_AI_DEVELOPER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_ML_AI_DEVELOPER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-ML-AI-DEVELOPER` | AI Enterprise Owner | Active |
| 103 | `ASSIGN_AGENT_AIENT_DATAOPS_MLOPS_ENGINEER_TO_AIENT_DATAOPS_MLOPS_ENGINEER` | `agent.aient.dataops-mlops-engineer` | `AIENT_DATAOPS_MLOPS_ENGINEER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DATAOPS_MLOPS_ENGINEER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DATAOPS-MLOPS-ENGINEER` | AI Enterprise Owner | Active |
| 104 | `ASSIGN_AGENT_AIENT_DATA_STEWARD_TO_AIENT_DATA_STEWARD` | `agent.aient.data-steward` | `AIENT_DATA_STEWARD` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DATA_STEWARD` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DATA-STEWARD` | AI Enterprise Owner | Active |
| 105 | `ASSIGN_AGENT_AIENT_CHIEF_INFORMATION_SECURITY_OFFICER_TO_AIENT_CHIEF_INFORMATION_SECURITY_OFFICER` | `agent.aient.chief-information-security-officer` | `AIENT_CHIEF_INFORMATION_SECURITY_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_INFORMATION_SECURITY_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-INFORMATION-SECURITY-OFFICER` | AI Enterprise Owner | Active |
| 106 | `ASSIGN_AGENT_AIENT_SECURITY_ARCHITECT_TO_AIENT_SECURITY_ARCHITECT` | `agent.aient.security-architect` | `AIENT_SECURITY_ARCHITECT` | Agent RBAC mapping `ARBAC_AGENT_AIENT_SECURITY_ARCHITECT` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-SECURITY-ARCHITECT` | AI Enterprise Owner | Active |
| 107 | `ASSIGN_AGENT_AIENT_SOC_ANALYST_TO_AIENT_SOC_ANALYST` | `agent.aient.soc-analyst` | `AIENT_SOC_ANALYST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_SOC_ANALYST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-SOC-ANALYST` | AI Enterprise Owner | Active |
| 108 | `ASSIGN_AGENT_AIENT_CYBER_INTELLIGENCE_ANALYST_TO_AIENT_CYBER_INTELLIGENCE_ANALYST` | `agent.aient.cyber-intelligence-analyst` | `AIENT_CYBER_INTELLIGENCE_ANALYST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CYBER_INTELLIGENCE_ANALYST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CYBER-INTELLIGENCE-ANALYST` | AI Enterprise Owner | Active |
| 109 | `ASSIGN_AGENT_AIENT_IAM_MANAGER_TO_AIENT_IAM_MANAGER` | `agent.aient.iam-manager` | `AIENT_IAM_MANAGER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_IAM_MANAGER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-IAM-MANAGER` | AI Enterprise Owner | Active |
| 110 | `ASSIGN_AGENT_AIENT_DATA_SECURITY_OFFICER_TO_AIENT_DATA_SECURITY_OFFICER` | `agent.aient.data-security-officer` | `AIENT_DATA_SECURITY_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_DATA_SECURITY_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-DATA-SECURITY-OFFICER` | AI Enterprise Owner | Active |
| 111 | `ASSIGN_AGENT_AIENT_GRC_MANAGER_TO_AIENT_GRC_MANAGER` | `agent.aient.grc-manager` | `AIENT_GRC_MANAGER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_GRC_MANAGER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-GRC-MANAGER` | AI Enterprise Owner | Active |
| 112 | `ASSIGN_AGENT_AIENT_CHIEF_HR_OFFICER_TO_AIENT_CHIEF_HR_OFFICER` | `agent.aient.chief-hr-officer` | `AIENT_CHIEF_HR_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_HR_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-HR-OFFICER` | AI Enterprise Owner | Active |
| 113 | `ASSIGN_AGENT_AIENT_RECRUITER_TO_AIENT_RECRUITER` | `agent.aient.recruiter` | `AIENT_RECRUITER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_RECRUITER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-RECRUITER` | AI Enterprise Owner | Active |
| 114 | `ASSIGN_AGENT_AIENT_EMPLOYEE_CAREER_PARTNER_TO_AIENT_EMPLOYEE_CAREER_PARTNER` | `agent.aient.employee-career-partner` | `AIENT_EMPLOYEE_CAREER_PARTNER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_EMPLOYEE_CAREER_PARTNER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-EMPLOYEE-CAREER-PARTNER` | AI Enterprise Owner | Active |
| 115 | `ASSIGN_AGENT_AIENT_HR_OPERATIONALIST_TO_AIENT_HR_OPERATIONALIST` | `agent.aient.hr-operationalist` | `AIENT_HR_OPERATIONALIST` | Agent RBAC mapping `ARBAC_AGENT_AIENT_HR_OPERATIONALIST` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-HR-OPERATIONALIST` | AI Enterprise Owner | Active |
| 116 | `ASSIGN_AGENT_AIENT_CHIEF_LEGAL_OFFICER_TO_AIENT_CHIEF_LEGAL_OFFICER` | `agent.aient.chief-legal-officer` | `AIENT_CHIEF_LEGAL_OFFICER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CHIEF_LEGAL_OFFICER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CHIEF-LEGAL-OFFICER` | AI Enterprise Owner | Active |
| 117 | `ASSIGN_AGENT_AIENT_CONTRACT_LAWYER_TO_AIENT_CONTRACT_LAWYER` | `agent.aient.contract-lawyer` | `AIENT_CONTRACT_LAWYER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CONTRACT_LAWYER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CONTRACT-LAWYER` | AI Enterprise Owner | Active |
| 118 | `ASSIGN_AGENT_AIENT_CLAIMS_LAWYER_TO_AIENT_CLAIMS_LAWYER` | `agent.aient.claims-lawyer` | `AIENT_CLAIMS_LAWYER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_CLAIMS_LAWYER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-CLAIMS-LAWYER` | AI Enterprise Owner | Active |
| 119 | `ASSIGN_AGENT_AIENT_REGULATORY_LAWYER_TO_AIENT_REGULATORY_LAWYER` | `agent.aient.regulatory-lawyer` | `AIENT_REGULATORY_LAWYER` | Agent RBAC mapping `ARBAC_AGENT_AIENT_REGULATORY_LAWYER` | 2026-08-04 | — | `IAM-REQ-AGENT-AIENT-REGULATORY-LAWYER` | AI Enterprise Owner | Active |

**Using the table.** The responsible administrator materializes an active row in the specified mechanism and retains the request reference. Revocation changes the assignment to `Revoked`, removes group membership, certificate admission, runtime policy or Agent RBAC mapping.

### LDAP-to-Keycloak Integration Profile

The profile defines one governed User Federation and Group LDAP Mapper configuration: realm, protected connection, user and group branches, LDAP class, membership attributes, synchronization modes.

**Naming convention.** The provider code uses kebab-case `<domain>-ldap`; realm and DN values preserve the notation of the target technologies.

| # | Provider Code | Realm | Connection URL | Users DN | Groups DN | Group Class | Name Attribute | Membership Attribute | Membership Type | Mapper Mode | Import Users | Edit Mode |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `platform-ldap` | `platform` | `ldaps://openldap:636` | `ou=users,dc=platform,dc=local` | `ou=role-groups,dc=platform,dc=local` | `groupOfNames` | `cn` | `member` | `DN` | `LDAP_ONLY` | On | `READ_ONLY` |

**Using the table.** DevOps Engineer configures the LDAP provider and Group LDAP Mapper from the profile, then validates the TLS chain, user synchronization, groups, membership. LDAP remains the authoritative source of user assignments.

### Keycloak Role Catalog

Realm roles represent baseline user functions in the realm. Client roles express user access to a specific published application or service. Certificate and Agent RBAC tables govern the technical identities of external applications and agents.

#### User Realm Roles

**Naming convention.** A realm-role code uses `KC_R_<ARCHITECTURAL_ROLE>`; the Keycloak role name uses kebab-case.

| # | Keycloak Role Code | Realm | Role Scope | Client ID | Role Name | Purpose | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `KC_R_DEVOPS_ENGINEER` | `platform` | Realm | — | `devops-engineer` | Base DevOps Engineer user role in the platform realm. | Active |
| 2 | `KC_R_DATA_ENGINEER` | `platform` | Realm | — | `data-engineer` | Base Data Engineer user role in the platform realm. | Active |
| 3 | `KC_R_DATA_ANALYST` | `platform` | Realm | — | `data-analyst` | Base Data Analyst user role in the platform realm. | Active |
| 4 | `KC_R_DATA_SCIENTIST` | `platform` | Realm | — | `data-scientist` | Base Data Scientist user role in the platform realm. | Active |
| 5 | `KC_R_MLOPS_ENGINEER` | `platform` | Realm | — | `mlops-engineer` | Base MLOps Engineer user role in the platform realm. | Active |
| 6 | `KC_R_AI_ENGINEER` | `platform` | Realm | — | `ai-engineer` | Base AI Engineer user role in the platform realm. | Active |
| 7 | `KC_R_DATA_STEWARD` | `platform` | Realm | — | `data-steward` | Base Data Steward user role in the platform realm. | Active |
| 8 | `KC_R_BUSINESS_USER` | `platform` | Realm | — | `business-user` | Base Business User user role in the platform realm. | Active |
| 9 | `KC_R_AI_ENTERPRISE_OWNER` | `platform` | Realm | — | `ai-enterprise-owner` | Base AI Enterprise Owner user role in the platform realm. | Active |
| 10 | `KC_R_AI_EVOLUTION_OWNER` | `platform` | Realm | — | `ai-evolution-owner` | Base AI Evolution Owner user role in the platform realm. | Active |
| 11 | `KC_R_PATIENT` | `platform` | Realm | — | `patient` | Base Patient user role in the platform realm. | Active |
| 12 | `KC_R_DOCTOR` | `platform` | Realm | — | `doctor` | Base Doctor user role in the platform realm. | Active |
| 13 | `KC_R_PARTNER` | `platform` | Realm | — | `partner` | Base Partner user role in the platform realm. | Active |
| 14 | `KC_R_CORPORATE_CLIENT` | `platform` | Realm | — | `corporate-client` | Base Corporate Client user role in the platform realm. | Active |
| 15 | `KC_R_MARKETER` | `platform` | Realm | — | `marketer` | Base Marketer user role in the platform realm. | Active |
| 16 | `KC_R_CALL_CENTER_OPERATOR` | `platform` | Realm | — | `call-center-operator` | Base Call Center Operator user role in the platform realm. | Active |
| 17 | `KC_R_OTHER_USER` | `platform` | Realm | — | `other-user` | Base Other User user role in the platform realm. | Active |

**Using the table.** DevOps Engineer creates realm roles and assigns them only to Keycloak groups mapped from LDAP.

#### User-Access Client Roles

**Naming convention.** A client-role code uses `KC_<CLIENT_OR_DOMAIN>_<FUNCTION>`; `Client ID` and the role name preserve Keycloak notation.

| # | Keycloak Role Code | Realm | Role Scope | Client ID | Role Name | Purpose | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `KC_GW_PLATFORM_ADMIN` | `platform` | Client | `platform-gateway` | `platform-admin` | Platform administration routes. | Active |
| 2 | `KC_GW_DE_ENGINEERING` | `platform` | Client | `platform-gateway` | `data-engineering` | Data-pipeline development and operations routes. | Active |
| 3 | `KC_GW_ANALYTICS` | `platform` | Client | `platform-gateway` | `analytics-access` | Analytical API and tool routes. | Active |
| 4 | `KC_GW_GOVERNANCE` | `platform` | Client | `platform-gateway` | `governance-access` | Metadata and data-policy routes. | Active |
| 5 | `KC_GW_ML_ENGINEERING` | `platform` | Client | `platform-gateway` | `ml-engineering` | ML Factory and computational-service routes. | Active |
| 6 | `KC_GW_AI_ENGINEERING` | `platform` | Client | `platform-gateway` | `ai-engineering` | AI Factory and AI-development routes. | Active |
| 7 | `KC_GW_AI_ENTERPRISE_OWNER` | `platform` | Client | `platform-gateway` | `ai-enterprise-owner` | AI Enterprise management. | Active |
| 8 | `KC_GW_AI_EVOLUTION_OWNER` | `platform` | Client | `platform-gateway` | `ai-evolution-owner` | AI Evolution Agent management. | Active |
| 9 | `KC_GW_EXTERNAL_USER` | `platform` | Client | `platform-gateway` | `external-user` | Business-application routes for external users. | Active |
| 10 | `KC_GW_ML_CONSUMER` | `platform` | Client | `platform-gateway` | `ml-consumer` | Invocation of published computational services. | Active |
| 11 | `KC_GITLAB_MAINTAINER` | `platform` | Client | `gitlab` | `maintainer` | Repository, CI/CD, artifact maintenance. | Active |
| 12 | `KC_GITLAB_DEVELOPER` | `platform` | Client | `gitlab` | `developer` | Development in permitted repositories. | Active |
| 13 | `KC_ORCHESTRATOR_OPERATOR` | `platform` | Client | `orchestrator` | `operator` | Management of permitted orchestration runs. | Active |
| 14 | `KC_DE_RUNTIME_DEVELOPER` | `platform` | Client | `de-runtime` | `developer` | Work in the data-pipeline development environment. | Active |
| 15 | `KC_USER_ETL_DEVELOPER` | `platform` | Client | `user-etl` | `developer` | Configuration of permitted sandbox loads. | Active |
| 16 | `KC_ANALYTICAL_TOOLS_USER` | `platform` | Client | `analytical-tools` | `user` | Use of published analytical tools. | Active |
| 17 | `KC_DATA_DELIVERY_CONSUMER` | `platform` | Client | `data-delivery` | `consumer` | Reading permitted data products through the delivery layer. | Active |
| 18 | `KC_ML_FACTORY_ENGINEER` | `platform` | Client | `ml-factory` | `engineer` | Model development and delivery. | Active |
| 19 | `KC_AI_FACTORY_ENGINEER` | `platform` | Client | `ai-factory` | `engineer` | AI-product development and delivery. | Active |
| 20 | `KC_DATAHUB_STEWARD` | `platform` | Client | `datahub` | `steward` | Modification of governed metadata. | Active |
| 21 | `KC_RANGER_POLICY_ADMIN` | `platform` | Client | `ranger` | `policy-admin` | Management of data-access policies. | Active |
| 22 | `KC_AI_ENTERPRISE_ADMIN` | `platform` | Client | `ai-enterprise` | `administrator` | Management of AI Enterprise goals, agents, execution. | Active |
| 23 | `KC_AI_EVOLUTION_ADMIN` | `platform` | Client | `ai-evolution` | `administrator` | Management of evolution policies and outcomes. | Active |
| 24 | `KC_COMPUTATION_INVOKE` | `platform` | Client | `computational-services` | `invoke` | Invocation of permitted computational services. | Active |

**Using the table.** The client owner approves the minimum operation set. DevOps Engineer creates the client roles and restricts their publication through role scope mappings.

### LDAP Group to Keycloak Role Mapping

The table associates a user LDAP group with Keycloak realm roles and client roles. Each row defines one deterministic mapping.

**Naming convention.** The first reference uses `RG_<ROLE>_<SCOPE>`; the second uses `KC_R_<ROLE>` or `KC_<CLIENT>_<FUNCTION>`.

| # | Role Group Code | Keycloak Role Code |
| --- | --- | --- |
| 1 | `RG_DEVOPS_ENGINEER_PROD` | `KC_R_DEVOPS_ENGINEER` |
| 2 | `RG_DEVOPS_ENGINEER_PROD` | `KC_GW_PLATFORM_ADMIN` |
| 3 | `RG_DEVOPS_ENGINEER_PROD` | `KC_GITLAB_MAINTAINER` |
| 4 | `RG_DEVOPS_ENGINEER_PROD` | `KC_ORCHESTRATOR_OPERATOR` |
| 5 | `RG_DATA_ENGINEER_LAB` | `KC_R_DATA_ENGINEER` |
| 6 | `RG_DATA_ENGINEER_LAB` | `KC_GW_DE_ENGINEERING` |
| 7 | `RG_DATA_ENGINEER_LAB` | `KC_GITLAB_DEVELOPER` |
| 8 | `RG_DATA_ENGINEER_LAB` | `KC_DE_RUNTIME_DEVELOPER` |
| 9 | `RG_DATA_ENGINEER_LAB` | `KC_USER_ETL_DEVELOPER` |
| 10 | `RG_DATA_ANALYST_ANALYTICS` | `KC_R_DATA_ANALYST` |
| 11 | `RG_DATA_ANALYST_ANALYTICS` | `KC_GW_ANALYTICS` |
| 12 | `RG_DATA_ANALYST_ANALYTICS` | `KC_ANALYTICAL_TOOLS_USER` |
| 13 | `RG_DATA_ANALYST_ANALYTICS` | `KC_DATA_DELIVERY_CONSUMER` |
| 14 | `RG_DATA_SCIENTIST_LAB` | `KC_R_DATA_SCIENTIST` |
| 15 | `RG_DATA_SCIENTIST_LAB` | `KC_GW_ANALYTICS` |
| 16 | `RG_DATA_SCIENTIST_LAB` | `KC_ANALYTICAL_TOOLS_USER` |
| 17 | `RG_DATA_SCIENTIST_LAB` | `KC_ML_FACTORY_ENGINEER` |
| 18 | `RG_MLOPS_ENGINEER_PROD` | `KC_R_MLOPS_ENGINEER` |
| 19 | `RG_MLOPS_ENGINEER_PROD` | `KC_GW_ML_ENGINEERING` |
| 20 | `RG_MLOPS_ENGINEER_PROD` | `KC_ML_FACTORY_ENGINEER` |
| 21 | `RG_MLOPS_ENGINEER_PROD` | `KC_GITLAB_MAINTAINER` |
| 22 | `RG_MLOPS_ENGINEER_PROD` | `KC_COMPUTATION_INVOKE` |
| 23 | `RG_AI_ENGINEER_LAB` | `KC_R_AI_ENGINEER` |
| 24 | `RG_AI_ENGINEER_LAB` | `KC_GW_AI_ENGINEERING` |
| 25 | `RG_AI_ENGINEER_LAB` | `KC_AI_FACTORY_ENGINEER` |
| 26 | `RG_AI_ENGINEER_LAB` | `KC_GITLAB_DEVELOPER` |
| 27 | `RG_DATA_STEWARD_GOV` | `KC_R_DATA_STEWARD` |
| 28 | `RG_DATA_STEWARD_GOV` | `KC_GW_GOVERNANCE` |
| 29 | `RG_DATA_STEWARD_GOV` | `KC_DATAHUB_STEWARD` |
| 30 | `RG_DATA_STEWARD_GOV` | `KC_RANGER_POLICY_ADMIN` |
| 31 | `RG_BUSINESS_USER_ANALYTICS` | `KC_R_BUSINESS_USER` |
| 32 | `RG_BUSINESS_USER_ANALYTICS` | `KC_GW_ANALYTICS` |
| 33 | `RG_BUSINESS_USER_ANALYTICS` | `KC_ANALYTICAL_TOOLS_USER` |
| 34 | `RG_BUSINESS_USER_ANALYTICS` | `KC_DATA_DELIVERY_CONSUMER` |
| 35 | `RG_AI_ENTERPRISE_OWNER_PROD` | `KC_R_AI_ENTERPRISE_OWNER` |
| 36 | `RG_AI_ENTERPRISE_OWNER_PROD` | `KC_GW_AI_ENTERPRISE_OWNER` |
| 37 | `RG_AI_ENTERPRISE_OWNER_PROD` | `KC_AI_ENTERPRISE_ADMIN` |
| 38 | `RG_AI_EVOLUTION_OWNER_PROD` | `KC_R_AI_EVOLUTION_OWNER` |
| 39 | `RG_AI_EVOLUTION_OWNER_PROD` | `KC_GW_AI_EVOLUTION_OWNER` |
| 40 | `RG_AI_EVOLUTION_OWNER_PROD` | `KC_AI_EVOLUTION_ADMIN` |
| 41 | `RG_PATIENT_SERVICES` | `KC_R_PATIENT` |
| 42 | `RG_PATIENT_SERVICES` | `KC_GW_EXTERNAL_USER` |
| 43 | `RG_DOCTOR_SERVICES` | `KC_R_DOCTOR` |
| 44 | `RG_DOCTOR_SERVICES` | `KC_GW_EXTERNAL_USER` |
| 45 | `RG_PARTNER_SERVICES` | `KC_R_PARTNER` |
| 46 | `RG_PARTNER_SERVICES` | `KC_GW_EXTERNAL_USER` |
| 47 | `RG_CORPORATE_CLIENT_SERVICES` | `KC_R_CORPORATE_CLIENT` |
| 48 | `RG_CORPORATE_CLIENT_SERVICES` | `KC_GW_EXTERNAL_USER` |
| 49 | `RG_MARKETER_CRM` | `KC_R_MARKETER` |
| 50 | `RG_MARKETER_CRM` | `KC_GW_EXTERNAL_USER` |
| 51 | `RG_CALL_CENTER_OPERATOR_CRM` | `KC_R_CALL_CENTER_OPERATOR` |
| 52 | `RG_CALL_CENTER_OPERATOR_CRM` | `KC_GW_EXTERNAL_USER` |
| 53 | `RG_OTHER_USER_ML` | `KC_R_OTHER_USER` |
| 54 | `RG_OTHER_USER_ML` | `KC_GW_ML_CONSUMER` |
| 55 | `RG_OTHER_USER_ML` | `KC_COMPUTATION_INVOKE` |

**Using the table.** DevOps Engineer assigns roles to the Keycloak group after it has been mapped from LDAP. A user inherits mappings from every LDAP group membership; the standard process manages user permissions through groups.

### Publishing User Roles in Tokens

The table defines the role recipient, claim, mandatory audience. Only user roles are published in tokens. `Full Scope Allowed` is disabled; role scope mappings limit the roles exposed to each client.

**Naming convention.** `Client ID` uses the registered client name; the role code refers to the Keycloak catalog; the claim path follows the Keycloak OIDC token structure.

| # | Client ID | Keycloak Role Code | Token Claim | Audience | Enabled |
| --- | --- | --- | --- | --- | --- |
| 1 | `platform-gateway` | `KC_R_DEVOPS_ENGINEER` | `realm_access.roles` | `platform-gateway` | Yes |
| 2 | `platform-gateway` | `KC_R_DATA_ENGINEER` | `realm_access.roles` | `platform-gateway` | Yes |
| 3 | `platform-gateway` | `KC_R_DATA_ANALYST` | `realm_access.roles` | `platform-gateway` | Yes |
| 4 | `platform-gateway` | `KC_R_DATA_SCIENTIST` | `realm_access.roles` | `platform-gateway` | Yes |
| 5 | `platform-gateway` | `KC_R_MLOPS_ENGINEER` | `realm_access.roles` | `platform-gateway` | Yes |
| 6 | `platform-gateway` | `KC_R_AI_ENGINEER` | `realm_access.roles` | `platform-gateway` | Yes |
| 7 | `platform-gateway` | `KC_R_DATA_STEWARD` | `realm_access.roles` | `platform-gateway` | Yes |
| 8 | `platform-gateway` | `KC_R_BUSINESS_USER` | `realm_access.roles` | `platform-gateway` | Yes |
| 9 | `platform-gateway` | `KC_R_AI_ENTERPRISE_OWNER` | `realm_access.roles` | `platform-gateway` | Yes |
| 10 | `platform-gateway` | `KC_R_AI_EVOLUTION_OWNER` | `realm_access.roles` | `platform-gateway` | Yes |
| 11 | `platform-gateway` | `KC_R_PATIENT` | `realm_access.roles` | `platform-gateway` | Yes |
| 12 | `platform-gateway` | `KC_R_DOCTOR` | `realm_access.roles` | `platform-gateway` | Yes |
| 13 | `platform-gateway` | `KC_R_PARTNER` | `realm_access.roles` | `platform-gateway` | Yes |
| 14 | `platform-gateway` | `KC_R_CORPORATE_CLIENT` | `realm_access.roles` | `platform-gateway` | Yes |
| 15 | `platform-gateway` | `KC_R_MARKETER` | `realm_access.roles` | `platform-gateway` | Yes |
| 16 | `platform-gateway` | `KC_R_CALL_CENTER_OPERATOR` | `realm_access.roles` | `platform-gateway` | Yes |
| 17 | `platform-gateway` | `KC_R_OTHER_USER` | `realm_access.roles` | `platform-gateway` | Yes |
| 18 | `platform-gateway` | `KC_GW_PLATFORM_ADMIN` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 19 | `platform-gateway` | `KC_GW_DE_ENGINEERING` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 20 | `platform-gateway` | `KC_GW_ANALYTICS` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 21 | `platform-gateway` | `KC_GW_GOVERNANCE` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 22 | `platform-gateway` | `KC_GW_ML_ENGINEERING` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 23 | `platform-gateway` | `KC_GW_AI_ENGINEERING` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 24 | `platform-gateway` | `KC_GW_AI_ENTERPRISE_OWNER` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 25 | `platform-gateway` | `KC_GW_AI_EVOLUTION_OWNER` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 26 | `platform-gateway` | `KC_GW_EXTERNAL_USER` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 27 | `platform-gateway` | `KC_GW_ML_CONSUMER` | `resource_access.platform-gateway.roles` | `platform-gateway` | Yes |
| 28 | `gitlab` | `KC_GITLAB_MAINTAINER` | `resource_access.gitlab.roles` | `gitlab` | Yes |
| 29 | `gitlab` | `KC_GITLAB_DEVELOPER` | `resource_access.gitlab.roles` | `gitlab` | Yes |
| 30 | `orchestrator` | `KC_ORCHESTRATOR_OPERATOR` | `resource_access.orchestrator.roles` | `orchestrator` | Yes |
| 31 | `de-runtime` | `KC_DE_RUNTIME_DEVELOPER` | `resource_access.de-runtime.roles` | `de-runtime` | Yes |
| 32 | `user-etl` | `KC_USER_ETL_DEVELOPER` | `resource_access.user-etl.roles` | `user-etl` | Yes |
| 33 | `analytical-tools` | `KC_ANALYTICAL_TOOLS_USER` | `resource_access.analytical-tools.roles` | `analytical-tools` | Yes |
| 34 | `data-delivery` | `KC_DATA_DELIVERY_CONSUMER` | `resource_access.data-delivery.roles` | `data-delivery` | Yes |
| 35 | `ml-factory` | `KC_ML_FACTORY_ENGINEER` | `resource_access.ml-factory.roles` | `ml-factory` | Yes |
| 36 | `ai-factory` | `KC_AI_FACTORY_ENGINEER` | `resource_access.ai-factory.roles` | `ai-factory` | Yes |
| 37 | `datahub` | `KC_DATAHUB_STEWARD` | `resource_access.datahub.roles` | `datahub` | Yes |
| 38 | `ranger` | `KC_RANGER_POLICY_ADMIN` | `resource_access.ranger.roles` | `ranger` | Yes |
| 39 | `ai-enterprise` | `KC_AI_ENTERPRISE_ADMIN` | `resource_access.ai-enterprise.roles` | `ai-enterprise` | Yes |
| 40 | `ai-evolution` | `KC_AI_EVOLUTION_ADMIN` | `resource_access.ai-evolution.roles` | `ai-evolution` | Yes |
| 41 | `computational-services` | `KC_COMPUTATION_INVOKE` | `resource_access.computational-services.roles` | `computational-services` | Yes |

**Using the table.** DevOps Engineer configures client scopes, role scope mappings, protocol mappers, `aud`. The Gateway accepts a role only from a verified token with the expected audience.

### Published Resource Catalog

The catalog records every system and component called by the Gateway according to the diagram relationships. Its attributes define a stable resource code, route target, published interface, fine-grained authorization boundary.

**Naming convention.** A resource code uses `RES_<TARGET_OR_CAPABILITY>` and remains independent of a network address or environment.

| # | Resource Code | Target System or Component | Published Interface | Fine-Grained Authorization Boundary |
| --- | --- | --- | --- | --- |
| 1 | `RES_PLATFORM_METRICS` | Enterprise Data, ML and AI Platform metrics endpoints | Prometheus scrape / HTTPS | Technical endpoints and permitted metrics. |
| 2 | `RES_RANGER` | Apache Ranger | UI, REST API / HTTPS | Policy repositories, services, security zones, administrative operations. |
| 3 | `RES_AI_ENTERPRISE` | AI Enterprise | HTTPS, WSS | Company, goals, projects, tasks, budgets, agents, approvals, management operations. |
| 4 | `RES_AI_EVOLUTION_AGENT` | AI Evolution Agent | HTTPS, WSS, SSH, mTLS | Analysis commands, change proposals, approvals, evolution results. |
| 5 | `RES_DEVOPS_AGENT` | DevOps AI Agent | HTTPS, WSS, SSH, mTLS | Owner sessions, tasks, commands, artifacts. |
| 6 | `RES_DATA_ENGINEERING_AGENT` | Data Engineering AI Agent | HTTPS, WSS, SSH, mTLS | Owner sessions, tasks, commands, artifacts. |
| 7 | `RES_DATA_ANALYST_AGENT` | Data Analyst AI Agent | HTTPS, WSS, SSH, mTLS | Owner sessions, tasks, analytical results. |
| 8 | `RES_DATA_SCIENCE_AGENT` | Data Science AI Agent | HTTPS, WSS, SSH, mTLS | Owner sessions, experiments, artifacts. |
| 9 | `RES_MLOPS_AGENT` | MLOps AI Agent | HTTPS, WSS, SSH, mTLS | Owner sessions, delivery tasks, operational artifacts. |
| 10 | `RES_AI_ENGINEERING_AGENT` | AI Engineering AI Agent | HTTPS, WSS, SSH, mTLS | Owner sessions, tasks, AI artifacts. |
| 11 | `RES_DATA_GOVERNANCE_AGENT` | Data Governance AI Agent | HTTPS, WSS, SSH, mTLS | Owner sessions, tasks, data-governance results. |
| 12 | `RES_BUSINESS_ANALYSIS_AGENT` | Business Analysis & Decision AI Agent | HTTPS, WSS, SSH, mTLS | Owner sessions, tasks, analytical materials, decisions. |
| 13 | `RES_PATIENT_ASSISTANT` | Patient AI Assistant | HTTPS, WSS, mTLS | User session, permitted application scenarios, medical context. |
| 14 | `RES_DOCTOR_ASSISTANT` | Doctor AI Assistant | HTTPS, WSS, mTLS | Doctor session, application scenario, permitted clinical context. |
| 15 | `RES_PARTNER_ASSISTANT` | Partner AI Assistant | HTTPS, WSS, mTLS | Partner session, organization, permitted operations. |
| 16 | `RES_CORPORATE_ASSISTANT` | Corporate Client AI Assistant | HTTPS, WSS, mTLS | Corporate organization, program, permitted metrics. |
| 17 | `RES_MARKETER_ASSISTANT` | Marketer AI Assistant | HTTPS, WSS, mTLS | Campaign, audience, permitted marketing data. |
| 18 | `RES_CALL_CENTER_ASSISTANT` | Call Center Operator AI Assistant | HTTPS, WSS, mTLS | Shift, request, customer, permitted operator actions. |
| 19 | `RES_INFERENCE_REST` | Inference REST Proxy | REST API / HTTPS | Model or computational service, operation, invocation quota. |
| 20 | `RES_INFERENCE_TOPICS` | Inference Topics | Kafka protocol / TLS | Request, response, error, dead-letter topics, permitted operations. |
| 21 | `RES_ANALYTICAL_DATA_MARTS_API` | Analytical Data Marts API | Trino Client Protocol / HTTPS | Catalog, schema, table, row, column. |
| 22 | `RES_HOT_MARTS_API` | Hot Marts API | ClickHouse HTTP / HTTPS | Database, table, view, row, column. |
| 23 | `RES_SEARCH_RAG_API` | Search & RAG API | OpenSearch API / HTTPS | Index, document, field, search profile, RAG context. |
| 24 | `RES_GRAPH_MARTS_API` | Graph Marts API | Bolt / TLS | Graph database, label, relationship type, property, procedure. |
| 25 | `RES_SECURE_FILE_STORE_API` | Secure File Store API | S3 API / HTTPS | Bucket, prefix, object, version, operation. |
| 26 | `RES_STREAMING_DELIVERY_TOPICS` | Streaming Delivery Topics | Kafka protocol / TLS | Topic, consumer group, publish and consume operations. |
| 27 | `RES_IN_MEMORY_STORE_API` | In-Memory Store API | RESP/TLS | Key namespace, command, data lifetime. |
| 28 | `RES_BUSINESS_INTELLIGENCE` | Business Intelligence | HTTPS, Superset REST API / HTTPS | Workspace, dashboard, dataset, chart, SQL Lab, operation. |
| 29 | `RES_SQL_WEB_CLIENT` | SQL Web Client | HTTPS, GraphQL API / HTTPS | Connection, source, catalog, schema, permitted operations. |
| 30 | `RES_JUPYTER_NOTEBOOKS` | Jupyter Notebooks | HTTPS, JupyterHub REST API / HTTPS, WSS | User server, image, resource profile, notebook workspace. |
| 31 | `RES_SEARCH_RAG_WEB` | Search & RAG Web Client | HTTPS, OpenSearch Dashboards REST API / HTTPS | Tenant, dashboard, index pattern, saved object. |
| 32 | `RES_GRAPH_WEB` | Graph Web Client | HTTPS, Bolt/TLS, WSS | Graph database, Cypher query, permitted procedures. |
| 33 | `RES_OBJECT_STORAGE_WEB` | Object Storage Web Client | HTTPS, OpenMaxIO REST API / HTTPS | Bucket, prefix, object, operation. |
| 34 | `RES_ML_FACTORY` | ML Factory | HTTPS, REST API / HTTPS | Project, experiment, task, model, queue, artifact. |
| 35 | `RES_AI_FACTORY` | AI Factory | HTTPS, WSS, MCP Streamable HTTP/SSE | Project, workflow, agent, MCP artifact, delivery operation. |
| 36 | `RES_GITLAB` | Gitlab | HTTPS, Git HTTPS/SSH, OCI HTTPS | Group, project, branch, merge request, pipeline, package, image. |
| 37 | `RES_DE_RUNTIME` | DE Runtime | HTTPS, GraphQL API / HTTPS, REST API / HTTPS | Code Location, asset, job, run, development environment. |
| 38 | `RES_USER_ETL` | User ETL | HTTPS, REST API / HTTPS | Process Group, processor, connection, permitted source and destination. |
| 39 | `RES_DATAHUB_GMS` | Generalized Metadata Service (GMS) | GraphQL API / HTTPS, REST API / HTTPS | Domain, data product, dataset, aspect, ownership, update operation. |
| 40 | `RES_DATAHUB_FRONTEND` | DataHub Frontend | HTTPS | Permitted UI areas and metadata-management operations. |
| 41 | `RES_ORCHESTRATOR` | Orchestrator | HTTPS, GraphQL API / HTTPS | Asset, job, schedule, sensor, run, backfill, management operation. |
| 42 | `RES_IDP_JWKS` | Identity Provider | JWKS / HTTPS | Public key set for the `platform` realm. |

**Using the table.** The access architect associates the resource code with a Gateway listener and route; the target-component owner implements the stated fine-grained authorization boundary.

### User and External-Application Permission Matrix

The matrix defines route permissions for human roles and external-application roles. AI agents use the separate Agent RBAC table and access capabilities through MCP Server.

**Naming convention.** `Role Code` refers to the architectural role catalog; `Permitted Resources` contains one or more `RES_*` codes.

| # | Role Code | Permitted Resources | Operations | Condition |
| --- | --- | --- | --- | --- |
| 1 | `DEVOPS_ENGINEER` | `RES_PLATFORM_METRICS`, `RES_RANGER`, `RES_GITLAB`, `RES_ORCHESTRATOR` | View, configure, run, diagnose, administer. | Production group; critical changes require approval. |
| 2 | `DATA_ENGINEER` | `RES_GITLAB`, `RES_DE_RUNTIME`, `RES_USER_ETL`, `RES_ORCHESTRATOR`, `RES_SQL_WEB_CLIENT`, `RES_DATA_ENGINEERING_AGENT` | Develop, test, run permitted loads and queries. | Assigned projects, sources, sandboxes, pipelines only. |
| 3 | `DATA_ANALYST` | `RES_BUSINESS_INTELLIGENCE`, `RES_SQL_WEB_CLIENT`, `RES_JUPYTER_NOTEBOOKS`, `RES_SEARCH_RAG_WEB`, `RES_GRAPH_WEB`, `RES_DATA_ANALYST_AGENT` | Read, analyze, create personal analytical objects. | Data policies and the user's workspace. |
| 4 | `DATA_SCIENTIST` | `RES_JUPYTER_NOTEBOOKS`, `RES_SQL_WEB_CLIENT`, `RES_SEARCH_RAG_WEB`, `RES_GRAPH_WEB`, `RES_OBJECT_STORAGE_WEB`, `RES_ML_FACTORY`, `RES_DATA_SCIENCE_AGENT` | Research, experiment, read permitted data. | Laboratory environment and assigned projects. |
| 5 | `MLOPS_ENGINEER` | `RES_ML_FACTORY`, `RES_GITLAB`, `RES_INFERENCE_REST`, `RES_INFERENCE_TOPICS`, `RES_MLOPS_AGENT` | Deliver, operate, test-invoke, monitor models. | Assigned projects and environments; production deployment requires approval. |
| 6 | `AI_ENGINEER` | `RES_AI_FACTORY`, `RES_GITLAB`, `RES_INFERENCE_REST`, `RES_INFERENCE_TOPICS`, `RES_AI_ENGINEERING_AGENT` | Develop, test, deliver AI artifacts. | Assigned projects; production publication requires approval. |
| 7 | `DATA_STEWARD` | `RES_DATAHUB_GMS`, `RES_DATAHUB_FRONTEND`, `RES_RANGER`, `RES_DATA_GOVERNANCE_AGENT` | Read and modify governed metadata and policies. | Assigned domains; policy changes require approval. |
| 8 | `BUSINESS_USER` | `RES_BUSINESS_INTELLIGENCE`, `RES_SEARCH_RAG_WEB`, `RES_GRAPH_WEB`, `RES_BUSINESS_ANALYSIS_AGENT` | Read, filter, analyze, work with personal views. | Published data products and the permitted business domain only. |
| 9 | `AI_ENTERPRISE_OWNER` | `RES_AI_ENTERPRISE` | Manage goals, organization, budgets, approvals, execution. | Owner of the corresponding AI Enterprise company. |
| 10 | `AI_EVOLUTION_OWNER` | `RES_AI_EVOLUTION_AGENT` | Start analysis, inspect evidence, approve changes. | Owner of the corresponding evolution area. |
| 11 | `PATIENT` | `RES_PATIENT_ASSISTANT` | Converse and perform permitted user operations. | Own profile and granted consents. |
| 12 | `DOCTOR` | `RES_DOCTOR_ASSISTANT` | Converse and perform permitted clinical operations. | Assigned patient, episode, service purpose. |
| 13 | `PARTNER` | `RES_PARTNER_ASSISTANT` | Converse and perform partner-service operations. | Own organization and contractual scope. |
| 14 | `CORPORATE_CLIENT` | `RES_CORPORATE_ASSISTANT` | Converse, retrieve reports, perform corporate-program operations. | Own organization and contractual program. |
| 15 | `MARKETER` | `RES_MARKETER_ASSISTANT` | Converse and perform marketing analysis. | Assigned audiences and campaigns. |
| 16 | `CALL_CENTER_OPERATOR` | `RES_CALL_CENTER_ASSISTANT` | Converse and process a customer request. | Active shift and assigned contact. |
| 17 | `OTHER_USER` | `RES_INFERENCE_REST` | Invoke a permitted computational service. | Contracted client, model, quota. |
| 18 | `APP_PATIENT_APPLICATION` | `RES_ANALYTICAL_DATA_MARTS_API`, `RES_HOT_MARTS_API`, `RES_SEARCH_RAG_API`, `RES_SECURE_FILE_STORE_API`, `RES_IN_MEMORY_STORE_API`, `RES_PATIENT_ASSISTANT` | Read permitted data and invoke the assistant. | mTLS; patient context and consent. |
| 19 | `APP_APPOINTMENT_BOOKING` | `RES_ANALYTICAL_DATA_MARTS_API`, `RES_SEARCH_RAG_API`, `RES_IN_MEMORY_STORE_API`, `RES_PATIENT_ASSISTANT` | Read profiles and recommendations, invoke the assistant. | mTLS; user context and booking operation. |
| 20 | `APP_MEDICAL_MARKETPLACE` | `RES_ANALYTICAL_DATA_MARTS_API`, `RES_SEARCH_RAG_API`, `RES_SECURE_FILE_STORE_API`, `RES_IN_MEMORY_STORE_API`, `RES_PATIENT_ASSISTANT`, `RES_PARTNER_ASSISTANT` | Read data, search, work with objects, invoke assistants. | mTLS; patient or partner context. |
| 21 | `APP_TELEMEDICINE` | `RES_ANALYTICAL_DATA_MARTS_API`, `RES_SEARCH_RAG_API`, `RES_SECURE_FILE_STORE_API`, `RES_PATIENT_ASSISTANT`, `RES_DOCTOR_ASSISTANT` | Read profiles and documents, search, invoke assistants. | mTLS; active consultation and user context. |
| 22 | `APP_MEDICAL_DOCUMENTATION` | `RES_ANALYTICAL_DATA_MARTS_API`, `RES_SEARCH_RAG_API`, `RES_SECURE_FILE_STORE_API`, `RES_PATIENT_ASSISTANT`, `RES_DOCTOR_ASSISTANT` | Read documents and processing results, invoke assistants. | mTLS; document, user, medical basis for access. |
| 23 | `APP_SMART_HEALTH` | `RES_HOT_MARTS_API`, `RES_SEARCH_RAG_API`, `RES_STREAMING_DELIVERY_TOPICS`, `RES_IN_MEMORY_STORE_API`, `RES_PATIENT_ASSISTANT` | Retrieve indicators, forecasts, events, invoke the assistant. | mTLS; registered device and patient consent. |
| 24 | `APP_CORPORATE_WORKSPACE` | `RES_ANALYTICAL_DATA_MARTS_API`, `RES_HOT_MARTS_API`, `RES_CORPORATE_ASSISTANT` | Read reports, invoke the assistant. | mTLS; organization and contractual program. |
| 25 | `APP_PARTNER_WORKSPACE` | `RES_ANALYTICAL_DATA_MARTS_API`, `RES_SEARCH_RAG_API`, `RES_SECURE_FILE_STORE_API`, `RES_PARTNER_ASSISTANT`, `RES_DOCTOR_ASSISTANT` | Read profiles, documents, recommendations, invoke assistants. | mTLS; partner organization and user role. |
| 26 | `APP_CALL_CENTER_CRM` | `RES_HOT_MARTS_API`, `RES_SEARCH_RAG_API`, `RES_STREAMING_DELIVERY_TOPICS`, `RES_IN_MEMORY_STORE_API`, `RES_MARKETER_ASSISTANT`, `RES_CALL_CENTER_ASSISTANT` | Read profiles and events, search, invoke assistants. | mTLS; active shift, campaign or request. |
| 27 | `APP_ML_CUSTOMER` | `RES_INFERENCE_REST`, `RES_INFERENCE_TOPICS` | Publish a computation request and receive a result. | mTLS; model, topic, consumer group, client quota. |

**Using the table.** DevOps Engineer converts each row into a Gateway route policy; the resource owner converts it into native resource permissions. An external application requires an active mTLS profile. A user operation also requires a valid user role and business context.

### Agent RBAC Mappings

The Agent RBAC database stores mappings only for AI agents. A row associates an Agent ID with an architectural role and capability profile, then defines operating mode, functional scope, state. `Capability Auth` reads this table during capability discovery and invocation.

**Naming convention.** A mapping code uses `ARBAC_<AGENT_ID>`; a capability profile uses `CAPABILITY_PROFILE_<FUNCTION>`. AI-employee identifiers use readable role names from [MedIntegra AI Products](MedIntegra-AI-Products).

| # | Mapping Code | Agent ID | Role Code | Capability Profile | Mode | Scope | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `ARBAC_AGENT_AI_EVOLUTION_DANIEL_HARRIS` | `agent.ai-evolution.daniel-harris` | `AGENT_AI_EVOLUTION` | `CAPABILITY_PROFILE_AI_EVOLUTION` | Owned or delegated work | Memory, knowledge, skill analysis; change preparation; publication after required approval. | Active |
| 2 | `ARBAC_AGENT_DEVOPS_OLIVIA_CARTER` | `agent.devops.olivia-carter` | `AGENT_DEVOPS` | `CAPABILITY_PROFILE_DEVOPS` | Owned or delegated work | Owner-authorized diagnostics, GitLab, CI/CD, orchestration, operations. | Active |
| 3 | `ARBAC_AGENT_DATA_ENGINEERING_ETHAN_MILLER` | `agent.data-engineering.ethan-miller` | `AGENT_DATA_ENGINEERING` | `CAPABILITY_PROFILE_DATA_ENGINEERING` | Owned or delegated work | Owner-authorized data-pipeline development, testing, operation. | Active |
| 4 | `ARBAC_AGENT_DATA_ANALYST_SOPHIA_LEE` | `agent.data-analyst.sophia-lee` | `AGENT_DATA_ANALYST` | `CAPABILITY_PROFILE_DATA_ANALYST` | Owned or delegated work | Permitted analytical queries, calculations, report preparation. | Active |
| 5 | `ARBAC_AGENT_DATA_SCIENCE_NOAH_WILSON` | `agent.data-science.noah-wilson` | `AGENT_DATA_SCIENCE` | `CAPABILITY_PROFILE_DATA_SCIENCE` | Owned or delegated work | Permitted data research, feature engineering, experiment and model evaluation. | Active |
| 6 | `ARBAC_AGENT_MLOPS_LIAM_WALKER` | `agent.mlops.liam-walker` | `AGENT_MLOPS` | `CAPABILITY_PROFILE_MLOPS` | Owned or delegated work | Packaging, delivery, testing, observation of computational services and models. | Active |
| 7 | `ARBAC_AGENT_AI_ENGINEERING_AVA_THOMPSON` | `agent.ai-engineering.ava-thompson` | `AGENT_AI_ENGINEERING` | `CAPABILITY_PROFILE_AI_ENGINEERING` | Owned or delegated work | AI automations, agents, assistants, skills, MCP artifacts. | Active |
| 8 | `ARBAC_AGENT_DATA_GOVERNANCE_MIA_ROBERTS` | `agent.data-governance.mia-roberts` | `AGENT_DATA_GOVERNANCE` | `CAPABILITY_PROFILE_DATA_GOVERNANCE` | Owned or delegated work | Metadata, quality, lineage, classification, data-governance policies. | Active |
| 9 | `ARBAC_AGENT_BUSINESS_ANALYSIS_JAMES_ANDERSON` | `agent.business-analysis.james-anderson` | `AGENT_BUSINESS_ANALYSIS` | `CAPABILITY_PROFILE_BUSINESS_ANALYSIS` | Owned or delegated work | Business analysis, verifiable calculations, decision-support materials. | Active |
| 10 | `ARBAC_AGENT_AIENT_CHIEF_EXECUTIVE_OFFICER` | `agent.aient.chief-executive-officer` | `AIENT_CHIEF_EXECUTIVE_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_EXECUTIVE_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Executive Officer functions, budget, mandatory approvals. | Active |
| 11 | `ARBAC_AGENT_AIENT_CHIEF_OPERATING_OFFICER` | `agent.aient.chief-operating-officer` | `AIENT_CHIEF_OPERATING_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_OPERATING_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Operating Officer functions, budget, mandatory approvals. | Active |
| 12 | `ARBAC_AGENT_AIENT_OPERATIONS_CALL_CENTER_OPERATOR` | `agent.aient.operations-call-center-operator` | `AIENT_OPERATIONS_CALL_CENTER_OPERATOR` | `CAPABILITY_PROFILE_AIENT_OPERATIONS_CALL_CENTER_OPERATOR` | Assigned AI Enterprise work | MCP capabilities, permitted Call Center Operator functions, budget, mandatory approvals. | Active |
| 13 | `ARBAC_AGENT_AIENT_MEDICAL_REGISTRAR` | `agent.aient.medical-registrar` | `AIENT_MEDICAL_REGISTRAR` | `CAPABILITY_PROFILE_AIENT_MEDICAL_REGISTRAR` | Assigned AI Enterprise work | MCP capabilities, permitted Medical Registrar functions, budget, mandatory approvals. | Active |
| 14 | `ARBAC_AGENT_AIENT_LOGISTICS_MANAGER` | `agent.aient.logistics-manager` | `AIENT_LOGISTICS_MANAGER` | `CAPABILITY_PROFILE_AIENT_LOGISTICS_MANAGER` | Assigned AI Enterprise work | MCP capabilities, permitted Logistics Manager functions, budget, mandatory approvals. | Active |
| 15 | `ARBAC_AGENT_AIENT_NURSE_DISPATCHER` | `agent.aient.nurse-dispatcher` | `AIENT_NURSE_DISPATCHER` | `CAPABILITY_PROFILE_AIENT_NURSE_DISPATCHER` | Assigned AI Enterprise work | MCP capabilities, permitted Nurse Dispatcher functions, budget, mandatory approvals. | Active |
| 16 | `ARBAC_AGENT_AIENT_PARTNERSHIP_MANAGER` | `agent.aient.partnership-manager` | `AIENT_PARTNERSHIP_MANAGER` | `CAPABILITY_PROFILE_AIENT_PARTNERSHIP_MANAGER` | Assigned AI Enterprise work | MCP capabilities, permitted Partnership Manager functions, budget, mandatory approvals. | Active |
| 17 | `ARBAC_AGENT_AIENT_CHIEF_INFORMATION_OFFICER` | `agent.aient.chief-information-officer` | `AIENT_CHIEF_INFORMATION_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_INFORMATION_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Information Officer functions, budget, mandatory approvals. | Active |
| 18 | `ARBAC_AGENT_AIENT_ENTERPRISE_ARCHITECT` | `agent.aient.enterprise-architect` | `AIENT_ENTERPRISE_ARCHITECT` | `CAPABILITY_PROFILE_AIENT_ENTERPRISE_ARCHITECT` | Assigned AI Enterprise work | MCP capabilities, permitted Enterprise Architect functions, budget, mandatory approvals. | Active |
| 19 | `ARBAC_AGENT_AIENT_INFRASTRUCTURE_ARCHITECT` | `agent.aient.infrastructure-architect` | `AIENT_INFRASTRUCTURE_ARCHITECT` | `CAPABILITY_PROFILE_AIENT_INFRASTRUCTURE_ARCHITECT` | Assigned AI Enterprise work | MCP capabilities, permitted Infrastructure Architect functions, budget, mandatory approvals. | Active |
| 20 | `ARBAC_AGENT_AIENT_INFRASTRUCTURE_ENGINEER` | `agent.aient.infrastructure-engineer` | `AIENT_INFRASTRUCTURE_ENGINEER` | `CAPABILITY_PROFILE_AIENT_INFRASTRUCTURE_ENGINEER` | Assigned AI Enterprise work | MCP capabilities, permitted Infrastructure Engineer functions, budget, mandatory approvals. | Active |
| 21 | `ARBAC_AGENT_AIENT_SYSTEM_ADMINISTRATOR` | `agent.aient.system-administrator` | `AIENT_SYSTEM_ADMINISTRATOR` | `CAPABILITY_PROFILE_AIENT_SYSTEM_ADMINISTRATOR` | Assigned AI Enterprise work | MCP capabilities, permitted System Administrator functions, budget, mandatory approvals. | Active |
| 22 | `ARBAC_AGENT_AIENT_IT_SUPPORT_SPECIALIST` | `agent.aient.it-support-specialist` | `AIENT_IT_SUPPORT_SPECIALIST` | `CAPABILITY_PROFILE_AIENT_IT_SUPPORT_SPECIALIST` | Assigned AI Enterprise work | MCP capabilities, permitted IT Support Specialist functions, budget, mandatory approvals. | Active |
| 23 | `ARBAC_AGENT_AIENT_CHIEF_FINANCIAL_OFFICER` | `agent.aient.chief-financial-officer` | `AIENT_CHIEF_FINANCIAL_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_FINANCIAL_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Financial Officer functions, budget, mandatory approvals. | Active |
| 24 | `ARBAC_AGENT_AIENT_ACCOUNTANT` | `agent.aient.accountant` | `AIENT_ACCOUNTANT` | `CAPABILITY_PROFILE_AIENT_ACCOUNTANT` | Assigned AI Enterprise work | MCP capabilities, permitted Accountant functions, budget, mandatory approvals. | Active |
| 25 | `ARBAC_AGENT_AIENT_TAX_SPECIALIST` | `agent.aient.tax-specialist` | `AIENT_TAX_SPECIALIST` | `CAPABILITY_PROFILE_AIENT_TAX_SPECIALIST` | Assigned AI Enterprise work | MCP capabilities, permitted Tax Specialist functions, budget, mandatory approvals. | Active |
| 26 | `ARBAC_AGENT_AIENT_FINANCIAL_ANALYST` | `agent.aient.financial-analyst` | `AIENT_FINANCIAL_ANALYST` | `CAPABILITY_PROFILE_AIENT_FINANCIAL_ANALYST` | Assigned AI Enterprise work | MCP capabilities, permitted Financial Analyst functions, budget, mandatory approvals. | Active |
| 27 | `ARBAC_AGENT_AIENT_BILLING_SPECIALIST` | `agent.aient.billing-specialist` | `AIENT_BILLING_SPECIALIST` | `CAPABILITY_PROFILE_AIENT_BILLING_SPECIALIST` | Assigned AI Enterprise work | MCP capabilities, permitted Billing Specialist functions, budget, mandatory approvals. | Active |
| 28 | `ARBAC_AGENT_AIENT_CHIEF_PRODUCT_OFFICER` | `agent.aient.chief-product-officer` | `AIENT_CHIEF_PRODUCT_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_PRODUCT_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Product Officer functions, budget, mandatory approvals. | Active |
| 29 | `ARBAC_AGENT_AIENT_PRODUCT_OWNER` | `agent.aient.product-owner` | `AIENT_PRODUCT_OWNER` | `CAPABILITY_PROFILE_AIENT_PRODUCT_OWNER` | Assigned AI Enterprise work | MCP capabilities, permitted Product Owner functions, budget, mandatory approvals. | Active |
| 30 | `ARBAC_AGENT_AIENT_ARCHITECT` | `agent.aient.architect` | `AIENT_ARCHITECT` | `CAPABILITY_PROFILE_AIENT_ARCHITECT` | Assigned AI Enterprise work | MCP capabilities, permitted Architect functions, budget, mandatory approvals. | Active |
| 31 | `ARBAC_AGENT_AIENT_ANALYST` | `agent.aient.analyst` | `AIENT_ANALYST` | `CAPABILITY_PROFILE_AIENT_ANALYST` | Assigned AI Enterprise work | MCP capabilities, permitted Analyst functions, budget, mandatory approvals. | Active |
| 32 | `ARBAC_AGENT_AIENT_DESIGNER` | `agent.aient.designer` | `AIENT_DESIGNER` | `CAPABILITY_PROFILE_AIENT_DESIGNER` | Assigned AI Enterprise work | MCP capabilities, permitted Designer functions, budget, mandatory approvals. | Active |
| 33 | `ARBAC_AGENT_AIENT_DEVELOPER_PROGRAMMER` | `agent.aient.developer-programmer` | `AIENT_DEVELOPER_PROGRAMMER` | `CAPABILITY_PROFILE_AIENT_DEVELOPER_PROGRAMMER` | Assigned AI Enterprise work | MCP capabilities, permitted Developer-Programmer functions, budget, mandatory approvals. | Active |
| 34 | `ARBAC_AGENT_AIENT_QA_ENGINEER` | `agent.aient.qa-engineer` | `AIENT_QA_ENGINEER` | `CAPABILITY_PROFILE_AIENT_QA_ENGINEER` | Assigned AI Enterprise work | MCP capabilities, permitted QA Engineer functions, budget, mandatory approvals. | Active |
| 35 | `ARBAC_AGENT_AIENT_DEVOPS_ENGINEER` | `agent.aient.devops-engineer` | `AIENT_DEVOPS_ENGINEER` | `CAPABILITY_PROFILE_AIENT_DEVOPS_ENGINEER` | Assigned AI Enterprise work | MCP capabilities, permitted DevOps Engineer functions, budget, mandatory approvals. | Active |
| 36 | `ARBAC_AGENT_AIENT_TECHNICAL_WRITER` | `agent.aient.technical-writer` | `AIENT_TECHNICAL_WRITER` | `CAPABILITY_PROFILE_AIENT_TECHNICAL_WRITER` | Assigned AI Enterprise work | MCP capabilities, permitted Technical Writer functions, budget, mandatory approvals. | Active |
| 37 | `ARBAC_AGENT_AIENT_CHIEF_MARKETING_OFFICER` | `agent.aient.chief-marketing-officer` | `AIENT_CHIEF_MARKETING_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_MARKETING_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Marketing Officer functions, budget, mandatory approvals. | Active |
| 38 | `ARBAC_AGENT_AIENT_MARKETER` | `agent.aient.marketer` | `AIENT_MARKETER` | `CAPABILITY_PROFILE_AIENT_MARKETER` | Assigned AI Enterprise work | MCP capabilities, permitted Marketer functions, budget, mandatory approvals. | Active |
| 39 | `ARBAC_AGENT_AIENT_INTELLIGENCE_MANAGER` | `agent.aient.intelligence-manager` | `AIENT_INTELLIGENCE_MANAGER` | `CAPABILITY_PROFILE_AIENT_INTELLIGENCE_MANAGER` | Assigned AI Enterprise work | MCP capabilities, permitted Intelligence Manager functions, budget, mandatory approvals. | Active |
| 40 | `ARBAC_AGENT_AIENT_CONTENT_MANAGER` | `agent.aient.content-manager` | `AIENT_CONTENT_MANAGER` | `CAPABILITY_PROFILE_AIENT_CONTENT_MANAGER` | Assigned AI Enterprise work | MCP capabilities, permitted Content Manager functions, budget, mandatory approvals. | Active |
| 41 | `ARBAC_AGENT_AIENT_PR_MANAGER` | `agent.aient.pr-manager` | `AIENT_PR_MANAGER` | `CAPABILITY_PROFILE_AIENT_PR_MANAGER` | Assigned AI Enterprise work | MCP capabilities, permitted PR Manager functions, budget, mandatory approvals. | Active |
| 42 | `ARBAC_AGENT_AIENT_SALES_MANAGER` | `agent.aient.sales-manager` | `AIENT_SALES_MANAGER` | `CAPABILITY_PROFILE_AIENT_SALES_MANAGER` | Assigned AI Enterprise work | MCP capabilities, permitted Sales Manager functions, budget, mandatory approvals. | Active |
| 43 | `ARBAC_AGENT_AIENT_MARKETING_CALL_CENTER_OPERATOR` | `agent.aient.marketing-call-center-operator` | `AIENT_MARKETING_CALL_CENTER_OPERATOR` | `CAPABILITY_PROFILE_AIENT_MARKETING_CALL_CENTER_OPERATOR` | Assigned AI Enterprise work | MCP capabilities, permitted Call Center Operator functions, budget, mandatory approvals. | Active |
| 44 | `ARBAC_AGENT_AIENT_CHIEF_MEDICAL_OFFICER` | `agent.aient.chief-medical-officer` | `AIENT_CHIEF_MEDICAL_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_MEDICAL_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Medical Officer functions, budget, mandatory approvals. | Active |
| 45 | `ARBAC_AGENT_AIENT_THERAPIST` | `agent.aient.therapist` | `AIENT_THERAPIST` | `CAPABILITY_PROFILE_AIENT_THERAPIST` | Assigned AI Enterprise work | MCP capabilities, permitted Therapist functions, budget, mandatory approvals. | Active |
| 46 | `ARBAC_AGENT_AIENT_PEDIATRICIAN` | `agent.aient.pediatrician` | `AIENT_PEDIATRICIAN` | `CAPABILITY_PROFILE_AIENT_PEDIATRICIAN` | Assigned AI Enterprise work | MCP capabilities, permitted Pediatrician functions, budget, mandatory approvals. | Active |
| 47 | `ARBAC_AGENT_AIENT_GYNECOLOGIST` | `agent.aient.gynecologist` | `AIENT_GYNECOLOGIST` | `CAPABILITY_PROFILE_AIENT_GYNECOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Gynecologist functions, budget, mandatory approvals. | Active |
| 48 | `ARBAC_AGENT_AIENT_DERMATOLOGIST` | `agent.aient.dermatologist` | `AIENT_DERMATOLOGIST` | `CAPABILITY_PROFILE_AIENT_DERMATOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Dermatologist functions, budget, mandatory approvals. | Active |
| 49 | `ARBAC_AGENT_AIENT_NEUROLOGIST` | `agent.aient.neurologist` | `AIENT_NEUROLOGIST` | `CAPABILITY_PROFILE_AIENT_NEUROLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Neurologist functions, budget, mandatory approvals. | Active |
| 50 | `ARBAC_AGENT_AIENT_GASTROENTEROLOGIST` | `agent.aient.gastroenterologist` | `AIENT_GASTROENTEROLOGIST` | `CAPABILITY_PROFILE_AIENT_GASTROENTEROLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Gastroenterologist functions, budget, mandatory approvals. | Active |
| 51 | `ARBAC_AGENT_AIENT_CARDIOLOGIST` | `agent.aient.cardiologist` | `AIENT_CARDIOLOGIST` | `CAPABILITY_PROFILE_AIENT_CARDIOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Cardiologist functions, budget, mandatory approvals. | Active |
| 52 | `ARBAC_AGENT_AIENT_OTOLARYNGOLOGIST` | `agent.aient.otolaryngologist` | `AIENT_OTOLARYNGOLOGIST` | `CAPABILITY_PROFILE_AIENT_OTOLARYNGOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Otolaryngologist functions, budget, mandatory approvals. | Active |
| 53 | `ARBAC_AGENT_AIENT_ENDOCRINOLOGIST` | `agent.aient.endocrinologist` | `AIENT_ENDOCRINOLOGIST` | `CAPABILITY_PROFILE_AIENT_ENDOCRINOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Endocrinologist functions, budget, mandatory approvals. | Active |
| 54 | `ARBAC_AGENT_AIENT_ALLERGIST` | `agent.aient.allergist` | `AIENT_ALLERGIST` | `CAPABILITY_PROFILE_AIENT_ALLERGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Allergist functions, budget, mandatory approvals. | Active |
| 55 | `ARBAC_AGENT_AIENT_OPHTHALMOLOGIST` | `agent.aient.ophthalmologist` | `AIENT_OPHTHALMOLOGIST` | `CAPABILITY_PROFILE_AIENT_OPHTHALMOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Ophthalmologist functions, budget, mandatory approvals. | Active |
| 56 | `ARBAC_AGENT_AIENT_PULMONOLOGIST` | `agent.aient.pulmonologist` | `AIENT_PULMONOLOGIST` | `CAPABILITY_PROFILE_AIENT_PULMONOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Pulmonologist functions, budget, mandatory approvals. | Active |
| 57 | `ARBAC_AGENT_AIENT_DIETITIAN` | `agent.aient.dietitian` | `AIENT_DIETITIAN` | `CAPABILITY_PROFILE_AIENT_DIETITIAN` | Assigned AI Enterprise work | MCP capabilities, permitted Dietitian functions, budget, mandatory approvals. | Active |
| 58 | `ARBAC_AGENT_AIENT_UROLOGIST` | `agent.aient.urologist` | `AIENT_UROLOGIST` | `CAPABILITY_PROFILE_AIENT_UROLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Urologist functions, budget, mandatory approvals. | Active |
| 59 | `ARBAC_AGENT_AIENT_PSYCHOLOGIST` | `agent.aient.psychologist` | `AIENT_PSYCHOLOGIST` | `CAPABILITY_PROFILE_AIENT_PSYCHOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Psychologist functions, budget, mandatory approvals. | Active |
| 60 | `ARBAC_AGENT_AIENT_PSYCHIATRIST` | `agent.aient.psychiatrist` | `AIENT_PSYCHIATRIST` | `CAPABILITY_PROFILE_AIENT_PSYCHIATRIST` | Assigned AI Enterprise work | MCP capabilities, permitted Psychiatrist functions, budget, mandatory approvals. | Active |
| 61 | `ARBAC_AGENT_AIENT_TRICHOLOGIST` | `agent.aient.trichologist` | `AIENT_TRICHOLOGIST` | `CAPABILITY_PROFILE_AIENT_TRICHOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Trichologist functions, budget, mandatory approvals. | Active |
| 62 | `ARBAC_AGENT_AIENT_TRAUMATOLOGIST` | `agent.aient.traumatologist` | `AIENT_TRAUMATOLOGIST` | `CAPABILITY_PROFILE_AIENT_TRAUMATOLOGIST` | Assigned AI Enterprise work | MCP capabilities, permitted Traumatologist functions, budget, mandatory approvals. | Active |
| 63 | `ARBAC_AGENT_AIENT_VETERINARIAN` | `agent.aient.veterinarian` | `AIENT_VETERINARIAN` | `CAPABILITY_PROFILE_AIENT_VETERINARIAN` | Assigned AI Enterprise work | MCP capabilities, permitted Veterinarian functions, budget, mandatory approvals. | Active |
| 64 | `ARBAC_AGENT_AIENT_CHIEF_DATA_OFFICER` | `agent.aient.chief-data-officer` | `AIENT_CHIEF_DATA_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_DATA_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Data Officer functions, budget, mandatory approvals. | Active |
| 65 | `ARBAC_AGENT_AIENT_DATA_AI_ARCHITECT` | `agent.aient.data-ai-architect` | `AIENT_DATA_AI_ARCHITECT` | `CAPABILITY_PROFILE_AIENT_DATA_AI_ARCHITECT` | Assigned AI Enterprise work | MCP capabilities, permitted Data/AI Architect functions, budget, mandatory approvals. | Active |
| 66 | `ARBAC_AGENT_AIENT_DATA_SCIENTIST` | `agent.aient.data-scientist` | `AIENT_DATA_SCIENTIST` | `CAPABILITY_PROFILE_AIENT_DATA_SCIENTIST` | Assigned AI Enterprise work | MCP capabilities, permitted Data Scientist functions, budget, mandatory approvals. | Active |
| 67 | `ARBAC_AGENT_AIENT_DATA_ANALYST` | `agent.aient.data-analyst` | `AIENT_DATA_ANALYST` | `CAPABILITY_PROFILE_AIENT_DATA_ANALYST` | Assigned AI Enterprise work | MCP capabilities, permitted Data Analyst functions, budget, mandatory approvals. | Active |
| 68 | `ARBAC_AGENT_AIENT_DATA_ENGINEER` | `agent.aient.data-engineer` | `AIENT_DATA_ENGINEER` | `CAPABILITY_PROFILE_AIENT_DATA_ENGINEER` | Assigned AI Enterprise work | MCP capabilities, permitted Data Engineer functions, budget, mandatory approvals. | Active |
| 69 | `ARBAC_AGENT_AIENT_ML_AI_DEVELOPER` | `agent.aient.ml-ai-developer` | `AIENT_ML_AI_DEVELOPER` | `CAPABILITY_PROFILE_AIENT_ML_AI_DEVELOPER` | Assigned AI Enterprise work | MCP capabilities, permitted ML/AI Developer functions, budget, mandatory approvals. | Active |
| 70 | `ARBAC_AGENT_AIENT_DATAOPS_MLOPS_ENGINEER` | `agent.aient.dataops-mlops-engineer` | `AIENT_DATAOPS_MLOPS_ENGINEER` | `CAPABILITY_PROFILE_AIENT_DATAOPS_MLOPS_ENGINEER` | Assigned AI Enterprise work | MCP capabilities, permitted DataOps/MLOps Engineer functions, budget, mandatory approvals. | Active |
| 71 | `ARBAC_AGENT_AIENT_DATA_STEWARD` | `agent.aient.data-steward` | `AIENT_DATA_STEWARD` | `CAPABILITY_PROFILE_AIENT_DATA_STEWARD` | Assigned AI Enterprise work | MCP capabilities, permitted Data Steward functions, budget, mandatory approvals. | Active |
| 72 | `ARBAC_AGENT_AIENT_CHIEF_INFORMATION_SECURITY_OFFICER` | `agent.aient.chief-information-security-officer` | `AIENT_CHIEF_INFORMATION_SECURITY_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_INFORMATION_SECURITY_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Information Security Officer functions, budget, mandatory approvals. | Active |
| 73 | `ARBAC_AGENT_AIENT_SECURITY_ARCHITECT` | `agent.aient.security-architect` | `AIENT_SECURITY_ARCHITECT` | `CAPABILITY_PROFILE_AIENT_SECURITY_ARCHITECT` | Assigned AI Enterprise work | MCP capabilities, permitted Security Architect functions, budget, mandatory approvals. | Active |
| 74 | `ARBAC_AGENT_AIENT_SOC_ANALYST` | `agent.aient.soc-analyst` | `AIENT_SOC_ANALYST` | `CAPABILITY_PROFILE_AIENT_SOC_ANALYST` | Assigned AI Enterprise work | MCP capabilities, permitted SOC Analyst functions, budget, mandatory approvals. | Active |
| 75 | `ARBAC_AGENT_AIENT_CYBER_INTELLIGENCE_ANALYST` | `agent.aient.cyber-intelligence-analyst` | `AIENT_CYBER_INTELLIGENCE_ANALYST` | `CAPABILITY_PROFILE_AIENT_CYBER_INTELLIGENCE_ANALYST` | Assigned AI Enterprise work | MCP capabilities, permitted Cyber Intelligence Analyst functions, budget, mandatory approvals. | Active |
| 76 | `ARBAC_AGENT_AIENT_IAM_MANAGER` | `agent.aient.iam-manager` | `AIENT_IAM_MANAGER` | `CAPABILITY_PROFILE_AIENT_IAM_MANAGER` | Assigned AI Enterprise work | MCP capabilities, permitted IAM Manager functions, budget, mandatory approvals. | Active |
| 77 | `ARBAC_AGENT_AIENT_DATA_SECURITY_OFFICER` | `agent.aient.data-security-officer` | `AIENT_DATA_SECURITY_OFFICER` | `CAPABILITY_PROFILE_AIENT_DATA_SECURITY_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Data Security Officer functions, budget, mandatory approvals. | Active |
| 78 | `ARBAC_AGENT_AIENT_GRC_MANAGER` | `agent.aient.grc-manager` | `AIENT_GRC_MANAGER` | `CAPABILITY_PROFILE_AIENT_GRC_MANAGER` | Assigned AI Enterprise work | MCP capabilities, permitted GRC Manager functions, budget, mandatory approvals. | Active |
| 79 | `ARBAC_AGENT_AIENT_CHIEF_HR_OFFICER` | `agent.aient.chief-hr-officer` | `AIENT_CHIEF_HR_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_HR_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief HR Officer functions, budget, mandatory approvals. | Active |
| 80 | `ARBAC_AGENT_AIENT_RECRUITER` | `agent.aient.recruiter` | `AIENT_RECRUITER` | `CAPABILITY_PROFILE_AIENT_RECRUITER` | Assigned AI Enterprise work | MCP capabilities, permitted Recruiter functions, budget, mandatory approvals. | Active |
| 81 | `ARBAC_AGENT_AIENT_EMPLOYEE_CAREER_PARTNER` | `agent.aient.employee-career-partner` | `AIENT_EMPLOYEE_CAREER_PARTNER` | `CAPABILITY_PROFILE_AIENT_EMPLOYEE_CAREER_PARTNER` | Assigned AI Enterprise work | MCP capabilities, permitted Employee Career Partner functions, budget, mandatory approvals. | Active |
| 82 | `ARBAC_AGENT_AIENT_HR_OPERATIONALIST` | `agent.aient.hr-operationalist` | `AIENT_HR_OPERATIONALIST` | `CAPABILITY_PROFILE_AIENT_HR_OPERATIONALIST` | Assigned AI Enterprise work | MCP capabilities, permitted HR Operationalist functions, budget, mandatory approvals. | Active |
| 83 | `ARBAC_AGENT_AIENT_CHIEF_LEGAL_OFFICER` | `agent.aient.chief-legal-officer` | `AIENT_CHIEF_LEGAL_OFFICER` | `CAPABILITY_PROFILE_AIENT_CHIEF_LEGAL_OFFICER` | Assigned AI Enterprise work | MCP capabilities, permitted Chief Legal Officer functions, budget, mandatory approvals. | Active |
| 84 | `ARBAC_AGENT_AIENT_CONTRACT_LAWYER` | `agent.aient.contract-lawyer` | `AIENT_CONTRACT_LAWYER` | `CAPABILITY_PROFILE_AIENT_CONTRACT_LAWYER` | Assigned AI Enterprise work | MCP capabilities, permitted Contract Lawyer functions, budget, mandatory approvals. | Active |
| 85 | `ARBAC_AGENT_AIENT_CLAIMS_LAWYER` | `agent.aient.claims-lawyer` | `AIENT_CLAIMS_LAWYER` | `CAPABILITY_PROFILE_AIENT_CLAIMS_LAWYER` | Assigned AI Enterprise work | MCP capabilities, permitted Claims Lawyer functions, budget, mandatory approvals. | Active |
| 86 | `ARBAC_AGENT_AIENT_REGULATORY_LAWYER` | `agent.aient.regulatory-lawyer` | `AIENT_REGULATORY_LAWYER` | `CAPABILITY_PROFILE_AIENT_REGULATORY_LAWYER` | Assigned AI Enterprise work | MCP capabilities, permitted Regulatory Lawyer functions, budget, mandatory approvals. | Active |

**Using the table.** `Capability Auth` receives a verified Agent ID, selects an active mapping, filters capability-discovery responses and MCP invocations. For delegated work, user authorization is performed separately on the target resource.

### Certificate Mapping for Technical Subjects

The table associates a verifiable mTLS identity with an external application or AI agent. Its attributes define the profile, Subject ID, trusted issuer, expected URI SAN, purpose, maximum lifetime, state. A certificate carries stable identity; mutable permissions remain in the application matrix or Agent RBAC.

**Naming convention.** A profile uses `CERT_<SUBJECT_ID>`; the URI SAN uses `spiffe://medintegra/apps/...`, `spiffe://medintegra/agents/...` or `spiffe://medintegra/ai-enterprise/...`.

| # | Certificate Profile | Subject ID | Trusted Issuer | Expected URI SAN | Purpose | Maximum Lifetime | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `CERT_APP_PATIENT_APPLICATION` | `app.patient-application` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/patient-application` | External application; Gateway connection | 12 months | Active |
| 2 | `CERT_APP_APPOINTMENT_BOOKING` | `app.appointment-booking` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/appointment-booking` | External application; Gateway connection | 12 months | Active |
| 3 | `CERT_APP_MEDICAL_MARKETPLACE` | `app.medical-marketplace` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/medical-marketplace` | External application; Gateway connection | 12 months | Active |
| 4 | `CERT_APP_TELEMEDICINE` | `app.telemedicine` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/telemedicine` | External application; Gateway connection | 12 months | Active |
| 5 | `CERT_APP_MEDICAL_DOCUMENTATION` | `app.medical-documentation` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/medical-documentation` | External application; Gateway connection | 12 months | Active |
| 6 | `CERT_APP_SMART_HEALTH` | `app.smart-health` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/smart-health` | External application; Gateway connection | 12 months | Active |
| 7 | `CERT_APP_CORPORATE_WORKSPACE` | `app.corporate-workspace` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/corporate-workspace` | External application; Gateway connection | 12 months | Active |
| 8 | `CERT_APP_PARTNER_WORKSPACE` | `app.partner-workspace` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/partner-workspace` | External application; Gateway connection | 12 months | Active |
| 9 | `CERT_APP_CALL_CENTER_CRM` | `app.call-center-crm` | `MedIntegra Integration CA` | `spiffe://medintegra/apps/call-center-crm` | External application; Gateway connection | 12 months | Active |
| 10 | `CERT_APP_ML_CUSTOMER` | `app.ml-customer` | `MedIntegra Partner CA` | `spiffe://medintegra/apps/ml-customer` | External application; Gateway connection | 12 months | Active |
| 11 | `CERT_AGENT_AI_EVOLUTION_DANIEL_HARRIS` | `agent.ai-evolution.daniel-harris` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/ai-evolution/daniel-harris` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 12 | `CERT_AGENT_DEVOPS_OLIVIA_CARTER` | `agent.devops.olivia-carter` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/devops/olivia-carter` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 13 | `CERT_AGENT_DATA_ENGINEERING_ETHAN_MILLER` | `agent.data-engineering.ethan-miller` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/data-engineering/ethan-miller` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 14 | `CERT_AGENT_DATA_ANALYST_SOPHIA_LEE` | `agent.data-analyst.sophia-lee` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/data-analyst/sophia-lee` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 15 | `CERT_AGENT_DATA_SCIENCE_NOAH_WILSON` | `agent.data-science.noah-wilson` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/data-science/noah-wilson` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 16 | `CERT_AGENT_MLOPS_LIAM_WALKER` | `agent.mlops.liam-walker` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/mlops/liam-walker` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 17 | `CERT_AGENT_AI_ENGINEERING_AVA_THOMPSON` | `agent.ai-engineering.ava-thompson` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/ai-engineering/ava-thompson` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 18 | `CERT_AGENT_DATA_GOVERNANCE_MIA_ROBERTS` | `agent.data-governance.mia-roberts` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/data-governance/mia-roberts` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 19 | `CERT_AGENT_BUSINESS_ANALYSIS_JAMES_ANDERSON` | `agent.business-analysis.james-anderson` | `MedIntegra Workload CA` | `spiffe://medintegra/agents/business-analysis/james-anderson` | AI agent; internal mTLS connection to MCP Server | 24 hours | Active |
| 20 | `CERT_AGENT_AIENT_CHIEF_EXECUTIVE_OFFICER` | `agent.aient.chief-executive-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-executive-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 21 | `CERT_AGENT_AIENT_CHIEF_OPERATING_OFFICER` | `agent.aient.chief-operating-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-operating-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 22 | `CERT_AGENT_AIENT_OPERATIONS_CALL_CENTER_OPERATOR` | `agent.aient.operations-call-center-operator` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/operations-call-center-operator` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 23 | `CERT_AGENT_AIENT_MEDICAL_REGISTRAR` | `agent.aient.medical-registrar` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/medical-registrar` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 24 | `CERT_AGENT_AIENT_LOGISTICS_MANAGER` | `agent.aient.logistics-manager` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/logistics-manager` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 25 | `CERT_AGENT_AIENT_NURSE_DISPATCHER` | `agent.aient.nurse-dispatcher` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/nurse-dispatcher` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 26 | `CERT_AGENT_AIENT_PARTNERSHIP_MANAGER` | `agent.aient.partnership-manager` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/partnership-manager` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 27 | `CERT_AGENT_AIENT_CHIEF_INFORMATION_OFFICER` | `agent.aient.chief-information-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-information-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 28 | `CERT_AGENT_AIENT_ENTERPRISE_ARCHITECT` | `agent.aient.enterprise-architect` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/enterprise-architect` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 29 | `CERT_AGENT_AIENT_INFRASTRUCTURE_ARCHITECT` | `agent.aient.infrastructure-architect` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/infrastructure-architect` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 30 | `CERT_AGENT_AIENT_INFRASTRUCTURE_ENGINEER` | `agent.aient.infrastructure-engineer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/infrastructure-engineer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 31 | `CERT_AGENT_AIENT_SYSTEM_ADMINISTRATOR` | `agent.aient.system-administrator` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/system-administrator` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 32 | `CERT_AGENT_AIENT_IT_SUPPORT_SPECIALIST` | `agent.aient.it-support-specialist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/it-support-specialist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 33 | `CERT_AGENT_AIENT_CHIEF_FINANCIAL_OFFICER` | `agent.aient.chief-financial-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-financial-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 34 | `CERT_AGENT_AIENT_ACCOUNTANT` | `agent.aient.accountant` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/accountant` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 35 | `CERT_AGENT_AIENT_TAX_SPECIALIST` | `agent.aient.tax-specialist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/tax-specialist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 36 | `CERT_AGENT_AIENT_FINANCIAL_ANALYST` | `agent.aient.financial-analyst` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/financial-analyst` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 37 | `CERT_AGENT_AIENT_BILLING_SPECIALIST` | `agent.aient.billing-specialist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/billing-specialist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 38 | `CERT_AGENT_AIENT_CHIEF_PRODUCT_OFFICER` | `agent.aient.chief-product-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-product-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 39 | `CERT_AGENT_AIENT_PRODUCT_OWNER` | `agent.aient.product-owner` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/product-owner` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 40 | `CERT_AGENT_AIENT_ARCHITECT` | `agent.aient.architect` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/architect` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 41 | `CERT_AGENT_AIENT_ANALYST` | `agent.aient.analyst` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/analyst` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 42 | `CERT_AGENT_AIENT_DESIGNER` | `agent.aient.designer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/designer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 43 | `CERT_AGENT_AIENT_DEVELOPER_PROGRAMMER` | `agent.aient.developer-programmer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/developer-programmer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 44 | `CERT_AGENT_AIENT_QA_ENGINEER` | `agent.aient.qa-engineer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/qa-engineer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 45 | `CERT_AGENT_AIENT_DEVOPS_ENGINEER` | `agent.aient.devops-engineer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/devops-engineer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 46 | `CERT_AGENT_AIENT_TECHNICAL_WRITER` | `agent.aient.technical-writer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/technical-writer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 47 | `CERT_AGENT_AIENT_CHIEF_MARKETING_OFFICER` | `agent.aient.chief-marketing-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-marketing-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 48 | `CERT_AGENT_AIENT_MARKETER` | `agent.aient.marketer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/marketer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 49 | `CERT_AGENT_AIENT_INTELLIGENCE_MANAGER` | `agent.aient.intelligence-manager` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/intelligence-manager` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 50 | `CERT_AGENT_AIENT_CONTENT_MANAGER` | `agent.aient.content-manager` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/content-manager` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 51 | `CERT_AGENT_AIENT_PR_MANAGER` | `agent.aient.pr-manager` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/pr-manager` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 52 | `CERT_AGENT_AIENT_SALES_MANAGER` | `agent.aient.sales-manager` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/sales-manager` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 53 | `CERT_AGENT_AIENT_MARKETING_CALL_CENTER_OPERATOR` | `agent.aient.marketing-call-center-operator` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/marketing-call-center-operator` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 54 | `CERT_AGENT_AIENT_CHIEF_MEDICAL_OFFICER` | `agent.aient.chief-medical-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-medical-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 55 | `CERT_AGENT_AIENT_THERAPIST` | `agent.aient.therapist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/therapist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 56 | `CERT_AGENT_AIENT_PEDIATRICIAN` | `agent.aient.pediatrician` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/pediatrician` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 57 | `CERT_AGENT_AIENT_GYNECOLOGIST` | `agent.aient.gynecologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/gynecologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 58 | `CERT_AGENT_AIENT_DERMATOLOGIST` | `agent.aient.dermatologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/dermatologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 59 | `CERT_AGENT_AIENT_NEUROLOGIST` | `agent.aient.neurologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/neurologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 60 | `CERT_AGENT_AIENT_GASTROENTEROLOGIST` | `agent.aient.gastroenterologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/gastroenterologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 61 | `CERT_AGENT_AIENT_CARDIOLOGIST` | `agent.aient.cardiologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/cardiologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 62 | `CERT_AGENT_AIENT_OTOLARYNGOLOGIST` | `agent.aient.otolaryngologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/otolaryngologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 63 | `CERT_AGENT_AIENT_ENDOCRINOLOGIST` | `agent.aient.endocrinologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/endocrinologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 64 | `CERT_AGENT_AIENT_ALLERGIST` | `agent.aient.allergist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/allergist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 65 | `CERT_AGENT_AIENT_OPHTHALMOLOGIST` | `agent.aient.ophthalmologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/ophthalmologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 66 | `CERT_AGENT_AIENT_PULMONOLOGIST` | `agent.aient.pulmonologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/pulmonologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 67 | `CERT_AGENT_AIENT_DIETITIAN` | `agent.aient.dietitian` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/dietitian` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 68 | `CERT_AGENT_AIENT_UROLOGIST` | `agent.aient.urologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/urologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 69 | `CERT_AGENT_AIENT_PSYCHOLOGIST` | `agent.aient.psychologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/psychologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 70 | `CERT_AGENT_AIENT_PSYCHIATRIST` | `agent.aient.psychiatrist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/psychiatrist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 71 | `CERT_AGENT_AIENT_TRICHOLOGIST` | `agent.aient.trichologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/trichologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 72 | `CERT_AGENT_AIENT_TRAUMATOLOGIST` | `agent.aient.traumatologist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/traumatologist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 73 | `CERT_AGENT_AIENT_VETERINARIAN` | `agent.aient.veterinarian` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/veterinarian` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 74 | `CERT_AGENT_AIENT_CHIEF_DATA_OFFICER` | `agent.aient.chief-data-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-data-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 75 | `CERT_AGENT_AIENT_DATA_AI_ARCHITECT` | `agent.aient.data-ai-architect` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/data-ai-architect` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 76 | `CERT_AGENT_AIENT_DATA_SCIENTIST` | `agent.aient.data-scientist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/data-scientist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 77 | `CERT_AGENT_AIENT_DATA_ANALYST` | `agent.aient.data-analyst` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/data-analyst` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 78 | `CERT_AGENT_AIENT_DATA_ENGINEER` | `agent.aient.data-engineer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/data-engineer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 79 | `CERT_AGENT_AIENT_ML_AI_DEVELOPER` | `agent.aient.ml-ai-developer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/ml-ai-developer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 80 | `CERT_AGENT_AIENT_DATAOPS_MLOPS_ENGINEER` | `agent.aient.dataops-mlops-engineer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/dataops-mlops-engineer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 81 | `CERT_AGENT_AIENT_DATA_STEWARD` | `agent.aient.data-steward` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/data-steward` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 82 | `CERT_AGENT_AIENT_CHIEF_INFORMATION_SECURITY_OFFICER` | `agent.aient.chief-information-security-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-information-security-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 83 | `CERT_AGENT_AIENT_SECURITY_ARCHITECT` | `agent.aient.security-architect` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/security-architect` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 84 | `CERT_AGENT_AIENT_SOC_ANALYST` | `agent.aient.soc-analyst` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/soc-analyst` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 85 | `CERT_AGENT_AIENT_CYBER_INTELLIGENCE_ANALYST` | `agent.aient.cyber-intelligence-analyst` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/cyber-intelligence-analyst` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 86 | `CERT_AGENT_AIENT_IAM_MANAGER` | `agent.aient.iam-manager` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/iam-manager` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 87 | `CERT_AGENT_AIENT_DATA_SECURITY_OFFICER` | `agent.aient.data-security-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/data-security-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 88 | `CERT_AGENT_AIENT_GRC_MANAGER` | `agent.aient.grc-manager` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/grc-manager` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 89 | `CERT_AGENT_AIENT_CHIEF_HR_OFFICER` | `agent.aient.chief-hr-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-hr-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 90 | `CERT_AGENT_AIENT_RECRUITER` | `agent.aient.recruiter` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/recruiter` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 91 | `CERT_AGENT_AIENT_EMPLOYEE_CAREER_PARTNER` | `agent.aient.employee-career-partner` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/employee-career-partner` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 92 | `CERT_AGENT_AIENT_HR_OPERATIONALIST` | `agent.aient.hr-operationalist` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/hr-operationalist` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 93 | `CERT_AGENT_AIENT_CHIEF_LEGAL_OFFICER` | `agent.aient.chief-legal-officer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/chief-legal-officer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 94 | `CERT_AGENT_AIENT_CONTRACT_LAWYER` | `agent.aient.contract-lawyer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/contract-lawyer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 95 | `CERT_AGENT_AIENT_CLAIMS_LAWYER` | `agent.aient.claims-lawyer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/claims-lawyer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |
| 96 | `CERT_AGENT_AIENT_REGULATORY_LAWYER` | `agent.aient.regulatory-lawyer` | `MedIntegra Workload CA` | `spiffe://medintegra/ai-enterprise/regulatory-lawyer` | AI employee; internal mTLS connection to MCP Server | 24 hours | Active |

**Using the table.** Secrets Management System issues a certificate under an approved profile. The Gateway verifies external-application profiles; MCP Server verifies internal agent workloads. Rotation preserves connection continuity; revocation removes the URI SAN from the trust policy and blocks the corresponding assignment.


## Use Cases

### UC-01. Configuring Access in LDAP and Keycloak

**Goal:** grant a user role governed access to a published resource.

**Primary actor:** DevOps Engineer.

**Participants:** role owner, resource owner, DevOps Engineer, `LDAP Service`, `Identity Provider`, `L4–L7 Proxy / Gateway`, target platform component, `Telemetry Collector`.

**Trigger:** the role owner approves a new permission or a change to an existing scope.

**Preconditions:** the role and resource exist in their catalogs; the resource owner has defined permitted operations and fine-grained restrictions; the change request has the required approvals.

**Main scenario:**

1. **Role owner** sends DevOps Engineer the approved request containing the role, scope, validity period, target resource.
2. **DevOps Engineer** validates the role, group, resource, assignment codes against the governed tables.
3. **DevOps Engineer** creates or updates the LDAP group and its membership from active user assignments.
4. **LDAP Service** stores the group, membership attributes, administrative change event.
5. **DevOps Engineer** configures LDAP Federation, Group LDAP Mapper, role mappings for the corresponding Keycloak group.
6. **Identity Provider** synchronizes the group and resolves the effective roles of a test user.
7. **DevOps Engineer** adds the role, audience, methods, constraints to the published route policy.
8. **Resource owner** configures object permissions, row filters, column masks or other domain policies in the target component.
9. **DevOps Engineer** executes positive and negative tests with test subjects and retains the evidence.
10. **Telemetry Collector** sends test events to the external Logging and Monitoring Service.
11. **Role owner** confirms the result and authorizes activation of the change.

**Alternative scenarios:**

- **DevOps Engineer** rejects a request containing an unknown code, conflicting scope or missing resource owner.
- **Identity Provider** stops synchronization after a TLS, bind or mapper error and records an administrative event.
- **L4–L7 Proxy / Gateway** denies the request when the audience is incorrect, the required role is absent or the route is prohibited.
- **Target platform component** denies a route-admitted operation that violates its internal object policy.

**Postconditions:** the active assignment is represented in LDAP; user roles are mapped in Keycloak; route and target policy are aligned; test results are available for audit.

### UC-02. Access Audit and Monitoring

**Goal:** reconstruct the complete access decision and identify policy violations.

**Primary actor:** DevOps Engineer.

**Participants:** Data Steward, `L4–L7 Proxy / Gateway`, `Identity Provider`, `LDAP Service`, MCP Server, `Capability Auth`, target platform component, `Telemetry Collector`, external `Logging and Monitoring Service`.

**Trigger:** scheduled review, alert, incident or request from a resource owner.

**Preconditions:** components publish structured events; clocks are synchronized; requests have correlation identifiers; log retention is defined by policy.

**Main scenario:**

1. **DevOps Engineer** specifies the period, subject, resource, operation, correlation identifier for the review.
2. **Logging and Monitoring Service** selects Gateway, Identity Provider, LDAP, MCP Server, target-component events for the specified period.
3. **L4–L7 Proxy / Gateway** provides the JWT or certificate validation result, selected route, route decision.
4. **Identity Provider** provides Keycloak user and administrative events.
5. **LDAP Service** provides account, group, membership change events.
6. **MCP Server** provides Agent ID, capability, Capability Auth decision, agent-call result.
7. **Target platform component** provides the domain decision and internal-object identifier without exposing protected data.
8. **DevOps Engineer** correlates the events into one timeline and classifies the reason for the permit or denial decision.
9. **Data Steward** verifies that the access complies with data classification, processing purpose, applicable consent.
10. **DevOps Engineer** registers an incident or closes the review with supporting evidence.

**Alternative scenarios:**

- **Logging and Monitoring Service** raises an alert after repeated denials, an anomalous route, an expired certificate or an attempted privilege escalation.
- **DevOps Engineer** escalates the investigation to the component owner when required events are missing or correlation is broken.

**Postconditions:** the decision reason is documented; a violation has an owner and remediation plan; evidence is retained for the audit period.

### UC-03. User Access with Access Token and Refresh Token

**Goal:** open a permitted platform resource for a user and maintain a time-bounded session.

**Primary actor:** User.

**Participants:** client application, `Identity Provider`, `LDAP Service`, `L4–L7 Proxy / Gateway`, target platform component.

**Trigger:** the user opens a protected interface or performs a protected operation.

**Preconditions:** the user is active in LDAP; group membership is current; OIDC client, redirect URI, scopes, audience are configured; the route is published.

**Main scenario:**

1. **User** opens a protected function in the client application.
2. **Client application** redirects the user to Identity Provider through OIDC Authorization Code Flow with PKCE.
3. **Identity Provider** verifies the user credentials through LDAP Service and resolves roles from LDAP groups.
4. **Identity Provider** returns an authorization code to the client application.
5. **Client application** exchanges the code for a short-lived access token and refresh token.
6. **Client application** sends the request and access token to L4–L7 Proxy / Gateway.
7. **L4–L7 Proxy / Gateway** validates the signature, issuer, audience, lifetime, required roles, then proxies the permitted request.
8. **Target platform component** validates the operation and domain resource scope, then creates the response.
9. **L4–L7 Proxy / Gateway** returns the response to the client application.
10. **Client application** presents the result to the user.
11. **Client application** sends the refresh token only to the Identity Provider token endpoint when the session must be renewed.
12. **Identity Provider** validates the refresh token, session state, user state, then issues a new token pair.

**Alternative scenarios:**

- **Identity Provider** rejects authentication for a blocked account, invalid credentials or an unsatisfied additional factor.
- **L4–L7 Proxy / Gateway** returns `401` for an invalid token or `403` for a missing route role.
- **Target platform component** returns a domain denial when the operation exceeds the permitted object or context.
- **Identity Provider** stops renewal after the session or refresh token is revoked.

**Postconditions:** the user receives only a permitted result; authentication, route, domain-decision events are available for correlation.

**Applicability.** This use case covers DevOps Engineer, Data Engineer, Data Analyst, Data Scientist, MLOps Engineer, AI Engineer, Data Steward, Business User, AI Enterprise Owner, AI Evolution Owner, Patient, Doctor, Partner, Corporate Client, Marketer, Call Center Operator, Other User within the interfaces published for each role.

### UC-04. User Access with LDAP

**Goal:** connect a user to a permitted data source that performs LDAP authentication or uses LDAP federation in its client application.

**Primary actor:** User of analytical or engineering tools.

**Participants:** analytical client, target engine or store, `LDAP Service`, Apache Ranger for Trino, native authorization subsystem of the target source.

**Trigger:** the user selects a published data-source connection in SQL Web Client, Jupyter Notebooks, Search & RAG Web Client, Graph Web Client or Object Storage Web Client.

**Preconditions:** the user belongs to a permitted LDAP group; the client trusts the source certificate; the source has a protected LDAP connection and local role mapping; the object policy is published.

**Main scenario:**

1. **User** selects a permitted connection in the analytical client and starts an operation.
2. **Analytical client** establishes a TLS connection to the selected engine or store and sends user credentials over the protected channel.
3. **Target engine or store** performs an LDAP bind as the user and requests group attributes when the technology supports group mapping.
4. **LDAP Service** verifies the credentials and returns the bind result and requested membership attributes.
5. **Target engine or store** maps the user or LDAP groups to local roles and authorizes the operation on the internal object.
6. **Apache Ranger** applies Trino catalog, schema, table, column permissions, a row filter, a column mask.
7. **Target engine or store** performs the permitted operation and returns the result to the analytical client.
8. **Analytical client** displays the result to the user and records the request identifier.

**Alternative scenarios:**

- **LDAP Service** returns a denial for invalid credentials, a blocked entry or missing membership.
- **Target engine or store** returns a denial when the local role or object permission is absent.
- **Apache Ranger** denies the operation or transforms the result under the row filter and column mask.

**Postconditions:** the source performs the operation within the local role; the audit record contains the user, source, object, operation, outcome.

**Technology and role applicability.** Data Engineer, Data Analyst, Data Scientist use SQL Web Client with Trino and ClickHouse. Trino Coordinator performs [LDAP authentication](https://trino.io/docs/current/security/ldap.html); [Apache Ranger](https://trino.io/docs/current/security/ranger-access-control.html) applies object policies, row filters, column masks. ClickHouse performs LDAP bind and maps groups to local roles through its [LDAP external user directory](https://clickhouse.com/docs/concepts/features/security/external-authenticators/ldap).

Data Scientist uses Jupyter Notebooks with Trino, ClickHouse, OpenSearch, Neo4j, MongoDB, S3 Sandbox. Data Engineer and Data Scientist use Graph Web Client. Data Engineer, Data Scientist, MLOps Engineer, AI Engineer use Object Storage Web Client. AI Engineer uses Search & RAG Web Client. The OpenSearch Security plugin performs [LDAP authentication and authorization](https://docs.opensearch.org/latest/security/authentication-backends/ldap/) and maps LDAP groups to backend roles. MinIO issues temporary S3 credentials through [AssumeRoleWithLDAPIdentity](https://github.com/minio/minio/blob/master/docs/sts/ldap.md); policies then restrict the bucket, prefix, object. PostgreSQL performs an [LDAP bind](https://www.postgresql.org/docs/current/auth-ldap.html), then applies privileges of a pre-created database role.

For the open-source Neo4j deployment, Graph Web Client or JupyterHub applies the user's LDAP identity through Keycloak Federation; Graph Marts API connects to the graph database through a constrained technical account. The documented direct Neo4j LDAP provider belongs to [Enterprise Edition](https://neo4j.com/docs/operations-manual/current/authentication-authorization/ldap-integration/). For MongoDB Sandbox, JupyterHub similarly authenticates the user through Keycloak and LDAP; the notebook workload receives a scoped MongoDB account. The documented LDAP proxy is part of [MongoDB Enterprise](https://www.mongodb.com/docs/manual/core/security-ldap/).


### UC-05. AI-Agent Access on Its Own Behalf and on Behalf of a User

**Goal:** permit only assigned MCP capabilities for an AI agent and preserve a separate user-authorization decision during delegated work.

**Primary actors:** AI agent; User for delegated work.

**Participants:** Agent Runtime, MCP Server, `Capability Auth`, Agent RBAC database, `Tool Guard Middleware`, target MCP server, target platform service.

**Trigger:** the agent cycle selects a tool, resource or prompt for an owned or delegated task.

**Preconditions:** the agent workload has a valid internal certificate; its URI SAN contains a registered Agent ID; the Agent RBAC database contains an active capability profile; the user session has already been authenticated for delegated work; the MCP capability is published.

**Main scenario for agent-owned work — single RBAC:**

1. **AI agent** sends MCP Server the capability request, task context, internal mTLS certificate.
2. **MCP Server** verifies the certificate chain, lifetime, URI SAN, then creates a trusted Agent ID context.
3. **Capability Auth** queries the Agent RBAC database by Agent ID and capability identifier.
4. **Agent RBAC database** returns the active capability profile and invocation constraints.
5. **Capability Auth** returns an `allow/deny` decision and passes the Agent ID, capability, context, decision to Tool Guard Middleware.
6. **Tool Guard Middleware** executes the capability's input-validation chain.
7. **Target MCP server** invokes the permitted platform service.
8. **Target platform service** applies domain permissions to its resource and returns the result.
9. **Tool Guard Middleware** executes the result-validation chain.
10. **MCP Server** returns the permitted result to the agent and records the invocation audit event.

**Delegated-work extension — dual RBAC:**

1. **User** delegates a task to the personal AI agent in an already authenticated user session.
2. **Agent Runtime** associates the task with the verified `user_subject`, Agent ID, `task_id`, `session_id`, `correlation_id`.
3. **AI agent** sends MCP Server the capability request and separate user and agent contexts.
4. **Capability Auth** verifies the Agent ID and capability profile through the Agent RBAC database.
5. **Tool Guard Middleware** validates the input against the permitted scope of the delegated task.
6. **Target platform service** validates the user role, domain attributes, internal-object permission.
7. **Target MCP server** returns the result after positive agent and user decisions.
8. **MCP Server** records both contexts and returns the permitted result to the agent.

**Alternative scenarios:**

- **MCP Server** rejects the connection when the trust chain is invalid, the certificate has expired or the URI SAN is unregistered.
- **Capability Auth** returns `deny` when the Agent ID is absent, the mapping is suspended or the capability is outside the profile.
- **Tool Guard Middleware** terminates the invocation after failed input validation or blocks the result after failed output validation.
- **Target platform service** returns a domain denial when the operation falls outside the user role or context.

**Postconditions:** the agent receives only a permitted result; the audit record contains Agent ID, user subject for delegated work, capability, resource, decision, correlation data.

**Applicability.** This use case applies to AI Evolution Agent, DevOps AI Agent, Data Engineering AI Agent, Data Analyst AI Agent, Data Science AI Agent, MLOps AI Agent, AI Engineering AI Agent, Data Governance AI Agent, Business Analysis & Decision AI Agent, AI employees described in [MedIntegra AI Products](MedIntegra-AI-Products). Owner-to-agent pairs are defined in the subject, assignment, Agent RBAC tables.

### UC-06. External-Application Access with mTLS

**Goal:** provide an external application with a permitted API, stream or embedded AI assistant under a verified technical identity.

**Primary actor:** External application.

**Participants:** external-application backend, `L4–L7 Proxy / Gateway`, target Data Delivery Layer API, AI Automation Runtime, target platform component.

**Trigger:** the application backend calls a published platform route.

**Preconditions:** the application has a valid client certificate; the Gateway trusts the issuer and recognizes the URI SAN; the application role permits the route; a user access token is available for a user operation.

**Main scenario:**

1. **External-application backend** establishes an mTLS connection to L4–L7 Proxy / Gateway and presents its client certificate.
2. **L4–L7 Proxy / Gateway** verifies the trust chain, lifetime, revocation status, URI SAN, then maps them to the application's Subject ID and role under its certificate policy.
3. **External-application backend** sends the request and adds a user access token and domain context for a user operation.
4. **L4–L7 Proxy / Gateway** verifies the application role, route, method, quota, optional user access token.
5. **Target platform component** processes the permitted request under the policy of a Data Delivery API or embedded AI assistant.
6. **L4–L7 Proxy / Gateway** returns the response to the application backend and records the route result.
7. **External-application backend** returns the result to a mobile client, website or server-side consumer.

**Alternative scenarios:**

- **L4–L7 Proxy / Gateway** terminates the TLS handshake for an untrusted, expired or revoked certificate.
- **L4–L7 Proxy / Gateway** returns `403` when the route falls outside the application role or user context is missing for a user operation.
- **Target Data Delivery Layer API** returns a domain denial when the request exceeds the contract, consent, data product or permitted object.
- **AI Automation Runtime** returns a denial when the application calls an assistant outside its certificate profile.

**Postconditions:** the application receives only a permitted response; the audit record contains the application Subject ID, URI SAN, route, optional user subject, resource, outcome.

**Applicability.** mTLS is mandatory for Patient Application, Appointment Booking, Medical Marketplace, Telemedicine, Medical Documentation Management, Smart Device Health & Wellness, Corporate Client Workspace, Partner Workspace, Call Center & CRM, ML Customers. Every call from these applications to the Data Delivery Layer and every invocation of an embedded AI assistant uses a client certificate. In mobile and web scenarios, the certificate is held by the application backend.

### UC-07. Retrieving Public Keys through JWKS

**Goal:** maintain a current public-key set for local verification of user JWTs.

**Primary actor:** `L4–L7 Proxy / Gateway`.

**Participants:** `Identity Provider`, Gateway JWKS cache, `Telemetry Collector`.

**Trigger:** the refresh interval expires, the Gateway receives a JWT with an unknown `kid` or Keycloak rotates signing keys.

**Preconditions:** the JWKS endpoint is configured from OIDC discovery metadata; the Gateway trusts the Identity Provider TLS certificate; cache policy and timeouts are configured.

**Main scenario:**

1. **L4–L7 Proxy / Gateway** sends an HTTPS request to the Identity Provider JWKS endpoint.
2. **Identity Provider** returns the active and transitional realm public keys.
3. **L4–L7 Proxy / Gateway** validates the response and atomically refreshes the JWKS cache.
4. **L4–L7 Proxy / Gateway** selects a key by `kid` and verifies the user JWT signature.
5. **Telemetry Collector** records the refresh result and cache age.

**Alternative scenarios:**

- **L4–L7 Proxy / Gateway** retains the last valid cache within the permitted window during a short Identity Provider outage.
- **L4–L7 Proxy / Gateway** rejects a token with an unknown `kid` when a repeat JWKS retrieval returns no matching key.
- **Telemetry Collector** raises an alert for a stale cache, TLS error or prolonged endpoint outage.

**Postconditions:** the Gateway uses a current public-key set; refresh and failure events are available for monitoring.

### UC-08. Obtaining Development Access

**Goal:** provide a developer with governed IDE access to a personal AI agent and platform capabilities through MCP Server.

**Primary actor:** Developer.

**Participants:** IDE with AI integration, `Identity Provider`, `LDAP Service`, `L4–L7 Proxy / Gateway`, User AI Agent Runtime, personal AI agent, MCP Server, `Capability Auth`, Agent RBAC database, target MCP server, GitLab or another target development service.

**Trigger:** the developer opens a project and delegates a task that requires a platform capability to the personal agent.

**Preconditions:** the developer has an active LDAP role and project access; the IDE has an OIDC integration; the personal agent is deployed in User AI Agent Runtime; its certificate and Agent RBAC mapping are active; MCP capabilities are published.

**Main scenario:**

1. **Developer** starts the protected AI integration in the IDE and selects the personal agent.
2. **IDE** redirects the developer to Identity Provider through OIDC.
3. **Identity Provider** verifies the user through LDAP Service and issues a user access token for the client integration.
4. **IDE** opens a User AI Agent Runtime session through L4–L7 Proxy / Gateway with the user access token.
5. **L4–L7 Proxy / Gateway** verifies the token and proxies the request only to the agent instance assigned to the user.
6. **Developer** formulates the delegated task and confirms the permitted project scope.
7. **User AI Agent Runtime** associates the task with the verified user, Agent ID, project, session, correlation identifier.
8. **Personal AI agent** calls MCP Server through an internal mTLS connection.
9. **Capability Auth** verifies the Agent ID and requested capability through the Agent RBAC database.
10. **Target MCP server** calls GitLab or another development service within the user's project and the permitted MCP capability.
11. **GitLab or target development service** verifies user permission on the project and performs the operation.
12. **MCP Server** returns the result to the personal agent and records a user-agent audit event.
13. **Personal AI agent** returns the result through User AI Agent Runtime, Gateway, IDE to the developer.

**Alternative scenarios:**

- **L4–L7 Proxy / Gateway** denies access to the agent instance when the user role or owner binding does not match.
- **Capability Auth** denies an MCP capability absent from the agent capability profile.
- **GitLab or target development service** denies an operation outside the assigned project, branch or environment.
- **Developer** rejects an action that requires manual confirmation.
- **Personal AI agent** terminates the cancelled task without changing the resource and returns its status to the developer.

**Postconditions:** the developer receives a result or an explicit denial; every action is associated with the user, Agent ID, project, MCP capability, correlation identifier.

**Applicability.** DevOps Engineer, Data Engineer, Data Scientist, MLOps Engineer, AI Engineer perform the Developer role within their repositories, laboratory environments, specialized agents. Personal-agent operation is described in [C3 AI Agents & Assistans](C3-AI-Agents-&-Assistans); MCP validation is described in [C3 MCP Server](C3-MCP-Server).

## Security

### User Identity and Tokens

LDAP is the authoritative source of user accounts, groups, membership. Keycloak reads the directory over LDAP/TLS, applies user authentication flows, issues tokens with bounded lifetime, audience, scope. An `access token` is sent only over HTTPS. A trusted backend or protected client store holds the `refresh token` and sends it only to the Keycloak token endpoint. Revoking a user assignment removes LDAP membership, prevents new sessions, initiates revocation of active sessions.

### External-Application Identity

Every external-application backend presents a client certificate when calling the Gateway. The Gateway verifies the CA, lifetime, URI SAN, profile, revocation state. Secrets Management System or a protected backend key store holds the private key; the key is never transferred to a mobile application or browser. For a user operation, the application certificate and user access token are validated independently.

### AI-Agent Identity and Permissions

An agent workload receives a short-lived certificate from the internal CA. MCP Server derives Agent ID from the verified URI SAN; `Capability Auth` reads the capability profile from the Agent RBAC database. For a delegated operation, the target service separately verifies the user subject and domain permissions. Certificate identity, Agent RBAC, user role form independent control points linked by the correlation context.

### Fine-Grained Resource Protection

The Gateway applies `deny by default`, admits only declared methods and protocols, limits request rate, request size, execution time, network scope. Target services apply object-level RBAC or ABAC, row and column policies, masking, S3 policy, Kafka ACL, key namespace, computational-service scope, MCP capability. Verified identity headers are created only by a trusted component; the Gateway removes matching untrusted request headers before proxying.

### Secrets, Certificates and Changes

Secrets Management System stores private keys, bind-account passwords, trust chains, certificate profiles. Keycloak key rotation retains a transitional JWKS set. Certificate rotation supports controlled overlap; revocation immediately blocks the profile and URI SAN. Changes to LDAP, Keycloak, Gateway, Agent RBAC, domain policies pass approval, positive and negative testing, audit.

## Monitoring and Logging

The Gateway publishes metrics for requests, TLS handshakes, JWT validation, RBAC denials, latency, upstream errors, then sends structured access logs and traces to Telemetry Collector. MCP Server adds Agent ID, capability, user subject for delegated work, Capability Auth decision, Tool Guard Middleware result. Target services record the object-level decision: catalog and table, index, bucket, topic, key, model or another protected object.

The external Logging and Monitoring Service correlates events by `correlation_id`, builds dashboards and alerts, supports investigations. Alerts cover repeated failed authentication, anomalous `aud`, unknown `kid`, expiring certificates, requests to prohibited routes, Agent RBAC denials, quota violations, broken traces. Logs exclude passwords, tokens, private keys, complete medical documents, values of masked fields.

## Related Materials

- [C3 Data Delivery Layer](C3-Data-Delivery-Layer) — APIs and protocols for production data delivery.
- [C3 Analytical Tools Layer](C3-Analytical-Tools-Layer) — user analytical clients and sandboxes.
- [C3 Data & AI Lab](C3-Data-&-AI-Lab) — development, testing, delivery access.
- [C3 Orchestration Layer](C3-Orchestration-Layer) — production-run management.
- [C3 Artificial Intelligence Layer](C3-Artificial-Intelligence-Layer) — platform AI components and integration boundaries.
- [C3 MCP Server](C3-MCP-Server) — Capability Auth, Agent RBAC, Tool Guard Middleware.
- [C3 AI Agents & Assistans](C3-AI-Agents-&-Assistans) — personal agents and embedded assistants.
- [MedIntegra AI Products](MedIntegra-AI-Products) — specialized agents, assistants, MedIntegra AI Enterprise.

## Conclusion

The Access Layer unifies external requests under a verifiable model: a user is authenticated through LDAP and Keycloak, an application through mTLS, an agent through an internal certificate and Agent RBAC. The Gateway controls the published route; the target component controls the domain operation and internal object. This architecture provides consistent admission rules, explicit component responsibilities, fine-grained data access, end-to-end audit for user, integration, agent actions.

## Diagram Objects

| #  | Code     | Name                                  | Type                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | -------- | ------------------------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 3        | Enterprise Data, ML and AI Platform   | Software System         | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities.                                                                                                                                                                                                                                                                          | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2  | 3.1      | Metadata Layer                        | Container               | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata.                                                                                                                                                                                                                                                                                                                | DataHub                                                                                                                                                                                                                                                                                                                                             |
| 3  | 3.1.1    | DataHub Services                      | Container               | Provides UI, API, metadata graph, ingestion, actions, search, lineage, semantic search, storage, and processing of metadata events.                                                                                                                                                                                                                                                                                                                            | DataHub, OpenSearch, Neo4j, Kafka, PostgreSQL                                                                                                                                                                                                                                                                                                       |
| 4  | 3.1.1.2  | Generalized Metadata Service (GMS)    | Component               | Stores metadata aspects, applies metadata changes, emits MCLs, serves metadata, search and graph queries.                                                                                                                                                                                                                                                                                                                                                      | Java, Spring Boot, Rest.li, GraphQL, OpenAPI, Apache Kafka Client, OpenAI REST Client                                                                                                                                                                                                                                                               |
| 5  | 3.1.1.6  | DatHub Frontend                       | Component               | Provides web UI for metadata search, discovery, lineage visualization, governance workflows and metadata management.                                                                                                                                                                                                                                                                                                                                           | React, TypeScript                                                                                                                                                                                                                                                                                                                                   |
| 6  | 3.5      | Data Marts Layer                      | Container               | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption.                                                                                                                                                                                                                                                                                                                      | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger                                                                                                                                                                                       |
| 7  | 3.5.2    | Apache Ranger                         | Component               | Manages access to data mart catalogs, schemas, tables, rows, and columns through Trino; applies RBAC/ABAC policies, row filtering, column masking, and audit.                                                                                                                                                                                                                                                                                                  | Apache Ranger, Trino Ranger Plugin                                                                                                                                                                                                                                                                                                                  |
| 8  | 3.6      | Telemetry Collector                   | Container               | Collects logs and telemetry events from platform components, normalizes them, enriches them with technical attributes, and sends them to the log storage system.                                                                                                                                                                                                                                                                                               | OpenTelemetry Collector                                                                                                                                                                                                                                                                                                                             |
| 9  | 3.7      | Artificial Intelligence Layer         | Container               | Provides secure production runtime for adaptive enterprise agents, AI workflows, ML/DL/LLM services, controlled MCP access, isolated execution contexts, protected session credentials, dual-context RBAC, pre-validation and post-validation chains.                                                                                                                                                                                                          | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models                                                                                                                                                                                                                                                                                    |
| 10 | 3.7.2    | Enterprise AI Agents Runtime          | Container               | Runs adaptive, self-learning, specialized enterprise AI agents.                                                                                                                                                                                                                                                                                                                                                                                                | Hermes, Paperclip                                                                                                                                                                                                                                                                                                                                   |
| 11 | 3.7.2.2  | AI Enterprise                         | Component               | Organizes AI agents into roles, teams and reporting structures, manages enterprise goals, work allocation, coordination, execution status and accumulated results.                                                                                                                                                                                                                                                                                             | paperclipai/paperclip                                                                                                                                                                                                                                                                                                                               |
| 12 | 3.7.2.4  | AI Evolution Agent                    | Component               | Analyzes User Memory, Agent Memory, Interaction History, Base Skills, Shared Skills, User Skills, Knowledge Base and Evolution records, extracts and consolidates facts, maintains the Knowledge Base, improves memory quality, creates and updates Shared Skills, prepares changes to Base Skills, records evolution evidence, proposals, evaluations and promotion history.                                                                                  | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 13 | 3.7.2.P1 | DevOps AI Agent                       | Component               | Automates infrastructure provisioning, CI/CD, deployment, observability, incident analysis and operational remediation.                                                                                                                                                                                                                                                                                                                                        | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 14 | 3.7.2.P2 | Data Engineering AI Agent             | Component               | Designs, develops, tests and operates data ingestion, transformation, orchestration and data quality pipelines.                                                                                                                                                                                                                                                                                                                                                | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 15 | 3.7.2.P3 | Data Analyst AI Agent                 | Component               | Explores data, generates queries, calculates metrics, prepares analytical reports and visualizations.                                                                                                                                                                                                                                                                                                                                                          | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 16 | 3.7.2.P4 | Data Science AI Agent                 | Component               | Performs data research, feature engineering, statistical analysis, model experimentation and model evaluation.                                                                                                                                                                                                                                                                                                                                                 | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 17 | 3.7.2.P5 | MLOps AI Agent                        | Component               | Packages, versions, deploys and monitors ML models and computational services, manages model pipelines and artifacts.                                                                                                                                                                                                                                                                                                                                          | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 18 | 3.7.2.P6 | AI Engineering AI Agent               | Component               | Develops, tests and integrates AI agents, assistants, MCP capabilities, prompts and AI workflows.                                                                                                                                                                                                                                                                                                                                                              | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 19 | 3.7.2.P7 | Data Governance AI Agent              | Component               | Manages metadata, lineage, data quality, ownership, classification, policies and governance controls.                                                                                                                                                                                                                                                                                                                                                          | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 20 | 3.7.2.P8 | Business Analysis & Decision AI Agent | Component               | Analyzes business processes and performance, prepares requirements, scenarios, recommendations and decision-support materials.                                                                                                                                                                                                                                                                                                                                 | NousResearch/hermes-agent, K8s                                                                                                                                                                                                                                                                                                                      |
| 21 | 3.7.3    | AI Automation Runtime                 | Container               | Provides AI pipelines and automations, AI assistants embedded in business applications.                                                                                                                                                                                                                                                                                                                                                                        | n8n, Supabase                                                                                                                                                                                                                                                                                                                                       |
| 22 | 3.7.3.P1 | Patient AI Assistant                  | Component               | An embeddable assistant that provides personalized health information and recommendations in Patient Application, supports doctor and service selection in Appointment Booking, interprets health indicators in Smart Device Health & Wellness, explains medical documents and test results in Medical Documentation Management, prepares consultation context in Telemedicine, helps select and order services, products and packages in Medical Marketplace. | n8n workflow                                                                                                                                                                                                                                                                                                                                        |
| 23 | 3.7.3.P2 | Doctor AI Assistant                   | Component               | An embeddable assistant that prepares patient context, medical documents and consultation summaries in Telemedicine, helps review patient profiles, schedules, documents and consultation information in Partner Workspace.                                                                                                                                                                                                                                    | n8n workflow                                                                                                                                                                                                                                                                                                                                        |
| 24 | 3.7.3.P3 | Partner AI Assistant                  | Component               | An embeddable assistant that provides partner profiles, ratings, demand metrics and recommendations in Partner Workspace, helps healthcare providers manage service offers, analyze demand and improve marketplace operations in Medical Marketplace.                                                                                                                                                                                                          | n8n workflow                                                                                                                                                                                                                                                                                                                                        |
| 25 | 3.7.3.P4 | Corporate Client AI Assistant         | Component               | An embeddable assistant that explains healthcare program data, limits, SLAs, reconciliations and reports in Corporate Client Workspace, helping corporate clients monitor employee healthcare services.                                                                                                                                                                                                                                                        | n8n workflow                                                                                                                                                                                                                                                                                                                                        |
| 26 | 3.7.3.P5 | Marketer AI Assistant                 | Component               | An embeddable assistant that analyzes customer profiles, audiences, segments, campaigns and interaction metrics in Call Center & CRM, provides communication and promotion recommendations.                                                                                                                                                                                                                                                                    | n8n workflow                                                                                                                                                                                                                                                                                                                                        |
| 27 | 3.7.3.P6 | Call Center Operator AI Assistant     | Component               | An embeddable assistant that provides customer profiles and contact history, summarizes communications, helps process requests and recommends responses in Call Center & CRM.                                                                                                                                                                                                                                                                                  | n8n workflow                                                                                                                                                                                                                                                                                                                                        |
| 28 | 3.7.5    | Computational Services Runtime        | Component               | Hosts, executes, proxies  ML/DL/LLM/deterministic services.                                                                                                                                                                                                                                                                                                                                                                                                    | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy                                                                                                                                                                                                                                                                                                       |
| 29 | 3.7.5.1  | Inference REST Proxy                  | Component               | Provides REST access to inference request and response topics for clients without native Kafka protocol.                                                                                                                                                                                                                                                                                                                                                       | Confluent REST Proxy                                                                                                                                                                                                                                                                                                                                |
| 30 | 3.7.5.2  | Inference Topics                      | Component               | Stores request, response, error and dead-letter events for computational services execution.                                                                                                                                                                                                                                                                                                                                                                   | Kafka, Schema Registry                                                                                                                                                                                                                                                                                                                              |
| 31 | 3.8      | Data Delivery Layer                   | Container               | Provides reverse proxy APIs, cache access and streaming topics for controlled traffic, access and data delivery to consumer systems.                                                                                                                                                                                                                                                                                                                           | Envoy, Webdis, Kafka                                                                                                                                                                                                                                                                                                                                |
| 32 | 3.8.1    | Analytical Data Marts API             | Component               | Proxies requests to analytical marts.                                                                                                                                                                                                                                                                                                                                                                                                                          | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 33 | 3.8.2    | In-Memory Store API                   | Component               | Provides HTTP access to cache records.                                                                                                                                                                                                                                                                                                                                                                                                                         | Webdis                                                                                                                                                                                                                                                                                                                                              |
| 34 | 3.8.3    | Streaming Delivery Topics             | Component               | Store and deliver streaming data.                                                                                                                                                                                                                                                                                                                                                                                                                              | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 35 | 3.8.4    | Hot Marts API                         | Component               | Proxies requests to hot analytical data.                                                                                                                                                                                                                                                                                                                                                                                                                       | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 36 | 3.8.5    | Search & RAG API                      | Component               | Proxies requests to search and RAG context.                                                                                                                                                                                                                                                                                                                                                                                                                    | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 37 | 3.8.6    | Graph Marts API                       | Component               | Proxies requests to graph data.                                                                                                                                                                                                                                                                                                                                                                                                                                | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 38 | 3.8.7    | Secure File Store API                 | Component               | Proxies requests to files.                                                                                                                                                                                                                                                                                                                                                                                                                                     | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 39 | 3.9      | Analytical Tools Layer                | Container               | Provides tools for dashboards, SQL, notebooks, graph analysis, search and object storage browsing.                                                                                                                                                                                                                                                                                                                                                             | Apache Superset, CloudBeaver, JupyterHub, Neo4j Browser, OpenSearch Dashboards, OpenMaxIO Object Browser                                                                                                                                                                                                                                            |
| 40 | 3.9.1    | Business Intelligence                 | Component               | Provides dashboards, reports, metrics and OLAP analysis.                                                                                                                                                                                                                                                                                                                                                                                                       | Apache Superset                                                                                                                                                                                                                                                                                                                                     |
| 41 | 3.9.2    | SQL Web Client                        | Component               | Provides browser-based SQL querying and data exploration.                                                                                                                                                                                                                                                                                                                                                                                                      | CloudBeaver                                                                                                                                                                                                                                                                                                                                         |
| 42 | 3.9.3    | Jupyter Notebooks                     | Component               | Provides notebook-based interactive analysis.                                                                                                                                                                                                                                                                                                                                                                                                                  | JupyterHub                                                                                                                                                                                                                                                                                                                                          |
| 43 | 3.9.4    | Search & RAG Web Client               | Component               | Provides search, index inspection and RAG context analysis.                                                                                                                                                                                                                                                                                                                                                                                                    | OpenSearch Dashboards                                                                                                                                                                                                                                                                                                                               |
| 44 | 3.9.5    | Graph Web Client                      | Component               | Provides graph analytics and visualization.                                                                                                                                                                                                                                                                                                                                                                                                                    | Neo4j Browser                                                                                                                                                                                                                                                                                                                                       |
| 45 | 3.9.6    | Object Storage Web Client             | Component               | Provides object storage access and operations.                                                                                                                                                                                                                                                                                                                                                                                                                 | OpenMaxIO Object Browser                                                                                                                                                                                                                                                                                                                            |
| 46 | 3.10     | Data & AI Lab                         | Container               | Provides DE/ML/AI lifecycles.                                                                                                                                                                                                                                                                                                                                                                                                                                  | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks                                                                                                                                                                                                                                                        |
| 47 | 3.10.1   | User ETL                              | Component               | Loads data from production layers into sandboxes.                                                                                                                                                                                                                                                                                                                                                                                                              | Apache NiFi                                                                                                                                                                                                                                                                                                                                         |
| 48 | 3.10.2   | ML Factory                            | Component               | Provides the ML lifecycle.                                                                                                                                                                                                                                                                                                                                                                                                                                     | ClearML, AutoGluon, ML/DL/LLM frameworks                                                                                                                                                                                                                                                                                                            |
| 49 | 3.10.3   | AI Factory                            | Component               | Provides development and testing of AI agents, MCP prompts, resources, tools, skills, and n8n workflows.                                                                                                                                                                                                                                                                                                                                                       | n8n, MCP, Python, Hermes, Paperclip, FastAPI                                                                                                                                                                                                                                                                                                        |
| 50 | 3.10.6   | DE Runtime                            | Component               | Provides development and testing of data pipelines.                                                                                                                                                                                                                                                                                                                                                                                                            | Dagster, dbt, dlt, Python                                                                                                                                                                                                                                                                                                                           |
| 51 | 3.10.7   | Gitlab                                | Component               | Store research, model, and data pipeline repositories;  provide change management, review, CI/CD configurations, and artifact publishing.                                                                                                                                                                                                                                                                                                                      | GitLab, Git,  CI/CD, Container Registry                                                                                                                                                                                                                                                                                                             |
| 52 | 3.11     | Orchestration Layer                   | Container               | Manages triggering, scheduling, monitoring, execution of data pipelines, dbt models, dlt pipelines, assets, jobs, sensors and orchestration code synchronization.                                                                                                                                                                                                                                                                                              | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python                                                                                                                                                                                                                                                                                                |
| 53 | 3.11.1   | Orchestrator                          | Component               | Orchestrates data platform workflows and job execution.                                                                                                                                                                                                                                                                                                                                                                                                        | Dagster                                                                                                                                                                                                                                                                                                                                             |
| 54 | 3.12     | Access Layer                          | Container               | Provides a unified entry point to platform services and controls network access.                                                                                                                                                                                                                                                                                                                                                                               | L4–L7 Proxy / Gateway                                                                                                                                                                                                                                                                                                                               |
| 55 | 3.12.1   | L4–L7 Proxy / Gateway                 | Container               | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation.                                                                                                                                                                                                                                                                                                                                 | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT                                                                                                                                                                                                                                                                 |
| 56 | 4        | Logging and Monitoring Service        | External Container      | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                                                                                                                                                                                                                                                                                                 | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 57 | 4.1      | Logs Storage                          | External System         | Stores logs from platform components for search, analysis, and event investigation.                                                                                                                                                                                                                                                                                                                                                                            | OpenSearch                                                                                                                                                                                                                                                                                                                                          |
| 58 | 4.2      | Logs Dashboards                       | External System         | Provides an interface for searching, filtering, analyzing logs.                                                                                                                                                                                                                                                                                                                                                                                                | OpenSearch Dashboards                                                                                                                                                                                                                                                                                                                               |
| 59 | 4.3      | Metrics Monitoring                    | External System         | Collects platform component metrics through metrics endpoints and provides data for monitoring and alerting.                                                                                                                                                                                                                                                                                                                                                   | Prometheus                                                                                                                                                                                                                                                                                                                                          |
| 60 | 4.4      | Monitoring Dashboards                 | External System         | Provides dashboards for analyzing Prometheus metrics, component health, technical indicators, and platform alerts.                                                                                                                                                                                                                                                                                                                                             | Grafana                                                                                                                                                                                                                                                                                                                                             |
| 61 | 5        | LDAP Service                          | External System         | Stores user accounts, groups, and organizational structure; used for SSO and authentication in platform services and storage systems.                                                                                                                                                                                                                                                                                                                          | OpenLDAP                                                                                                                                                                                                                                                                                                                                            |
| 62 | 6        | Identity Provider                     | External System         | Authenticates users, uses accounts, groups, and roles from LDAP, and issues identity tokens for access to platform services.                                                                                                                                                                                                                                                                                                                                   | Keycloak                                                                                                                                                                                                                                                                                                                                            |
| 63 | 7        | Users                                 | Container               | Directly or indirectly use data and artificial intelligence services.                                                                                                                                                                                                                                                                                                                                                                                          | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 64 | 7.1      | DevOps Engineer                       | Person                  | Administers platform infrastructure, access, configurations, deployment, monitoring, and operational processes.                                                                                                                                                                                                                                                                                                                                                | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 65 | 7.2      | Data Engineer                         | Person                  | Develops, tests, and maintains ingestion, data pipelines, dbt models, dlt loaders, and orchestration code.                                                                                                                                                                                                                                                                                                                                                     | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 66 | 7.3      | Data Analyst                          | Person                  | Analyzes data, executes SQL, builds reports, and validates data marts, metrics, and analytical slices.                                                                                                                                                                                                                                                                                                                                                         | Uses Browser                                                                                                                                                                                                                                                                                                                                        |
| 67 | 7.4      | Data Scientist                        | Person                  | Prepares datasets, performs EDA, experiments, feature engineering, trains and evaluates models.                                                                                                                                                                                                                                                                                                                                                                | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 68 | 7.5      | MLOps Engineer                        | Person                  | Prepares models for deployment, manages artifacts, serving endpoints, monitoring, and the ML lifecycle.                                                                                                                                                                                                                                                                                                                                                        | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 69 | 7.6      | AI Engineer                           | Person                  | Develops and tests AI agents/assistents, MCP prompts, resources, tools, skills, and n8n workflows.                                                                                                                                                                                                                                                                                                                                                             | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 70 | 7.7      | Data Steward                          | Person                  | Manages metadata, glossary, ownership, domains, documentation, data quality, and governance context.                                                                                                                                                                                                                                                                                                                                                           | Uses Browser                                                                                                                                                                                                                                                                                                                                        |
| 71 | 7.8      | Business User                         | Person                  | Uses dashboards, reports, analytical views, and AI assistants for business analysis and decision-making.                                                                                                                                                                                                                                                                                                                                                       | Uses Browser                                                                                                                                                                                                                                                                                                                                        |
| 72 | 7.9      | AI Enterprise Owner                   | Person                  | Manages the AI enterprise through Paperclip, sets goals, oversees agents and approves critical actions.                                                                                                                                                                                                                                                                                                                                                        | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 73 | 7.10     | AI Evolution Owner                    | Person                  | Manages AI Evolution Agents, reviews their findings and approves changes to memory, skills and knowledge.                                                                                                                                                                                                                                                                                                                                                      | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 74 | 7.11     | Patient                               | External service person | Receives healthcare services.                                                                                                                                                                                                                                                                                                                                                                                                                                  | Uses Browser, Mobile App                                                                                                                                                                                                                                                                                                                            |
| 75 | 7.12     | Doctor                                | External service person | Provides healthcare services.                                                                                                                                                                                                                                                                                                                                                                                                                                  | Uses Browser, Mobile App                                                                                                                                                                                                                                                                                                                            |
| 76 | 7.13     | Partner                               | External service person | Provides resources for healthcare service delivery.                                                                                                                                                                                                                                                                                                                                                                                                            | Uses Browser, Mobile App                                                                                                                                                                                                                                                                                                                            |
| 77 | 7.14     | Corporate Client                      | External service person | Procures and pays for healthcare programs for its employees.                                                                                                                                                                                                                                                                                                                                                                                                   | Uses Browser, Mobile App                                                                                                                                                                                                                                                                                                                            |
| 78 | 7.15     | Marketer                              | External service person | Researches market, audiences, competitors, manages promotion, communications.                                                                                                                                                                                                                                                                                                                                                                                  | Uses Browser, Mobile App                                                                                                                                                                                                                                                                                                                            |
| 79 | 7.16     | Call Center Operator                  | External service person | Handles inbound and outbound communications with patients and clients, provides operational support.                                                                                                                                                                                                                                                                                                                                                           | Uses Browser, Mobile App                                                                                                                                                                                                                                                                                                                            |
| 80 | 7.17     | Other User                            | External service person | Use company services to perform other business functions not represented as separate users.                                                                                                                                                                                                                                                                                                                                                                    | Uses Browser, Mobile App and e.t.                                                                                                                                                                                                                                                                                                                   |
| 81 | 8        | Patient Application                   | External System         | Serves the patient web and mobile application, with embedded Patient AI Assistant support.                                                                                                                                                                                                                                                                                                                                                                     | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client                                                                                                                                                                                                                                                                     |
| 82 | 9        | Appointment Booking                   | External System         | Provides scheduling for medical services, specialists, diagnostic procedures, with embedded Patient AI Assistant support.                                                                                                                                                                                                                                                                                                                                      | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client                                                                                                                                                                                                                                                                     |
| 83 | 10       | Medical Marketplace                   | External System         | Supports sales, catalog management, recommendations, order placement, seller assistance for medical services, products, service packages, laboratory tests, with embedded Patient AI Assistant, Partner AI Assistant support.                                                                                                                                                                                                                                  | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client                                                                                                                                                                                                                                                                     |
| 84 | 11       | Telemedicine                          | External System         | Provides online medical consultations, with embedded Doctor AI Assistant, Patient AI Assistant support.                                                                                                                                                                                                                                                                                                                                                        | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client                                                                                                                                                                                                                                                                     |
| 85 | 12       | Medical Documentation Management      | External System         | Provides patient medical history, documents, medical reports, lab test results, with embedded Patient AI Assistant support.                                                                                                                                                                                                                                                                                                                                    | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client                                                                                                                                                                                                                                                                     |
| 86 | 13       | Smart Device Health & Wellness        | External System         | Performs smart device-based health monitoring and recommendations, with embedded Patient AI Assistant support.                                                                                                                                                                                                                                                                                                                                                 | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client                                                                                                                                                                                                                                                                     |
| 87 | 14       | Corporate Client Workspace            | External System         | Provides corporate reporting on programs, limits, SLAs, reconciliations, with embedded Corporate Client AI Assistant support.                                                                                                                                                                                                                                                                                                                                  | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client                                                                                                                                                                                                                                                                     |
| 88 | 15       | Partner Workspace                     | External System         | Workspace for clinics and their personnel, with embedded Doctor AI Assistant, Pаrtner AI Assistant support.                                                                                                                                                                                                                                                                                                                                                    | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client                                                                                                                                                                                                                                                                     |
| 89 | 16       | Call Center & CRM                     | External System         | Analytical CRM and contact center with embedded Marketer AI Assistant, Call Center Operator AI Assistant support.                                                                                                                                                                                                                                                                                                                                              | REST API Client, Kafka Consumer/Producer, OpenSearch Client, ClickHouse Client, HTTPS Client                                                                                                                                                                                                                                                        |
| 90 | 17       | Secrets Management System             | External System         | Manages secrets, certificates, and credentials.                                                                                                                                                                                                                                                                                                                                                                                                                | HashiCorp Vault                                                                                                                                                                                                                                                                                                                                     |
| 91 | PMLC     | ML Customers                          | External System         | Uses Computational Services to obtain forecasts or enrich data.                                                                                                                                                                                                                                                                                                                                                                                                | Frontend Services, Backend Services                                                                                                                                                                                                                                                                                                                 |

## Diagram Relationships

| #  | Relation codes | Source code | Source object                       | Target code | Target object                         | Description                                                                                                                                                                                                                            | Technology                                                                 |
| -- | -------------- | ----------- | ----------------------------------- | ----------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 1  | 5              | 3           | Enterprise Data, ML and AI Platform | 17          | Secrets Management System             | Retrieval of access secrets for platform services                                                                                                                                                                                      | Vault API / HTTPS                                                          |
| 2  | 6              | 3           | Enterprise Data, ML and AI Platform | 3.6         | Telemetry Collector                   | Sending logs and telemetry events from platform components                                                                                                                                                                             | OTLP / HTTP, OTLP / gRPC                                                   |
| 3  | 7              | 3           | Enterprise Data, ML and AI Platform | 5           | LDAP Service                          | Retrieval of user accounts, groups and user attributes for authentication and authorization in platform services and storage systems                                                                                                   | LDAP / TLS                                                                 |
| 4  | 8              | 3           | Enterprise Data, ML and AI Platform | 6           | Identity Provider                     | Retrieval of public keys for JWT validation                                                                                                                                                                                            | JWKS / HTTPS                                                               |
| 5  | 67             | 3.6         | Telemetry Collector                 | 4           | Logging and Monitoring Service        | Sending logs from jobs, runtime environments, and platform components                                                                                                                                                                  | OpenSearch Bulk API / HTTPS                                                |
| 6  | 112            | 3.12.1      | L4–L7 Proxy / Gateway               | 3           | Enterprise Data, ML and AI Platform   | Requests to platform component metrics endpoints for retrieving technical metrics and servce status                                                                                                                                    | HTTPS, Prometheus scrape / HTTPS                                           |
| 7  | 113            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.5.2       | Apache Ranger                         | Requests to UI and API for managing access policies, masking, row-level filtering                                                                                                                                                      | HTTPS, REST API / HTTPS                                                    |
| 8  | 114.P1         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.2     | AI Enterprise                         | Proxies requests to access AI Enterprise UI and API, send user messages and receive service responses                                                                                                                                  | HTTPS, WebSocket                                                           |
| 9  | 114.P2         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.4     | AI Evolution Agent                    | Proxies requests to access AI Evolution Agent UI and API, send user messages and receive agent responses                                                                                                                               | HTTPS, WebSocket, SSH, mTLS                                                |
| 10 | 114.P3         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.P1    | DevOps AI Agent                       | Proxies requests to access DevOps AI Agent UI and API, send user messages and receive agent responses                                                                                                                                  | HTTPS, WebSocket, SSH, mTLS                                                |
| 11 | 114.P4         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.P2    | Data Engineering AI Agent             | Proxies requests to access Data Engineering AI Agent UI and API, send user messages and receive agent responses                                                                                                                        | HTTPS, WebSocket, SSH, mTLS                                                |
| 12 | 114.P5         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.P3    | Data Analyst AI Agent                 | Proxies requests to access Data Analyst AI Agent UI and API, send user messages and receive agent responses                                                                                                                            | HTTPS, WebSocket, SSH, mTLS                                                |
| 13 | 114.P6         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.P4    | Data Science AI Agent                 | Proxies requests to access Data Science AI Agent UI and API, send user messages and receive agent responses                                                                                                                            | HTTPS, WebSocket, SSH, mTLS                                                |
| 14 | 114.P7         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.P5    | MLOps AI Agent                        | Proxies requests to access MLOps AI Agent UI and API, send user messages and receive agent responses                                                                                                                                   | HTTPS, WebSocket, SSH, mTLS                                                |
| 15 | 114.P8         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.P6    | AI Engineering AI Agent               | Proxies requests to access AI Engineering AI Agent UI and API, send user messages and receive agent responses                                                                                                                          | HTTPS, WebSocket, SSH, mTLS                                                |
| 16 | 114.P9         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.P7    | Data Governance AI Agent              | Proxies requests to access Data Governance AI Agent UI and API, send user messages and receive agent responses                                                                                                                         | HTTPS, WebSocket, SSH, mTLS                                                |
| 17 | 114.P10        | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.2.P8    | Business Analysis & Decision AI Agent | Proxies requests to access Business Analysis and Decision AI Agent UI and API, send user messages and receive agent responses                                                                                                          | HTTPS, WebSocket, SSH, mTLS                                                |
| 18 | 115.P1         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.3.P1    | Patient AI Assistant                  | Proxies Patient requests from Patient Application, Appointment Booking, Smart Device Health & Wellness, Medical Documentation Management, Telemedicine, Medical Marketplace services to the Patient AI Assistant API and API responses | HTTPS, WebSocket,  mTLS                                                    |
| 19 | 115.P2         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.3.P2    | Doctor AI Assistant                   | Proxies Doctor requests from Medical Documentation Management,  Telemedicine, Partner Workspace services to the Doctor AI Assistant API and assistant API responses                                                                    | HTTPS, WebSocket,  mTLS                                                    |
| 20 | 115.P3         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.3.P3    | Partner AI Assistant                  | Proxies Partner requests from Medical Marketplace, Partner Workspace servicesto the Partner AI Assistant API and assistant API responses                                                                                               | HTTPS, WebSocket,  mTLS                                                    |
| 21 | 115.P4         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.3.P4    | Corporate Client AI Assistant         | Proxies Corporate Client requests from Corporate Client Workspace service to the Corporate Client AI Assistant API and assistant API responses                                                                                         | HTTPS, WebSocket,  mTLS                                                    |
| 22 | 115.P5         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.3.P5    | Marketer AI Assistant                 | Proxies Marketer requests from Call Center & CRM service to the Marketer AI Assistant API  and assistant API responses                                                                                                                 | HTTPS, WebSocket,  mTLS                                                    |
| 23 | 115.P6         | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.3.P6    | Call Center Operator AI Assistant     | Proxies Call Center Operator requests from Call Center & CRM service to the Call Center Operator AI Assistant API and assistant API responses                                                                                          | HTTPS, WebSocket,  mTLS                                                    |
| 24 | 116.1          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.5.1     | Inference REST Proxy                  | Sends computation requests, receives computation responses                                                                                                                                                                             | REST API / HTTPS                                                           |
| 25 | 116.2          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.7.5.2     | Inference Topics                      | Publishes computation request events, consumes computation response events                                                                                                                                                             | Kafka protocol / TLS                                                       |
| 26 | 117.1          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.8.1       | Analytical Data Marts API             | Retrieves analytical data                                                                                                                                                                                                              | Trino Client Protocol / HTTPS                                              |
| 27 | 117.2          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.8.4       | Hot Marts API                         | Retrieves hot analytical data                                                                                                                                                                                                          | ClickHouse HTTP / HTTPS                                                    |
| 28 | 117.3          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.8.5       | Search & RAG API                      | Retrieves search and RAG data                                                                                                                                                                                                          | OpenSearch API / HTTPS                                                     |
| 29 | 117.4          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.8.6       | Graph Marts API                       | Retrieves graph data                                                                                                                                                                                                                   | Bolt / TLS                                                                 |
| 30 | 117.5          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.8.7       | Secure File Store API                 | Retrieves protected objects                                                                                                                                                                                                            | S3 API / HTTPS                                                             |
| 31 | 117.6          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.8.3       | Streaming Delivery Topics             | Comsumes enriched events                                                                                                                                                                                                               | Kafka protocol / TLS                                                       |
| 32 | 117.7          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.8.2       | In-Memory Store API                   | Retrieves cache records                                                                                                                                                                                                                | RESP/TLS                                                                   |
| 33 | 118.1          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.1       | Business Intelligence                 | Sends web UI and API requests, receives dashboards, chart data, query results and operation responses                                                                                                                                  | HTTPS, Superset REST API / HTTPS                                           |
| 34 | 118.2          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.2       | SQL Web Client                        | Sends web UI and API requests containing SQL queries and database operations, receives UI assets, query results, database metadata and operation responses                                                                             | HTTPS, CloudBeaver GraphQL API / HTTPS                                     |
| 35 | 118.3          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.3       | Jupyter Notebooks                     | Sends UI, API and interactive requests, receives notebook content, execution results and session streams                                                                                                                               | HTTPS, JupyterHub REST API / HTTPS, WebSocket / WSS                        |
| 36 | 118.4          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.4       | Search & RAG Web Client               | Sends UI and API requests for search, filtering and aggregation, receives matching documents, analytical results and visualizations                                                                                                    | HTTPS, OpenSearch Dashboards REST API / HTTPS                              |
| 37 | 118.5          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.5       | Graph Web Client                      | Sends UI requests and Cypher queries, receives graph data, query results and visualizations                                                                                                                                            | HTTPS, Neo4j Bolt / WSS                                                    |
| 38 | 118.6          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.6       | Object Storage Web Client             | Sends UI and API requests for browsing and managing buckets and objects, receives object lists, metadata, files and operation results                                                                                                  | HTTPS, OpenMaxIO REST API / HTTPS                                          |
| 39 | 119            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.2      | ML Factory                            | Запросы к ClearML UI и ML Factory APIs                                                                                                                                                                                                 | HTTPS, REST API / HTTPS                                                    |
| 40 | 120            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.3      | AI Factory                            | Запросы к n8n UI, AI-чатам, AI agent APIs и MCP-сервисам                                                                                                                                                                               | HTTPS, WebSocket, MCP Streamable HTTP / SSE                                |
| 41 | 121            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.7      | Gitlab                                | Запросы к GitLab UI, отправка и получение кода, CI/CD-метаданных и контейнерных образов                                                                                                                                                | HTTPS, Git HTTPS, Git SSH, OCI HTTPS                                       |
| 42 | 122            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.6      | DE Runtime                            | Запросы к Dagster UI и APIs dev/test-среды                                                                                                                                                                                             | HTTPS, GraphQL API / HTTPS, REST API / HTTPS                               |
| 43 | 123            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.1      | User ETL                              | Запросы к Apache NiFi UI и REST API                                                                                                                                                                                                    | HTTPS, REST API / HTTPS                                                    |
| 44 | 124.1          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.1.1.2     | Generalized Metadata Service (GMS)    | Retrieval and update of  metadata content through DataHub UI                                                                                                                                                                           | GraphQL API / HTTPS, REST API / HTTPS                                      |
| 45 | 124.2          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.1.1.6     | DatHub Frontend                       | Retrieval of DataHub UI                                                                                                                                                                                                                | HTTPS                                                                      |
| 46 | 125            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.11.1      | Orchestrator                          | Requests to Dagster UI and GraphQL API for managing orchestration                                                                                                                                                                      | HTTPS, GraphQL API / HTTPS                                                 |
| 47 | 126            | 3.12.1      | L4–L7 Proxy / Gateway               | 6           | Identity Provider                     | Retrieval of public keys for JWT validation                                                                                                                                                                                            | JWKS / HTTPS                                                               |
| 48 | 127            | 4.2         | Logs Dashboards                     | 4.1         | Logs Storage                          | Requests to search, filter, aggregate, and retrieve logs                                                                                                                                                                               | OpenSearch API / HTTPS                                                     |
| 49 | 128            | 4.3         | Monitoring Dashboards               | 4.4         | Metrics Monitoring                    | Requests to retrieve metrics, component status, technical indicators, and platform alerts                                                                                                                                              | Prometheus API / HTTPS                                                     |
| 50 | 129            | 4.4         | Metrics Monitoring                  | 3.12.1      | L4–L7 Proxy / Gateway                 | Requests for retrieving metrics and platfor component status                                                                                                                                                                           | Prometheus scrape / HTTPS                                                  |
| 51 | 130            | 6           | Identity Provider                   | 5           | LDAP Service                          | Retrieval of user accounts, groups and user attributes for SSO, authentication, and authorization                                                                                                                                      | LDAP / TLS                                                                 |
| 52 | 131            | 7           | Users                               | 6           | Identity Provider                     | User authentication and retrieval of identity tokens for access to platform services                                                                                                                                                   | OpenID Connect / HTTPS                                                     |
| 53 | 132            | 7.1         | DevOps Engineer                     | 3.12.1      | L4–L7 Proxy / Gateway                 | Data exchange with GitLab and access to production environment to deploy infrastructure and DevOps AI Agent for delegated DevOps work                                                                                                  | VPN, HTTPS, SSH                                                            |
| 54 | 133            | 7.1         | DevOps Engineer                     | 4.3         | Monitoring Dashboards                 | Retrieval of dashboard UI, metrics, component status, technical indicators and platform alerts                                                                                                                                         | HTTPS                                                                      |
| 55 | 134            | 7.1         | DevOps Engineer                     | 4.2         | Logs Dashboards                       | Retrieval of dashboard UI, search result and logs                                                                                                                                                                                      | HTTPS                                                                      |
| 56 | 135            | 7.2         | Data Engineer                       | 3.12.1      | L4–L7 Proxy / Gateway                 | Data exchange with GitLab, DE Environments, Dagster Control Plane, User ETL, ClickHouse UI, Schema Registry to develop and operate data pipelines,  Data Engineering AI Agent for delegated data engineering work                      | VPN, HTTPS, SSH                                                            |
| 57 | 136            | 7.3         | Data Analyst                        | 3.12.1      | L4–L7 Proxy / Gateway                 | Data exchange with Analytical Tools Layer to analyze  data and prepare reports, Data Analyst AI Agent for delegated analytical work                                                                                                    | VPN, HTTPS                                                                 |
| 58 | 137            | 7.4         | Data Scientist                      | 3.12.1      | L4–L7 Proxy / Gateway                 | Data exchange with Analytical Tools Layer to analyze data and  prototype models, Data Science AI Agent for delegated data science work                                                                                                 | VPN, HTTPS                                                                 |
| 59 | 138            | 7.5         | MLOps Engineer                      | 3.12.1      | L4–L7 Proxy / Gateway                 | Data exchange with ML Factory, GitLab, ML Services to train, deploy, serve, monitor models, MLOps AI Agent for delegated MLOps work                                                                                                    | VPN, HTTPS, SSH                                                            |
| 60 | 139            | 7.6         | AI Engineer                         | 3.12.1      | L4–L7 Proxy / Gateway                 | Data exchange with GitLab, AI Automation Environments, AI Factory to develop AI agents, MCP artifacts, AI workflows, AI Engineering AI Agent for delegated AI engineering work                                                         | VPN, HTTPS, SSH                                                            |
| 61 | 140            | 7.7         | Data Steward                        | 3.12.1      | L4–L7 Proxy / Gateway                 | Data exchange with DataHub Services to manage metadata, ownership, documentation,  data quality and governance, Data Governance AI Agent for delegated governance work                                                                 | VPN, HTTPS                                                                 |
| 62 | 141            | 7.8         | Business User                       | 3.12.1      | L4–L7 Proxy / Gateway                 | Data exchange with Business with Analytical Tools Layer to analyze business metrics and make decisions, Business Analysis and Decision AI Agent  for delegated business analysis and  decision support                                 | VPN, HTTPS                                                                 |
| 63 | 142            | 8           | Patient Application                 | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of patient and risk profiles, segments, scores, recommendations, AI assistent data                                                                                                                                           | REST API, S3 API, OpenSearch API, HTTPS, mTLS                              |
| 64 | 143            | 9           | Appointment Booking                 | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of doctor and clinic profiles, matching recommendations, AI assistent data                                                                                                                                                   | REST API, OpenSearch API, HTTPS, mTLS                                      |
| 65 | 144            | 10          | Medical Marketplace                 | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of medical commerce profiles, segments, scores, recommendations, AI assistent data                                                                                                                                           | REST API, S3 API, OpenSearch API, HTTPS, mTLS                              |
| 66 | 145            | 11          | Telemedicine                        | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of patient and doctor profiles, documents, consultation summaries,AI assistent data                                                                                                                                          | REST API, S3 API, OpenSearch API, HTTPS, mTLS                              |
| 67 | 146            | 12          | Medical Documentation Management    | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of digitized medical data, document summaries, OCR/parsing results, AI assistent data                                                                                                                                        | REST API, S3 API, OpenSearch API, HTTPS, mTLS                              |
| 68 | 147            | 13          | Smart Device Health & Wellness      | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of patient profiles, scores, alert scores, forecasts, monitoring  recommendations, AI assistent data                                                                                                                         | REST API, Kafka Protocol, OpenSearch API, HTTPS, mTLS                      |
| 69 | 148            | 14          | Corporate Client Workspace          | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of reports on corporate programs, limit usage, service SLAs, reconciliations, AI assistent data                                                                                                                              | REST API, HTTPS, mTLS                                                      |
| 70 | 149            | 15          | Partner Workspace                   | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of partner profiles, ratings, demand metrics, scores, recommendations, AI assistent data                                                                                                                                     | REST API, S3 API, OpenSearch API, HTTPS, mTLS                              |
| 71 | 150            | 16          | Call Center & CRM                   | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieval of CRM profiles, interaction summaries,  scores, segments, recommendations, AI assistent data                                                                                                                                | REST API, Kafka Protocol, OpenSearch API, ClickHouse HTTP API, HTTPS, mTLS |
| 72 | P1             | 7.9         | AI Enterprise Owner                 | 3.12.1      | L4–L7 Proxy / Gateway                 | Exchanges goals, tasks, business context, configuration, execution control, monitoring data, statuses and results for AI employee agents inside AI Enterprise                                                                          | VPN, HTTPS, WebSocket                                                      |
| 73 | P2             | 7.10        | AI Evolution Owner                  | 3.12.1      | L4–L7 Proxy / Gateway                 | Retrieves the Web UI, exchanges management commands,approval decisions, analysis results and execution status                                                                                                                          | VPN, HTTPS, Hermes API / HTTPS, WSS, SSH                                   |
| 74 | P3             | 7.11        | Patient                             | 8           | Patient Application                   | Exchanges patient profiles, risk profiles, segments, scores, recommendations, Patient AI Assistant data                                                                                                                                | HTTPS, WebSocket                                                           |
| 75 | P4             | 7.11        | Patient                             | 9           | Appointment Booking                   | Exchanges doctor profiles, clinic profiles, matching recommendations, Patient AI Assistant data                                                                                                                                        | HTTPS, WebSocket                                                           |
| 76 | P5             | 7.11        | Patient                             | 13          | Smart Device Health & Wellness        | Exchanges patient profiles, scores, alert scores, forecasts, monitoring recommendations, Patient AI Assistant data                                                                                                                     | HTTPS, WebSocket                                                           |
| 77 | P6             | 7.11        | Patient                             | 12          | Medical Documentation Management      | Exchanges digitized medical data, document summaries, OCR/parsing results, Patient AI Assistant data                                                                                                                                   | HTTPS, WebSocket                                                           |
| 78 | P7             | 7.11        | Patient                             | 11          | Telemedicine                          | Exchanges patient profiles, doctor profiles, documents, consultation summaries, Patient AI Assistant data                                                                                                                              | HTTPS, WebSocket                                                           |
| 79 | P8             | 7.11        | Patient                             | 10          | Medical Marketplace                   | Searches and orders services, service packages, laboratory tests, recommendations, Patient AI Assistant data                                                                                                                           | HTTPS, WebSocket                                                           |
| 80 | P9             | 7.12        | Doctor                              | 12          | Medical Documentation Management      | Exchanges digitized medical data, document summaries, OCR/parsing results, Doctor AI Assistant data                                                                                                                                    | HTTPS, WebSocket                                                           |
| 81 | P10            | 7.12        | Doctor                              | 11          | Telemedicine                          | Exchanges patient profiles, doctor profiles, documents, consultation summaries, Doctor AI Assistant data                                                                                                                               | HTTPS, WebSocket                                                           |
| 82 | P11            | 7.12        | Doctor                              | 15          | Partner Workspace                     | Exchanges doctor profile, clinic profile, appointment schedule, patient context, recommendations, Doctor AI Assistant data                                                                                                             | HTTPS, WebSocket                                                           |
| 83 | P12            | 7.13        | Partner                             | 15          | Partner Workspace                     | Exchanges partner profiles, ratings, demand metrics, scores, recommendations, Partner AI Assistant data                                                                                                                                | HTTPS, WebSocket                                                           |
| 84 | P13            | 7.13        | Partner                             | 10          | Medical Marketplace                   | Manages placement of service offers, catalog data, prices, availability, service packages, laboratory test offers, Partner AI Assistant data                                                                                           | HTTPS, WebSocket                                                           |
| 85 | P14            | 7.14        | Corporate Client                    | 14          | Corporate Client Workspace            | Exchanges corporate programs, limits, SLA, reconciliation, reporting, Corporate Client AI Assistant data                                                                                                                               | HTTPS, WebSocket                                                           |
| 86 | P15            | 7.15        | Marketer                            | 16          | Call Center & CRM                     | Exchanges audiences, segments, campaigns, communications, market and competitor insights, Marketer AI Assistant data                                                                                                                   | HTTPS, WebSocket                                                           |
| 87 | P16            | 7.16        | Call Center Operator                | 16          | Call Center & CRM                     | Exchanges customer profiles, contact history, inbound and outbound communications, requests, operator responses, Call Center Operator AI Assistant data                                                                                | HTTPS, WebSocket                                                           |
| 88 | P17            | 7.17        | Other User                          | PMLC        | ML Customers                          | Exchanges data with ML Customers services                                                                                                                                                                                              | HTTPS                                                                      |
| 89 | P18            | PMLC        | ML Customers                        | 3.12.1      | L4–L7 Proxy / Gateway                 | Requests to compution APIs and receiving compution API results                                                                                                                                                                         | REST API, HTTPS, Kafka Protocol, Mtls                                      |

---

<p align="center"><a href="C3-Orchestration-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Logging-&-Monitoring">Next →</a></p>
