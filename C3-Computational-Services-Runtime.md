<p align="right"><a href="C3-Рантайм-вычислительных-сервисов">РУС</a></p>

Computational Services Runtime provides a production environment for executing ML, DL, LLM, and deterministic computations. The component supports synchronous inference, event-driven computations through Kafka, access to internal and external models, validation of LLM requests and results, and deployment of computational services in Kubernetes.

The runtime connects computation consumers to a unified set of interfaces and separates an application request from its execution method. Interactive model calls pass through LLM Proxy, event-driven requests pass through Inference Topics, and production models and computational services are deployed from ML Factory using ClearML and Kubernetes.

[![C3 — Computational Services Runtime](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/CSR-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/CSR-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/CSR-C3.svg)

## Purpose and Execution Modes

Computational Services Runtime supports three primary operating modes.

**Synchronous model inference** serves LLM, VLM, embedding, and reranking requests through Model API Server within LLM Proxy. A request passes through guardrails, routing, and adaptation to the interface of the selected internal or external provider.

**Event-driven computations** use Inference Topics in Kafka. Consumers publish request events and receive response or error events. Long-running Computational Services consume events directly, HTTP Sink forwards events to HTTP services, and Computation Job Launcher creates short-lived Kubernetes Jobs based on queue state.

**Production deployment** connects ML Factory, ClearML, GitLab, Kubernetes, artifact storage, and MLOps Deployer Agent. For compact models, the artifact is downloaded during service deployment. For large model weights, a separate Model Weight Downloader and shared persistent storage on CephFS are used.

## Technology Foundation

Technologies are selected according to the function of each processing stage.

- **Confluent REST Proxy** provides a REST interface for publishing and consuming Kafka messages. Inference REST Proxy is built on it for REST-based computation consumers. [Confluent REST Proxy documentation](https://docs.confluent.io/platform/current/kafka-rest/index.html).
- **Apache Kafka and Schema Registry** store typed request, response, error, and dead-letter events in Inference Topics. [Apache Kafka documentation](https://kafka.apache.org/documentation/) and [Schema Registry](https://docs.confluent.io/platform/current/schema-registry/index.html).
- **KEDA ScaledJob** maps Kafka consumer group lag to the number of short-lived Kubernetes Jobs. The Kafka scaler measures lag, while ScaledJob contains the template of the Job to be created. [KEDA Scaling Jobs](https://keda.sh/docs/2.20/concepts/scaling-jobs/) and [KEDA Apache Kafka scaler](https://keda.sh/docs/2.20/scalers/apache-kafka/).
- **LiteLLM Proxy** provides a unified Model API for LLMs, VLMs, embeddings, and reranking, routes calls between models, and normalizes provider interfaces. [LiteLLM AI Gateway](https://docs.litellm.ai/docs/simple_proxy) and [request-processing architecture](https://docs.litellm.ai/docs/proxy/architecture).
- **FastAPI and Uvicorn** serve Model API Server HTTP APIs and streaming output: FastAPI defines the Python API, while Uvicorn runs the application over ASGI. [FastAPI documentation](https://fastapi.tiangolo.com/) and [Uvicorn](https://uvicorn.dev/).
- **LiteLLM Guardrails and CustomGuardrail** connect validations in `pre_call`, `during_call`, and `post_call` modes. [LiteLLM Guardrails](https://docs.litellm.ai/docs/proxy/guardrails/quick_start) and [Custom Guardrail](https://docs.litellm.ai/docs/proxy/guardrails/custom_guardrail).
- **LiteLLM Router** selects a model deployment, balances requests, performs retries, applies cooldown periods, and uses fallback routes. [LiteLLM Router documentation](https://docs.litellm.ai/docs/routing).
- **Confluent HTTP Sink Connector** consumes Kafka events, invokes HTTP/HTTPS APIs, and publishes information about successful or failed execution to configured result and error topics (`reporter.*`). [HTTP Sink Connector documentation](https://docs.confluent.io/kafka-connectors/http/current/overview.html).
- **Kubernetes Pods, Deployments, and Jobs** run services, persistent online serving, and finite computations. Deployments support long-running APIs, while Jobs execute finite work to completion. [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) and [Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/).
- **ClearML** manages the ML lifecycle and records code, environment, parameters, metrics, models, and execution statuses. ClearML Agent retrieves tasks from a queue, reproduces the environment, and reports system metrics to ClearML Server. [ClearML Tasks](https://clear.ml/docs/latest/docs/fundamentals/task/) and [ClearML Agent](https://clear.ml/docs/latest/docs/clearml_agent/).
- **Kubernetes PV/PVC and CephFS CSI** provide persistent shared file storage for large model weights. [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) and [Ceph CSI](https://github.com/ceph/ceph-csi).
- **rclone** downloads large artifacts from S3-compatible storage into a mounted PVC. [rclone S3 backend documentation](https://rclone.org/s3/).

## Standard Components and Platform Extensions

Inference REST Proxy, Inference Topics, KEDA ScaledJob, Model API Server, Model Router, Provider Adapters, Confluent HTTP Sink Connector, Kubernetes, and ClearML Agent are used as standard technology mechanisms with platform-specific configuration.

Several functions are implemented as custom platform modules and services.

### Validation Policy Loader

Validation Policy Loader is a Python module within LLM Proxy implemented using LiteLLM `CustomGuardrail`, SQLAlchemy, and asyncpg. It resolves the policy for the current call, reads active input and output validation policies, validator parameters, thresholds, actions, and bindings from the Validations database, and then builds ordered chains for Guardrails. Asynchronous access to PostgreSQL is implemented through [SQLAlchemy asyncio](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html) and [asyncpg](https://magicstack.github.io/asyncpg/current/).

The module is created as a Python package with the following parts:

- a repository for reading Validations over PostgreSQL Wire Protocol/TLS;
- a policy resolver for matching the request context to a binding;
- a chain builder for ordering validators;
- a LiteLLM `CustomGuardrail` adapter for invoking the loader from guardrail hooks.

The guard class is registered in the LiteLLM configuration with the import path of the Python module and the `pre_call`, `during_call`, or `post_call` modes. The code is included in the LLM Proxy image or mounted into its container as a Python module. LiteLLM invokes the registered hook within the Model API Server process, and the hook calls Validation Policy Loader to retrieve the current validation chain.

### Custom Validators and Validation Models

Deterministic validations are implemented as Python classes or callable modules with a common input, result, and action contract. Integration validations call `guardrail services`. Validations requiring semantic assessment invoke a `validation model` through Model Router and receive a structured decision. Guardrails executes the chain elements in the order produced by Validation Policy Loader.

### Computational Services

Computational Services are a set of platform containers that perform ML, DL, LLM, and deterministic computations. Each service implements one or both execution contracts:

- REST API for synchronous invocation through HTTP Sink or Provider Adapters;
- Kafka consumer/producer for consuming computation request events and publishing response or error events.

A service is built as an OCI image, published to GitLab Container Registry, and deployed as a Kubernetes Deployment for persistent serving or as a Kubernetes Job for finite computation. The image includes the selected model runtime, application code, request and response schemas, health checks, and operational metrics export.

### MLOps Deployer Agent

MLOps Deployer Agent is a production profile of ClearML Agent with platform-specific deployment logic. It retrieves deployment and execution ClearML Tasks from ML Factory through ClearML API, converts their parameters into Kubernetes specifications, creates Deployments and Jobs through Kubernetes API, and sends execution status back to ClearML.

The profile maps ClearML Task metadata to an OCI image, model version, CPU/GPU resources, environment variables, secrets, PVC, and the selected execution mode. Kubernetes manages deployment and the lifecycle of computational workloads.

### Model Weight Downloader

Model Weight Downloader is implemented as a custom containerized handler and registered through a ClearML Task template for execution as a Kubernetes Job. The handler receives a reference to production model weights, mounts a PVC, runs rclone to read the object through S3 API, and writes the weights to Computation Artifact Storage on CephFS. MLOps Deployer Agent creates this Job through Kubernetes API before deploying a Computational Service that uses large model weights.

### Computation Job Launcher

Computation Job Launcher is implemented as a set of KEDA `ScaledJob` resources. For each computation type, the configuration contains a Kafka topic, consumer group, lag parameters, and a Kubernetes Job template. KEDA monitors the request backlog and creates the required number of Jobs. Each Job consumes an event from Inference Topics, performs the computation, and publishes a `response event` or `error event`.

## Internal Request Path in LLM Proxy

LLM Proxy is decomposed according to the model-request processing order.

1. **Model API Server** receives a request, identifies the Model API operation, and creates the LiteLLM context. FastAPI and Uvicorn serve HTTP and streaming output.
2. **Guardrails** requests the policy and ordered validation chains from Validation Policy Loader.
3. **Validation Policy Loader** reads the configuration from Validations and returns the input and output validator composition.
4. **Guardrails** executes the input validation chain. Deterministic validators run within the process, `guardrail services` are invoked through their APIs, and `validation models` are invoked through Model Router.
5. **Model Router** selects the target model deployment with regard to routing, availability, load balancing, retries, and fallbacks.
6. **Provider Adapters** converts the unified request into the selected provider’s format.
7. For an external model, Provider Adapters calls External AI Model Services through provider model API. For an internal model, the request is sent to Computational Services through Inference API/HTTPS.
8. Provider Adapters normalizes the response, and Model Router returns it to Guardrails.
9. Guardrails executes the output validation chain and passes the validated result to Model API Server.
10. Model API Server returns the response, usage metadata, data stream, or a controlled error to the consumer.

## Enriching Data with Predictions in AI Enrichment Processor

AI Enrichment Processor updates analytical data marts with the results of ML and AI computations. Dagster Runtime coordinates processing in a K8s Job, while interaction with Computational Services Runtime is implemented as an event-driven process.

1. The processor selects data for enrichment and creates a `computation request event`.
2. The event is published to a `request topic` within Inference Topics over Kafka Protocol/TLS.
3. Schema Registry provides the event schema and controls version compatibility.
4. A long-running Computational Service consumes the event directly, or Computation Job Launcher creates a short-lived Kubernetes Job based on Kafka consumer group lag.
5. The service loads the required model, performs a prediction or deterministic calculation, and creates a `response event` or `error event`.
6. The result is published to the corresponding Inference Topics topic.
7. AI Enrichment Processor consumes the `response event` and associates it with the dataset being processed.
8. The processor writes the calculated attributes to the data marts using dbt, Trino Connector, and Iceberg Sink.

Kafka decouples request creation time from computation time, while KEDA scales the number of Jobs according to actual lag. Error and dead-letter topics preserve events that require retry or investigation.

## Retrieving Embeddings and Inference for RAG Construction

Search & RAG Builder uses the synchronous Model API Server to build vector and semantic representations of documents.

1. Search & RAG Builder prepares a text or multimodal chunk and creates an embedding or model inference request.
2. The request reaches Model API Server over LiteLLM Proxy API/HTTPS.
3. Guardrails loads the applicable policy and performs input validation.
4. Model Router selects an embedding, VLM, or LLM model.
5. Provider Adapters invokes an internal Computational Service or an external model API.
6. The response is normalized and passes output validation.
7. Search & RAG Builder receives embeddings, the model response, and usage metadata.
8. The result is used to create chunks, embeddings, entities, relations, and RAG indexes in Search & RAG Store.

Metadata Layer uses the same Model API for embeddings and model inference during semantic metadata search and enrichment.

## Retrieving Predictions by External Applications through Inference REST Proxy

Inference REST Proxy provides REST access to request and response topics for applications using HTTP integration.

1. An external application sends a computation request through Access Layer over REST API/HTTPS.
2. Access Layer forwards the request to Inference REST Proxy.
3. Confluent REST Proxy publishes a `request event` to Inference Topics over Kafka Protocol/TLS.
4. A Computational Service or a KEDA-created Kubernetes Job consumes the event and performs the computation.
5. The service publishes a `response event` or `error event`.
6. Inference REST Proxy consumes the result event from Kafka.
7. The external application retrieves the result through the REST interface of the corresponding response topic.

Confluent REST Proxy provides standard producer and consumer operations over HTTP. The interaction preserves event semantics: request publication and response consumption are separate REST operations.

## Retrieving Predictions by External Applications through Inference Topics

Applications with a Kafka client use the direct event interface through Access Layer.

1. The application publishes a `computation request event` to an authorized `request topic` over Kafka Protocol/TLS.
2. Computational Services consumes the event directly or receives it through HTTP Sink.
3. When HTTP Sink is used, the connector converts the Kafka record into an HTTP request to the Computational Service API.
4. Computational Service performs the prediction and returns a response.
5. HTTP Sink writes a `result event` or `error event` to the configured result and error topics; a service with a Kafka interface publishes the event directly.
6. The application consumes the response event from the `response topic`.

HTTP Sink is used for services with an HTTP API. Short-lived Kubernetes Jobs consume events directly from Inference Topics and are created through KEDA ScaledJob.

## Retrieving Predictions and Inference by Agents and Assistants through MCP Server

MCP Server exposes predictions and computations as enterprise MCP capabilities. An agent or assistant invokes a tool, and the tool implementation selects a synchronous or event-driven Computational Services Runtime interface.

**The synchronous path** is used for interactive inference:

1. an agent or assistant invokes an MCP tool;
2. Capability Auth validates the mapping of the user and agent to the requested MCP capability, after which Tool Guard Middleware executes the input validation chain;
3. the tool sends a model inference request to Model API Server over LiteLLM Proxy API/HTTPS;
4. the request passes through Guardrails, Model Router, and Provider Adapters;
5. MCP Server receives the model response and usage metadata;
6. Tool Guard Middleware executes the output validation chain, after which the result is returned to the agent or assistant.

**The event-driven path** is used for long-running computations:

1. the MCP tool publishes a `computation request event` to Inference Topics;
2. a Computational Service or Kubernetes Job performs the computation;
3. a `response event` or `error event` returns through Kafka;
4. MCP Server receives the result and completes the tool call.

Capability Auth validates the access mapping of the user and agent to the MCP capability. Tool Guard Middleware validates the input and output of the MCP call, while Guardrails in LLM Proxy validates the model request and model response.

## Retrieving Base-Model Inference by Agents and Assistants

The base model is part of the runtime reasoning loop and is invoked directly through Model API Server.

Enterprise AI Agents Runtime sends agent base-model requests over LiteLLM Proxy API/HTTPS and receives the model response and usage metadata. Hermes uses this response to plan the next step, create an MCP call, or prepare a response to the user.

AI Automation Runtime sends requests from AI Agent nodes used by assistants and automated processes. n8n receives the normalized model response and continues process execution.

Both paths pass through the shared Guardrails, Model Router, and Provider Adapters chain. A policy in Validations maps the consumer type and model use case to the required input and output validations.

## Using Guardrails at the LLM Proxy Level

LLM Proxy guardrails are applied to model input, the call process, and the result.

### Input Guardrails

The `pre_call` mode executes the input chain before invoking the target model. Guardrails receives the policy from Validation Policy Loader and sequentially invokes deterministic validators, `guardrail services`, and `validation models`. The policy defines parameters, thresholds, and actions for each chain element.

The `during_call` mode performs validation in parallel with the model request. For a regular HTTP call, Model API Server returns the final response after the validation decision has been received. This mode reduces additional latency for validations that can run in parallel.

### Output Guardrails

The `post_call` mode applies the output validation chain to the received response. Validators return a decision, transformed result, or controlled error. The policy action can include allowing, blocking, masking, or normalizing the result.

For a regular HTTP response, the post-call hook completes validation before returning the result. For streaming output, LiteLLM’s standard `post_call` receives the assembled response after chunks have been transmitted and is used for audit. Real-time streaming-output validation is implemented through `async_post_call_streaming_iterator_hook`, which processes chunks as they arrive, or through buffering with delivery after output validation is complete. LiteLLM Content Filter also supports per-chunk processing in `during_call` mode. [Streaming hooks documentation](https://docs.litellm.ai/docs/proxy/guardrails/custom_guardrail) and [LiteLLM Content Filter](https://docs.litellm.ai/docs/proxy/guardrails/litellm_content_filter).

### Validation Using an LLM

A chain element can use a separate `validation model`. Guardrails creates a validation request and sends it to Model Router. Provider Adapters invokes the selected internal or external model, and a structured decision is returned to Guardrails. This type of validation is used for semantic classification and policies that require assessment of the meaning of a request or response.

## Proxying External and Internal Models

Model Router and Provider Adapters form a unified path to all model APIs.

1. Model Router receives the validated request and selects a model deployment.
2. Multiple deployments of the same model name participate in load balancing.
3. A retry is performed within the model group, while a fallback sends the request to the next configured model or provider.
4. Provider Adapters converts parameters into the target API format.
5. The external route calls External AI Model Services over provider model API/HTTPS.
6. The internal route calls Computational Services over Inference API/HTTPS.
7. Provider Adapters converts the response and error into the unified LiteLLM format.
8. The result returns through Model Router to Guardrails.

Internal APIs are registered in the LiteLLM configuration as model deployments with the corresponding provider adapter. Custom models and external providers operate under common routing, guardrail-application, and usage-metadata rules.

## Standard MLOps for Code and Compact Models

ML Factory implements the lifecycle of model development, training, registration, and transfer to production. ClearML manages experiments and artifacts; AutoGluon automates training and model selection for tabular, multimodal, and time-series data; ML/DL/LLM frameworks serve specialized use cases. GitLab stores code, pipeline definitions, training configurations, and OCI images, while Sandboxes and artifacts stores data and models through S3 API. [AutoGluon documentation](https://auto.gluon.ai/stable/index.html).

1. An engineer starts training in ML Factory and registers the execution as a ClearML Task.
2. ClearML records the Git revision, environment, parameters, metrics, models, and execution artifacts.
3. Code and configuration pass review and CI/CD in GitLab; the built runtime OCI image is published to GitLab Container Registry.
4. The production model version is associated with a deployment ClearML Task.
5. MLOps Deployer Agent retrieves the ClearML Task through ClearML API and prepares a Kubernetes workload specification.
6. For online serving, the agent creates a Kubernetes Deployment; for finite batch computation, it creates a Kubernetes Job.
7. The Pod pulls the OCI image from GitLab Container Registry.
8. For a compact model, an init container or the startup stage of Computational Service downloads the production model artifact from Sandboxes and artifacts over S3 API into the Pod’s local volume.
9. Computational Service starts a REST API, Kafka consumer, or finite computation.
10. MLOps Deployer Agent sends execution status to ML Factory. The ClearML Task receives logs, metrics, parameters, and the final status.

ClearML provides reproducibility of training and execution, links the model to code and configuration, maintains a queue of deployment ClearML Tasks, and tracks their state. Kubernetes allocates CPU/GPU, creates Pods, Deployments, and Jobs, mounts secrets and volumes, and maintains the required number of inference-service instances.

Operational logs from Computational Services are sent to OpenSearch, metrics and component status are collected by Prometheus, and Grafana provides monitoring dashboards. ClearML supplements this information with ML metrics, models, parameters, and ClearML Task statuses.

## Loading Large Model Weights through Model Weight Downloader

Large model weights pass through a separate preparation stage in persistent shared storage.

1. ML Factory stores production model weights in Sandboxes and artifacts and creates a deployment ClearML Task containing the model version identifier and object location.
2. MLOps Deployer Agent retrieves the ClearML Task and creates Model Weight Downloader as a Kubernetes Job.
3. The Job runs as a ClearML Task, retrieves S3 access credentials and PVC parameters from HashiCorp Vault, and mounts the Computation Artifact Storage volume.
4. rclone downloads the weights from S3-compatible storage over S3 API/HTTPS.
5. Model Weight Downloader writes the files to CephFS through the mounted PVC.
6. The Kubernetes Job completes and sends status to MLOps Deployer Agent and ClearML.
7. MLOps Deployer Agent creates an inference-service Deployment or a computation Kubernetes Job with the same PVC.
8. Computational Service reads the weights from Computation Artifact Storage over CephFS/TCP and initializes the model runtime.
9. The service begins accepting REST requests or `computation request events` from Kafka.

CephFS CSI connects the shared file system to Kubernetes PV/PVC and provides a stable path to model weights for multiple Pods. Model Weight Downloader performs the long-running transfer in a managed Kubernetes Job, while the inference service starts initialization with a prepared set of files.

## Secrets and Observability

Computational Services Runtime retrieves Kafka, S3, ClearML, Kubernetes, external-provider, and storage credentials, as well as TLS certificates, from HashiCorp Vault. Secrets are attached to computational workloads through the platform’s Kubernetes mechanism and are used by the corresponding clients at runtime.

Logging and Monitoring Service receives logs through OpenSearch Bulk API/HTTPS, collects Prometheus metrics, and displays operational state in Grafana. Observability covers LLM Proxy, Kafka consumers, KEDA Jobs, HTTP Sink, Computational Services, MLOps Deployer Agent, and Model Weight Downloader.

## Conclusion

Computational Services Runtime combines synchronous model inference, event-driven computations, and production deployment of ML/AI services. LiteLLM Proxy provides a unified path to internal and external models and applies validation policies, Kafka provides event-driven exchange, KEDA and Kubernetes scale computations, and ClearML connects development, models, deployment ClearML Tasks, and execution statuses.

Platform extensions connect through the standard integration points of the selected technologies: Validation Policy Loader and custom validators through LiteLLM CustomGuardrail, short-lived computations through KEDA ScaledJob, deployment logic through ClearML Agent and Kubernetes API, and large-weight loading through ClearML Task, Kubernetes Job, rclone, and CephFS PVC.

## Diagram Objects

| #  | Code      | Name                                | Type               | Description                                                                                                                                                                                                                                                          | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | --------- | ----------------------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 3         | Enterprise Data, ML and AI Platform | Software System    | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities.                                                                                | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2  | 3.1       | Metadata Layer                      | Container          | Manages the data catalog, lineage, ownership, schemas, domains, glossary, tags, documentation, observability, and platform governance metadata.                                                                                                                      | DataHub                                                                                                                                                                                                                                                                                                                                             |
| 3  | 3.5       | Data Marts Layer                    | Container          | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption.                                                                                                                            | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger                                                                                                                                                                                       |
| 4  | 3.5.3     | AI Enrichment Processor             | Component          | Updates data marts with AI/ML enrichment results.                                                                                                                                                                                                                    | Dagster Runtime / K8s Jobs, Python, dbt, Trino Connector, Kafka Producer, Iceberg Sink                                                                                                                                                                                                                                                              |
| 5  | 3.7       | Artificial Intelligence Layer       | Container          | Provides secure production runtime for adaptive enterprise agents, AI workflows, ML/DL/LLM services, controlled MCP access, isolated execution contexts, protected session credentials, dual-context RBAC, pre-validation and post-validation chains.                | Hermes, Paperclip, n8n, MCP, PostgreSQL, Kafka, ML/DL/LLM models                                                                                                                                                                                                                                                                                    |
| 6  | 3.7.1     | Agent Data Store                    | Container          | Serves DBs: User Memory, Agent Memory, Knowledge Base, Interaction History, Session Memory, Base Skills, User Skills, Shared Skills, Capability RBAC, Validations, Evolution.                                                                                        | PostgreSQL                                                                                                                                                                                                                                                                                                                                          |
| 7  | 3.7.1.10  | Validations                         | Component          | Stores declarative bindings of pre-execution and post-execution validation chains to MCP capabilities, including validator configuration and execution order.                                                                                                        | PostgreSQL                                                                                                                                                                                                                                                                                                                                          |
| 8  | 3.7.2     | Enterprise AI Agents Runtime        | Component          | Runs adaptive, self-learning, specialized enterprise AI agents.                                                                                                                                                                                                      | Hermes, Paperclip                                                                                                                                                                                                                                                                                                                                   |
| 9  | 3.7.3     | AI Automation Runtime               | Component          | Provides AI pipelines and automations, AI assistants embedded in business applications.                                                                                                                                                                              | n8n                                                                                                                                                                                                                                                                                                                                                 |
| 10 | 3.7.4     | MCP Server                          | Component          | Serves as a centralized federation proxy and a single entry point for enterprise agents. Manages secure agent connections, fetches hidden user/agent contexts, verifies dual RBAC, and pipes capability execution through automated pre- and post-validation chains. | FastMCP                                                                                                                                                                                                                                                                                                                                             |
| 11 | 3.7.5     | Computational Services Runtime      | Component          | Hosts, executes, proxies  ML/DL/LLM/deterministic services.                                                                                                                                                                                                          | Kafka, K8s, ML/DL/LLM runtimes, LiteLLM Proxy                                                                                                                                                                                                                                                                                                       |
| 12 | 3.7.5.1   | Inference REST Proxy                | Component          | Provides REST access to inference request and response topics for clients without native Kafka protocol.                                                                                                                                                             | Confluent REST Proxy                                                                                                                                                                                                                                                                                                                                |
| 13 | 3.7.5.2   | Inference Topics                    | Component          | Stores request, response, error and dead-letter events for computational services execution.                                                                                                                                                                         | Kafka, Schema Registry                                                                                                                                                                                                                                                                                                                              |
| 14 | 3.7.5.3   | Computation Job Launcher            | Component          | Monitors inference request backlog by Kafka topic and consumer group, starts short-lived Kubernetes jobs using deployed job templates.                                                                                                                               | KEDA ScaledJob, K8s                                                                                                                                                                                                                                                                                                                                 |
| 15 | 3.7.5.4   | LLM Proxy                           | Container          | Provides unified HTTP access to internal and external LLM, VLM, embedding and reranking models.                                                                                                                                                                      | LiteLLM Proxy                                                                                                                                                                                                                                                                                                                                       |
| 16 | 3.7.5.4.1 | Model API Server                    | Component          | Receives model requests, returns responses and streams.                                                                                                                                                                                                              | LiteLLM Proxy, FastAPI, Uvicorn                                                                                                                                                                                                                                                                                                                     |
| 17 | 3.7.5.4.2 | Validation Policy Loader            | Component          | Resolves applicable validation policies, loads validator configurations and builds ordered validation chains for Guardrails.                                                                                                                                         | LiteLLM CustomGuardrail, SQLAlchemy, asyncpg                                                                                                                                                                                                                                                                                                        |
| 18 | 3.7.5.4.3 | Guardrails                          | Component          | Validates and transforms model inputs and outputs using deterministic validators, guardrail services and validation models.                                                                                                                                          | LiteLLM Guardrails, CustomGuardrail                                                                                                                                                                                                                                                                                                                 |
| 19 | 3.7.5.4.4 | Model Router                        | Component          | Selects the target model and provider, handles load balancing, retries and fallbacks.                                                                                                                                                                                | LiteLLM Router                                                                                                                                                                                                                                                                                                                                      |
| 20 | 3.7.5.4.5 | Provider Adapters                   | Component          | Converts requests to the target model API format, normalizes responses.                                                                                                                                                                                              | LiteLLM Provider Adapters                                                                                                                                                                                                                                                                                                                           |
| 21 | 3.7.5.5   | Computational Services              | Component          | Run computations triggered by REST requests or Kafka events.                                                                                                                                                                                                         | K8s Pods, K8s Deployments, K8s Jobs, REST API, Kafka producer / consumer, ML/DL/LLM runtimes, PVC                                                                                                                                                                                                                                                   |
| 22 | 3.7.5.6   | HTTP Sink                           | Component          | Converts Kafka computation events into HTTP requests and HTTP responses into Kafka response or error events.                                                                                                                                                         | Confluent HTTP Sink Connector                                                                                                                                                                                                                                                                                                                       |
| 23 | 3.7.5.7   | Computation Artifact Storage        | Component          | Stores production computation artifacts.                                                                                                                                                                                                                             | Kubernetes PV / PVC, CephFS CSI                                                                                                                                                                                                                                                                                                                     |
| 24 | 3.7.5.8   | Model Weight Downloader             | Component          | Downloads large production model weights into persistent storage before computation workload deployment.                                                                                                                                                             | ClearML Task, K8s Job, rclone, PVC                                                                                                                                                                                                                                                                                                                  |
| 25 | 3.7.5.9   | MLOps Deployer Agent                | Component          | Executes deployment and execution tasks from the MLOps lifecycle, prepares runtime environments and starts Kubernetes workloads for model serving or computation.                                                                                                    | ClearML Agent, K8s                                                                                                                                                                                                                                                                                                                                  |
| 26 | 3.10      | Data & AI Lab                       | Container          | Provides DE/ML/AI lifecycles.                                                                                                                                                                                                                                        | NiFi, S3/MinMiIO, k8s, iceberg/Trino, ClickHouse, neo4j, Kafka, GitLab, ML/DL/LLM frameworks                                                                                                                                                                                                                                                        |
| 27 | 3.10.2    | ML Factory                          | Component          | Provides the ML lifecycle.                                                                                                                                                                                                                                           | ClearML, AutoGluon, ML/DL/LLM frameworks                                                                                                                                                                                                                                                                                                            |
| 28 | 3.10.4    | Sandboxes and artifacts             | Component          | Stores development data and models.                                                                                                                                                                                                                                  | MinIO/S3, Iceberg/Trino, ClickHouse, Neo4j, OpenSearch, MongoDB, Redis                                                                                                                                                                                                                                                                              |
| 29 | 3.10.7    | Gitlab                              | Component          | Store research, model, and data pipeline repositories;  provide change management, review, CI/CD configurations, and artifact publishing.                                                                                                                            | GitLab, Git,  CI/CD, Container Registry                                                                                                                                                                                                                                                                                                             |
| 30 | 3.12      | Access Layer                        | Container          | Provides a unified entry point to platform services and controls network access.                                                                                                                                                                                     | L4–L7 Proxy / Gateway                                                                                                                                                                                                                                                                                                                               |
| 31 | 4         | Logging and Monitoring Service      | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                                                                                                       | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 32 | 17        | Secrets Management System           | External System    | Manages secrets, certificates, and credentials.                                                                                                                                                                                                                      | HashiCorp Vault                                                                                                                                                                                                                                                                                                                                     |
| 33 | 18        | External AI Model Services          | External System    | Provide external LLM, VLM, embedding and reranking model endpoints for platform components.                                                                                                                                                                          | LLM API, VLM API, Embedding API, Reranking API                                                                                                                                                                                                                                                                                                      |

## Diagram Relationships

| #  | Relation codes | Source code | Source object                       | Target code | Target object                  | Description                                                                                                                                       | Technology                                             |
| -- | -------------- | ----------- | ----------------------------------- | ----------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| 1  | 5              | 3           | Enterprise Data, ML and AI Platform | 17          | Secrets Management System      | Retrieves Kafka, S3, ClearML, Kubernetes, external provider and storage credentials, TLS certificates                                             | Vault API / HTTPS                                      |
| 2  | 45             | 3.5.3       | AI Enrichment Processor             | 3.7.5.2     | Inference Topics               | Publishes computation request events, consumes computation response events                                                                        | Kafka protocol / TLS                                   |
| 3  | 60             | 3.5.12      | Search & RAG Builder                | 3.7.5.4.1   | Model API Server               | Sends embedding and model inference requests for RAG, receives embeddings and model responses                                                     | LiteLLM Proxy API / HTTPS                              |
| 4  | 67, 129        | 3           | Enterprise Data, ML and AI Platform | 4           | Logging and Monitoring Service | Sending platform logs, metrics and component status                                                                                               | OpenSearch Bulk API / HTTPS, Prometheus scrape / HTTPS |
| 5  | 68             | 3.7.2       | Enterprise AI Agents Runtime        | 3.7.4       | MCP Server                     | Retrieval of MCP prompts, resources and tools                                                                                                     | MCP Streamable HTTP / SSE, mTLS                        |
| 6  | 69             | 3.7.3       | AI Automation Runtime               | 3.7.4       | MCP Server                     | Retrieves MCP prompts,  resources, tools and proxied MCP capabilities                                                                             | MCP Streamable HTTP / SSE, mTLS                        |
| 7  | 74.1           | 3.7.4       | MCP Server                          | 3.7.5.2     | Inference Topics               | Publishes computation request events, consumes computation response events                                                                        | Kafka protocol / TLS                                   |
| 8  | 74.2           | 3.7.4       | MCP Server                          | 3.7.5.4.1   | Model API Server               | Sends model inference requestsfrom MCP tools, receives model responses and usage metadata                                                         | LiteLLM Proxy API / HTTPS                              |
| 9  | 75             | 3.7.5.4.5   | Provider Adapters                   | 18          | External AI Model Services     | Sends external model requests,  receives LLM, VLM, embedding and  reranking responses                                                             | Provider model APIs / HTTPS                            |
| 10 | 89             | 3.10.2      | ML Factory                          | 3.10.4      | Sandboxes and artifacts        | Sending and Receiving data and models                                                                                                             | S3 API / HTTPS                                         |
| 11 | 90             | 3.7.5.9     | MLOps Deployer Agent                | 3.10.2      | ML Factory                     | Retrieves deployment and executiontasks, sends execution status                                                                                   | ClearML API / HTTPS                                    |
| 12 | 91             | 3.10.2      | ML Factory                          | 3.10.7      | Gitlab                         | Sending and receiving training code, pipeline definitions, training  configs and container images                                                 | Git over HTTPS, OCI HTTPS                              |
| 13 | 116.1          | 3.12        | Access Layer                        | 3.7.5.1     | Inference REST Proxy           | Sends computation requests, receives computation responses                                                                                        | REST API / HTTPS                                       |
| 14 | 116.2          | 3.12        | Access Layer                        | 3.7.5.2     | Inference Topics               | Publishes computation request events, consumes computation response events                                                                        | Kafka protocol / TLS                                   |
| 15 | AI1            | 3.7.3       | AI Automation Runtime               | 3.7.5.4.1   | Model API Server               | Sends inference requests from AI Agent nodes used by  assistants, receives model responses and usage metadata                                     | LiteLLM Proxy API / HTTPS                              |
| 16 | AI2            | 3.7.2       | Enterprise AI Agents Runtime        | 3.7.5.4.1   | Model API Server               | Sends inference requests for agent base models, receives model responses and usage metadata                                                       | LiteLLM Proxy API / HTTPS                              |
| 17 | C1             | 3.1         | Metadata Layer                      | 3.7.5.4.1   | Model API Server               | Sends embedding and model inference  requests for semantic metadata search and enrichment, receives embeddings and model responses                | LiteLLM Proxy API / HTTPS                              |
| 18 | C2             | 3.7.5.1     | Inference REST Proxy                | 3.7.5.2     | Inference Topics               | Publishes computation request events, consumes computation response events                                                                        | Kafka protocol / TLS                                   |
| 19 | C3             | 3.7.5.3     | Computation Job Launcher            | 3.7.5.2     | Inference Topics               | Checks computation request backlog by topic and consumer group                                                                                    | Kafka protocol / TLS                                   |
| 20 | C4             | 3.7.5.3     | Computation Job Launcher            | 3.7.5.5     | Computational Services         | Starts short-lived computation jobs from backlog                                                                                                  | Kubernetes API / HTTPS                                 |
| 21 | C5             | 3.7.5.4.1   | Model API Server                    | 3.7.5.4.3   | Guardrails                     | Sends model requests, receives validated model responses, streams or controlled errors                                                            | LiteLLM Hooks / In-process                             |
| 22 | C6             | 3.7.5.4.2   | Validation Policy Loader            | 3.7.1.10    | Validations                    | Reads active input and output  validation policies, validator parameters, thresholds, actions and bindings                                        | PostgreSQL Wire Protocol / TLS                         |
| 23 | C7             | 3.7.5.4.3   | Guardrails                          | 3.7.5.4.2   | Validation Policy Loader       | Requests the applicable validation policy, receives validation chains, validator settings and execution order                                     | LiteLLM CustomGuardrail / In-process                   |
| 24 | C8             | 3.7.5.4.3   | Guardrails                          | 3.7.5.4.4   | Model Router                   | Sends target-model inference requests after input validation and LLM-based  validation requests, receives model responses and validation verdicts | LiteLLM Router / In-process                            |
| 25 | C9             | 3.7.5.4.4   | Model Router                        | 3.7.5.4.5   | Provider Adapters              | Sends requests for the selected model, receives normalized responses and errors                                                                   | LiteLLM Provider Interface / In-process                |
| 26 | C10            | 3.7.5.4.5   | Provider Adapters                   | 3.7.5.5     | Computational Services         | Sends internal model requests, receives LLM, VLM, embedding and reranking responses                                                               | Inference API / HTTPS                                  |
| 27 | C11            | 3.7.5.5     | Computational Services              | 3.7.5.2     | Inference Topics               | Consumes computation request events, publishes response or error events                                                                           | Kafka Protocol / TLS                                   |
| 28 | C12            | 3.7.5.5     | Computational Services              | 3.10.7      | Gitlab                         | Pulls computation service container images                                                                                                        | OCI Registry API / HTTPS                               |
| 29 | C13            | 3.7.5.5     | Computational Services              | 3.10.4      | Sandboxes and artifacts        | Downloads production model artifacts during serving deployment                                                                                    | S3 API / HTTPS                                         |
| 30 | C14            | 3.7.5.5     | Computational Services              | 3.7.5.7     | Computation Artifact Storage   | Reads large production model weights                                                                                                              | CephFS / TCP                                           |
| 31 | C15            | 3.7.5.6     | HTTP Sink                           | 3.7.5.2     | Inference Topics               | Retrieves computation request events, writes response or error events                                                                             | Kafka Protocol / TLS                                   |
| 32 | C16            | 3.7.5.6     | HTTP Sink                           | 3.7.5.5     | Computational Services         | Sends computation requests and receives computation responses                                                                                     | Computational API / HTTPS                              |
| 33 | C17            | 3.7.5.8     | Model Weight Downloader             | 3.7.5.7     | Computation Artifact Storage   | Writes large production model weights                                                                                                             | CephFS / TCP                                           |
| 34 | C18            | 3.7.5.8     | Model Weight Downloader             | 3.10.4      | Sandboxes and artifacts        | Downloads large production model weights                                                                                                          | S3 API / HTTPS                                         |
| 35 | C19            | 3.7.5.9     | MLOps Deployer Agent                | 3.7.5.8     | Model Weight Downloader        | Starts model weight download job                                                                                                                  | Kubernetes API / HTTPS                                 |
| 36 | C20            | 3.7.5.9     | MLOps Deployer Agent                | 3.7.5.5     | Computational Services         | Deploys computation workloads                                                                                                                     | Kubernetes API / HTTPS                                 |

---

<p align="center"><a href="C3-MCP-Server">← Back</a> &nbsp;|&nbsp; <a href="C3-AI-Agents-&-Assistans">Next →</a></p>

