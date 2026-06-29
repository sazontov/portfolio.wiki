# Context of the Data, ML and AI Platform

## Introduction

This page describes the high-level context of the reference architecture for the **Enterprise Data, ML and AI Platform** of the fictional healthcare service integrator **MedIntegra**.

The platform is designed to support a digital healthcare company that works with patients, doctors, healthcare partners, corporate clients, internal operational teams and a set of business applications.

Within this architecture, the platform is treated as a single enterprise capability that brings together data, analytics, machine learning, artificial intelligence, AI assistants, AI agents, Data Governance, MLOps and data delivery services for business applications.

Its purpose is to collect data from different sources, store and process it, manage metadata and data quality, build analytical and operational data marts, provide ML/AI services, support GenAI/RAG scenarios and provide secure access to platform capabilities for users and applications.

The architecture is described using the **C4 model**. This page presents the **C1 / System Context** level — the system context of the platform.

The next page describes the **C2 / Container diagram** level, where the platform is decomposed into internal containers, layers and runtime contours.

---

## C1: Platform System Context

The C1 diagram shows the **Enterprise Data, ML and AI Platform** as the central system surrounded by external users, applications, data sources and infrastructure services.

At this level, the platform is not yet decomposed into internal components. The main purpose of the C1 diagram is to show the system boundary and its key external interactions.

The diagram captures:

- which data sources send data to the platform;
- which users work with the platform directly;
- which business applications consume data, recommendations, analytics and AI capabilities from the platform;
- which infrastructure services are used for authentication, secrets management, logging and monitoring;
- which external AI model services are used for LLM, VLM, embedding and reranking scenarios.

This level of description helps separate the platform itself from its environment and records the external dependencies and consumers that must be considered in further architecture design.

---

## Diagram

