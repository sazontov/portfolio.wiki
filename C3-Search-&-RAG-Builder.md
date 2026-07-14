<p align="right"><a href="C3-Сервис-построения-поиска-и-RAG">РУС</a></p>

Search & RAG Builder creates search documents, indexes, and Retrieval-Augmented Generation (RAG) structures for tabular business data and files. The results are stored in the OpenSearch-based Search & RAG Store and are used for full-text, attribute-based, geographic, and semantic search, as well as for preparing context for AI agents, AI assistants, and AI processes.

Search & RAG Builder contains three services and three corresponding pipelines:

1. Profile Indexing Service — builds search profiles and RAG from tabular data.
2. File Indexing Service — builds search documents and multimodal RAG from files.
3. Index Cleanup Service — deletes indexed and derived data after consent withdrawal.

[![C3 — Search & RAG Builder](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/RAG-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/RAG-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/RAG-C3.svg)

## Service Purpose and Boundaries

Search & RAG Builder prepares data for search and context retrieval. The service receives ready-to-use business data from Analytical Data Marts and objects permitted for processing from Secure File Store, invokes LLMs, VLMs, and embedding models in Artificial Intelligence Layer, and writes derived documents to OpenSearch.

Search & RAG Store contains:

- search profiles of people and enterprises;
- search representations of files;
- text and multimodal chunks;
- embeddings of chunks, entities, and relations;
- extracted entities and relations between them;
- the logical graph structure of RAG;
- source, version, and provenance metadata;
- geographic fields and indexes;
- document indexing state.

Dagster initiates each of the three processes in Kubernetes and retrieves the execution status of the `job`. Profile Indexing Service and File Indexing Service use Model Inference API of Artificial Intelligence Layer. The enterprise inference endpoint provides a unified interface to models and returns generated text, entities, relations, and embeddings.

## Technology Foundation

### OpenSearch as the Search and RAG Store

OpenSearch is selected as the unified Search & RAG Store because a single open-source technology combines several data-retrieval methods:

- full-text search and BM25 ranking;
- exact search and attribute-based filtering;
- embedding storage and k-NN search;
- hybrid combination of lexical and semantic relevance;
- search by geographic coordinates and areas;
- storage of nested structures, entities, relations, and metadata.

Fields of type `text` are analyzed and used for full-text search, while fields of type `keyword` preserve exact values for identifiers, codes, statuses, filters, and aggregations. OpenSearch uses BM25 by default for lexical ranking. Embeddings are stored in `knn_vector` fields, and hybrid search combines results from lexical and semantic queries through a search pipeline. Profile geographic coordinates are stored in `geo_point`. Structured multivalued attributes that must preserve relationships between fields within the same array element are represented by the `nested` type.

Documentation: [keyword search and BM25](https://docs.opensearch.org/latest/search-plugins/keyword-search/), [`text` and `keyword` types](https://docs.opensearch.org/latest/query-dsl/term-vs-full-text/), [`knn_vector`](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-vector/), [hybrid search](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/), [`geo_point`](https://docs.opensearch.org/latest/mappings/supported-field-types/geo-point/), [`nested`](https://docs.opensearch.org/latest/mappings/supported-field-types/nested/).

For bulk writes, Profile Indexing Service and File Indexing Service use OpenSearch Bulk API, which combines indexing, update, and deletion operations in a single request and reduces network overhead. Explicit mappings define field structure and types. Index aliases provide a stable logical access point and support atomic switching to a new index version during a full rebuild.

Documentation: [Bulk API](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/), [mappings](https://docs.opensearch.org/latest/mappings/), [index aliases](https://docs.opensearch.org/latest/im-plugin/index-alias/).

### LightRAG as the Graph RAG Structure

The architecture builds graph-vector RAG based on LightRAG. It extends conventional similar-chunk retrieval with entities and relations extracted from profiles and documents. This structure supports questions about a specific object, relationships between objects, and topics distributed across multiple sources.

The current version of LightRAG supports OpenSearch as a unified backend for four logical storage types:

| LightRAG storage type | Content in the architecture |
|---|---|
| `KV_STORAGE` | Chunking results, LLM stage outputs, extracted structures, and service values |
| `VECTOR_STORAGE` | Embeddings of text and multimodal chunks, entities, and relations |
| `GRAPH_STORAGE` | Entity nodes, relations, and their descriptions forming the knowledge graph |
| `DOC_STATUS_STORAGE` | Source registry, processing state, and version |

In this role, OpenSearch stores logical graph records managed by LightRAG algorithms. A separate Profile 360 graph data mart in Neo4j serves independent graph analytics.

LightRAG supports several retrieval modes:

| Mode | Purpose |
|---|---|
| `local` | Context retrieval around specific entities and their immediate attributes |
| `global` | Retrieval of general topics and chains of relations across documents |
| `hybrid` | Combination of local and global graph context |
| `naive` | Conventional vector-similarity chunk retrieval |
| `mix` | Combination of local, global, and conventional vector retrieval |

The query context contains three related parts: entities, relations, and source chunks. The source of each element is preserved for traceability and subsequent deletion. When data is updated, LightRAG supports incremental document addition; when a document is deleted, affected entities and relations are recalculated and related vector indexes are updated.

Documentation: [LightRAG](https://github.com/HKUDS/LightRAG), [working with entities, relations, and document deletion](https://github.com/HKUDS/LightRAG/blob/main/docs/ProgramingWithCore.md).

### RAG-Anything and MinerU for Multimodal Files

The meaning of a file is formed by text, tables, diagrams, images, formulas, captions, and the relative arrangement of elements. RAG-Anything is built on top of LightRAG and organizes a multimodal process: document parsing, element classification, processing of each modality, construction of entities and cross-modal relations, indexing, and subsequent retrieval.

MinerU converts PDF, images, DOCX, PPTX, and XLSX into machine-readable Markdown and JSON. It reconstructs the reading order of complex layouts, preserves headings and structure, extracts images and tables, converts formulas to LaTeX, and performs OCR for scanned documents. LibreOffice in `headless` mode is used for server-side opening and conversion of Office documents when a format requires preliminary normalization before parsing.

Text elements are sent to an LLM and an embedding model. Images, diagrams, and other visual elements are sent to a VLM; the generated descriptions and extracted features are linked to the text, tables, and element position in the document. As a result, a question can retrieve combined context from the text, image, and table of the same file.

Documentation: [RAG-Anything](https://github.com/HKUDS/RAG-Anything), [MinerU](https://github.com/opendatalab/MinerU), [LibreOffice command-line parameters](https://help.libreoffice.org/latest/en-US/text/shared/guide/start_parameters.html).

### Orchestration, Data Extraction, and File Storage

| Technology | Role in Search & RAG Builder | Rationale |
|---|---|---|
| Dagster | Initiates three `job` executions in Kubernetes, tracks execution, and retrieves status | K8sRunLauncher creates a separate Kubernetes Job for each execution and isolates the compute resources of indexing processes |
| Kubernetes Jobs | Execute Profile Indexing Service, File Indexing Service, and Index Cleanup Service | Batch processing receives dedicated CPU/GPU/memory limits, retry support, and a controlled lifecycle |
| dlt | Manages extraction and normalization of tabular data in Profile Indexing Service | Supports incremental loading, pipeline state, schema evolution, and data contracts |
| Trino | Reads business data, profiles, and metrics from Analytical Data Marts | Provides unified SQL access to Apache Iceberg tables in object storage |
| MinIO/S3 | Stores original and anonymized files, metadata, and processing tags | S3 API provides object access to large binary data independently of the search index |
| HashiCorp Vault | Provides service credentials, certificates, and access secrets for Trino, S3, OpenSearch, and Model Inference API | Centralized secret issuance and renewal prevents secrets from being stored in code and `job` configuration |

Documentation: [Dagster and Kubernetes](https://docs.dagster.io/integrations/libraries/k8s/dagster-k8s), [dlt](https://dlthub.com/docs/intro), [Trino Iceberg connector](https://trino.io/docs/current/connector/iceberg.html), [Trino S3 support](https://trino.io/docs/current/object-storage/file-system-s3.html), [MinIO](https://github.com/minio/minio), [Vault secrets engines](https://developer.hashicorp.com/vault/docs/secrets).

## Search & RAG Store Structure

Search and RAG data are represented by several logical document types. The specific physical division into indexes and aliases is determined by volume, lifecycle, and access policy.

| Document type | Core attributes | Purpose |
|---|---|---|
| Search profile | Profile identifier and type, personal and organization names, identifiers, statuses, segments, metrics, relations, geographic fields, version, and source | Search for Person 360 and Enterprise 360, filtering, and retrieval of an operational profile |
| File document | Object identifier, file name and type, version, tags, S3 reference, owner, source, and processing state | File search and association of RAG results with the source object |
| Semantic chunk | Source identifier, text, heading, position, chunk type, embedding, and model version | Vector and hybrid context retrieval |
| Multimodal chunk | Modality type, textual representation, reference to an image or table, document position, VLM description, and embedding | Context retrieval from images, tables, formulas, and mixed content |
| Entity | Name, type, description, embedding, and source identifiers | Node of the RAG graph structure |
| Relation | Source and target entities, type, description, keywords, weight, and sources | Relation in the graph structure and context for multi-object queries |
| Indexing metadata | Source identifier, version, processing time, model, state, and checksum | Idempotent update, traceability, and deletion of derived data |
| Geographic representation | `geo_point` or `geo_shape`, coordinate type and source | Search for profiles and objects by distance or area |

Each derived document contains a stable reference to its source. This relationship is required to verify answer provenance, reindex a changed object, and completely delete derived data.

## Building the Search Profile

A search profile is a denormalized representation of Person 360 or Enterprise 360 prepared for search and operational retrieval. It is organized around one central entity and contains the most frequently used identifiers, descriptions, statuses, segments, metrics, and relations.

### Profile Field Groups

- **Identification:** `profile_id`, `profile_type`, business keys, external identifiers, and alternative names.
- **Full-text search:** personal or organization name, normalized variants, description, address and contact representations, and domain-specific characteristics.
- **Exact filters:** type, status, segment, category, domain, activity indicators, and classification codes.
- **Metrics:** numeric metrics, aggregates, event dates, and last update time.
- **Related objects:** roles, products, organizations, persons, and other multivalued relations in `nested` fields.
- **Geography:** coordinates and service areas in `geo_point` and `geo_shape`.
- **Semantics:** generated profile description, semantic chunks, and `knn_vector` fields.
- **Governance:** source, version, calculation date, sensitivity classification, access attributes, and lineage.

Fields intended for both full-text and exact search are indexed as multi-fields: the main value uses the `text` type, while the subfield uses the `keyword` type. Search results can combine BM25, filters, geographic conditions, and k-NN search over the profile description. Hybrid search normalizes and combines scores from lexical and semantic queries.

## Pipeline 1. Building Search Profiles and RAG from Tabular Data

### Profile Indexing Use Case

**Component:** Profile Indexing Service.

**Trigger:** Orchestration Layer initiates a profile indexing and RAG building `job` through Kubernetes API/HTTPS and retrieves execution status.

**Sources:** business data, profiles, and metrics from Analytical Data Marts.

**Result:** search profiles, semantic chunks, embeddings, entities, relations, metadata, and geographic fields are written to Search & RAG Store.

#### Main Scenario

1. Dagster creates a Kubernetes Job for Profile Indexing Service and tracks its execution.
2. Profile Indexing Service obtains service credentials, certificates, and access secrets for Trino, OpenSearch, and Model Inference API from HashiCorp Vault.
3. Through Trino, the service reads changed business data, Profile 360, and metrics from Analytical Data Marts. dlt stores incremental extraction state, normalizes input structures, and controls schema changes.
4. Rows from several analytical views are joined around the central Person 360 or Enterprise 360 entity.
5. The service builds the deterministic part of the search profile: identifiers, exact attributes, statuses, metrics, relations, and geography.
6. LLM requests are sent to Artificial Intelligence Layer to generate descriptions, semantic chunks, entities, and relations.
7. Profile text, chunks, and entity and relation descriptions are sent to the embedding model; the service receives vectors of a consistent dimensionality.
8. LightRAG combines chunks, entities, relations, sources, and embeddings into a graph-vector RAG structure.
9. Profile Indexing Service performs upsert operations for the search profile and derived documents through OpenSearch REST API/HTTPS. Bulk API is used for batch writes.
10. After a successful write, Dagster receives the completed `job` status; metrics, logs, and component status are sent to Logging and Monitoring Service.

### Characteristics of RAG over Tabular Data

A tabular source already contains structured facts and relations. Profile Indexing Service preserves exact values as profile attributes, while the LLM uses them to build a coherent description and semantic chunks. Identifiers, statuses, and numeric metrics remain deterministic fields; generated text supplements them for natural-language search.

The RAG graph includes the central profile entity, related persons and organizations, products, events, categories, and relations between them. Each node and relation retains a reference to the Analytical Data Marts rows or views from which it was derived.

## Pipeline 2. Building Search Documents and RAG from Files

### File Indexing Use Case

**Component:** File Indexing Service.

**Trigger:** Orchestration Layer initiates a file indexing and RAG building `job` through Kubernetes API/HTTPS and retrieves execution status.

**Sources:** original or anonymized files permitted for indexing, their metadata, and tags in Secure File Store.

**Result:** file documents, search/RAG indexes, multimodal chunks, embeddings, entities, relations, and metadata are written to Search & RAG Store; S3 object tags reflect the indexing result.

#### Main Scenario

1. Dagster creates a Kubernetes Job for File Indexing Service and tracks its execution.
2. File Indexing Service obtains service credentials, certificates, and access secrets for S3, OpenSearch, and Model Inference API from HashiCorp Vault.
3. The service reads metadata and tags from Secure File Store, selects objects permitted for indexing, and retrieves their content through S3 API/HTTPS with mTLS.
4. Office documents are normalized with LibreOffice in `headless` mode when required.
5. MinerU parses the document and produces a machine-readable structure: text blocks, headings, tables, formulas, images, captions, coordinates, and reading order.
6. RAG-Anything classifies elements by modality and preserves their association with the document, page, section, and adjacent elements.
7. Text chunks are sent to an LLM, while visual elements are sent to a VLM. The service receives descriptions, extracted entities, relations, and cross-modal links.
8. The embedding model creates vectors for text and multimodal chunks, entities, and relations.
9. LightRAG builds a graph-vector structure linking the document, its chunks, entities, relations, and the source S3 object.
10. Through OpenSearch REST API/HTTPS, File Indexing Service writes the file document, chunks, embeddings, entities, relations, and metadata.
11. The service updates the object tags in Secure File Store, recording the indexing result and processing version.
12. Dagster receives the completed `job` status; metrics, logs, and component status are sent to Logging and Monitoring Service.

### Characteristics of Multimodal RAG

A text chunk stores the original text and its position in the document structure. A table is represented both as structured data and as a textual description. An image or diagram retains an object reference, a VLM description, and its own embedding. A formula is linked to its LaTeX representation and surrounding text. Cross-modal relations connect a caption to an image, a table to a section, a formula to its explanation, and an entity to multiple representations in the document.

This RAG supports questions whose answers are distributed across text and visual elements. Sources remain traceable to the file, page, and chunk.

## Pipeline 3. Deleting Search and RAG Data

### Deletion Use Case after Consent Withdrawal

**Component:** Index Cleanup Service.

**Trigger:** Orchestration Layer initiates an index cleanup `job` after receiving information about withdrawal of permission to process documents containing personal or medical data.

**Sources:** objects, metadata, and tags in Secure File Store; search and RAG documents in Search & RAG Store.

**Result:** all derived documents related to the affected source are deleted from OpenSearch, RAG relations are recalculated, and object tags reflect the cleanup result.

#### Main Scenario

1. Dagster creates a Kubernetes Job for Index Cleanup Service and tracks its execution.
2. Index Cleanup Service obtains service credentials, certificates, and access secrets for S3 and OpenSearch from HashiCorp Vault.
3. The service reads objects, metadata, and tags from Secure File Store to determine the set of sources to delete.
4. For each source, the service creates a complete list of derived data: file document, chunks, embeddings, entities, relations, graph records, and state metadata.
5. Index Cleanup Service deletes data through OpenSearch REST API. Delete Document API, Bulk API, or Delete by Query API is used for related sets based on the stable source identifier.
6. LightRAG deletes document chunks, removes entities and relations unique to the document, rebuilds shared entities and relations that also occur in other sources, and updates vector indexes.
7. Index Cleanup Service updates metadata and tags in Secure File Store, recording completion of index cleanup.
8. Dagster receives the completed `job` status; metrics, logs, and component status are sent to Logging and Monitoring Service.

Documentation: [Delete Document API](https://docs.opensearch.org/latest/api-reference/document-apis/delete-document/), [Delete by Query API](https://docs.opensearch.org/latest/api-reference/document-apis/delete-by-query/), [document deletion in LightRAG](https://github.com/HKUDS/LightRAG/blob/main/docs/ProgramingWithCore.md#delete-by-document-id).

### Reasons for Deleting Derived Data

Chunks, embeddings, generated descriptions, entities, and relations are derived representations of the source document and may preserve its personal or medical content. Complete cleanup covers the S3 object and all derived records available to full-text search, semantic retrieval, and RAG context construction.

Index Cleanup Service removes all search copies and derived representations, prevents their use in new responses, and preserves the integrity of the shared graph structure. Recalculation preserves shared entities and relations confirmed by other permitted sources.

## Search and RAG Usage

In the overall platform architecture, Search & RAG Store is served through Search & RAG API of the Data Delivery Layer. Consumers include enterprise applications, search interfaces, AI assistants, AI agents, and AI processes. Access for AI components can also be provided through controlled MCP tools.

### Search Scenario

1. The consumer sends a search query, filters, and data-scope parameters to Search & RAG API.
2. The API applies the access context and constructs a query to OpenSearch.
3. OpenSearch performs full-text BM25 search, exact filtering, geographic conditions, vector k-NN search, or hybrid search.
4. The consumer receives matching profiles or documents, relevant chunks, core attributes, and references to permitted sources.

### RAG Scenario

1. An AI assistant, AI agent, or AI process sends a question and access context through Search & RAG API or a controlled MCP tool.
2. LightRAG retrieves local, global, and vector context: entities, relations, and source chunks.
3. For file-based RAG, RAG-Anything adds relevant images, tables, formulas, and cross-modal relations.
4. The context is limited by the allowed volume, access attributes, and the user’s permitted sources.
5. An LLM or VLM in Artificial Intelligence Layer generates an answer based on the retrieved context.
6. The answer is returned with references to the source profiles, files, and chunks for provenance verification.

The search profile is used to find and select entities quickly. RAG is used for natural-language questions, combining facts from multiple chunks, and explaining relations between entities. Both scenarios rely on the same versioned Search & RAG Store structure.

## Data Access and Protection

Search & RAG API passes the consumer identity and query restrictions to OpenSearch. OpenSearch roles restrict access to indexes and operations, Document-Level Security filters documents, and Field-Level Security hides individual fields. Owner, domain, profile, consent, and sensitivity-class attributes are included in indexed-document metadata and participate in filtering.

Indexing services have separate technical write roles. User and agent roles receive read and search permissions. This separation accounts for an OpenSearch limitation: Document-Level Security and Field-Level Security apply to read operations, while write permissions are governed by index permissions.

Documentation: [OpenSearch users and roles](https://docs.opensearch.org/latest/security/access-control/users-roles/), [Document-Level Security](https://docs.opensearch.org/latest/security/access-control/document-level-security/), [Field-Level Security](https://docs.opensearch.org/latest/security/access-control/field-level-security/).

## Secrets, Logging, and Metrics

Profile Indexing Service, File Indexing Service, and Index Cleanup Service obtain credentials and certificates from HashiCorp Vault. Access to Trino, OpenSearch, S3, and Model Inference API is provided to separate service accounts with minimum required permissions.

Components send structured logs to Logging and Monitoring Service through OpenSearch Bulk API/HTTPS. Prometheus collects component metrics and status over HTTPS. At a minimum, the following are monitored: `job` duration and status, number of sources read, number of documents created, updated, and deleted, duration of LLM/VLM and embedding calls, file parsing errors, chunk size, Bulk API throughput, and index freshness.

## Official Documentation

- [OpenSearch Search](https://docs.opensearch.org/latest/search-plugins/)
- [OpenSearch Vector Search](https://docs.opensearch.org/latest/vector-search/)
- [LightRAG](https://github.com/HKUDS/LightRAG)
- [RAG-Anything](https://github.com/HKUDS/RAG-Anything)
- [MinerU](https://github.com/opendatalab/MinerU)
- [LibreOffice command-line parameters](https://help.libreoffice.org/latest/en-US/text/shared/guide/start_parameters.html)
- [Dagster on Kubernetes](https://docs.dagster.io/deployment/oss/deployment-options/kubernetes)
- [dlt documentation](https://dlthub.com/docs/intro)
- [Trino Iceberg connector](https://trino.io/docs/current/connector/iceberg.html)
- [MinIO](https://github.com/minio/minio)
- [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/secrets)

## Diagram Objects

| #  | Code    | Name                                | Type            | Description                                                                                                                                                                                                                                           | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | ------- | ----------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 1       | Secrets Management System           | External System | Manages secrets, certificates, and credentials.                                                                                                                                                                                                       | HashiCorp Vault                                                                                                                                                                                                                                                                                                                                     |
| 2  | 2       | Logging and Monitoring Service      | External system | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                                                                                        | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 3  | 3       | Enterprise Data, ML and AI Platform | Software System | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities.                                                                 | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 4  | 3.1     | Artificial Intelligence Layer       | Container       | Provides secure production runtime for adaptive enterprise agents, AI workflows, ML/DL/LLM services, controlled MCP access, isolated execution contexts, protected session credentials, dual-context RBAC, pre-validation and post-validation chains. | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models                                                                                                                                                                                                                                                                                    |
| 5  | 3.2     | Data Marts Layer                    | Container       | Формирует и предоставляет готовые продукты данных для аналитики, приложений, поиска, систем RAG, графовых моделей, доступа к файлам и использования AI-агентами.                                                                                      | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger                                                                                                                                                                                       |
| 6  | 3.2.1   | Analytical Data Marts               | Component       | Хранит бизнес-данные.                                                                                                                                                                                                                                 | Apache Iceberg, S3/MinIO, Hive Metastore, Trino                                                                                                                                                                                                                                                                                                     |
| 7  | 3.2.2   | Secure File Store                   | Component       | Stores original and anonymized files, metadata and processing tags.                                                                                                                                                                                   | MinIO/S3 API, bucket encryption, Vault API/HTTPS                                                                                                                                                                                                                                                                                                    |
| 8  | 3.2.3   | Search & RAG Builder                | Container       | Builds online documents, search indexes and multimodal RAG knowledge structures, deletes indexed data upon consent withdrawal.                                                                                                                        | Dagster Runtime / K8s Jobs, S3 / Trino / OpenSearch connectors, RAG-Anything, MinerU, LightRAG, LibreOffice                                                                                                                                                                                                                                         |
| 9  | 3.2.3.1 | Profile Indexing Service            | Component       | Builds and updates profile documents, semantic chunks, embeddings, entities, relations and graph-based RAG structures from business data, profiles and metrics.                                                                                       | Dagster Runtime / K8s Jobs, dlt, Trino / OpenSearch connectors, LightRAG                                                                                                                                                                                                                                                                            |
| 10 | 3.2.3.2 | File Indexing Service               | Component       | Reads file metadata and tags, processes files, builds multimodal chunks, embeddings, entities, relations and RAG structures from file content, marks files as indexed.                                                                                | Dagster Runtime / K8s Jobs, S3 / OpenSearch connectors, LibreOffice, MinerU, RAG-Anything, LightRAG                                                                                                                                                                                                                                                 |
| 11 | 3.2.3.3 | Index Cleanup Service               | Component       | Deletes indexed documents, chunks, embeddings, entities, relations and metadata affected by consent withdrawal.                                                                                                                                       | Dagster Runtime / K8s Jobs, S3 / OpenSearch connectors, LightRAG                                                                                                                                                                                                                                                                                    |
| 12 | 3.2.4   | Search & RAG Store                  | Component       | Stores online profiles, search documents, RAG indexes, chunks, embeddings, metadata, graph relations, and geo indexes.                                                                                                                                | OpenSearch, full-text search, k-NN/vector search, graph/RAG metadata, geo indexes, OpenSearch API                                                                                                                                                                                                                                                   |
| 13 | 3.3     | Orchestration Layer                 | Container       | Manages triggering, scheduling, monitoring, execution of data pipelines, dbt models, dlt pipelines, assets, jobs, sensors and orchestration code synchronization.                                                                                     | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python                                                                                                                                                                                                                                                                                                |

## Diagram Relationships

| #  | Relation codes | Source code | Source object                       | Target code | Target object                  | Description                                                                                                         | Technology                                             |
| -- | -------------- | ----------- | ----------------------------------- | ----------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| 1  | 1              | 3           | Enterprise Data, ML and AI Platform | 2           | Logging and Monitoring Service | Sending logs, metrics and component status                                                                          | OpenSearch Bulk API / HTTPS, Prometheus scrape / HTTPS |
| 2  | 2              | 3.2.3.1     | Profile Indexing Service            | 3.2.1       | Analytical Data Marts          | Receiving business data, profiles, and metrics                                                                      | Trino Client REST API / HTTPS,  Thrift, S3 API / HTTPS |
| 3  | 3              | 3.2.3.1     | Profile Indexing Service            | 1           | Secrets Management System      | Retrieves service credentials, certificates, Trino, OpenSearch and model inference access secrets                   | Vault API / HTTPS, Mtls                                |
| 4  | 4              | 3.2.3.1     | Profile Indexing Service            | 3.1         | Artificial Intelligence Layer  | Sends LLM and embedding requests, receives generated text, extracted entities, relations and vector embeddings      | Model Inference API / HTTPS                            |
| 5  | 5              | 3.2.3.1     | Profile Indexing Service            | 3.2.4       | Search & RAG Store             | Writes profile documents, semantic chunks, embeddings, entities, relations, metadata and geo indexes                | OpenSearch REST API / HTTPS                            |
| 6  | 6              | 3.2.3.2     | File Indexing Service               | 3.2.2       | Secure File Store              | Retrieves objects for indexing, updates tags                                                                        | S3 API / HTTPS, mTLS                                   |
| 7  | 7              | 3.2.3.2     | File Indexing Service               | 1           | Secrets Management System      | Retrieves service credentials, certificates, S3, OpenSearch and model inference access secrets                      | Vault API / HTTPS, Mtls                                |
| 8  | 8              | 3.2.3.2     | File Indexing Service               | 3.1         | Artificial Intelligence Layer  | Sends LLM, VLM and embedding requests, receives generated text, extracted entities, relations and vector embeddings | Model Inference API / HTTPS                            |
| 9  | 9              | 3.2.3.2     | File Indexing Service               | 3.2.4       | Search & RAG Store             | Writes file documents, search/RAG indexes, multimodal chunks, embeddings, entities, relations and metadata          | OpenSearch REST API / HTTPS                            |
| 10 | 10             | 3.2.3.3     | Index Cleanup Service               | 3.2.2       | Secure File Store              | Retrieves objects for index deleting and updates tags                                                               | S3 API / HTTPS, mTLS                                   |
| 11 | 11             | 3.2.3.3     | Index Cleanup Service               | 1           | Secrets Management System      | Retrieves service credentials, certificates, S3 and OpenSearch access secrets                                       | Vault API / HTTPS, Mtls                                |
| 12 | 12             | 3.2.3.3     | Index Cleanup Service               | 3.2.4       | Search & RAG Store             | Deletion of data related to the revocation of permission to process documents containing personal and medical data  | OpenSearch REST API / HTTPS                            |
| 13 | 13             | 3.3         | Orchestration Layer                 | 3.2.3.1     | Profile Indexing Service       | Triggers profile indexing and RAG building job and retrieves job execution status                                   | Kubernetes API / HTTPS                                 |
| 14 | 14             | 3.3         | Orchestration Layer                 | 3.2.3.2     | File Indexing Service          | Triggers file indexing and RAG building job and retrieves job execution status                                      | Kubernetes API / HTTPS                                 |
| 15 | 15             | 3.3         | Orchestration Layer                 | 3.2.3.3     | Index Cleanup Service          | Triggers index cleanup job and retrieves job execution status                                                       | Kubernetes API / HTTPS                                 |

---

<p align="center"><a href="C3-File-Anonymization-Service">← Back</a> &nbsp;|&nbsp; <a href="C3-Artificial-Intelligence-Layer">Next →</a></p>
