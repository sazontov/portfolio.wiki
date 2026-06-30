This page describes the C2 level of the architecture for the **Enterprise Data, ML and AI Platform** of the fictional healthcare service integrator **MedIntegra**.

The C2 diagram shows the platform at the level of major container layers. Unlike the C1 diagram, where the platform is shown as a single system in its external environment, this page reveals the internal structure and pipeline: how data enters the platform, where it is captured, where it undergoes initial preparation, how it enters Data Vault, how data products are built from it, how they are delivered to consumers, and how they are used in ML/AI, RAG, AI assistants, AI agents and AI Agent Teams.

[![C2 — platform containers](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C2.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C2.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C2.svg)

The diagram is read as an end-to-end pipeline from left to right. Data comes from the **Data Source Systems (DSS) Layer**, passes through the **Data Ingestion Layer**, is captured and, when needed, prepared in the **Data Landing Layer**, and then is loaded into the **Data Core Layer**, where Data Vault is built. After that, data products are created in the **Data Marts Layer**, and the results are provided to users, business applications and AI scenarios through the **Data Delivery Layer**.

The pipeline starts with sources. The platform receives operational tables, incremental extracts, CDC events, client telemetry, device events, business events from backend services, external events, logs, metrics and files. These data flows arrive in different ways: through direct loading from databases and APIs, through CDC, through streaming events, through webhooks and through file upload. Therefore, the platform entry point separates different data ingestion patterns, but brings them into a governed process for further processing.

The first internal step is the **Data Ingestion Layer**. It receives data from external systems and isolates sources from the internal platform layers. Sources send data to the platform, and further data movement is controlled by the platform pipeline. This reduces coupling between sources and internal services, simplifies reprocessing and allows internal layers to change without constant redesign of integrations with external systems.

After ingestion, data enters the **Data Landing Layer**. This is where the original state of incoming data is captured: raw tables, primary events, files and technical information about loading. If a specific data type requires initial cleansing, format normalization, structure validation, removal of technical noise or file preparation for further processing, this is handled by landing-level processes. The purpose of this layer is to keep a controlled entry point and prepare data for further loading, without mixing initial intake with the construction of the enterprise data model.

Data then moves to the **Data Core Layer**. This is where the historized enterprise data foundation is built using the Data Vault approach. Data from the **Data Landing Layer** is loaded into Raw Vault and Business Vault, where business keys, relationships between entities, satellites, change history, business rules and stable structures for further use are captured. This layer is needed to turn fragmented source data into a consistent, historized and extensible foundation for analytics, profiles, marts, ML/AI and Data Governance.

Pipeline execution is managed through the **Orchestration Layer**. Orchestration starts loads, dbt models, dlt processes, Raw Vault and Business Vault loading, mart building, search/RAG structure building, graph loading, file processing and AI enrichment processing jobs. This is needed so that data processing is not performed manually and does not become a set of disconnected scripts, but works as a governed process: with schedules, dependencies, execution statuses, reruns and a connection to code.

After Data Vault, data is used to build the **Data Marts Layer**. This layer creates data products for different consumption scenarios: analytical marts, hot marts, operational profiles, segments, scores, recommendations, features, search/RAG structures, graph representations, file structures and streaming datasets. The same layer also handles functions for preparing secure file-based and AI-ready data products: file anonymization and obfuscation, search/RAG index building, preparation of documents, chunks, embeddings, graph relationships and RAG context. A single inbound flow can produce several outputs: a historical mart for analytics, a profile for an application, features for an ML model, an index for search, context for RAG and data for AI-agent consumption.

Access to prepared results goes through the **Data Delivery Layer**. This layer separates internal storage structures from consumers. Users and business applications should not read landing data, Data Vault tables or internal technical structures directly. They receive prepared results through controlled interfaces: APIs, streaming topics, search/RAG access, graph access, file access, hot analytical access and analytical endpoints. This is needed so that data is delivered in the right form, with access control and with the consumption scenario taken into account.

User work with the platform goes through the **Analytical Tools Layer**. Analysts use BI, SQL and marts. Data Engineers and Data Scientists use notebooks, development environments, pipeline tools and access to prepared data. Data Stewards work with catalog, lineage, ownership, glossary and documentation. MLOps Engineers and AI Engineers work with models, AI services, MCP artifacts, workflows and automations. This layer is needed so that users work through governed interfaces rather than directly through internal runtime services and stores.

Metadata accompanies the pipeline through the **Metadata Layer**. As data moves through the platform, the platform collects information about sources, tables, columns, message schemas, topics, pipelines, jobs, marts, indexes, graphs, files, BI objects, runtime services and technical events. This makes it possible to understand where data came from, how it was processed, where it is used, who owns it, which rules apply and which downstream consumers depend on the result. This turns the pipeline from a set of technical operations into a governed enterprise data system.

The **Artificial Intelligence Layer** plays a separate role. This is the layer where the main AI capabilities of the platform are concentrated: ML/DL/LLM services, Computational Services, AI Automation, AI assistants, AI agents, AI Agent Teams, personal employee AI agents, MCP capabilities, agent runtime and integrations with external AI models. This layer uses the results of the data pipeline: prepared data, profiles, features, documents, search/RAG structures, graph context and metadata.

Within the pipeline, the **Artificial Intelligence Layer** performs several functions. It uses data products for inference, data enrichment, classification, entity extraction, recommendation generation, answer preparation and task automation. RAG scenarios receive context from documents, profiles, indexes and graph relationships. AI assistants use data and search/RAG results to support users in business applications. AI agents and AI Agent Teams use data, metadata, MCP capabilities, platform tools and computational services to perform more complex tasks: analysis, decision preparation, workflow automation and coordination between specialized AI agents. AI processing results can be returned back into data products as scores, recommendations, extracted entities, embeddings, enriched events, new features or prepared decisions for business processes.

Pipeline development is supported through **Data & AI Lab**. This is not only a place for pipeline development. It is also where data research, exploratory data analysis, user ETL development, notebook work, experiment sandboxes, ML/AI model preparation and validation, automation development, workflows, MCP artifacts, AI services and agent scenarios are performed. This layer connects research, development, testing, code delivery, ML/AI experiments and operations. It is needed so that new loads, transformations, models, automations and AI scenarios go through a governed lifecycle rather than entering production as manual disconnected changes.

Access to UI and APIs is centralized through the **Access Layer**. Through it, users and applications access platform services. This layer connects platform entry with authentication, authorization, network rules and access policies. As a result, access to data, tools, pipelines and AI capabilities goes through a controlled entry point.

Observability is provided through the **Telemetry Collector** and external monitoring. The platform collects logs, metrics, telemetry events, correlation identifiers and technical events from services, pipelines, runtime environments and AI scenarios. This is needed to see the state of the platform, track pipeline execution, find errors, analyze incidents and understand the technical condition of services.

External infrastructure services support pipeline operation. **Kubernetes Cluster** provides the runtime environment and metadata about deployed services. **Identity Provider** and **LDAP Service** provide authentication, users, groups and roles. **Secrets Management System** stores secrets and credentials. **Logging and Monitoring Service** receives logs and metrics. **External AI Model Services** provide external LLM, VLM, embedding and reranking model endpoints for platform AI scenarios.

On the right side, the pipeline ends with consumption. **Data Platform Users** use data, tools, metadata, pipelines and AI capabilities for development, analysis, Data Governance, ML/AI engineering, operations and decision-making. MedIntegra business applications receive profiles, segments, scores, recommendations, documents, reports, search/RAG results and data for embedded AI assistants from the platform. For applications, the platform acts as a provider of ready-to-use data products and AI-enabled capabilities.

Thus, the C2 diagram answers the question of why the platform is divided into layers and containers. This separation is needed to distribute responsibility between data ingestion, landing storage, Data Vault construction, data product creation, data delivery, user tools, metadata management, ML/AI services, agent automation, access and observability. Without this separation, the platform would quickly turn into a set of point-to-point integrations between sources, scripts, marts, applications and AI services. With layer separation, it works as a single governed enterprise system where data follows a clear path from source to business consumption and AI use.

## Diagram Objects

TODO: Add the diagram objects table.

## Diagram Relationships

TODO: Add the diagram relationships table.

---

## Transition to the helicopter view

The C2 diagram shows the platform at the level of major layers and containers. The next page does not move directly to the C3 level. Instead, it provides a **helicopter view of the full detailed platform architecture**.

The helicopter view is needed to show the overall architectural scope as a whole: the main layers, internal containers, key services, runtime parts, stores, pipelines, AI components, user tools, external dependencies and the main relationships between them on a single detailed diagram. This is an intermediate view between the C2 level and further decomposition: it helps to see the scale of the platform, the density of integrations and the place of each architectural block before moving to separate detailed diagrams.

---

<p align="center"><a href="Context-of-the-Data,-ML-and-AI-Platform">← Back</a> &nbsp;|&nbsp; <a href="Helicopter-View-of-the-Data,-ML-and-AI-Platform">Next →</a></p>