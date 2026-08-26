<p align="right"><a href="Заключение">РУС</a></p>

The architecture of the Enterprise Data, ML and AI Platform in this portfolio begins with the [MedIntegra](MedIntegra-Case-and-Data,-ML-and-AI-Platform) business model, culminating in a production environment where data, analytics, models, AI assistants, AI agents operate as parts of one system. The healthcare domain serves as a substantive test of the architecture. It requires the simultaneous processing of transactional data, events, device telemetry, documents, images, relationships between persons and organizations, personal data, medical data, predictions, intervention outcomes. Its example therefore exposes architectural decisions required in other complex domains.

Within this model, the platform goes beyond a standalone data store, a set of analytical tools or a model execution environment. It serves as the company’s common technology foundation: it ingests data and maintains its history, builds data products, provides them to applications, specialists, performs ML and AI computations, supports digital workers, governs access, preserves the provenance of results, ensures operational observability. Value emerges through continuous movement from signal to interpretation, from interpretation to action, from action to a measured outcome.

## From Business Context to Component Architecture

The [C1 Platform Context Model](C1-Platform-Context-Model) defines the platform boundary, data sources, users, business applications, external infrastructure dependencies. The [C2 Platform Container Model](C2-Platform-Container-Model) reveals the internal separation of responsibilities across data ingestion, storage, processing, preparation, delivery, analytical tools, ML/AI, development, access, operations. The [C3 Overall Platform Component Model](C3-Overall-Platform-Component-Model) translates this separation into specific services, stores, runtimes, interfaces, relationships.

The C1–C3 sequence reflects the architecture design method itself. The system’s business position is established first, together with its responsibility, followed by major functional boundaries, then implementation through components plus integration contracts. Each detailed C3 model refines part of the overall model and the end-to-end data or computation path while preserving the purpose established at the higher levels.

Technology selection follows the same principle. The platform is built primarily on open-source solutions, using a specialized technology for each workload class. Apache Iceberg plus MinIO form an open foundation for storing tables plus objects; Trino provides distributed SQL access; Kafka supports event exchange; ClickHouse serves low-latency analytics; OpenSearch supports search plus vector retrieval; Neo4j provides graph projections; Redis serves precomputed data for ultra-fast reads; PostgreSQL stores transactional state for platform services. These specialized technologies are governed through common rules for delivery, access, metadata, operations.

## End-to-End Data Path

The [Data Ingestion Layer](C3-Data-Ingestion-Layer) accepts extracts from databases plus APIs in batch or incremental mode, CDC events, client telemetry, backend application events, external events, files. Each intake mode retains its own schema, technical position, delivery identifiers, reprocessing capability.

The [Data Landing Layer](C3-Data-Landing-Layer) creates the first persisted tabular area. CDC tables, incremental extracts, snapshots, mirror tables, service-generated datasets retain source semantics plus the technical context of ingestion. Manifests, idempotency rules, schema checks, rejection tables, Apache Iceberg maintenance integrate delivery validation plus recovery into normal operation. This layer is responsible for technical preparation; subsequent layers perform source integration plus business interpretation.

The [Data Core Layer](C3-Data-Core-Layer) transforms heterogeneous deliveries into a stable historical Data Vault 2.0 model. Raw Vault preserves business keys, relationships, attributes, history, data provenance; Business Vault centralizes versioned rules, derived relationships, calculated features, statuses, temporal structures. Dagster, dbt, AutomateDV, Trino, Apache Iceberg form a governed process in which a source change is localized within its ingestion contract, while a business rule change can be recalculated from the accumulated history.

The [Data Marts Layer](C3-Data-Marts-Layer) turns the core into products aligned with specific consumption modes. Dimensional models serve BI plus scheduled analytics; ClickHouse serves events plus operational indicators; OpenSearch serves search plus RAG; Neo4j serves relationships; Redis serves key-based reads; MinIO serves protected files; Kafka plus Flink serve streaming products. These projections are derived from the core plus events, allowing them to be rebuilt while the consistent historical model remains the source of truth.

