<p align="right"><a href="C3-Логирование-и-мониторинг">РУС</a></p>

Logging and monitoring provide a unified operational view of the Data, ML and AI Platform. Logs preserve the sequence of technical events plus the execution context, while metrics show how load, latency, errors, resource utilization, component health change over time. Joint analysis of both streams makes it possible to detect a deviation, identify the affected service, verify recovery after a corrective action.

The Logging and Monitoring Service is deployed outside the platform. OpenSearch stores logs, OpenSearch Dashboards provides an interface for search and analysis, Prometheus collects and stores metrics, Grafana displays time series plus operational dashboards. The DevOps Engineer accesses Grafana and OpenSearch Dashboards directly over HTTPS.

Inside the platform, the Logging Agent collects container and worker-node logs, while the Telemetry Collector centrally processes them then sends them to the external OpenSearch instance. External Prometheus retrieves metrics through the L4–L7 Proxy / Gateway: the gateway accepts a protected request, selects the published endpoint, returns the response from the application or exporter. These routes define the boundary of the platform-managed part of the solution.

## Diagram

[![C3 Logging & Monitoring](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LOG-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LOG-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/LOG-C3.svg)

## Purpose and scope

The architecture separates observability into two streams:

- the log stream — from `stdout`, `stderr`, systemd journal to OpenSearch plus OpenSearch Dashboards;
- the metric stream — from Prometheus or OpenMetrics endpoints to Prometheus plus Grafana.

This separation reflects the nature of the data. A log record is an individual event with a timestamp plus technical context. A metric is a numeric sample associated with a metric name plus a set of labels. OpenSearch indexes, searches, aggregates documents; Prometheus stores time series plus evaluates PromQL queries.

Within this model:

- Kubernetes stores container logs on worker nodes;
- the Logging Agent collects container and node logs;
- the Telemetry Collector normalizes, enriches, buffers, batches records;
- OpenSearch stores logs, while OpenSearch Dashboards supports their investigation;
- applications plus exporters expose metrics in Prometheus or OpenMetrics format;
- the L4–L7 Proxy / Gateway publishes internal metric endpoints to external Prometheus;
- Prometheus performs periodic scrapes, stores time series, evaluates queries;
- Grafana presents the resulting metrics on operational dashboards.

The operational role shown in the diagram is the DevOps Engineer. This role uses Grafana directly for metric analysis plus OpenSearch Dashboards for log analysis. The complete component inventory plus technical relationships are provided in the tables at the end of the article.

## Logging architecture

### Log generation and local storage

App Service with Exporter plus App Service write logs to `stdout` and `stderr`. The containerd-based Container Runtime receives these streams then stores the records in Node Log Storage — local files on the Kubernetes worker node. Kubernetes stores Pod logs under `/var/log/pods`; the common mechanism is described in the [Kubernetes Logging Architecture documentation](https://kubernetes.io/docs/concepts/cluster-administration/logging/).

Node Log Storage retains records until the Logging Agent reads them. Container-log rotation limits local disk usage, while local storage absorbs brief unavailability of the next component in the chain.

The Logging Pod is deployed as a DaemonSet, so each Kubernetes Node runs one Logging Agent instance. OpenTelemetry Collector Contrib is used as the agent. Its configuration includes:

- Filelog Receiver for reading container files under `/var/log/pods` plus parsing the containerd format;
- Journald Receiver for reading operating-system, kernel, system-service logs through the sd-journal API;
- Kubernetes Attributes Processor for adding namespace, Pod, container, Deployment, worker-node attributes;
- transformation processors for unifying field names, severity levels, technical identifiers;
- Batch Processor for assembling batches;
- OTLP Exporter for sending logs to the central Telemetry Collector over TLS.

The node-agent deployment corresponds to the purpose of a [Kubernetes DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/). Collector components for Kubernetes are documented in the [OpenTelemetry documentation](https://opentelemetry.io/docs/platforms/kubernetes/collector/components/).

### Centralized processing and delivery

The Telemetry Collector is deployed as a Kubernetes Deployment. In this architecture, it handles the log stream. Its configuration connects receivers, processors, exporters in `service.pipelines.logs` plus defines the processing order for every record.

The Collector performs the following operations:

- verifies that required technical attributes are present plus correctly typed;
- standardizes service names, environments, severity levels;
- adds platform plus Kubernetes attributes;
- routes records according to environment plus log class;
- limits memory consumption, assembles batches, performs controlled retries;
- uses a sending queue plus a storage extension when unacknowledged batches must survive restarts.

The configuration sequence for `receivers`, `processors`, `exporters`, `service.pipelines` is documented in the [official OpenTelemetry Collector documentation](https://opentelemetry.io/docs/collector/configuration/).

After processing, the Telemetry Collector sends batches directly to Logs Storage through OpenSearch Bulk API / HTTPS. A bulk operation reduces the number of network calls by indexing multiple records in one request. The operation format is described in the [OpenSearch Bulk API documentation](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/).

### Log storage and analysis

OpenSearch-based Logs Storage stores incoming documents in log indexes. An index template defines mappings, settings, aliases in advance: timestamps are indexed as dates, stable identifiers plus categories as `keyword`, diagnostic messages as full-text fields.

Index State Management defines the index lifecycle plus retention period for each log class. A policy applies to indexes selected by a pattern then executes the configured transitions plus actions. The mechanism is described in the [OpenSearch Index State Management documentation](https://docs.opensearch.org/latest/im-plugin/ism/index/).

OpenSearch Dashboards-based Logs Dashboards accesses Logs Storage directly through OpenSearch API / HTTPS. The DevOps Engineer opens the interface over HTTPS, selects a time range, applies filters, receives documents, aggregations, saved views.

## Metrics monitoring architecture

### Metrics acquisition

Prometheus-based Metrics Monitoring is located in the external Logging and Monitoring Service. It uses a pull model: at the configured interval, Prometheus requests a published endpoint then stores the returned samples as time series.

The technical route passes through the L4–L7 Proxy / Gateway:

1. Prometheus establishes an mTLS connection to the Gateway then presents its client certificate.
2. The Gateway validates the certificate against the configured trusted certificate authority.
3. The Gateway matches the hostname, `GET` method, request path to the route for the target Kubernetes Service.
4. The Gateway establishes an HTTPS connection to the selected App Service with Exporter, App Metrics Exporter or Node Exporter.
5. The source returns metrics in Prometheus text exposition or OpenMetrics format.
6. The Gateway forwards the response to Prometheus.
7. Prometheus parses the response then stores the samples as time series.

Prometheus describes each target group in a `scrape_config`: `job_name`, Gateway address, `metrics_path`, scrape interval, `scrape_timeout`, `tls_config`, target labels. The syntax is defined in the [Prometheus Configuration documentation](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config).

Client-certificate validation plus the protected connection to the internal service are configured through Envoy Gateway resources plus Kubernetes Gateway API resources: [Mutual TLS](https://gateway.envoyproxy.io/docs/tasks/security/mutual-tls/), [HTTPRoute](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/), [BackendTLSPolicy](https://gateway-api.sigs.k8s.io/reference/api-types/policy/backendtlspolicy/).

### Metrics exposure options

App Service with Exporter exposes metrics from the application container. The source is either a built-in product endpoint or application code instrumented with a Prometheus client library.

Application & Exporter Pod contains two containers: App Service plus App Metrics Exporter. The exporter obtains application statistics through the interface provided by the product, converts the measurements to Prometheus or OpenMetrics format, exposes a separate endpoint. The application container plus exporter container have their own resources, health checks, startup parameters.

An exporter can also run in a standalone Deployment when it serves a separate system or a group of instances. Node Exporter runs as a DaemonSet then reads CPU, memory, filesystem, network, kernel, hardware metrics from `/proc` plus `/sys`. The purpose plus composition of node metrics are described in the [Prometheus Node Exporter guide](https://prometheus.io/docs/guides/node-exporter/).

For a custom application, metrics are implemented in the service code or in a separate adapter. Before production deployment, the team defines metric types, names, units, labels, permitted cardinality, dashboards that consume the metrics. Supported client libraries are listed in the [official Prometheus client library list](https://prometheus.io/docs/instrumenting/clientlibs/).

### Metrics presentation

Grafana-based Monitoring Dashboards accesses Metrics Monitoring directly through Prometheus API / HTTPS. Prometheus is registered in Grafana as a data source. Dashboards execute PromQL queries then present time series, distributions, states, tables.

The DevOps Engineer opens Grafana directly over HTTPS. Dashboard variables support selection of environment, namespace, service, version, Pod, time range. Data-source configuration is described in the [Grafana Prometheus data source documentation](https://grafana.com/docs/grafana/latest/datasources/prometheus/).

## Exporter registry

The exporter registry records the verified method for acquiring metrics from every platform technology. It links each metric source to a specific implementation option then identifies the artifact that must be deployed with the component.

The table contains the following columns:

- `Source` — product, service, library or infrastructure object whose metrics are collected;
- `Exporter type` — one of `Built-in`, `External`, `Requires development`;
- `Exporter name and technology (OSS)` — built-in endpoint or open-source exporter project;
- `Notes` — statistics source, version constraints, deployment option, metric scope;
- `Source URL(s)` — product documentation or repository confirming the selected solution.

| #  | Source                        | Exporter type        | Exporter name and technology (OSS)                                | Notes                                                                                                                                                                                                                     | Source URL(s)                                                                                                                                 |
| -- | ----------------------------- | -------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | Kubernetes Cluster            | External             | kubernetes/kube-state-metrics / Go; prometheus/node_exporter / Go | kube-state-metrics exports Kubernetes object-state metrics; node_exporter exports node operating-system and hardware metrics                                                                                              | https://github.com/kubernetes/kube-state-metrics<br>https://github.com/prometheus/node_exporter                                               |
| 2  | Kafka                         | External             | prometheus/jmx_exporter / Java                                    | Kafka publishes broker and controller metrics through JMX MBeans; JMX Exporter converts them to Prometheus metrics                                                                                                        | https://kafka.apache.org/41/operations/monitoring/<br>https://github.com/prometheus/jmx_exporter                                              |
| 3  | Schema Registry               | External             | prometheus/jmx_exporter / Java                                    | Schema Registry publishes application and JVM metrics through JMX MBeans                                                                                                                                                  | https://docs.confluent.io/platform/current/schema-registry/monitoring.html<br>https://github.com/prometheus/jmx_exporter                      |
| 4  | Debezium                      | External             | prometheus/jmx_exporter / Java                                    | Debezium exposes connector-specific metrics through Kafka Connect JMX MBeans                                                                                                                                              | https://debezium.io/documentation/reference/stable/operations/monitoring.html<br>https://github.com/prometheus/jmx_exporter                   |
| 5  | Kafka Connect Sink Connector  | External             | prometheus/jmx_exporter / Java                                    | Exports worker, connector and task JMX metrics                                                                                                                                                                            | https://docs.confluent.io/platform/current/connect/monitoring.html<br>https://github.com/prometheus/jmx_exporter                              |
| 6  | Envoy                         | Built-in             | Envoy Prometheus statistics endpoint / C++                        | Native Prometheus-formatted statistics are available through the Envoy administration interface                                                                                                                           | https://www.envoyproxy.io/docs/envoy/latest/operations/admin.html                                                                             |
| 7  | Snowplow Enrich               | Built-in             | Snowplow Enrich Prometheus endpoint / Scala                       | Exposes event-count and latency metrics at /metrics on the health-probe port                                                                                                                                              | https://docs.snowplow.io/docs/api-reference/enrichment-components/configuration-reference/                                                    |
| 8  | Snowplow Stream Collector     | Built-in             | Snowplow Stream Collector Prometheus endpoint / Scala             | Provides /metrics, but the corresponding configuration option has been deprecated since version 2.6.0; the selected Collector version must be checked                                                                     | https://docs.snowplow.io/docs/api-reference/stream-collector/configure/                                                                       |
| 9  | Iglu Schema Registry          | Requires development |                                                                   | The current Iglu Server configuration reference does not document a native Prometheus endpoint or a dedicated OSS exporter                                                                                                | https://docs.snowplow.io/docs/api-reference/iglu/iglu-repositories/iglu-server/reference/                                                     |
| 10 | Dagster                       | External             | dagster-prometheus / Python                                       | Official Dagster integration pushes pipeline metrics to a Prometheus Pushgateway through PrometheusResource; it is not a native Dagster scrape endpoint                                                                   | https://dagster.io/integrations/dagster-prometheus                                                                                            |
| 11 | dlt                           | Requires development |                                                                   | dlt does not provide a documented native Prometheus service endpoint; operational metrics must be added in the pipeline runtime or orchestration wrapper                                                                  | https://github.com/dlt-hub/dlt                                                                                                                |
| 12 | dbt Core                      | Requires development |                                                                   | dbt Core does not provide a documented native Prometheus runtime endpoint; run artifacts and execution statistics require a collector implemented around the dbt invocation                                               | https://docs.getdbt.com/docs/build/build-metrics-intro                                                                                        |
| 13 | DataHub                       | Built-in             | Micrometer Prometheus actuator endpoint / Java                    | DataHub exposes Prometheus metrics through its actuator endpoint; current deployments use the dedicated metrics port configured for the service                                                                           | https://docs.datahub.com/docs/advanced/monitoring                                                                                             |
| 14 | MinIO                         | Built-in             | MinIO Prometheus metrics endpoint / Go                            | Native cluster, node, bucket and resource metrics are exposed through MinIO metrics endpoints                                                                                                                             | https://docs.min.io/aistor/operations/monitoring/metrics-and-alerts/                                                                          |
| 15 | Trino                         | Built-in             | Trino OpenMetrics endpoint / Java                                 | Native authenticated OpenMetrics endpoint at /metrics                                                                                                                                                                     | https://trino.io/docs/current/admin/openmetrics.html                                                                                          |
| 16 | ClickHouse                    | Built-in             | ClickHouse Prometheus endpoint / C++                              | Native configurable Prometheus endpoint exposes server events, asynchronous metrics and profile events                                                                                                                    | https://clickhouse.com/docs/guides/use-cases/observability/self-managed-monitoring                                                            |
| 17 | Neo4j Community Edition       | External             | i-harsha-reddy/neo4j-exporter / Go                                | Neo4j Community Edition does not include the native Neo4j Prometheus endpoint; the external exporter retrieves Community Edition metrics using supported database interfaces                                              | https://github.com/i-harsha-reddy/neo4j-exporter<br>https://neo4j.com/docs/operations-manual/current/monitoring/metrics/expose/               |
| 18 | Neo4j Enterprise Edition      | Built-in             | Neo4j Prometheus endpoint / Java                                  | Native endpoint enabled with server.metrics.prometheus.enabled; this capability is marked as Enterprise Edition in the official documentation                                                                             | https://neo4j.com/docs/operations-manual/current/monitoring/metrics/expose/                                                                   |
| 19 | OpenSearch                    | External             | opensearch-project/opensearch-prometheus-exporter / Java          | Official OpenSearch plugin exposes cluster, node, shard and index metrics in Prometheus format; plugin and OpenSearch versions must match                                                                                 | https://github.com/opensearch-project/opensearch-prometheus-exporter                                                                          |
| 20 | MongoDB                       | External             | percona/mongodb_exporter / Go                                     | Exports MongoDB server, replica-set, sharding and storage-engine statistics                                                                                                                                               | https://github.com/percona/mongodb_exporter                                                                                                   |
| 21 | PostgreSQL                    | External             | prometheus-community/postgres_exporter / Go                       | Exports PostgreSQL server and database statistics through a monitoring account                                                                                                                                            | https://github.com/prometheus-community/postgres_exporter                                                                                     |
| 22 | MCP Server — FastMCP          | Requires development |                                                                   | FastMCP middleware can intercept requests and measure execution, but no native or dedicated Prometheus exporter is documented; counters and histograms must be implemented in middleware                                  | https://gofastmcp.com/servers/middleware                                                                                                      |
| 23 | DB Delivery Connector → Kafka | Requires development |                                                                   | The custom connector requires Prometheus counters, gauges and histograms to be implemented in its application code                                                                                                        | https://prometheus.io/docs/instrumenting/clientlibs/                                                                                          |
| 24 | Redis                         | External             | oliver006/redis_exporter / Go                                     | Exports Redis or Valkey server, replication, persistence and key-space metrics                                                                                                                                            | https://github.com/oliver006/redis_exporter                                                                                                   |
| 25 | Superset                      | External             | prometheus/statsd_exporter / Go                                   | Superset emits StatsD metrics; StatsD Exporter converts them into Prometheus metrics                                                                                                                                      | https://superset.apache.org/admin-docs/configuration/event-logging<br>https://github.com/prometheus/statsd_exporter                           |
| 26 | CloudBeaver                   | Requires development |                                                                   | The current official repository and product documentation do not document a native Prometheus endpoint or a dedicated OSS exporter; JVM and HTTPS availability metrics would not cover CloudBeaver application operations | https://github.com/dbeaver/cloudbeaver                                                                                                        |
| 27 | JupyterHub                    | Built-in             | JupyterHub Prometheus endpoint / Python                           | Native authenticated /metrics endpoint                                                                                                                                                                                    | https://jupyterhub.readthedocs.io/en/latest/reference/monitoring.html                                                                         |
| 28 | OpenSearch Dashboards         | External             | canonical/prometheus-opensearch-dashboards-exporter / Python      | Retrieves OpenSearch Dashboards status information and exposes it as Prometheus metrics; compatibility with the deployed version must be validated                                                                        | https://github.com/canonical/prometheus-opensearch-dashboards-exporter                                                                        |
| 29 | Neo4j Browser                 | External             | prometheus/blackbox_exporter / Go                                 | Provides only HTTPS availability, response-time and certificate checks; database metrics are collected from Neo4j itself                                                                                                  | https://github.com/prometheus/blackbox_exporter<br>https://neo4j.com/docs/browser/                                                            |
| 30 | OpenMaxIO Object Browser      | External             | prometheus/blackbox_exporter / Go                                 | Provides only HTTPS availability, response-time and certificate checks; object-storage metrics are collected from MinIO                                                                                                   | https://github.com/prometheus/blackbox_exporter<br>https://github.com/OpenMaxIO/openmaxio-object-browser                                      |
| 31 | ClearML Server                | Requires development |                                                                   | Current ClearML monitoring guidance relies on Kubernetes, database, storage and ingress metrics; no native ClearML Server application endpoint is documented                                                              | https://clear.ml/docs/latest/docs/deploying_clearml/enterprise_deploy/extra_configs/monitoring_k8s                                            |
| 32 | ClearML Serving               | Built-in             | ClearML Serving Prometheus integration / Python                   | Serving instances automatically publish request-count and latency statistics for Prometheus and support custom model-serving metrics                                                                                      | https://github.com/clearml/clearml-serving                                                                                                    |
| 33 | AutoGluon                     | Requires development |                                                                   | AutoGluon is a Python AutoML library rather than a standalone monitored service; metrics must be implemented in the training or inference runtime that hosts it                                                           | https://github.com/autogluon/autogluon                                                                                                        |
| 34 | n8n                           | Built-in             | n8n Prometheus endpoint / TypeScript                              | Native /metrics endpoint implemented with prom-client; disabled by default and enabled through n8n configuration                                                                                                          | https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics                        |
| 35 | Hermes Agent                  | Requires development |                                                                   | The current official repository does not document a native Prometheus endpoint or a dedicated OSS exporter; agent-loop, tool-call and model-call metrics must be added to the runtime                                     | https://github.com/NousResearch/hermes-agent                                                                                                  |
| 36 | Paperclip                     | Requires development |                                                                   | The current official repository does not document a native Prometheus endpoint or a dedicated OSS exporter; task, agent and orchestration metrics must be implemented in the server runtime                               | https://github.com/paperclipai/paperclip                                                                                                      |
| 37 | Python Application            | Requires development |                                                                   | Application-specific metrics must be implemented using a Prometheus client library and exposed through a scrape endpoint                                                                                                  | https://github.com/prometheus/client_python                                                                                                   |
| 38 | GitLab                        | Built-in             | GitLab Prometheus endpoints and bundled exporters / Ruby, Go      | GitLab components expose native metrics endpoints; GitLab Runner also provides a Prometheus endpoint                                                                                                                      | https://docs.gitlab.com/administration/monitoring/prometheus/<br>https://docs.gitlab.com/administration/monitoring/prometheus/gitlab_metrics/ |
| 39 | Apache NiFi                   | Built-in             | NiFi Prometheus metrics REST endpoint / Java                      | Current NiFi exposes Prometheus-formatted flow metrics through /nifi-api/flow/metrics/prometheus; secured deployments require authenticated scraping. The former PrometheusReportingTask was removed from NiFi 2.x        | https://nifi.apache.org/docs/nifi-docs/rest-api/index.html<br>https://lists.apache.org/thread/rtj018ygnwjzojlbl36ffgbcrbmvmyrz                |
| 40 | LiteLLM                       | Built-in             | LiteLLM Prometheus integration / Python                           | Native OSS integration exposes proxy, model, request, spend, latency and failure metrics when Prometheus callbacks are enabled                                                                                            | https://docs.litellm.ai/docs/proxy/prometheus                                                                                                 |

The DevOps Engineer uses the registry when onboarding a component or upgrading its version. `Built-in` means that the application exposes metrics itself. `External` identifies a separate exporter container in Application & Exporter Pod, a standalone Deployment or a DaemonSet; the registry row plus source design determine the deployment option. `Requires development` records the need to implement application metrics in the service or adapter then verify the endpoint before production release.

The selected row is converted into a set of operational artifacts: application or exporter Kubernetes manifest, Gateway route, Prometheus scrape job, label allowlist, Grafana dashboard, operating procedure. When the source or exporter is upgraded, the team revalidates version compatibility plus the exposed metric set.

## Observability contracts

### Structured log

A platform log record is created as a structured object. The baseline technical contract includes:

- `timestamp`, `observed_timestamp`, `severity`, `message`;
- `service.name`, `service.version`, `deployment.environment`;
- `k8s.cluster.name`, `k8s.namespace.name`, `k8s.node.name`, `k8s.pod.name`, `k8s.container.name`;
- `event.name`, `operation.name`, `outcome`, `error.type`, `error.code`;
- `correlation_id`; for applicable processes — `run_id`, `job_id`, `request_id` or another technical identifier.

The `message` field contains diagnostic details, while typed attributes support filtering plus aggregation. Consistent service names, environments, technical identifiers make it possible to correlate events emitted by different components.

### Metric

A metric name describes the measured quantity plus its unit. The type is selected according to the value:

- counter — a monotonically increasing number of requests, events, errors or processed records;
- gauge — the current queue depth, active-task count, pool size or resource usage;
- histogram — the distribution of duration, batch size, response latency or processing time.

Labels describe stable categories with a limited number of values: environment, service, operation, state, version, namespace. Cardinality control keeps time-series volume plus query cost predictable.

### Correlating logs and metrics

The DevOps Engineer selects the same time range in Grafana and OpenSearch Dashboards then matches service, environment, namespace, Pod, version. Metrics show the timing plus scale of a deviation, while `correlation_id`, `run_id`, other identifiers reveal the event sequence in logs. Grafana obtains time series directly from Prometheus, OpenSearch Dashboards obtains documents directly from OpenSearch; the engineer combines both query results during the investigation.

## Pipelines

### Log collection and analysis pipeline

```text
App Service with Exporter / App Service
    → Container Runtime
    → Node Log Storage
    → Logging Agent
    → Telemetry Collector
    → Logs Storage

Kubernetes Node
    → Logging Agent
    → Telemetry Collector
    → Logs Storage

Logs Dashboards
    → Logs Storage
    → Logs Dashboards
```

1. App Service with Exporter plus App Service write events to `stdout` and `stderr`.
2. Container Runtime receives the containers’ standard streams then writes them to Node Log Storage through POSIX File I/O.
3. Logging Agent continuously reads container files from Node Log Storage.
4. Logging Agent reads operating-system, kernel, system-service logs from Kubernetes Node through the sd-journal API.
5. Logging Agent parses records, adds Kubernetes attributes, sends OTLP log records to Telemetry Collector over TLS.
6. Telemetry Collector normalizes, enriches, buffers, batches the records.
7. Telemetry Collector sends a batch to Logs Storage through OpenSearch Bulk API / HTTPS.
8. Logs Storage indexes documents according to the template then applies the index lifecycle policy.
9. Logs Dashboards sends a search or aggregation query to Logs Storage through OpenSearch API / HTTPS.
10. Logs Storage evaluates the query then returns matching documents plus aggregations to Logs Dashboards.

### Metrics collection and monitoring pipeline

```text
Metrics Monitoring
    → L4–L7 Proxy / Gateway
    → App Service with Exporter / App Metrics Exporter / Node Exporter
    → L4–L7 Proxy / Gateway
    → Metrics Monitoring

Monitoring Dashboards
    → Metrics Monitoring
    → Monitoring Dashboards
```

1. Metrics Monitoring starts the next target scrape according to `scrape_config`.
2. Metrics Monitoring establishes an mTLS connection to the L4–L7 Proxy / Gateway then sends an HTTPS request.
3. The Gateway validates the client certificate, selects a route by hostname, method, path, forwards the request to the target endpoint.
4. App Service with Exporter returns built-in application metrics; alternatively, App Metrics Exporter obtains App Service statistics then returns converted metrics; alternatively, Node Exporter reads Kubernetes Node measurements from `/proc` plus `/sys` then returns node metrics.
5. The Gateway forwards the source response to Metrics Monitoring.
6. Metrics Monitoring parses the response, adds target labels, stores the samples as time series.
7. Monitoring Dashboards sends a PromQL query to Metrics Monitoring through Prometheus API / HTTPS.
8. Metrics Monitoring evaluates the query then returns the result to Monitoring Dashboards.
9. Monitoring Dashboards renders the result on a dashboard.

## Use cases

### UC-01. Configuring Prometheus and L4–L7 Proxy / Gateway for metrics collection

**Goal:** connect a platform component’s metrics endpoint to regular scraping by external Prometheus.

**Primary actor:** DevOps Engineer.

**Participants:** DevOps Engineer, Metrics Monitoring, L4–L7 Proxy / Gateway, App Service with Exporter, App Metrics Exporter or Node Exporter.

**Trigger:** a new component is ready to expose metrics, or the address, path, certificate or scrape parameters of an existing component have changed.

**Preconditions:** the metrics endpoint has been implemented plus verified; the source Kubernetes Service has been created; the Prometheus client certificate plus trusted certificates are available for mTLS plus HTTPS configuration.

**Configuration artifacts:**

- `monitoring/prometheus/prometheus.yml` — `scrape_config` for the new target group;
- `gateway/metrics/gateway.yaml` — Gateway listener;
- `gateway/metrics/client-traffic-policy.yaml` — Prometheus client-certificate validation;
- `gateway/metrics/<component>-http-route.yaml` — hostname, `GET` method, path, target Kubernetes Service;
- `gateway/metrics/<component>-backend-tls-policy.yaml` — internal endpoint certificate validation;
- Kubernetes Secret containing certificates plus trusted chains referenced by Gateway resources.

**Main scenario:**

1. **DevOps Engineer** adds a scrape job to `prometheus.yml` with the Gateway address, `metrics_path`, interval, timeout, mTLS parameters, target labels.
2. **DevOps Engineer** prepares `Gateway`, `ClientTrafficPolicy`, `HTTPRoute`, `BackendTLSPolicy` for the component endpoint.
3. **L4–L7 Proxy / Gateway** applies the listener, client-certificate validation rule, route, protected backend-connection parameters.
4. **Metrics Monitoring** loads the updated `scrape_config` then registers the new target.
5. **Metrics Monitoring** establishes an mTLS connection to the Gateway then sends a `GET` request to the configured path.
6. **L4–L7 Proxy / Gateway** validates the Prometheus certificate, matches the request against `HTTPRoute`, forwards it to the selected source over HTTPS.
7. **App Service with Exporter, App Metrics Exporter or Node Exporter** returns metrics in Prometheus or OpenMetrics format.
8. **L4–L7 Proxy / Gateway** forwards the source response to Prometheus.
9. **Metrics Monitoring** parses the response, stores the samples, marks the target as successfully scraped.
10. **DevOps Engineer** verifies target status, metric inventory, scrape duration, target-label values in Prometheus.

**Alternative scenarios:**

- **A1 — client-certificate error:**
  1. **L4–L7 Proxy / Gateway** rejects the mTLS connection when the client certificate is untrusted, expired or missing.
  2. **DevOps Engineer** corrects the certificate or trusted chain then repeats the check.
- **A2 — route error:**
  1. **L4–L7 Proxy / Gateway** returns a routing error when the hostname, method, path or Kubernetes Service does not match.
  2. **DevOps Engineer** corrects `HTTPRoute` then reapplies the configuration.
- **A3 — backend certificate error:**
  1. **L4–L7 Proxy / Gateway** rejects the backend connection when certificate validation fails.
  2. **DevOps Engineer** corrects `BackendTLSPolicy` or the endpoint certificate.
- **A4 — scrape error:**
  1. **Metrics Monitoring** marks the target as unavailable when `scrape_timeout` is exceeded or the response format is invalid.
  2. **DevOps Engineer** checks the endpoint, response size, scrape-job parameters.

**Postconditions:** Prometheus regularly receives metrics from the selected source through the Gateway; the target state plus new time series are available for queries.

### UC-02. Configuring Grafana dashboards

**Goal:** create a reproducible operational dashboard based on Prometheus metrics.

**Primary actor:** DevOps Engineer.

**Participants:** DevOps Engineer, Monitoring Dashboards, Metrics Monitoring.

**Trigger:** new metrics have appeared in Prometheus, or an existing service requires a new operational dashboard.

**Preconditions:** Prometheus stores the required time series; metric names, types, units, labels have been verified.

**Configuration artifacts:**

- `grafana/provisioning/datasources/prometheus.yaml` — Prometheus data-source definition;
- `grafana/provisioning/dashboards/provider.yaml` — file-based dashboard provider;
- `grafana/dashboards/<service>.json` — versioned dashboard;
- `grafana/alerts/<service>.yaml` — rules when states plus notifications are defined for the metrics.

#### Ready dashboards and dashboards requiring development

The registry below links metric sources to dashboards that can serve as a baseline for a production panel. `Ready` means that the project author, exporter developer or Grafana catalog already publishes a corresponding dashboard. Before loading it, the DevOps Engineer still verifies compatibility with the deployed source plus exporter versions, actual metric names, actual labels. `Requires adaptation` means that queries, variables or the panel set must be changed. `Requires development` means that no compatible ready-made dashboard has been confirmed for the metric source selected in the architecture; its JSON is created plus maintained within the platform project.

| # | Source | Dashboard(s) | URL(s) |
|---:|---|---|---|
| 1 | Kubernetes Cluster | Ready Kubernetes Mixin set; ready Node Exporter Full | [Kubernetes Mixin](https://github.com/kubernetes-monitoring/kubernetes-mixin)<br>[Node Exporter Full](https://grafana.com/grafana/dashboards/1860-node-exporter-full/) |
| 2 | Kafka | Ready Kafka Dashboard for JMX Exporter metrics; scrape-job label verification required | [Kafka Dashboard](https://grafana.com/grafana/dashboards/721-kafka/) |
| 3 | Schema Registry | Ready basic JMX Dashboard; panels require adaptation to Schema Registry metrics | [JMX Dashboard Basic](https://grafana.com/grafana/dashboards/14845-jmx-dashboard-basic/) |
| 4 | Debezium | Ready examples: general Debezium dashboard plus MySQL Connector dashboard; adaptation to deployed connectors required | [Debezium Dashboard](https://github.com/debezium/debezium-examples/blob/main/monitoring/debezium-grafana/debezium-dashboard.json)<br>[Debezium MySQL Connector Dashboard](https://github.com/debezium/debezium-examples/blob/main/monitoring/debezium-grafana/debezium-mysql-connector-dashboard.json) |
| 5 | Kafka Connect Sink Connector | Ready basic JMX Dashboard; specialized connector-level plus task-level panels require development | [JMX Dashboard Basic](https://grafana.com/grafana/dashboards/14845-jmx-dashboard-basic/) |
| 6 | Envoy | Ready Envoy Proxy Dashboard for native Prometheus metrics | [Envoy Proxy Dashboard](https://grafana.com/grafana/dashboards/6693-envoy/) |
| 7 | Snowplow Enrich | Requires development |  |
| 8 | Snowplow Stream Collector | Requires development |  |
| 9 | Iglu Schema Registry | Requires development together with the application exporter |  |
| 10 | Dagster | Requires development for metrics delivered through Prometheus Pushgateway |  |
| 11 | dlt | Requires development for application-level loading metrics |  |
| 12 | dbt Core | Requires development for run, model, test metrics |  |
| 13 | DataHub | Ready DataHub Dashboard plus JVM Dashboard; queries must be verified then adapted when required for the selected Micrometer endpoint | [DataHub Dashboard](https://github.com/datahub-project/datahub/blob/master/docker/monitoring/grafana/dashboards/datahub_dashboard.json)<br>[DataHub JVM Dashboard](https://github.com/datahub-project/datahub/blob/master/docker/monitoring/grafana/dashboards/jvm_dashboard.json) |
| 14 | MinIO | Ready official example set; compatibility with the deployed MinIO version must be verified | [MinIO Grafana Dashboards](https://github.com/minio/minio/blob/master/docs/metrics/prometheus/grafana/README.md)<br>[MinIO Dashboard JSON](https://github.com/minio/minio/blob/master/docs/metrics/prometheus/grafana/minio-dashboard.json) |
| 15 | Trino | Requires development for the selected native OpenMetrics endpoint |  |
| 16 | ClickHouse | Ready ClickHouse Mixin plus generated Grafana Dashboard | [ClickHouse Mixin](https://github.com/ClickHouse/clickhouse-mixin)<br>[ClickHouse Dashboard JSON](https://github.com/ClickHouse/clickhouse-mixin/blob/main/dashboard.json) |
| 17 | Neo4j Community Edition | Ready exporter dashboard set: overview, transactions, storage, JVM, slow queries, schema, capacity | [Neo4j Exporter](https://github.com/i-harsha-reddy/neo4j-exporter)<br>[Grafana Dashboards](https://github.com/i-harsha-reddy/neo4j-exporter/tree/main/dashboards/grafana) |
| 18 | OpenSearch | Ready OpenSearch Prometheus Exporter Mixin; compatibility with the plugin version must be verified | [OpenSearch Prometheus Exporter](https://github.com/opensearch-project/opensearch-prometheus-exporter)<br>[OpenSearch Mixin](https://github.com/opensearch-project/opensearch-prometheus-exporter/tree/mixin) |
| 19 | MongoDB | Ready MongoDB Dashboard for Percona MongoDB Exporter; exporter metric names must be verified | [MongoDB Dashboard](https://grafana.com/grafana/dashboards/16490-opstree-mongodb-dashboard/) |
| 20 | PostgreSQL | Ready Postgres Exporter Overview plus PostgreSQL Database Dashboard; compatibility with PostgreSQL plus exporter versions must be verified | [Postgres Exporter Overview](https://github.com/prometheus-community/postgres_exporter/blob/master/postgres_mixin/dashboards/postgres-overview.json)<br>[PostgreSQL Database Dashboard](https://grafana.com/grafana/dashboards/9628-postgresql-database/) |
| 21 | MCP Server — FastMCP | Requires development for MCP-call application metrics |  |
| 22 | DB Delivery Connector → Kafka | Requires development for delivery application metrics |  |
| 23 | Redis | Ready Redis Exporter Overview plus Redis Dashboard | [Redis Exporter Overview](https://github.com/oliver006/redis_exporter/blob/master/contrib/redis-mixin/dashboards/redis-overview.json)<br>[Redis Dashboard JSON](https://github.com/oliver006/redis_exporter/blob/master/contrib/grafana_prometheus_redis_dashboard.json) |
| 24 | Superset | Requires development for metrics converted by StatsD Exporter |  |
| 25 | CloudBeaver | Requires development together with the application exporter |  |
| 26 | JupyterHub | Ready JupyterHub Grafana Dashboards set; labels plus metric inventory of the deployed Helm release must be verified | [JupyterHub Grafana Dashboards](https://github.com/jupyterhub/grafana-dashboards) |
| 27 | OpenSearch Dashboards | Requires development for metrics from the selected status exporter |  |
| 28 | Neo4j Browser | Ready Prometheus Blackbox Dashboard for availability, latency, certificate expiration; application internals are not covered | [Prometheus Blackbox Dashboard](https://grafana.com/grafana/dashboards/15873-prometheus-blackbox/) |
| 29 | OpenMaxIO Object Browser | Ready Prometheus Blackbox Dashboard for availability, latency, certificate expiration; application internals are not covered | [Prometheus Blackbox Dashboard](https://grafana.com/grafana/dashboards/15873-prometheus-blackbox/) |
| 30 | ClearML Server | Requires development together with the application exporter |  |
| 31 | ClearML Serving | Ready built-in dashboard within ClearML Serving; export plus adaptation are required for the shared Grafana deployment | [ClearML Serving](https://github.com/clearml/clearml-serving)<br>[ClearML Serving — additional configuration](https://clear.ml/docs/latest/docs/clearml_serving/clearml_serving_extra/) |
| 32 | AutoGluon | Requires development for application runtime metrics |  |
| 33 | n8n | Ready Webhook Executions, Form Executions, Durable Scheduler dashboards | [n8n Observability](https://github.com/n8n-io/n8n-observability)<br>[n8n Grafana Dashboards](https://github.com/n8n-io/n8n-observability/tree/main/dashboards/grafana) |
| 34 | Hermes Agent | Requires development for agent application metrics |  |
| 35 | Paperclip | Requires development for AI Enterprise application metrics |  |
| 36 | Python Application | Requires development according to the service’s application-metric contract |  |
| 37 | GitLab | Ready archived GitLab Grafana Dashboards set; compatibility with the deployed GitLab version must be verified | [GitLab Grafana Dashboards](https://gitlab.com/gitlab-org/grafana-dashboards) |
| 38 | Apache NiFi | The published NiFi Dashboard targets PrometheusReportingTask; a new dashboard is required for the native NiFi 2.x endpoint | [NiFi Dashboard](https://grafana.com/grafana/dashboards/12375-nifi/) |
| 39 | LiteLLM | Ready LiteLLM Dashboard 1 plus Dashboard v2 for `litellm_*` metrics | [LiteLLM Grafana Dashboards](https://github.com/BerriAI/litellm/tree/main/cookbook/litellm_proxy_server/grafana_dashboard)<br>[LiteLLM Dashboard 1](https://github.com/BerriAI/litellm/tree/main/cookbook/litellm_proxy_server/grafana_dashboard/dashboard_1)<br>[LiteLLM Dashboard v2](https://github.com/BerriAI/litellm/tree/main/cookbook/litellm_proxy_server/grafana_dashboard/dashboard_v2) |

A URL in the table points to the source JSON, official dashboard-set repository or Grafana catalog entry. The DevOps Engineer saves the accepted or adapted JSON in `grafana/dashboards/<service>.json`; the external link remains the provenance reference but does not replace the platform’s versioned artifact.

**Main scenario:**

1. **DevOps Engineer** selects the registry row for the metric source then compares the referenced dashboard with the actual source version, exporter version, metric names, label set.
2. **DevOps Engineer** downloads ready JSON, adapts an existing dashboard or develops a new dashboard according to the row status.
3. **DevOps Engineer** defines operational questions, metrics, units, variables, time ranges then saves the accepted dashboard model in `grafana/dashboards/<service>.json`.
4. **DevOps Engineer** defines the Prometheus data source in `grafana/provisioning/datasources/prometheus.yaml` then connects the dashboard directory through `grafana/provisioning/dashboards/provider.yaml`.
5. **Monitoring Dashboards** loads data-source plus dashboard settings through provisioning.
6. **Monitoring Dashboards** sends dashboard PromQL queries to Metrics Monitoring through Prometheus API / HTTPS.
7. **Metrics Monitoring** evaluates the queries then returns time series, values, states.
8. **Monitoring Dashboards** applies units, legends, thresholds, variables then renders the dashboard.
9. **DevOps Engineer** verifies the dashboard over a normal interval plus a known deviation interval then saves the confirmed configuration.

**Alternative scenarios:**

- **A1 — empty result:**
  1. **Metrics Monitoring** returns an empty result when the metric name or label set does not match the actual series.
  2. **DevOps Engineer** corrects the PromQL query.
- **A2 — incorrect value representation:**
  1. **Monitoring Dashboards** shows incomparable values when the unit or aggregation is incorrect.
  2. **DevOps Engineer** corrects the calculation plus panel format.
- **A3 — provisioning error:**
  1. **Monitoring Dashboards** rejects the provisioning file when its structure is invalid.
  2. **DevOps Engineer** corrects the YAML or JSON then repeats the load.
- **A4 — incompatible ready-made dashboard:**
  1. **Monitoring Dashboards** returns PromQL errors or empty panels when the published dashboard uses different metric names or labels.
  2. **DevOps Engineer** adapts the queries plus variables to the actual metric contract then saves the modified JSON as a platform artifact.

**Postconditions:** Grafana reproducibly loads the dashboard then retrieves its data directly from Prometheus.

### UC-03. Analyzing metrics

**Goal:** determine the time, scale, technical scope of an operational deviation.

**Primary actor:** DevOps Engineer.

**Participants:** DevOps Engineer, Monitoring Dashboards, Metrics Monitoring.

**Trigger:** the engineer receives a deviation signal or performs a scheduled platform-health analysis.

**Preconditions:** Prometheus contains metrics for the investigated period; the required dashboards are published in Grafana.

**Main scenario:**

1. **DevOps Engineer** opens Monitoring Dashboards directly over HTTPS then selects the dashboard for the required service.
2. **Monitoring Dashboards** sends dashboard queries to Metrics Monitoring through Prometheus API / HTTPS.
3. **Metrics Monitoring** evaluates the PromQL expressions then returns time series plus states.
4. **Monitoring Dashboards** displays the results for the selected period.
5. **DevOps Engineer** refines the environment, namespace, service, version, Pod then narrows the time range to the deviation interval.
6. **Monitoring Dashboards** repeats the queries with the selected variable values.
7. **Metrics Monitoring** returns detailed series for the selected scope.
8. **DevOps Engineer** compares error rate, latency, load, queue depth, resource utilization then identifies the metrics that changed first.
9. **DevOps Engineer** records the time interval, affected instances, metric set for subsequent log analysis or verification of the operational action.

**Alternative scenarios:**

- **A1 — gap in a time series:**
  1. **Metrics Monitoring** returns a gap after an unsuccessful target scrape.
  2. **DevOps Engineer** checks the target state plus collection route under UC-01.
- **A2 — excessive cardinality:**
  1. **Monitoring Dashboards** displays a series with an excessive number of label combinations.
  2. **DevOps Engineer** refines the aggregation then corrects the source-label set.
- **A3 — insufficient dashboard detail:**
  1. **DevOps Engineer** runs a direct PromQL query against the source time series through Grafana Explore.

**Postconditions:** the interval, scale, affected components, metrics required to continue the investigation or verify recovery have been identified.

### UC-04. Configuring the log collection pipeline

**Goal:** provide continuous delivery of container plus node logs from Kubernetes to OpenSearch.

**Primary actor:** DevOps Engineer.

**Participants:** DevOps Engineer, Container Runtime, Node Log Storage, Logging Agent, Kubernetes Node, Telemetry Collector, Logs Storage, Logs Dashboards.

**Trigger:** a new log type appears in the platform, the record format changes, or a new cluster or environment is deployed.

**Preconditions:** applications write logs to `stdout` plus `stderr`; worker nodes use containerd plus systemd journal; the Telemetry Collector can establish an HTTPS connection to Logs Storage.

**Configuration artifacts:**

- `otel/logging-agent/config.yaml` — Filelog Receiver, Journald Receiver, processors, OTLP Exporter;
- `otel/logging-agent/daemonset.yaml` — DaemonSet, read-only mounts for `/var/log/pods` plus systemd journal, reference to the agent configuration;
- `otel/telemetry-collector/config.yaml` — OTLP Receiver, processors, queue, Batch Processor, OpenSearch Exporter;
- `otel/telemetry-collector/deployment.yaml` — central Collector Deployment;
- `opensearch/index-template.json` — log mappings, settings, aliases;
- `opensearch/ism-policy.json` — index lifecycle.

**Main scenario:**

1. **DevOps Engineer** defines the index template plus lifecycle policy for the new log class.
2. **Logs Storage** registers the template plus policy then applies them to matching indexes.
3. **DevOps Engineer** configures Filelog Receiver, Journald Receiver, Kubernetes Attributes Processor, Batch Processor, OTLP Exporter in `otel/logging-agent/config.yaml`.
4. **DevOps Engineer** configures OTLP Receiver, processor sequence, sending queue, batching, OpenSearch Exporter in `otel/telemetry-collector/config.yaml`.
5. **Logging Agent** loads the configuration on every Kubernetes Node then begins watching the specified files plus systemd journal.
6. **Telemetry Collector** loads the central configuration then opens the OTLP endpoint for node agents.
7. **Container Runtime** receives application records from `stdout` plus `stderr` then stores them in Node Log Storage.
8. **Logging Agent** reads new container records from Node Log Storage plus node records from systemd journal.
9. **Logging Agent** parses records, adds Kubernetes attributes, creates OTLP log records, sends them to Telemetry Collector over TLS.
10. **Telemetry Collector** validates plus normalizes technical attributes, assembles batches, places them in the sending queue.
11. **Telemetry Collector** sends batches to Logs Storage through OpenSearch Bulk API / HTTPS.
12. **Logs Storage** indexes documents according to the registered template.
13. **DevOps Engineer** opens Logs Dashboards directly over HTTPS then performs a control search by service name, Pod, time interval.
14. **Logs Dashboards** sends the control query to Logs Storage through OpenSearch API / HTTPS.
15. **Logs Storage** returns matching documents plus aggregations to Logs Dashboards.

**Alternative scenarios:**

- **A1 — node-log read error:**
  1. **Logging Agent** records a file or journal read error caused by an invalid mount or file access.
  2. **DevOps Engineer** corrects `daemonset.yaml` then redeploys the Logging Pod.
- **A2 — temporary Telemetry Collector unavailability:**
  1. **Logging Agent** queues records then retries delivery according to the OTLP Exporter settings.
- **A3 — incompatible record format:**
  1. **Telemetry Collector** rejects a record whose required field has an incompatible format.
  2. **DevOps Engineer** corrects the parser or processor then verifies the stream with a control record.
- **A4 — temporary Logs Storage unavailability:**
  1. **Telemetry Collector** retains the batch in the queue then retries the Bulk request according to the configured policy.
- **A5 — mapping conflict:**
  1. **Logs Storage** rejects a document whose field type conflicts with the mapping.
  2. **DevOps Engineer** corrects the field transformation or the next index template then repeats the control delivery.

**Postconditions:** container plus node logs reach OpenSearch with the required technical attributes then can be found through OpenSearch Dashboards.

### UC-05. Configuring OpenSearch Dashboards

**Goal:** prepare a log search plus analysis interface for operational work.

**Primary actor:** DevOps Engineer.

**Participants:** DevOps Engineer, Logs Dashboards, Logs Storage.

**Trigger:** a new log class appears in OpenSearch, or a new search or aggregated view is required.

**Preconditions:** Logs Storage contains documents of the required class; mappings plus aliases have been published.

**Configuration artifacts:**

- `opensearch-dashboards/opensearch_dashboards.yml` — Logs Storage address plus interface connection parameters;
- `opensearch-dashboards/saved-objects/log-analysis.ndjson` — data views, saved queries, visualizations, dashboards;
- `opensearch/index-template.json` — field types used by filters plus aggregations.

**Main scenario:**

1. **DevOps Engineer** defines the data view, time field, required filters, groupings, views for the new log class.
2. **DevOps Engineer** saves connection settings in `opensearch_dashboards.yml` plus saved objects in `log-analysis.ndjson`.
3. **Logs Dashboards** loads the configuration then imports data views, queries, visualizations, dashboards.
4. **Logs Dashboards** requests the field list plus a control sample from Logs Storage through OpenSearch API / HTTPS.
5. **Logs Storage** returns mappings, documents, aggregation results.
6. **Logs Dashboards** builds a control view from the specified fields.
7. **DevOps Engineer** verifies the timeline, filters, aggregations, document drill-down, saved search.

**Alternative scenarios:**

- **A1 — missing index:**
  1. **Logs Dashboards** cannot find the alias or index specified in the data view.
  2. **DevOps Engineer** corrects the data-view pattern or alias.
- **A2 — incompatible field type:**
  1. **Logs Storage** rejects an aggregation against a field with an unsuitable mapping.
  2. **DevOps Engineer** selects a typed field or corrects the next index template.
- **A3 — incompatible saved object:**
  1. **Logs Dashboards** rejects a saved object exported from another version.
  2. **DevOps Engineer** exports the object in the format of the deployed version then repeats the import.

**Postconditions:** OpenSearch Dashboards provides verified data views, saved queries, dashboards for the specified log class.

### UC-06. Searching and analyzing logs

**Goal:** reconstruct the sequence of technical events then localize the source of a deviation.

**Primary actor:** DevOps Engineer.

**Participants:** DevOps Engineer, Logs Dashboards, Logs Storage, Monitoring Dashboards, Metrics Monitoring.

**Trigger:** metric analysis, an error message or a scheduled check identifies an interval that requires log investigation.

**Preconditions:** OpenSearch contains logs for the investigated period; OpenSearch Dashboards contains a data view for the required record class.

**Main scenario:**

1. **DevOps Engineer** opens Logs Dashboards directly over HTTPS then specifies the time range, environment, service name.
2. **Logs Dashboards** sends a search query to Logs Storage through OpenSearch API / HTTPS.
3. **Logs Storage** applies filters, performs search plus aggregations, returns the result.
4. **Logs Dashboards** displays the temporal distribution, event groups, matching documents.
5. **DevOps Engineer** selects `correlation_id`, `run_id`, Pod, version or error code then refines the query.
6. **Logs Dashboards** sends the refined query to Logs Storage.
7. **Logs Storage** returns the sequence of related events.
8. **DevOps Engineer** opens Monitoring Dashboards directly over HTTPS then selects the same time range plus technical scope.
9. **Monitoring Dashboards** sends PromQL queries to Metrics Monitoring.
10. **Metrics Monitoring** returns time series for the selected interval.
11. **Monitoring Dashboards** displays metrics around the temporal boundaries of the investigated event.
12. **DevOps Engineer** correlates the log sequence with metric changes then records the source, scale, temporal boundaries of the deviation.

**Alternative scenarios:**

- **A1 — overly broad result set:**
  1. **Logs Storage** returns a result set containing several unrelated event sequences.
  2. **DevOps Engineer** adds a filter by namespace, Pod, operation, outcome or technical identifier.
- **A2 — no documents found:**
  1. **Logs Storage** returns an empty result for the specified interval.
  2. **DevOps Engineer** checks the time zone, alias, log class, pipeline state under UC-04.
- **A3 — instance replacement:**
  1. **DevOps Engineer** runs separate queries for every Pod or version active during the investigated interval.

**Postconditions:** a verified event sequence has been reconstructed plus the technical context of the deviation has been identified.

## Platform route security

Protection applies to connections plus filesystem access used by components deployed inside the platform.

### Metrics route

External Prometheus accesses platform metric endpoints through the L4–L7 Proxy / Gateway. The Gateway validates the Prometheus client certificate while establishing the mTLS connection. `HTTPRoute` limits the published address to a specific hostname, method, path, while `BackendTLSPolicy` configures certificate validation for the internal HTTPS service. Certificates plus trusted chains used by the Gateway are attached to its configuration from Kubernetes Secret.

App Metrics Exporter receives only the statistics exposed by App Service through the designated local interface. Node Exporter reads worker-node metrics from `/proc` plus `/sys`. Their filesystem mounts are attached to the Pod as read-only.

### Logs route

Logging Agent accesses `/var/log/pods` plus systemd journal through designated read-only mounts. Its ServiceAccount plus Pod specification grant only the access required to read node logs then send OTLP log records.

Logging Agent sends records to Telemetry Collector over TLS. Telemetry Collector sends batches directly to Logs Storage over HTTPS. The Collector configuration fixes the destination address, TLS parameters, batch-size limits, queue, retry policy.

### User route

The DevOps Engineer opens Monitoring Dashboards plus Logs Dashboards directly over HTTPS. Grafana queries Prometheus directly, while OpenSearch Dashboards queries OpenSearch directly. The platform L4–L7 Proxy / Gateway serves the separate technical route used to scrape metrics.

## Operations and quality control

The log stream is verified from a control application record through to the document found in OpenSearch Dashboards. Verification covers file reading, Kubernetes-attribute enrichment, OTLP transfer, Collector processing, Bulk indexing, mapping, index retention.

The metric stream is verified from Prometheus target state through to the value displayed on a Grafana dashboard. Verification covers the mTLS connection to the Gateway, route selection, HTTPS connection to the source, OpenMetrics format, scrape duration, time-series count, correctness of PromQL queries.

When a component version changes, the DevOps Engineer revalidates the exporter-registry row, endpoint, metric names, exporter compatibility. A change to the log contract is accompanied by checks of the parser, mappings, data views, saved queries. Configuration artifacts pass syntax validation plus verification in a test environment before they are applied to the production cluster.

## Related materials

- The service’s overall position within the platform is described in [C3 Overall Platform Component Model](C3-Overall-Platform-Component-Model).
- Publication of L4–L7 Proxy / Gateway technical routes is described in [C3 Access Layer](C3-Access-Layer).

## Conclusion

The architecture separates log collection from metric collection, preserving a specialized technology path for each data type. OpenTelemetry Collector Contrib delivers container plus node logs to OpenSearch; OpenSearch Dashboards provides search plus analysis. Prometheus scrapes built-in plus external exporters through the L4–L7 Proxy / Gateway, while Grafana presents the resulting time series. Direct DevOps Engineer access to the external analytical interfaces plus a separate Prometheus technical route correspond to the C3 diagram relationships then make the solution boundaries explicit.

## Diagram objects

| #  | Code   | Name                                | Type               | Description                                                                                                                                                                           | Technology                                                                                                                                                                                                                                                                                                                                          |
| -- | ------ | ----------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | 3      | Enterprise Data, ML and AI Platform | Software System    | Central system that collects, stores, processes, governs, serves, and provides AI-assisted access to data, metadata, analytics, ML/AI services, and platform automation capabilities. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2  | 3.6    | Telemetry Collector                 | Container          | Provides centralized processing, normalization, enrichment, buffering, and batching of platform telemetry.                                                                            | Kubernetes Deployment, Kubernetes Pod, Docker Container, OpenTelemetry Collector Contrib                                                                                                                                                                                                                                                            |
| 3  | 3.12   | Access Layer                        | Container          | Provides a unified entry point to platform services and controls network access.                                                                                                      | L4–L7 Proxy / Gateway                                                                                                                                                                                                                                                                                                                               |
| 4  | 3.12.1 | L4–L7 Proxy / Gateway               | Container          | Proxies and routes consumer requests to platform services, performs load balancing, TLS termination, mTLS, and JWT validation.                                                        | Envoy, Kubernetes Gateway API, LoadBalancer, HTTP, HTTPS, gRPC, TCP, TLS, mTLS, JWT                                                                                                                                                                                                                                                                 |
| 5  | 3L     | Kubernetes Node                     | Container          | Provides the worker-node environment for platform workloads and node-level services.                                                                                                  | Kubernetes Worker Node, Linux, Kubelet, containerd, runc                                                                                                                                                                                                                                                                                            |
| 6  | 3L.1   | Application Pod                     | Container          | Hosts an application service with integrated metrics collection capabilities.                                                                                                         | Kubernetes Pod, Docker Container                                                                                                                                                                                                                                                                                                                    |
| 7  | 3L.1.1 | App Service with Exporter           | Component          | Provides application functions and application metrics.                                                                                                                               | Application Runtime, Prometheus Client Library, Docker Container                                                                                                                                                                                                                                                                                    |
| 8  | 3L.2   | Application & Exporter Pod          | Container          | Hosts an application service and a supporting metrics collection component.                                                                                                           | Kubernetes Pod, Docker Container                                                                                                                                                                                                                                                                                                                    |
| 9  | 3L.2.1 | App Service                         | Component          | Provides application functions.                                                                                                                                                       | Application Runtime, Docker Container                                                                                                                                                                                                                                                                                                               |
| 10 | 3L.2.2 | App Metrics Exporter                | Component          | Provides application metrics for platform monitoring.                                                                                                                                 | Source-specific Prometheus Exporter, Docker Container                                                                                                                                                                                                                                                                                               |
| 11 | 3L.3   | Container Runtime                   | Component          | Runs and manages containers on the Kubernetes worker node.                                                                                                                            | containerd                                                                                                                                                                                                                                                                                                                                          |
| 12 | 3L.4   | Node Log Storage                    | Component          | Stores local Pod and container log files under /var/log/pods on the Kubernetes worker node.                                                                                           | Local Disk/HDD/SSD, Linux Host Filesystem                                                                                                                                                                                                                                                                                                           |
| 13 | 3L.5   | Logging Pod                         | Container          | Hosts a node-level log collection and processing component on each Kubernetes worker node.                                                                                            | Kubernetes DaemonSet, Kubernetes Pod, Docker Container                                                                                                                                                                                                                                                                                              |
| 14 | 3L.5.1 | Logging Agent                       | Component          | Collects and processes node-level logs.                                                                                                                                               | OpenTelemetry Collector Contrib, Docker Container                                                                                                                                                                                                                                                                                                   |
| 15 | 3L.6   | Node Exporter Pod                   | Container          | Hosts a node-level metrics collection component on each Kubernetes worker node.                                                                                                       | Kubernetes DaemonSet, Kubernetes Pod, Docker Container                                                                                                                                                                                                                                                                                              |
| 16 | 3L.6.1 | Node Exporter                       | Component          | Provides operating-system and hardware metrics for a Kubernetes worker node.                                                                                                          | Prometheus Node Exporter, Docker Container                                                                                                                                                                                                                                                                                                          |
| 17 | 4      | Logging and Monitoring Service      | External Container | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics.                                        | OpenSearch, Prometheus, Grafana                                                                                                                                                                                                                                                                                                                     |
| 18 | 4.1    | Logs Storage                        | External System    | Stores logs from platform components for search, analysis, and event investigation.                                                                                                   | OpenSearch                                                                                                                                                                                                                                                                                                                                          |
| 19 | 4.2    | Logs Dashboards                     | External System    | Provides an interface for searching, filtering, analyzing logs.                                                                                                                       | OpenSearch Dashboards                                                                                                                                                                                                                                                                                                                               |
| 20 | 4.3    | Metrics Monitoring                  | External System    | Collects platform component metrics through metrics endpoints and provides data for monitoring and alerting.                                                                          | Prometheus                                                                                                                                                                                                                                                                                                                                          |
| 21 | 4.4    | Monitoring Dashboards               | External System    | Provides dashboards for analyzing Prometheus metrics, component health, technical indicators, and platform alerts.                                                                    | Grafana                                                                                                                                                                                                                                                                                                                                             |
| 22 | 7      | Users                               | Container          | Directly or indirectly use data and artificial intelligence services.                                                                                                                 | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |
| 23 | 7.1    | DevOps Engineer                     | Person             | Administers platform infrastructure, access, configurations, deployment, monitoring, and operational processes.                                                                       | Uses Browser, IDE, Git, SSH                                                                                                                                                                                                                                                                                                                         |

## Diagram relationships

| #  | Relation codes | Source code | Source object         | Target code | Target object             | Description                                                                                                                                  | Technology                    |
| -- | -------------- | ----------- | --------------------- | ----------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| 1  | 67             | 3.6         | Telemetry Collector   | 4.1         | Logs Storage              | Sends application and node logs                                                                                                              | OpenSearch Bulk API / HTTPS   |
| 2  | 112.1          | 3.12.1      | L4–L7 Proxy / Gateway | 3L.1.1      | App Service with Exporter | Forwards metrics scrape requests and receives application metrics                                                                            | OpenMetrics / HTTPS           |
| 3  | 112.2          | 3.12.1      | L4–L7 Proxy / Gateway | 3L.2.2      | App Metrics Exporter      | Forwards metrics scrape requests and receives application metrics                                                                            | OpenMetrics / HTTPS           |
| 4  | 112.3          | 3.12.1      | L4–L7 Proxy / Gateway | 3L.6.1      | Node Exporter             | Forwards metrics scrape requests and receives application metrics                                                                            | OpenMetrics / HTTPS           |
| 5  | 127            | 4.2         | Logs Dashboards       | 4.1         | Logs Storage              | Requests to search, filter, aggregate, and retrieve logs                                                                                     | OpenSearch API / HTTPS        |
| 6  | 128            | 4.3         | Monitoring Dashboards | 4.4         | Metrics Monitoring        | Requests to retrieve metrics, component status, technical indicators, and platform alerts                                                    | Prometheus API / HTTPS        |
| 7  | 129            | 4.4         | Metrics Monitoring    | 3.12.1      | L4–L7 Proxy / Gateway     | Requests for retrieving metrics and platform component status                                                                                | OpenMetrics / HTTPS           |
| 8  | 133            | 7.1         | DevOps Engineer       | 4.3         | Monitoring Dashboards     | Retrieval of dashboard UI, metrics, component status, technical indicators and platform alerts                                               | HTTPS                         |
| 9  | 134            | 7.1         | DevOps Engineer       | 4.2         | Logs Dashboards           | Retrieval of dashboard UI, search result and logs                                                                                            | HTTPS                         |
| 10 | L1             | 3L.2.2      | App Metrics Exporter  | 3L.2.1      | App Service               | Retrieves application metrics and runtime statistics                                                                                         | Application-specific protocol |
| 11 | L2             | 3L.3        | Container Runtime     | 3L.1.1      | App Service with Exporter | Captures log records written  by the service to standard output and standard error                                                           | stdout / stderr               |
| 12 | L3             | 3L.3        | Container Runtime     | 3L.4        | Node Log Storage          | Writes container stdout and stderr logs to node-local log files                                                                              | POSIX File I/O                |
| 13 | L4             | 3L.3        | Container Runtime     | 3L.2.1      | App Service               | Captures log records written  by the service to standard output and standard error                                                           | stdout / stderr               |
| 14 | L5             | 3L.5.1      | Logging Agent         | 3L.4        | Node Log Storage          | Tails application container logs                                                                                                             | POSIX File I/O                |
| 15 | L6             | 3L.5.1      | Logging Agent         | 3L          | Kubernetes Node           | Reads node operating-system, kernel, and system service logs from the systemd journal                                                        | sd-journal API                |
| 16 | L7             | 3L.6.1      | Node Exporter         | 3L          | Kubernetes Node           | Reads node CPU, memory, filesystem, network, kernel, and hardware metrics exposed by the procfs (/proc) and sysfs (/sys) virtual filesystems | POSIX File I/O                |

---

<p align="center"><a href="C3-Access-Layer">← Back</a> &nbsp;|&nbsp; <a href="">Next →</a></p>
