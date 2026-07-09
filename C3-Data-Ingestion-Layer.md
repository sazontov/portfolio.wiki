<p align="right"><a href="C3-Слой-загрузки-данных">РУС</a></p>

This page describes the C3-level architecture of the Data Ingestion Layer within the Data and AI Platform for the fictional healthcare service integrator MedIntegra.

The C3 diagram shows how the Data Ingestion Layer provides controlled data inflow from source systems into the platform's internal services and storage.

[![C3 — Data Ingestion Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Ingets-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Ingets-C3.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Ingets-C3.svg)

The data ingestion pipeline starts with retrieving data from source systems. Tabular data from databases is loaded through DB Batch Loader, and data from APIs is loaded through API Loader. These services perform batch and incremental loading and pass the result to data landing tables.

Transactional data changes are ingested through Debezium. The service reads changes from database logs and publishes CDC events to Kafka topics. Iceberg Sync then reads these events from Kafka and writes them to Iceberg tables in the Data Landing Layer.

Events from applications and application systems enter the platform through specialized ingestion services. Snowplow Collector receives client and device events, External Event Loader receives external events, and Vector Event Gateway receives backend events from internal applications. After ingestion, these events are published to Kafka topics and become available for further processing, enrichment and writing to target stores.

Client and device events come from web applications, mobile applications, SDKs and connected devices through Snowplow Collector. Such events include user sessions, page and screen views, UI actions, SDK events, telemetry and device metrics. Snowplow Collector publishes raw events to Kafka. Snowplow Enrichment Processor then reads them from Kafka, validates and enriches them using schemas from Iglu Schema Registry. After enrichment, Snowplow Event Flattener transforms enriched events into a flat JSON structure and publishes the result back to Kafka for further processing and writing to target stores.

Events published to Kafka are also used by the Data Marts Layer. ClickHouse reads events from Kafka and stores them in hot storage for real-time analytics. The event enrichment service receives events from Kafka, enriches them with data mart data and publishes a prepared stream for further delivery to external applications.

Files are ingested through File Uploader. The service receives files from file sources, stores them in object storage and publishes file upload events to Kafka. These events are used by downstream services for file processing, anonymization, consent withdrawal accounting and storing results in secure file storage.

All main ingestion flows use common platform services: 

- the external secrets management service provides credentials, tokens and certificates for access to sources and storage; 
- the orchestration layer starts and controls ingestion jobs; 
- the metadata layer receives information about topics, schemas, event producers and consumers; 
- the external logging and monitoring service collects logs, metrics and statuses of ingestion components.

## Diagram Objects

<!-- TODO: add diagram objects table -->

| Code | Name | Type | Description | Technology |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## Diagram Relations

<!-- TODO: add diagram relations table -->

| Relation code | Source code | Source object | Target code | Target object | Description | Technology |
|---|---|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO | TODO | TODO |
