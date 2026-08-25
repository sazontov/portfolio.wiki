<p align="right"><a href="C3-Витрина-данных-на-примере-Профиль-360">РУС</a></p>

This article describes the creation of the Profile 360 data product for the reference business model of healthcare services integrator [MedIntegra](MedIntegra-Case-and-Data,-ML-and-AI-Platform) on the [Data, ML and AI Platform](MedIntegra-Case-and-Data,-ML-and-AI-Platform).

Profile 360 is a data mart that combines data about managed objects—persons, organizations—within a single temporal model: their identities, roles, states, links, interaction histories, documents, events, calculated features, forecasts, intervention plans, obtained results. Customer 360, Client 360, digital twin capabilities become parts of this shared data product.

The platform continuously collects signals about Profile 360 objects—persons, organizations—compares their observed state with goals, norms, past states, relevant groups, formulates hypotheses, predicts the outcome of a potential intervention. An action is performed through an application, employee, partner or communication channel, while the response plus result return to the profile. This cybernetic feedback mechanism changes more than the state or behavior of the objects of interest: MedIntegra adjusts its own data, rules, models, interaction methods, subsequent actions.

Economics emerges within this cycle. Positive cash flow serves as energy for the business system: it is generated through service delivery, product sales, intermediation when an offer or intervention reaches the right persons or organizations, in the right place, at the right time. Reducing cash outflow is equally important because it arises from customer loss, poor-quality or delayed services, regulatory violations, problems with partners or corporate clients. Inflow plus outflow forecasts rely on many temporal attributes, links, correlations. Profile 360 turns this context into managed actions that increase sales, promotion efficiency, service quality, precision of patient intervention at every stage of interaction with the healthcare system.

This is especially important for MedIntegra. The company connects doctor booking, a healthcare marketplace, telemedicine, documents, remote monitoring, a partner network, corporate health programs. It earns money from completed services, patient retention within the ecosystem, efficient partner utilization, corporate program renewals, lower service costs. At the same time, it is responsible for the quality of the patient journey. Customer, financial, operational, medical indicators therefore enter the same management loop: conversion, availability, cost, risk, adherence, health status, treatment outcome.

The article defines the profile structure, roles, basic feature groups while leaving a comprehensive medical model outside the current level of detail. The source catalog shows the potential data space. The practical cases below distinguish proven industry precedent from a MedIntegra design hypothesis. A number stated next to a case is a published result from a specific organization; a financial forecast for MedIntegra requires its own pilot.

## Profile 360 as a Management Loop

Kimball and Inmon structure the analytical space differently. In Kimball's approach, a dimensional data mart is designed from a measurable business process: the process plus grain are selected first, followed by dimensions plus facts. The physical model takes the form of a star with a fact table in the center, denormalized dimensions around it. A fact row corresponds to a measurable process event, so a booking event naturally becomes the center for doctor booking, a payment for payment analysis, a medical episode for consultation analysis [[Kimball Group, Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/), [Star Schemas and OLAP Cubes](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/star-schema-olap-cube/)].