[![C1 — platform system context](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C1.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C1.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-C1.svg)

---

## General Logic of the Diagram

At the center of the diagram is the **Enterprise Data, ML and AI Platform**. This is the main system around which the architecture is built.

Data sources are shown on the left. They include databases, APIs, CDC sources, client and device systems, backend services, external events and file sources. These systems send batch data, incremental data, CDC events, telemetry, business events and files to the platform.

Platform users and MedIntegra business applications are shown on the right. Data/AI platform users interact with the platform through a browser, IDE, Git, SSH and other working tools. Business applications receive profiles, segments, scores, recommendations, documents, reports, search/RAG results and AI-assisted capabilities from the platform.

External infrastructure systems are shown separately: Identity Provider, LDAP, Secrets Management, Logging and Monitoring, Kubernetes Cluster and External AI Model Services. These systems provide authentication, user and group management, token validation, access to secrets, observability, runtime metadata and access to external models.

Thus, the C1 diagram presents the platform as a central element of the MedIntegra digital and data/AI landscape.

---

## Diagram Objects

<!-- TODO: Insert the C1 diagram objects table here -->

| Object | Type | Description | Technology |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

---

## Diagram Relationships

<!-- TODO: Insert the C1 diagram relationships table here -->

| Source | Target | Description | Protocol |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

---

## Description of Diagram Objects

The C1 diagram shows the **Enterprise Data, ML and AI Platform** as the central system in the MedIntegra digital landscape. At this level, the platform is treated as a single enterprise capability: it receives data from different sources, processes and stores it, manages metadata, provides analytical and operational data, supports ML/AI scenarios and enables AI-assisted capabilities for users and business applications.

At the center of the diagram is the **Enterprise Data, ML and AI Platform** itself. It is not just a data warehouse and not a standalone analytics system. In this architecture, the platform combines several classes of capabilities: data ingestion, data processing, data marts, data delivery, metadata management, Data Governance, MLOps, AI/ML services, GenAI, RAG, AI assistants, AI agents and platform automation. The platform acts as a common foundation for working with data and AI across the company: from loading medical and operational data to providing recommendations, scores, profiles, reports and AI services to application systems.

On the left side of the platform is the **Data Source Systems** layer. This is the external environment from which data enters the platform. It includes classical databases and APIs, as well as streaming events, files, client telemetry and backend systems. This set of sources reflects the reality of a modern healthcare company: data is not produced in a single place, but is distributed across operational systems, applications, devices, external services, file channels and integration interfaces.

**Direct-load DB-DSS** represents data sources from which the platform can load data directly from databases. These may include PostgreSQL, MySQL, MongoDB and other operational stores. Such sources are usually used for regular loads, building historical layers, analytical data marts and further data processing. In the MedIntegra context, this may include data about patients, doctors, partners, healthcare services, schedules, orders, consultations and operational processes.

**Direct-load API DSS** represents sources with which the platform interacts through APIs. This type of integration is needed when direct access to the database is impossible or undesirable. API sources send reference data, statuses, events, external medical data, partner system data or results from external services to the platform. For a healthcare service integrator, this is an important type of source because a significant part of interaction with clinics, laboratories, insurance companies, partners and external digital services is usually built through APIs.

**CDC source databases** represent sources from which data enters the platform through Change Data Capture. Unlike regular periodic loading, CDC makes it possible to capture changes in operational databases almost in real time. This approach is important for scenarios where the platform must quickly receive changes related to patients, prescriptions, appointments, orders, medical documents, consultation statuses or partner data. CDC reduces the delay between a change in an operational system and the appearance of that data in analytical, AI and downstream scenarios.

**Client and device DSS** represents client applications, mobile applications, SDKs and device integrations. These sources provide telemetry, user actions, customer journey events, technical events and data from devices or external measurement contours. In the healthcare domain, this is especially important for remote patient monitoring, user behavior analysis, recommendation personalization, digital service quality assessment and patient journey analytics.

**External event DSS** is responsible for external events received through webhooks or streaming APIs. This type of source is used when an external system itself notifies the platform that something has happened: an order status has changed, a laboratory result has arrived, service availability has been updated, a partner schedule has changed or an event has occurred in a communication channel. For the platform, this enables event-driven integrations and faster responses to changes in business processes.

**Backend DSS** represents internal backend applications and services that send business events or operational data to the platform. These may be events from CRM, medical commerce, appointment booking, remote consultation, medical record, partner workspace or corporate client workspace. Such sources are important because backend systems often record key business facts: appointment creation, consultation status change, order placement, profile update, customer request, operator action or change in service conditions.

**File DSS** represents file-based sources. Through them, the platform receives documents, exports, medical files, test results, scans, reports, contracts, registries and other artifacts that cannot or should not be sent as structured API data. For a healthcare company, the file contour is especially important because a significant part of medical information exists as documents, conclusions, images, PDFs, scans and attachments. These files may go through OCR, parsing, anonymization, indexing and later inclusion in RAG or Profile 360 scenarios.

The **Kubernetes Cluster** is shown separately on the diagram. It is outside the platform as an infrastructure environment from which the platform receives runtime metadata: information about namespaces, deployments, services, labels, annotations, ports, selectors and other Kubernetes objects. This data is not needed for business analytics, but for operations, observability, runtime service inventory, deployment control and linking the technical landscape with the data/AI platform.

On the right side of the platform are **Data Platform Users** — users who work with the platform directly. These are not patients or external clients, but company specialists who use the platform as a working environment. They interact with it through a browser, IDE, Git, SSH and other engineering or analytical tools. At the C1 level, it is important to show not the details of their interfaces, but the roles themselves, because different roles use the platform for different purposes.

**DevOps Engineer** uses the platform for operations, infrastructure, deployment, monitoring, automation and support of runtime contours. For this role, technical metrics, logs, service state, deployment context, secrets, access rights and integration with infrastructure systems are important. The architecture also considers the possibility of supporting this role through a DevOps AI Agent.

**Data Engineer** works with loading, transformation, pipelines, data quality, source integration and data preparation for analytics, ML and AI. For this role, the platform is the main environment for building data products and data pipelines. A Data Engineering AI Agent can help with connecting sources, generating pipelines, analyzing errors, preparing documentation and supporting data flows.

**Data Analyst** uses the platform for data exploration, reporting, business metric analysis, hypothesis testing and preparation of analytical conclusions. This role needs data marts, a semantic layer, BI tools, access to profiles, segments, metrics and historical data. A Data Analyst AI Agent can help with finding data, formulating queries, interpreting metrics and preparing analytical materials.

**Data Scientist** uses the platform to prepare features, build models, run experiments, evaluate model quality and apply ML/AI approaches to business problems. In a healthcare context, this may include scoring models, risk forecasts, patient segmentation, recommendations, matching models, demand models and other applied scenarios. A Data Science AI Agent can help with data exploration, choice of methods, feature analysis and experiment support.

**MLOps Engineer** is responsible for moving models from experiments to production, managing the model lifecycle, deployment, monitoring, versioning, reproducibility and quality control of ML services. For this role, model artifacts, pipelines, runtime environment, model registry, inference monitoring and integration with computational services are important. An MLOps AI Agent can help with preparing deployment processes, diagnosing errors and controlling production contours.

**AI Engineer** works with GenAI, RAG, LLM/VLM integrations, AI services, AI agents, prompts, tools and orchestration scenarios. The platform provides this role with access to data, knowledge base, search/RAG, computational runtime, external models and agent capabilities. An AI Engineering AI Agent can help design AI scenarios, prepare tools, test agent behavior and integrate AI services into business processes.

**Data Steward** is responsible for data descriptions, business glossary, metadata management, lineage, data owners, classification, quality, usage rules and Data Governance. For this role, the platform is an environment for managing the meaning of data, not only technical tables or pipelines. A Data Governance AI Agent can help with describing entities, identifying inconsistencies, analyzing lineage, classifying data and preparing governance artifacts.

**Business User** uses the platform not as an engineer, but as a consumer of analytics, recommendations, reports and AI-assisted capabilities for decision-making. This may be a business unit leader, product owner, operations manager, marketer or another business representative. A Business Analysis and Decision AI Agent can help interpret data, formulate conclusions, compare scenarios and prepare decisions based on available information.

Below the users, the diagram shows MedIntegra business applications. They are not part of the platform itself, but they consume its outputs. Through these applications, platform capabilities become part of real business scenarios: patient services, doctor workflows, partner interaction, corporate programs, CRM, medical commerce and remote monitoring.

**Patient Application** is the patient-facing application. It uses platform data and AI capabilities to display a patient profile, risk profile, segments, scores, recommendations and personalized customer experience. Through this application, the patient gets access to healthcare services, documents, recommendations, consultations and other digital capabilities of MedIntegra.

**Appointment Booking** is responsible for booking appointments, diagnostics, laboratory tests and other healthcare services. The platform provides this application with doctor profiles, clinic profiles, matching recommendations, availability, scores and other data that help select the right doctor, clinic, service and time. In this scenario, platform data directly affects the quality of the customer journey and the efficiency of healthcare resource utilization.

**Medical Commerce** represents the contour for selecting and ordering healthcare services, service packages, programs and laboratory tests. The platform supports this contour through profiles, recommendations, demand data, partner data, offers, prices, availability and customer/product matching. This turns medical commerce from a static catalog into a data-driven service for selecting and promoting healthcare offerings.

**Remote Consultation** supports remote consultations between patients and doctors. For this application, medical context is especially important: patient profile, doctor profile, documents, test results, history of visits, consultation summaries and recommendations. The platform prepares and delivers this context so that the doctor and the patient work not with scattered files, but with collected and meaningful information.

**Medical Record** is responsible for the medical record, medical documents, test results, conclusions and other elements of the medical context. The platform receives, processes, structures and returns digitized medical data, document summaries, OCR/parsing results and other derived data to this contour. This is one of the key consumers of capabilities related to files, OCR, anonymization, structuring, search and RAG.

**Remote Patient Monitoring** is responsible for monitoring the patient’s condition outside an in-person visit. The platform provides this contour with patient profiles, scores, alert scores, forecasts and monitoring recommendations. Streaming data, telemetry, risk forecasting and timely alert generation are especially important here. This scenario shows that the platform works not only with historical analytics, but also with operational near-real-time tasks.

**Corporate Client Workspace** is the workspace of the corporate client. Through it, companies that purchase healthcare programs for employees get access to data about programs, limits, SLA, reconciliations, reporting and service quality. The platform prepares aggregated data, reports, profiles and analytics that help the corporate client control the use and effectiveness of healthcare programs.

**Partner Workspace** is used by healthcare partners: clinics, laboratories, diagnostic centers and doctors. The platform provides partner profiles, ratings, demand metrics, scores, recommendations and other data that help manage partner interaction, service availability, quality, demand and operational indicators. For MedIntegra, this is an important contour because the company acts as a healthcare service integrator, not only as the owner of a single application.

**CRM** supports communications, sales, requests, patient and client support, as well as contact center and marketing work. The platform sends customer profiles, interaction summaries, scores, segments, recommendations and other data to CRM. These data help personalize communications, improve service quality, manage campaigns and support contact center operators.

The diagram also shows infrastructure and external services around the platform. Without them, an enterprise platform cannot operate securely and in a controlled way.

**Identity Provider**, based on Keycloak, is responsible for user authentication, token issuance and identity context management. The platform uses it to verify users, validate JWTs and control access. This is a critical element because the data/AI platform works with sensitive medical, operational and corporate data.

**LDAP Service**, based on OpenLDAP, stores accounts, groups and organizational structure. The Identity Provider uses LDAP as a source of users, groups and roles. In the architecture, this separates the enterprise identity model from application platform services: the platform should not be the master system for users, but should use the corporate identity management contour.

**Secrets Management System**, based on HashiCorp Vault, provides the platform with secrets: keys, passwords, tokens, certificates and other sensitive access parameters. This is necessary for secure integration with data sources, external APIs, infrastructure services and AI model services. Secrets should not be stored in code, pipeline configurations or user scripts; they must be issued in a controlled way through a specialized service.

**Logging and Monitoring Service**, based on OpenSearch, Prometheus and Grafana, provides platform observability. The platform sends logs, metrics, service statuses and diagnostic information to it. This contour is needed to monitor service health, analyze errors, investigate incidents, control SLA and find problems in pipelines and runtime services. Without observability, a data/AI platform quickly becomes an opaque set of processes that is difficult to manage.

**External AI Model Services** represent external providers of LLM, VLM, embedding and reranking models. The platform uses them through provider model APIs for GenAI, RAG, AI assistants, AI agents, semantic search, document understanding and other scenarios. At the C1 level, these models are shown as an external dependency because they are not necessarily hosted inside the platform. At the same time, the platform is responsible for secure integration, request routing, access control, key management, logging and embedding model results into business and data/AI processes.

As a result, the C1 diagram does not show the internal implementation of the platform, but its role in the enterprise landscape. It captures that the **Enterprise Data, ML and AI Platform** sits between data sources, users, business applications, security infrastructure, monitoring and external AI services. This position makes the platform the central mechanism through which MedIntegra turns fragmented data and AI capabilities into governed enterprise products, services and business scenarios.

---

## Transition to the C2 Level

The C1 diagram captures the platform boundary and its external environment. The next level of description is the **C2 / Container diagram**.

At the C2 level, the **Enterprise Data, ML and AI Platform** is decomposed into a set of internal containers, layers and runtime contours. This level shows which major parts the platform consists of, what responsibilities each layer has and how data, metadata, ML/AI services and AI capabilities flow through the internal architecture.