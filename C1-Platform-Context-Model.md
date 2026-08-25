<p align="right"><a href="C1-Контекстная-модель-Платформы">РУС</a></p>

This page describes the C1 level of the reference architecture for the **Enterprise Data, ML and AI Platform** of the fictional healthcare service integrator **MedIntegra**.

## Architectural Diagram

[![C1 — platform system context](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C1.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C1.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C1.svg)


The C1 diagram shows the platform in its external environment: data sources are located on the left, the platform itself is in the center, and users and business applications that consume its results are located on the right. At this level, the internal structure of the platform is not shown; the main purpose of the diagram is to define the system boundary, inbound flows, consumers and external infrastructure dependencies.

The main data sources are shown on the left. These include databases, APIs, CDC sources, client systems, device systems, backend services, external events and file sources. They send operational data, incremental changes, events, telemetry, business events, logs, metrics and files to the platform. These sources form the inbound contour of the platform and show where data enters the MedIntegra corporate data/AI landscape.

At the center is the **Enterprise Data, ML and AI Platform** — the central enterprise platform for data, analytics, machine learning and AI. It has the following key characteristics:

- **Enterprise-wide** — supports not a single application, but the shared digital and data/AI landscape of MedIntegra.
- **Integrational** — receives data from databases, APIs, CDC sources, event streams, client systems, device systems, backend services and file sources.
- **Analytical** — builds data marts, reports, metrics, analytical slices and data for decision-making.
- **Operational** — returns processing results back to business applications: profiles, segments, scores, recommendations, documents, search/RAG results and AI-assisted capabilities.
- **Governed** — supports metadata management, Data Governance, data quality control, data ownership, lineage, domains, access policies and data usage context.
- **ML/AI-enabled** — supports data preparation, model training, MLOps, inference, GenAI/RAG scenarios, AI assistants, AI agents and workflow automation.
- **Secure** — uses external contours for authentication, user, group, secret and access management.
- **Observable** — sends logs, metrics and diagnostic information to the monitoring contour.
- **Scalable** — supports batch loading, incremental loading, CDC, streaming events, API access, analytical queries, ML/AI workloads, file processing, RAG context building and agent scenarios.
- **Platform-oriented** — provides not only data, but also reusable services, tools and automation capabilities for users and applications.

Consumers of the platform are shown on the right. They include platform users and MedIntegra business applications. Users work with the platform directly for development, data analysis, metadata management, Data Governance, ML/AI scenarios, operations and decision-making. Business applications use platform results in applied scenarios: appointment booking, remote consultations, medical records, medical commerce, remote patient monitoring, partner workspace, corporate client workspace and CRM.

Infrastructure and external services are shown separately on the diagram. They provide authentication, user and group management, access to secrets, log and metric collection, runtime metadata acquisition and access to external AI model endpoints. These services are not part of the platform itself, but they are required for secure and controlled operation.

Thus, the C1 diagram captures the place of the platform in the MedIntegra corporate landscape: which sources provide data, what role the central Data, ML and AI Platform performs, who its consumers are and which external services support its operation. Detailed descriptions of objects and relationships are provided below in the tables.

## Diagram Objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | Kubernetes Cluster | External System | Provides metadata of deployed services, deployments, namespaces, labels, annotations, ports, and selectors for enriching the service catalog and building service lineage. | Kubernetes |
| 2 | 2 | Data Source Systems (DSS) Layer | Container | Delivers data to the data store. | External systems |
| 3 | 2.1 | Direct-load DB DSS | Container | Provides operational data for batch and incremental loading without Kafka. | MySQL, PostgreSQL, MongoDB |
| 4 | 2.2 | Direct-load API DSS | Container | Provides reporting and reference data for direct loading through APIs. | REST API, HTTPS |
| 5 | 2.3 | CDC DB DSS | Container | Provides data through CDC. | Postgres, MySQL, MongoDB |
| 6 | 2.4 | Client and device DSS | Container | Sends events, telemetry, health metrics. | Web app, Mobile app, SDK, device integrations |
| 7 | 2.5 | External event DSS | Container | Generates external events, logs, frequent updates. | Webhooks / Streaming API |
| 8 | 2.6 | Backend DSS | Container | Publishes internal application business events. | Backend applications, REST clients |
| 9 | 2.7 | File DSS | Container | Provides uploaded files. | File upload via HTTPS |
| 10 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 11 | 4 | Logging and Monitoring Service | External System | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 12 | 5 | LDAP Service | External System | Stores user accounts, groups, and organizational structure; used for SSO and authentication in platform services and storage systems. | OpenLDAP |
| 13 | 6 | Identity Provider | External System | Authenticates users, issues identity tokens and provides public keys for token validation by platform services. | Keycloak |
| 14 | 7 | Users | Container | Uses data and AI services directly or indirectly. | Uses Web Browser, Mobile / Desktop App, IDE, Git / SSH Clients |
| 15 | 7.1 | DevOps Engineer | Person | Administers platform infrastructure, access, configurations, deployment, monitoring, and operational processes. | Uses Browser, IDE, Git, SSH |
| 16 | 7.2 | Data Engineer | Person | Develops, tests, and maintains ingestion, data pipelines, dbt models, dlt loaders, and orchestration code. | Uses Browser, IDE, Git, SSH |
| 17 | 7.3 | Data Analyst | Person | Analyzes data, writes, submits SQL queries, builds dashboards, reports, validates data marts, metrics, analytical slices. | Uses Browser |
| 18 | 7.4 | Data Scientist | Person | Prepares datasets, performs EDA, experiments, feature engineering, trains and evaluates models. | Uses Browser, IDE, Git, SSH |
| 19 | 7.5 | MLOps Engineer | Person | Prepares models for deployment, manages artifacts, serving endpoints, monitoring, and the ML lifecycle. | Uses Browser, IDE, Git, SSH |
| 20 | 7.6 | AI Engineer | Person | Develops and tests AI agents/assistents, MCP prompts, resources, tools, skills, and n8n workflows. | Uses Browser, IDE, Git, SSH |
| 21 | 7.7 | Data Steward | Person | Manages metadata, glossary, ownership, domains, documentation, data quality, and governance context. | Uses Browser |
| 22 | 7.8 | Business User | Person | Uses dashboards, reports, analytical views, and AI assistants for business analysis and decision-making. | Uses Browser |
| 23 | 8 | Patient Application | External System | Serves the patient web and mobile application, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 24 | 9 | Appointment Booking | External System | Provides scheduling for medical services, specialists, diagnostic procedures, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 25 | 10 | Medical Marketplace | External System | Supports sales, catalog management, recommendations, order placement, seller assistance for medical services, products, service packages, laboratory tests, with embedded Patient AI Assistant, Partner AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 26 | 11 | Telemedicine | External System | Provides online medical consultations, with embedded Doctor AI Assistant, Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 27 | 12 | Medical Documentation Management | External System | Provides patient medical history, documents, medical reports, lab test results, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 28 | 13 | Smart Device Health & Wellness | External System | Performs smart device-based health monitoring and recommendations, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 29 | 14 | Corporate Client Workspace | External System | Provides corporate reporting on programs, limits, SLAs, reconciliations, with embedded Corporate Client AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 30 | 15 | Partner Workspace | External System | Workspace for clinics and their personnel, with embedded Doctor AI Assistant, Partner AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 31 | 16 | Call Center & CRM | External System | Analytical CRM and contact center with embedded Marketer AI Assistant, Call Center Operator AI Assistant support. | REST API Client, Kafka Consumer/Producer, OpenSearch Client, ClickHouse Client, HTTPS Client |
| 32 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |
| 33 | 18 | External AI Model Services | External System | Provide external LLM, VLM, embedding and reranking model endpoints for platform components. | LLM API, VLM API, Embedding API, Reranking API |


## Diagram Relationships

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2.4 | Client and device DSS | 3 | Enterprise Data, ML and AI Platform | Sending client events, device telemetry, sessions, page/screen views, user actions | HTTPS / Snowplow Tracker Protocol |
| 2 | 2 | 2.5 | External event DSS | 3 | Enterprise Data, ML and AI Platform | Sending events and streaming data: product analytics, call tracking, voice communication, support, CRM | REST API / HTTPS, Webhooks |
| 3 | 3 | 2.6 | Backend DSS | 3 | Enterprise Data, ML and AI Platform | Publishing internal business events of aplications | HTTP POST / HTTPS, JSON |
| 4 | 4 | 2.7 | File DSS | 3 | Enterprise Data, ML and AI Platform | Sending files | HTTPS, mTLS |
| 5 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Retrieval of access secrets for platform services | Vault API / HTTPS |
| 6 | 7 | 3 | Enterprise Data, ML and AI Platform | 5 | LDAP Service | Retrieval of user accounts, groups and user attributes for authentication and authorization in platform services and storage systems | LDAP / mTLS |
| 7 | 8, 126 | 3 | Enterprise Data, ML and AI Platform | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 8 | 9 | 3 | Enterprise Data, ML and AI Platform | 1 | Kubernetes Cluster | Retrieval of runtime metadata: services,  deployments, namespaces, labels,  annotations, ports and selectors | Kubernetes API / HTTPS |
| 9 | 10, 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Sending platform logs; providing metrics and component status. retrieval components services logs | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 10 | 16 | 3 | Enterprise Data, ML and AI Platform | 2 | Data Source Systems (DSS) Layer | Retrieval of source metadata: DB objects, API endpoints, file sources, schemas, fields, formats and technical properties | API / HTTPS, JDBC / mTLS, S3 API / HTTPS |
| 11 | 19 | 3 | Enterprise Data, ML and AI Platform | 2.1 | Direct-load DB DSS | Retrieval of snapshot and incremental tabular data | JDBC / HTTPS |
| 12 | 21 | 3 | Enterprise Data, ML and AI Platform | 2.2 | Direct-load API DSS | Retrieval of batch data from ads, app stores,  issue tracking, HR, spreadsheets | REST API / HTTPS |
| 13 | 23 | 3 | Enterprise Data, ML and AI Platform | 2.3 | CDC DB DSS | Ingestion of CDC events from transaction logs | JDBC / MongoDB Wire Protocol |
| 14 | 75 | 3 | Enterprise Data, ML and AI Platform | 18 | External AI Model Services | Sends external model requests, receives LLM, VLM, embedding and reranking responses | Provider model APIs / HTTPS |
| 15 | 130 | 6 | Identity Provider | 5 | LDAP Service | Retrieval of user accounts, groups and user attributes for SSO, authentication, and authorization | LDAP / mTLS |
| 16 | 131 | 7 | Users | 6 | Identity Provider | User authentication and retrieval of identity tokens for access to platform services | OpenID Connect / HTTPS |
| 17 | 132 | 7.1 | DevOps Engineer | 3 | Enterprise Data, ML and AI Platform | Data exchange with GitLab and access to production environment to deploy infrastructure and DevOps AI Agent for delegated DevOps work | VPN, HTTPS, WSS, SSH |
| 18 | 133, 134 | 7.1 | DevOps Engineer | 4 | Logging and Monitoring Service | Sending requests to open dashboard UI and search logs; receiving metrics, component status, technical indicators, alerts, telemetry events, and platform technical events | HTTPS |
| 19 | 135 | 7.2 | Data Engineer | 3 | Enterprise Data, ML and AI Platform | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client GitLab, DE Environments, Dagster Control Plane, User ETL, ClickHouse UI, Schema Registry to develop and operate data pipelines, Data Engineering AI Agent for delegated data engineering work | VPN, HTTPS, WSS, SSH |
| 20 | 136 | 7.3 | Data Analyst | 3 | Enterprise Data, ML and AI Platform | Data exchange with Business Intelligence, SQL Web Client to analyze data and prepare reports, Data Analyst AI Agent for delegated analytical work | VPN, HTTPS, WSS |
| 21 | 137 | 7.4 | Data Scientist | 3 | Enterprise Data, ML and AI Platform | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client, Jupyter Notebooks to analyze data and prototype models, Data Science AI Agent for delegated data science work | VPN, HTTPS, WSS |
| 22 | 138 | 7.5 | MLOps Engineer | 3 | Enterprise Data, ML and AI Platform | Data exchange with Object Storage Web Client, ML Factory, GitLab, ML Services to train, deploy, serve, monitor models, MLOps AI Agent for delegated MLOps work | VPN, HTTPS, WSS, SSH |
| 23 | 139 | 7.6 | AI Engineer | 3 | Enterprise Data, ML and AI Platform | Data exchange with bject Storage Web Client, Search & RAG Web Client, GitLab, AI Automation Environments, AI Factory to develop AI agents, MCP artifacts, AI workflows, AI Engineering AI Agent for delegated AI engineering work | VPN, HTTPS, WSS, SSH |
| 24 | 140 | 7.7 | Data Steward | 3 | Enterprise Data, ML and AI Platform | Data exchange with DataHub Services to manage metadata, ownership, documentation,  data quality and governance, Data Governance AI Agent for delegated governance work | VPN, HTTPS, WSS |
| 25 | 141 | 7.8 | Business User | 3 | Enterprise Data, ML and AI Platform | Data exchange with Business Intelligence to analyze business metrics and make decisions, Business Analysis and Decision AI Agent for delegated business analysis and decision support | VPN, HTTPS, WSS |
| 26 | 142 | 8 | Patient Application | 3 | Enterprise Data, ML and AI Platform | Retrieval of patient and risk profiles, segments, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 27 | 143 | 9 | Appointment Booking | 3 | Enterprise Data, ML and AI Platform | Retrieval of doctor and clinic profiles, matching recommendations, AI assistent data | (REST API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 28 | 144 | 10 | Medical Marketplace | 3 | Enterprise Data, ML and AI Platform | Retrieval of medical commerce profiles, segments, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 29 | 145 | 11 | Telemedicine | 3 | Enterprise Data, ML and AI Platform | Retrieval of patient and doctor profiles, documents, consultation summaries, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 30 | 146 | 12 | Medical Documentation Management | 3 | Enterprise Data, ML and AI Platform | Retrieval of digitized medical data, document summaries, OCR/parsing results, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 31 | 147 | 13 | Smart Device Health & Wellness | 3 | Enterprise Data, ML and AI Platform | Retrieval of patient profiles, scores, alert scores, forecasts, monitoring  recommendations, AI assistent data | REST API, Kafka protocol, OpenSearch API, HTTPS, mTLS |
| 32 | 148 | 14 | Corporate Client Workspace | 3 | Enterprise Data, ML and AI Platform | Retrieval of reports on corporate programs, limit usage, service SLAs, reconciliations, AI assistent data | REST API, HTTPS, mTLS |
| 33 | 149 | 15 | Partner Workspace | 3 | Enterprise Data, ML and AI Platform | Retrieval of partner profiles, ratings, demand metrics, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 34 | 150 | 16 | Call Center & CRM | 3 | Enterprise Data, ML and AI Platform | Retrieval of CRM profiles, interaction summaries,  scores, segments, recommendations, AI assistent data | REST API, Kafka protocol, OpenSearch API, ClickHouse HTTP API, HTTPS, mTLS |


## Transition to the C2 Level

The C1 diagram captures the platform boundary and its external environment. The next level of description is the **C2 / Container diagram**.

At the C2 level, the **Enterprise Data, ML and AI Platform** is decomposed into a set of internal containers, layers and runtime contours. This level shows which major parts the platform consists of, what responsibilities each layer has and how data, metadata, ML/AI services and AI capabilities flow through the internal architecture.

---

<p align="center"><a href="MedIntegra-Case-and-Data,-ML-and-AI-Platform">← Back</a> &nbsp;|&nbsp; <a href="C2-Platform-Container-Model">Next →</a></p>