Inmon starts from the top: an integrated, subject-oriented, temporal enterprise data warehouse forms a normalized foundation from which dependent consumer data marts are built. The comparison diagram represents this normalization direction as a snowflake: dimensions are decomposed into related hierarchical tables, reducing duplication at the cost of additional joins [[Wiley, Corporate Information Factory](https://www.wiley-vch.de/en/areas-interest/computing-computer-sciences/computer-science-17cs/database-data-warehousing-technologies-17csb/corporate-information-factory-978-0-471-39961-2), [IBM, Snowflake schema](https://www.ibm.com/think/topics/data-warehouse)].

Profile 360 changes the model's point of assembly: the center becomes the persistent identity of a person or organization, its roles, state, history, relationships, calculated features, intervention plans, intervention results. The question “How many bookings were canceled during the week?” remains in a process data mart. A profile answers a different class of questions: “Who is this person, which roles do they perform, what is happening to them, how does their state differ from the expected state, which action is appropriate now, what changed after the previous action?”

Process models plus profile models complement each other. Facts become observations from which the profile is built; the profile returns segments, states, features to process analysis. A snowflake represents normalized dimensions in a dimensional model rather than serving as a synonym for the Inmon approach: classical Inmon describes a normalized enterprise data warehouse on top of which consumer data marts may be built. Profile 360 adds an object-centered model, role semantics, an action loop to these approaches.

[![Comparison of Star, Snowflake, Profile 360 schemas](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ST-SN-PR.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ST-SN-PR.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ST-SN-PR.svg)

The same person may be a patient, a doctor at a partner clinic, a MedIntegra employee, a representative of a corporate client. In process models, that person naturally appears in several dimensions plus facts. Profile 360 connects all these records within a single Person Profile while semantically distinguishing role contexts inside the shared model. Similarly, one legal entity may simultaneously be a medical organization, supplier, partner, corporate client: Organization Profile combines the organization's data, roles, relationship network around a shared identifier.

Physically, Profile 360 is implemented as a data product with shared identity plus semantics across several projections: historical analytical, operational, streaming, search, graph, file, AI-oriented. These projections are optimized for different uses while jointly describing the objects, connecting observation, decision, action, result.

## Profile 360 Data Lifecycle

The lifecycle model connects the stages of work with data, participant responsibilities, the result of each stage, feedback that drives continuous development of the data mart. It shows the path of data from defining a need plus connecting sources through use, value assessment, refresh, archiving or disposal.

The Profile 360 data lifecycle consists of seven stages. Data Delivery remains a separate stage for organizing delivery, while actual data transfer plus exchange belong to Data Use.

<div align="center">

[![Profile 360 data lifecycle](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LC.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LC.svg)

</div>

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LC.svg)

### 1. Data Collection

- **Data need decomposition** *(Analysts)*: convert requirements from the previous cycle into a list of required entities, facts, attributes, links, history, granularity, refresh frequencies.
- **Data source discovery plus analysis** *(Analysts)*: find sources containing the required data, assess their composition, coverage, semantics, availability, lawful use, quality, freshness, cost, stability, connection method.
- **Source data profiling** *(Analysts / Data Engineers)*: analyze schemas, types, formats, completeness, uniqueness, distributions, duplicates, anomalies, logical errors, refresh frequency.
- **Contract definition plus source connection** *(Analysts / Data Engineers)*: define keys, fields, semantics, grain, quality requirements, schema-change rules, acquisition mode, technical connection method.
- **Ingestion pipeline development** *(Data Engineers)*: create connectors, error-handling rules, data-flow orchestration logic.
- **Data ingestion** *(Data Engineers)*: receive data through CDC, APIs, Kafka, files, batch extracts, then store it in the Landing Layer or event topics with technical metadata. Initial entry by physicians or other users occurs in source systems rather than constituting ingestion into the platform.

### 2. Data Normalization & Standardization

- **Core model design plus extension** *(Analysts / Data Engineers)*: extend Raw Vault plus Business Vault with new hubs, links, satellites, reference entities, their attributes.
- **Transformation pipeline development** *(Data Engineers)*: implement rules for validation, parsing, cleansing, transformation, matching, loading.
- **Normalization plus quality control** *(Data Engineers)*: align types, formats, units of measure, values with common rules, process duplicates, missing values, contradictions, invalid records.
- **Semantic standardization plus entity resolution** *(Analysts / Data Scientists)*: map local codes to shared classifications, connect records from different sources, form unified identifiers for persons plus organizations.
- **Relational core materialization** *(Data Engineers)*: load normalized data into Raw Vault plus Business Vault while preserving history, sources, validity periods.
- **Data description plus traceability** *(Data Stewards)*: register schemas, terms, quality-control results, data lineage from sources to the core.

### 3. Data Preparation & Storage

- **Profile 360 projection design** *(Analysts / Data Engineers)*: develop analytical, hot, graph, search, RAG, file, cache models for Person Profile plus Organization Profile.
- **Data preparation pipeline development** *(Data Engineers)*: implement denormalization, metric plus aggregate calculation, link construction, file processing, chunking, vectorization, indexing.
- **Sensitive data protection** *(Data Engineers / Data Stewards)*: classify personal plus medical data, anonymize files, tokenize plus pseudonymize data according to the purpose of a specific projection.
- **Profile 360 projection materialization** *(Data Engineers)*: build data marts, distribute prepared data among specialized stores according to its subsequent use.
- **Refresh plus quality control** *(Data Engineers / Data Stewards)*: propagate changes, corrections, deletions to every projection, verify consistency, document metrics plus business rules.

### 4. Data Delivery

- **Delivery contract design** *(Analysts)*: define available datasets, access points, request plus response structures, topics, volume limits, frequency limits, concurrency limits.
- **Access-control configuration** *(Analysts / Data Stewards / Security Officers)*: define RBAC plus ABAC policies for catalogs, tables, rows, attributes, indexes, graph objects, files, topics.
- **Access interface publication** *(Data Engineers)*: configure protected SQL, search, graph, file, cache, API, MCP access points plus streaming delivery topics.
- **Filtering plus dynamic masking configuration** *(Data Stewards / Data Engineers)*: transform or exclude sensitive data based on consumer, purpose, request context.
- **Delivery capacity management** *(Data Engineers)*: allocate resources, queues, timeouts, quotas, concurrency limits to serve consumers without overloading calculation processes or internal stores.

### 5. Data Use

- **Use by AI components** *(AI Engineers / Data Scientists)*: provide authorized analytical, search, RAG, graph data to models, agents, assistants through MCP Server or other interfaces.
- **Application consumption plus exchange** *(Patients / Physicians / Partners / Applications)*: request, receive, send, update Profile 360 data in booking services, telemedicine, workspaces, other business applications.
- **Operational plus commercial activity** *(Business Users)*: use data for service delivery, interaction personalization, offer formation, authorized business-process execution.
- **Analytics plus model development** *(Data Analysts / Data Scientists)*: perform ad hoc research, build BI analytics, test hypotheses, train plus evaluate ML models.
- **Use-result capture** *(Users / Applications)*: register decisions, completed actions, responses, new events for subsequent Profile 360 refresh.
- **Value measurement** *(Business Users / Data Analysts)*: calculate efficiency, productivity, decision-quality, data-demand, consumer-satisfaction indicators.

### 6. Data Value Analysis & Change Planning

- **Profile 360 value assessment** *(AI Enterprise Owner / Board / Product Owners)*: analyze achieved business results, data demand, decision quality, preparation costs, delivery costs.
- **Data gap identification** *(Analysts / AI Evolution Agent)*: identify missing attributes or links, insufficient source coverage, problems with quality, freshness, models, pipelines, interfaces.
- **Backlog creation plus prioritization** *(Product Owners / Analysts)*: select changes to sources, core models, Profile 360 projections, pipelines, policies, interfaces for the next cycle.
- **Business requirement definition** *(Business Users / Analysts)*: describe required data, analytical dimensions, functions, value indicators passed to Data Collection in the next cycle.
- **Data lifecycle status decisions** *(Data Stewards / AI Enterprise Owner / Board)*: determine which data remains active, must be refreshed, archived or disposed of.

### 7. Data Refresh, Archiving & Disposal

- **Compliance review** *(Data Stewards / Compliance Officers)*: compare the decision with mandatory retention periods, legal restrictions, consents, established disposal prohibitions.
- **Withdrawal from active use** *(Data Stewards / Data Engineers)*: stop delivery of selected data, close access, stop further refresh.
- **Data archiving** *(Data Engineers)*: create a consistent archive version, compress it, move it to long-term storage while preserving metadata, provenance, access policies.
- **Dependent data identification** *(Data Stewards / Data Engineers)*: identify related records in the core, Profile 360 data marts, graphs, indexes, caches, files, derived features, mapping tables.
- **Guaranteed disposal** *(Data Engineers)*: cascade deletion of selected data, destroy associated encryption or pseudonymization keys after mandatory retention periods expire.
- **Execution confirmation** *(Data Engineers / Security Officers)*: verify archiving or disposal results, release resources, update the catalog plus lineage without retaining disposed sensitive data.

The cycle closes as refresh, archiving, disposal transition into new data collection based on requirements formed during Profile 360 value analysis.

## Customer 360, Client 360, Digital Twin Capabilities

Profile 360 combines all Customer 360, Client 360, digital twin capabilities. Customer 360 forms a unified customer identity plus interaction history across sales, marketing, service. Client 360 applies the same principle to an organization, its contracts, products, contacts, service use, relationship economics. MedIntegra treats a person in the roles of buyer, patient, physician, employee, stakeholder, while treating an organization in the roles of client, clinic, insurer, supplier, partner, regulator or competitor, connecting these roles within a shared object model.

Profile 360 provides the common foundation within which Customer 360 is a customer projection of Person Profile, Client 360 is a commercial projection of Organization Profile. Modern CDPs implement part of this logic through source selection, deduplication, matching, unified profile formation; current Microsoft documentation describes this sequence while separately supporting links between contacts plus accounts [[Microsoft Dynamics 365 Customer Insights, Data unification overview](https://learn.microsoft.com/en-us/dynamics365/customer-insights/data/data-unification), [Create a unified business contact profile](https://learn.microsoft.com/en-us/dynamics365/customer-insights/data/b2b/data-unification-contacts)].

A digital twin adds dynamic state, synchronization with a real object, the ability to evaluate its behavior or the result of an intervention. NIST associates a digital twin with a purpose-driven digital representation of a real object or process plus synchronization at a specified frequency or fidelity [[NIST IR 8356](https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8356.pdf)]. At MedIntegra, this capability emerges from the combination of temporal profile state, streaming observations, forecasts, intervention scenarios, feedback; a separate block named Digital Twin is unnecessary. For a patient, it may represent individual risk dynamics plus response to a program; for a clinic, the state of demand, resources, quality, finances; for a corporate client, population health, program use, achievement of agreed goals.

Profile 360 data refreshes at different frequencies: Online, T−1 freshness, weekly, every ten days, monthly, quarterly, semiannually, annually or across the entire available period. Every attribute is temporal: its validity periods plus change history are retained, enabling the system to determine its value at a specified point in time, reconstruct profile state for analysis of a decision or intervention result.

Digital twin capabilities require alignment of freshness with the dynamics of a specific object plus use case rather than a single maximum refresh frequency. Such a model requires persistent identity, time-observable state, relationships, forecasting or scenario comparison, controlled action, feedback. Customer 360, Client 360, the digital twin become different modes of using a shared profile product.

## Architectural Analogy with Palantir

Palantir is the architectural plus philosophical model closest to Profile 360. As the author of this article, I share its core principle: collect heterogeneous data about real objects in a unified semantic system, enrich it with logic, models, AI, embed analysis into working processes, turn a decision into a controlled action, return the result to the system. This philosophy directly influenced the choice of Profile 360 as the data product used to demonstrate the capabilities of the MedIntegra platform.

In Foundry, this role belongs to Ontology, an operational layer above datasets, virtual tables, models. It connects semantic elements—objects, properties, links—with kinetic elements—functions, actions, dynamic security. Palantir explicitly states that in some environments Ontology becomes a digital twin of the organization [[Palantir Foundry, Ontology overview](https://www.palantir.com/docs/foundry/ontology/overview)].

The kinetic dimension turns a shared data model into a management system. After search, comparison, object analysis, an Action changes state, creates a task, sends a notification or launches an external process. The Action log preserves the decision as an analyzable object, while the result becomes input for subsequent decisions [[Palantir Foundry, Action log](https://www.palantir.com/docs/foundry/action-types/action-log), [Object edits and materializations](https://www.palantir.com/docs/foundry/object-edits/overview)]. A closed loop emerges: integrated data → object model → analysis plus forecast → action → result → new state.

Modern Palantir strengthens this mechanism through AIP. Ontology brings data, logic, actions, security into one decision space; models plus agents receive linked enterprise context plus a set of authorized tools rather than an isolated document or table. Agents read objects, invoke functions, execute predefined actions, write changes back, use the complete decision history for the next cycle. Ontology MCP exposes the same objects, queries, actions to external AI agents as governed MCP tools [[Palantir, Why create an Ontology?](https://www.palantir.com/docs/foundry/ontology/why-ontology), [Agents](https://www.palantir.com/docs/foundry/agents/overview), [Ontology MCP](https://www.palantir.com/docs/foundry/ontology-mcp)]. The synergy comes specifically from the joint operation of comprehensive data, models, human decisions, AI capable of acting in the same domain context.

For Profile 360, the equivalents of Object Types are Person Profile, Organization Profile, role profiles, specialized profiles; Properties are source features plus calculated features; Links are relationships among persons, physicians, clinics, contracts, programs, medical episodes; Functions are rules, forecasts, calculation models; Actions are interventions through applications, employees, partners, channels. Analytical Tools Layer plus business applications become workspaces where a user or AI sees object state, compares options, applies an authorized action, observes the result.

Healthcare implementations provide practical confirmation. Tampa General Hospital reports a 28 percent reduction in patient wait time in the PACU, a 30 percent improvement in the nurse staffing ratio, an 83 percent reduction in time spent managing patient placement after schedules, current capacity, operational data were combined in Ontology plus action-oriented applications [[Palantir, Tampa General Hospital](https://www.palantir.com/impact/tampa-general-hospital)]. Nebraska Medicine deployed more than ten applications in less than a year; published results include more than 2,000 percent growth in discharge lounge use, an average one-hour reduction from discharge order to actual discharge, more than 1,200 payer-denial appeal letters prepared within three months [[Palantir, Nebraska Medicine](https://investors.palantir.com/news-details/2024/Nebraska-Medicine-and-Palantir-Announce-Pioneering-Partnership-to-Use-AI-Technology-to-Advance-Healthcare/)].

The NHS Federated Data Platform provides a national example. NHS defines its purpose as moving from insight to action: unified data supports operational adjustment, productivity improvement, care coordination [[NHS England, Our mission](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/nhs-fdp-explained/)]. By the end of March 2026, NHS reported 111,589 additional patients treated in operating theatres, 87,842 records safely proposed for removal from inpatient waitlists, 218,389 from outpatient waitlists following deployment of the relevant products [[NHS England, FDP uptake and benefits](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/impact/fdp-uptake-and-benefits/)]. NHS separately cautions that before-versus-after comparison without controlling for other variables does not by itself establish causality.

The market has also placed a high value on Palantir's ability to turn data plus AI into operational outcomes. On its first trading day, September 30, 2020, the stock closed at $9.50 with a market capitalization of about $15.7 billion; in July 2026, the price reached $123.46 with a market capitalization of about $296 billion—approximately 13 times plus 19 times higher, respectively [[Bloomberg, Palantir's first trading day](https://finance.yahoo.com/news/palantir-debuts-17-billion-value-175812288.html), [CompaniesMarketCap, Palantir market capitalization](https://companiesmarketcap.com/palantir/marketcap/)]. After the second-quarter 2026 results were released, the stock rose almost 30 percent in one day: revenue increased 93 percent year over year, US commercial revenue increased 149 percent [[Investor's Business Daily, Palantir Q2 2026](https://www.investors.com/news/technology/palantir-stock-palantir-earnings-news-q22026/)]. Stock prices do not prove the effect of a specific architectural decision, but together with revenue growth plus implementation results they show the scale of demand for operational systems that combine data plus AI.

MedIntegra can implement its own healthcare ecosystem Ontology based on Profile 360. The historical core, dbt models, ClickHouse, Kafka, Redis, OpenSearch, Neo4j, APIs, MCP, business applications become the means of implementing the same philosophy in an open composable architecture. As data plus AI expand, this system evolves from a data mart into an operational environment through which MedIntegra coordinates decisions, actions, feedback across the healthcare ecosystem available to it.

This philosophy takes concrete form in the MedIntegra Profile 360 structure: two base objects—a person, an organization—occupy its center, while their roles, states, links, specialized features are expressed through role profiles.

## MedIntegra Profile Role Structure

### Base & Role Profiles of a Person

Person Profile sits at the center of the person schema. It contains a persistent identity foundation plus common features permitted for the relevant purpose: core identity, contacts, digital context, demographics, household information, access plus well-being indices, behavioral plus social signals, attribute provenance, use restrictions.

Patient, Doctor, Employee, Stakeholder are semantically distinct parts of a single Person Profile. This structure supports independent development plus enrichment of each domain by adding sources, feature groups, calculations, specialized profiles while preserving their connection to the shared person identity. The patient has dedicated clinical state, disease, risk, insurance, financial, interest, engagement, care journey, document areas; the physician has quality, caseload, resource utilization, referral network, document areas; the employee has development, KPI, compensation, career, risk areas.

[![Person Profile schema](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/PER-PROF.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/PER-PROF.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/PER-PROF.svg)

All Person Profile attributes are temporal, but they may have different grains. Patient Disease Profile may contain an observation, disease state, medical episode or period aggregate; Doctor Quality Profile may contain metrics for an individual case, period, specialty, organization or full history. Role profiles plus specialized profiles do not separate data; they organize a unified semantic space for enrichment, search, analysis, feature calculation, AI use. Shared data creates a synergistic effect: every new source enriches the entire connected person model rather than a separate report, improving decisions across interactions with the healthcare ecosystem.

### Base & Role Profiles of an Organization

Organization Profile represents a legal, commercial or institutional organization while storing common feature groups: identity, ownership structure, operating status, market position, digital presence plus reputation, risks, financial health, external signals, information-artifact quality.

Role profiles describe the organization as a medical provider, corporate client, partner, supplier, pharmacy, insurer, regulator or competitor. They are not independent copies of the organization. Each role adds its own states plus metrics: licensing, capacity, clinical quality; program portfolio, client economics; contractual terms, delivery reliability; insurance coverage, reimbursement discipline; market overlap, competitive pressure.

[![Organization Profile schema](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ORG-PROF.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ORG-PROF.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/ORG-PROF.svg)

Together, Person Profile plus Organization Profile describe the entire relationship ecosystem. A patient is linked to a program, physician, clinic, insurer, employer; a physician is linked to organizations, specialties, schedules, patient episodes; a clinic is linked to sites, contracts, resources, quality, demand. The relationship graph complements relational projections while preserving data provenance plus temporal definition.

The catalog of potential sources plus feature groups is attached separately. The current file contains 663 rows, 38 profiles, 227 unique profile–feature group combinations, 85 unique sources. This represents only a small part of the data-space map that requires mandatory ingestion into the Profile 360 data mart. Every source is assessed for lawful use, quality, cost, freshness, impact on a specific decision.

Download [Profile_360_Data_Sources.xlsx](https://github.com/sazontov/portfolio/raw/refs/heads/main/Profile_360_Data_Sources.xlsx) file.

## Profile 360 Data Flows

[![Profile 360 Data Flows](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/FLOWS.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/FLOWS.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/FLOWS.svg)

**Sources → Integration, Ingestion, Landing → Raw Vault, Business Vault → matching, calculation, segmentation, enrichment → Profile 360 projections → AI, Delivery → analytical tools, applications, channels → users → new events.**

Sources reside outside the Data, ML and AI Platform. After discovery, analysis, connection, batch data enters Landing, events enter Ingestion Topics, files enter through a protected file flow. The content is stored together with its source, acquisition time, load identifiers, other technical metadata.

From Landing, data moves into Raw Vault, where its received representation plus source history are retained, then into Business Vault, where normalization, standardization, common rules are applied. Person plus organization records are matched using deterministic plus probabilistic keys; the matching result retains source identifiers, rule version, confidence, merge/split history.

Normalized core data plus operational events enter matching, calculation, segmentation, enrichment. Profile 360 Analytical Datamart dbt Jobs build the historical Analytical Profile; the event stream updates Hot Profile; Enrichment Topics carry events for stream enrichment; AI/ML Jobs calculate forecasts, classifications, embeddings, recommendations.

Specialized projections are materialized from the shared analytical foundation: In-Memory Profile for fast key-based access, Graph Profile for person plus organization relationships, Online RAG Profile for search plus RAG, Profile Files for documents. They use a shared identity plus semantics while refreshing according to their own freshness contracts—from Online plus T−1 through weekly, ten-day, monthly, longer-period calculations.

AI receives linked profile data, returns calculated context to the cycle. Delivery Layer plus Gateway expose analytical, streaming, graph, search, file, API projections to analytical tools, applications, channels. Actions by users, applications, the contact center, partners create new events—impressions, responses, bookings, services, payments, medical observations, outcomes—that re-enter ingestion plus refresh Profile 360.

## Implementing Profile 360 on the Platform

[![C3 diagram of Profile 360 implementation](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DP-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DP-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DP-C3.svg)

Profile 360 is built through a platform-product approach. The platform provides reusable services for ingestion, storage, transformation, orchestration, calculation, delivery, analytics, AI, security, observability. The product deploys its own data models, code, jobs, configurations, quality rules, policies, interfaces, SLOs on these services. A separate platform is not built for a new product; existing capabilities are specialized for its semantics plus business cycle.

Person Profile plus Organization Profile structures are implemented in a shared historical core model, analytical tables, relationship graph, search plus RAG indexes, hot plus in-memory projections, files, event streams. Role profiles plus specialized profiles become semantic areas of this unified model. Attributes retain temporal definition plus provenance, while different grains plus calculation frequencies coexist without breaking object identity.

The seven lifecycle stages receive concrete platform implementations. Data Collection is performed by Data Ingestion Layer, Landing, source-connection orchestration; Data Normalization & Standardization by Raw Vault, Business Vault, dbt, quality checks; Data Preparation & Storage by data-mart jobs, AI/ML Enrichment Jobs, Graph Loader, Search & RAG Builder, stream enrichment, specialized stores; Data Delivery by Delivery Layer plus Gateway; Data Use by analytical tools, AI, applications, channels. Use results return as events, Data Value Analysis & Change Planning forms requirements for the next cycle, Data Refresh, Archiving & Disposal propagates refresh, archiving, disposal decisions across every dependent projection.

Pink areas show which platform services carry Profile 360 product specialization: Dagster capabilities, dbt jobs, AI/ML jobs, Search & RAG Builder, Graph Loader, stream enrichment, APIs, other executable elements. Blue arrows plus labels expose product-specific data exchanges. For example, the general Data Core Layer → Data Marts Layer relationship is decomposed into Profile 360 dbt Jobs reading Raw Vault plus Business Vault, while the general Data Marts Layer → Data Delivery Layer relationship becomes separate analytical, hot, graph, search, RAG, file, streaming profile flows.

The architecture diagram therefore connects three representations of one product: conceptual schemas define existing objects, roles, features; the lifecycle model defines how the product develops plus operates; the flow diagram shows data movement; the C3 model identifies the services, jobs, stores, relationships that implement them.

The unified semantic model remains intact, while access policies are applied to specific uses plus deliveries. A consent change, matching correction, attribute update or file disposal propagates to analytical, graph, search, streaming, cache projections with lineage preserved. The Data & AI Lab creates plus validates new models or product changes, after which released versions run on the platform's production services.

## Practical Management Loops & Economics

The following 48 cases show how to close the profile loop on a business outcome. Every case must have an owner, permitted action, baseline, intervention cost, target KPI, method for measuring incremental effect. Industry figures demonstrate mechanism feasibility; they enter the MedIntegra financial model only after its own pilot.

### Revenue Growth & Patient Retention

1. **Search-to-booking conversion.** Patient Profile connects intent, symptoms, geography, availability, insurance coverage, prior experience; Appointment Booking recommends a relevant specialist plus prefills known data. Revenue comes from more paid bookings plus lower acquisition cost. Dasa reported a 10 percent increase in booking conversion after adding medical-order recognition to the patient journey [[Google Cloud, Dasa](https://cloud.google.com/customers/dasa)]. MedIntegra metrics: completed bookings, margin per session, CAC payback.

2. **Abandoned booking recovery.** The profile records the stage where a person stopped, the cause of the difficulty, the permitted channel. The system offers to continue from the saved step, involves an operator only for high-value or complex cases, compares the result with a no-contact group. The economic effect is recovered revenue at a controlled contact cost; metrics are incremental conversion, rescued-booking cost, contribution margin.

3. **Filling cancellations plus open slots.** When a patient cancels a visit, the clinic profile shows released capacity while Patient Profile identifies people for whom the service, time, location are suitable. A short sequence of push notification, SMS or phone call turns a perishable slot into a delivered service. NHS specifically identifies improved response to last-minute slot availability as a benefit of outpatient coordination [[NHS England, FDP uptake and benefits](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/impact/fdp-uptake-and-benefits/)]. Revenue is calculated from recovered slot margin after contact cost plus discount.

4. **Preventive plus annual visits.** The profile identifies people with an open care gap, checks contraindications plus channel, offers a booking, observes actual completion. This creates service revenue while reducing future risk in value-based contracts. One Innovaccer case reports a 36 percent increase in wellness visits plus projected savings of $330,000 on a $64,000 investment, a 5.2x ROI [[Innovaccer, Unified Patient Journey](https://innovaccer.com/resources/case-studies/texas-based-health-system-unified-patient-journey)]. Core MedIntegra metrics are visit uplift, margin, cost per closed gap.

5. **Personalized communication instead of mass outreach.** The profile combines preferred channel, availability, response history, current need. Frequency, content, contact timing are selected for a specific person. Carle Health reported an 87 percent response rate, diagnostic revenue growth, expected savings of more than $8 million after data unification plus personalized outreach [[Microsoft Customer Story, Carle Health](https://www.microsoft.com/en/customers/story/23790-carle-health-dynamics-365-customer-insights)]. Primary MedIntegra metrics are booked services, delivered services, margin, contact cost, unsubscribe count; open rate remains an intermediate indicator.

6. **Next useful service.** After a consultation or diagnostic procedure, the system sees an incomplete plan, compatible services, availability, restrictions, then proposes the next clinically justified step: laboratory work, follow-up visit, monitoring or rehabilitation. Value comes from reducing breaks in the journey; aggressive cross-selling would conflict with the purpose of a medical profile. Metrics are completed-plan share, time to next step, revenue per episode, clinical outcome.

7. **Reactivation of inactive patients.** A change in interaction frequency, incomplete plans, attrition signals form a hypothesis about relationship loss. MedIntegra selects a reactivation scenario based on the cause while avoiding contact without a medical or customer-service basis. Value comes from preserved lifetime value plus repeat margin; reactivation, retained revenue, return cost are measured rather than message volume.

8. **Retention within the partner network.** Doctor Profile plus Medical Organization Profile support referral to a suitable in-network provider based on quality, availability, distance, contract. This reduces referral leakage while retaining downstream service revenue. In an Arcadia case, a transitional care program was associated with a 15 percent increase in participant retention within a Medicare ACO, $1.8 million in savings, $3 million in incremental fee-for-service revenue [[Arcadia, Transitional care management](https://arcadia.io/resources/how-transitional-care-management-creates-value-across-multiple-payment-models)]. MedIntegra metrics are in-network completion plus journey margin.

9. **Service-line development.** Competitor, Doctor, Patient, Medical Organization Profiles connect local demand, unmet needs, specialist availability, competitive supply. The company can open additional hours, connect a partner or launch a new service package where the profiled population confirms demand. One Innovaccer case links segmentation plus personalized journeys to a 33 percent increase in bookings plus a 23 percent improvement in customer ratings [[Innovaccer, Patient acquisition](https://innovaccer.com/resources/case-studies/how-a-leading-cin-leveraged-innovaccer-patient-crm-solution-to-drive-patient-acquisition-and-redefine-its-market-engagement-strategy)]. Value comes from new revenue plus market share at a defined utilization level.

10. **Corporate program renewal.** Corporate Client Profile connects contract terms, population composition, service utilization, SLA performance, risk dynamics, satisfaction, aggregated outcomes without exposing individual employee medical data. MedIntegra identifies non-renewal risk in advance, proposes a coverage change or program for an affected group, demonstrates measurable impact. Economics comprise retained ARR, contract expansion, lower service cost; KPIs comprise renewal, expansion, gross margin, achievement of agreed health outcomes.

### Health Management & Cost of Care

11. **Population risk stratification.** Patient Profile ranks people by event probability, risk manageability, expected benefit, program cost. The care team receives a queue of people most likely to benefit from intervention. In an Innovative Healthcare Collaborative of Indiana case, analytics plus program changes produced $28.3 million in annual cost reduction, 307 fewer readmissions, 5,600 additional days at home [[Health Catalyst, Improved inpatient utilization](https://healthcatalyst.com/learn/success-stories/value-based-care-ihci)]. MedIntegra measures PMPM, avoided events, net savings after program cost.

12. **Transition from hospital to home.** On a discharge event, the profile creates tasks for medications, equipment, follow-up visit, patient contact, assigns owners, tracks completion. CHESS Health Solutions reported a 23 percent reduction in 30-day readmissions across the supported population plus more than $3 million in created value [[Innovaccer, CHESS Health Solutions](https://innovaccer.com/resources/case-studies/chess-health-solutions)]. Economics depend on the payment model: avoided penalties, avoided costs, shared savings or preserved contract quality.

13. **Readmission prevention.** Risk, discharge summary, social factors, interaction history are compared with the patient's actual ability to follow the plan. A high score without action is useless; the cycle must end with contact, a visit, treatment adjustment or escalation. Allina Health associates 420 prevented readmissions with $3.2 million in annual variable savings [[Health Catalyst, Care transitions](https://www.healthcatalyst.com/learn/success-stories/care-transitions-allina-health)]. KPIs are incremental reduction, support cost, days at home.

14. **Reduction of avoidable ED visits.** The profile identifies recurring visit causes, lack of primary care, deterioration of a chronic condition; the patient is offered telemedicine, an urgent outpatient slot or contact with a care manager. PSW reported a 12 percent reduction in avoidable ED visits for UTI plus lower skilled nursing facility utilization after data unification plus real-time ADT [[Innovaccer, PSW 360-degree Patient View](https://innovaccer.com/resources/case-studies/psw-leveraged-innovaccers-capabilities-to-get-a-360-degree-patient-view-to-enhance-healthcare-outcomes)]. Value comes from avoided cost in risk contracts plus released emergency capacity.

15. **Post-acute care selection.** After discharge, the system compares available SNFs by price, readmission rate, distance, fit with patient needs, then tracks length of stay plus return. In an Innovaccer case, this approach was associated with a 30 percent reduction in SNF costs, a 12 percent reduction in unnecessary SNF visits, a 2 percent PMPM reduction [[Innovaccer, Reducing SNF Costs](https://innovaccer.com/resources/case-studies/reducing-snf-costs)]. For MedIntegra, this is simultaneously an Insurer, Partner, Patient Profile case.

16. **Digital chronic-disease plan.** Home measurements, prescriptions, application events, personal baseline form a daily plan; a deviation creates an early alert for the team, while patient response refines the next step. Wellframe describes real-time delivery of engagement data to the team, up to $2,000 lower cost of care per patient, tenfold return on care management, an 80 percent increase in weekly engagement [[Google Cloud, Wellframe](https://cloud.google.com/customers/wellframe-looker/)]. KPIs are adherence, escalation latency, acute events, net cost.

17. **Medication adherence.** Patient Clinical, Disease, Engagement, Financial Profiles show more than a missed dose: they identify a likely cause such as price, side effect, misunderstanding of the regimen, drug unavailability or forgetfulness. The intervention ranges from a reminder to consultation, pharmacy change or physician contact. Value comes from lower complication costs plus better contract outcomes; metrics are days covered, clinical indicator, cost per successful intervention.

18. **Screening plus vaccination.** The profile forms only a clinically eligible audience, excludes completed procedures, selects a channel. Arcadia reports closure of 12 percent of gaps among 5,000 patients with diabetes, 13 percent among 80,000 cancer-screening recipients, 29 percent in an annual wellness visit campaign after targeted outreach [[Arcadia, Scale patient engagement](https://arcadia.io/resources/scale-patient-engagement)]. Economics comprise completed services, quality bonuses, avoided late-stage cases.

19. **Early detection of an unrecognized condition.** The RAG projection plus NLP extract signals from unstructured records, the profile compares them with program criteria, sends candidates for clinical review. In a Pangaea Data pilot involving 8,483 patients, the system found 253 additional cachexia cases beyond 41 known cases; the source describes a reduction in early-treatment cost from £10,000 to £5,000 plus a modeled estimate of potential savings rather than a guaranteed national result [[Microsoft Customer Story, Pangaea Data](https://www.microsoft.com/en/customers/story/1708249393204125085-pangaea-data-microsoft-azure-united-kingdom)]. MedIntegra must measure confirmed cases, time to treatment, net benefit.

20. **Remote cardiac monitoring after stroke.** A device creates an observation stream, the profile links it to risk plus the care plan, an algorithm identifies an event, a physician confirms the action. A study published by Philips associates initial mobile cardiac telemetry with a 4.6-fold increase in atrial fibrillation detection plus more than $4 million in savings in a modeled cohort of 1,000 patients [[Philips, Remote cardiac monitoring](https://www.usa.philips.com/a-w/about/news/archive/standard/news/press/2022/20220309-new-post-cryptogenic-stroke-remote-telemetry-study-demonstrates-increased-atrial-fibrillation-detection.html)]. This is a complete digital-twin-like cycle: “signal → decision → therapy → repeated observation.”

### Capacity, Patient Flow, Productivity

21. **Patient placement, bed management.** Patient Profile stores care needs plus readiness for transfer; Organization Profile stores the state of beds, units, staff, constraints. A recommendation becomes a task for a specific team, measured by actual placement time. Tampa General reports an 83 percent reduction in time spent managing patient placement [[Palantir, Tampa General Hospital](https://www.palantir.com/impact/tampa-general-hospital)]. Economics comprise earlier admission of the next patient, fewer delays, lower dispatch labor.

22. **Removal of discharge barriers.** The patient profile augments the planned discharge date with incomplete documents, transport, equipment, social placement, owner. An NHS case from North Tees and Hartlepool associated real-time task plus blocker tracking with a 36 percent reduction in long stays of 21 days or more [[NHS England, Discharge delays](https://www.england.nhs.uk/long-read/new-data-led-solution-reduces-delays-to-patient-discharges/)]. Value comes from released bed-days plus lower stay cost, but the KPI must include safe discharge plus readmission.

23. **Reduction of total length of stay.** The system compares LOS across clinically comparable groups, identifies delay stages, launches improvement, observes results for each profile plus unit. MultiCare reported a 0.6-day LOS reduction plus $24 million in annual savings [[Health Catalyst, LOS Improvement](https://healthcatalyst.com/learn/success-stories/reducing-hospital-length-of-stay-multicare)]. For MedIntegra, the indicator becomes financial value through daily cost, available capacity, additional demand served.

24. **PACU, operating-room capacity forecasting.** Surgical schedule, case complexity, bed need, actual flow form a congestion forecast. The coordinator changes timing, reallocates staff or reserves a resource, then compares forecast with actuals. Tampa General reports 95 percent PACU model accuracy plus a 28 percent reduction in hold time; Nebraska Medicine uses AIP to forecast OR plus PACU bed demand [[Palantir, Tampa General Hospital](https://www.palantir.com/impact/tampa-general-hospital), [Nebraska Medicine](https://investors.palantir.com/news-details/2024/Nebraska-Medicine-and-Palantir-Announce-Pioneering-Partnership-to-Use-AI-Technology-to-Advance-Healthcare/)]. Value comes from more procedures at the same capacity plus less overtime.

25. **Operating list planning.** The patient profile contains readiness, priority, constraints; Doctor Profile plus Organization Profile contain team, equipment, duration, availability. NHS Inpatients CCS offers transparent rules for planning up to twelve weeks ahead; by the end of March 2026, NHS associated the product with 111,589 additional patients treated [[NHS England, Inpatients CCS](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/solution-exchange/solution-exchange-product-catalogue/inpatients/), [FDP uptake and benefits](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/impact/fdp-uptake-and-benefits/)]. Economics are incremental contribution margin per available theatre hour.

26. **Waitlist validation, prioritization.** Profile 360 identifies duplicates, already delivered services, changed needs, longest-waiting patients, after which an authorized employee validates the record. NHS reports tens or hundreds of thousands of inpatient plus outpatient entries safely proposed for removal [[NHS England, FDP uptake and benefits](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/impact/fdp-uptake-and-benefits/)]. Value comes from less administrative work, more accurate demand forecasts, fewer empty slots; safety requires human confirmation before removal.

27. **Clinical workforce allocation.** Employee Profile, Doctor Caseload Profile, Organization Profile connect skills, shifts, actual workload, flow forecast. The system proposes reassignment or schedule change, a manager approves the action, the next cycle measures workload, overtime, quality. Tampa General reports a 30 percent improvement in nurse staffing ratio [[Palantir, Tampa General Hospital](https://www.palantir.com/impact/tampa-general-hospital)]. Economics comprise lower agency spend plus overtime, greater available capacity within safety constraints.

28. **Flow management through a command center.** ED events, beds, diagnostics, transport, discharge are assembled into a shared operational picture rather than independent screens. The team sees the nearest constraint, applies an action, measures throughput. A Queen's Health System case reports $22 million in savings, revenue growth, improved patient flow after data-informed capacity management plus deployment of a command center [[Health Catalyst, Optimizing Patient Flow](https://healthcatalyst.com/learn/success-stories/patient-flow-the-queens-health-system)]. Metrics are door-to-bed, LOS, boarding, cancellations, incremental margin.

29. **Outpatient space utilization.** Appointment, Doctor, Organization Profiles calculate demand for rooms, show available capacity, allow a unit to request an additional session. Texas Children's reported 550 additional visits plus $86,000 in incremental revenue over six months [[Health Catalyst, Space Utilization](https://www.healthcatalyst.com/learn/success-stories/space-utilization-texas-childrens-hospital)]. This simple case shows how an object profile turns real estate plus schedules into managed revenue-generating capacity.

30. **Inter-organizational patient transfer, crisis management.** A shared Patient Profile plus organization profiles support finding available network capacity, checking patient suitability, transferring context, tracking care. The NHS Shared Patient Tracking List supports the entire cross-organizational transfer workflow [[NHS England, Shared Patient Tracking List](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/solution-exchange/solution-exchange-product-catalogue/shared-patient-tracking-list-sptl/)]. During a crisis, the same model becomes an operations center: Tampa General reported creating a hurricane response application in less than 24 hours. Economics comprise retained network revenue, less idle capacity, lower disruption losses.

### Margin, Quality, Supply, Financial Cycle

31. **Reduction of unwarranted clinical variation.** Patient Profile plus Doctor Profile support comparison of similar cases, identification of pathway deviations, discussion of causes, verification of change results. WakeMed associates its analytics program with $10 million in savings [[Health Catalyst, Clinical Transformation](https://healthcatalyst.com/learn/success-stories/clinical-transformation-wakemed)]. Value comes from eliminated unnecessary actions plus complications, but the profile must monitor outcomes so savings do not become lower quality.

32. **Prevention of hospital-acquired infections.** Patient, unit, clinical-practice profiles identify deviation from testing criteria, create a task, observe the infection rate. Community Health Network reported a 31.8 percent relative reduction in hospital-onset C. difficile, 33 prevented cases, $855,000 in annual savings [[Health Catalyst, C. difficile](https://healthcatalyst.com/learn/success-stories/hospital-acquired-c-diff-chnw)]. The KPI connects safety, cost, process adherence.

33. **Reduction of unnecessary tests, blood use.** Patient state is compared with ordering criteria, the physician receives an explainable alert, the organization observes safety outcomes. In Allina's cardiovascular program, published results include a 62 percent reduction in troponin orders after the third test, a 96 percent reduction in CK-MB orders, 886 fewer blood units per year; total program impact reached $75 million in savings/revenue over four years [[Health Catalyst, Cardiovascular Care](https://healthcatalyst.com/learn/success-stories/cardiovascular-care-allina-health)]. Value comes from avoided tests plus supplies without worse outcomes.

34. **Surgical supply standardization.** Doctor Artifact, Procedure, Supplier, Organization Profiles show actual utilization, cost, outcome, preference-card variation. Banner Health reported a $3.2 million reduction in surgical supply costs over 15 months [[Health Catalyst, Surgical Supply Costs](https://healthcatalyst.com/learn/success-stories/surgical-preference-cards-banner-health)]. The cycle closes with surgeon agreement on the standard plus outcome monitoring rather than a unilateral ban on expensive materials.

35. **Inventory management, supplier risk.** Supplier Profile plus Medical Organization Profile connect inventory, consumption, lead time, price, reliability, item criticality. A shortage forecast triggers redistribution among sites, an order change or search for an alternative; the result returns as fill rate, stockout, working capital. Palantir describes a similar closed loop for inventory balancing, alerts, disruption-response planning [[Palantir, Supply Chain](https://www.palantir.com/offerings/supply-chain/)]. Economics comprise less waste, fewer shortages, fewer emergency purchases, less frozen capital.

36. **Revenue recovery from medical equipment, supplies.** The profile connects indication, availability, dispensing, billing, replenishment, preventing an order from being lost between clinic plus supplier. Community Health Network reported nearly $1 million in incremental revenue plus 5 percent growth in DME revenue after standardization plus insourcing of bracing [[Health Catalyst, Durable Medical Equipment](https://www.healthcatalyst.com/learn/success-stories/durable-medical-equipment-chnw)]. KPIs are capture rate, margin, time to item receipt, outcome.

37. **Payer denials, appeals.** Patient, Insurer, Encounter, Artifact Profiles assemble medical justification, coding, coverage terms, denial history. AI prepares an appeal draft, a specialist reviews plus sends it, payment plus recovery time close the cycle. Nebraska Medicine reported more than 1,200 AI-powered appeal letters in less than three months; the R1–Palantir partnership targets automation of coding, billing, denials management plus improved cash flow [[Nebraska Medicine](https://investors.palantir.com/news-details/2024/Nebraska-Medicine-and-Palantir-Announce-Pioneering-Partnership-to-Use-AI-Technology-to-Advance-Healthcare/), [R1 R37](https://investors.palantir.com/news-details/2025/R1-Launches-R37-An-AI-Lab-to-Transform-Healthcare-Financial-Performance-in-Exclusive-Partnership-with-Palantir/)]. Value comes from recovered revenue, lower cost-to-collect, faster cash conversion.

38. **Coding accuracy, risk adjustment.** The patient profile combines diagnoses, documents, evidence, flags a potential omission, leaves confirmation to the physician. One Innovaccer network reported $4 million in savings from replacing its prior solution plus a reduction in projected annual data-management plus population-health spending from $21.1 million to $8.2 million [[Innovaccer, Improving Risk Management](https://innovaccer.com/resources/case-studies/improving-risk-management-with-the-innovaccer-health-cloud)]. MedIntegra KPIs are confirmed completeness, physician time, audit findings, net contract value rather than maximum coding.

39. **Prior authorization, coverage navigation.** Patient Insurance Profile, the care plan, insurer rules support early identification of required authorization, document collection, proposal of an acceptable alternative. This reduces cancellations, uncompensated care, treatment delays. Economics comprise a higher clean authorization rate, fewer manual touches, retained revenue; safety means no automated denial without an established review process.

40. **Organization relationship profitability, risk.** Corporate Client, Partner, Supplier, Insurer Profiles compare contractual prices, SLA performance, volume, quality, service cost, receivables, risk. MedIntegra can revise terms, direct demand to a more reliable partner, remediate a violation or exit an unprofitable configuration. The relationship graph helps identify affiliations plus anomalous chains; value is measured through contract contribution margin, leakage, working capital, avoided loss rather than revenue alone.

### People, Research, New Products

41. **Physician-network, workload management.** Doctor Quality, Caseload, Utilization, Network Profiles show quality, availability, referral flow, the specialist's role in the network. MedIntegra can redistribute bookings, develop a scarce specialty, support a physician with growing workload or recruit a new partner. Economics comprise more completed services, less leakage, higher physician retention; constraints comprise case-mix adjustment plus prohibition of ratings based on incomplete data.

42. **Employee health, retention.** Employee Growth, KPI, Career, Risk Profiles plus health context available in aggregated form reveal team overload, skill gaps, absence patterns, attrition risk. The intervention becomes a shift change, training, support or internal mobility rather than concealed discrimination. Economics comprise lower agency spend, lower attrition, less lost capacity; individual medical information is not disclosed to the employer without a separate lawful basis.

43. **Clinical-trial cohort identification.** Patient Clinical, Disease, Artifact Profiles plus Genomic features support definition of criteria, identification of a potential cohort, transfer of the list for authorized clinical review. Palantir describes unifying more than 100 oncology trials containing data from over 25,000 patients into a comparable model [[Palantir, Clinical Data Integration for R&D](https://www.palantir.com/impact/clinical-data-rd/)]. Economics comprise lower feasibility time plus cost, faster enrollment, earlier results.

44. **Site selection, participant recruitment.** Organization Profile shows site experience, population, recruitment speed, data quality, resources, regulatory readiness; Patient Profile shows a potentially available cohort without premature identity disclosure. The system forecasts recruitment, observes actual pace, adjusts the plan. Economics comprise fewer idle sites, fewer protocol amendments, fewer development months; KPIs are time-to-first-patient, enrollment rate, cost per enrolled participant, diversity.

45. **Reuse of studies for safety, efficacy.** Harmonized profiles support comparison of treatment, concomitant therapy, adverse events across trials while preserving provenance plus access. In a published Palantir case, a unified oncology trial collection was used to analyze cardiac adverse events from combined radiation plus immuno-oncology, the impact of antibiotics on immunotherapy efficacy [[Palantir, Clinical Data Integration for R&D](https://www.palantir.com/impact/clinical-data-rd/)]. Value comprises new evidence without launching a separate study plus earlier risk detection.

46. **Real-world evidence, personalized medicine.** Profiles connect EHR, imaging, claims, outcomes into longitudinal cohorts suitable for research after de-identification plus purpose control. OneMedNet plus Palantir announced integration of a network containing more than 5 billion claims plus 131 million clinical exams across 1,750 sites to form regulatory-grade cohorts [[Palantir, OneMedNet](https://investors.palantir.com/news-details/2025/OneMedNet-Selects-Palantir-to-Advance-Healthcare-AI-and-Data-Analytics/)]. MedIntegra can generate revenue through research contracts plus shorter time to market, but only with a proven right of use.

47. **Federated learning across medical organizations.** Organization Profiles describe available datasets, quality, restrictions, while models train locally without centralizing sensitive data. Kakao Healthcare reports a network of 16 universities plus use of federated learning for research while data remains in participant environments [[Google Cloud, Kakao Healthcare Federated Learning](https://cloud.google.com/customers/kakao-healthcare-federated-learning)]. Economics comprise access to a broader population, a higher-quality model, a new partner product without the cost plus risk of centralized raw-data exchange.

48. **The data platform as a new commercial product.** After standardization, matching, quality control, de-identification, MedIntegra can publish authorized cohorts, benchmarks, APIs, analytical products for partners, life sciences, medtech. AWS HealthLake describes unified FHIR repositories, comprehensive patient records, patient-facing applications, population health systems as current use cases; Greenway Health associates migration with projected savings of $1.9 million plus an ecosystem of third-party applications [[AWS HealthLake](https://aws.amazon.com/healthlake/), [Greenway Health case study](https://aws.amazon.com/solutions/case-studies/latest-greenway-aws-healthlake-case-study/)]. Revenue models comprise subscription, usage fee, research contract, platform take rate; conditions comprise consent, purpose limitation, de-identification, prohibition on selling personal identities.

Profile 360 was selected to demonstrate the platform because of the completeness of the management loop it uses. A financial data mart primarily needs batch calculation, SQL, BI. A profile uses identity, history, events, documents, graph, search/RAG, low-latency delivery, ML, applications, feedback. Every technical mechanism connects to a specific business lever: revenue, margin, capacity, cost, working capital, retention or risk.

## Role of AI in the Management Cycle

AI is embedded at every stage where it can improve a decision. During matching, ML ranks probable matches, routes ambiguous cases to a human, preserves the rationale. During normalization, models extract entities, codes, temporal relationships from documents. During feature calculation, they forecast risk, demand, workload, response, outcome. During comparison, they find similar objects plus anomalous changes. During planning, they evaluate options plus constraints. During intervention, they create an explanation, message draft, appeal or working summary. After an action, they help analyze the result plus identify the next hypothesis.

Generative AI is especially useful where the profile connects structured features with documents plus relationships. [Search & RAG Builder](C3-Search-&-RAG-Builder) forms authorized context with provenance; Graph Profile adds relationships; Analytical Profile adds verified indicators; the model explains the situation plus proposes an action. An Agent or Assistant receives a projection appropriate to the user, purpose, permission. Current Palantir documentation describes the same principle for agents: enterprise context plus tools operate within scoped permissions, while actions can write data back through Ontology [[Palantir Foundry, Agents](https://www.palantir.com/docs/foundry/agents/overview), [AIP Logic](https://www.palantir.com/docs/foundry/logic)].

Intervention history supports comparison of management policies: who received an action, when, through which channel, at what cost, with what result. ML can predict uplift, optimization can allocate constrained capacity, causal analysis can distinguish intervention effect from natural change. In the medical domain, the model operates under clinical plus ethical constraints, hazardous actions require a human, new policies are first tested on a limited population.

Profile 360 gives [AI Agents & Assistants](C3-AI-Agents-&-Assistans) plus [MedIntegra AI Products](MedIntegra-AI-Products) object memory, current state, historical state, links, decision context, action results. AI interprets this shared model, considers alternatives, uses authorized tools, performs delegated work. As data about persons, organizations, the healthcare ecosystem becomes more complete, more tasks can be solved within one connected context, while each action result improves the next action faster.

## Measuring Economic Impact

Profile 360 cannot be evaluated by the number of attributes, rows or connected sources. These indicators describe volume rather than value. The minimum financial model for a case starts with the available object population, share of correctly identified plus reachable participants, incremental change in behavior or outcome, monetary value of the result, full intervention cost. In simplified form:

**Incremental value = available population × reachability × incremental uplift × outcome value − intervention cost − additional operating plus risk costs.**

For filling open slots, outcome value is the contribution margin of the delivered service. For reducing readmissions, it is avoided cost or shared savings under the relevant contract. For retaining a corporate client, it is the preserved gross margin of the contract rather than total ARR. For reducing LOS, only actually released costs or additional demand served are counted; the standard cost of a bed-day is not itself an impact. For the revenue cycle, value is recovered cash, faster cash conversion, lower cost-to-collect.

Before scaling, a case passes through sequential evidence. First, the baseline plus identity quality are fixed. Next, the team verifies that the recommendation reaches the application or employee, becomes an action. Operational result, medical safety, incremental effect against an acceptable control or comparison group are then measured. Contact, manual-work, incentive, model, support costs are subtracted at the end. Only then can ROI plus payback period be claimed.

Profile quality remains mandatory: false merge, false split, fitness-for-purpose completeness, temporal consistency, freshness, feature provenance, model reproducibility, projection consistency. Cycle quality is added: time from signal to decision, recommendation acceptance rate, action completion, response, outcome, cost, fairness, safety. Optimizing conversion alone can harm health or trust; optimizing utilization alone can produce an inappropriate referral; high response can result from excessive contact frequency. The objective function is therefore always multi-criteria.

[Metadata Layer](C3-Metadata-Layer) connects the source, Landing, Raw Vault, Business Vault, dbt model, profile, index, graph, API, model, action. [Logging & Monitoring](C3-Logging-&-Monitoring) connects the run, code version, Kafka offset, Iceberg snapshot, query, inference, delivery operation. Engineers use this traceability to analyze calculation plus delivery, business users use it to identify the source of impact, physicians or operators use it to understand the basis for a specific action.

## Profile 360 as a Data Operating Model

Profile 360 changes the unit of work with data. Process analytics shows how a booking, consultation, payment, delivery or discharge is performed; the profile connects observations from these processes around managed objects—persons, organizations. Object state, relationships, forecast, selected intervention, obtained result become parts of one temporal model.

Customer 360, Client 360, digital twin capabilities enter Profile 360 as modes of using a shared product. Role profiles plus specialized profiles semantically organize a unified model without separating data. Every attribute retains temporal definition even when its grain plus refresh frequency differ. Shared data creates the primary synergistic effect: a new source, link or calculated feature enriches the entire model, becomes available to analytics, applications, AI within a shared domain context.

The lifecycle connects development of the data mart from need definition plus source connection through use, value assessment, refresh, archiving, disposal. The flow diagram shows data movement, while the C3 model translates it into concrete platform services, jobs, stores, interfaces. This is the platform-product approach: shared platform capabilities are reused, while Profile 360 adds its own semantics, code, configuration, models, rules, product relationships.

Economic results come from a closed feedback loop rather than the volume of collected data. MedIntegra uses the profile to select the service, moment, channel, intervention more precisely, increase cash inflow, reduce customer loss, costs, fines, contractual losses, other forms of cash outflow. In healthcare, the same mechanism supports timely intervention with a patient, improves the patient journey, measures health status plus treatment outcome alongside commercial plus operational indicators.

The Palantir philosophy shows the target direction of development: a unified model of real objects plus links, comprehensive data, logic plus AI next to operational decisions, controlled actions, a history of their results. For MedIntegra, Profile 360 becomes the foundation of its own Ontology plus healthcare operating environment. AI strengthens the system because it works with shared memory of persons, organizations, relationships, decisions, feedback rather than fragments, helping the healthcare ecosystem act more precisely, faster, at greater scale.

## Diagram Objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2 | 3.1 | Metadata Layer | Container | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata. | DataHub |
| 3 | 3.2 | Data Ingestion Layer | Container | Ingests data from source systems. | Python, dlt, Debezium, Kafka, Snowplow, Iglu, Vector |
| 4 | 3.2.7 | File Uploader | Component | Receives files, stores them in object storage and publishes upload events. | Python, FastAPI,  S3 API Client, Kafka Producer |
| 5 | 3.2.10 | Ingestion Topics | Component | Provides guaranteed data delivery. | Kafka |
| 6 | 3.4 | Data Core Layer | Container | Loads raw data from Landing, builds and stores the historized core data model in Raw Vault and Business Vault structures. | Apache Iceberg, S3/MinIO, Hive Metastore, Trino, dbt, automate_dv, Data Vault 2.0 |
| 7 | 3.4.2 | Raw Vault | Component | Stores Hub, Link, Satellite, and Reference tables. | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0 |
| 8 | 3.4.3 | Business Vault | Component | Stores PIT, Bridge, derived Links, calculated Satellites, status Satellites, and ClickHouse Export Tables. | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0 |
| 9 | 3.5 | Data Marts Layer | Container | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 10 | 3.5.1 | Data Mart Builder | Container | Builds business data marts through sequential dbt transformations of data from Business Vault and Analytical Data Marts. | Dagster Runtime / K8s Jobs, dbt, dbt-trino |
| 11 | 3.5.1.DP | Profile 360 Analytical Datamart dbt Jobs | Component | Runs dbt models as a Dagster job to calculate and load data into the analytical Profile 360 datamart. | Platform / Data Marts Layer / Data Mart Builder |
| 12 | 3.5.2 | Apache Ranger | Container | Manages access to data mart catalogs, schemas, tables, rows, and columns through Trino; applies RBAC/ABAC policies, row filtering, column masking, and audit. | Apache Ranger, Trino Ranger Plugin, PostgreSQL |
| 13 | 3.5.2.1 | Ranger Admin DB | Container | Stores Ranger service configuration, access, masking, row-filter policies, roles and policy metadata. | PostgreSQL |
| 14 | 3.5.2.1.DP | Profile 360 Policies | Data | Defines access, masking, row-filter policies for Profile 360 data. | Apache Ranger Policies |
| 15 | 3.5.3 | AI Enrichment Processor | Container | Enriches data marts with AI/ML computation results. | Dagster Runtime / K8s Jobs, Python, dbt, Trino Connector, Kafka Producer, Iceberg Sink |
| 16 | 3.5.3.DP | Profile 360 AI/ML  Enrichment Jobs | Component | Enriches the analytical Profile 360 datamart with AI/ML results. | Platform / Data Marts Layer / AI Enrichment Processor |
| 17 | 3.5.4 | Analytical Data Marts | Container | Stores prepared analytical data. | Apache Iceberg, S3/MinIO, Hive Metastore, Trino |
| 18 | 3.5.4.DP | Analytical Profile 360 | Component | Stores Analytical Profile 360 data. | Platform / Data Marts Layer / Analytical Data Marts |
| 19 | 3.5.5 | Trino Connector | Component | Loads prepared data. | Kafka Connect |
| 20 | 3.5.6 | Cache Topics | Container | Delivers cache records. | Kafka |
| 21 | 3.5.6.DP | Profile 360 Cache Topics | Component | Delivers Profile 360 cache records. | Platform / Data Marts Layer / Cache Topics |
| 22 | 3.5.7 | Redis Connector | Component | Updates In-Memory Store. | Kafka Connect, Redis Sink Connector |
| 23 | 3.5.8 | Lookup Topics | Container | Delivers lookup records. | Kafka |
| 24 | 3.5.8.DP | Profile 360 Lookup Topics | Component | Delivers Profile 360 lookup records. | Platform / Data Marts Layer / Lookup Topics |
| 25 | 3.5.9 | In-Memory Store | Container | Stores data for low-latency access. | Redis |
| 26 | 3.5.9.DP | In-Memory Profile 360 | Component | Stores Profile 360 data for low-latency access. | Platform / Data Marts Layer / In-Memory Store |
| 27 | 3.5.10 | Stream Enrichment Processor | Container | Enriches events with data mart attributes. | Apache Flink |
| 28 | 3.5.10.DP | Profile 360 Stream Enrichment Job | Component | Enriches incoming events with analytical Profile 360 data and publishes enriched events. | Platform / Data Marts Layer / Stream Enrichment Processor, Flink SQL Job |
| 29 | 3.5.11 | Hot Storage | Container | Stores events from Kafka and hot data from Iceberg. | ClickHouse |
| 30 | 3.5.11.DP | Hot Profile 360 | Component | Stores events and analytical data of Profile 360 for fast BI analytics. | Platform / Data Marts Layer / Hot Storage |
| 31 | 3.5.12 | Search & RAG Builder | Component | Builds online documents, search indexes and multimodal RAG knowledge structures, deletes indexed data upon consent withdrawal. | Dagster Runtime / K8s Jobs, S3 / Trino / OpenSearch connectors, RAG-Anything, MinerU, LightRAG, LibreOffice |
| 32 | 3.5.13 | File Anonymization Service | Component | Anonymizes file data and metadata, deletes files after consent withdrawal. | Python, MinIO/S3 API, LibreOffice headless, Presidio, OCR, PyMuPDF, OpenCV, pydicom/deid, Kafka |
| 33 | 3.5.14 | Search & RAG Store | Container | Stores online profiles, search documents, RAG indexes, chunks, embeddings, metadata, graph relations, and geo indexes. | OpenSearch |
| 34 | 3.5.14.DP | Online RAG Profile 360 | Component | Stores online profiles and RAG indexes. | Platform / Data Marts Layer / Search & RAG Store |
| 35 | 3.5.15 | Graph Loader | Container | Extracts and transforms relational data, then loads it into a Neo4j graph. | Dagster Runtime / K8s Jobs, dlt, Trino connector, Neo4j Bolt driver |
| 36 | 3.5.15.DP | Profile 360 Graph Loader | Component | Extracts and transforms Profile 360 relational data, then loads it into a Neo4j graph. | Platform / Data Marts Layer / Graph Loader |
| 37 | 3.5.16 | Graph Store | Container | Stores data as a native graph structure. | Neo4j |
| 38 | 3.5.16.DP | Graph Profile 360 | Component | Stores interconnected 360-degree profiles of persons and organizations as a native graph structure to enable fast multi-hop relationship traversal, network analytics, and contextual data retrieval for AI agents. | Platform / Data Marts Layer / Graph Store |
| 39 | 3.5.17 | Secure File Store | Container | Stores original and anonymized files, metadata and processing tags. | MinIO/S3, bucket encryption |
| 40 | 3.5.17.DP | Profile 360 files | Component | Stores original and anonymized files of Profile 360. | Platform / Data Marts Layer / Secure File Store |
| 41 | 3.7 | Artificial Intelligence Layer | Container | Provides secure production runtime environments for AI agents, AI assistants, AI automation, ML/DL/LLM model deployment and computing services, an MCP server, and agentic memory. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models |
| 42 | 3.7.5 | Computational Services Runtime | Component | Hosts, executes, proxies ML/DL/LLM/deterministic services. | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy |
| 43 | 3.8 | Data Delivery Layer | Container | Provides reverse-proxy APIs, cache access, streaming topics for controlled data delivery to consumers. | Envoy, Webdis, Kafka |
| 44 | 3.8.1 | Analytical Data Marts API | Component | Proxies requests to analytical marts. | Envoy |
| 45 | 3.8.2 | In-Memory Store API | Component | Provides HTTP access to cache records. | Webdis |
| 46 | 3.8.3 | Streaming Delivery Topics | Container | Stores and delivers streaming data. | Kafka |
| 47 | 3.8.3.DP | Streaming Delivery Profile 360 Topics | Component | Stores and delivers Profile 360 streaming data. | Platform / Data Delivery Layer / Streaming Delivery Topics |
| 48 | 3.8.4 | Hot Marts API | Component | Proxies requests to hot analytical data. | Envoy |
| 49 | 3.8.5 | Search & RAG API | Component | Proxies requests to search and RAG context. | Envoy |
| 50 | 3.8.6 | Graph Marts API | Component | Proxies requests to graph data. | Envoy |
| 51 | 3.8.7 | Secure File Store API | Component | Proxies requests to files. | Envoy |
| 52 | 3.9 | Analytical Tools Layer | Container | Provides tools for dashboards, SQL, notebooks, graph analysis, search and object storage browsing. | Apache Superset, CloudBeaver, JupyterHub, Neo4j Browser, OpenSearch Dashboards, OpenMaxIO Object Browser |
| 53 | 3.9.1 | Business Intelligence | Component | Provides dashboards, reports, metrics and OLAP analysis. | Apache Superset |
| 54 | 3.9.2 | SQL Web Client | Component | Provides browser-based SQL querying and data exploration. | CloudBeaver |
| 55 | 3.9.3 | Jupyter Notebooks | Component | Provides notebook-based interactive analysis. | JupyterHub |
| 56 | 3.9.4 | Search & RAG Web Client | Component | Provides search, index inspection and RAG context analysis. | OpenSearch Dashboards |
| 57 | 3.9.5 | Graph Web Client | Component | Provides graph analytics and visualization. | Neo4j Browser |
| 58 | 3.9.6 | Object Storage Web Client | Component | Provides object storage access and operations. | OpenMaxIO Object Browser |
| 59 | 3.11 | Orchestration Layer | Container | Orchestrates data pipelines, dbt/dlt jobs, assets, schedules, sensors, orchestration code synchronization. | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python |
| 60 | 3.11.DP | Profile 360 Orchestrator capabilities | Component | Orchestrates pipelines, dbt/dlt jobs, assets, schedules, sensors, orchestration code synchronization for Profile 360. | Platform / Orchestration Layer |
| 61 | 3.12 | Access Layer | Container | Provides a unified entry point to platform services and controls network access. | L4–L7 Proxy / Gateway |
| 62 | 3.12.1 | L4–L7 Proxy / Gateway | Component | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation. | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT |
| 63 | 4 | Logging and Monitoring Service | External System | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 64 | 6 | Identity Provider | External System | Authenticates users, issues identity tokens and provides public keys for token validation by platform services. | Keycloak |
| 65 | 7 | Users | Container | Uses data and AI services directly or indirectly. | Uses Web Browser, Mobile / Desktop App, IDE, Git / SSH Clients |
| 66 | 7.1 | DevOps Engineer | Person | Administers platform infrastructure, access, configurations, deployment, monitoring, and operational processes. | Uses Browser, IDE, Git, SSH |
| 67 | 7.3 | Data Analyst | Person | Analyzes data, writes, submits SQL queries, builds dashboards, reports, validates data marts, metrics, analytical slices. | Uses Browser |
| 68 | 7.4 | Data Scientist | Person | Prepares datasets, performs EDA, experiments, feature engineering, trains and evaluates models. | Uses Browser, IDE, Git, SSH |
| 69 | 7.8 | Business User | Person | Uses dashboards, reports, analytical views, and AI assistants for business analysis and decision-making. | Uses Browser |
| 70 | 7.11 | Patient | External service person | Receives healthcare services. | Uses Browser, Mobile App |
| 71 | 7.12 | Doctor | External service person | Provides healthcare services. | Uses Browser, Mobile App |
| 72 | 7.13 | Partner | External service person | Provides resources for healthcare service delivery. | Uses Browser, Mobile App |
| 73 | 7.14 | Corporate Client | External service person | Procures and pays for healthcare programs for its employees. | Uses Browser, Mobile App |
| 74 | 7.15 | Marketer | External service person | Researches market, audiences, competitors, manages promotion, communications. | Uses Browser, Mobile App |
| 75 | 7.16 | Call Center Operator | External service person | Handles inbound and outbound communications with patients and clients, provides operational support. | Uses Browser, Mobile App |
| 76 | 7.17 | Other User | External service person | Use company services to perform other business functions not represented as separate users. | Uses Browser, Mobile App and e.t. |
| 77 | 8 | Patient Application | External System | Serves the patient web and mobile application, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 78 | 9 | Appointment Booking | External System | Provides scheduling for medical services, specialists, diagnostic procedures, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 79 | 10 | Medical Marketplace | External System | Supports sales, catalog management, recommendations, order placement, seller assistance for medical services, products, service packages, laboratory tests, with embedded Patient AI Assistant, Partner AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 80 | 11 | Telemedicine | External System | Provides online medical consultations, with embedded Doctor AI Assistant, Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 81 | 12 | Medical Documentation Management | External System | Provides patient medical history, documents, medical reports, lab test results, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 82 | 13 | Smart Device Health & Wellness | External System | Performs smart device-based health monitoring and recommendations, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 83 | 14 | Corporate Client Workspace | External System | Provides corporate reporting on programs, limits, SLAs, reconciliations, with embedded Corporate Client AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 84 | 15 | Partner Workspace | External System | Workspace for clinics and their personnel, with embedded Doctor AI Assistant, Partner AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 85 | 16 | Call Center & CRM | External System | Analytical CRM and contact center with embedded Marketer AI Assistant, Call Center Operator AI Assistant support. | REST API Client, Kafka Consumer/Producer, OpenSearch Client, ClickHouse Client, HTTPS Client |
| 86 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |
| 87 | P360C | Profile 360 data customers | External System | Uses Profile 360 ​​data to perform business functions. | Frontend Services, Backend Services |


## Diagram Links

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Retrieval of access secrets for platform services | Vault API / HTTPS |
| 2 | 8 | 3 | Enterprise Data, ML and AI Platform | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 3 | 12 | 3.1.1 | DataHub Services | 3.5 | Data Marts Layer | Extracts analytical and hot marts databases, schemas, tables metadata; search and RAG indexes, mappings,  fields metadata; graph labels, relationship types, properties metadata; file store buckets, prefixes, object metadata; streaming topics and in-memory store metadata | (Trino JDBC, ClickHouse, OpenSearch REST API,  S3 API, Webdis HTTP interface) / HTTPS, Kafka protocol / mTLS, Bolt / mTLS |
| 4 | 29 | 3.2.7 | File Uploader | 3.2.10 | Ingestion Topics | Publishes file upload events | Kafka protocol / mTLS |
| 5 | 30 | 3.2.7 | File Uploader | 3.5.17 | Secure File Store | Uploading files | S3 API / HTTPS |
| 6 | 42.DP | 3.5.1.DP | Profile 360 Analytical Datamart dbt Jobs | 3.4.2 | Raw Vault | Retrieves Raw Vault data for Profile 360 | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS |
| 7 | 43.DP | 3.5.1.DP | Profile 360 Analytical Datamart dbt Jobs | 3.4.3 | Business Vault | Retrieves Business Vault data for Profile 360 | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS |
| 8 | 44.DP | 3.5.1.DP | Profile 360 Analytical Datamart dbt Jobs | 3.5.4.DP | Analytical Profile 360 | Reads and writes Profile 360 datamart data | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS |
| 9 | 45.DP | 3.5.3.DP | Profile 360 AI/ML  Enrichment Jobs | 3.7.5 | Computational Services Runtime | Sends computation requests, data and data links; receiving computation results and forecasts for Profile 360 | Kafka protocol / mTLS, REST API / HTTPS |
| 10 | 46.DP | 3.5.3.DP | Profile 360 AI/ML  Enrichment Jobs | 3.5.4.DP | Analytical Profile 360 | Receives data for forecasts and computations, writing results for Profile 360 | Trino SQL / HTTPS, Hive Metastore / Thrift, S3 API / HTTPS |
| 11 | 47.DP | 3.5.4.DP | Analytical Profile 360 | 3.5.2 | Apache Ranger | Retrieves Profile 360 Ranger policies and applies them | Ranger Policy REST API / HTTPS |
| 12 | 48.DP | 3.5.5 | Trino Connector | 3.5.4.DP | Analytical Profile 360 | Reads Profile 360 prepared data | Trino JDBC / HTTPS |
| 13 | 49.DP | 3.5.5 | Trino Connector | 3.5.6.DP | Profile 360 Cache Topics | Publishes Profile 360 cache records | Kafka protocol / mTLS |
| 14 | 50.DP | 3.5.5 | Trino Connector | 3.5.8.DP | Profile 360 Lookup Topics | Publishes Profile 360 lookup records | Kafka protocol / mTLS |
| 15 | 51.DP | 3.5.7 | Redis Connector | 3.5.6.DP | Profile 360 Cache Topics | Reads Profile 360 cache records | Kafka protocol / mTLS |
| 16 | 52.DP | 3.5.7 | Redis Connector | 3.5.9.DP | In-Memory Profile 360 | Writes Profile 360 cache records | RESP/mTLS |
| 17 | 53.DP | 3.5.10.DP | Profile 360 Stream Enrichment Job | 3.2.10 | Ingestion Topics | Reads Profile 360 source events | Kafka protocol / mTLS |
| 18 | 54.DP | 3.5.10.DP | Profile 360 Stream Enrichment Job | 3.5.8.DP | Profile 360 Lookup Topics | Reads Profile 360 lookup records | Kafka protocol / mTLS |
| 19 | 55.DP | 3.5.10.DP | Profile 360 Stream Enrichment Job | 3.8.3.DP | Streaming Delivery Profile 360 Topics | Publishes Profile 360 enriched events | Kafka protocol / mTLS |
| 20 | 56.DP | 3.5.11.DP | Hot Profile 360 | 3.2.10 | Ingestion Topics | Receiving business application events, external system events, behavioral and medical telemetry  for Profile 360 | Kafka protocol / mTLS |
| 21 | 57.DP | 3.5.11.DP | Hot Profile 360 | 3.4.3 | Business Vault | Reading data from Profile 360 ClickHouse Export Tables | Thrift, S3 API / HTTPS |
| 22 | 58.DP | 3.5.11.DP | Hot Profile 360 | 3.5.4.DP | Analytical Profile 360 | Receives Profile 360 flat analytical tables data | Thrift, S3 API / HTTPS |
| 23 | 59.DP | 3.5.12 | Search & RAG Builder | 3.5.4.DP | Analytical Profile 360 | Receives business data, profiles, and metrics for Profile 360 | Trino Client REST API / HTTPS,  Thrift, S3 API / HTTPS |
| 24 | 60.DP | 3.5.12 | Search & RAG Builder | 3.7.5 | Computational Services Runtime | Sends LLM, VLM and embedding requests, receives generated text, extracted entities, relations, vector embeddings for Profile 360 | Model Inference API / HTTPS |
| 25 | 61.DP | 3.5.12 | Search & RAG Builder | 3.5.14.DP | Online RAG Profile 360 | Writes profiles, search/RAG indexes, chunks, embeddings, graph relations, metadata, and geo indexes for Profile 360 | OpenSearch REST API / HTTPS |
| 26 | 62.DP | 3.5.12 | Search & RAG Builder | 3.5.17.DP | Profile 360 files | Retrieves objects, updates tags for Profile 360 | S3 API / HTTPS, mTLS |
| 27 | 63 | 3.5.13 | File Anonymization Service | 3.2.10 | Ingestion Topics | Receiving consent withdrawal and file upload events | Kafka protocol / mTLS |
| 28 | 64 | 3.5.13 | File Anonymization Service | 3.5.17 | Secure File Store | Reads original files, writes  anonymized versions, updates metadata/tags, deletes files after consent withdrawal | S3 API / HTTPS |
| 29 | 65.DP | 3.5.15.DP | Profile 360 Graph Loader | 3.5.4.DP | Analytical Profile 360 | Extracts Profile 360 relational data for graph mapping | Trino SQL / HTTPS, Thrift |
| 30 | 66.DP | 3.5.15.DP | Profile 360 Graph Loader | 3.5.16.DP | Graph Profile 360 | Writes Profile 360 nodes, relationships and graph properties | Neo4j Bolt / HTTPS |
| 31 | 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Sending platform logs, metrics and component status | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 32 | 70.DP | 3.7 | Artificial Intelligence Layer | 3.8 | Data Delivery Layer | Retrieves Profile 360 Delivery Services data | Trino API HTTPS, ClickHouse HTTPS, OpenSearch API / HTTPS, Bolt / mTLS, S3 API / HTTPS |
| 33 | 76.DP | 3.8.1 | Analytical Data Marts API | 3.5.4.DP | Analytical Profile 360 | Retrieves Profile 360 analytical data | Trino Client REST API / HTTPS |
| 34 | 77.DP | 3.8.2 | In-Memory Store API | 3.5.9.DP | In-Memory Profile 360 | Retrieves Profile 360 cache records | RESP/mTLS |
| 35 | 78.DP | 3.8.4 | Hot Marts API | 3.5.11.DP | Hot Profile 360 | Retrieves Profile 360 events, aggregates, and operational snapshots | ClickHouse / HTTPS |
| 36 | 79.DP | 3.8.5 | Search & RAG API | 3.5.14.DP | Online RAG Profile 360 | Retrieves Profile 360  search and RAG data | OpenSearch API / HTTPS |
| 37 | 80.DP | 3.8.6 | Graph Marts API | 3.5.15.DP | Profile 360 Graph Loader | Retrieves Profile 360 graph data | Bolt / mTLS |
| 38 | 81.DP | 3.8.7 | Secure File Store API | 3.5.17.DP | Profile 360 files | Retrieves Profile 360 protected objects | S3 API / HTTPS |
| 39 | 83.DP | 3.9 | Analytical Tools Layer | 3.8 | Data Delivery Layer | Retrieves Profile 360 analytical, search and RAG,  graph, hot analytical, file data | Trino JDBC / HTTPS,  ClickHouse HTTPS,  OpenSearch API / HTTPS,  Bolt / mTLS, S3 API / HTTPS |
| 40 | 101.DP | 3.11.DP | Profile 360 Orchestrator capabilities | 3.5.15.DP | Profile 360 Graph Loader | Triggers graph loading job and retrieves job execution status for Profile 360 Graph Loader | Kubernetes API / HTTPS |
| 41 | 102.DP | 3.11.DP | Profile 360 Orchestrator capabilities | 3.5.12 | Search & RAG Builder | Triggers search and RAG building job for Profile 360 and retrieves job execution status | Kubernetes API / HTTPS |
| 42 | 103.DP | 3.11.DP | Profile 360 Orchestrator capabilities | 3.5.1.DP | Profile 360 Analytical Datamart dbt Jobs | Triggers Profile 360 datamart building jobs and retrieves job execution status | Kubernetes API / HTTPS |
| 43 | 104.DP | 3.11.DP | Profile 360 Orchestrator capabilities | 3.5.3.DP | Profile 360 AI/ML  Enrichment Jobs | Triggers AI enrichment processing job and retrieves job execution status for Profile 360 AI/ML Enrichment Jobs | Kubernetes API / HTTPS |
| 44 | 113 | 3.12.1 | L4–L7 Proxy / Gateway | 3.5.2 | Apache Ranger | Requests to UI and API for managing access policies, masking, row-level filtering | HTTPS, REST API / HTTPS |
| 45 | 114, 115, 116 | 3.12.1 | L4–L7 Proxy / Gateway | 3.7 | Artificial Intelligence Layer | Requests to AI Agent/Assistant/Computation UI and API, receiving UI, API responses and computation results | WSS,  REST API, HTTPS, Kafka protocol, SSH, mTLS |
| 46 | 117.DP | 3.12.1 | L4–L7 Proxy / Gateway | 3.8 | Data Delivery Layer | Retrieves Profile 360 analytical, cache, search and RAG, graph, hot analytical, file stores, streaming data | (Trino REST API, Webdis HTTP interface,  ClickHouse, OpenSearch REST API, S3 API)/HTTPS, (Kafka protocol, Bolt)/mTLS |
| 47 | 118.DP | 3.12.1 | L4–L7 Proxy / Gateway | 3.9 | Analytical Tools Layer | Retrieves Apache Superset, CloudBeaver, JupyterHub, OpenSearch Dashboards, Neo4j Browser, OpenMaxIO Object Browser UI; Profile 360 analytical, search and RAG, graph, hot analytical, file store, secure file store data | Superset, Jupyter, OpenSearch REST API/HTTPS, CloudBeaver GraphQL API/HTTPS,  Jupyter, Bolt WSS, HTTPS |
| 48 | 126 | 3.12.1 | L4–L7 Proxy / Gateway | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 49 | 131 | 7 | Users | 6 | Identity Provider | User authentication and retrieval of identity tokens for access to platform services | OpenID Connect / HTTPS |
| 50 | 132 | 7.1 | DevOps Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with GitLab and access to production environment to deploy infrastructure and DevOps AI Agent for delegated DevOps work | VPN, HTTPS, WSS, SSH |
| 51 | 136 | 7.3 | Data Analyst | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence, SQL Web Client to analyze data and prepare reports, Data Analyst AI Agent for delegated analytical work | VPN, HTTPS, WSS |
| 52 | 137 | 7.4 | Data Scientist | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client, Jupyter Notebooks to analyze data and prototype models, Data Science AI Agent for delegated data science work | VPN, HTTPS, WSS |
| 53 | 141 | 7.8 | Business User | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence to analyze business metrics and make decisions, Business Analysis and Decision AI Agent for delegated business analysis and decision support | VPN, HTTPS, WSS |
| 54 | 142 | 8 | Patient Application | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient and risk profiles, segments, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 55 | 143 | 9 | Appointment Booking | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of doctor and clinic profiles, matching recommendations, AI assistent data | (REST API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 56 | 144 | 10 | Medical Marketplace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of medical commerce profiles, segments, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 57 | 145 | 11 | Telemedicine | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient and doctor profiles, documents, consultation summaries, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 58 | 146 | 12 | Medical Documentation Management | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of digitized medical data, document summaries, OCR/parsing results, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 59 | 147 | 13 | Smart Device Health & Wellness | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient profiles, scores, alert scores, forecasts, monitoring  recommendations, AI assistent data | REST API, Kafka protocol, OpenSearch API, HTTPS, mTLS |
| 60 | 148 | 14 | Corporate Client Workspace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of reports on corporate programs, limit usage, service SLAs, reconciliations, AI assistent data | REST API, HTTPS, mTLS |
| 61 | 149 | 15 | Partner Workspace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of partner profiles, ratings, demand metrics, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 62 | 150 | 16 | Call Center & CRM | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of CRM profiles, interaction summaries,  scores, segments, recommendations, AI assistent data | REST API, Kafka protocol, OpenSearch API, ClickHouse HTTP API, HTTPS, mTLS |
| 63 | DP1 | P360C | Profile 360 data customers | 3.12.1 | L4–L7 Proxy / Gateway | Retrieves Profile 360 analytical, cache, search and RAG, graph, hot analytical, file stores, streaming data | (Trino REST API, Webdis HTTP interface, ClickHouse, OpenSearch REST API, S3 API)/HTTPS, Kafka protocol/mTLS, Bolt/mTLS, mTLS |
| 64 | DP2 | 7.17 | Other User | P360C | Profile 360 data customers | Exchanges data with Profile 360 data customers services | HTTPS |
| 65 | P3 | 7.11 | Patient | 8 | Patient Application | Exchanges patient profiles, risk profiles, segments, scores, recommendations, Patient AI Assistant data | HTTPS, WSS |
| 66 | P4 | 7.11 | Patient | 9 | Appointment Booking | Exchanges doctor profiles, clinic profiles, matching recommendations, Patient AI Assistant data | HTTPS, WSS |
| 67 | P5 | 7.11 | Patient | 13 | Smart Device Health & Wellness | Exchanges patient profiles, scores, alert scores, forecasts, monitoring recommendations, Patient AI Assistant data | HTTPS, WSS |
| 68 | P6 | 7.11 | Patient | 12 | Medical Documentation Management | Exchanges digitized medical data, document summaries, OCR/parsing results, Patient AI Assistant data | HTTPS, WSS |
| 69 | P7 | 7.11 | Patient | 11 | Telemedicine | Exchanges patient profiles, doctor profiles, documents, consultation summaries, Patient AI Assistant data | HTTPS, WSS |
| 70 | P8 | 7.11 | Patient | 10 | Medical Marketplace | Searches and orders services, service packages, laboratory tests, recommendations, Patient AI Assistant data | HTTPS, WSS |
| 71 | P9 | 7.12 | Doctor | 12 | Medical Documentation Management | Exchanges digitized medical data, document summaries, OCR/parsing results, Doctor AI Assistant data | HTTPS, WSS |
| 72 | P10 | 7.12 | Doctor | 11 | Telemedicine | Exchanges patient profiles, doctor profiles, documents, consultation summaries, Doctor AI Assistant data | HTTPS, WSS |
| 73 | P11 | 7.12 | Doctor | 15 | Partner Workspace | Exchanges doctor profile, clinic profile, appointment schedule, patient context, recommendations, Doctor AI Assistant data | HTTPS, WSS |
| 74 | P12 | 7.13 | Partner | 15 | Partner Workspace | Exchanges partner profiles, ratings, demand metrics, scores, recommendations, Partner AI Assistant data | HTTPS, WSS |
| 75 | P13 | 7.13 | Partner | 10 | Medical Marketplace | Manages placement of service offers, catalog data, prices, availability, service packages, laboratory test offers, Partner AI Assistant data | HTTPS, WSS |
| 76 | P14 | 7.14 | Corporate Client | 14 | Corporate Client Workspace | Exchanges corporate programs, limits, SLA, reconciliation, reporting, Corporate Client AI Assistant data | HTTPS, WSS |
| 77 | P15 | 7.15 | Marketer | 16 | Call Center & CRM | Exchanges audiences, segments, campaigns, communications, market and competitor insights, Marketer AI Assistant data | HTTPS, WSS |
| 78 | P16 | 7.16 | Call Center Operator | 16 | Call Center & CRM | Exchanges customer profiles, contact history, inbound and outbound communications, requests, operator responses, Call Center Operator AI Assistant data | HTTPS, WSS |


---

<p align="center"><a href="C3-Search-&-RAG-Builder">← Back</a> &nbsp;|&nbsp; <a href="C3-Artificial-Intelligence-Layer">Next →</a></p>
