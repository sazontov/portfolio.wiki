<p align="right"><a href="C3-Лаборатория-данных-и-ИИ">РУС</a></p>

The Data & AI Lab brings data, ML, AI development together in a governed engineering environment. It reproduces the necessary parts of the production platform using masked project copies of data, then extends them with tools for development, testing, source control, automated deployment. The lab produces a verified change that can be traced from the original task, data version through code, tests, artifacts, actual state in the production environment.

The lab operates across three areas:

- **data engineering** — development, verification of data loads, dlt pipelines, dbt models, Dagster code, specialized data-processing services;
- **data research and ML** — EDA, feature preparation, prototype training and evaluation, development of production models, computational services;
- **AI development** — development, verification of AI agents, embedded assistants, n8n workflows, AI Enterprises, MCP servers, MCP modules, Base Skills, Shared Skills.

The core components establish a clear separation of responsibilities within the lab:

- **User ETL** creates governed data loads from platform and external sources into project sandboxes and Development Topics;
- **Sandboxes and artifacts** store project copies of tabular data, events, search documents, graphs, collections, S3 objects, agent data, model artifacts;
- **Development Topics** provide Kafka topics for developing, verifying event-driven solutions;
- **DE Runtime** executes mutable data-pipeline code against project data, then returns test-run results;
- **ML Factory** manages experiments, data versions, training, metrics, model artifacts using ClearML, AutoGluon, ML/DL/LLM frameworks;
- **AI Factory** provides development and test environments for Hermes, Paperclip, n8n, FastMCP, related AI artifacts;
- **GitLab** stores source code, configurations, workflow definitions, CI/CD infrastructure, maintains change history, supports code review, publishes OCI images;
- **Data & AI Lab MCP Server** provides engineering AI agents with governed lab tools, resources, prompts.

Four engineering roles and four specialized AI agents work with the lab:

- **Data Engineer** develops data pipelines; **Data Engineering AI Agent** performs delegated data-engineering tasks;
- **Data Scientist** performs EDA, designs features, develops model prototypes; **Data Science AI Agent** performs delegated research and experimentation;
- **MLOps Engineer** develops production models, training processes, inference, computational services; **MLOps AI Agent** performs delegated ML-engineering tasks;
- **AI Engineer** develops AI agents, assistants, n8n workflows, AI Enterprises, skills, MCP components; **AI Engineering AI Agent** performs delegated AI-development tasks.

Engineers access the lab through the [C3 Access Layer](C3-Access-Layer), while sandbox data is available through the tools described in [C3 Analytical Tools Layer](C3-Analytical-Tools-Layer). The Data Engineer uses SQL tools, graph interfaces, object interfaces to verify pipeline results. The Data Scientist works in Jupyter Notebooks, performs SQL analysis, explores search and graph data. The MLOps Engineer uses ML Factory, GitLab, object storage to work with datasets, experiments, models. The AI Engineer works with AI Factory, GitLab, search structures, objects, agent data, test APIs of AI products under development.

Specialized AI agents access base models directly through the [C3 Computational Services Runtime](C3-Computational-Services-Runtime). To work with code, data, engineering operations, they use the central [C3 MCP Server](C3-MCP-Server), which verifies the user-agent context, then proxies authorized requests to the Data & AI Lab MCP Server. Specialized MCP components expose User ETL, GitLab, DE Runtime, ML Factory, AI Factory, project-storage capabilities. LAB Context7 MCP Server supplements these capabilities with current specifications for programming languages and third-party libraries required for code generation and verification.

PostgreSQL Sandbox receives a project copy of Agent Data Store data. It supports the development of n8n integrations, assistant memory, session behavior, Base Skills, Shared Skills. This design preserves the separation established in [C3 AI Agents & Assistans](C3-AI-Agents-&-Assistans): an agent is executable code, while memory, knowledge, skills are governed data. Centralized management of this data improves observability, strengthens access control, establishes a foundation for the AI Evolution Agent to analyze accumulated experience.