The [Data Delivery Layer](C3-Data-Delivery-Layer) separates serving from data product computation plus storage. It publishes agreed interfaces, limits permitted operations, response size, request rate, concurrency, execution time, routes requests to a specialized store, returns an authorized result. This separation gives consumers dedicated serving capacity, preventing growth in user, application or agent demand from overloading calculation processes or internal storage structures. The [Analytical Tools Layer](C3-Analytical-Tools-Layer) uses these contracts for BI, interactive SQL, programmatic analysis, exploration of search, graphs, objects, keeping production data separate from isolated sandboxes.

The [Metadata Layer](C3-Metadata-Layer) accompanies the entire path. DataHub links sources, schemas, topics, Landing tables, Raw Vault objects, Business Vault objects, marts, indexes, graphs, files, models, jobs, interfaces, consumers. Technical objects acquire business meaning through domains, glossary terms, owners, classification, quality, data provenance. This context also serves automated consumers: DataHub MCP Server exposes a machine-readable catalog plus lineage relationships to AI agents, assistants.

## Profile 360 as a Test of Architectural Integrity

[Profile 360](C3-Data-Mart-Using-Profile-360-as-an-Example) shows how the platform’s shared capabilities converge in one data product. The model centers on the stable identity of a person or organization, bringing together roles, states, relationships, events, documents, consents, restrictions, calculated features, predictions, intervention plans, observed outcomes. Process facts become observations that update the profile, while the profile returns consistent segments, states, features to the processes.

The physical Profile 360 model consists of several projections. The historical analytical projection stores a reproducible time-based view; ClickHouse serves operational slices plus events; Redis provides fast key-based access; OpenSearch stores the search profile plus RAG context; Neo4j represents relationships plus paths; MinIO stores associated documents. These representations share identity, semantics, provenance while retaining their own grain, refresh latency, workload model.

The product role of Profile 360 is revealed through feedback. The platform observes the state of a person or organization, compares it with goals, norms, history, calculates a prediction, selects a permitted intervention, passes the action to an application, employee, partner or AI system, receives the actual outcome. The next decision incorporates this response. Profile value is therefore measured through incremental outcomes: completed services, retention, lower costs, reduced risks, better capacity utilization, improved patient journeys, better treatment outcomes.

Protection of medical data must extend across every derived representation. The [File Anonymization Service](C3-File-Anonymization-Service) creates a verifiable anonymized document copy through an event-driven sequence of recognition, PII/PHI detection, transformation, a second recognition pass, evaluation of residual findings. The [Search & RAG Builder](C3-Search-&-RAG-Builder) preserves document provenance plus fragment provenance, enforces access restrictions, removes the search record for the source together with related fragments, embeddings, entities, relationships after consent withdrawal. The complete product lifecycle is governed by consent status plus processing purpose, including delivery of the source file plus use of all derived data.

## AI as a Production Platform Function

The [Artificial Intelligence Layer](C3-Artificial-Intelligence-Layer) is built on governed data rather than alongside it. It combines agent-system state, agent runtimes, automation runtimes, federated access to platform capabilities, model inference, deterministic computations. AI results return to data products as predictions, classifications, embeddings, recommendations, other versioned features, making AI part of the overall cycle of data processing plus use.

The [MCP Server](C3-MCP-Server) creates a stable boundary between an agent and corporate capabilities. Federation combines tools, resources, prompts from specialized MCP servers, while namespaces preserve their origin. Capability Auth verifies the user’s permissions against the agent’s capability profile. Tool Guard Middleware executes separate validation chains for requests plus results. Agent Data Store holds user, agent, session memory, interaction history, the knowledge base, base, shared, user skills, access mappings, validation rules, evolution data. Agent code therefore remains a replaceable runtime implementation, while accumulated state remains centrally governed data.

