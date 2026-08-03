<p align="right"><a href="C3-Слой-оркестрации">РУС</a></p>

The Orchestration Layer manages production execution of data ingestion, enrichment, transformation processes. It accepts approved code from GitLab, loads it into a Dagster Code Location, orders runs by dependencies, schedules, events, launches target services in Kubernetes, records the actual state of every execution.

Orchestration code, dbt models, dlt pipelines, Python components are developed in [C3 Data & AI Lab](C3-Data-&-AI-Lab). The production environment receives a verified Git revision that has passed automated tests, independent code review, mandatory CI/CD stages. The Orchestration Layer loads the new Code Location, activates schedules plus sensors, executes runs plus backfills, collects states, publishes metadata, supports observability plus recovery from failures.

Dagster OSS is the central component of the layer. Git Sync Sidecar synchronizes the assigned repository revision, Orchestration Shared Volume stores its working copy, Orchestrator reads Definitions, assets, jobs, schedules, sensors, dbt models, Python pipeline code from the Code Location. Specialized platform components perform the computations; Dagster combines them into one operational process with controlled inputs, dependencies, states, results.

[![C3 Orchestration Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DAG-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DAG-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DAG-C3.svg)

## Purpose and scope

The Orchestration Layer is the production control plane for data pipelines. It connects code delivery with actual execution. Its responsibilities cover:

- loading approved orchestration code plus configuration;
- registering Dagster Definitions, assets, jobs, schedules, sensors;
- determining input readiness plus the execution order of dependent processes;
- passing the partition, time range, load mode, target environment parameters;
- launching Kubernetes Jobs plus retrieving their state through Kubernetes API / HTTPS;
- re-execution, selective partition recalculation, backfills;
- registering materializations, asset checks, run events, technical lineage;
- publishing orchestration metadata to DataHub;
- sending logs, metrics, statuses to the external monitoring service;
- supporting diagnostics, rollback, controlled recovery.

Domain processing remains in the target services. DB Batch Loader plus API Loader extract data. Raw Vault Loader plus Business Vault Loader build the Data Vault. Data Mart Builder calculates marts. AI Enrichment Processor obtains ML/AI results. Search & RAG Builder creates search plus RAG structures. Graph Loader updates the graph. Dagster controls execution timing, dependencies, parameters, compute resources, process state.

This separation preserves independence between computational logic and its control mechanism. A single Dagster run can coordinate dlt, dbt, AutomateDV, Python services, while every executor retains its own data contract, transformation technology, re-execution rules.

## Production execution architecture

### Dagster as the orchestrator

A Code Location contains a top-level Definitions object that registers available assets, jobs, schedules, sensors, resources, checks. A Git revision identifies delivered code, dependencies, configuration artifacts. Execution state is stored separately: Dagster maintains run history, event logs, schedule ticks, sensor ticks, materializations, backfills, check results.

Dagster builds an execution graph from registered dependencies. For each run, Orchestrator creates an execution record, applies run configuration, resolves the partition set, passes parameters to the target component, receives execution events. A dependent object proceeds to the next stage after the preceding processing result has been confirmed. Independent graph branches can run in parallel within configured resource limits.

Dagster deployment configuration is defined through `dagster.yaml` plus Kubernetes parameters. It specifies run storage, event log storage, the run launcher, run coordinator, compute log collection, concurrency limits, retention periods, daemon settings. The repository contains secret references plus configuration values; credentials are supplied at runtime by Secrets Management System.

The Dagster UI plus GraphQL API are available to Data Engineer through [C3 Access Layer](C3-Access-Layer). The interface is used to inspect Code Locations, jobs, assets, partitions, runs, schedules, sensors, backfills, perform authorized operations, analyze events, confirm a delivery result. Changes to Definitions, dbt models, dlt pipelines, Python code pass through GitLab plus CI/CD.

### Key Dagster and orchestration concepts

| Term | Meaning in the Orchestration Layer architecture |
|---|---|
| Asset | A managed data object or computational result whose state is tracked by Dagster. |
| Asset check | A check of an asset's completeness, freshness, schema, quality or another property. |
| Asset key | A stable identifier of an asset within the orchestration graph. |
| Asset selection | A rule that selects assets plus related graph branches for a run, re-execution or backfill. |
| Backfill | Managed execution of missing partitions or partitions selected for recalculation. |
| Code Location | A collection of Dagster Definitions loaded in a specified Python environment from a delivered Git revision. |
| Compute log | Standard output from a compute process linked to a particular run plus execution step. |
| Concurrency limit | A limit on simultaneously executing runs or operations for a specified key or resource. |
| DAG | A directed acyclic graph of tasks plus dependencies; the basic workflow representation in Apache Airflow. |
| Definitions | The top-level Dagster object that registers assets, jobs, schedules, sensors, resources, checks. |
| Event log | An ordered collection of run, asset, check, orchestrator state events. |
| Job | An executable subset of the graph launched as one Dagster run. |
| Landing partition | A logical slice of a Landing table associated with a date, load range, source or another processing key. |
| Materialization | An event confirming that a particular asset has been created or updated. |
| Partition | A named slice of an asset associated with a date, range, source or another processing key. |
| Re-execution | A new execution of selected steps from a previous run with a preserved relationship between the runs. |
| Resource | A configurable integration that gives an operation or asset access to an external service, API or store. |
| Retry | A repeated attempt to execute a failed operation within a run according to a defined policy. |
| Run | One registered execution instance of a job or selected asset set. |
| Run configuration | Validated parameters, resources, selections, partitions, settings for a particular run. |
| Run coordinator | The mechanism that queues runs plus applies concurrency or priority rules. |
| Run launcher | The mechanism that starts computation in the assigned environment; in this architecture it creates execution in Kubernetes. |
| RunRequest | A schedule or sensor decision to create a run with specified parameters, tags, partition. |
| Schedule | A rule that creates runs at defined times or intervals. |
| Sensor | A function that evaluates external or internal state, creating a RunRequest after its condition is satisfied. |
| Staging model | A dbt model that normalizes input fields plus calculates technical attributes before Data Vault loading. |
| Task | An individual unit of work within an Apache Airflow DAG. |
| Task Instance | The execution of a particular Airflow task within a particular DAG run. |
| Tick | The recorded result of one schedule or sensor evaluation. |
| XCom | The Airflow mechanism for exchanging small serializable values between tasks. |

### Rationale for selecting Dagster

#### Candidate selection

The production platform required an open-source orchestrator with a Python API, Kubernetes deployment, time-based plus event-driven triggering, dependency management, re-execution, backfills, a web interface, programmatic API, observability capabilities. Apache Airflow plus Dagster were selected for the final comparison because both are mature products used for production data orchestration, covering these requirements.

Apache Airflow uses the established DAG plus task workflow model, supported by a broad integration ecosystem. Dagster organizes orchestration around assets, their dependencies, partitions, materializations, checks. This model matches the platform structure, where managed results include a Landing partition, Raw Vault or Business Vault table, data mart model, AI-enrichment result, search index or graph projection.

#### Decision

The final choice is based on architectural alignment rather than an isolated scheduler feature. Dagster aligns with the platform architecture, dbt, dlt, Kubernetes, DataHub. A single graph links computation with the resulting data product, its quality, lineage, operational state, recovery procedure.

| Criterion | Apache Airflow | Dagster | Significance for the platform |
|---|---|---|---|
| Core model | The basic model is built around DAGs plus tasks. Airflow 3 also supports assets plus event-driven DAG triggering after asset updates. | Software-defined assets are the central model; jobs plus ops define execution boundaries. | Landing, Data Vault, mart, search, graph structures are represented as one asset graph. |
| Result representation | A Task Instance records execution of an operation; an asset update event links a task with a logically named asset. | A materialization, check, partition are recorded against a specific asset key, linked to the producing run. | Operational history reflects both process execution plus the state of a specific data product. |
| Local development | `airflow standalone` starts a local instance, while `dag.test()` executes a DAG in one process. Reproducing production configuration requires aligned providers, executor, metadata database, connections, task environment. | `dg dev` launches the local UI plus daemons, loading Definitions plus Code Locations; individual assets or ops can be invoked directly from Python tests. | An engineer verifies Definitions plus dependencies in the Data & AI Lab before delivering the same Code Location structure to production. |
| Unit testing | DAGs plus tasks can be tested; isolation of an integration task depends on its connection, execution context, mocks for external integrations. | An asset or op can be called as a Python function with test inputs plus mocked resources; jobs, partitioned configurations, asset checks can be tested separately. | Domain logic remains separate from integration tests of Trino, Kubernetes, APIs, other external resources. |
| Data quality checks | Checks are implemented as separate tasks, quality integrations or external tools, included in DAG dependencies. | Asset checks are named objects; their results are displayed alongside the materialization. | Completeness, freshness, schema, quality become part of the operational state of a mart or Vault table. |
| Passing results | Airflow XComs pass small serializable values. Large data remains in external storage, while tasks exchange references. | Inputs plus outputs are linked by the asset contract; a domain service or project I/O mechanism stores the result externally, while Dagster registers its materialization. | Tables plus files remain in Iceberg, ClickHouse, OpenSearch, Neo4j, S3; the orchestrator passes identifiers, partitions, states. |
| Selective re-execution | Airflow can clear selected Task Instances, including upstream or downstream instances, then run them again; backfill creates DAG runs for a range. | Asset selection identifies required objects plus graph branches; backfill targets a partition set, executing it in one or more runs. | Recovery is expressed through specific tables, models, partitions, respecting service idempotency boundaries. |
| dbt Core | dbt Core is invoked inside a task or Kubernetes Job; mapping dbt models to assets requires project code or another integration. | The official `dagster-dbt` library reads `manifest.json`, represents individual dbt models as assets, emits their events into the common graph. | Raw Vault, Business Vault, marts are added to the orchestration graph without manually duplicating `ref()` dependencies. |
| dlt | A dlt pipeline runs as a Python task or container; the platform team configures representation of its resources as individual assets. | The official `dagster-dlt` library converts dlt source resources into assets, publishing materializations from load results. | DB Batch Loader plus API Loader join the common graph at the loaded resource or table level. |
| Event-driven control | Schedules, asset updates, sensors support time-based plus event-driven scenarios. | Schedules plus sensors produce RunRequests from time rules or changes in observed state. | The products are comparable on this criterion. |
| Kubernetes | Airflow distributes tasks, launching containerized workloads in Kubernetes. | A Dagster run launcher creates runs as Kubernetes Jobs; execution configuration defines the required compute granularity. | Both products support the target environment; Dagster fits the selected “run — Kubernetes Job” model plus Code Location isolation. |
| Observability | The UI presents DAG runs, Task Instances, logs, asset events, execution metadata. | The UI combines the asset graph, partitions, materializations, checks, runs, schedules, sensors. | Data Engineer sees the effect of a failure on a data product plus the state of an individual operation. |
| Metadata and lineage | OpenLineage plus integration packages publish execution metadata plus lineage to external systems. | The asset graph is derived from Definitions; `dagster-datahub` publishes jobs, runs, lineage to DataHub. | DataHub receives consistent asset identifiers plus production update events. |
| Ecosystem | A mature ecosystem of providers covers many external systems. | The ecosystem is smaller, while official libraries integrate dbt plus dlt deeply with the asset model. | Integration depth with dbt Core, dlt, Kubernetes, DataHub carries more weight for this platform than the total number of integrations. |
| Learning curve | The DAG plus task model is familiar to many teams, suitable for imperative descriptions of operation sequences. | The asset model requires familiarity with materializations, partitions, resources, Code Locations. | A unified language for data products, dependencies, quality, recovery offsets the training cost. |

Dagster was selected because of four architectural advantages for this platform:

1. **A unified data product graph.** Tables, models, indexes, graph projections receive stable asset keys, dependencies, update history across the path from Landing to the consumption layer.
2. **Direct integration of dbt plus dlt into the asset model.** Official integrations build assets from the dbt manifest plus dlt resources, reducing project code needed to synchronize independent graphs.
3. **Testable Definitions.** Definitions, assets, ops, resources, partition configurations, checks are validated before delivery; production loads an approved Git revision.
4. **Recovery by asset plus partition.** The operations team selects the damaged product plus required range, after which Dagster resolves the affected branch, registering a controlled run or backfill.

Airflow retains the advantage of a broad provider ecosystem, fitting teams whose primary managed object is a task-based workflow. This platform is organized around data products, making Dagster a closer match for linking orchestration code, actual data state, quality checks, lineage, recovery procedures.

The comparison is based on official documentation: [Airflow architecture](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html), [Airflow assets](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/assets.html), [Airflow XComs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/xcoms.html), [running Airflow locally](https://airflow.apache.org/docs/apache-airflow/stable/start.html), [testing DAGs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/debug.html), [re-running Task Instances](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html), [Dagster assets](https://docs.dagster.io/guides/build/assets), [testing Dagster](https://docs.dagster.io/guides/test/unit-testing-assets-and-ops), [partitions plus backfills](https://docs.dagster.io/guides/build/partitions-and-backfills/backfilling-data), [dbt integration](https://docs.dagster.io/integrations/libraries/dbt), [dlt integration](https://docs.dagster.io/integrations/libraries/dlt/dlt-pythonic).

### Synchronizing and loading a Code Location

GitLab stores orchestration source code plus its change history. After a merge request, mandatory tests, independent approval, GitLab CI/CD marks the Git revision as eligible for the target environment. Git Sync Sidecar retrieves this revision through Git over HTTPS, writing the repository working copy to Orchestration Shared Volume.

Orchestration Shared Volume provides the filesystem backing for the Code Location. Git Sync Sidecar can write the working copy, while Orchestrator mounts the prepared revision for reading. After synchronization, Orchestrator loads Definitions, imports Python modules, checks resource availability, registers assets, jobs, schedules, sensors, performs load checks. A successfully loaded Git revision becomes the active orchestration code version in production.

An import error, incompatible dependency or failed load check blocks activation of the new revision. The delivery process selects the previous approved Git revision, Git Sync Sidecar synchronizes it again, Orchestrator loads the confirmed Code Location. GitLab history links delivery plus rollback with specific commits, test results, the Code Reviewer decision.

### Triggering mechanisms

The Orchestration Layer uses complementary triggering mechanisms:

- a **schedule** creates a run from a time rule, passing configuration for a specified time window or partition;
- a **sensor** checks for input data, completion of an external process or another observed state change, creating a RunRequest when the condition is satisfied;
- an **asset dependency** blocks downstream materialization until required upstream assets are ready;
- a **manual run** through the Dagster UI or GraphQL API supports controlled production execution, post-deployment checks or recovery;
- a **backfill** creates runs for missing partitions or partitions selected for recalculation;
- a **retry** repeats an authorized operation after a transient failure, preserving its association with the original run;
- **re-execution from a selected step** restores the dependent branch without repeating confirmed results when the service contract plus idempotency boundaries permit it.

For each mechanism, the platform records the initiator, run ID, asset key or job name, partition key, parameters, Git revision, start time, state, result. These attributes create a common operational context for Dagster, Kubernetes, the target service, DataHub, platform monitoring.

## Technology application

### Dagster and dlt

Dagster plus dlt are used by DB Batch Loader plus API Loader. dlt performs extraction, schema normalization, type coercion, load state management, writes the dataset to the target store. Dagster determines when to run, passes snapshot or incremental mode, extraction boundaries, source reference, target table, launches a Kubernetes Job, monitors its state, links the result with downstream assets.

dlt stores technical progress for a particular source: cursor, watermark, load package, schema evolution details. Dagster stores production process state: which run used a specified Git revision, which partition was processed, which Kubernetes Job executed, which assets were confirmed, which dependencies became eligible for the next run.

### Dagster and dbt

Dagster, dbt Core, dbt-trino are used by Raw Vault Loader, Business Vault Loader, Data Mart Builder. dbt compiles SQL models, resolves `source()` plus `ref()` dependencies, executes transformations in Trino, runs data tests, produces execution artifacts. Dagster uses the dbt project structure plus execution results to add models to the common asset graph, select the required subset, determine readiness for the next stage.

The responsibility boundary follows the run contract: Dagster passes model selection, variables, partition, run context; dbt executes SQL transformations plus tests; dbt-trino sends compiled SQL to Trino; Dagster receives events plus final status. A failed dbt model or data test stops the dependent branch, while successful independent models retain their execution results.

### Dagster, dbt and AutomateDV

Raw Vault Loader plus Business Vault Loader use AutomateDV as a package of dbt macros for standardized Data Vault 2.0 loading. Configuration metadata defines business keys, hash keys, `HASHDIFF`, descriptive attributes, sources, temporal fields, target structure type. AutomateDV generates SQL, dbt compiles it plus executes it through dbt-trino, Dagster controls sequencing plus parallelism across model groups.

For Raw Vault, Orchestrator waits for a confirmed Landing partition, then runs staging models, Hubs, Links, Satellites, Reference Tables according to dependencies. For Business Vault, it waits for required Raw Vault assets, then runs As of Date tables, PIT tables, Bridges, derived Links, calculated Satellites, status Satellites, ClickHouse Export Tables. Versions of dbt, dbt-trino, AutomateDV, the project compatibility layer are fixed in one delivered Git revision. Object structures plus loading rules are described in [C3 Data Core Layer](C3-Data-Core-Layer).

### Orchestrating specialized services

AI Enrichment Processor, Search & RAG Builder, Graph Loader execute as specialized Python services in Kubernetes Jobs. For each service, the Code Location registers a job or asset definition with input dependencies, typed run configuration, resource profile, timeout, retry policy, result interpretation rules.

Orchestrator calls Kubernetes API / HTTPS, creates a Job from an approved OCI image, passes the run ID, processing scope, partition or time range, then monitors the Job plus Pod state. The service publishes logs, metrics, control results. Dagster records the final materialization or failure event. The service domain contract provides idempotency: re-execution uses the same processing key, performs an upsert or writes a new technically identifiable result version.

## Automated pipelines

The pipelines describe the technical movement of code, commands, data, statuses between components of the production environment.

### 1. Delivering pipelines and capabilities to Dagster

The delivery pipeline transfers an approved orchestration repository revision from GitLab into the production Code Location. It supports planned releases, patches, hotfixes, rollbacks; GitLab CI/CD branching, approval, execution rules distinguish these delivery types.

**Flow:**

```text
GitLab → Git Sync Sidecar → Orchestration Shared Volume → Orchestrator
```

1. GitLab CI/CD completes mandatory checks for the approved Git revision, publishing delivery parameters for the target environment.
2. Git Sync Sidecar retrieves the assigned Git revision from GitLab through Git over HTTPS.
3. Git Sync Sidecar writes the orchestration repository working copy to Orchestration Shared Volume.
4. Orchestration Shared Volume supplies Orchestrator with Definitions, assets, jobs, schedules, sensors, dbt models, Python pipeline code as a Code Location.
5. Orchestrator loads the `Definitions` object, validates imports, resources, configuration schemas, object relationships.
6. Orchestrator performs smoke tests, records the actual Git revision, publishes the Code Location status.
7. Orchestrator activates approved schedules plus sensors according to operational configuration.

The Git revision identifies delivered code. The run ID plus event log associate every production execution with that revision.

### 2. Orchestrating DB Batch Loader

DB Batch Loader is a batch ingestion service for tabular data from DB-DSS. It extracts a full snapshot or incremental changes, normalizes them with Python plus dlt, writes the result to Landing Tables on Apache Iceberg. The service provides reproducible landing of database data before Data Vault transformations begin.

Orchestration selects the table, time window, load mode, launches DB Batch Loader in Kubernetes, monitors dlt state, confirms readiness of the corresponding Landing partition for downstream processing.

**Flow:**

```text
Orchestrator → DB Batch Loader → Landing Tables → Orchestrator
```

1. A schedule, source-readiness sensor or authorized manual action creates a Dagster run for the specified table plus time window.
2. Orchestrator passes DB Batch Loader a source reference, target Landing table contract, snapshot or incremental mode, watermark, partition, run ID.
3. Orchestrator creates a Kubernetes Job using the approved DB Batch Loader image plus assigned Service Account.
4. DB Batch Loader starts the Python/dlt pipeline, reads a snapshot or increment from DB-DSS, normalizes the schema, writes data to Landing Tables.
5. DB Batch Loader saves dlt state, the load manifest, control metrics, write status.
6. Orchestrator receives the Kubernetes Job state plus load result, then records materialization of the corresponding Landing partition.
7. A downstream sensor receives confirmation that the Landing partition is ready, enabling Raw Vault Loader execution.

The composition plus technical fields of Landing Tables are described in [C3 Data Landing Layer](C3-Data-Landing-Layer). Source plus loader architecture is described in [C3 Data Ingestion Layer](C3-Data-Ingestion-Layer).

### 3. Orchestrating API Loader

API Loader is a batch ingestion service for data obtained from external DSS APIs. It handles pagination, cursors, time boundaries, normalizes records with Python plus dlt, stores them in Landing Tables. The service provides controlled landing for datasets exposed through programmatic interfaces rather than direct database connections.

Orchestration specifies the period plus target table, passes read parameters, launches API Loader in Kubernetes, monitors cursor progression, confirms materialization of the Landing partition.

**Flow:**

```text
Orchestrator → API Loader → Landing Tables → Orchestrator
```

1. A schedule or authorized manual action creates a Dagster run for the API dataset, period, target Landing table.
2. Orchestrator passes API Loader an API endpoint reference, pagination parameters, cursor or time boundary, schema contract, retry limit, run ID.
3. Orchestrator creates a Kubernetes Job using the approved API Loader image plus an authorized credential reference.
4. API Loader runs the Python/dlt pipeline, obtains batch data from API-DSS, handles pagination, normalizes records.
5. API Loader writes data to Landing Tables, stores the cursor, dlt state, manifest, control metrics.
6. Orchestrator receives execution status, records materialization of the target partition, passes readiness confirmation to the sensor.

A repeated run uses the saved read boundary plus idempotency key, so a transient network failure results in controlled continuation or repetition of the affected batch.

### 4. Orchestrating Raw Vault Loader

Raw Vault Loader builds Raw Vault from Landing Tables. It uses dbt Core, dbt-trino, AutomateDV, generates Data Vault 2.0 technical attributes, loads historically accurate Hubs, Links, Satellites, Reference Tables into Apache Iceberg. Its purpose is to preserve source business keys, relationships, descriptive data, history without applying mutable business rules.

Orchestration waits for a confirmed Landing partition, resolves the dependent model set, launches Raw Vault Loader in Kubernetes, enables downstream loading only after successful checks plus Raw Vault materializations.

**Flow:**

```text
Landing Tables → Orchestrator → Raw Vault Loader → Raw Vault → Orchestrator
```

1. A sensor confirms successful commit of the required Landing partition, creating a RunRequest for Raw Vault Loader.
2. Orchestrator resolves the staging model plus Data Vault asset set, passing the partition, `LOAD_DATETIME` range, dbt selection, Git revision, Dagster run ID.
3. Orchestrator creates a Kubernetes Job with versions of dbt Core, dbt-trino, AutomateDV, the project compatibility layer fixed in the delivered artifact.
4. Raw Vault Loader runs staging models that normalize fields, generate business keys, hash keys, `HASHDIFF`, `LOAD_DATETIME`, `EFFECTIVE_FROM`, `RECORD_SOURCE`.
5. AutomateDV generates SQL for Hubs, Links, Transactional Links, Satellites, Effectivity Satellites, Multi-Active Satellites, Extended Tracking Satellites, Reference Tables.
6. dbt compiles dependencies, sends SQL through dbt-trino to Trino; Trino writes the result to Raw Vault Iceberg Tables.
7. dbt executes tests for keys, referential integrity, duplicates, expected record composition.
8. Orchestrator receives dbt events plus Kubernetes Job state, records materializations of successful Raw Vault assets, blocks dependent assets after a failed check.
9. The Business Vault Loader sensor receives readiness confirmation for the consistent Raw Vault asset set.

### 5. Orchestrating Business Vault Loader

Business Vault Loader builds Business Vault from Raw Vault. It applies versioned business rules, calculates As of Date structures, PIT tables, Bridges, derived Links, calculated Satellites, status Satellites, creates ClickHouse Export Tables. The service turns the historically accurate core into consistent derived structures prepared for data marts plus hot views.

Orchestration checks readiness of the required Raw Vault objects, passes the business-rule version plus reporting period, launches Business Vault Loader, publishes result readiness only after temporal consistency plus derived-object completeness have been verified.

**Flow:**

```text
Raw Vault → Orchestrator → Business Vault Loader → Business Vault plus ClickHouse Export Tables → Orchestrator
```

1. A sensor checks readiness of the required Hubs, Links, Satellites, Reference Tables for the specified partition or reporting period.
2. Orchestrator creates a run, resolves dbt selection, passes the business-rule version, As of Date range, partition, run ID.
3. Orchestrator launches Business Vault Loader as a Kubernetes Job.
4. Business Vault Loader executes dbt models, applies versioned rules, calculates As of Date structures, PIT tables, Bridges, derived Links, calculated Satellites, status Satellites.
5. Business Vault Loader builds ClickHouse Export Tables for subsequent batch loading of hot views.
6. dbt-trino passes SQL to Trino, which commits Business Vault plus export results to Apache Iceberg over MinIO/S3.
7. dbt runs tests for temporal consistency, keys, expected cardinality, completeness of derived objects.
8. Orchestrator records materializations, linking them with upstream Raw Vault assets, the rule version, Iceberg snapshots.
9. Sensors for dependent marts receive readiness confirmation for approved Business Vault assets.

### 6. Orchestrating Data Mart Builder

Data Mart Builder builds analytical data marts. It executes sequential dbt transformations over Raw Vault, Business Vault, previously calculated consistent marts, creating fact tables, dimensions, star schemas, snowflake schemas, Profile 360, aggregates. The service produces business-ready datasets consumed by analytical tools, applications, AI components.

Orchestration selects required models plus partitions, resolves dbt graph dependencies, launches Data Mart Builder in Kubernetes, opens the mart to consumers after successful data tests.

**Flow:**

```text
Raw Vault / Business Vault / Analytical Data Marts → Orchestrator → Data Mart Builder → Analytical Data Marts → Orchestrator
```

1. A schedule, Business Vault readiness sensor or authorized backfill creates a run for the mart plus partition set.
2. Orchestrator resolves dbt graph dependencies, selects models, passes the business date, partition, variables, resource profile, run ID.
3. Orchestrator launches Data Mart Builder as a Kubernetes Job.
4. Data Mart Builder performs sequential dbt transformations through dbt-trino, reading Raw Vault, Business Vault, previously built consistent marts.
5. Data Mart Builder calculates fact tables, dimensions, star schemas, snowflake schemas, Profile 360, aggregates, intermediate business products.
6. dbt runs data tests for keys, relationships, required fields, uniqueness, consistent business metrics.
7. Trino writes approved results to Analytical Data Marts on Apache Iceberg.
8. Orchestrator receives model plus test statuses, records materializations at mart plus partition level, enables downstream processes after a confirmed result.

Storage models plus result purposes are described in [C3 Data Marts Layer](C3-Data-Marts-Layer).

### 7. Orchestrating AI Enrichment Processor

AI Enrichment Processor enriches Analytical Data Marts with ML/AI model results. It reads prepared entities, requests predictions, classifications, embeddings or other computational results, writes them as consistent mart attributes. The service adds computed features used by analytics, applications, downstream AI processes.

Orchestration links input-mart readiness with the required model version, launches the enrichment batch, coordinates calls to Computational Services Runtime, confirms the partition only after matching responses to source entities.

**Flow:**

```text
Analytical Data Marts → Orchestrator → AI Enrichment Processor ↔ Computational Services Runtime → Analytical Data Marts → Orchestrator
```

1. A schedule or input-mart readiness sensor creates an enrichment run for the specified model, feature version, entity range.
2. Orchestrator passes AI Enrichment Processor the model identifier, input selection, partition, result-writing rules, run ID.
3. Orchestrator launches AI Enrichment Processor as a Kubernetes Job.
4. AI Enrichment Processor reads prepared records through Trino, forming computation requests.
5. AI Enrichment Processor sends requests to [C3 Computational Services Runtime](C3-Computational-Services-Runtime) through the assigned REST or Kafka mechanism, receiving predictions, classifications, embeddings or other results.
6. AI Enrichment Processor validates the relationship between each response, source entity, model identifier, feature version, then writes results to target Iceberg tables.
7. When required, dbt models incorporate calculated attributes into the consistent mart, executing control tests.
8. Orchestrator receives execution status, records materialization of the enriched partition, exposes it to downstream consumers.

### 8. Orchestrating Search & RAG Builder

Search & RAG Builder creates search documents, indexes, multimodal RAG structures from analytical marts plus protected files. It extracts content, forms chunks, entities, relationships, obtains embeddings, updates OpenSearch, removes indexed data after consent withdrawal. The service prepares a governed search plus context layer for Profile 360, RAG, application search.

Orchestration selects build, update, reindex or cleanup mode, resolves the source-object scope, launches Search & RAG Builder, activates the new result only after validation queries succeed.

**Flow:**

```text
Analytical Data Marts / Secure File Store → Orchestrator → Search & RAG Builder → Search & RAG Store → Orchestrator
```

1. A schedule, data-readiness sensor or managed deletion task creates a run in build, update, reindex or cleanup mode.
2. Orchestrator passes Search & RAG Builder the object scope, index version, source partitions, embedding-model reference, consent context, run ID.
3. Orchestrator launches Search & RAG Builder as a Kubernetes Job.
4. Search & RAG Builder reads authorized profiles plus tabular data through Trino, files plus object metadata through S3 API.
5. Search & RAG Builder extracts text plus structure, applies OCR when required, forms chunks, entities, relationships, embedding requests.
6. Search & RAG Builder builds or updates search documents, multimodal RAG structures, vector indexes, graph-related metadata in OpenSearch.
7. In cleanup mode, Search & RAG Builder removes documents, chunks, embeddings, entities, relationships, metadata associated with withdrawn consent.
8. Search & RAG Builder runs validation queries against the created index version, returning completeness, error, volume metrics.
9. Orchestrator records the run result plus readiness of the new search/RAG asset version, retaining the previous confirmed version as active if validation fails.

The architecture for file-based RAG, tabular RAG, search profiles, data removal is described in [C3 Search & RAG Builder](C3-Search-&-RAG-Builder).

### 9. Orchestrating Graph Loader

Graph Loader builds graph marts. It extracts relational data from Analytical Data Marts, maps it to the graph schema, performs batch or incremental upserts of nodes plus relationships into Graph Store. The service creates projections for Profile 360 relationship analysis plus other graph use cases.

Orchestration resolves source datasets, mapping version, partition, launches Graph Loader, monitors the incremental-processing checkpoint, confirms graph readiness after validation queries complete.

**Flow:**

```text
Analytical Data Marts → Orchestrator → Graph Loader → Graph Store → Orchestrator
```

1. A schedule, analytical-mart readiness sensor or backfill creates a run for the specified graph schema plus partition.
2. Orchestrator passes Graph Loader the source selection, mapping version, batch or incremental mode, checkpoint, run ID.
3. Orchestrator launches Graph Loader as a Kubernetes Job.
4. Graph Loader reads relational data through Trino, maps records to the graph schema, creates nodes, relationships, labels, properties.
5. Graph Loader performs batch or incremental upserts into Graph Store through Neo4j Bolt / TLS.
6. Graph Loader saves the checkpoint, control counts for nodes plus relationships, rejected records, execution status.
7. Orchestrator receives the Kubernetes Job state, records materialization of the graph partition, links it with source marts plus mapping version.
8. Graph Loader executes an approved set of graph validation queries, returning readiness confirmation to Orchestrator for Profile 360 relationship analysis plus other graph scenarios.

## Use cases

The use cases describe complete Data Engineer goals for development, configuration, production operation of orchestration.

### UC-01. Developing and testing orchestration

**Goal:** prepare a verified change to Dagster Definitions, dependencies, schedules, sensors or run configuration for subsequent delivery to the production Orchestrator.

**Primary actor:** Data Engineer.

**Participants:** GitLab, Data Engineering AI Agent, central MCP Server, Data & AI Lab MCP Server, DE Runtime, project sandboxes or Development Topics, Code Reviewer.

**Trigger:** Data Engineer receives a task to create a new production pipeline, change its stage order, add a schedule or sensor, modify partitioning, retry policy or resource profile.

**Preconditions:** requirements plus acceptance criteria are approved; GitLab contains the orchestration repository; project sandboxes or Development Topics contain test data; DE Runtime provides an isolated Dagster, dbt, dlt, Python environment.

**Main success scenario:**

1. Data Engineer: defines input plus output assets, dependencies, triggering method, partitions, re-execution parameters, resource constraints, completion criteria.
2. GitLab: creates a working branch, linking it to the orchestration change task.
3. Data Engineer: implements Definitions, jobs, schedules, sensors, resources, run configuration, tests using an IDE or Cursor.
4. GitLab: stores a commit containing implementation, configuration, tests, change description.
5. DE Runtime: loads a test Code Location from the selected commit, returning import-check results to Data Engineer.
6. Data Engineer: executes normal processing, missing-input, re-execution, partial-failure, backfill scenarios in DE Runtime.
7. Project sandboxes or Development Topics: return assigned test data plus events to DE Runtime.
8. DE Runtime: executes Dagster, dbt, dlt, Python components against project data, returning run events, logs, materializations, test results, control aggregates.
9. Data Engineer: analyzes results, corrects the code, prepares a revision satisfying the acceptance criteria.
10. GitLab: stores the corrected Git revision plus automated CI check results.
11. Data Engineer: creates a merge request, sending the change to Code Reviewer for independent code review.
12. GitLab: provides Code Reviewer with the diff, test results, execution evidence, operational parameters.
13. Code Reviewer: reviews dependencies, schedules, sensors, partitioning, idempotency, resource limits, rollback procedure, then approves the change or returns comments.
14. Data Engineer: resolves the comments or marks the approved Git revision as ready for delivery.

**Alternative scenarios:**

1. Data Engineer: delegates preparation of part of the orchestration code to Data Engineering AI Agent.
2. Data Engineering AI Agent: requests authorized engineering capabilities through the central MCP Server.
3. Central MCP Server: validates the user-agent context, routes the request to Data & AI Lab MCP Server.
4. Data & AI Lab MCP Server: returns authorized GitLab, DE Runtime, project-store operations to Data Engineering AI Agent.
5. Data Engineering AI Agent: prepares a candidate revision, returning code plus test evidence to Data Engineer.
6. Data Engineer: reviews the candidate revision, accepting selected changes into the working branch.
7. DE Runtime: returns a Code Location load error, failed test or control-aggregate mismatch.
8. Data Engineer: corrects the cause, repeating validation against the same input data version.
9. Code Reviewer: returns comments when the rollback procedure is incomplete or idempotency is unverified.
10. Data Engineer: updates the implementation, submitting a new revision for another review.

**Postconditions:** GitLab stores an approved Git revision with Dagster code, dbt/dlt/Python dependencies, tests, execution evidence, the Code Reviewer decision; the production environment remains unchanged; the revision is ready for the delivery pipeline.

The complete engineering process plus use of the specialized Data Engineering AI Agent are described in [C3 Data & AI Lab](C3-Data-&-AI-Lab).

### UC-02. Configuring Dagster

**Goal:** load approved Dagster configuration into production, verify the Code Location, activate authorized triggering mechanisms.

**Primary actor:** Data Engineer.

**Participants:** GitLab CI/CD, Git Sync Sidecar, Orchestration Shared Volume, Orchestrator, L4–L7 Proxy / Gateway.

**Trigger:** GitLab contains an approved orchestration Git revision, or Data Engineer receives a task to apply new Dagster instance configuration, a schedule, sensor, resource profile or concurrency policy.

**Preconditions:** the merge request has independent approval; CI checks have completed successfully; deployment configuration contains references to authorized secrets; Git Sync Sidecar has read-only access to the assigned repository plus write access to Orchestration Shared Volume.

**Main success scenario:**

1. Data Engineer: selects the approved Git revision, target environment, schedules plus sensors to activate.
2. GitLab CI/CD: validates the protected branch or protected tag, Code Reviewer decision, required jobs, compliance with deployment policy.
3. Git Sync Sidecar: synchronizes the assigned Git revision from GitLab into the repository working copy.
4. Orchestration Shared Volume: supplies synchronized Definitions, assets, jobs, schedules, sensors, dbt models, Python code to Orchestrator as a Code Location.
5. Orchestrator: loads the `Definitions` object, applies Dagster instance configuration, validates imports, resources, configuration schemas, availability of registered objects.
6. Data Engineer: requests Code Location status, the Definitions inventory, smoke-test results through the Dagster UI.
7. L4–L7 Proxy / Gateway: validates the JWT, applies the authorized route, forwards the request to Orchestrator.
8. Orchestrator: returns the actual Git revision, load status, registered assets plus jobs, schedule plus sensor state to Data Engineer.
9. Data Engineer: activates authorized schedules plus sensors, starts a smoke-test run, confirms operational readiness of the revision.
10. Orchestrator: executes the smoke-test run, stores run events, returns final status plus observability links to Data Engineer.

**Alternative scenarios:**

1. Orchestrator: returns an import error, incompatible configuration or unavailable resource while loading the Code Location.
2. Data Engineer: blocks schedule plus sensor activation, selects the previous approved Git revision.
3. GitLab CI/CD: starts delivery of the selected rollback revision.
4. Git Sync Sidecar: synchronizes the confirmed revision to Orchestration Shared Volume.
5. Orchestration Shared Volume: supplies the restored Code Location working copy to Orchestrator.
6. Orchestrator: loads the confirmed Definitions, returns smoke-test results to Data Engineer.
7. Data Engineer: completes the rollback after validating schedules, sensors, the smoke-test run.

**Postconditions:** Orchestrator uses the confirmed Code Location plus Dagster instance configuration; active schedules plus sensors match the operational decision; GitLab CI/CD links the delivery with its Git revision, CI/CD run, smoke-test result, Data Engineer decision.

### UC-03. Configuring orchestration metadata publishing to DataHub

**Goal:** connect Dagster jobs, assets, dbt assets, runs, schedules, sensors, execution lineage with the corporate DataHub catalog.

**Primary actor:** Data Engineer.

**Participants:** GitLab, Code Reviewer, DE Runtime, GitLab CI/CD, Git Sync Sidecar, Orchestration Shared Volume, Orchestrator, Secrets Management System, DataHub Services, Logging and Monitoring Service.

**Trigger:** Data Engineer receives a task to connect a new Code Location to DataHub, change object mapping, add ownership plus tags or restore operational metadata publishing.

**Preconditions:** DataHub Services exposes an authorized GMS endpoint; Secrets Management System stores credentials permitted to publish metadata; Dagster Definitions have stable names plus approved dataset relationships; Data Engineer has a test set of jobs plus assets.

**Main success scenario:**

1. Data Engineer: defines the publication scope, platform plus environment identifiers, mapping of jobs plus assets, ownership, domains, tags, dbt metadata, lineage rules.
2. GitLab: stores `dagster-datahub` configuration, metadata mapping, tests, a secret reference in the working branch.
3. Data Engineer: executes contract tests for the metadata payload in DE Runtime, validating Dagster asset keys against DataHub entities.
4. Code Reviewer: reviews the mapping, absence of sensitive values, credential scope, test evidence, then approves the change or returns comments.
5. Data Engineer: starts delivery of the approved revision after receiving approval.
6. GitLab CI/CD: executes mandatory checks, authorizing synchronization of the revision into production.
7. Git Sync Sidecar: writes the approved Git revision to Orchestration Shared Volume.
8. Orchestration Shared Volume: supplies Orchestrator with the Code Location containing DataHub integration configuration.
9. Secrets Management System: issues authorized DataHub credentials to Orchestrator for the specified lifetime.
10. Orchestrator: loads the integration, executes a smoke-test run with a test asset event.
11. DataHub Services: accepts job, asset, dbt asset, run, schedule, sensor execution status, orchestration lineage metadata through DataHub GMS API / HTTPS.
12. Orchestrator: receives publication status, linking it to the Dagster run ID plus Git revision.
13. Data Engineer: verifies entity registration, ownership, tags, lineage in DataHub, then accepts the configuration.

**Alternative scenarios:**

1. DE Runtime: returns a mismatch between a Dagster asset key plus DataHub dataset identifier to Data Engineer.
2. Data Engineer: corrects the mapping, repeats contract tests.
3. Secrets Management System: rejects the credential request when the Service Account or scope does not match.
4. Orchestrator: records the authorization error, returns diagnostic status to Data Engineer without activating the integration.
5. DataHub Services: rejects the metadata payload when its schema is invalid or an identifier is not allowed.
6. Orchestrator: records the publication failure as a separate integration event, sends it to Logging and Monitoring Service.
7. Logging and Monitoring Service: indexes the publication error, creates an alert containing the Dagster run ID plus DataHub endpoint identifier.
8. Data Engineer: corrects configuration in a new Git revision, repeats delivery.

**Postconditions:** DataHub contains jobs, assets, dbt assets, schedules, sensors, runs, execution lineage for the accepted Code Location; Orchestrator links each publication with its run ID plus Git revision; credentials remain in Secrets Management System.

Catalog architecture, metadata events, search, lineage are described in [C3 Metadata Layer](C3-Metadata-Layer).

### UC-04. Monitoring orchestration and handling an incident

**Goal:** detect a production pipeline deviation, identify its cause, perform controlled recovery, record the operational decision.

**Primary actor:** Data Engineer.

**Participants:** Orchestrator, Kubernetes, target Loader or Builder, Logging and Monitoring Service, GitLab, DataHub Services.

**Trigger:** a Dagster run ends in failure, a schedule or sensor misses an expected run, an asset check detects a deviation, a Kubernetes Job exceeds resource limits or platform monitoring creates an alert.

**Preconditions:** Orchestrator stores run history plus event logs; components send structured logs plus metrics; the Dagster run ID, Kubernetes Job, Git revision, asset key, partition, dbt/dlt invocation identifiers are available for correlation; Data Engineer can view them plus perform authorized recovery operations.

**Main success scenario:**

1. Orchestrator: records the failure event, run state, failed asset or job, partition, error details, Kubernetes execution reference.
2. Kubernetes: returns the Job plus Pod state, exit code, restart count, allocated-resource metrics to Orchestrator.
3. Logging and Monitoring Service: accepts logs through OpenSearch Bulk API / HTTPS, collects metrics through Prometheus scrape / HTTPS, creates an alert containing the Dagster run ID.
4. Data Engineer: opens the Dagster UI plus platform dashboards, selecting the failed run plus time interval.
5. Orchestrator: returns the run graph, event timeline, input parameters, upstream materializations, schedule or sensor ticks, retry state to Data Engineer.
6. Logging and Monitoring Service: returns correlated Orchestrator, Kubernetes Job, Pod, dbt/dlt/Python execution logs plus resource metrics to Data Engineer.
7. Data Engineer: classifies the cause as source unavailability, data defect, code or configuration error, resource constraint, dependency failure or metadata integration failure.
8. DataHub Services: returns lineage across input datasets, the executing asset, downstream consumers to Data Engineer for impact assessment.
9. Data Engineer: selects an authorized response: retry, re-execution from a selected step, partition backfill, schedule or sensor suspension, resource-profile change, Git revision rollback or preparation of a fix.
10. Orchestrator: performs the selected recovery operation with a reference to the original run, stores a new run ID.
11. Target Loader or Builder: repeats the assigned processing, returns execution status plus control results to Orchestrator.
12. Orchestrator: records a materialization or another failure, then updates dependent asset states.
13. Logging and Monitoring Service: updates the alert, dashboards, correlated logs for the recovery run.
14. Data Engineer: verifies control metrics, downstream readiness, absence of unresolved deviations.
15. GitLab: stores the operational decision, references to the original plus recovery runs, selected Git revision, subsequent code or configuration change.

**Alternative scenarios:**

1. Orchestrator: returns a re-execution error to Data Engineer because the source remains unavailable.
2. Data Engineer: suspends dependent schedules or sensors, sets a resumption condition.
3. Logging and Monitoring Service: returns evidence of CPU, memory or storage exhaustion, or a timeout, to Data Engineer.
4. Data Engineer: selects an approved resource profile, starts a new run through Orchestrator.
5. DataHub Services: returns the downstream assets requiring recalculation after correction of the source partition to Data Engineer.
6. Data Engineer: starts backfill of the selected partitions in lineage dependency order.
7. Orchestrator: detects a failure while loading the new Code Location.
8. Data Engineer: initiates rollback to the previous approved Git revision.
9. GitLab: stores the rollback decision, linking it to the failed delivery.

**Postconditions:** the incident cause plus impact scope are established; Orchestrator stores the original plus recovery runs; Logging and Monitoring Service reflects the final state; GitLab contains the decision plus code references; downstream asset readiness is confirmed or their execution remains suspended under control.

## Security

### Identity and access management

Data Engineer authenticates through Identity Provider based on Keycloak using OpenID Connect / HTTPS. L4–L7 Proxy / Gateway retrieves public keys through JWKS / HTTPS, validates the JWT signature, issuer, audience, expiration, terminates TLS, passes the verified user context to the Dagster UI or GraphQL API.

RBAC assigns baseline permissions to engineering plus operations roles. Policies separate viewing Definitions or runs, manual execution, backfill, re-execution, schedule plus sensor management, run configuration access, deployment operations. ABAC refines the decision using project, environment, data classification, Code Location, operation type, asset scope. GraphQL mutations pass only through [C3 Access Layer](C3-Access-Layer), where they are logged with the user identifier.

Service interactions use separate identities. Orchestrator runs under a Kubernetes Service Account with `create`, `get`, `list`, `watch`, limited Job plus Pod deletion permissions in assigned namespaces. Each Loader or Builder receives its own Service Account, accessing only required sources, target stores, topics, APIs. NetworkPolicy restricts network paths between Orchestrator, GitLab, DataHub, Kubernetes API, executing workloads.

### Protecting code and Code Locations

GitLab protected branches, protected tags, mandatory CI jobs, independent code review form the production delivery boundary. Git Sync Sidecar retrieves the repository using read-only credentials, synchronizing only the assigned Git revision. Orchestrator reads the working copy from Orchestration Shared Volume; write permission belongs to Git Sync Sidecar.

OCI images for Loaders plus Builders are referenced by immutable digests, while the Code Location contains the corresponding resource configuration. The association between Git revision, OCI digest, dbt package versions, dlt code, AutomateDV version, Kubernetes Job is stored in the audit context. A rollback selects a previously confirmed revision, repeating the same controlled delivery mechanism.

### Secrets and confidential parameters

Secrets Management System based on HashiCorp Vault stores Git plus DataHub credentials, source plus storage credentials, certificates, salts, service keys. The repository contains only secret references. A value is issued to a specific Service Account or CI job for an assigned project, environment, lifetime.

Run configuration passes credential references, resource identifiers, authorized processing parameters. Logs, Dagster events, dbt artifacts, DataHub metadata are filtered for sensitive values. Secrets, source tokens, protected data fields are excluded from tags, run metadata, error messages, lineage payloads.

### Isolation and resource management

Kubernetes namespaces separate Orchestrator from executing workloads by environment purpose. ResourceQuota, resource requests plus limits, PriorityClasses, security contexts, Pod Security controls constrain CPU, memory, storage, system privileges, the impact of a failed Job on neighboring processes. Dagster concurrency limits prevent simultaneous execution of incompatible operations, such as competing dbt snapshots or multiple loads into the same target partition.

The partition key, source scope, target object are validated before a Kubernetes Job is created. Re-execution uses the original processing key plus agreed idempotency rules, protecting Landing, Data Vault, data marts, search indexes, graphs against uncontrolled duplication.

## Monitoring, logging and operational decisions

### Dagster state

Dagster stores the state of Code Locations, runs, assets, jobs, schedules, sensors, backfills, retries, partitions, event logs, checks. The Dagster UI displays the dependency graph, materialization history, each partition state, schedule plus sensor ticks, step durations, errors, the relationship between a re-execution plus its original run.

Operational metrics include run queue time, execution time, success/failure rate, retry count, age of the latest materialization, percentage of ready partitions, backfill duration, missed schedule ticks, sensor lag, Code Location load status. dbt also records model plus test results; dlt records the load package, cursor or watermark, record count; each specialized service records control metrics defined by its domain contract.

### Platform logs and metrics

Orchestrator, Git Sync Sidecar, Kubernetes Jobs, Loaders, Builders send structured logs to Logging and Monitoring Service through OpenSearch Bulk API / HTTPS. Prometheus collects technical metrics through Prometheus scrape / HTTPS. Grafana combines them in production orchestration dashboards.

The shared correlation context contains:

- Dagster run ID plus parent run ID;
- Git revision plus Code Location;
- asset key, job name, partition key, schedule or sensor name;
- Kubernetes namespace, Job, Pod;
- dbt invocation ID, model, test;
- dlt pipeline, load package, cursor or watermark;
- Loader or Builder execution ID;
- DataHub publication status;
- source scope, target object, asset check result.

Correlation provides a path from an alert to a Dagster event, Kubernetes Job, log from a particular dbt model, dlt load package or Python service step, then to upstream plus downstream datasets in DataHub.

### Diagnostics and response selection

Incident analysis starts by establishing the impact scope. Dagster shows the failed step plus affected partitions. DataHub shows upstream plus downstream lineage. OpenSearch provides component logs. Prometheus plus Grafana show resource state plus metric changes over time.

Data Engineer selects a response based on the established cause:

- transient source unavailability — retry after connectivity is restored;
- partial failure of an idempotent step — re-execution from the selected step;
- missing or corrected partition — backfill of the specified range;
- data quality violation — blocking downstream assets until the input is corrected;
- insufficient compute resources — re-execution with an approved resource profile;
- code or configuration defect — a new Git revision or rollback;
- incorrect activation — suspending the schedule or sensor;
- metadata publication failure — resubmission after DataHub recovery without changing the domain Job status.

The decision is linked to the original run, recovery run, Git revision, control-check results. A schedule or sensor resumes after input readiness, downstream readiness, absence of unresolved deviations have been confirmed.

## Metadata and lineage

The `dagster-datahub` integration publishes job, asset, dbt asset, run, schedule, sensor, execution status, orchestration lineage metadata to DataHub. For SQL transformations, asset metadata can contain executed query context used to identify input plus output datasets. dbt artifacts add model dependencies, tests, owners, descriptions, column-level lineage for supported transformations.

The metadata payload contains stable environment plus object identifiers, Dagster run ID, Git revision, execution time, status, dataset relationships. The DataHub token comes from Secrets Management System. Transfer uses REST API / HTTPS plus DataHub GMS API / HTTPS. A publication failure is stored separately from the domain Loader or Builder result, enabling diagnostics to distinguish data state from catalog state.

DataHub connects orchestration with end-to-end platform lineage. The path begins at the source plus Landing, passes through Raw Vault, Business Vault, Analytical Data Marts, AI enrichment, search assets, RAG or graph assets, ends at a data product available through [C3 Data Delivery Layer](C3-Data-Delivery-Layer).

## Related articles and documentation

- [C3 Data & AI Lab](C3-Data-&-AI-Lab) — development, testing, code review, Git revision preparation.
- [C3 Data Ingestion Layer](C3-Data-Ingestion-Layer) — sources, DB Batch Loader, API Loader, event ingestion.
- [C3 Data Landing Layer](C3-Data-Landing-Layer) — Landing Tables, manifests, snapshots, incremental extracts.
- [C3 Data Core Layer](C3-Data-Core-Layer) — Raw Vault, Business Vault, dbt, AutomateDV.
- [C3 Data Marts Layer](C3-Data-Marts-Layer) — Data Mart Builder, AI Enrichment Processor, Search & RAG Builder, Graph Loader.
- [C3 Metadata Layer](C3-Metadata-Layer) — catalog, lineage, metadata events, DataHub Services.
- [Dagster concepts: Code Locations and configuration](https://docs.dagster.io/getting-started/concepts).
- [Dagster OSS deployment architecture](https://docs.dagster.io/deployment/oss/oss-deployment-architecture).
- [Dagster OSS instance configuration](https://docs.dagster.io/deployment/oss/oss-instance-configuration).
- [Dagster OSS run launchers](https://docs.dagster.io/deployment/execution/run-launchers).
- [Dagster webserver and UI](https://docs.dagster.io/guides/operate/webserver).
- [Dagster and dbt](https://docs.dagster.io/integrations/libraries/dbt).
- [Ingest data with dlt](https://docs.dagster.io/examples/full-pipelines/elt-pipeline/dlt-ingest).
- [Airflow on Kubernetes](https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/kubernetes.html).
- [Dagster integration with DataHub](https://docs.datahub.com/docs/lineage/dagster).
- [AutomateDV](https://automate-dv.readthedocs.io/en/latest/).

## Conclusion

The Orchestration Layer turns an approved engineering result into controlled production execution. GitLab plus Git Sync Sidecar deliver a specific Git revision. Orchestration Shared Volume exposes it as a Code Location. Dagster creates runs from dependencies, schedules, sensors. Kubernetes executes dlt, dbt, AutomateDV, specialized Python services.

A unified state model links code, partition, Kubernetes Job, transformation, resulting asset. DataHub adds catalog plus lineage. Logging and Monitoring Service adds logs, metrics, dashboards. Data Engineer receives an end-to-end path from delivery to result, alert to cause, operational decision to confirmed recovery.

The separation between development plus production operation completes the platform engineering lifecycle. The Data & AI Lab creates plus verifies a change. The Orchestration Layer applies the approved version, controls execution, preserves evidence of the actual result.

## Diagram objects

| #  | Code   | Name                                | Type               | Description                                                                                                                                                                           | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | ------ | ----------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 3      | Enterprise Data, ML and AI Platform | Software System    | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2  | 3.1    | Metadata Layer                      | Container          | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata.                                       | DataHub                                                                                                                                                                                                                                                                                                                                             |
| 3  | 3.1.1  | DataHub Services                    | Component          | Provides UI, API, metadata graph, ingestion, actions, search, lineage, semantic search, storage, and processing of metadata events.                                                   | DataHub GMS, DataHub UI, DataHub Ingestion, DataHub Actions, PostgreSQL, OpenSearch, Neo4j, Kafka, GraphQL API, REST API, Embedding Provider                                                                                                                                                                                                        |
| 4  | 3.2    | Data Ingestion Layer                | Container          | Ingests data from source systems.                                                                                                                                                     | Python, dlt, Debezium, Kafka, Snowplow, Iglu, Vector                                                                                                                                                                                                                                                                                                |
| 5  | 3.2.1  | DB Batch Loader                     | Component          | Loads snapshot and incremental data from DB-DSS into Iceberg.                                                                                                                         | Dagster Runtime / K8s Jobs, Python, dlt                                                                                                                                                                                                                                                                                                             |
| 6  | 3.2.2  | API Loader                          | Component          | Loads batch data from external DSS directly into Iceberg.                                                                                                                             | Dagster Runtime / K8s Jobs, Python, dlt                                                                                                                                                                                                                                                                                                             |
| 7  | 3.4    | Data Core Layer                     | Container          | Loads raw data from Landing, builds and stores the historized core data model in Raw Vault and Business Vault structures.                                                             | Apache Iceberg, S3/MinIO, Hive Metastore, Trino, dbt, automate_dv, Data Vault 2.0                                                                                                                                                                                                                                                                   |
| 8  | 3.4.1  | Raw Vault Loader                    | Component          | Loads data from Landing Tables into Raw Vault.                                                                                                                                        | Dagster Runtime / k8s Jobs, dbt, automate_dv, dbt-trino                                                                                                                                                                                                                                                                                             |
| 9  | 3.4.4  | Business Vault Loader               | Component          | Loads data from Raw Vault into Business Vault and creates ClickHouse Export Tables.                                                                                                   | Dagster Runtime / K8s Jobs, dbt, automate_dv, dbt-trino                                                                                                                                                                                                                                                                                             |
| 10 | 3.5    | Data Marts Layer                    | Container          | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption.                                             | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger                                                                                                                                                                                       |
| 11 | 3.5.1  | Data Mart Builder                   | Component          | Builds business data marts through sequential dbt transformations of data from Business Vault and Analytical Data Marts.                                                              | Dagster Runtime / K8s Jobs, dbt, dbt-trino                                                                                                                                                                                                                                                                                                          |
| 12 | 3.5.3  | AI Enrichment Processor             | Component          | Updates data marts with AI/ML enrichment results.                                                                                                                                     | Dagster Runtime / K8s Jobs, Python, dbt, Trino Connector, Kafka Producer, Iceberg Sink                                                                                                                                                                                                                                                              |
| 13 | 3.5.12 | Search & RAG Builder                | Component          | Builds online documents, search indexes and multimodal RAG knowledge structures, deletes indexed data upon consent withdrawal.                                                        | Dagster Runtime / K8s Jobs, S3 / Trino / OpenSearch connectors, RAG-Anything, MinerU, LightRAG, LibreOffice                                                                                                                                                                                                                                         |
| 14 | 3.5.15 | Graph Loader                        | Component          | Extracts relational data from the analytical datamart, maps it to a graph schema, and performs batch and incremental upserts of nodes and relationships into the graph database.      | Dagster Runtime / K8s Jobs, dlt, Trino connector, Neo4j Bolt driver                                                                                                                                                                                                                                                                                 |
| 15 | 3.10   | Data & AI Lab                       | Container          | Provides DE/ML/AI lifecycles.                                                                                                                                                         | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks                                                                                                                                                                                                                                                        |
| 16 | 3.10.6 | DE Runtime                          | Component          | Provides development and testing of data pipelines.                                                                                                                                   | Dagster, dbt, dlt, Python                                                                                                                                                                                                                                                                                                                           |
| 17 | 3.10.7 | Gitlab                              | Component          | Store research, model, and data pipeline repositories;  provide change management, review, CI/CD configurations, and artifact publishing.                                             | GitLab, Git,  CI/CD, Container Registry                                                                                                                                                                                                                                                                                                             |
| 18 | 3.11   | Orchestration Layer                 | Container          | Manages triggering, scheduling, monitoring, execution of data pipelines, dbt models, dlt pipelines, assets, jobs, sensors and orchestration code synchronization.                     | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python                                                                                                                                                                                                                                                                                                |
| 19 | 3.11.1 | Orchestrator                        | Component          | Orchestrates data platform workflows and job execution.                                                                                                                               | Dagster                                                                                                                                                                                                                                                                                                                                             |
| 20 | 3.11.2 | Git Sync Sidecar                    | Component          | Synchronizes the orchestration repository from GitLab to the orchestrator Code Location.                                                                                              | git-sync container, Git over HTTPS                                                                                                                                                                                                                                                                                                                  |
| 21 | 3.11.3 | Orchestration Shared Volume         | Component          | Stores the current working copy of definitions, assets, jobs, schedules, sensors, dbt models, and Python pipeline code; serves as the Code Location for Dagster.                      | Kubernetes Volume, PVC                                                                                                                                                                                                                                                                                                                              |
| 22 | 3.12   | Access Layer                        | Container          | Provides a unified entry point to platform services and controls network access.                                                                                                      | L4–L7 Proxy / Gateway                                                                                                                                                                                                                                                                                                                               |
| 23 | 3.12.1 | L4–L7 Proxy / Gateway               | Component          | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation.                                                        | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT                                                                                                                                                                                                                                                                 |
| 24 | 4      | Logging and Monitoring Service      | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                        | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 25 | 6      | Identity Provider                   | External System    | Authenticates users, uses accounts, groups, and roles from LDAP, and issues identity tokens for access to platform services.                                                          | Keycloak                                                                                                                                                                                                                                                                                                                                            |
| 26 | 7      | Users                               | Container          | Directly or indirectly use data and artificial intelligence services.                                                                                                                 | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 27 | 7.2    | Data Engineer                       | Person             | Develops, tests, and maintains ingestion, data pipelines, dbt models, dlt loaders, and orchestration code.                                                                            | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 28 | 17     | Secrets Management System           | External System    | Manages secrets, certificates, and credentials.                                                                                                                                       | HashiCorp Vault                                                                                                                                                                                                                                                                                                                                     |

## Diagram relationships

| #  | Relation codes | Source code | Source object                       | Target code | Target object                  | Description                                                                                                                                                                                                       | Technology                                             |
| -- | -------------- | ----------- | ----------------------------------- | ----------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| 1  | 5              | 3           | Enterprise Data, ML and AI Platform | 17          | Secrets Management System      | Retrieval of access secrets for platform services                                                                                                                                                                 | Vault API / HTTPS                                      |
| 2  | 8              | 3           | Enterprise Data, ML and AI Platform | 6           | Identity Provider              | Retrieval of public keys for JWT validation                                                                                                                                                                       | JWKS / HTTPS                                           |
| 3  | 67, 129        | 3           | Enterprise Data, ML and AI Platform | 4           | Logging and Monitoring Service | Sending platform logs, metrics and component status                                                                                                                                                               | OpenSearch Bulk API / HTTPS, Prometheus scrape / HTTPS |
| 4  | 96             | 3.10.7      | Gitlab                              | 3.10.6      | DE Runtime                     | CI/CD deploy of Dagster code, dbt models, dlt pipelines, service code                                                                                                                                             | Git over HTTPS                                         |
| 5  | 100            | 3.10.7      | Gitlab                              | 3.11.2      | Git Sync Sidecar               | Code synchronization and assets update                                                                                                                                                                            | Git over HTTPS, REST API / HTTPS                       |
| 6  | 101            | 3.11.1      | Orchestrator                        | 3.5.15      | Graph Loader                   | Triggers graph loading job and retrieves job execution status                                                                                                                                                     | Kubernetes API / HTTPS                                 |
| 7  | 102            | 3.11.1      | Orchestrator                        | 3.5.12      | Search & RAG Builder           | Triggers search and RAG building job and retrieves job execution status                                                                                                                                           | Kubernetes API / HTTPS                                 |
| 8  | 103            | 3.11.1      | Orchestrator                        | 3.5.1       | Data Mart Builder              | Triggers data mart building job and retrieves job execution status                                                                                                                                                | Kubernetes API / HTTPS                                 |
| 9  | 104            | 3.11.1      | Orchestrator                        | 3.5.3       | AI Enrichment Processor        | Triggers AI enrichment processing job and retrieves job execution status                                                                                                                                          | Kubernetes API / HTTPS                                 |
| 10 | 105            | 3.11.1      | Orchestrator                        | 3.4.2       | Business Vault Loader          | Triggers Business Vault loading job and retrieves job execution status                                                                                                                                            | Kubernetes API / HTTPS                                 |
| 11 | 106            | 3.11.1      | Orchestrator                        | 3.4.4       | Raw Vault Loader               | Triggers Raw Vault loading job and retrieves job execution status                                                                                                                                                 | Kubernetes API / HTTPS                                 |
| 12 | 107            | 3.11.1      | Orchestrator                        | 3.2.2       | API Loader                     | Triggers API data loading job and retrieves job execution status                                                                                                                                                  | Kubernetes API / HTTPS                                 |
| 13 | 108            | 3.11.1      | Orchestrator                        | 3.2.1       | DB Batch Loader                | Triggers batch, snapshot, and incremental data loading jobs and retrieves job execution status                                                                                                                    | Kubernetes API / HTTPS                                 |
| 14 | 109            | 3.11.1      | Orchestrator                        | 3.1.1       | DataHub Services               | Publishing metadata for jobs, assets, dbt assets, runs, schedules, sensors execution status, and orchestration lineage through dagster-datahub                                                                    | REST API / HTTPS, DataHub GMS API / HTTPS              |
| 15 | 110            | 3.11.1      | Orchestrator                        | 3.1.3       | Orchestration Shared Volume    | Reading definitions, assets, jobs, schedules, sensors, dbt models, and Python pipeline code                                                                                                                       | Filesystem write / volume mount                        |
| 16 | 111            | 3.11.2      | Git Sync Sidecar                    | 3.1.3       | Orchestration Shared Volume    | Writing the current working copy of the orchestration repository to the orchestrator Code Location                                                                                                                | Filesystem write / volume mount                        |
| 17 | 121            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.7      | Gitlab                         | Requests to GitLab UI, sending and receiving code, CI/CD metadata, container images                                                                                                                               | HTTPS, Git HTTPS, Git SSH, OCI HTTPS                   |
| 18 | 122            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.6      | DE Runtime                     | Requests to Dagster UI, dev/test environment APIs                                                                                                                                                                 | HTTPS, GraphQL API / HTTPS, REST API / HTTPS           |
| 19 | 125            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.11.1      | Orchestrator                   | Requests to Dagster UI and GraphQL API for managing orchestration                                                                                                                                                 | HTTPS, GraphQL API / HTTPS                             |
| 20 | 126            | 3.12.1      | L4–L7 Proxy / Gateway               | 6           | Identity Provider              | Retrieval of public keys for JWT validation                                                                                                                                                                       | JWKS / HTTPS                                           |
| 21 | 131            | 7           | Users                               | 6           | Identity Provider              | User authentication and retrieval of identity tokens for access to platform services                                                                                                                              | OpenID Connect / HTTPS                                 |
| 22 | 135            | 7.2         | Data Engineer                       | 3.12.1      | L4–L7 Proxy / Gateway          | Data exchange with GitLab, DE Environments, Dagster Control Plane, User ETL, ClickHouse UI, Schema Registry to develop and operate data pipelines,  Data Engineering AI Agent for delegated data engineering work | VPN, HTTPS, SSH                                        |

---

<p align="center"><a href="C3-Data-&-AI-Lab">← Back</a> &nbsp;|&nbsp; <a href="C3-Access-Layer">Next →</a></p>