[![C3 - Data & AI Lab](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LAB-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LAB-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LAB-C3.svg)

## Automated pipelines

Lab pipelines are deterministic chains for transferring and processing data, code, artifacts. A user action, event, schedule starts a flow; its stages then execute automatically, returning a controlled result.

### Loading data into sandboxes and Development Topics

The pipeline creates a project copy of data aligned with the development objective and the authorized scope. Its input is a saved User ETL configuration; its output is data in the designated sandbox or events in Development Topics, accompanied by load-control results.

1. User ETL retrieves data from the configured source. Tabular snapshots and increments come from Direct-load DB DSS, batch data comes from Direct-load API DSS, source events come from Ingestion Topics. Platform data is extracted from Landing Tables, Raw Vault, Business Vault or through Analytical Data Marts API, Hot Marts API, Search & RAG API, Graph Marts API, Secure File Store API, Streaming Delivery Topics. Agent and assistant data is extracted from Agent Data Store.
2. The flow applies saved field-selection constraints, filtering, transformations, masking, data-minimization rules. Control stages validate the schema, mandatory fields, volume, agreed quality indicators.
3. User ETL routes data according to its physical model: Iceberg tables to Trino Sandbox, hot tabular data to ClickHouse Sandbox, search documents to OpenSearch Sandbox, graphs to Neo4j Sandbox, collections to MongoDB Sandbox, objects to S3 Sandbox, agent and assistant data to PostgreSQL Sandbox.
4. The event branch publishes records to Development Topics. Iceberg Sink consumes selected events, then writes them to Iceberg tables in Trino Sandbox. ClickHouse Sandbox consumes assigned events for developing streaming and operational views. To verify ClickHouse Export Tables, it also reads prepared data from Trino Sandbox through Hive Metastore and S3.
5. User ETL stores execution state, control indicators, technical result details. DataHub Services receives metadata for NiFi flows, process groups, processors, connections, ports, queues, execution status, linking the load to the platform catalog and lineage.

The project copy of Agent Data Store in PostgreSQL Sandbox supports two important areas. n8n and embedded assistants use it when developing integrations with memory and session data. AI Evolution Agent uses accumulated memory, interaction history, knowledge, skills when creating Base Skill and Shared Skill candidates.

### CI/CD for code and configuration artifacts

CI/CD connects an approved GitLab change to automated verification, build, publication, deployment. The artifact type determines the target branch of the delivery flow, while version control, mandatory checks, the four-eyes principle, result registration are applied consistently.

1. A GitLab event records a commit, merge request, protected tag, then starts the corresponding CI/CD configuration.
2. Automated stages verify the project structure, dependencies, tests, build rules. Executable code is packaged as a versioned artifact or OCI image; configurations and workflow definitions receive a version identifier linked to the source commit.
3. Before delivery to the production environment, CI/CD verifies that an independent code review has been completed. Deployment becomes available after another specialist approves the change and all mandatory jobs succeed.
4. Data-pipeline code first moves from GitLab to DE Runtime for lab verification. For production execution, Git Sync Sidecar synchronizes the approved Git revision into Orchestration Shared Volume. Orchestrator then reads definitions, assets, jobs, schedules, sensors, dbt models, Python pipeline code from Code Location. The production orchestration architecture is described in [C3 Orchestration Layer](C3-Orchestration-Layer).
5. Computational-service code and configurations move to ML Factory, where they are linked to an OCI image, ClearML Task, model artifacts. A specialized model-delivery flow performs the subsequent deployment.
6. Embedded-assistant and automation configurations and workflows are published to AI Automation Runtime through the n8n API. MCP Server code, tools, resources, prompts are delivered through GitLab CI/CD and the Kubernetes API. AI agents and AI Enterprise configurations are delivered to target workloads in Enterprise AI Agents Runtime.
7. After deployment, automated checks confirm target-component availability, configuration correctness, the expected response from a control scenario. GitLab records the actual version, target environment, artifact identifiers, delivery outcome.

Planned releases, patches, hotfixes, rollbacks use distinct start and approval rules within the same CI/CD chain. A rollback selects a previously approved Git revision or configuration version, then repeats the relevant delivery branch.

### Model training and automated evaluation

The training pipeline receives fixed code, configuration, dataset version, performs computation in Kubernetes, then stores a reproducible result set in ML Factory and S3 Sandbox.

1. ML Factory receives training code, pipeline definitions, training configuration, an OCI-image reference from GitLab.
2. ClearML creates a Task that links the Git revision, run parameters, dataset version in S3 Sandbox, environment, compute-resource profile.
3. Computational Services Runtime receives an execution task through the ClearML API, then starts the assigned workload in Kubernetes. AutoGluon or the selected ML/DL framework executes the prepared training and evaluation process.
4. Automated checks calculate the defined metrics, produce predictions, verify reproducibility, compare the result with experiment criteria.
5. Weights and related model artifacts are written to S3 Sandbox. ClearML stores parameters, metrics, logs, environment details, execution status.
6. The output is a model candidate linked to a ClearML Task, Git revision, data version, metric set, exact artifact location.

### Deploying a production model or computational service

This flow delivers an OCI image, runtime configuration, approved model artifacts to the [C3 Computational Services Runtime](C3-Computational-Services-Runtime). Separate weight handling is required because service code and model parameters have different sizes, lifecycles, delivery methods.

1. ClearML Task records the approved model identifier, artifact location in S3 Sandbox, OCI digest from GitLab Container Registry, resource profile, target environment, readiness-check parameters.
2. Computational Services Runtime receives the deployment task through the ClearML API. MLOps Deployer Agent creates a Kubernetes Deployment for online serving or a Kubernetes Job for finite computation, then associates the workload with selected artifacts.
3. For a compact model, the Pod initialization stage retrieves the artifact from S3 Sandbox, verifies its checksum, places the weights in a local volume. After successful verification, the main Computational Service container starts.
4. For a large model, MLOps Deployer Agent creates Model Weight Downloader as a separate Kubernetes Job. The Job obtains authorized S3 credentials from Secrets Management System, mounts the Computation Artifact Storage PVC, downloads weights from S3 Sandbox to CephFS using rclone.
5. Model Weight Downloader verifies the manifest, file sizes, checksums, records the result in ClearML, completes the task. After the result is confirmed, MLOps Deployer Agent creates the target workload with the same PVC.
6. Computational Service reads large weights from CephFS, initializes the runtime, publishes readiness status. Kubernetes controls Pod state, resource requests and limits, restarts, service availability.
7. An automated check sends a control request, compares the response against the contract, reports status to ClearML, GitLab, Logging and Monitoring Service. The output is an operational endpoint or completed computational Job unambiguously linked to the code, model, deployment configuration.

## Use cases

The use cases describe complete goals of engineering roles. Each scenario step is assigned to one participant: an engineer makes a decision or performs engineering work, while a specific platform component processes a request, changes state, returns a result. The **Code Reviewer** role performs an independent code review under the four-eyes principle, returning either `approval` or `changes requested`.

### UC-01. Creating a data load into a sandbox or Development Topic

**Goal:** prepare a reusable, governed load of project data for development and testing.

**Primary actor:** Data Engineer.

**Participants:** User ETL, data source, target sandbox or Development Topic, analytical tool.

**Trigger:** the Data Engineer receives a task to prepare a new set of tabular data, events, documents, graphs, objects, collections, agent or assistant data.

**Preconditions:** the Data Engineer has agreed on the source and processing objective; the target sandbox or Development Topic has been allocated to the project; access policies permit the Data Engineer to read the selected source scope and modify the project’s User ETL configurations.

**Main success scenario:**

1. Data Engineer: creates a load configuration in User ETL, then selects Direct-load API DSS, Direct-load DB DSS, Ingestion Topics or an authorized platform source.
2. User ETL: requests the source data structure available to the Data Engineer.
3. Data source: returns authorized objects, fields, schemas, read modes.
4. User ETL: presents the source structure and compatible load targets to the Data Engineer.
5. Data Engineer: specifies fields, filters, period, snapshot or incremental mode, error handling, schedule, masking rules, target sandbox or Development Topic.
6. User ETL: validates the configuration, then performs a limited test load.
7. Target sandbox or Development Topic: stores the test dataset in the allocated project scope.
8. User ETL: returns read, transformation, write control indicators to the Data Engineer.
9. Data Engineer: requests the test result through the relevant analytical tool.
10. Analytical tool: returns the authorized sample and control indicators to the Data Engineer.
11. Data Engineer: approves the load configuration.
12. User ETL: stores the flow version with its source, target, transformations, masking, run parameters.

**Alternative scenarios:**

1. User ETL: returns a diagnostic status without activating the flow when the source is unavailable.
2. Data Engineer: corrects the connection parameters after receiving the diagnostic status.
3. User ETL: returns a list of incompatible fields to the Data Engineer when a mapping error occurs.
4. Data Engineer: corrects the mapping or field selection.
5. User ETL: blocks the test write when masking rules are violated.
6. Data Engineer: corrects the handling rules for sensitive attributes.
7. User ETL: retains the flow in development state when the test write fails.

**Postconditions:** User ETL stores an approved load-configuration version; the target sandbox or Development Topic stores a verified test dataset; the Data Engineer has the flow identifier and control-load results.

### UC-02. Developing, testing, deploying a data pipeline

**Goal:** create a production data-pipeline change, verify it against project data, deliver the approved version to production orchestration.

**Primary actor:** Data Engineer.

**Participants:** Data Engineering AI Agent, Code Reviewer, GitLab, IDE, Cursor, Computational Services Runtime, central MCP Server, Data & AI Lab MCP Server, DE Runtime, assigned sandboxes, Development Topics, dlt, dbt, Dagster, Python components, GitLab CI/CD, Git Sync Sidecar, Orchestration Shared Volume, Orchestrator.

**Trigger:** the Data Engineer receives a task to create a new dlt pipeline, dbt model, Dagster job, sensor, schedule or specialized Python data-processing service.

**Preconditions:** assigned sandboxes or Development Topics contain project data; the Data Engineer has recorded the requirements and acceptance criteria; GitLab provides a project repository; DE Runtime provides a development and test environment.

**Main success scenario:**

1. Data Engineer: records sources, target structures, transformations, quality checks, completion criteria.
2. GitLab: creates a working branch linked to the task.
3. Data Engineer: selects manual development in an IDE, interactive development with Cursor or delegated development by Data Engineering AI Agent.
4. Data Engineering AI Agent: returns an implementation plan to the Data Engineer when delegated development is selected.
5. Data Engineer: approves the delegated-development plan.
6. Data Engineering AI Agent: sends a base-inference request to Computational Services Runtime.
7. Computational Services Runtime: returns the model result to Data Engineering AI Agent.
8. Data Engineering AI Agent: requests authorized development tools through the central MCP Server.
9. Central MCP Server: routes the request to Data & AI Lab MCP Server.
10. Data & AI Lab MCP Server: returns authorized GitLab, DE Runtime, sandbox operations to Data Engineering AI Agent.
11. Data Engineering AI Agent: requests schemas and test records from the selected sandboxes or Development Topics.
12. Assigned sandboxes or Development Topics: return authorized schemas and test records to Data Engineering AI Agent.
13. Data Engineering AI Agent: creates pipeline code and automated tests in the working branch.
14. GitLab: stores a commit containing the code, tests, change description.
15. Data Engineer: starts verification of the selected commit in DE Runtime.
16. DE Runtime: executes dlt, dbt, Dagster, Python components, then returns logs, test results, control aggregates, output-data links to the Data Engineer.
17. Data Engineer: analyzes the result, prepares corrections, starts another verification run.
18. GitLab: stores the corrected revision.
19. DE Runtime: repeats verification of the corrected revision against the same inputs.
20. Data Engineer: creates a merge request after the acceptance criteria have been met.
21. GitLab: assigns a Code Reviewer to the merge request.
22. Code Reviewer: reviews the code, schemas, test evidence, operational parameters, then returns `approval` or `changes requested`.
23. Data Engineer: resolves comments after `changes requested` or starts delivery after receiving `approval`.
24. GitLab CI/CD: performs mandatory checks for the approved Git revision.
25. Git Sync Sidecar: synchronizes the approved Git revision into Orchestration Shared Volume.
26. Orchestrator: loads the Code Location, performs smoke checks, returns the actual Git revision, deployment status, observability links to the Data Engineer.
27. Data Engineer: accepts the deployment result.

**Alternative scenarios:**

1. Data Engineering AI Agent: returns an incomplete solution or a list of blocking constraints to the Data Engineer.
2. Data Engineer: refines the delegated task or continues development in the IDE.
3. Cursor: proposes local code changes to the Data Engineer when interactive development is selected.
4. Data Engineer: accepts or rejects each change proposed by Cursor.
5. DE Runtime: returns a schema, quality or idempotency violation.
6. Data Engineer: corrects the commit based on the DE Runtime result.
7. Code Reviewer: returns `changes requested` when comments remain.
8. GitLab CI/CD: blocks delivery of a merge request without `approval`.
9. Orchestrator: returns a smoke-check error for the production Code Location.
10. GitLab CI/CD: initiates restoration of an approved Git revision.
11. Git Sync Sidecar: synchronizes the approved Git revision into Orchestration Shared Volume.
12. Orchestrator: loads the approved Code Location.

**Postconditions:** Orchestrator uses the approved Code Location in the production environment; GitLab links the task, commits, Code Reviewer decision, delivery result; DE Runtime stores development and test results.

### UC-03. Exploratory Data Analysis — EDA

**Goal:** understand the structure, quality, patterns of project data, then formulate verifiable findings for subsequent development.

**Primary actor:** Data Scientist.

**Participants:** Data Engineer, Data Science AI Agent, Jupyter Notebooks or specialized web client, assigned Trino, ClickHouse, OpenSearch, Neo4j, MongoDB or S3 Sandbox, Computational Services Runtime, central MCP Server, lab MCP components, GitLab.

**Trigger:** the Data Scientist receives an analytical hypothesis, a new dataset version or a feature-preparation task.

**Preconditions:** the required data is available in project sandboxes; the Data Scientist has access to the assigned analytical tools and research repository.

**Main success scenario:**

1. Data Scientist: formulates a research question, selects a data version, opens Jupyter Notebook or a specialized web client.
2. Jupyter Notebooks or specialized web client: requests authorized metadata from the selected sandbox.
3. Assigned sandbox: returns available schemas, tables, indexes, graphs, collections or objects.
4. Data Scientist: starts data profiling and quality analysis through the selected analytical tool.
5. Assigned sandbox: executes analytical queries within project permissions.
6. Jupyter Notebooks or specialized web client: returns query results and visualizations to the Data Scientist.
7. Data Scientist: records interim findings, then delegates a limited part of the research to Data Science AI Agent.
8. Data Science AI Agent: returns a research plan to the Data Scientist.
9. Data Scientist: approves the agent’s plan.
10. Data Science AI Agent: sends a base-inference request to Computational Services Runtime.
11. Computational Services Runtime: returns the model result to Data Science AI Agent.
12. Data Science AI Agent: requests authorized data through the central MCP Server.
13. Central MCP Server: routes the request to a lab MCP component.
14. Lab MCP component: reads authorized data from the selected sandbox.
15. Assigned sandbox: returns the query result to the lab MCP component.
16. Lab MCP component: returns authorized data to Data Science AI Agent.
17. Data Science AI Agent: returns queries, code, visualizations, patterns, result limitations to the Data Scientist.
18. Data Scientist: verifies the agent’s findings, then defines features, data-use constraints, modeling hypotheses.
19. GitLab: stores the notebook, code, report with the source-data version.
20. S3 Sandbox: stores related research artifacts.

**Alternative scenarios:**

1. Data Scientist: depending on the identified constraint, returns a data-correction task to the Data Engineer, moves the computation to another sandbox or excludes an unverified Data Science AI Agent finding.
2. Assigned sandbox: returns only the data scope authorized by policy.
3. Data Scientist: continues the research within the returned scope.

**Postconditions:** GitLab stores reproducible notebook, code, report; S3 Sandbox stores related artifacts; the Data Scientist has verified findings, features, constraints.

### UC-04. Training and evaluating a model prototype

**Goal:** test a modeling hypothesis, compare candidates, prepare a prototype for production implementation.

**Primary actor:** Data Scientist.

**Participants:** Data Engineer, Data Science AI Agent, ML Factory, ClearML, AutoGluon, Kubernetes, S3 Sandbox or tabular sandbox, GitLab, MLOps Engineer.

**Trigger:** the Data Scientist has completed EDA, prepared features, defined hypothesis-evaluation metrics.

**Preconditions:** S3 Sandbox or a tabular sandbox stores a dataset version; GitLab stores the research code; ML Factory provides an experiment environment for the project.

**Main success scenario:**

1. Data Scientist: creates an experiment specification in ML Factory containing the data version, target variable, features, metrics, comparison constraints.
2. ML Factory: creates a ClearML Task configuration, then links it to the Git revision and dataset location.
3. Data Scientist: defines algorithms and the parameter space, then delegates candidate preparation to Data Science AI Agent.
4. Data Science AI Agent: returns a comparison plan and experimental-code changes to the Data Scientist.
5. GitLab: stores the experimental-code revision.
6. Data Scientist: approves the comparison plan and candidate set.
7. AutoGluon: generates model candidates within the approved search space.
8. Data Scientist: approves candidate execution.
9. ML Factory: creates ClearML Tasks with fixed code, data, parameters.
10. Kubernetes: executes the ClearML Tasks.
11. ClearML: stores experiment results, then returns parameters, metrics, predictions, logs, model artifacts to the Data Scientist.
12. Data Scientist: compares candidates, verifies the selected prototype against a holdout set, records its application constraints.
13. ML Factory: registers the selected model artifact and its links to the ClearML Task, Git revision, data version.
14. Data Scientist: transfers the prototype, code, features, production acceptance criteria to the MLOps Engineer.

**Alternative scenarios:**

1. Data Scientist: depending on the cause, rejects the candidates, returns the hypothesis to EDA or transfers a defective dataset to the Data Engineer for correction.
2. ML Factory: returns a diagnostic status to the Data Scientist when compute resources are insufficient.
3. Data Scientist: selects a new resource profile after receiving the diagnostic status.

**Postconditions:** ML Factory stores the relationship between the selected prototype, experiment, data version, code, metrics, constraints; the MLOps Engineer has received the package for production implementation.

### UC-05. Developing, testing, deploying a production model or computational service

**Goal:** transform an approved prototype or computational specification into an observable production service with a reproducible build and governed model artifacts.

**Primary actor:** MLOps Engineer.

**Participants:** MLOps AI Agent, Code Reviewer, GitLab, GitLab CI/CD, ClearML, ML Factory, Computational Services Runtime, central MCP Server, Data & AI Lab MCP Server, Kubernetes, S3 Sandbox, Model Weight Downloader, CephFS, MLOps Deployer Agent, Computational Service being deployed, Logging and Monitoring Service.

**Trigger:** the MLOps Engineer receives an accepted model prototype or a task to create a new ML/DL/LLM or deterministic computational service.

**Preconditions:** the task defines request and response contracts, quality indicators, load profile, operational requirements; S3 Sandbox or another assigned store provides input data and a model prototype; GitLab, ML Factory, Kubernetes provide a repository, experiment environment, test compute resources for the project.

**Main success scenario:**

1. MLOps Engineer: records requirements for training, inference, resources, observability, error handling.
2. GitLab: creates a working branch linked to the accepted ClearML experiment and data version.
3. MLOps Engineer: selects an independent implementation or delegates part of the development to MLOps AI Agent.
4. MLOps AI Agent: returns an implementation plan to the MLOps Engineer.
5. MLOps Engineer: approves the implementation plan.
6. MLOps AI Agent: sends a base-inference request to Computational Services Runtime.
7. Computational Services Runtime: returns the model result to MLOps AI Agent.
8. MLOps AI Agent: requests GitLab, ClearML, Kubernetes, artifact-storage tools through the central MCP Server.
9. Central MCP Server: routes the request to Data & AI Lab MCP Server.
10. Data & AI Lab MCP Server: returns authorized development operations to MLOps AI Agent.
11. MLOps AI Agent: creates training code, inference code, schemas, tests, runtime configuration.
12. GitLab: stores a commit containing the implementation and tests.
13. ML Factory: links the Git revision to a ClearML Task configuration.
14. MLOps Engineer: starts training of the production candidate.
15. ML Factory: creates a ClearML Task with fixed code, data, parameters.
16. Kubernetes: executes the ClearML Task.
17. ClearML: stores training results, then returns the model-artifact identifier, metrics, logs, environment details to the MLOps Engineer.
18. MLOps Engineer: starts functional, contract, load, failure tests for the computational service.
19. ML Factory: executes the checks, then returns results for the selected OCI digest and model identifier to the MLOps Engineer.
20. MLOps Engineer: corrects identified defects in a new revision.
21. GitLab: stores the corrected revision.
22. MLOps Engineer: creates a merge request after the acceptance criteria have been met.
23. GitLab: assigns a Code Reviewer to the merge request.
24. Code Reviewer: reviews the code, model manifest, test results, resource settings, API contract, recovery plan, then returns `approval` or `changes requested`.
25. MLOps Engineer: selects the approved artifacts, then starts production deployment after receiving `approval`.
26. GitLab CI/CD: delivers the approved OCI images and model manifest to the target environment.
27. MLOps Deployer Agent: loads compact weights from S3 Sandbox into the Pod’s local volume when the model manifest specifies local loading.
28. Model Weight Downloader: loads large weights from S3 Sandbox into CephFS when the model manifest specifies shared file storage.
29. CephFS: stores the manifest and large weights in the assigned PVC.
30. MLOps Deployer Agent: verifies the checksum of prepared weights, then creates the workload through the Kubernetes API.
31. Kubernetes: starts the Computational Service with the assigned resources and weight location.
32. Computational Services Runtime: sends a readiness request and control inference request to the deployed Computational Service.
33. Computational Service being deployed: returns control-request results to Computational Services Runtime.
34. Logging and Monitoring Service: returns startup metrics, workload status, log links to the MLOps Engineer.
35. MLOps Engineer: accepts the production-deployment result.

**Alternative scenarios:**

1. ClearML: returns production-candidate metrics below the prototype criteria to the MLOps Engineer.
2. MLOps Engineer: returns the candidate for refinement.
3. ML Factory: returns an incompatible API contract or model manifest.
4. MLOps Engineer: excludes the incompatible OCI image from delivery.
5. Code Reviewer: returns `changes requested` when comments remain.
6. MLOps Engineer: prepares a new revision based on the Code Reviewer’s comments.
7. MLOps Deployer Agent: blocks workload startup when the checksum does not match.
8. Model Weight Downloader: marks an incomplete CephFS copy as `not ready` when the download is unfinished.
9. Kubernetes: returns a readiness-check error.
10. MLOps Deployer Agent: retains the previous approved workload version.
11. Logging and Monitoring Service: returns diagnostic data for the failed deployment to the MLOps Engineer.

**Postconditions:** Kubernetes runs the approved Computational Service; Logging and Monitoring Service observes the workload; GitLab and ClearML link the code, OCI digest, ClearML Task, data version, model identifier, weight location, delivery result.

### UC-06. Developing, testing, deploying an AI agent

**Goal:** create a specialized Hermes agent, verify its behavior, provide an isolated production instance.

**Primary actor:** AI Engineer.

**Participants:** AI Engineering AI Agent, Code Reviewer, GitLab, GitLab CI/CD, Computational Services Runtime, LAB Context7 MCP Server, Data & AI Lab MCP Server, AI Factory, Hermes, central MCP Server, PostgreSQL Sandbox, Capability Auth, Tool Guard Middleware, Enterprise AI Agents Runtime.

**Trigger:** the AI Engineer receives a task to create a new agent or change the behavior of an existing agent for a specific user or engineering role.

**Preconditions:** the task defines the agent’s purpose, user or owner, authorized models, data, MCP capabilities; AI Factory provides a test Hermes profile; PostgreSQL Sandbox contains a project copy of the required Agent Data Store data.

**Main success scenario:**

1. AI Engineer: defines the agent’s goals, responsibility boundaries, system instructions, completion criteria, user-interaction rules.
2. GitLab: creates a working branch for code, configuration, prompts, test scenarios.
3. AI Engineer: selects an independent implementation or delegates development to AI Engineering AI Agent.
4. AI Engineering AI Agent: returns an implementation plan to the AI Engineer.
5. AI Engineer: approves the implementation plan.
6. AI Engineering AI Agent: sends a base-inference request to Computational Services Runtime.
7. Computational Services Runtime: returns the model result to AI Engineering AI Agent.
8. AI Engineering AI Agent: requests library specifications from LAB Context7 MCP Server.
9. LAB Context7 MCP Server: returns current specifications to AI Engineering AI Agent.
10. AI Engineering AI Agent: requests project tools and data through Data & AI Lab MCP Server.
11. Data & AI Lab MCP Server: returns authorized GitLab, AI Factory, PostgreSQL Sandbox operations to AI Engineering AI Agent.
12. AI Engineering AI Agent: creates the Hermes configuration, prompts, model profiles, tests, extension code.
13. GitLab: stores a commit containing the agent implementation.
14. AI Factory: starts a test Hermes instance.
15. AI Engineer: submits conversational, goal-oriented, multi-step test tasks to Hermes.
16. Hermes: sends a base-model request to Computational Services Runtime.
17. Computational Services Runtime: returns the inference result to Hermes.
18. Hermes: sends a tool call or data request to the central MCP Server.
19. Capability Auth: verifies the user-agent mapping for the requested MCP capability.
20. Tool Guard Middleware: performs pre-validation, then forwards the authorized request to Data & AI Lab MCP Server.
21. Data & AI Lab MCP Server: reads authorized memory, session, Knowledge Base or skill data from PostgreSQL Sandbox.
22. PostgreSQL Sandbox: returns the requested project-copy data to Data & AI Lab MCP Server.
23. Data & AI Lab MCP Server: returns the result to Tool Guard Middleware.
24. Tool Guard Middleware: performs post-validation, then returns the validated result to the central MCP Server.
25. Central MCP Server: returns the authorized MCP-call result to Hermes.
26. Hermes: returns the test agent-cycle result to AI Factory.
27. AI Factory: returns the cycle trace, model and tool calls, guard checks, test results to the AI Engineer.
28. AI Engineer: corrects identified defects in a new revision.
29. GitLab: stores the corrected revision.
30. AI Engineer: creates a merge request after the acceptance criteria have been met.
31. GitLab: assigns a Code Reviewer to the merge request.
32. Code Reviewer: reviews the code, prompts, MCP capabilities, test evidence, resource profile, then returns `approval` or `changes requested`.
33. AI Engineer: starts GitLab CI/CD after receiving `approval`.
34. GitLab CI/CD: builds and publishes the approved agent artifact.
35. Enterprise AI Agents Runtime: creates or updates the isolated agent workload.
36. Hermes: performs a control dialogue and authorized MCP call in the production workload.
37. Enterprise AI Agents Runtime: returns Pod status, agent version, control-check results to the AI Engineer.

**Alternative scenarios:**

1. Hermes: returns an incomplete cycle after exceeding the defined limits.
2. AI Factory: marks the test as failed, then returns the incomplete-cycle trace to the AI Engineer.
3. Tool Guard Middleware: blocks a test call when pre-validation fails.
4. AI Engineer: corrects the capability mapping or agent behavior after the call is blocked.
5. Tool Guard Middleware: rejects a result when post-validation fails.
6. AI Factory: marks the rejected-result test as failed.
7. Enterprise AI Agents Runtime: returns a readiness error for the new workload to GitLab CI/CD.
8. GitLab CI/CD: restores the previous approved agent version.

**Postconditions:** Enterprise AI Agents Runtime runs the approved agent version; GitLab links the code, configuration, prompts, model profile, MCP capabilities, tests, runtime version. Production-operation principles are described in [C3 AI Agents & Assistans](C3-AI-Agents-&-Assistans).

### UC-07. Developing, testing, deploying an embedded AI assistant

**Goal:** provide a business application with a governed AI assistant offering a conversational API, memory, application state, authorized business operations.

**Primary actor:** AI Engineer.

**Participants:** AI Engineering AI Agent, Code Reviewer, AI Factory, GitLab, GitLab CI/CD, n8n, Computational Services Runtime, MCP Server, Supabase, PostgreSQL Sandbox, test business application, LLM Proxy, Capability Auth, Tool Guard Middleware, AI Automation Runtime.

**Trigger:** the AI Engineer receives a task to create a new assistant for a business application or change the user-facing capabilities of an existing assistant.

**Preconditions:** the task defines business scenarios, integration contract, user categories, authorized data, permitted operations; AI Factory provides n8n and test APIs; PostgreSQL Sandbox contains a project copy of memory and session data; Supabase contains test application state.

**Main success scenario:**

1. AI Engineer: defines conversational goals, context, permitted actions, errors, streaming response, response-quality criteria.
2. AI Factory: creates an assistant workspace.
3. GitLab: creates a branch for the workflow definition, prompts, configuration, integration code, tests.
4. AI Engineer: selects an independent implementation or delegates development to AI Engineering AI Agent.
5. AI Engineering AI Agent: returns an implementation plan to the AI Engineer.
6. AI Engineer: approves the implementation plan.
7. AI Engineering AI Agent: creates the n8n workflow, prompts, integration code, tests.
8. GitLab: stores the assistant’s working revision.
9. AI Engineer: configures Supabase, then starts a test request on behalf of the test business application.
10. Test business application: sends the request to the test API of AI Automation Runtime.
11. AI Automation Runtime: starts the test version of the n8n workflow.
12. n8n: sends the model request to LLM Proxy.
13. LLM Proxy: forwards the authorized model request to Computational Services Runtime.
14. Computational Services Runtime: returns the model result to LLM Proxy.
15. LLM Proxy: returns the validated model result to n8n.
16. n8n: sends a tool call to MCP Server.
17. Capability Auth: verifies permission of the user-agent context to use the MCP capability.
18. Tool Guard Middleware: performs pre-validation, then forwards the authorized call to MCP Server.
19. MCP Server: executes the authorized capability, then returns the result to Tool Guard Middleware.
20. Tool Guard Middleware: performs post-validation, then returns the validated result to n8n.
21. n8n: requests application state and realtime data from Supabase.
22. Supabase: returns authorized application state and events to n8n.
23. n8n: requests test memory and session context from PostgreSQL Sandbox.
24. PostgreSQL Sandbox: returns authorized memory and session data to n8n.
25. n8n: returns the response stream and authorized-operation results to the test business application.
26. AI Factory: returns the n8n execution trace, model and MCP calls, state changes, Supabase events, validation results to the AI Engineer.
27. AI Engineer: verifies the scenarios, then corrects identified defects in a new workflow revision.
28. GitLab: stores the corrected revision.
29. AI Engineer: creates a merge request after the acceptance criteria have been met.
30. GitLab: assigns a Code Reviewer to the merge request.
31. Code Reviewer: reviews the workflow, integration code, prompts, permissions, test evidence, sensitive-data handling, then returns `approval` or `changes requested`.
32. AI Engineer: starts GitLab CI/CD after receiving `approval`.
33. GitLab CI/CD: delivers the approved workflow, configuration, application code to AI Automation Runtime.
34. AI Automation Runtime: activates the approved version, performs a smoke test, returns integration status and verification results to the AI Engineer.

**Alternative scenarios:**

1. Supabase: returns an incompatible-schema error to n8n.
2. GitLab CI/CD: blocks delivery until the approved Supabase migration is applied.
3. LLM Proxy: rejects the model request or result under guardrail policies.
4. n8n: returns the predefined safe message to the test business application.
5. Capability Auth: denies a business operation for the test user-agent context.
6. n8n: executes the configured denial-handling branch.
7. AI Automation Runtime: returns a smoke-test error to GitLab CI/CD.
8. GitLab CI/CD: keeps the previous approved workflow version active.

**Postconditions:** AI Automation Runtime provides the approved assistant version to the business application; GitLab links the workflow, prompts, integration code, application-data schema, model and MCP policies to the delivery results.

### UC-08. Developing, testing, deploying an n8n workflow

**Goal:** create a governed automation that processes an event, API request or schedule, then executes a predefined sequence of operations.

**Primary actor:** AI Engineer.

**Participants:** AI Engineering AI Agent, Code Reviewer, AI Factory, Secrets Management System, Computational Services Runtime, MCP Server, LAB Context7 MCP Server, n8n, target endpoint, GitLab, GitLab CI/CD, AI Automation Runtime.

**Trigger:** the AI Engineer receives a task to create a new automated business or AI process or change an existing automation.

**Preconditions:** the AI Engineer has agreed on the trigger, input contract, target endpoints, expected result, error-handling rules; AI Factory provides test data and endpoints.

**Main success scenario:**

1. AI Engineer: creates a workflow definition containing a trigger, nodes, branches, retries, timeouts, error handlers.
2. AI Factory: creates a workflow workspace.
3. GitLab: creates a working branch for the workflow definition, related code, tests.
4. AI Engineer: selects an independent implementation or delegates individual nodes to AI Engineering AI Agent.
5. AI Engineering AI Agent: requests library specifications from LAB Context7 MCP Server.
6. LAB Context7 MCP Server: returns current specifications to AI Engineering AI Agent.
7. AI Engineering AI Agent: returns the delegated-node implementation and test results to the AI Engineer.
8. AI Engineer: connects credentials through Secrets Management System, then configures model and MCP calls.
9. Secrets Management System: returns authorized credentials to n8n during test execution.
10. GitLab: stores the working revision of the workflow definition, code, tests.
11. AI Engineer: starts the workflow using a test event or request.
12. n8n: sends the configured model request to Computational Services Runtime.
13. Computational Services Runtime: returns the model result to n8n.
14. n8n: sends the configured tool call to MCP Server.
15. MCP Server: returns the authorized-capability result to n8n.
16. n8n: sends an integration request to the target endpoint.
17. Target endpoint: returns the integration response to n8n.
18. n8n: returns node states, transformed data, external responses, automation outcome to AI Factory.
19. AI Factory: returns the n8n execution trace and test-execution results to the AI Engineer.
20. AI Engineer: verifies the scenarios, prepares corrections, creates a merge request after the acceptance criteria have been met.
21. GitLab: stores the corrected revision, then assigns a Code Reviewer.
22. Code Reviewer: reviews the workflow definition, code, tests, credential references, error handling, then returns `approval` or `changes requested`.
23. AI Engineer: starts GitLab CI/CD after receiving `approval`.
24. GitLab CI/CD: publishes the approved workflow version to AI Automation Runtime through the n8n API.
25. AI Automation Runtime: activates the workflow version, performs a smoke run, returns results and observability links to the AI Engineer.

**Alternative scenarios:**

1. Target endpoint: returns an availability error to n8n.
2. n8n: executes the configured retry or error branch or returns a duplicate-delivery risk to the AI Engineer.
3. AI Engineer: blocks the merge request until idempotency has been confirmed.
4. Secrets Management System: rejects a request with an invalid credential reference.
5. n8n: returns a credential-resolution error to the AI Engineer.
6. AI Engineer: corrects the credential reference in the working revision.
7. Code Reviewer: returns `changes requested` when comments remain.
8. GitLab CI/CD: blocks publication of a workflow version without `approval`.

**Postconditions:** AI Automation Runtime runs the approved n8n workflow version; GitLab links the trigger, workflow definition, integration code, tests, Code Reviewer decision, smoke-run result.

### UC-09. Developing, testing, deploying an AI Enterprise

**Goal:** create a governed multi-agent organization in which digital employees perform work according to corporate goals, roles, budgets, control rules.

**Primary actor:** AI Engineer.

**Participants:** AI Engineering AI Agent, AI Enterprise Owner, Code Reviewer, AI Factory, Paperclip, Hermes, Other Hermes Agent, GitLab, GitLab CI/CD, Computational Services Runtime, central MCP Server, Capability Auth, Enterprise AI Agents Runtime.

**Trigger:** the AI Enterprise Owner requests a new digital organization, an additional agent team or a change to the current organizational model.

**Preconditions:** the AI Enterprise Owner has defined goals, constraints, budget; the AI Engineer has agreed on data scopes, available models, MCP capabilities; AI Factory provides Hermes and Paperclip test environments.

**Main success scenario:**

1. AI Enterprise Owner: provides the AI Engineer with the digital organization’s goals, projects, budget, control rules, result criteria.
2. AI Engineer: designs agent roles, reporting lines, delegation, checkpoints, authority boundaries.
3. AI Factory: creates a test Paperclip project and test Hermes profiles.
4. GitLab: creates a working branch, then stores the source company configuration, agent profiles, prompts, policies, verification scenarios.
5. AI Engineer: delegates configuration preparation to AI Engineering AI Agent.
6. AI Engineering AI Agent: returns configured agent relationships, task-handoff rules, artifact formats to the AI Engineer.
7. AI Engineer: approves the configuration, then starts an organization test in AI Factory.
8. AI Factory: applies the test configuration, then reports control-run readiness to the AI Enterprise Owner.
9. AI Enterprise Owner: submits a control corporate task to Paperclip.
10. Paperclip: assigns the work to the target Other Hermes Agent.
11. Other Hermes Agent: transfers the assigned work to its Hermes runtime.
12. Hermes: sends base-model requests to Computational Services Runtime.
13. Computational Services Runtime: returns inference results to Hermes.
14. Hermes: sends tool calls and data requests to the central MCP Server.
15. Capability Auth: verifies the user-agent context’s authority for each MCP capability.
16. Central MCP Server: returns authorized tool-call results to Hermes.
17. Hermes: returns the completed agent-cycle result to Other Hermes Agent.
18. Other Hermes Agent: returns artifacts, status, actual budget consumption to Paperclip.
19. Paperclip: updates task state, checkpoints, digital-organization budget.
20. AI Factory: returns delegation history, agent results, exceptions to the AI Enterprise Owner and AI Engineer.
21. AI Enterprise Owner: assesses the control result’s governability and usefulness.
22. AI Engineer: corrects the configuration, then submits a new revision to GitLab.
23. GitLab: stores the revision and test results.
24. AI Engineer: creates a merge request after the acceptance criteria have been met.
25. GitLab: assigns a Code Reviewer to the merge request.
26. Code Reviewer: reviews the configuration, permissions, limits, code, test evidence, then returns `approval` or `changes requested`.
27. AI Engineer: starts GitLab CI/CD after receiving `approval`.
28. GitLab CI/CD: delivers the approved agent profiles, company configuration, OCI images to Enterprise AI Agents Runtime.
29. Enterprise AI Agents Runtime: creates or updates Paperclip and Hermes workloads.
30. Paperclip: applies the approved company configuration, then performs a control task assignment.
31. Enterprise AI Agents Runtime: returns the actual configuration version and workload status to the AI Engineer.

**Alternative scenarios:**

1. Paperclip: terminates a task with a governed error when a delegation loop occurs or pauses it at a checkpoint when the budget or step limit is exceeded.
2. Capability Auth: rejects a tool call when no capability mapping exists.
3. Paperclip: returns the task to the AI Enterprise Owner with a description of the missing authority.
4. Code Reviewer: returns `changes requested` when the configuration or evidence requires correction.
5. AI Engineer: resolves the comments in a new revision.
6. Enterprise AI Agents Runtime: returns a control-run error for the new workloads to GitLab CI/CD.
7. GitLab CI/CD: keeps the previous approved configuration active.

**Postconditions:** Enterprise AI Agents Runtime runs the approved Paperclip and Hermes workloads; Paperclip uses the approved digital-organization structure; GitLab links goals, roles, budgets, capabilities, tests, runtime configuration to the delivered revision.

### UC-10. Developing, testing, deploying an MCP server or MCP module

**Goal:** provide agents with a new governed capability through the federated MCP Server, including discovery, input, call-result validation.

**Primary actor:** AI Engineer.

**Participants:** AI Engineering AI Agent, Code Reviewer, GitLab, GitLab CI/CD, LAB Context7 MCP Server, AI Factory, FastMCP server, custom module or ProxyClient under development, Data & AI Lab MCP Server, MCP client, Capability Auth, Tool Guard Middleware, Agent Data Store, target module, Kubernetes, central MCP Server.

**Trigger:** the owner of a platform AI product asks the AI Engineer to create a new tool, resource, prompt, proxy to an external MCP server or change an existing contract.

**Preconditions:** the AI Engineer has agreed on the capability purpose, target module, request and response schemas, user-agent roles, validation policies; AI Factory provides a test FastMCP environment.

**Main success scenario:**

1. AI Engineer: defines the MCP primitive, schemas, errors, authorization requirements, validation policies, observability rules.
2. GitLab: creates a working branch for the capability implementation.
3. AI Engineer: delegates implementation to AI Engineering AI Agent.
4. AI Engineering AI Agent: retrieves documentation through LAB Context7 MCP Server, then returns a FastMCP server, custom module or ProxyClient implementation with tests to the AI Engineer.
5. GitLab: stores the working implementation revision.
6. AI Factory: starts the test MCP endpoint.
7. Data & AI Lab MCP Server: connects the test endpoint to the lab MCP federation.
8. MCP client: requests discovery for the test user-agent context.
9. Capability Auth: filters discovery according to capability mapping.
10. Data & AI Lab MCP Server: returns only authorized tools, resources, prompts to the MCP client.
11. AI Engineer: sends an authorized call through the MCP client.
12. MCP client: forwards the call to Data & AI Lab MCP Server.
13. Capability Auth: confirms the context’s permission to use the requested MCP capability.
14. Tool Guard Middleware: requests the capability’s Validations configuration from Agent Data Store.
15. Agent Data Store: returns validation chains, validator settings, execution order to Tool Guard Middleware.
16. Tool Guard Middleware: performs pre-validation, then forwards the authorized request to the MCP endpoint under development.
17. FastMCP server, custom module or ProxyClient under development: calls the target module.
18. Target module: returns the result to the MCP endpoint under development.
19. FastMCP server, custom module or ProxyClient under development: returns the result to Tool Guard Middleware.
20. Tool Guard Middleware: performs post-validation, then returns the validated result to the MCP client.
21. MCP client: returns the authorized-call result to the AI Engineer.
22. AI Engineer: sends a call with a prohibited user-agent context.
23. Capability Auth: rejects the prohibited call, then creates an audit record.
24. AI Factory: performs contract, schema, timeout, error-mapping, load tests, then returns the routing trace to the AI Engineer.
25. AI Engineer: resolves defects, then creates a merge request.
26. GitLab: stores the corrected revision, then assigns a Code Reviewer.
27. Code Reviewer: reviews the code, schemas, capability mapping, validation chain, test evidence, network permissions, then returns `approval` or `changes requested`.
28. AI Engineer: starts GitLab CI/CD after receiving `approval`.
29. GitLab CI/CD: builds and publishes the approved OCI image or MCP-endpoint package.
30. Kubernetes: deploys the approved MCP endpoint.
31. Central MCP Server: connects the endpoint to the production federation, performs control discovery and a control call, returns connection status, capability version, verification results to the AI Engineer.

**Alternative scenarios:**

1. MCP client: returns an incompatible-schema error to AI Factory.
2. GitLab CI/CD: blocks delivery of a revision with an incompatible schema.
3. Tool Guard Middleware: rejects the request after a negative pre-validation result.
4. Data & AI Lab MCP Server: returns the predefined denial to the MCP client without calling the target module.
5. Tool Guard Middleware: rejects the result after a negative post-validation result.
6. Data & AI Lab MCP Server: returns the configured safe response to the MCP client.
7. Kubernetes: returns a health-check error for the new endpoint to GitLab CI/CD.
8. Central MCP Server: retains the connection to the previous approved endpoint version.

**Postconditions:** the central MCP Server provides the new capability to authorized user-agent contexts; GitLab links the code, endpoint, schemas, capability mapping, validation configuration, tests, delivery result. The call-processing architecture is described in [C3 MCP Server](C3-MCP-Server).

### UC-11. Developing, testing, deploying a Base Skill

**Goal:** create a trusted foundational skill that defines a standard method for agents to perform a common task.

**Primary actor:** AI Engineer.

**Participants:** AI Evolution Agent, Owners of affected AI products, Code Reviewer, PostgreSQL Sandbox, Computational Services Runtime, AI Factory, central MCP Server, Data & AI Lab MCP Server, LAB PostgreSQL MCP Server, Skills MCP Server, Agent Data Store, MCP Skill Repository, Base Skill consumer agent.

**Trigger:** the AI Engineer or an AI-product owner identifies a need for a new Base Skill or an improvement to the active version.

**Preconditions:** PostgreSQL Sandbox contains an authorized project copy of Agent Data Store; the AI Engineer has defined the target task, active skill version, quality criteria, control-scenario set.

**Main success scenario:**

1. AI Engineer: provides AI Evolution Agent with the Base Skill purpose, application scope, constraints, evaluation indicators.
2. AI Evolution Agent: returns the active skill version and analysis plan to the AI Engineer.
3. AI Engineer: approves the analysis plan.
4. AI Evolution Agent: requests authorized Interaction History, Agent Memory, Knowledge Base, execution evidence, skill-usage information through the central MCP Server.
5. Central MCP Server: routes the request to Data & AI Lab MCP Server.
6. Data & AI Lab MCP Server: forwards the request to LAB PostgreSQL MCP Server.
7. LAB PostgreSQL MCP Server: reads authorized evidence from PostgreSQL Sandbox.
8. PostgreSQL Sandbox: returns the project copy of the requested data to LAB PostgreSQL MCP Server.
9. LAB PostgreSQL MCP Server: returns the evidence to AI Evolution Agent through the MCP federation.
10. AI Evolution Agent: sends a semantic-evidence-analysis request to Computational Services Runtime.
11. Computational Services Runtime: returns the inference result to AI Evolution Agent.
12. AI Evolution Agent: creates a candidate Base Skill with provenance, diff, expected effect, risks, then returns it to the AI Engineer.
13. AI Engineer: submits the candidate Base Skill to AI Factory for comparative evaluation.
14. AI Factory: executes baseline, boundary, failure scenarios, then returns a comparison with the active version to the AI Engineer.
15. AI Engineer: submits the verified revision to the Owners of affected AI products.
16. Owners of affected AI products: confirm compatibility of the candidate Base Skill with their products.
17. AI Engineer: submits the candidate Base Skill and test evidence to the Code Reviewer.
18. Code Reviewer: reviews the content and executable parts, then returns `approval` or `changes requested`.
19. AI Engineer: approves promotion of the candidate Base Skill after receiving `approval`.
20. AI Evolution Agent: sends a request to publish the approved version through the central MCP Server.
21. Skills MCP Server: writes the new version to Base Skills in the operational Agent Data Store.
22. Agent Data Store: returns the version identifier and promotion record to Skills MCP Server.
23. Skills MCP Server: performs a control read, then returns the publication result to the AI Engineer.
24. Base Skill consumer agent: requests the published version through its MCP Skill Repository.
25. MCP Skill Repository: returns the authorized Base Skill version to the consumer agent.

**Alternative scenarios:**

1. AI Evolution Agent: returns a conclusion that the evidence is insufficient for promotion to the AI Engineer.
2. AI Engineer: retains the candidate Base Skill for subsequent analysis.
3. AI Factory: returns degraded control indicators relative to the active version to the AI Engineer.
4. AI Engineer: rejects promotion of the candidate Base Skill.
5. Owners of affected AI products: return an incompatibility description to the AI Engineer.
6. AI Engineer: provides the requirements for a new revision to AI Evolution Agent.
7. Code Reviewer: returns `changes requested` when comments remain.
8. AI Evolution Agent: prepares a new revision based on the comments or proposes a rollback when production degradation is detected.

**Postconditions:** Agent Data Store contains the approved Base Skill version with provenance, evaluation, approvals, promotion history; Skills MCP Server provides it to authorized agents; the AI Engineer has the control-read result.

### UC-12. Developing, testing, deploying a Shared Skill

**Goal:** transform successful, repeatable experience from a team or group of agents into a governed shared skill for a defined scope.

**Primary actor:** AI Engineer.

**Participants:** AI Evolution Agent, Target-domain owner, Code Reviewer, PostgreSQL Sandbox, Computational Services Runtime, central MCP Server, Data & AI Lab MCP Server, LAB PostgreSQL MCP Server, AI Factory, Skills MCP Server, Agent Data Store, MCP Skill Repository, Target agent.

**Trigger:** the AI Engineer or Target-domain owner identifies a repeatable task-solving method in Interaction History and execution evidence that would benefit multiple agents or AI products.

**Preconditions:** the Target-domain owner has approved the Shared scope; PostgreSQL Sandbox contains an authorized copy of the relevant history and skills; the AI Engineer has defined reuse criteria and distribution constraints.

**Main success scenario:**

1. Target-domain owner: provides the Shared scope and experience-distribution constraints to the AI Engineer.
2. AI Engineer: provides AI Evolution Agent with the reuse criteria and consolidation task.
3. AI Evolution Agent: requests authorized Interaction History, execution evidence, active skills through the central MCP Server.
4. Central MCP Server: routes the request to Data & AI Lab MCP Server.
5. Data & AI Lab MCP Server: forwards the request to LAB PostgreSQL MCP Server.
6. LAB PostgreSQL MCP Server: reads authorized evidence from PostgreSQL Sandbox.
7. PostgreSQL Sandbox: returns the project copy of the requested data to LAB PostgreSQL MCP Server.
8. LAB PostgreSQL MCP Server: returns the evidence to AI Evolution Agent through the MCP federation.
9. AI Evolution Agent: sends a request for semantic grouping of similar executions to Computational Services Runtime.
10. Computational Services Runtime: returns the inference result to AI Evolution Agent.
11. AI Evolution Agent: creates a candidate Shared Skill with provenance, diff, applicability scope, links to source executions, then returns it to the AI Engineer.
12. AI Engineer: submits the candidate Shared Skill to AI Factory for evaluation on target-agent tasks.
13. AI Factory: executes test tasks, then returns quality, cost, robustness, non-applicability cases to the AI Engineer.
14. AI Engineer: submits the candidate and evaluation results to the Target-domain owner.
15. Target-domain owner: confirms the usage boundaries and impact on active User Skills and Base Skills.
16. AI Engineer: submits the candidate Shared Skill and test evidence to the Code Reviewer.
17. Code Reviewer: reviews the content and executable parts, then returns `approval` or `changes requested`.
18. AI Engineer: approves promotion of the candidate Shared Skill after receiving `approval`.
19. AI Evolution Agent: sends a request to publish the approved version to the central MCP Server.
20. Central MCP Server: routes the publication request to Skills MCP Server.
21. Skills MCP Server: writes the version to Shared Skills in the operational Agent Data Store with the approved visibility scope.
22. Agent Data Store: returns the version identifier and promotion record to Skills MCP Server.
23. Skills MCP Server: performs a control read, then returns the publication result to the AI Engineer.
24. Target agent: requests the published version through its MCP Skill Repository.
25. MCP Skill Repository: returns the authorized Shared Skill version to the Target agent.

**Alternative scenarios:**

1. AI Evolution Agent: proposes merging the candidate with an existing Shared Skill when duplication is detected, then returns the proposal to the AI Engineer.
2. AI Engineer: submits a proposal to change the Shared scope to the Target-domain owner.
3. Target-domain owner: approves a narrower usage scope.
4. AI Factory: returns conflicting target-agent test results to the AI Engineer.
5. AI Engineer: instructs AI Evolution Agent to split the candidate into specialized skills.
6. Code Reviewer: returns `changes requested` when comments remain.
7. AI Evolution Agent: prepares a new revision based on the comments or proposes a correction or rollback when production degradation is detected.

**Postconditions:** Agent Data Store contains the approved Shared Skill version with provenance, evaluation, approvals, visibility scope, promotion history; Skills MCP Server provides it to authorized target agents; AI Evolution Agent receives subsequent usage evidence for effect evaluation.

## Development and deployment security

### Identity and access management

The Keycloak-based Identity Provider authenticates engineers, then issues JWTs containing identity, groups, roles. L4–L7 Proxy / Gateway verifies the signature through JWKS, issuer, audience, token expiry, terminates TLS or mTLS, forwards the verified context to the target interface. User ETL, GitLab, DE Runtime, ML Factory, AI Factory, analytical tools are accessed through the single entry point described in [C3 Access Layer](C3-Access-Layer).

RBAC assigns baseline permissions to the Data Engineer, Data Scientist, MLOps Engineer, AI Engineer roles. ABAC refines the decision using the project, environment, data classification, processing purpose, resource owner, requested operation. User context accompanies the request to the target service, where native permissions apply to schemas, tables, columns, rows, indexes, documents, graph objects, buckets, prefixes, objects, topics, consumer groups.

An engineer and a specialized AI agent use distinct identities. The agent receives only capabilities simultaneously permitted for the user, agent profile, current task. The central MCP Server performs the Capability Auth check, while Data & AI Lab MCP Server routes the authorized call to a specialized MCP component. This context links each agent action to its initiator, project, capability, concrete result.

### Environment isolation and project-data protection

User ETL creates a minimized data copy for the project, then applies approved masking before writing it to a sandbox. Origin, classification, purpose of use, retention period accompany the copy throughout development. Target stores, namespaces, credentials, network policies separate projects.

Kubernetes Service Accounts, namespaces, NetworkPolicy, security contexts, ResourceQuota, requests/limits restrict network reachability, system privileges, CPU, memory, GPU consumption. Interactive notebooks, DE Runtime workloads, ClearML Tasks, test agents, n8n executions receive only assigned volumes and endpoints.

Native storage mechanisms continue to enforce fine-grained controls. Trino and PostgreSQL restrict catalogs, schemas, tables, columns, rows; ClickHouse applies grants and row policies; OpenSearch applies index-, document-, field-level permissions; Kafka applies ACLs to topics and consumer groups; MinIO applies policies to buckets, prefixes, objects; MongoDB controls actions on databases and collections. Each Neo4j Sandbox is isolated through a project instance, credentials, namespace, NetworkPolicy, persistent volume.

### Code and software supply-chain protection

GitLab stores source code, commit history, merge requests, CI/CD results, published OCI images. Protected branches and protected tags establish controlled delivery lines. Before production deployment, CI/CD verifies independent approval: another specialist reviews the code and executable artifacts under the four-eyes principle.

Each delivery links the Git revision, test results, OCI digest, configuration, target environment, smoke-check outcome. A model delivery additionally records the ClearML Task, data version, model identifier, S3 URI, manifest, checksum. For a large model, the audit record links the Model Weight Downloader Job, CephFS path, workload using the downloaded weights. Planned releases, patches, hotfixes, rollbacks retain separate identifiers and a reference to the previous approved version.

### Model-call and MCP-call protection

Engineering agents, test assistants, n8n workflows obtain base inference through Computational Services Runtime. LLM Proxy applies the assigned model profile, routing constraints, input and output guard policies. This mechanism is described in detail in [C3 Computational Services Runtime](C3-Computational-Services-Runtime).

Tool calls pass through the central MCP Server. Capability Auth verifies the mapping between the user, agent, requested capability, including discovery. Tool Guard Middleware performs the assigned pre-validation and post-validation, after which the target service applies fine-grained permissions to its objects. The federation architecture, Agent Data Store, validation chains are described in [C3 MCP Server](C3-MCP-Server).

### Secrets

The external HashiCorp Vault-based Secrets Management System stores certificates, tokens, credentials for User ETL, GitLab CI/CD, Kubernetes workloads, ClearML, S3, MCP integrations, external services. Repositories and workflows contain secret references. A value is issued to a specific CI job or Service Account for an assigned project and validity period. Separate development, testing, production contexts limit each secret’s scope.

### Logging, audit, observability

Logging and Monitoring Service receives component logs through OpenSearch Bulk API / HTTPS, then collects metrics through Prometheus scrape / HTTPS. Grafana presents the status of User ETL, Development Topics, DE Runtime, ClearML Tasks, Kubernetes Pods and Jobs, GitLab pipelines, n8n executions, MCP calls, model requests, MLOps Deployer Agent, Model Weight Downloader.

The end-to-end audit context links a user or agent, project, data source, sandbox, Git commit, CI/CD run, ClearML Task, artifact identifier, MCP capability, validation result, deployment status. This relationship makes it possible to reconstruct the origin of a change, the data and code actually used, approvals granted, delivery outcome.

## Conclusion

The Data & AI Lab establishes a unified engineering lifecycle for data, ML, AI. Project copies of production data give developers a realistic environment, while masking, isolation, fine-grained permissions preserve governed access. GitLab connects code, code review, test evidence, CI/CD. DE Runtime supports data-pipeline development, ML Factory links experiments to production models, AI Factory supports the development of agents, assistants, automations, AI Enterprises, skills, MCP components.

Human and agent-based development complement each other. The engineer remains responsible for task definition, verification, acceptance, while a specialized AI agent receives base inference and a strictly limited set of lab tools. Centralized memory, knowledge, skill data provides a foundation for observable evolution, experience reuse, governed publication of improvements.

The automated delivery boundary completes this lifecycle. Data pipelines reach production orchestration from an approved Git revision, AI-product code and workflows pass through CI/CD, model artifacts are linked to ClearML and S3, large weights reach Computational Services through Model Weight Downloader and CephFS. As a result, every production capability has a traceable relationship to its task, project data, code, tests, review, artifacts, actual deployment.

## Diagram objects

| #  | Code      | Name                                | Type               | Description                                                                                                                                                                                                                                                          | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | --------- | ----------------------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 2         | Data Source Systems (DSS) Layer     | Container          | Data delivery to the data store.                                                                                                                                                                                                                                     | External systems                                                                                                                                                                                                                                                                                                                                    |
| 2  | 2.1       | Direct-load DB DSS                  | Container          | Provide operational data for batch/incremental loading without Kafka.                                                                                                                                                                                                | MySQL, PostgreSQL, MongoDB                                                                                                                                                                                                                                                                                                                          |
| 3  | 2.2       | Direct-load API DSS                 | Container          | Provide reporting, reference for direct loading from APIs.                                                                                                                                                                                                           | REST API, HTTPS                                                                                                                                                                                                                                                                                                                                     |
| 4  | 3         | Enterprise Data, ML and AI Platform | Software System    | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities.                                                                                | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 5  | 3.1       | Metadata Layer                      | Container          | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata.                                                                                                                      | DataHub                                                                                                                                                                                                                                                                                                                                             |
| 6  | 3.1.1     | DataHub Services                    | Component          | Provides UI, API, metadata graph, ingestion, actions, search, lineage, semantic search, storage, and processing of metadata events.                                                                                                                                  | DataHub GMS, DataHub UI, DataHub Ingestion, DataHub Actions, PostgreSQL, OpenSearch, Neo4j, Kafka, GraphQL API, REST API, Embedding Provider                                                                                                                                                                                                        |
| 7  | 3.2       | Data Ingestion Layer                | Container          | Ingests data from source systems.                                                                                                                                                                                                                                    | Python, dlt, Debezium, Kafka, Snowplow, Iglu, Vector                                                                                                                                                                                                                                                                                                |
| 8  | 3.2.10    | Ingestion Topics                    | Component          | Provides guaranteed data delivery.                                                                                                                                                                                                                                   | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 9  | 3.3       | Data Landing Layer                  | Container          | Receives and stores raw tabular data.                                                                                                                                                                                                                                | MinIO/S3, Apache Iceberg, Trino, Hive Metastore                                                                                                                                                                                                                                                                                                     |
| 10 | 3.3.1     | Landing Tables                      | Component          | Store raw tabular data.                                                                                                                                                                                                                                              | Apache Iceberg, Trino, S3/MinIO, Hive Metastore                                                                                                                                                                                                                                                                                                     |
| 11 | 3.4       | Data Core Layer                     | Container          | Loads raw data from Landing, builds and stores the historized core data model in Raw Vault and Business Vault structures.                                                                                                                                            | Apache Iceberg, S3/MinIO, Hive Metastore, Trino, dbt, automate_dv, Data Vault 2.0                                                                                                                                                                                                                                                                   |
| 12 | 3.4.2     | Raw Vault                           | Component          | Stores Hub, Link, Satellite, and Reference tables.                                                                                                                                                                                                                   | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0                                                                                                                                                                                                                                                                                     |
| 13 | 3.4.3     | Business Vault                      | Component          | Stores PIT, Bridge, derived Links, calculated Satellites, status Satellites, and ClickHouse Export Tables.                                                                                                                                                           | Apache Iceberg, Trino, S3/MinIO, Hive Metastore, Data Vault 2.0                                                                                                                                                                                                                                                                                     |
| 14 | 3.5       | Data Marts Layer                    | Container          | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption.                                                                                                                            | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger                                                                                                                                                                                       |
| 15 | 3.5.4     | Analytical Data Marts               | Component          | Store business data marts.                                                                                                                                                                                                                                           | Apache Iceberg, S3/MinIO, Hive Metastore, Trino                                                                                                                                                                                                                                                                                                     |
| 16 | 3.5.10    | Stream Enrichment Processor         | Component          | Enriches events with data mart attributes.                                                                                                                                                                                                                           | Apache Flink                                                                                                                                                                                                                                                                                                                                        |
| 17 | 3.5.11    | Hot Storage                         | Component          | Stores events from Kafka and hot data from Iceberg.                                                                                                                                                                                                                  | ClickHouse, Kafka Engine, Materialized View, MergeTree, Iceberg/S3 Engine                                                                                                                                                                                                                                                                           |
| 18 | 3.5.14    | Search & RAG Store                  | Component          | Stores online profiles, search documents, RAG indexes, chunks, embeddings, metadata, graph relations, and geo indexes.                                                                                                                                               | OpenSearch, full-text search, k-NN/vector search, graph/RAG metadata, geo indexes, OpenSearch API                                                                                                                                                                                                                                                   |
| 19 | 3.5.16    | Graph Store                         | Component          | Stores interconnected 360-degree profiles of persons and organizations as a native graph structure to enable fast multi-hop relationship traversal, network analytics, and contextual data retrieval for AI agents.                                                  | Neo4j, Cypher, APOC, Graph Data Science (GDS), Node Embeddings                                                                                                                                                                                                                                                                                      |
| 20 | 3.5.17    | Secure File Store                   | Component          | Stores original and anonymized files, metadata and processing tags.                                                                                                                                                                                                  | MinIO/S3 API, bucket encryption, Vault API/HTTPS                                                                                                                                                                                                                                                                                                    |
| 21 | 3.7       | Artificial Intelligence Layer       | Container          | Provides secure production runtime for adaptive enterprise agents, AI workflows, ML/DL/LLM services, controlled MCP access, isolated execution contexts, protected session credentials, dual-context RBAC, pre-validation and post-validation chains.                | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models                                                                                                                                                                                                                                                                                    |
| 22 | 3.7.1     | Agent Data Store                    | Component          | Serves DBs: User Memory, Agent Memory, Knowledge Base, Interaction History, Session Memory, Base Skills, User Skills, Shared Skills, Capability RBAC, Validations, Evolution.                                                                                        | PostgreSQL                                                                                                                                                                                                                                                                                                                                          |
| 23 | 3.7.2     | Enterprise AI Agents Runtime        | Component          | Runs adaptive, self-learning, specialized enterprise AI agents.                                                                                                                                                                                                      | Hermes, Paperclip                                                                                                                                                                                                                                                                                                                                   |
| 24 | 3.7.3     | AI Automation Runtime               | Component          | Provides AI pipelines and automations, AI assistants embedded in business applications.                                                                                                                                                                              | n8n                                                                                                                                                                                                                                                                                                                                                 |
| 25 | 3.7.4     | MCP Server                          | Component          | Serves as a centralized federation proxy and a single entry point for enterprise agents. Manages secure agent connections, fetches hidden user/agent contexts, verifies dual RBAC, and pipes capability execution through automated pre- and post-validation chains. | FastMCP                                                                                                                                                                                                                                                                                                                                             |
| 26 | 3.7.5     | Computational Services Runtime      | Component          | Hosts, executes, proxies  ML/DL/LLM/deterministic services.                                                                                                                                                                                                          | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy                                                                                                                                                                                                                                                                                                       |
| 27 | 3.8       | Data Delivery Layer                 | Container          | Provides reverse proxy APIs, cache access and streaming topics for controlled traffic, access and data delivery to consumer systems.                                                                                                                                 | Envoy, Webdis, Kafka                                                                                                                                                                                                                                                                                                                                |
| 28 | 3.8.1     | Analytical Data Marts API           | Component          | Proxies requests to analytical marts.                                                                                                                                                                                                                                | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 29 | 3.8.3     | Streaming Delivery Topics           | Component          | Store and deliver streaming data.                                                                                                                                                                                                                                    | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 30 | 3.8.4     | Hot Marts API                       | Component          | Proxies requests to hot analytical data.                                                                                                                                                                                                                             | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 31 | 3.8.5     | Search & RAG API                    | Component          | Proxies requests to search and RAG context.                                                                                                                                                                                                                          | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 32 | 3.8.6     | Graph Marts API                     | Component          | Proxies requests to graph data.                                                                                                                                                                                                                                      | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 33 | 3.8.7     | Secure File Store API               | Component          | Proxies requests to files.                                                                                                                                                                                                                                           | Envoy                                                                                                                                                                                                                                                                                                                                               |
| 34 | 3.9       | Analytical Tools Layer              | Container          | Provides tools for dashboards, SQL, notebooks, graph analysis, search and object storage browsing.                                                                                                                                                                   | Apache Superset, CloudBeaver, JupyterHub, Neo4j Browser, OpenSearch Dashboards, OpenMaxIO Object Browser                                                                                                                                                                                                                                            |
| 35 | 3.9.2     | SQL Web Client                      | Component          | Provides browser-based SQL querying and data exploration.                                                                                                                                                                                                            | CloudBeaver                                                                                                                                                                                                                                                                                                                                         |
| 36 | 3.9.3     | Jupyter Notebooks                   | Component          | Provides notebook-based interactive analysis.                                                                                                                                                                                                                        | JupyterHub                                                                                                                                                                                                                                                                                                                                          |
| 37 | 3.9.4     | Search & RAG Web Client             | Component          | Provides search, index inspection and RAG context analysis.                                                                                                                                                                                                          | OpenSearch Dashboards                                                                                                                                                                                                                                                                                                                               |
| 38 | 3.9.5     | Graph Web Client                    | Component          | Provides graph analytics and visualization.                                                                                                                                                                                                                          | Neo4j Browser                                                                                                                                                                                                                                                                                                                                       |
| 39 | 3.9.6     | Object Storage Web Client           | Component          | Provides object storage access and operations.                                                                                                                                                                                                                       | OpenMaxIO Object Browser                                                                                                                                                                                                                                                                                                                            |
| 40 | 3.10      | Data & AI Lab                       | Container          | Provides DE/ML/AI lifecycles.                                                                                                                                                                                                                                        | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks                                                                                                                                                                                                                                                        |
| 41 | 3.10.1    | User ETL                            | Component          | Loads data from production layers into sandboxes.                                                                                                                                                                                                                    | Apache NiFi                                                                                                                                                                                                                                                                                                                                         |
| 42 | 3.10.2    | ML Factory                          | Component          | Provides the ML lifecycle.                                                                                                                                                                                                                                           | ClearML, AutoGluon, ML/DL/LLM frameworks                                                                                                                                                                                                                                                                                                            |
| 43 | 3.10.3    | AI Factory                          | Component          | Provides development and testing of AI agents, MCP prompts, resources, tools, skills, and n8n workflows.                                                                                                                                                             | n8n-io/n8n, Supabase, PrefectHQ/fastmcp, paperclipai/paperclip, nousresearch/hermes-agent, fastmcp-remote                                                                                                                                                                                                                                           |
| 44 | 3.10.4    | Sandboxes and artifacts             | Container          | Stores development data and models.                                                                                                                                                                                                                                  | MinIO/S3, Iceberg/Trino, ClickHouse, Neo4j, OpenSearch, MongoDB, Redis                                                                                                                                                                                                                                                                              |
| 45 | 3.10.4.1  | Trino Sandbox                       | Component          | Stores Trino sandbox tabular data.                                                                                                                                                                                                                                   | MinIO, Iceberg, Trino                                                                                                                                                                                                                                                                                                                               |
| 46 | 3.10.4.2  | ClickHouse Sandbox                  | Component          | Stores ClickHouse sandbox tabular data.                                                                                                                                                                                                                              | ClickHouse                                                                                                                                                                                                                                                                                                                                          |
| 47 | 3.10.4.3  | OpenSearch Sandbox                  | Component          | Stores OpenSearch sandbox indexes and documents.                                                                                                                                                                                                                     | OpenSearch                                                                                                                                                                                                                                                                                                                                          |
| 48 | 3.10.4.4  | Neo4j Sandbox                       | Component          | Stores Neo4j sandbox graphs.                                                                                                                                                                                                                                         | Neo4j                                                                                                                                                                                                                                                                                                                                               |
| 49 | 3.10.4.5  | MongoDB Sandbox                     | Component          | Stores MongoDB sandbox collections.                                                                                                                                                                                                                                  | MongoDB                                                                                                                                                                                                                                                                                                                                             |
| 50 | 3.10.4.6  | S3 Sandbox                          | Component          | Stores S3 sandbox objects.                                                                                                                                                                                                                                           | MinIO                                                                                                                                                                                                                                                                                                                                               |
| 51 | 3.10.4.7  | PostgreSQL Sandbox                  | Component          | Stores PostgreSQL sandbox tabular data.                                                                                                                                                                                                                              | PostgreSQL Sandbox                                                                                                                                                                                                                                                                                                                                  |
| 52 | 3.10.5    | Development Topics                  | Component          | Store events for development.                                                                                                                                                                                                                                        | Kafka                                                                                                                                                                                                                                                                                                                                               |
| 53 | 3.10.6    | DE Runtime                          | Component          | Provides development and testing of data pipelines.                                                                                                                                                                                                                  | Dagster, CLI Dagster MCP Server, dbt, dbt-labs/dbt-mcp, dlt, dlt-hub/dlt-mcp, fastmcp-remote                                                                                                                                                                                                                                                        |
| 54 | 3.10.7    | Gitlab                              | Component          | Store research, model, and data pipeline repositories;  provide change management, review, CI/CD configurations, and artifact publishing.                                                                                                                            | GitLab, Git,  CI/CD, Container Registry                                                                                                                                                                                                                                                                                                             |
| 55 | 3.10.8    | Data & AI Lab MCP Server            | Container          | Exposes tools, resources and prompts for working with laboratory.                                                                                                                                                                                                    | FastMCP and others                                                                                                                                                                                                                                                                                                                                  |
| 56 | 3.10.8.1  | LAB NiFi MCP Server                 | Component          | Exposes tools, resources and prompts for NiFi.                                                                                                                                                                                                                       | cloudera/NiFi-MCP-Server                                                                                                                                                                                                                                                                                                                            |
| 57 | 3.10.8.2  | LAB Kafka MCP Server                | Component          | Exposes tools, resources and prompts for Kafka.                                                                                                                                                                                                                      | confluentinc/mcp-confluent                                                                                                                                                                                                                                                                                                                          |
| 58 | 3.10.8.3  | LAB PostgreSQL MCP Server           | Component          | Exposes tools, resources and prompts for PostgreSQL.                                                                                                                                                                                                                 | crystaldba/postgres-mcp                                                                                                                                                                                                                                                                                                                             |
| 59 | 3.10.8.4  | Trino MCP Server                    | Component          | Exposes tools, resources and prompts for Trino and Iceberg.                                                                                                                                                                                                          | tuannvm/mcp-trino                                                                                                                                                                                                                                                                                                                                   |
| 60 | 3.10.8.5  | LAB ClickHouse MCP Server           | Component          | Exposes tools, resources and prompts for ClickHouse.                                                                                                                                                                                                                 | ClickHouse/mcp-clickhouse                                                                                                                                                                                                                                                                                                                           |
| 61 | 3.10.8.6  | LAB OpenSearch MCP Server           | Component          | Exposes tools, resources and prompts for OpenSearch.                                                                                                                                                                                                                 | LAB OpenSearch MCP Server                                                                                                                                                                                                                                                                                                                           |
| 62 | 3.10.8.7  | LAB Neo4j MCP Server                | Component          | Exposes tools, resources and prompts for Neo4j.                                                                                                                                                                                                                      | neo4j/mcp                                                                                                                                                                                                                                                                                                                                           |
| 63 | 3.10.8.8  | LAB MinIO MCP Server                | Component          | Exposes tools, resources and prompts for MinIO.                                                                                                                                                                                                                      | ucesys/minio-python-mcp                                                                                                                                                                                                                                                                                                                             |
| 64 | 3.10.8.9  | LAB MongoDB MCP Server              | Component          | Exposes tools, resources and prompts for MongoDB.                                                                                                                                                                                                                    | mongodb-js/mongodb-mcp-server                                                                                                                                                                                                                                                                                                                       |
| 65 | 3.10.8.10 | LAB DE Runtime MCP Client           | Component          | Exposes tools, resources and prompts for Dagster orchestration, dbt projects and dlt pipelines.                                                                                                                                                                      | FastMCP Client                                                                                                                                                                                                                                                                                                                                      |
| 66 | 3.10.8.11 | LAB ML Factory MCP Server           | Component          | Exposes tools, resources and prompts for ClearML and AutoGluon experiments and models.                                                                                                                                                                               | prassanna-ravishankar/clearml-mcp, autogluon/autogluon-assistant                                                                                                                                                                                                                                                                                    |
| 67 | 3.10.8.12 | LAB AI Factory MCP Client / Server  | Component          | Exposes tools, resources and prompts for n8n workflows, Hermes agents and AI enterprises.                                                                                                                                                                            | FastMCP Client, Wizarck/paperclip-mcp                                                                                                                                                                                                                                                                                                               |
| 68 | 3.10.8.13 | LAB GitLab MCP Client               | Component          | Proxies tools, resources and prompts from GitLab MCP Server.                                                                                                                                                                                                         | FastMCP Client                                                                                                                                                                                                                                                                                                                                      |
| 69 | 3.10.8.14 | LAB Context7 MCP Server             | Component          | Exposes tools, resources and prompts to supply the coding process with precise specifications of languages and third-party libraries.                                                                                                                                | upstash/context7                                                                                                                                                                                                                                                                                                                                    |
| 70 | 3.101.9   | Iceberg Sink                        | Component          | Writes events from Kafka to Iceberg tables.                                                                                                                                                                                                                          | Kafka, Iceberg Sink, Schema registry                                                                                                                                                                                                                                                                                                                |
| 71 | 3.11      | Orchestration Layer                 | Container          | Manages triggering, scheduling, monitoring, execution of data pipelines, dbt models, dlt pipelines, assets, jobs, sensors and orchestration code synchronization.                                                                                                    | Dagster, Kubernetes, git-sync, dbt Core, dlt, Python                                                                                                                                                                                                                                                                                                |
| 72 | 3.11.1    | Orchestrator                        | Component          | Orchestrates data platform workflows and job execution.                                                                                                                                                                                                              | Dagster                                                                                                                                                                                                                                                                                                                                             |
| 73 | 3.11.2    | Git Sync Sidecar                    | Component          | Synchronizes the orchestration repository from GitLab to the orchestrator Code Location.                                                                                                                                                                             | git-sync container, Git over HTTPS                                                                                                                                                                                                                                                                                                                  |
| 74 | 3.11.3    | Orchestration Shared Volume         | Component          | Stores the current working copy of definitions, assets, jobs, schedules, sensors, dbt models, and Python pipeline code; serves as the Code Location for Dagster.                                                                                                     | Kubernetes Volume, PVC                                                                                                                                                                                                                                                                                                                              |
| 75 | 3.12      | Access Layer                        | Container          | Provides a unified entry point to platform services and controls network access.                                                                                                                                                                                     | L4–L7 Proxy / Gateway                                                                                                                                                                                                                                                                                                                               |
| 76 | 3.12.1    | L4–L7 Proxy / Gateway               | Container          | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation.                                                                                                                                       | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT                                                                                                                                                                                                                                                                 |
| 77 | 4         | Logging and Monitoring Service      | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                                                                                                       | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 78 | 6         | Identity Provider                   | External System    | Authenticates users, uses accounts, groups, and roles from LDAP, and issues identity tokens for access to platform services.                                                                                                                                         | Keycloak                                                                                                                                                                                                                                                                                                                                            |
| 79 | 7         | Users                               | Container          | Directly or indirectly use data and artificial intelligence services.                                                                                                                                                                                                | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 80 | 7.2       | Data Engineer                       | Person             | Develops, tests, and maintains ingestion, data pipelines, dbt models, dlt loaders, and orchestration code.                                                                                                                                                           | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 81 | 7.4       | Data Scientist                      | Person             | Prepares datasets, performs EDA, experiments, feature engineering, trains and evaluates models.                                                                                                                                                                      | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 82 | 7.5       | MLOps Engineer                      | Person             | Prepares models for deployment, manages artifacts, serving endpoints, monitoring, and the ML lifecycle.                                                                                                                                                              | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 83 | 7.6       | AI Engineer                         | Person             | Develops and tests AI agents/assistents, MCP prompts, resources, tools, skills, and n8n workflows.                                                                                                                                                                   | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 84 | 17        | Secrets Management System           | External System    | Manages secrets, certificates, and credentials.                                                                                                                                                                                                                      | HashiCorp Vault                                                                                                                                                                                                                                                                                                                                     |

## Diagram relationships

| #  | Relation codes | Source code | Source object                       | Target code | Target object                  | Description                                                                                                                                                                                                                                                                  | Technology                                                                             |
| -- | -------------- | ----------- | ----------------------------------- | ----------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 1  | 5              | 3           | Enterprise Data, ML and AI Platform | 17          | Secrets Management System      | Retrieval of access secrets for platform services                                                                                                                                                                                                                            | Vault API / HTTPS                                                                      |
| 2  | 8              | 3           | Enterprise Data, ML and AI Platform | 6           | Identity Provider              | Retrieval of public keys for JWT validation                                                                                                                                                                                                                                  | JWKS / HTTPS                                                                           |
| 3  | 67, 129        | 3           | Enterprise Data, ML and AI Platform | 4           | Logging and Monitoring Service | Sending platform logs, metrics and component status                                                                                                                                                                                                                          | OpenSearch Bulk API / HTTPS, Prometheus scrape / HTTPS                                 |
| 4  | 17             | 3.1.1       | DataHub Services                    | 3.10.1      | User ETL                       | Retrieval of metadata for flows, process groups, processors, connections, ports, queues, and execution status                                                                                                                                                                | NiFi REST API / HTTPS                                                                  |
| 5  | 55             | 3.5.10      | Stream Enrichment Processor         | 3.8.3       | Streaming Delivery Topics      | Publishes enriched events                                                                                                                                                                                                                                                    | Kafka protocol / TLS                                                                   |
| 6  | 73             | 3.7.4       | MCP Server                          | 3.10.8      | Data & AI Lab MCP Server       | MCP Proxying                                                                                                                                                                                                                                                                 | MCP over HTTPS                                                                         |
| 7  | 76             | 3.8.1       | Analytical Data Marts API           | 3.5.4       | Analytical Data Marts          | Retrieval of business data, reference data, and dimensions                                                                                                                                                                                                                   | Trino Client REST API / HTTPS                                                          |
| 8  | 78             | 3.8.4       | Hot Marts API                       | 3.5.11      | Hot Storage                    | Retrieval of events, aggregates, and operational snapshots                                                                                                                                                                                                                   | ClickHouse HTTP interface / HTTPS                                                      |
| 9  | 79             | 3.8.5       | Search & RAG API                    | 3.5.14      | Search & RAG Store             | Retrieves search and RAG data                                                                                                                                                                                                                                                | OpenSearch API / HTTPS                                                                 |
| 10 | 80             | 3.8.6       | Graph Marts API                     | 3.5.16      | Graph Store                    | Retrieves graph data                                                                                                                                                                                                                                                         | Bolt / TLS                                                                             |
| 11 | 81             | 3.8.7       | Secure File Store API               | 3.5.17      | Secure File Store              | Retrieves protected objects                                                                                                                                                                                                                                                  | S3 API / HTTPS                                                                         |
| 12 | 82.1           | 3.9.2       | SQL Web Client                      | 3.10.4.1    | Trino Sandbox                  | Retrieves Trino Sandbox data                                                                                                                                                                                                                                                 | Trino JDBC / HTTPS                                                                     |
| 13 | 82.2           | 3.9.2       | SQL Web Client                      | 3.10.4.2    | ClickHouse Sandbox             | Retrieves ClickHouse Sandbox data                                                                                                                                                                                                                                            | ClickHouse JDBC / HTTPS                                                                |
| 14 | 82.3           | 3.9.3       | Jupyter Notebooks                   | 3.10.4.1    | Trino Sandbox                  | Retrieves Trino Sandbox data                                                                                                                                                                                                                                                 | Trino Client Protocol / HTTPS                                                          |
| 15 | 82.4           | 3.9.3       | Jupyter Notebooks                   | 3.10.4.2    | ClickHouse Sandbox             | Retrieves ClickHouse Sandbox data                                                                                                                                                                                                                                            | ClickHouse HTTP / HTTPS                                                                |
| 16 | 82.5           | 3.9.3       | Jupyter Notebooks                   | 3.10.4.3    | OpenSearch Sandbox             | Retrieves OpenSearch Sandbox data                                                                                                                                                                                                                                            | OpenSearch API / HTTPS                                                                 |
| 17 | 82.6           | 3.9.3       | Jupyter Notebooks                   | 3.10.4.4    | Neo4j Sandbox                  | Retrieves Neo4j Sandbox data                                                                                                                                                                                                                                                 | Bolt / TLS                                                                             |
| 18 | 82.7           | 3.9.3       | Jupyter Notebooks                   | 3.10.4.5    | MongoDB Sandbox                | Retrieves MongoDB Sandbox data                                                                                                                                                                                                                                               | MongoDB Wire Protocol / TLS                                                            |
| 19 | 82.8           | 3.9.3       | Jupyter Notebooks                   | 3.10.4.6    | S3 Sandbox                     | Retrieves S3 Sandbox data                                                                                                                                                                                                                                                    | S3 API / HTTPS                                                                         |
| 20 | 82.9           | 3.9.4       | Search & RAG Web Client             | 3.10.4.3    | OpenSearch Sandbox             | Retrieves OpenSearch Sandbox data                                                                                                                                                                                                                                            | OpenSearch API / HTTPS                                                                 |
| 21 | 82.10          | 3.9.5       | Graph Web Client                    | 3.10.4.4    | Neo4j Sandbox                  | Retrieves Neo4j Sandbox data                                                                                                                                                                                                                                                 | Bolt / TLS                                                                             |
| 22 | 82.11          | 3.9.6       | Object Storage Web Client           | 3.10.4.6    | S3 Sandbox                     | Retrieves S3 Sandbox data                                                                                                                                                                                                                                                    | S3 API / HTTPS                                                                         |
| 23 | 82.12          | 3.9.2       | SQL Web Client                      | 3.10.4.7    | PostgreSQL Sandbox             | Retrieves PostgreSQL Sandbox data                                                                                                                                                                                                                                            | PostgreSQL JDBC / TLS                                                                  |
| 24 | 84             | 3.10.1      | User ETL                            | 3.3.1       | Landing Tables                 | Extracts raw DSS data                                                                                                                                                                                                                                                        | Trino JDBC / HTTPS                                                                     |
| 25 | 85.1           | 3.10.1      | User ETL                            | 3.4.2       | Raw Vault                      | Extracts Raw Vault data                                                                                                                                                                                                                                                      | Trino JDBC / HTTPS                                                                     |
| 26 | 85.2           | 3.10.1      | User ETL                            | 3.4.3       | Business Vault                 | Extracts Business Vault data                                                                                                                                                                                                                                                 | Trino JDBC / HTTPS                                                                     |
| 27 | 86.1           | 3.10.1      | User ETL                            | 3.8.6       | Graph Marts API                | Retrieves graph data                                                                                                                                                                                                                                                         | Bolt / TLS                                                                             |
| 28 | 86.2           | 3.10.1      | User ETL                            | 3.8.7       | Secure File Store API          | Retrieves protected objects                                                                                                                                                                                                                                                  | S3 API / HTTPS                                                                         |
| 29 | 86.3           | 3.10.1      | User ETL                            | 3.8.3       | Streaming Delivery Topics      | Comsumes enriched events                                                                                                                                                                                                                                                     | Kafka protocol / TLS                                                                   |
| 30 | 86.4           | 3.10.1      | User ETL                            | 3.8.1       | Analytical Data Marts API      | Retrieves analytical data                                                                                                                                                                                                                                                    | Trino JDBC / HTTPS                                                                     |
| 31 | 86.5           | 3.10.1      | User ETL                            | 3.8.4       | Hot Marts API                  | Retrieves hot analytical data                                                                                                                                                                                                                                                | ClickHouse JDBC / HTTPS                                                                |
| 32 | 86.6           | 3.10.1      | User ETL                            | 3.8.5       | Search & RAG API               | Retrieves search and RAG data                                                                                                                                                                                                                                                | OpenSearch API / HTTPS                                                                 |
| 33 | 87.1           | 3.10.1      | User ETL                            | 3.10.4.7    | PostgreSQL Sandbox             | Loads agent & assistant data                                                                                                                                                                                                                                                 | PostgreSQL JDBC/ TLS                                                                   |
| 34 | 87.2           | 3.10.1      | User ETL                            | 3.10.4.1    | Trino Sandbox                  | Loads Trino tabular data                                                                                                                                                                                                                                                     | Trino JDBC / HTTPS                                                                     |
| 35 | 87.3           | 3.10.1      | User ETL                            | 3.10.4.2    | ClickHouse Sandbox             | Loads ClickHouse tabular data                                                                                                                                                                                                                                                | ClickHouse JDBC / HTTPS                                                                |
| 36 | 87.4           | 3.10.1      | User ETL                            | 3.10.4.3    | OpenSearch Sandbox             | Loads search and RAG data                                                                                                                                                                                                                                                    | OpenSearch API / HTTPS                                                                 |
| 37 | 87.5           | 3.10.1      | User ETL                            | 3.10.4.4    | Neo4j Sandbox                  | Loads graph data                                                                                                                                                                                                                                                             | Bolt / TLS                                                                             |
| 38 | 87.6           | 3.10.1      | User ETL                            | 3.10.4.6    | S3 Sandbox                     | Loads protected objects                                                                                                                                                                                                                                                      | S3 API / HTTPS                                                                         |
| 39 | 87.7           | 3.10.1      | User ETL                            | 3.10.4.5    | MongoDB Sandbox                | Loads datasource collections                                                                                                                                                                                                                                                 | MongoDB Wire Protocol / TLS                                                            |
| 40 | 88             | 3.10.1      | User ETL                            | 3.10.5      | Development Topics             | Publishes events                                                                                                                                                                                                                                                             | Kafka Protocol                                                                         |
| 41 | 89             | 3.10.2      | ML Factory                          | 3.10.4.6    | S3 Sandbox                     | Sending and receiving dataset versions, model artifacts                                                                                                                                                                                                                      | S3 API / HTTPS                                                                         |
| 42 | 90             | 3.7.5       | Computational Services Runtime      | 3.10.2      | ML Factory                     | Retrieves deployment and execution tasks, sends execution status                                                                                                                                                                                                             | ClearML API / HTTPS                                                                    |
| 43 | 91             | 3.10.2      | ML Factory                          | 3.10.7      | Gitlab                         | Sending and receiving training code, pipeline definitions, training  configs and container images                                                                                                                                                                            | Git over HTTPS, OCI HTTPS                                                              |
| 44 | 93             | 3.10.3      | AI Factory                          | 3.10.7      | Gitlab                         | Receiving code of agents, MCP servers, skills, tools, prompts, workflow definitions and configs; publishing validation results                                                                                                                                               | Git over HTTPS,  OCI Registry API / HTTPS,  GitLab REST API / HTTPS                    |
| 45 | 94             | 3.10.6      | DE Runtime                          | 3.10.5      | Development Topics             | Consumes and publishes events                                                                                                                                                                                                                                                | Kafka Protocol / TLS                                                                   |
| 46 | 95.1           | 3.10.6      | DE Runtime                          | 3.10.4.1    | Trino Sandbox                  | Reads and writes pipelines data                                                                                                                                                                                                                                              | Trino SQL / HTTPS                                                                      |
| 47 | 95.2           | 3.10.6      | DE Runtime                          | 3.10.4.3    | OpenSearch Sandbox             | Reads and writes pipelines data                                                                                                                                                                                                                                              | OpenSearch API / HTTPS                                                                 |
| 48 | 95.3           | 3.10.6      | DE Runtime                          | 3.10.4.4    | Neo4j Sandbox                  | Reads and writes pipelines data                                                                                                                                                                                                                                              | Bolt / TLS                                                                             |
| 49 | 95.4           | 3.10.6      | DE Runtime                          | 3.10.4.6    | S3 Sandbox                     | Reads and writes pipelines data                                                                                                                                                                                                                                              | S3 API / HTTPS                                                                         |
| 50 | 95.5           | 3.10.6      | DE Runtime                          | 3.10.4.5    | MongoDB Sandbox                | Reads and writes pipelines data                                                                                                                                                                                                                                              | MongoDB Wire Protocol / TLS                                                            |
| 51 | 96             | 3.10.7      | Gitlab                              | 3.10.6      | DE Runtime                     | CI/CD deploy of Dagster code, dbt models, dlt pipelines, service code                                                                                                                                                                                                        | Git over HTTPS                                                                         |
| 52 | 97             | 3.10.7      | Gitlab                              | 3.7.4       | MCP Server                     | CI/CD deploy of MCP server, tools, resources and prompts                                                                                                                                                                                                                     | GitLab CI/CD, Kubernetes API / HTTPS                                                   |
| 53 | 98             | 3.10.7      | Gitlab                              | 3.7.3       | AI Automation Runtime          | CI/CD deploy of configs and workflows                                                                                                                                                                                                                                        | GitLab CI/CD, n8n API / HTTPS                                                          |
| 54 | 100            | 3.10.7      | Gitlab                              | 3.11.2      | Git Sync Sidecar               | Code synchronization and assets update                                                                                                                                                                                                                                       | Git over HTTPS, REST API / HTTPS                                                       |
| 55 | 110            | 3.11.1      | Orchestrator                        | 3.1.3       | Orchestration Shared Volume    | Reading definitions, assets, jobs, schedules, sensors, dbt models, and Python pipeline code                                                                                                                                                                                  | Filesystem write / volume mount                                                        |
| 56 | 111            | 3.11.2      | Git Sync Sidecar                    | 3.1.3       | Orchestration Shared Volume    | Writing the current working copy of the orchestration repository to the orchestrator Code Location                                                                                                                                                                           | Filesystem write / volume mount                                                        |
| 57 | 118.2          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.2       | SQL Web Client                 | Sends web UI and API requests containing SQL queries and database operations, receives UI assets, query results, database metadata and operation responses                                                                                                                   | HTTPS, CloudBeaver GraphQL API / HTTPS                                                 |
| 58 | 118.3          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.3       | Jupyter Notebooks              | Sends UI, API and interactive requests, receives notebook content, execution results and session streams                                                                                                                                                                     | HTTPS, JupyterHub REST API / HTTPS, WebSocket / WSS                                    |
| 59 | 118.4          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.4       | Search & RAG Web Client        | Sends UI and API requests for search, filtering and aggregation, receives matching documents, analytical results and visualizations                                                                                                                                          | HTTPS, OpenSearch Dashboards REST API / HTTPS                                          |
| 60 | 118.5          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.5       | Graph Web Client               | Sends UI requests and Cypher queries, receives graph data, query results and visualizations                                                                                                                                                                                  | HTTPS, Neo4j Bolt / WSS                                                                |
| 61 | 118.6          | 3.12.1      | L4–L7 Proxy / Gateway               | 3.9.6       | Object Storage Web Client      | Sends UI and API requests for browsing and managing buckets and objects, receives object lists, metadata, files and operation results                                                                                                                                        | HTTPS, OpenMaxIO REST API / HTTPS                                                      |
| 62 | 119            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.2      | ML Factory                     | Requests to ClearML UI and ML Factory APIs                                                                                                                                                                                                                                   | HTTPS, REST API / HTTPS                                                                |
| 63 | 120            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.3      | AI Factory                     | Requests to n8n UI, AI chats, AI agent APIs, and MCP services                                                                                                                                                                                                                | HTTPS, WebSocket, MCP Streamable HTTP / SSE                                            |
| 64 | 121            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.7      | Gitlab                         | Requests to GitLab UI, sending and receiving code, CI/CD metadata, container images                                                                                                                                                                                          | HTTPS, Git HTTPS, Git SSH, OCI HTTPS                                                   |
| 65 | 122            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.6      | DE Runtime                     | Requests to Dagster UI, dev/test environment APIs                                                                                                                                                                                                                            | HTTPS, GraphQL API / HTTPS, REST API / HTTPS                                           |
| 66 | 123            | 3.12.1      | L4–L7 Proxy / Gateway               | 3.10.1      | User ETL                       | Requests to Apache NiFi UI and REST API                                                                                                                                                                                                                                      | HTTPS, REST API / HTTPS                                                                |
| 67 | 126            | 3.12.1      | L4–L7 Proxy / Gateway               | 6           | Identity Provider              | Retrieval of public keys for JWT validation                                                                                                                                                                                                                                  | JWKS / HTTPS                                                                           |
| 68 | 131            | 7           | Data Platform Users                 | 6           | Identity Provider              | User authentication and retrieval of identity tokens for access to platform services                                                                                                                                                                                         | OpenID Connect / HTTPS                                                                 |
| 69 | 135            | 7.2         | Data Engineer                       | 3.12.1      | L4–L7 Proxy / Gateway          | Data exchange with SQL Web Client, Graph Web Client, Object Storage Web Client GitLab, DE Environments, Dagster Control Plane, User ETL, ClickHouse UI, Schema Registry to develop and operate data pipelines, Data Engineering AI Agent for delegated data engineering work | VPN, HTTPS, WebSocket / WSS, SSH                                                       |
| 70 | 137            | 7.4         | Data Scientist                      | 3.12.1      | L4–L7 Proxy / Gateway          | Data exchange with  SQL Web Client, Graph Web Client, Object Storage Web Client, Jupyter Notebooks to analyze data and prototype models, Data Science AI Agent for delegated data science work                                                                               | VPN, HTTPS, WebSocket / WSS                                                            |
| 71 | 138            | 7.5         | MLOps Engineer                      | 3.12.1      | L4–L7 Proxy / Gateway          | Data exchange with Object Storage Web Client, ML Factory, GitLab, ML Services to train, deploy, serve, monitor models, MLOps AI Agent for delegated MLOps work                                                                                                               | VPN, HTTPS, SSH                                                                        |
| 72 | 139            | 7.6         | AI Engineer                         | 3.12.1      | L4–L7 Proxy / Gateway          | Data exchange with bject Storage Web Client, Search & RAG Web Client, GitLab, AI Automation Environments, AI Factory to develop AI agents, MCP artifacts, AI workflows, AI Engineering AI Agent for delegated AI engineering work                                            | VPN, HTTPS,  SSH                                                                       |
| 73 | C13, C18       | 3.7.5       | Computational Services Runtime      | 3.10.4.6    | S3 Sandbox                     | Downloads production model artifacts during serving deployment and downloads large production model weight                                                                                                                                                                   | S3 API / HTTPS                                                                         |
| 74 | L1             | 3.10.1      | User ETL                            | 3.2.10      | Ingestion Topics               | Reads source events                                                                                                                                                                                                                                                          | Kafka Protocol / TLS                                                                   |
| 75 | L2             | 3.101.9     | Iceberg Sink                        | 3.10.5      | Development Topics             | Consumes events                                                                                                                                                                                                                                                              | Kafka protocol / TLS                                                                   |
| 76 | L3             | 3.101.9     | Iceberg Sink                        | 3.10.4.1    | Trino Sandbox                  | Writing events                                                                                                                                                                                                                                                               | Iceberg API, S3 API / HTTPS                                                            |
| 77 | L4             | 3.10.4.2    | ClickHouse Sandbox                  | 3.10.4.1    | Trino Sandbox                  | Reading data from ClickHouse Export Tables                                                                                                                                                                                                                                   | Thrift, S3 API / HTTPS                                                                 |
| 78 | L5             | 3.10.4.2    | ClickHouse Sandbox                  | 3.10.5      | Development Topics             | Consumes events                                                                                                                                                                                                                                                              | Kafka protocol / TLS                                                                   |
| 79 | L6             | 3.10.1      | User ETL                            | 2.2         | Direct-load API DSS            | Retrieval of batch data from ads, app stores, issue tracking, HR, spreadsheets                                                                                                                                                                                               | REST API / HTTPS                                                                       |
| 80 | L7             | 3.10.1      | User ETL                            | 2.1         | Direct-load DB DSS             | Retrieval of snapshot and incremental tabular data                                                                                                                                                                                                                           | JDBC / HTTPS                                                                           |
| 81 | L8             | 3.10.1      | User ETL                            | 3.7.1       | Agent Data Store               | Retrieval of agent & assistant data                                                                                                                                                                                                                                          | PostgreSQL JDBC/ TLS                                                                   |
| 82 | L9             | 3.10.8.1    | LAB NiFi MCP Server                 | 3.10.1      | User ETL                       | Retrieves dataflow definitions, runtime state and execution results                                                                                                                                                                                                          | NiFi REST API / HTTPS                                                                  |
| 83 | L10            | 3.10.8.2    | LAB Kafka MCP Server                | 3.2.10      | Ingestion Topics               | Retrieves topics, messages, consumer group, schemas and connector state                                                                                                                                                                                                      | Kafka Protocol / TLS, Schema Registry REST API / HTTPS, Kafka Connect REST API / HTTPS |
| 84 | L11            | 3.10.8.3    | LAB PostgreSQL MCP Server           | 3.10.4.7    | PostgreSQL Sandbox             | Retrieves SQL results with schemas, tables data and metadata                                                                                                                                                                                                                 | PostgreSQL Wire Protocol protocol / TLS                                                |
| 85 | L12            | 3.10.8.4    | Trino MCP Server                    | 3.10.4.1    | Trino Sandbox                  | Retrieves SQL results with metadata and data                                                                                                                                                                                                                                 | Trino Client Protocol / HTTPS                                                          |
| 86 | L13            | 3.10.8.5    | LAB ClickHouse MCP Server           | 3.10.4.2    | ClickHouse Sandbox             | Retrieves SQL results with metadata and data                                                                                                                                                                                                                                 | ClickHouse HTTP Interface / HTTPS                                                      |
| 87 | L14            | 3.10.8.6    | LAB OpenSearch MCP Server           | 3.10.4.3    | OpenSearch Sandbox             | Retrieves Query DSL results with indexes, documents, aggregations data and metadata                                                                                                                                                                                          | OpenSearch REST API / HTTPS                                                            |
| 88 | L15            | 3.10.8.7    | LAB Neo4j MCP Server                | 3.10.4.4    | Neo4j Sandbox                  | Retrieves Cypher results with graph schema, nodes, relationships data and metadata                                                                                                                                                                                           | Bolt / TLS                                                                             |
| 89 | L16            | 3.10.8.8    | LAB MinIO MCP Server                | 3.10.4.6    | S3 Sandbox                     | Retrieves buckets, objects data and metadata                                                                                                                                                                                                                                 | S3 API / HTTPS                                                                         |
| 90 | L17            | 3.10.8.9    | LAB MongoDB MCP Server              | 3.10.4.5    | MongoDB Sandbox                | Retrieves MQL results with databases, collections, documents data and metadata                                                                                                                                                                                               | MongoDB Wire Protocol / TLS                                                            |
| 91 | L18            | 3.10.8.10   | LAB DE Runtime MCP Client           | 3.10.6      | DE Runtime                     | Retrieves tools, resources, prompts and execution data for Dagster orchestration, dbt projects and dlt pipelines                                                                                                                                                             | MCP over HTTPS                                                                         |
| 92 | L19            | 3.10.8.11   | LAB ML Factory MCP Server           | 3.10.2      | ML Factory                     | Retrieves ClearML project, experiment, metric, artifact and model data, and AutoGluon run, pipeline, evaluation and prediction results                                                                                                                                       | ClearML REST API / HTTPS, MLZero Backend API / HTTPS                                   |
| 93 | L20            | 3.10.8.12   | LAB AI Factory MCP Client / Server  | 3.10.3      | AI Factory                     | Retrieves tools, resources and prompts from n8n and Hermes MCP servers, and AI enterprise data and operation results from Paperclip                                                                                                                                          | MCP over HTTPS, Paperclip REST API / HTTPS                                             |
| 94 | L21            | 3.10.8.13   | LAB GitLab MCP Client               | 3.10.7      | Gitlab                         | Retrieves tools, resources, prompts                                                                                                                                                                                                                                          | MCP over HTTPS                                                                         |

---

<p align="center"><a href="C3-Analytical-Tools-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Orchestration-Layer">Next →</a></p>