The [Computational Services Runtime](C3-Computational-Services-Runtime) separates a computation consumer from any specific model or execution mode. LiteLLM Proxy unifies access to internal models plus external models, routes requests, applies input, streaming, output checks. Kafka supports long-running asynchronous computations; KEDA plus Kubernetes scale jobs with demand; ClearML links code, data, parameters, metrics, model artifacts, production deployment. The same mechanism serves data mart enrichment, RAG construction, external applications, MCP capabilities, agents’ base models.

[AI Agents & Assistants](C3-AI-Agents-&-Assistans) presents four levels of production use. A personal User Hermes Agent performs delegated work for a specific user, retaining continuity across sessions. An embedded assistant based on n8n plus Supabase operates within a specific business application through an explicit workflow. Paperclip plus Hermes form an AI Enterprise with goals, roles, tasks, budgets, approvals, specialized digital workers. AI Evolution Agent converts accumulated execution evidence into proposed changes to memory, the knowledge base, skills, evaluates them, submits them for approval, publishes an approved version, supports restoration of a stable state.

[MedIntegra AI Products](MedIntegra-AI-Products) connect these technical forms with business value. Assistants improve individual interactions involving patients, doctors, partners, corporate clients, marketers, operators. Personal agents increase the productivity of professional teams. AI Enterprise expands the unit of value from an answer or operation to coordinated work by a digital organization. The architecture supports increasing autonomy while retaining a goal owner, authority boundaries, critical-action approvals, result measurement, human intervention.

## Unified Engineering-to-Operations Lifecycle

The [Data & AI Lab](C3-Data-&-AI-Lab) unifies data, ML, AI development while maintaining the boundary between experimentation and production operations. Engineers and specialized AI agents work with minimized, masked project copies of data, isolated stores, Development Topics. GitLab links the task, code, independent review, tests, configuration, container image; ClearML extends this chain with data versions, experiments, metrics, model artifacts. DE Runtime, ML Factory, AI Factory apply one principle: development produces a verified version ready for controlled delivery.

The [Orchestration Layer](C3-Orchestration-Layer) turns an approved version into observable production execution. Dagster receives a specific code revision, defines dependencies, schedules, sensors, data partitions, jobs; Kubernetes runs dlt, dbt, AutomateDV, specialized services; DataHub receives asset metadata plus provenance information. Reruns, historical-range recalculations, rollbacks, downstream asset blocking rely on persisted state plus domain-level idempotency rather than manual reconstruction of the execution sequence.

The separation of lab execution from production execution completes the change lifecycle. Development creates code, a model, a workflow, an MCP capability, an agent, a skill, producing evidence of quality. CI/CD records the approved version, delivering it to the target environment. This version is applied by the orchestration layer plus runtimes, while metadata, logs, metrics confirm the actual outcome. Operational experience flows back into development as well as the governed AI evolution process.

## Security and Observability as System-Wide Properties

The [Access Layer](C3-Access-Layer) distinguishes the identities of people, external applications, AI assistants, AI agents. A user authenticates through Keycloak federated with OpenLDAP; an application uses an mTLS client certificate; an agent uses an internal certificate plus Agent ID. Envoy verifies the external route, method, protocol, JWT or certificate, after which the target component continues authorization against its own domain model. Permission to enter a service is complemented by separate permission to read a specific row, column, document, graph property, object, topic, key, model, MCP capability.

This layered model combines RBAC with attribute-based conditions, masking, native store policies. The authorities of the user, application, agent remain distinguishable, while a delegated operation retains links to every subject involved. Private keys, passwords, tokens, certificates reside in the external secrets management system, are issued to a specific workload, remain outside the code, data model, logs.

[Logging & Monitoring](C3-Logging-&-Monitoring) creates the technical execution trail of the platform. Logs flow from `stdout`, `stderr`, node journals through Logging Agent, then Telemetry Collector into OpenSearch. Applications plus exporters publish metrics; Prometheus scrapes them through a protected route; Grafana supports their analysis. Common identifiers link a user request, access decision, Dagster run, Kubernetes Job, dbt model, Kafka event, MCP call, model inference, service response.

