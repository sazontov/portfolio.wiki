<p align="right"><a href="C3-Общая-компонентная-модель-Платформы">РУС</a></p>

The general component model presents the Enterprise Data, ML and AI Platform as a single technology landscape and a set of core capabilities for working with data, analytics and AI.

The model captures the architecture layers represented by containers in the model and reflects the technologies and components included in those layers. It also shows integrations with providers and consumers of data and AI capabilities, previously considered at the C2 level.

The diagram below shows the detailed component composition and baseline integrations.

## Architectural Diagram

[![C3 — General Component Model of the Platform](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-HV.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-HV.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Platform-HV.svg)

## General Principle of Technology Selection

The Enterprise Data, ML and AI Platform is built primarily on open source solutions. This reduces dependency on closed vendor platforms, preserves technology flexibility and enables the platform to evolve through internal engineering teams.

The platform technology composition is not reduced to a single universal product. Different classes of tasks use specialized technology domains: data storage, ingestion, transformation, events, marts, search, RAG, graphs, AI runtime, ML lifecycle, development, orchestration, access, security, observability.

Technology selection is explained through the relationship between the task, the platform layer and the specific components of the model. One technology can be used in several layers when it implements a common platform mechanism. For example, Kafka is used as the event backbone for ingestion, streaming delivery, development topics and computational runtime; MinIO/S3 is used as object storage for the lakehouse, files, sandboxes and artifacts; Kubernetes is used as the runtime foundation for jobs, services, laboratory environments and computational workloads.

The technologies are considered below in three groups: data technologies, AI technologies, development and operations technologies.

## Data Technologies

### Data Storage Technologies

#### Lakehouse: MinIO, Apache Iceberg, Trino, Hive Metastore

The baseline data storage domain is built on the combination of MinIO, Apache Iceberg, Trino and Hive Metastore. This group of technologies is used in the layers where the platform receives, stores and provides tabular data: Data Landing Layer, Data Core Layer, Data Marts Layer, Analytical Data Marts, as well as Data & AI Lab sandboxes and artifact stores.

MinIO is selected as object storage for file-based and tabular data storage. Apache Iceberg defines an open table format over object storage and allows data to be stored as managed tables without tying the platform to a closed storage product. Trino is used as the SQL engine for access to Iceberg tables and analytical query execution. Hive Metastore acts as the table catalog for the lakehouse domain.

This combination of technologies gives the platform open storage, separation of storage and compute, SQL access to data, the ability to use the same data across different layers: from Landing Tables and Data Vault structures to Analytical Data Marts and development sandboxes.

#### Specialized Storage Technologies

The Lakehouse approach is used as the foundation for tabular, historical and analytical storage. At the same time, some data in the platform has a different nature:

- it is not tabular: beyond tabular data, the platform stores unstructured and semi-structured data as key-value structures, JSON, full-text indexes, vector representations, graphs, time series, binary and text files etc.;
- it requires different consumption and load modes: streaming consumption, OLTP consumption, OLAP consumption, service consumption by platform services;
- it can be expressed through different computation speeds: for example, aggregations in real-time or near real-time mode.

Data with this nature requires specialized storage and access technologies. For these scenarios the platform uses Redis, ClickHouse, OpenSearch, Neo4j and MinIO.

- **Redis** is an in-memory key-value data store designed to provide minimal read latency. It is used by services inside and outside the platform, platform components and AI agents as a cache for precomputed records, intermediate results and frequently requested data, providing fast access to them.
- **ClickHouse** is a column-oriented DBMS for real-time OLAP, used for event and time-series processing with fast aggregations and analytical reads.
- **OpenSearch** is a distributed search store for full-text, filtering and vector search. It is used by AI services, platform search components and RAG pipelines to store documents, vector representations and metadata, support geosearch, provide fast retrieval access to data with scalability and fault tolerance.
- **Neo4j** is a graph database used to analyze profiles of people and organizations, relationships between them, to organize a knowledge base.
- **MinIO** is S3-compatible object storage. It is used as a secure file store for medical and other documents, including their anonymized and masked versions. Documents stored as objects require tagging, encryption, access control and deletion support when consent is withdrawn.

These technologies are used mainly in the **Data Marts Layer**.

**PostgreSQL** is a service relational DBMS: in the Artificial Intelligence Layer it is used as the Agent Data Store for storing AI-agent memory, knowledge base, history, skills, access configurations and validations. In the Metadata Layer it is used as a metadata store.

In **Data & AI Lab**, the same technologies are used in data sandboxes. MongoDB is also added for developing ingestion scenarios from external source systems.

### Data Operation Technologies

Storage technologies define where and in what form data is placed in the platform. Data operation technologies define which means are used to ingest, transform, enrich, provide and analyze data.

This section considers technologies for ingestion, transformation, enrichment, data delivery and access, as well as data analysis technologies. They complement storage technologies and explain how data becomes suitable for production use in analytics, applications and AI scenarios.

#### Technologies for Loading Data into Storage

Data loading technologies deliver data from source systems into target storage and processing areas. Different classes of loading are used depending on the source type:

- batch and incremental loading from databases and APIs uses **dlt** to extract data from data sources under the control of the **Dagster** orchestrator. Data enters the **Data Ingestion Layer**;
- loading from databases through **CDC** uses **Debezium** to obtain data from database transaction logs, **Kafka** to guarantee delivery of changes, **Iceberg Sink** to write data into **Iceberg** tables in the **Data Ingestion Layer**;
- loading event data uses **dlt** to receive events from external event sources under the control of the **Dagster** orchestrator. Data is published to **Kafka**, then enters the **Data Landing Layer** and **Data Marts Layer**;
- loading client telemetry uses **Snowplow Collector** to receive events from websites, applications, personal accounts and devices, **Iglu Schema Registry** to manage event schemas, **Snowplow Enrich** to validate and enrich events, **Snowplow Event Flattener** to prepare events for storage and analysis. Data enters **Kafka**, then the **Data Landing Layer** and **Data Marts Layer**;
- loading backend service events uses **Vector** to receive technical and application events from server-side services. Events are accepted through **HTTP source** and sent to **Kafka** through **Kafka sink**. Data enters **Ingestion Topics**, then the **Data Landing Layer** and **Data Marts Layer**;
- file loading uses **FastAPI** to receive files, **S3 API Client** to write files into **MinIO**, **Kafka Producer** to publish the upload event. Files enter object storage, while the upload event enters **Kafka** for further file processing and placement of the result in **Secure File Store**.

#### Data Transformation Technologies

Data transformation technologies are used in the **Data Core Layer** and **Data Marts Layer**.

In the **Data Core Layer**, data transformation technologies move data from **Landing Tables** into **Raw Vault** tables, then from **Raw Vault** into **Business Vault** tables. **Raw Vault** stores data in a detailed historical model that is technically close to the sources. **Business Vault** adds business rules, computed features and data interpretation. The **Data Core Layer** uses the following technology stack for transformation:

- **Dagster** — the orchestrator of data platform processes. It manages transformation launches, schedules, dependencies and execution control, coordinating the movement and transformation of data from **Landing** tables into **Raw Vault** and **Business Vault** as a single managed process.
- **dbt** — a tool for declarative description and management of SQL transformations. It compiles SQL models that transform data between **Apache Iceberg** tables, automatically builds the dependency graph and generates the required SQL dialect.
- **automate_dv** — a specialized macro package for **dbt** that automates code generation according to **Data Vault 2.0** standards. It reduces manual SQL code volume and provides templates for building **hubs**, **links**, **satellites** and service tables.
- **Data Vault 2.0** — a methodology and architecture approach for modeling flexible historical enterprise data warehouses. **Raw Vault** stores the technically accurate and immutable history of data from primary sources, while **Business Vault** centralizes business logic, calculations, cleansing and interpretation before data is passed to marts.
- **Trino** — a distributed SQL query execution engine over object storage. In the Lakehouse architecture it acts as the compute layer for transformations: **dbt** generates SQL queries while **Trino** executes them over **Apache Iceberg** tables without moving data into a separate DBMS.

In the **Data Marts Layer**, data transformation technologies are used to build application marts from core data and event streams. Here transformation prepares data for specific consumption modes: analytical tables, hot data, graph structures, search and RAG data, source and masked files.

- Analytical mart data is stored in **MinIO** as **Apache Iceberg** tables and includes **star** and **snowflake** schemas: fact and dimension tables; tables for reports; wide tables for export into **ClickHouse** hot marts. **dbt** is used to describe SQL mart models and data transformation rules, **Trino** executes SQL processing over **Iceberg** tables, **Dagster** orchestrates mart-building jobs.
- Hot mart data is stored in **ClickHouse**. Its sources are event streams in **Kafka** and analytical marts in **Apache Iceberg**. Special table engines are used for loading and transforming data from **Kafka**: **ClickHouse Kafka Engine** reads events from **Kafka topics**, **Materialized Views** transform the stream into target tables, while **MergeTree / ReplicatedMergeTree** stores the result in a format suitable for fast aggregation, filtering and analytical queries. **Iceberg/S3 Engine** is used to load data from analytical marts, enabling prepared tables to be read from **Iceberg / MinIO** and wide tables to be moved into the **ClickHouse** hot layer. When needed, data inside **ClickHouse** is additionally transformed through **Materialized Views**: derived tables, aggregates and structures optimized for specific analytical queries are formed from loaded tables.
- Graph data is stored in **Neo4j**. Its sources are analytical marts in **Apache Iceberg**. To build it, data is extracted from **Iceberg / MinIO** using **dlt** and **Trino connector**, transformed into nodes, relationships and properties, then loaded into **Neo4j** through **Neo4j Bolt driver**. Inside **Neo4j**, data is additionally transformed using **Cypher** to change graph structures, **APOC** for service and batch operations, **Graph Data Science** to compute graph metrics, communities, similarity and **Node Embeddings**. Loading and transformations are orchestrated through **Dagster**.
- Search data, 360 profiles and RAG representations for AI are stored in **OpenSearch**. Their sources are analytical marts in **Apache Iceberg** and secure files from **MinIO**. To build them, **Trino connector** extracts profile and analytical data from **Iceberg / MinIO**, **S3 connector** obtains files and documents, **MinerU** and **LibreOffice** extract text and structure from files, **RAG-Anything** and **LightRAG** build chunks, embeddings, relationships and RAG indexes, while **OpenSearch REST API** is used to write documents, metadata, vector representations, search indexes and RAG structures into **OpenSearch**. Loading, reindexing and index deletion when consent is withdrawn are orchestrated through **Dagster**.
- Source and masked files are stored in **MinIO** in secure **buckets**, together with metadata and processing tags. During upload, external source systems provide the files: a file is accepted by the platform and written into **MinIO** through **S3 API**. During file masking, the already saved source file in **MinIO** is used as the source: it is read through **S3 API**, text, structure and fragment coordinates are extracted, then **Presidio AnalyzerEngine**, **natasha**, **phonenumbers** and **regex** detect personal and medical data. Detected values are replaced or hidden, after which the masked file version is generated and written back into **MinIO**. Processing stage routing, statuses and errors are transferred through **Kafka**, while processing state is recorded in object tags.
- Low-latency data for applications is stored in **Redis**. Its source is analytical mart data in **Apache Iceberg**, read using **Trino Kafka Connector** and published to **Kafka** for guaranteed delivery to Redis. **Redis Sink Connector** then reads data from **Kafka** and writes it into **Redis**, forming **key-value** representations.

#### Data Enrichment Technologies

Data enrichment technologies are used to add additional context, reference features, calculated features and AI/ML model results to source events and analytical data. The output is data that preserves the original meaning of the event or record while receiving additional attributes for analytics, marts, applications and AI scenarios.

- Primary enrichment of client telemetry takes place in the **external data ingestion layer**: raw events enter from **Kafka** and are processed by **Snowplow Enrich**, which applies enrichment rules and adds technical and application context to the event based on the event itself and enrichment configurations. **Iglu Schema Registry** is used as the schema registry for validating the structure of events and contexts, while **Snowplow Event Flattener** transforms the enriched event from the nested **Snowplow** format into a flat representation. The result is then written to **Kafka** as normalized and enriched client telemetry for further loading into storage and analysis.
- Batch **AI/ML enrichment** is performed over analytical mart data using **Computational Services Runtime**, where ML/AI services are deployed: source data is read from **Apache Iceberg** using **Trino**, then either sent directly to a computational service through **REST API / HTTPS** or written through **dbt** and **Trino Kafka connector** to **Kafka** as computational requests. In the REST variant, the result returns immediately, is joined with source data and written back into **Apache Iceberg**. In the Kafka variant, the result arrives in a response topic, is saved into **Apache Iceberg** through **Iceberg Sink**, then joined with source data through **dbt / Trino**. The output is enriched analytical mart data with scores, classifications, forecasts and calculated features, while **process orchestration for enrichment** is performed through **Dagster**.
- Streaming enrichment is performed over streaming events: enriched source data comes from **Kafka**, while enrichment data consists of lookup records from **Lookup Topics**, previously built from **Analytical Data Marts** using **Trino Connector**. **Flink** reads the source event stream and lookup records, adds reference, profile and calculated features to events, then publishes the result to **Streaming Delivery Topics** in the **data delivery layer** as an enriched event stream for consumers and application services.

#### Data Delivery and Data Access Technologies

**Data delivery** separates consumption into a dedicated service layer: **Data Delivery Layer** provides prepared data at the required point, in the required form and through the appropriate interface — API, streaming topic or specialized protocol. This separates capacity for data calculation from capacity for serving consumers: growth in requests, connections and consumption scenarios is handled without affecting data loading and mart calculation processes.

**Data access management** is the process of applying rules that grant, restrict or deny a consumer’s access to data based on rights, request attributes and security policies. It includes RBAC, ABAC, granular access to databases, schemas, tables, views, rows, columns and table cells, documents, objects, Kafka topics and graph entities, as well as data masking.

The purpose of the process is secure data consumption: prevention of unauthorized access and leaks, control over the distribution of sensitive information and compliance with the principle of least privilege.

In the architecture, the **Data Delivery Layer** performs the role of the delivery layer. It concentrates the interfaces through which consumers access the platform’s prepared data: analytical marts, streaming data, data for applications, hot marts, search and RAG context, graph data and secure files.

The technology foundation of the layer:

- **Envoy** — a single access point to data delivery APIs and request routing to backend interfaces;
- **Webdis** — an HTTP interface to **Redis** data;
- **Kafka** — streaming data delivery through **Streaming Delivery Topics**.

Through the **Data Delivery Layer**, the platform shapes different data consumption modes into one set of managed interfaces: APIs, streaming topics and specialized access protocols.

The **Data Delivery Layer** interfaces correspond to the main data types provided by the platform for consumption:

- **Analytical Data Marts API** — access point to analytical marts. Implemented on **Envoy**, it proxies requests to analytical data.
- **In-Memory Store API** — access point to cache data and data for applications. Implemented on **Webdis**, it provides HTTP access to cache records.
- **Streaming Delivery Topics** — streaming data delivery mechanism. Implemented on **Kafka**, it is used to transfer data to consumers in streaming mode.
- **Hot Marts API** — access point to hot analytical data. Implemented on **Envoy**, it proxies requests to hot marts.
- **Search & RAG API** — access point to search data and RAG context. Implemented on **Envoy**, it proxies requests to search and RAG context.
- **Graph Marts API** — access point to graph data. Implemented on **Envoy**, it proxies requests to graph data.
- **Secure File Store API** — access point to secure files. Implemented on **Envoy**, it proxies requests to files.

Data delivery through the **Data Delivery Layer** serves several groups of consumers:

- **external systems** receive data through **Access Layer**;
- **users** consume data through **Analytical Tools Layer**;
- **Data & AI Lab** uses data for development, experiments, analysis and ML/AI scenarios;
- **Artificial Intelligence Layer** consumes data through **MCP Server**: AI agents, AI assistants and AI pipelines access platform data through MCP capabilities.

For all consumer groups, the **Data Delivery Layer** performs the same role: it provides prepared data through interfaces that match the data type and its consumption mode.

Access provision and management is considered separately from data delivery. Delivery defines the point and method of data consumption, while access management defines the rules by which access to that data is granted, restricted or denied.

The platform distinguishes four types of accounts:

- User accounts: used in Analytical Tools Layer and Data & AI Lab, pass JWT validation on Access Layer and can also use LDAP authentication when connecting to storage systems.
- External system accounts: external applications pass JWT validation on Access Layer, then access Delivery Layer.
- AI component accounts: used in Artificial Intelligence Layer through MCP Server or mTLS.
- Technical service accounts: used for Data Delivery Layer, storage systems, Kafka, MinIO/S3, with mTLS and secrets from HashiCorp Vault.

The table below lists the main access properties by storage technology and levels of granularity, including masking and external components.

| Technology | Authentication / Authorization Types | Access Mechanisms | Access Levels | Masking | Granular Access |
| --- | --- | --- | --- | --- | --- |
| Trino / Iceberg | LDAP, JWT, mTLS | Ranger | Schemas, tables, columns, rows | Columns | Rows through Ranger |
| ClickHouse | LDAP, JWT, mTLS | RBAC | Databases, tables, columns, rows | Rows | Rows through ROW POLICY |
| OpenSearch | LDAP, JWT, mTLS | RBAC | Indexes, documents, fields | Fields | Documents, fields |
| Neo4j | LDAP, JWT, mTLS | RBAC | Databases, graphs, nodes, relationships, properties | Properties | Nodes, relationships, properties |
| Redis | ACL, mTLS | ACL | Keys, commands | No | Keys by pattern, commands |
| MinIO / S3 | LDAP, JWT, mTLS | ACL | Buckets, objects | Objects | Objects |
| Kafka | LDAP, JWT, mTLS | ACL | Topics, consumer groups | No | Topics, consumer groups |
| PostgreSQL | LDAP, JWT, mTLS | RBAC | Databases, schemas, tables, rows | Columns | Rows through policies |

#### Metadata Management Technologies

Metadata Layer manages the platform’s technical, business, operational and process metadata. In the general component model, this layer acts as the technology foundation for data cataloging, search, lineage, governance context and metadata delivery to users, services and AI components.

The key technology of the layer is DataHub Services. It receives metadata from platform sources, stores it in the catalog, forms internal DataHub structures and indexes them for search, navigation and further use.

Main Metadata Layer functions:

- ingesting metadata from platform sources;
- normalizing and storing metadata in the catalog;
- indexing metadata entities, schemas, fields, lineage, tags, domains, glossary and ownership;
- forming internal management structures: catalog entities, relationships, lineage, ownership, domains, tags, glossary, status and usage;
- providing metadata through UI, API and MCP interface for AI components.

Metadata ingestion covers data sources, services, APIs, Kafka, Kubernetes, Superset, OpenSearch, Dagster, dbt, MinIO and other platform components. After loading, DataHub Services brings metadata into a single model, links it to catalog objects and prepares it for search, dependency analysis and use in governance processes.

Governance in the Metadata Layer is responsible for controlled catalog population. Through it, technical objects receive owners, domains, tags, glossary terms, statuses, relationships and descriptions. As a result, tables, fields, topics, APIs, dashboards, pipelines and other platform objects become managed elements of the corporate data catalog rather than only technical entities.

In this context, DataHub is also considered a **Semantic Layer** that connects technical metadata with business meaning. It describes what a data object means, which domain it belongs to, who owns it, which glossary terms are associated with it, where it is used and what dependencies it has. This allows users and AI components to work not only with physical names of tables, fields and topics but also with understandable data context.

DataHub MCP Server acts as a specialized interface between Metadata Layer and Artificial Intelligence Layer. It provides MCP prompts, MCP resources and MCP tools through which AI components can search for required data, read catalog object descriptions, analyze relationships between datasets, verify data lineage, find owners, determine the business meaning of columns, map physical objects to glossary terms and use this context while performing tasks.

For AI agents, this domain turns the metadata catalog into a working map of the platform. An agent can obtain not only a table or topic name but also understand what the object means, which domain it belongs to, what fields it contains, which data is considered sensitive, which relationships exist with other objects, which marts are built on top of it, who is responsible for the object and where it is used. This context is needed to choose the correct data source, build a query, analyze the impact of changes, prepare descriptions, find an owner, verify lineage and explain the result to the user.

For AI assistants, Metadata Layer becomes a source of semantic navigation across the platform. The assistant can answer the user not only at the level of technical names but also through business meaning: which data is suitable for the task, where the required mart is located, which columns to use, which restrictions apply, which glossary terms are associated with the object and who to contact regarding data quality or ownership.

For AI pipelines, metadata context is used as machine-readable execution context. A pipeline can obtain information about schemas, dependencies, owners, statuses, lineage and object descriptions to choose sources correctly, check structural compatibility, take governance context into account and record new relationships in the catalog. As a result, metadata is used not only for search and documentation but also as an active control context for automated AI scenarios.

Thus, DataHub MCP Server makes Metadata Layer part of the AI component execution environment. DataHub Services form the catalog, lineage, glossary, ownership, domains and governance context, while the MCP interface provides this context to agents, assistants and pipelines in a form suitable for automated reading, reasoning and action execution.

#### Data Analysis Technologies

Data analysis on the platform is performed both on production data available through controlled delivery interfaces and on anonymized data used in Data & AI Lab for research work, EDA, hypothesis testing and prototyping of analytical, ML and AI solutions. These scenarios use the Analytical Tools Layer, which provides users with a working environment for BI analysis, SQL analysis, notebook-based analysis, search, RAG navigation, graph analysis and work with object storage.

The layer includes several types of analytical tools:

- **Superset** — BI analytics, dashboards, charts, visual analysis of indicators and publication of analytical views for users;
- **CloudBeaver** — SQL analysis, exploration of tabular data, validation of structures, samples and mart calculation results;
- **JupyterHub** — notebook-based analysis, exploratory data analysis, EDA, hypothesis testing, prototyping of analytical and ML approaches;
- **OpenSearch Dashboards** — analysis of search indexes, documents, logs and RAG context;
- **Neo4j Browser** — graph analysis of relationships, graph marts and graph entities;
- **OpenMaxIO** — work with object storage, files and S3 objects.

Analysts and data scientists use tools from the Analytical Tools Layer to work:

- with masked data from Data & AI Lab for hypothesis testing, data quality analysis, structure exploration, feature preparation and prototyping of analytical, ML and AI solutions;
- with production data through Data Delivery Layer:
  - analytical marts and hot marts are used for tabular analysis;
  - Search & RAG API is used for search scenarios;
  - Graph Marts API is used for graph analysis;
  - Secure File Store API is used for work with files.

This domain preserves the separation between data calculation, data delivery and user analysis.

Analytical Tools Layer is a source of metadata for Metadata Layer. DataHub receives metadata about Superset dashboards, charts, datasets and relationships between analytical objects and the data sources they use. This forms complete lineage from source tables, marts and calculated objects to dashboards, charts and indicators seen by the end user.

User access to analytical tools goes through Access Layer for baseline JWT checks, after which permissions of the specific tool from Analytical Tools Layer and the target storage system are applied.

## Machine Learning and Artificial Intelligence Technologies

Machine learning and artificial intelligence technologies in the platform are divided into two layers:

- **Data & AI Lab** is used for development, research, fine-tuning, testing and preparation of AI artifacts for production deployment.
- **Artificial Intelligence Layer** is used for production execution of models, AI agents, AI assistants, AI automations and MCP capabilities.

In the lab, the key components are **ML Factory** and **AI Factory**. They cover different parts of AI development: ML Factory is responsible for models, while AI Factory is responsible for agent logic, assistants, automations and MCP tools.

**ML Factory** provides model creation and preparation for production use. Experiments, training, fine-tuning, result comparison, registration of model artifacts and model preparation for deployment into runtime are performed here.

- **ClearML** — a service for managing the model lifecycle. It records experiments, training parameters, metrics, run results, model artifacts and supports reproducibility of training and fine-tuning.
- **AutoGluon** — an AutoML framework for fast construction, comparison and selection of ML models. It is used to prepare baseline solutions and quickly check applicability of models on prepared datasets.
- **ML / DL / LLM frameworks** — the technology foundation for developing, training, fine-tuning and testing machine learning, deep learning and large language models.
- **GitLab CI/CD** — the domain for building, validating and deploying model code, configurations, container images and model artifacts into production.
- **Kubernetes API** — the interface for transferring prepared model services into the production execution environment.

The output of ML Factory is validated model artifacts and services deployed into **Computational Services Runtime**. In the production domain they run as model and computational services: inference, response generation, embedding calculation, reranking and other ML / DL / LLM computations.

**AI Factory** provides creation of application AI components. AI agents, AI assistants, AI automations, MCP servers, prompts, resources, tools, skills and workflow descriptions are developed here.

- **n8n** — a workflow engine and AI automation engine. It is used to design assistants, application AI pipelines, business automation scenarios and managed chains of actions involving AI.
- **MCP** — a technology model for giving AI components controlled access to platform data, tools and services. MCP is used to describe prompts, resources, tools and server-side logic of MCP capabilities.
- **Hermes** — a technology for developing specialized autonomous AI agents that perform professional roles and act as AI employees.
- **Paperclip** — a technology for modeling corporate AI teams: roles, team structure, agent interaction and joint task execution.
- **Python and FastAPI** — the technology foundation for application logic of AI services, MCP servers, tools, integration handlers and HTTP interfaces.
- **GitLab CI/CD** — the domain for review, build, validation and deployment of code for agents, assistants, automations, MCP servers, prompts, resources, tools and workflow descriptions.

The output of AI Factory is validated AI artifacts distributed across production runtime components of the Artificial Intelligence Layer.

In the **Artificial Intelligence Layer**, each group of AI artifacts is deployed into its own runtime.

- **Computational Services Runtime** — the production deployment and execution point for models. Models and model services prepared in ML Factory are deployed here. They execute here and provide inference, generation, embeddings, reranking and other model computations for AI agents, AI assistants, AI pipelines and platform services.
- **Enterprise AI Agents Runtime** — the production deployment and execution point for corporate AI agents. Agent code prepared in AI Factory is deployed here. The runtime uses Hermes and Paperclip to launch specialized AI employees and corporate AI teams.
- **AI Automation Runtime** — the production deployment and execution point for AI assistants, AI pipelines and automations. Assistants, workflow descriptions and automations prepared in AI Factory are deployed here. The runtime uses n8n to execute application AI scenarios and managed automations.
- **MCP Server** — the production deployment point for MCP capabilities. MCP servers, prompts, resources and tools prepared in AI Factory are deployed here. MCP Server provides AI components with a single managed access point to data, tools, external capabilities and platform services.

Thus, **ML Factory** prepares models and transfers them to **Computational Services Runtime**. **AI Factory** prepares agent logic, assistants, automations and MCP capabilities, after which they are deployed into **Enterprise AI Agents Runtime**, **AI Automation Runtime** and **MCP Server**. The laboratory domain creates and validates AI artifacts, while the production domain executes them in the platform’s working scenarios.

## Data Engineering Technologies

Data engineering on the platform describes functions for data preparation and pipeline management performed by data engineers and DataOps engineers. This area includes connecting sources, extracting data, accepting anonymized datasets, placing data in sandboxes, publishing test events to user Kafka, developing and validating pipelines, refining pipeline services, CI/CD, deployment into Orchestration Layer, execution control and process observability.

Work starts with data coming from platform and external sources: production storage systems, marts, APIs, file stores, Kafka topics, search indexes, graph stores and other available systems. Sensitive data is anonymized in the production layer by specialized platform services. Data & AI Lab receives prepared and anonymized datasets suitable for engineering work, EDA, pipeline testing, ML experiments and AI prototypes.

Key data engineering functions:

- **source connection and data extraction** — obtaining data from databases, APIs, file stores, Kafka topics, search and graph sources;
- **acceptance of anonymized data** — use of datasets prepared by the production layer after processing sensitive attributes;
- **placement of data in sandboxes** — loading prepared datasets into laboratory storage systems for analysis, testing and development;
- **event publication to user Kafka** — preparation of test streams, laboratory events and messages for stream scenario validation;
- **pipeline development** — description of loads, transformations, quality checks, dependencies, schedules, sensors and jobs;
- **pipeline service refinement** — evolution of service code, integration logic, technical handlers, auxiliary APIs and checks that support pipeline execution;
- **CI/CD for pipelines and pipeline services** — review, build, validation, artifact publication and transfer of code into the production layer;
- **deployment into production orchestration** — transfer of validated code, configurations, dbt models, dlt pipelines, assets and jobs into Orchestration Layer;
- **execution control** — observability of runs, statuses, errors, dependencies, schedules, reruns and orchestration lineage.

**GitLab** plays the central role in data engineering. It is the main repository for code, configurations and engineering artifacts. GitLab hosts pipeline repositories, dbt models, dlt pipelines, Python code, Dagster definitions, assets, jobs, schedules, sensors, environment configurations and pipeline service code. Through merge requests, review, CI/CD and container registry, GitLab provides a managed transition from development to production execution.

The laboratory layer uses the same classes of technologies as the platform’s production layers: object storage, lakehouse tables, SQL engines, analytical databases, graph stores, search indexes, document stores, in-memory store, Kafka, Dagster, dbt, dlt and Python. This allows the engineer to design pipelines in a technology environment close to the production architecture, then transfer validated solutions into production orchestration.

**User ETL** based on **Apache NiFi** is used for user data extraction and primary preparation. NiFi is used to connect sources, configure data acquisition flows, perform routing, technical preparation and transfer data to laboratory sandboxes or Development Topics. At this stage the data engineer obtains the required slice, checks source availability, forms the loading flow and prepares the dataset for further engineering work.

Laboratory sandboxes and artifact stores are represented by the **Sandboxes and artifacts** component. It uses technologies that correspond to the main types of production storage in the platform:

- **MinIO / S3** — storage of files, extracts, datasets, intermediate results and engineering artifacts;
- **Iceberg / Trino** — work with tabular datasets, lakehouse structures and SQL access;
- **ClickHouse** — fast validation of analytical samples, aggregates and hot data;
- **Neo4j** — exploration of graph structures, relationships and graph-based scenarios;
- **OpenSearch** — work with indexes, documents, search structures and RAG datasets;
- **MongoDB** — storage and validation of semi-structured data and JSON-like structures;
- **Redis** — work with temporary structures, lookup data and in-memory scenarios.

**Development Topics** based on **Kafka** are used for event engineering. Laboratory events, test messages, prepared streams and data for validating stream processing, integrations, event pipelines, ML and AI scenarios are published to user topics. This mechanism supports stream logic validation before solutions are transferred to production topics.

Pipeline development and validation are performed in **DE Runtime**. It combines technologies of the production data engineering stack and applies them in the laboratory layer:

- **Dagster** — description of jobs, assets, schedules, sensors, dependencies and orchestration logic;
- **dbt** — development of SQL models, transformations, quality tests and tabular structures;
- **dlt** — creation of ingestion processes and loads from APIs and other sources;
- **Python** — custom processing, quality checks, integration logic, auxiliary utilities and transformation prototyping.

User access for engineers to Data & AI Lab environments is performed through managed access channels. Interactive tool interfaces use Analytical Tools Layer and laboratory UIs. Engineering work at the level of environments, repositories, working directories, containers and development environments uses **SSH access**. Through SSH, data engineers and DataOps engineers connect to approved environments, debug, check configurations, work with files, run service commands and analyze process state within granted permissions.

After development and validation, pipelines move to **Orchestration Layer**. Pipeline code, dbt models, dlt pipelines, assets, jobs, schedules, sensors, definitions, configurations and pipeline service code are stored in **GitLab**. **Git Sync Sidecar** synchronizes the orchestration repository from GitLab into **Orchestration Shared Volume**. This volume acts as the code location for Dagster. After synchronization, **Dagster** reads current definitions, assets, jobs, schedules, sensors, dbt models and Python pipeline code, launches pipelines and controls their execution.

**GitLab CI/CD** is used for pipeline services. It performs review, build, validation, artifact publication and deployment of service code that accompanies pipelines. The production layer receives orchestration logic, processing code, integration handlers, auxiliary APIs, quality checks and technical services associated with the execution of managed data pipelines.

Data engineering includes development and operational support of processes. The data engineer is responsible for the correctness of loads, transformations, data structures, quality tests and output datasets. The DataOps engineer is responsible for reproducibility, configurations, environments, CI/CD, code synchronization, secrets, run statuses, errors, reruns and process observability. Together these roles ensure the transition from laboratory development to managed production execution.

Tools from **Analytical Tools Layer** and Data & AI Lab are used for data access and result validation. Through CloudBeaver, JupyterHub, Superset, OpenSearch Dashboards, Neo4j Browser and OpenMaxIO, engineers perform SQL analysis, EDA, validate files, inspect graph relationships, analyze search indexes and validate prepared datasets.

Thus, data engineering technologies connect data preparation, laboratory development, GitLab-based CI/CD, SSH access to engineering environments and production orchestration. In Data & AI Lab, engineers receive anonymized data, place it in sandboxes and user Kafka, develop and validate pipelines on technologies corresponding to production layers. In Orchestration Layer, validated code is synchronized from GitLab through Git Sync Sidecar into Orchestration Shared Volume, after which Dagster executes pipelines, controls run statuses and provides observable management of data engineering processes.

## Observability, Logging and Secrets

Observability and secrets management are moved into an external domain relative to the platform. The log store, metrics store, monitoring dashboards and secrets store are deployed as external services, while platform components send technical events, metrics, statuses, certificates and credentials to them through controlled integration points.

The general operating principle is based on three flows:

- **logs and telemetry events** are collected from platform components through agents and Telemetry Collector;
- **metrics and component statuses** are requested through Access Layer using mTLS;
- **secrets, certificates and credentials** are issued from HashiCorp Vault and injected into the pod through sidecar containers.

Platform components are equipped with standard agents for collecting logs, telemetry events and metrics. In the Kubernetes environment, such agents are placed next to the workload or connected through standard cluster mechanisms. The agent receives events from the application, adds technical environment attributes, namespace, pod, container, service, correlation ID and sends data to the centralized observability domain.

Key observability components:

- **Telemetry Collector** — collects logs and telemetry events from platform services, normalizes them, enriches them with technical attributes and sends them to Logs Storage.
- **Logs Storage** — an external log store based on OpenSearch. Stores service logs, technical events, component statuses and data for incident investigation.
- **Logs Dashboards** — a log analysis interface based on OpenSearch Dashboards. Used for search, filtering, aggregation and analysis of platform events.
- **Metrics Monitoring** — an external metric collection service based on Prometheus. Receives component metrics, technical statuses and availability indicators through protected endpoints.
- **Monitoring Dashboards** — a monitoring interface based on Grafana. Used for metric visualization, component state control, load analysis, errors, delays and service availability.

Metric requests are performed through **Access Layer**. The access layer provides a controlled route to metric endpoints of platform components, applies network and application access rules, while interaction with components is performed over mTLS. This domain forms a single protected point for technical monitoring requests and preserves controlled access to internal platform metrics.

Secrets are managed through **Secrets Management System** based on **HashiCorp Vault**. Vault stores access secrets, certificates, credentials and other sensitive parameters of platform services. Components receive them through Vault API over HTTPS.

In the Kubernetes environment, secrets are injected through sidecar containers. The sidecar calls Vault, obtains the required secrets, certificates and credentials, then places them inside the pod for use by the main container. The main service receives prepared credentials from the runtime environment, while lifecycle management of secrets, certificates and technical credentials remains in the centralized external domain.

This approach separates responsibility areas:

- platform components generate logs, telemetry events, metrics and secret requests;
- Kubernetes provides standard placement of agents, collectors and sidecar containers next to workloads;
- external services OpenSearch, Prometheus, Grafana and HashiCorp Vault store and provide logs, metrics, monitoring dashboards, secrets, certificates and credentials.

## Appendix

### Diagram Objects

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
| 11 | 3.1 | Metadata Layer | Container | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata. | DataHub |
| 12 | 3.1.1 | DataHub Services | Component | Provides UI, API, metadata graph, ingestion, actions, search, lineage, semantic search, storage, and processing of metadata events. | DataHub, OpenSearch, Neo4j, Kafka, PostgreSQL |
| 13 | 3.1.2 | DataHub MCP Server | Component | Exposes tools, prompts and resources for agent access to metadata. | FastMCP, DataHub |
| 14 | 3.2 | Data Ingestion Layer | Container | Ingests data from source systems. | Python, dlt, Debezium, Kafka, Snowplow, Iglu, Vector |
| 15 | 3.2.1 | DB Batch Loader | Component | Loads snapshot and incremental data from DB-DSS into Iceberg. | Dagster Runtime / K8s Jobs, Python, dlt |
| 16 | 3.2.2 | API Loader | Component | Loads batch data from external DSS directly into Iceberg. | Dagster Runtime / K8s Jobs, Python, dlt |
| 17 | 3.2.3 | Debezium | Component | Reads changes from database transaction logs and publishes CDC events to Kafka. | Java, Kafka Connect, Debezium connectors |
| 18 | 3.2.4 | Snowplow Collector | Component | Receives HTTPS events from trackers and publishes raw events to Kafka. | Scala / JVM |
| 19 | 3.2.5 | External Event Loader | Component | Retrieves data from External Event DSS and publishes it to Kafka. | Dagster Runtime / K8s Jobs, Python, dlt, Kafka Producer |
| 20 | 3.2.6 | Vector Event Gateway | Component | Receives events from backend applications via REST/HTTP and sends them to Kafka. | L7 Proxy (Envoy), Vector, HTTP source, Kafka sink |
| 21 | 3.2.7 | File Uploader | Component | Receives files, stores them in object storage and publishes upload events. | Python, FastAPI,  S3 API Client, Kafka Producer |
| 22 | 3.2.8 | Schema registry | Component | Stores Kafka message schemas. | Kafka |
| 23 | 3.2.9 | Iceberg Sink | Component | Writes events from Kafka to Apache Iceberg tables. | Java, Kafka Connect, Iceberg Sink Connector |
| 24 | 3.2.10 | Ingestion Topics | Component | Provides guaranteed data delivery. | Kafka |
| 25 | 3.2.11 | Snowplow Enrichment Processor | Component | Reads raw events from Kafka, validates them, and enriches them using Iglu schemas. | Snowplow Enrich, Scala / JVM |
| 26 | 3.2.12 | Iglu Schema Registry | Component | Stores Snowplow event schemas for validation and enrichment. | Scala / JVM, HTTP API, JSON Schema |
| 27 | 3.2.13 | Snowplow Event Flattener | Component | Reads enriched events from Kafka and transforms them into flat JSON. | Scala / JVM, HTTP API, JSON Schema |
| 28 | 3.3 | Data Landing Layer | Container | Receives and stores raw tabular data. | MinIO/S3, Apache Iceberg, Trino, Hive Metastore |
| 29 | 3.3.1 | Landing Tables | Component | Stores raw tabular data. | Apache Iceberg, Trino, S3/MinIO, Hive Metastore |
| 30 | 3.4 | Data Core Layer | Container | Loads raw data from Landing, builds and stores the historized core data model in Raw Vault and Business Vault structures. | Apache Iceberg, S3/MinIO, Hive Metastore, Trino, dbt, automate_dv, Data Vault 2.0 |
| 31 | 3.4.1 | Raw Vault Loader | Component | Loads data from Landing Tables into Raw Vault. | Dagster Runtime / k8s Jobs, dbt, automate_dv, dbt-trino |
| 32 | 3.4.2 | Raw Vault | Component | Stores Hub, Link, Satellite, and Reference tables. | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0 |
| 33 | 3.4.3 | Business Vault | Component | Stores PIT, Bridge, derived Links, calculated Satellites, status Satellites, and ClickHouse Export Tables. | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0 |
| 34 | 3.4.4 | Business Vault Loader | Component | Loads data from Raw Vault into Business Vault and creates ClickHouse Export Tables. | Dagster Runtime / K8s Jobs, dbt, automate_dv, dbt-trino |
| 35 | 3.5 | Data Marts Layer | Container | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 36 | 3.5.1 | Data Mart Builder | Component | Builds business data marts through sequential dbt transformations of data from Business Vault and Analytical Data Marts. | Dagster Runtime / K8s Jobs, dbt, dbt-trino |
| 37 | 3.5.2 | Apache Ranger | Component | Manages access to data mart catalogs, schemas, tables, rows, and columns through Trino; applies RBAC/ABAC policies, row filtering, column masking, and audit. | Apache Ranger, Trino Ranger Plugin, PostgreSQL |
| 38 | 3.5.3 | AI Enrichment Processor | Component | Enriches data marts with AI/ML computation results. | Dagster Runtime / K8s Jobs, Python, dbt, Trino Connector, Kafka Producer, Iceberg Sink |
| 39 | 3.5.4 | Analytical Data Marts | Component | Stores prepared analytical data. | Apache Iceberg, S3/MinIO, Hive Metastore, Trino |
| 40 | 3.5.5 | Trino Connector | Component | Loads prepared data. | Kafka Connect |
| 41 | 3.5.6 | Cache Topics | Component | Delivers cache records. | Kafka |
| 42 | 3.5.7 | Redis Connector | Component | Updates In-Memory Store. | Kafka Connect, Redis Sink Connector |
| 43 | 3.5.8 | Lookup Topics | Component | Delivers lookup records. | Kafka |
| 44 | 3.5.9 | In-Memory Store | Component | Stores data for low-latency access. | Redis |
| 45 | 3.5.10 | Stream Enrichment Processor | Component | Enriches events with data mart attributes. | Apache Flink |
| 46 | 3.5.11 | Hot Storage | Component | Stores events from Kafka and hot data from Iceberg. | ClickHouse |
| 47 | 3.5.12 | Search & RAG Builder | Component | Builds online documents, search indexes and multimodal RAG knowledge structures, deletes indexed data upon consent withdrawal. | Dagster Runtime / K8s Jobs, S3 / Trino / OpenSearch connectors, RAG-Anything, MinerU, LightRAG, LibreOffice |
| 48 | 3.5.13 | File Anonymization Service | Component | Anonymizes file data and metadata, deletes files after consent withdrawal. | Python, MinIO/S3 API, LibreOffice headless, Presidio, OCR, PyMuPDF, OpenCV, pydicom/deid, Kafka |
| 49 | 3.5.14 | Search & RAG Store | Component | Stores online profiles, search documents, RAG indexes, chunks, embeddings, metadata, graph relations, and geo indexes. | OpenSearch |
| 50 | 3.5.15 | Graph Loader | Component | Extracts and transforms relational data, then loads it into a Neo4j graph. | Dagster Runtime / K8s Jobs, dlt, Trino connector, Neo4j Bolt driver |
| 51 | 3.5.16 | Graph Store | Component | Stores data as a native graph structure. | Neo4j |
| 52 | 3.5.17 | Secure File Store | Component | Stores original and anonymized files, metadata and processing tags. | MinIO/S3, bucket encryption |
| 53 | 3.6 | Telemetry Collector | Container | Provides centralized processing, normalization, enrichment, buffering, and batching of platform telemetry. | Kubernetes Deployment, Kubernetes Pod, Docker Container, OpenTelemetry Collector Contrib |
| 54 | 3.7 | Artificial Intelligence Layer | Container | Provides secure production runtime environments for AI agents, AI assistants, AI automation, ML/DL/LLM model deployment and computing services, an MCP server, and agentic memory. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models |
| 55 | 3.7.1 | Agent Data Store | Component | Serves DBs: User Memory, Agent Memory, Knowledge Base, Interaction History, Session Memory, Base Skills, User Skills, Shared Skills, Capability RBAC, Validations, Evolution, AI Automation. | PostgreSQL |
| 56 | 3.7.2 | Enterprise AI Agents Runtime | Component | Provides an execution environment for AI agents and AI teams. | Hermes, Paperclip |
| 57 | 3.7.3 | AI Automation Runtime | Component | Provides secure production execution of AI pipelines and AI automation of AI assistants built into business applications. | n8n, Supabase |
| 58 | 3.7.4 | MCP Server | Component | Provides unified access to MCP tools, prompts, and platform resources, applying RBAC validation for agent and user credentials, along with pre- and post-validation chains for requests and response results. | FastMCP |
| 59 | 3.7.5 | Computational Services Runtime | Component | Hosts, executes, proxies ML/DL/LLM/deterministic services. | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy |
| 60 | 3.8 | Data Delivery Layer | Container | Provides reverse-proxy APIs, cache access, streaming topics for controlled data delivery to consumers. | Envoy, Webdis, Kafka |
| 61 | 3.8.1 | Analytical Data Marts API | Component | Proxies requests to analytical marts. | Envoy |
| 62 | 3.8.2 | In-Memory Store API | Component | Provides HTTP access to cache records. | Webdis |
| 63 | 3.8.3 | Streaming Delivery Topics | Component | Stores and delivers streaming data. | Kafka |
| 64 | 3.8.4 | Hot Marts API | Component | Proxies requests to hot analytical data. | Envoy |
| 65 | 3.8.5 | Search & RAG API | Component | Proxies requests to search and RAG context. | Envoy |
| 66 | 3.8.6 | Graph Marts API | Component | Proxies requests to graph data. | Envoy |
| 67 | 3.8.7 | Secure File Store API | Component | Proxies requests to files. | Envoy |
| 68 | 3.9 | Analytical Tools Layer | Container | Provides tools for dashboards, SQL, notebooks, graph analysis, search and object storage browsing. | Apache Superset, CloudBeaver, JupyterHub, Neo4j Browser, OpenSearch Dashboards, OpenMaxIO Object Browser |
| 69 | 3.9.1 | Business Intelligence | Component | Provides dashboards, reports, metrics and OLAP analysis. | Apache Superset |
| 70 | 3.9.2 | SQL Web Client | Component | Provides browser-based SQL querying and data exploration. | CloudBeaver |
| 71 | 3.9.3 | Jupyter Notebooks | Component | Provides notebook-based interactive analysis. | JupyterHub |
| 72 | 3.9.4 | Search & RAG Web Client | Component | Provides search, index inspection and RAG context analysis. | OpenSearch Dashboards |
| 73 | 3.9.5 | Graph Web Client | Component | Provides graph analytics and visualization. | Neo4j Browser |
| 74 | 3.9.6 | Object Storage Web Client | Component | Provides object storage access and operations. | OpenMaxIO Object Browser |
| 75 | 3.10 | Data & AI Lab | Container | Provides DE/ML/AI lifecycles. | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks |
| 76 | 3.10.1 | User ETL | Component | Loads data from production layers into sandboxes. | Apache NiFi |
| 77 | 3.10.2 | ML Factory | Component | Provides the ML lifecycle. | ClearML, AutoGluon, ML/DL/LLM frameworks |
| 78 | 3.10.3 | AI Factory | Component | Provides development and testing of AI agents, MCP prompts, resources, tools, skills, and n8n workflows. | n8n, Supabase, Hermes, Paperclip, FastMCP, fastmcp-remote |
| 79 | 3.10.4 | Sandboxes and artifacts | Component | Stores development data and models. | MinIO/S3, Iceberg/Trino, ClickHouse, Neo4j, OpenSearch, MongoDB, Redis |
| 80 | 3.10.5 | Development Topics | Component | Stores development events. | Kafka |
| 81 | 3.10.6 | DE Runtime | Component | Provides development and testing of data pipelines. | Dagster, CLI Dagster MCP Server, dbt, dbt-labs/dbt-mcp, dlt, dlt-hub/dlt-mcp, fastmcp-remote |
| 82 | 3.10.7 | Gitlab | Component | Stores research, model, data-pipeline repositories; supports change management, review, CI/CD configuration, artifact publishing. | GitLab, Git,  CI/CD, Container Registry |
| 83 | 3.10.8 | Data & AI Lab MCP Server | Component | Exposes tools, resources and prompts for working with laboratory. | FastMCP and others |
| 84 | 3.11 | Orchestration Layer | Container | Orchestrates data pipelines, dbt/dlt jobs, assets, schedules, sensors, orchestration code synchronization. | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python |
| 85 | 3.11.1 | Orchestrator | Component | Orchestrates data platform workflows and job execution. | Dagster |
| 86 | 3.11.2 | Git Sync Sidecar | Component | Synchronizes the orchestration repository from GitLab to the orchestrator Code Location. | git-sync container, Git over HTTPS |
| 87 | 3.11.3 | Orchestration Shared Volume | Component | Stores the current working copy of definitions, assets, jobs, schedules, sensors, dbt models, and Python pipeline code; serves as the Code Location for Dagster. | Kubernetes Volume, PVC |
| 88 | 3.12 | Access Layer | Container | Provides a unified entry point to platform services and controls network access. | L4–L7 Proxy / Gateway |
| 89 | 3.12.1 | L4–L7 Proxy / Gateway | Container | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation. | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT |
| 90 | 4 | Logging and Monitoring Service | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 91 | 4.1 | Logs Storage | External System | Stores logs from platform components for search, analysis, and event investigation. | OpenSearch |
| 92 | 4.2 | Logs Dashboards | External System | Provides an interface for searching, filtering, analyzing logs. | OpenSearch Dashboards |
| 93 | 4.3 | Monitoring Dashboards | External System | Provides dashboards for analyzing Prometheus metrics, component health, technical indicators, and platform alerts. | Grafana |
| 94 | 4.4 | Metrics Monitoring | External System | Collects platform component metrics through metrics endpoints and provides data for monitoring and alerting. | Prometheus |
| 95 | 5 | LDAP Service | External System | Stores user accounts, groups, and organizational structure; used for SSO and authentication in platform services and storage systems. | OpenLDAP |
| 96 | 6 | Identity Provider | External System | Authenticates users, issues identity tokens and provides public keys for token validation by platform services. | Keycloak |
| 97 | 7 | Users | Container | Uses data and AI services directly or indirectly. | Uses Web Browser, Mobile / Desktop App, IDE, Git / SSH Clients |
| 98 | 7.1 | DevOps Engineer | Person | Administers platform infrastructure, access, configurations, deployment, monitoring, and operational processes. | Uses Browser, IDE, Git, SSH |
| 99 | 7.2 | Data Engineer | Person | Develops, tests, and maintains ingestion, data pipelines, dbt models, dlt loaders, and orchestration code. | Uses Browser, IDE, Git, SSH |
| 100 | 7.3 | Data Analyst | Person | Analyzes data, writes, submits SQL queries, builds dashboards, reports, validates data marts, metrics, analytical slices. | Uses Browser |
| 101 | 7.4 | Data Scientist | Person | Prepares datasets, performs EDA, experiments, feature engineering, trains and evaluates models. | Uses Browser, IDE, Git, SSH |
| 102 | 7.5 | MLOps Engineer | Person | Prepares models for deployment, manages artifacts, serving endpoints, monitoring, and the ML lifecycle. | Uses Browser, IDE, Git, SSH |
| 103 | 7.6 | AI Engineer | Person | Develops and tests AI agents/assistents, MCP prompts, resources, tools, skills, and n8n workflows. | Uses Browser, IDE, Git, SSH |
| 104 | 7.7 | Data Steward | Person | Manages metadata, glossary, ownership, domains, documentation, data quality, and governance context. | Uses Browser |
| 105 | 7.8 | Business User | Person | Uses dashboards, reports, analytical views, and AI assistants for business analysis and decision-making. | Uses Browser |
| 106 | 8 | Patient Application | External System | Serves the patient web and mobile application, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 107 | 9 | Appointment Booking | External System | Provides scheduling for medical services, specialists, diagnostic procedures, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 108 | 10 | Medical Marketplace | External System | Supports sales, catalog management, recommendations, order placement, seller assistance for medical services, products, service packages, laboratory tests, with embedded Patient AI Assistant, Partner AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 109 | 11 | Telemedicine | External System | Provides online medical consultations, with embedded Doctor AI Assistant, Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 110 | 12 | Medical Documentation Management | External System | Provides patient medical history, documents, medical reports, lab test results, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 111 | 13 | Smart Device Health & Wellness | External System | Performs smart device-based health monitoring and recommendations, with embedded Patient AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 112 | 14 | Corporate Client Workspace | External System | Provides corporate reporting on programs, limits, SLAs, reconciliations, with embedded Corporate Client AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 113 | 15 | Partner Workspace | External System | Workspace for clinics and their personnel, with embedded Doctor AI Assistant, Partner AI Assistant support. | REST API Client, S3 Client, Embedded BI Client, OpenSearch Client, HTTPS Client |
| 114 | 16 | Call Center & CRM | External System | Analytical CRM and contact center with embedded Marketer AI Assistant, Call Center Operator AI Assistant support. | REST API Client, Kafka Consumer/Producer, OpenSearch Client, ClickHouse Client, HTTPS Client |
| 115 | 17 | Secrets Management System | External System | Manages secrets, certificates, and credentials. | HashiCorp Vault |
| 116 | 18 | External AI Model Services | External System | Provide external LLM, VLM, embedding and reranking model endpoints for platform components. | LLM API, VLM API, Embedding API, Reranking API |


### Diagram Relationships

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2.4 | Client and device DSS | 3.2.4 | Snowplow Collector | Sending client events, device telemetry, sessions, page/screen views, user actions | HTTPS / Snowplow Tracker Protocol |
| 2 | 2 | 2.5 | External event DSS | 3.2.5 | External Event Loader | Sending events and streaming data: product analytics, call tracking, voice communication, support, CRM | REST API / HTTPS, Webhooks |
| 3 | 3 | 2.6 | Backend DSS | 3.2.6 | Vector Event Gateway | Publishing internal business events of aplications | HTTP POST / HTTPS, JSON |
| 4 | 4 | 2.7 | File DSS | 3.2.7 | File Uploader | Sending files | HTTPS, mTLS |
| 5 | 5 | 3 | Enterprise Data, ML and AI Platform | 17 | Secrets Management System | Retrieval of access secrets for platform services | Vault API / HTTPS |
| 6 | 6 | 3 | Enterprise Data, ML and AI Platform | 3.6 | Telemetry Collector | Sends collected and processed Pod, container, and node operating-system logs | OTLP / HTTP, OTLP / gRPC |
| 7 | 7 | 3 | Enterprise Data, ML and AI Platform | 5 | LDAP Service | Retrieval of user accounts, groups and user attributes for authentication and authorization in platform services and storage systems | LDAP / mTLS |
| 8 | 8 | 3 | Enterprise Data, ML and AI Platform | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 9 | 9 | 3.1.1 | DataHub Services | 1 | Kubernetes Cluster | Retrieval of runtime metadata: services,  deployments, namespaces, labels,  annotations, ports and selectors | Kubernetes API / HTTPS |
| 10 | 10 | 3.1.1 | DataHub Services | 4.1 | Logs Storage | Retrieval of service logs, call events, trace/correlation identifiers, and technical events for building lineage, call-chain graph, and updating the architecture description | OpenSearch API / HTTPS |
| 11 | 11 | 3.1.1 | DataHub Services | 3.9.1 | Business Intelligence | Retrieval of metadata  for dashboards, charts, datasets, columns, queries, and BI lineage | Superset API / HTTPS |
| 12 | 12 | 3.1.1 | DataHub Services | 3.5 | Data Marts Layer | Extracts analytical and hot marts databases, schemas, tables metadata; search and RAG indexes, mappings,  fields metadata; graph labels, relationship types, properties metadata; file store buckets, prefixes, object metadata; streaming topics and in-memory store metadata | (Trino JDBC, ClickHouse, OpenSearch REST API,  S3 API, Webdis HTTP interface) / HTTPS, Kafka protocol / mTLS, Bolt / mTLS |
| 13 | 13 | 3.1.1 | DataHub Services | 3.4 | Data Core Layer | Retrieval of Data Vault tables metadata | Trino JDBC / HTTPS |
| 14 | 14 | 3.1.1 | DataHub Services | 3.3 | Data Landing Layer | Retrieval of metadata for tables, columns, data types, partitions, and technical properties | Trino JDBC / HTTPS |
| 15 | 15 | 3.1.1 | DataHub Services | 3.2 | Data Ingestion Layer | Retrieval of metadata for topics, subjects, schema versions, message schemas, producers, and consumers | Kafka Admin API, Schema Registry REST API / HTTPS |
| 16 | 16 | 3.1.1 | DataHub Services | 2 | Data Source Systems (DSS) Layer | Retrieval of source metadata: DB objects, API endpoints, file sources, schemas, fields, formats and technical properties | API / HTTPS, JDBC / mTLS, S3 API / HTTPS |
| 17 | 17 | 3.1.1 | DataHub Services | 3.10.1 | User ETL | Retrieval of metadata for flows, process groups, processors, connections, ports, queues, and execution status | NiFi REST API / HTTPS |
| 18 | 18 | 3.1.2 | DataHub MCP Server | 3.1.1 | DataHub Services | Retrieval and update of metadata for MCP tools, prompts and resources | GraphQL API / HTTPS, REST API / HTTPS |
| 19 | 19 | 3.2.1 | DB Batch Loader | 2.1 | Direct-load DB DSS | Retrieval of snapshot and incremental tabular data | JDBC / HTTPS |
| 20 | 20 | 3.2.1 | DB Batch Loader | 3.3.1 | Landing Tables | Writing snapshot and incremental tabular data | Iceberg API, S3 API / HTTPS |
| 21 | 21 | 3.2.2 | API Loader | 2.2 | Direct-load API DSS | Retrieval of batch data from ads, app stores,  issue tracking, HR, spreadsheets | REST API / HTTPS |
| 22 | 22 | 3.2.2 | API Loader | 3.3.1 | Landing Tables | Writing batch data from APIs | Iceberg API, S3 API / HTTPS |
| 23 | 23 | 3.2.3 | Debezium | 2.3 | CDC DB DSS | Ingestion of CDC events from transaction logs | JDBC / MongoDB Wire Protocol |
| 24 | 24 | 3.2.3 | Debezium | 3.2.8 | Schema registry | Registration and retrieval of CDC event schemas | Schema Registry REST API / HTTPS |
| 25 | 25 | 3.2.3 | Debezium | 3.2.10 | Ingestion Topics | Publishing CDC events | Kafka protocol / mTLS |
| 26 | 26 | 3.2.4 | Snowplow Collector | 3.2.10 | Ingestion Topics | Publishing Snowplow raw events | Kafka protocol / mTLS |
| 27 | 27 | 3.2.5 | External Event Loader | 3.2.10 | Ingestion Topics | Publishing external service events | Kafka protocol / mTLS |
| 28 | 28 | 3.2.6 | Vector Event Gateway | 3.2.10 | Ingestion Topics | Publishing backend events | Kafka protocol / mTLS |
| 29 | 29 | 3.2.7 | File Uploader | 3.2.10 | Ingestion Topics | Publishes file upload events | Kafka protocol / mTLS |
| 30 | 30 | 3.2.7 | File Uploader | 3.5.17 | Secure File Store | Uploading files | S3 API / HTTPS |
| 31 | 31 | 3.2.9 | Iceberg Sink | 3.2.8 | Schema registry | Retrieval of Kafka message schemas | Schema Registry REST API / HTTPS |
| 32 | 32 | 3.2.9 | Iceberg Sink | 3.3.1 | Landing Tables | Writing CDC, backend, and flattened events | Iceberg API, S3 API / HTTPS |
| 33 | 33 | 3.2.9 | Iceberg Sink | 3.2.10 | Ingestion Topics | Receiving CDC events | Kafka protocol / mTLS |
| 34 | 34 | 3.2.11 | Snowplow Enrichment Processor | 3.2.10 | Ingestion Topics | Receiving and enriching Snowplow raw events | Kafka protocol / mTLS |
| 35 | 35 | 3.2.11 | Snowplow Enrichment Processor | 3.2.12 | Iglu Schema Registry | Retrieval of Snowplow schemas for validation and enrichment | HTTP API / HTTPS |
| 36 | 36 | 3.2.13 | Snowplow Event Flattener | 3.2.12 | Iglu Schema Registry | Retrieval of Snowplow schemas for flattening | HTTP API / HTTPS |
| 37 | 37 | 3.2.13 | Snowplow Event Flattener | 3.2.10 | Ingestion Topics | Receiving enriched Snowplow events and publishing flattening events | Kafka protocol / mTLS |
| 38 | 38 | 3.4.1 | Raw Vault Loader | 3.3.1 | Landing Tables | Retrieval of raw tabular data | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 39 | 39 | 3.4.1 | Raw Vault Loader | 3.4.2 | Raw Vault | Loading data for Hubs, Links, Satellites, References | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 40 | 40 | 3.4.4 | Business Vault Loader | 3.4.2 | Raw Vault | Receiving data of Hubs, Links, Satellites, References | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 41 | 41 | 3.4.4 | Business Vault Loader | 3.4.3 | Business Vault | Loading data for PIT, Bridge, derived Links, calculated Satellites, status Satellites | Trino SQL / HTTPS, Hive Metastore / Thrift,  S3 API / HTTPS |
| 42 | 42 | 3.5.1 | Data Mart Builder | 3.4.2 | Raw Vault | Retrieves Raw Vault data | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS |
| 43 | 43 | 3.5.1 | Data Mart Builder | 3.4.3 | Business Vault | Retrieves Bisiness Vault data | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS |
| 44 | 44 | 3.5.1 | Data Mart Builder | 3.5.4 | Analytical Data Marts | Reading and writing business mart data | Trino SQL/HTTPS, Hive Metastore/Thrift, S3 API/HTTPS |
| 45 | 45 | 3.5.3 | AI Enrichment Processor | 3.7.5 | Computational Services Runtime | Publishes computation request events, consumes computation response events | Kafka protocol / mTLS, REST API / HTTPS |
| 46 | 46 | 3.5.3 | AI Enrichment Processor | 3.5.4 | Analytical Data Marts | Receiving data for forecasts and computations, writing results | Trino SQL / HTTPS, Hive Metastore / Thrift, S3 API / HTTPS |
| 47 | 47 | 3.5.4 | Analytical Data Marts | 3.5.2 | Apache Ranger | Applying access policies | Ranger Policy REST API / HTTPS |
| 48 | 48 | 3.5.5 | Trino Connector | 3.5.4 | Analytical Data Marts | Reads prepared data | Trino JDBC / HTTPS |
| 49 | 49 | 3.5.5 | Trino Connector | 3.5.6 | Cache Topics | Publishes cache records | Kafka protocol / mTLS |
| 50 | 50 | 3.5.5 | Trino Connector | 3.5.8 | Lookup Topics | Publishes lookup records | Kafka protocol / mTLS |
| 51 | 51 | 3.5.7 | Redis Connector | 3.5.6 | Cache Topics | Reads cache records | Kafka protocol / mTLS |
| 52 | 52 | 3.5.7 | Redis Connector | 3.5.9 | In-Memory Store | Writes cache records | RESP/mTLS |
| 53 | 53 | 3.5.10 | Stream Enrichment Processor | 3.2.10 | Ingestion Topics | Reads source events | Kafka protocol / mTLS |
| 54 | 54 | 3.5.10 | Stream Enrichment Processor | 3.5.8 | Lookup Topics | Reads lookup records | Kafka protocol / mTLS |
| 55 | 55 | 3.5.10 | Stream Enrichment Processor | 3.8.3 | Streaming Delivery Topics | Publishes enriched events | Kafka protocol / mTLS |
| 56 | 56 | 3.5.11 | Hot Storage | 3.2.10 | Ingestion Topics | Receiving business application events, external system events, behavioral and medical telemetry  | Kafka protocol / mTLS |
| 57 | 57 | 3.5.11 | Hot Storage | 3.4.3 | Business Vault | Reading data from ClickHouse Export Tables | Thrift, S3 API / HTTPS |
| 58 | 58 | 3.5.11 | Hot Storage | 3.5.4 | Analytical Data Marts | Receiving flat analytical tables data | Thrift, S3 API / HTTPS |
| 59 | 59 | 3.5.12 | Search & RAG Builder | 3.5.4 | Analytical Data Marts | Receiving business data, profiles, and metrics | Trino Client REST API / HTTPS,  Thrift, S3 API / HTTPS |
| 60 | 60 | 3.5.12 | Search & RAG Builder | 3.7.5 | Computational Services Runtime | Sends embedding and model inference requests for RAG, receives embeddings and model responses | Model Inference API / HTTPS |
| 61 | 61 | 3.5.12 | Search & RAG Builder | 3.5.14 | Search & RAG Store | Writing profiles, search/RAG indexes, chunks, embeddings, graph relations, metadata, and geo indexes | OpenSearch REST API / HTTPS |
| 62 | 62 | 3.5.12 | Search & RAG Builder | 3.5.17 | Secure File Store | Retrieves objects, updates tags | S3 API / HTTPS, mTLS |
| 63 | 63 | 3.5.13 | File Anonymization Service | 3.2.10 | Ingestion Topics | Receiving consent withdrawal and file upload events | Kafka protocol / mTLS |
| 64 | 64 | 3.5.13 | File Anonymization Service | 3.5.17 | Secure File Store | Reads original files, writes  anonymized versions, updates metadata/tags, deletes files after consent withdrawal | S3 API / HTTPS |
| 65 | 65 | 3.5.15 | Graph Loader | 3.5.4 | Analytical Data Marts | Extracting relational data for graph mapping | Trino SQL / HTTPS, Thrift |
| 66 | 66 | 3.5.15 | Graph Loader | 3.5.16 | Graph Store | Writing nodes, relationships and graph properties | Neo4j Bolt / HTTPS |
| 67 | 67 | 3.6 | Telemetry Collector | 4.1 | Logs Storage | Sends application and node logs | OpenSearch Bulk API / HTTPS |
| 68 | 68 | 3.7.2 | Enterprise AI Agents Runtime | 3.7.4 | MCP Server | Retrieval of MCP prompts, resources and tools | MCP over HTTPS / SSE, mTLS |
| 69 | 69 | 3.7.3 | AI Automation Runtime | 3.7.4 | MCP Server | Retrieves MCP prompts,  resources, tools and proxied MCP capabilities | MCP over HTTPS / SSE, mTLS |
| 70 | 70 | 3.7.4 | MCP Server | 3.8 | Data Delivery Layer | Retrieves Delivery Services data | Trino API HTTPS,  ClickHouse HTTPS,  OpenSearch API / HTTPS,  Bolt / mTLS, S3 API / HTTPS |
| 71 | 71 | 3.7.4 | MCP Server | 3.1.2 | DataHub MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 72 | 72 | 3.7.4 | MCP Server | 3.7.1 | Agent Data Store | Read and Write Data | PostgreSQL Wire protocol / mTLS |
| 73 | 73 | 3.7.4 | MCP Server | 3.10.8 | Data & AI Lab MCP Server | MCP Proxying | MCP over HTTPS / SSE |
| 74 | 74 | 3.7.4 | MCP Server | 3.7.5 | Computational Services Runtime | Retrieval of inference, LLM responses, computations | REST API/HTTPS,  Kafka protocol / mTLS |
| 75 | 75 | 3.7.5 | Computational Services Runtime | 18 | External AI Model Services | Sends external model requests, receives LLM, VLM, embedding and reranking responses | Provider model APIs / HTTPS |
| 76 | 76 | 3.8.1 | Analytical Data Marts API | 3.5.4 | Analytical Data Marts | Retrieval of business data, reference data, and dimensions | Trino Client REST API / HTTPS |
| 77 | 77 | 3.8.2 | In-Memory Store API | 3.5.9 | In-Memory Store | Retrieves cache records | RESP/mTLS |
| 78 | 78 | 3.8.4 | Hot Marts API | 3.5.11 | Hot Storage | Retrieval of events, aggregates, and operational snapshots | ClickHouse / HTTPS |
| 79 | 79 | 3.8.5 | Search & RAG API | 3.5.14 | Search & RAG Store | Retrieves search and RAG data | OpenSearch API / HTTPS |
| 80 | 80 | 3.8.6 | Graph Marts API | 3.5.16 | Graph Store | Retrieves graph data | Bolt / mTLS |
| 81 | 81 | 3.8.7 | Secure File Store API | 3.5.17 | Secure File Store | Retrieves protected objects | S3 API / HTTPS |
| 82 | 82 | 3.9 | Analytical Tools Layer | 3.10.4 | Sandboxes and artifacts | Retrieves sandboxes data | (Trino, ClickHouse)/JDBC/mTLS, (OpenSearch REST API, S3 API)/HTTPS,  (Kafka protocol, Bolt)/mTLS |
| 83 | 83 | 3.9 | Analytical Tools Layer | 3.8 | Data Delivery Layer | Retrieves analytical, search and RAG, graph, hot analytical, file data | Trino JDBC / HTTPS,  ClickHouse HTTPS,  OpenSearch API / HTTPS,  Bolt / mTLS, S3 API / HTTPS |
| 84 | 84 | 3.10.1 | User ETL | 3.3.1 | Landing Tables | Extracts raw DSS data | Trino JDBC / mTLS |
| 85 | 85 | 3.10.1 | User ETL | 3.4 | Data Core Layer | Extracts Data Vault data | Trino JDBC / mTLS |
| 86 | 86 | 3.10.1 | User ETL | 3.8 | Data Delivery Layer | Extracts analytical, streaming,  hot analytical, search and RAG,  graph, secure file store data | (Trino, ClickHouse)/JDBC, (OpenSearch REST API, S3 API)/HTTPS, (Kafka protocol, Bolt)/mTLS |
| 87 | 87 | 3.10.1 | User ETL | 3.10.4 | Sandboxes and artifacts | Uploading data | S3 API / HTTPS, JDBC |
| 88 | 88 | 3.10.1 | User ETL | 3.10.5 | Development Topics | Publishes events | Kafka protocol |
| 89 | 89 | 3.10.2 | ML Factory | 3.10.4 | Sandboxes and artifacts | Sending and receiving dataset versions, model artifacts | S3 API / HTTPS |
| 90 | 90 | 3.10.2 | ML Factory | 3.7.5 | Computational Services Runtime | Retrieves deployment and execution tasks, sends execution status | GitLab CI/CD, Kubernetes API / HTTPS |
| 91 | 91 | 3.10.2 | ML Factory | 3.10.7 | Gitlab | Sending and receiving training code, pipeline definitions, training  configs and container images | Git over HTTPS, OCI HTTPS |
| 92 | 92 | 3.10.3 | AI Factory | 3.10.4 | Sandboxes and artifacts | Read and write agent / assistant data | PostgreSQL Wire protocol / mTLS |
| 93 | 93 | 3.10.3 | AI Factory | 3.10.7 | Gitlab | Receiving code of agents, MCP servers, skills, tools, prompts, workflow definitions and configs; publishing validation results | Git over HTTPS,  OCI Registry API / HTTPS,  GitLab REST API / HTTPS  |
| 94 | 94 | 3.10.6 | DE Runtime | 3.10.5 | Development Topics | Consumes and publishes events | Kafka protocol |
| 95 | 95 | 3.10.6 | DE Runtime | 3.10.4 | Sandboxes and artifacts | Reading and writing data of data pipelines | S3 API / HTTPS, JDBC |
| 96 | 96 | 3.10.7 | Gitlab | 3.10.6 | DE Runtime | CI/CD deploy of Dagster code, dbt models, dlt pipelines, service code | Git over HTTPS |
| 97 | 97 | 3.10.7 | Gitlab | 3.7.4 | MCP Server | CI/CD deploy of MCP server, tools, resources and prompts | GitLab CI/CD, Kubernetes API / HTTPS |
| 98 | 98 | 3.10.7 | Gitlab | 3.7.3 | AI Automation Runtime | CI/CD deploy of configs and workflows | GitLab CI/CD, n8n API / HTTPS |
| 99 | 99 | 3.10.7 | Gitlab | 3.7.2 | Enterprise AI Agents Runtime | CI/CD deploy of AI Agents code | GitLab CI/CD, Kubernetes API / HTTPS |
| 100 | 100 | 3.10.7 | Gitlab | 3.11.2 | Git Sync Sidecar | Code synchronization and assets update | Git over HTTPS, REST API / HTTPS |
| 101 | 101 | 3.11.1 | Orchestrator | 3.5.15 | Graph Loader | Triggers graph loading job and retrieves job execution status | Kubernetes API / HTTPS |
| 102 | 102 | 3.11.1 | Orchestrator | 3.5.12 | Search & RAG Builder | Triggers search and RAG building job and retrieves job execution status | Kubernetes API / HTTPS |
| 103 | 103 | 3.11.1 | Orchestrator | 3.5.1 | Data Mart Builder | Triggers data mart building job and retrieves job execution status | Kubernetes API / HTTPS |
| 104 | 104 | 3.11.1 | Orchestrator | 3.5.3 | AI Enrichment Processor | Triggers AI enrichment processing job and retrieves job execution status | Kubernetes API / HTTPS |
| 105 | 105 | 3.11.1 | Orchestrator | 3.4.4 | Business Vault Loader | Triggers Business Vault loading job and retrieves job execution status | Kubernetes API / HTTPS |
| 106 | 106 | 3.11.1 | Orchestrator | 3.4.1 | Raw Vault Loader | Triggers Raw Vault loading job and retrieves job execution status | Kubernetes API / HTTPS |
| 107 | 107 | 3.11.1 | Orchestrator | 3.2.2 | API Loader | Triggers API data loading job and retrieves job execution status | Kubernetes API / HTTPS |
| 108 | 108 | 3.11.1 | Orchestrator | 3.2.1 | DB Batch Loader | Triggers batch, snapshot, and incremental data loading jobs and retrieves job execution status | Kubernetes API / HTTPS |
| 109 | 109 | 3.11.1 | Orchestrator | 3.1.1 | DataHub Services | Publishing metadata for jobs, assets, dbt assets, runs, schedules, sensors execution status, and orchestration lineage through dagster-datahub | REST API / HTTPS, DataHub GMS API / HTTPS |
| 110 | 110 | 3.11.1 | Orchestrator | 3.11.3 | Orchestration Shared Volume | Reading definitions, assets, jobs, schedules, sensors, dbt models, and Python pipeline code | Filesystem write / volume mount |
| 111 | 111 | 3.11.2 | Git Sync Sidecar | 3.11.3 | Orchestration Shared Volume | Writing the current working copy of the orchestration repository to the orchestrator Code Location | Filesystem write / volume mount |
| 112 | 112 | 3.12.1 | L4–L7 Proxy / Gateway | 3 | Enterprise Data, ML and AI Platform | Requests to platform component metrics endpoints for retrieving technical metrics and servce status | HTTPS, OpenMetrics / HTTPS |
| 113 | 113 | 3.12.1 | L4–L7 Proxy / Gateway | 3.5.2 | Apache Ranger | Requests to UI and API for managing access policies, masking, row-level filtering | HTTPS, REST API / HTTPS |
| 114 | 114 | 3.12.1 | L4–L7 Proxy / Gateway | 3.7.2 | Enterprise AI Agents Runtime | Requests to AI Agent UI, sending user messages and receiving agent responses | HTTPS, WSS, mTLS |
| 115 | 115 | 3.12.1 | L4–L7 Proxy / Gateway | 3.7.3 | AI Automation Runtime | Requests to n8n UI, workflow management API, receiving UI and API responses | REST API, HTTPS, mTLS |
| 116 | 116 | 3.12.1 | L4–L7 Proxy / Gateway | 3.7.5 | Computational Services Runtime | Requests to compution APIs and  receiving compution  API results | REST API, HTTPS, Kafka protocol, mTLS |
| 117 | 117 | 3.12.1 | L4–L7 Proxy / Gateway | 3.8 | Data Delivery Layer | Retrieves analytical, cache, search and RAG,  graph, hot analytical, file stores, streaming data | (Trino REST API, Webdis HTTP interface,  ClickHouse, OpenSearch REST API, S3 API)/HTTPS, (Kafka protocol, Bolt)/mTLS |
| 118 | 118 | 3.12.1 | L4–L7 Proxy / Gateway | 3.9 | Analytical Tools Layer | Retrieves Apache Superset, CloudBeaver,  JupyterHub, OpenSearch Dashboards, Neo4j Browser, OpenMaxIO Object Browser UI;  analytical, search and RAG, graph, hot  analytical, file store, secure file store data | Superset, Jupyter, OpenSearch REST API/HTTPS, CloudBeaver GraphQL API/HTTPS,  Jupyter, Bolt WSS, HTTPS |
| 119 | 119 | 3.12.1 | L4–L7 Proxy / Gateway | 3.10.2 | ML Factory | Requests to ClearML UI and ML Factory APIs | HTTPS, REST API / HTTPS |
| 120 | 120 | 3.12.1 | L4–L7 Proxy / Gateway | 3.10.3 | AI Factory | Requests to n8n UI, AI chats, AI agent APIs, and MCP services | HTTPS, WSS, MCP over HTTPS / SSE |
| 121 | 121 | 3.12.1 | L4–L7 Proxy / Gateway | 3.10.7 | Gitlab | Requests to GitLab UI, sending and receiving code, CI/CD metadata, container images | HTTPS, Git HTTPS, Git SSH, OCI HTTPS |
| 122 | 122 | 3.12.1 | L4–L7 Proxy / Gateway | 3.10.6 | DE Runtime | Requests to Dagster UI, dev/test environment APIs | HTTPS, GraphQL API / HTTPS, REST API / HTTPS |
| 123 | 123 | 3.12.1 | L4–L7 Proxy / Gateway | 3.10.1 | User ETL | Requests to Apache NiFi UI and REST API | HTTPS, REST API / HTTPS |
| 124 | 124 | 3.12.1 | L4–L7 Proxy / Gateway | 3.1.1 | DataHub Services | Requests to catalog UI and API for viewing, searching, creating and updating metadata,lineage, ownership, schemas, domains, glossary, tags, and documentation | HTTPS, GraphQL API / HTTPS, REST API / HTTPS |
| 125 | 125 | 3.12.1 | L4–L7 Proxy / Gateway | 3.11.1 | Orchestrator | Requests to Dagster UI and GraphQL API for managing orchestration | HTTPS, GraphQL API / HTTPS |
| 126 | 126 | 3.12.1 | L4–L7 Proxy / Gateway | 6 | Identity Provider | Retrieval of public keys for JWT validation | JWKS / HTTPS |
| 127 | 127 | 4.2 | Logs Dashboards | 4.1 | Logs Storage | Requests to search, filter, aggregate, and retrieve logs | OpenSearch API / HTTPS |
| 128 | 128 | 4.3 | Monitoring Dashboards | 4.4 | Metrics Monitoring | Requests to retrieve metrics, component status, technical indicators, and platform alerts | Prometheus API / HTTPS |
| 129 | 129 | 4.4 | Metrics Monitoring | 3.12.1 | L4–L7 Proxy / Gateway | Requests for retrieving metrics and platform component status | OpenMetrics / HTTPS |
| 130 | 130 | 6 | Identity Provider | 5 | LDAP Service | Retrieval of user accounts, groups and user attributes for SSO, authentication, and authorization | LDAP / mTLS |
| 131 | 131 | 7 | Users | 6 | Identity Provider | User authentication and retrieval of identity tokens for access to platform services | OpenID Connect / HTTPS |
| 132 | 132 | 7.1 | DevOps Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with GitLab and access to production environment to deploy infrastructure and DevOps AI Agent for delegated DevOps work | VPN, HTTPS, WSS, SSH |
| 133 | 133 | 7.1 | DevOps Engineer | 4.3 | Monitoring Dashboards | Retrieval of dashboard UI, metrics, component status, technical indicators and platform alerts | HTTPS |
| 134 | 134 | 7.1 | DevOps Engineer | 4.2 | Logs Dashboards | Retrieval of dashboard UI, search result and logs | HTTPS |
| 135 | 135 | 7.2 | Data Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client GitLab, DE Environments, Dagster Control Plane, User ETL, ClickHouse UI, Schema Registry to develop and operate data pipelines, Data Engineering AI Agent for delegated data engineering work | VPN, HTTPS, WSS, SSH |
| 136 | 136 | 7.3 | Data Analyst | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence, SQL Web Client to analyze data and prepare reports, Data Analyst AI Agent for delegated analytical work | VPN, HTTPS, WSS |
| 137 | 137 | 7.4 | Data Scientist | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client, Jupyter Notebooks to analyze data and prototype models, Data Science AI Agent for delegated data science work | VPN, HTTPS, WSS |
| 138 | 138 | 7.5 | MLOps Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Object Storage Web Client, ML Factory, GitLab, ML Services to train, deploy, serve, monitor models, MLOps AI Agent for delegated MLOps work | VPN, HTTPS, WSS, SSH |
| 139 | 139 | 7.6 | AI Engineer | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with bject Storage Web Client, Search & RAG Web Client, GitLab, AI Automation Environments, AI Factory to develop AI agents, MCP artifacts, AI workflows, AI Engineering AI Agent for delegated AI engineering work | VPN, HTTPS, WSS, SSH |
| 140 | 140 | 7.7 | Data Steward | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with DataHub Services to manage metadata, ownership, documentation,  data quality and governance, Data Governance AI Agent for delegated governance work | VPN, HTTPS, WSS |
| 141 | 141 | 7.8 | Business User | 3.12.1 | L4–L7 Proxy / Gateway | Data exchange with Business Intelligence to analyze business metrics and make decisions, Business Analysis and Decision AI Agent for delegated business analysis and decision support | VPN, HTTPS, WSS |
| 142 | 142 | 8 | Patient Application | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient and risk profiles, segments, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 143 | 143 | 9 | Appointment Booking | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of doctor and clinic profiles, matching recommendations, AI assistent data | (REST API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 144 | 144 | 10 | Medical Marketplace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of medical commerce profiles, segments, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 145 | 145 | 11 | Telemedicine | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient and doctor profiles, documents, consultation summaries, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 146 | 146 | 12 | Medical Documentation Management | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of digitized medical data, document summaries, OCR/parsing results, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 147 | 147 | 13 | Smart Device Health & Wellness | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of patient profiles, scores, alert scores, forecasts, monitoring  recommendations, AI assistent data | REST API, Kafka protocol, OpenSearch API, HTTPS, mTLS |
| 148 | 148 | 14 | Corporate Client Workspace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of reports on corporate programs, limit usage, service SLAs, reconciliations, AI assistent data | REST API, HTTPS, mTLS |
| 149 | 149 | 15 | Partner Workspace | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of partner profiles, ratings, demand metrics, scores, recommendations, AI assistent data | (REST API, S3 API, OpenSearch API)/HTTPS, HTTPS, WSS,  mTLS |
| 150 | 150 | 16 | Call Center & CRM | 3.12.1 | L4–L7 Proxy / Gateway | Retrieval of CRM profiles, interaction summaries,  scores, segments, recommendations, AI assistent data | REST API, Kafka protocol, OpenSearch API, ClickHouse HTTP API, HTTPS, mTLS |


---

<p align="center"><a href="C2-Platform-Container-Model">← Back</a> &nbsp;|&nbsp; <a href="C3-Metadata-Layer">Next →</a></p>