The general component model presents the Enterprise Data, ML and AI Platform as a single technology landscape and a set of core capabilities for working with data, analytics and AI.

The model captures the architecture layers represented by containers in the model and reflects the technologies and components included in those layers. It also shows integrations with providers and consumers of data and AI capabilities, previously considered at the C2 level.

The diagram below shows the detailed component composition and baseline integrations.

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

**Redis** is an in-memory key-value data store designed to provide minimal read latency. It is used by services inside and outside the platform, platform components and AI agents as a cache for precomputed records, intermediate results and frequently requested data, providing fast access to them.

**ClickHouse** is a column-oriented DBMS for real-time OLAP, used for event and time-series processing with fast aggregations and analytical reads.

**OpenSearch** is a distributed search store for full-text, filtering and vector search. It is used by AI services, platform search components and RAG pipelines to store documents, vector representations and metadata, support geosearch, provide fast retrieval access to data with scalability and fault tolerance.

**Neo4j** is a graph database used to analyze profiles of people and organizations, relationships between them, to organize a knowledge base.

**MinIO** is S3-compatible object storage. It is used as a secure file store for medical and other documents, including their anonymized and masked versions. Documents stored as objects require tagging, encryption, access control and deletion support when consent is withdrawn.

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

TODO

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

TODO

### Diagram Relationships

TODO