DataHub complements operational observability, with each answering different questions. Metadata shows which data, rules, transformations formed a product, plus which consumers depend on it. Logs plus metrics show which code, which component instance actually performed an operation, with what result, latency, resource state. Together they make the path from the source signal to a profile value, AI recommendation, business action explainable.

## Final Architecture Position

The principal property of this architecture is the coherence of separated responsibilities. Ingestion is responsible for intake; the core integrates data, preserves history; data marts prepare consumer projections; the Data Delivery Layer serves them; the Access Layer establishes the external boundary plus trusted context; target services enforce domain authorization; MCP Server governs agent access to capabilities; the Data & AI Lab prepares verified changes. These boundaries allow individual technologies to evolve or be replaced while contracts, interfaces, identity, provenance preserve system integrity.

The second property is the unification of data with AI in one lifecycle. The platform makes historical, operational, search, graph, document representations available to models, agents. AI returns new features, decisions to data products. The actual response of a user, application or business process becomes data again. This cycle turns one-off models, chats into a learning production system where each confirmed action can improve the next one.

The third property is the transition from a technology platform to a product creation system. Profile 360 demonstrates a data product; MedIntegra AI products demonstrate ways to turn its context into patient support, physician assistance, partner operations, corporate programs, digital work. Shared platform services are reused, while domain specialization remains in models, rules, configuration, data products, applications, AI workers.

This architecture is a reference model. Its application in a specific organization requires selection of priority products, verification of available sources, processing rights, capacity calculations, cost calculations, availability requirements, recovery requirements, regulatory alignment, model pilots, economic impact measurement. The basis for this adaptation is already defined, starting with the business objective plus system boundaries, continuing through data, code, model, interface, access policy, production execution, observable outcome, feedback.

This end-to-end connection is the portfolio’s conclusion. The architecture presents a coherent corporate environment where data becomes a verifiable basis for decisions, ML and AI become governed production capabilities, platform evolution becomes a continuous engineering process tied to measurable value for people, businesses.


### Architecture Objects

The file contains the complete list of unique platform architecture objects with codes, names, descriptions, technologies. It supports component lookup, comparison of tabular data with diagrams, further processing of architecture data.

[Download Architecture Objects (Excel)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Architecture_Objects.xlsx)

### Architecture Relations

The file contains the complete list of unique architecture relations with codes, sources, targets, descriptions, technologies. It supports interaction tracing between components, diagram validation, further processing of architecture data.

[Download Architecture Relations (Excel)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Architecture_Relations.xlsx)

## Architecture Pattern Catalog — Technology Selection

These materials complement the platform reference architecture by documenting the principles used to define its layers, components, technology stack.

The **Pattern Catalog** worksheet groups implemented architecture patterns by platform layer. Each entry identifies the addressed problem, the concrete architecture solution, common industry alternatives, conditions under which the pattern should not be applied. The catalog covers data processing, metadata, integration, data marts, Profile 360, AI products, orchestration, data delivery, logging, metrics collection, secrets management, identity, access security.

The **Technology Selection** worksheet describes the purpose of each technology, available open-source alternatives, comparative selection rationale. Each rationale identifies concrete advantages, limitations, tradeoffs relative to the named alternatives instead of merely listing product capabilities.

The workbook can be used to analyze architecture decisions, evaluate pattern applicability, compare technology alternatives, reuse the reference architecture in other projects.

[Download the Architecture Pattern Catalog — Technology Selection Rationale](https://github.com/sazontov/portfolio/raw/refs/heads/main/Architecture_Patterns_and_Technology_EN.xlsx)

---

<p align="center"><a href="C3-Logging-&-Monitoring">← Back</a> &nbsp;|&nbsp; <a href="Yuriy-Sazontov">Next →</a></p>
