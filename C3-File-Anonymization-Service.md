<p align="right"><a href="C3-Сервис-анонимизации-файлов">РУС</a></p>

The File Anonymization Service processes personal and medical data in documents, images, and specialized formats. It identifies the uploaded file format, extracts its content into a unified representation, detects PII/PHI, applies anonymization rules, creates a new file version, and verifies the result quality through repeated recognition.

Processing is based on an Event-Driven Architecture. Components consume events from the `Bus`, execute one process stage, write the result to the `Secure File Store`, and publish an event for the next handler. Processing state is recorded in S3 object tags.

## Architectural Diagram

[![C3 File Anonymization Service](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Anon-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Anon-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Anon-C3.svg)

## Service Purpose

The service performs the following tasks:

- routes an uploaded file to the handler for the corresponding format;
- extracts text, structure, coordinates, images, metadata, and specialized file fields;
- converts recognition results from different formats into a unified `obfuscation source object`;
- detects PII/PHI and creates a set of transformations according to the anonymization policy;
- creates an anonymized copy in the original format;
- recognizes the created copy again and evaluates residual sensitive data;
- centrally records errors from each stage;
- deletes related files after receiving a `consent withdrawal event`.

## Event-Driven Process Model

The `Bus` is implemented on Apache Kafka and carries task events, stage results, evaluation results, and errors. Functional handlers consume events of their own type and, after completing a stage, publish the next event or an `error event`. Final handlers store the process result in the `Secure File Store`.

The `Secure File Store` is implemented on MinIO/S3. It stores original files, intermediate recognition and anonymization objects, anonymized copies, quality evaluation results, errors, metadata, and state tags.

Handlers communicate through events, while large binary data and intermediate results are passed through references to objects in the `Secure File Store`. This separation preserves the independence of format-specific handlers and allows each processing type to scale independently.

### Processing States

The main process updates S3 object tags sequentially:

| Stage | Component | Tags after successful completion | Next event |
|---|---|---|---|
| Format detection | File Dispatcher | `stage = discovery`, `status = success` | Digitization event for the selected format |
| Recognition | Selected Digitizer | `stage = recognition`, `status = success` | `obfuscation task event` |
| Representation anonymization | Obfuscator | `stage = obfuscation`, `status = success` | Writer event for the selected format |
| File generation | Selected Writer | `stage = writing`, `status = success` | `evaluation task event` |
| Result evaluation | Evaluator | `stage = evaluation`, `evaluation_status = started` / `completed` | Re-digitization event or evaluation completion |

When an error occurs, the handler records `status = error` for its stage and publishes an `error event`. Evaluator uses `evaluation_status = error` for an evaluation failure.

## Processing Objects

| Object | Purpose |
|---|---|
| Original file | Uploaded binary object to be processed |
| `obfuscation source object` | Unified recognition result containing content, structure, coordinates, metadata, and detected elements available for anonymization |
| `obfuscated object` | Result of applying the anonymization policy to the unified representation; contains transformed values and instructions for the Writer |
| Anonymized copy | New file in the original format created by the corresponding Writer |
| `residual obfuscated object` | Result of repeated recognition and analysis of the anonymized copy; contains residual findings for quality evaluation |
| `quality evaluation object` | Result of comparing the initial and verification passes, including final evaluation metrics |
| `error object` | Normalized description of the error, stage, component, and subsequent processing mode |

## Use Case: Creating an Anonymized Copy

**Primary actor:** File Anonymization Service.

**Supporting actors:** `Bus`, `Secure File Store`, Secrets Management System, Logging and Monitoring Service.

**Trigger:** an `upload event` for a file stored in the `Secure File Store` is published to the `Bus`.

**Preconditions:** the original file and its metadata are available in the `Secure File Store`; service components have received credentials and certificates for Kafka and S3.

**Result:** an anonymized copy of the original file and its evaluation result are stored in the `Secure File Store`, or an `error object` describing the failed stage is created.

### Main Scenario

1. **File Dispatcher** consumes an `upload event` from the `Bus`.

2. **File Dispatcher** reads the file, metadata, and object tags from the `Secure File Store`.

3. **File Dispatcher** identifies the file type. When detection succeeds, it sets `stage = discovery`, `status = success` and publishes one of the following events:

   - `PDF digitization task event`;
   - `image digitization task event`;
   - `DOCX digitization task event`;
   - `XLSX digitization task event`;
   - `PPTX digitization task event`;
   - `DICOM digitization task event`;
   - `text/HTML digitization task event`.

   If format detection fails, File Dispatcher sets `stage = discovery`, `status = error` and publishes an `error event`.

4. **Obfuscation Error Handler** consumes the `error event`, normalizes the error details, and writes an `error object` and searchable tags to the `Secure File Store`. Processing ends for this process instance.

5. **Selected Digitizer** consumes the digitization event for its format and reads the original binary file from the `Secure File Store`. For example, PDF Digitizer consumes a `PDF digitization task event` and reads the PDF binary.

6. **Selected Digitizer** extracts the content and structure specific to the file format. The extracted data for each format is listed in the routing table below.

7. **Selected Digitizer** creates a unified `obfuscation source object` and stores it in the `Secure File Store`. On successful completion, it sets `stage = recognition`, `status = success` and publishes an `obfuscation task event`. If an error occurs, it sets `stage = recognition`, `status = error` and publishes an `error event`.

8. **Obfuscator** consumes the `obfuscation task event` and reads the `obfuscation source object` from the `Secure File Store`.

9. **Obfuscator** detects PII/PHI, normalizes and deduplicates findings, applies the anonymization policy, and stores the `obfuscated object`. On successful completion, it sets `stage = obfuscation`, `status = success` and publishes a writer event for the original format. If an error occurs, it sets `stage = obfuscation`, `status = error` and publishes an `error event`.

10. **Selected Writer** consumes the writer event for its format and reads the original file and the `obfuscated object` from the `Secure File Store`.

11. **Selected Writer** applies transformations to the file content, images, and metadata and stores the anonymized copy in the `Secure File Store`. On successful completion, it sets `stage = writing`, `status = success` and publishes an `evaluation task event`. If an error occurs, it sets `stage = writing`, `status = error` and publishes an `error event`.

12. **Evaluator** consumes the `evaluation task event`, sets `stage = evaluation`, `evaluation_status = started`, and writes evaluation-start tags to the `Secure File Store`.

13. **Evaluator** publishes a re-digitization event for the format of the created copy. The event contains an immutable `evaluation_flag = 1`, which identifies the verification pass. If an error occurs, Evaluator sets `evaluation_status = error` and publishes an `error event`.

14. **Selected Digitizer** reads the anonymized copy again, creates a new `obfuscation source object` for it, sets `stage = recognition`, `status = success`, and publishes an `obfuscation task event` with the preserved `evaluation_flag = 1`. If an error occurs, it sets `stage = recognition`, `status = error` and publishes an `error event`.

15. **Obfuscator** analyzes the recognized content of the anonymized copy again. For the verification pass, it stores a `residual obfuscated object`, sets `stage = obfuscation`, `status = success`, and publishes an `evaluation result task event`. If an error occurs, an `error event` is published.

16. **Evaluator** consumes the `evaluation result task event`, reads the `original obfuscated object` — the result of the first pass — and the `residual obfuscated object`, evaluates residual findings, and stores a `quality evaluation object`.

17. **Evaluator** writes quality metrics and sets `evaluation_status = completed`. If evaluation fails, it sets `evaluation_status = error` and publishes an `error event`.

18. After `evaluation_status = completed`, the use case ends: the anonymized copy and its evaluation result are available in the `Secure File Store`.

### Routing by File Type

| Format | Digitizer and input event | Contents of `obfuscation source object` | Writer and input event | Result |
|---|---|---|---|---|
| PDF | PDF Digitizer — `PDF digitization task event` | Text layer, page structure, coordinates, document metadata, embedded images, text from scanned pages | PDF Writer — `PDF writer task event` | `obfuscated PDF`: modified text layer, raster regions, embedded images, annotations, and metadata |
| Image | Image Digitizer — `image digitization task event` | Recognized text, coordinates, confidence, embedded metadata | Image Writer — `image writer task event` | `obfuscated image`: transformed sensitive regions and cleaned metadata |
| DOCX | DOCX Digitizer — `DOCX digitization task event` | Text, document structure, metadata, embedded images, and recognized image text | DOCX Writer — `DOCX writer task event` | `obfuscated DOCX`: transformed content, image regions, and metadata |
| XLSX | XLSX Digitizer — `XLSX digitization task event` | Sheets, cells, values, comments, metadata, embedded images, and recognized image text | XLSX Writer — `XLSX writer task event` | `obfuscated XLSX`: transformed cells, comments, sheets, image regions, and metadata |
| PPTX | PPTX Digitizer — `PPTX digitization task event` | Slides, text blocks, notes, layout, metadata, embedded images, and recognized image text | PPTX Writer — `PPTX writer task event` | `obfuscated PPTX`: transformed slide text, notes, image regions, and metadata |
| DICOM | DICOM Digitizer — `DICOM digitization task event` | DICOM tags, identifiers, metadata, overlays, and burned-in annotation signals | DICOM Writer — `DICOM writer task event` | `obfuscated DICOM`: removed sensitive DICOM tags, overlays, burned-in identifiers, and metadata |
| Text / HTML | Text / HTML Digitizer — `text/HTML digitization task event` | Text, structure, and metadata | Text / HTML Writer — `Text/HTML writer task event` | `obfuscated text or HTML file`: transformed sensitive values with the file structure preserved |

## Error Handling

Each handler completes its operation with one of two outcomes:

- stores the stage result, sets a successful status, and publishes the next task event;
- sets an error status and publishes an `error event`.

**Obfuscation Error Handler** centralizes error handling for the entire process. It:

1. consumes an `error event` from its Kafka topic;
2. normalizes error metadata;
3. identifies the failed stage and sets `stage` to that stage and `status = error`;
4. writes an `error object` to the `Secure File Store`;
5. adds searchable tags: component, error code, retryability, quarantine status, and manual review status.

The business process ends with a recorded result even in the event of a technical or content-related failure: the successful route creates an anonymized copy and quality evaluation, while the failed route creates a diagnosable `error object`.

## Use Case: Deleting Data after Consent Withdrawal

**Trigger:** a `consent withdrawal event` is published to the `Bus`.

**Result:** files associated with the consent are deleted from the `Secure File Store`, and metadata and tags reflect the operation result; if an error occurs, an `error object` is created.

### Main Scenario

1. **File Deleter** consumes a `consent withdrawal event` from the `Bus`.
2. **File Deleter** finds related files and processing objects in the `Secure File Store`.
3. **File Deleter** deletes the identified objects and updates related metadata and tags.
4. After a successful update, the use case ends.
5. If an error occurs, File Deleter publishes an `error event`.
6. **Obfuscation Error Handler** consumes the `error event` and stores an `error object` in the `Secure File Store`.

## Security and Operations

File Anonymization Service components obtain service credentials, Kafka credentials, S3 credentials, and certificates from the Secrets Management System through Vault API/HTTPS. Communication with Kafka uses Kafka protocol/mTLS, while requests to the `Secure File Store` use S3 API/HTTPS with mTLS.

The `Secure File Store` obtains bucket encryption keys and service secrets from the Secrets Management System. Original files, anonymized copies, intermediate objects, and service metadata are stored in encrypted buckets.

The service sends structured logs to the Logging and Monitoring Service through OpenSearch Bulk API/HTTPS. Prometheus collects component metrics and statuses over HTTPS. Observability covers stage progression, handler errors, operation duration, the number of processed files, and quality evaluation results.

## Diagram Objects

| # | Code | Name | Type | Description | Technology |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | Enterprise Data, ML and AI Platform | Software System | Collects, stores, processes, serves data and analytics; governs metadata and access; provides ML/AI services and platform automation. | Kubernetes, KEDA, Apache NiFi, Kafka, Debezium, Schema Registry, MinIO/S3, Apache Iceberg, Trino, ClickHouse, PostgreSQL, Redis, OpenSearch, LightRAG, Neo4j, Dagster, dbt, dlt, DataHub, Ranger, RAG-Anything, MinerU, LibreOffice, Presidio, AutoGluon, ClearML, n8n, Paperclip, Hermes, MCP Python SDK, Superset, JupyterHub, CloudBeaver, Envoy |
| 2 | 3.2 | Data Ingestion Layer | Container | Ingests data from source systems. | Python, dlt, Debezium, Kafka, Snowplow, Iglu, Vector |
| 3 | 3.2.10 | Ingestion Topics | Component | Provides guaranteed data delivery. | Kafka |
| 4 | 3.5 | Data Marts Layer | Container | Builds and serves prepared data products for analytics, applications, search, RAG, graph use cases, file access and AI-agent consumption. | Trino, Apache Iceberg, ClickHouse, OpenSearch, Neo4j, MinIO/S3, Kafka, Dagster Runtime / K8s Jobs, RAG-Anything, MinerU, LightRAG, LibreOffice, Apache Ranger |
| 5 | 3.5.13 | File Anonymization Service | Component | Anonymizes file data and metadata, deletes files after consent withdrawal. | Python, MinIO/S3 API, LibreOffice headless, Presidio, OCR, PyMuPDF, OpenCV, pydicom/deid, Kafka |
| 6 | 3.5.13.1 | File Dispatcher | Component | Receives file upload event, reads file metadata/tags, detects file type, sets stage to discovery, status to success, produces digitization task event for target digitizer topic, or sets stage to discovery, status to error and produces error event if error. | Python, MinIO/S3 API Client, Kafka Consumer, Kafka Producer, python-magic/libmagic, filetype, mimetypes |
| 7 | 3.5.13.2 | PDF Digitizer | Component | Consumes one PDF digitization task event, reads the PDF file from S3, extracts text layer, page structure, coordinates, document metadata, embedded images, scanned page text, saves obfuscation source object to S3, sets stage to recognition, status to success, produces obfuscation task event, or sets stage to recognition, status to error and produces error event if error. | Python, PyMuPDF, pikepdf, OCR, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 8 | 3.5.13.3 | Image Digitizer | Component | Consumes one image digitization task event, reads the image file from S3, extracts text, coordinates, confidence, embedded metadata, produces an obfuscation source object,saves obfuscation source object to S3, sets stage to recognition, status to success, produces obfuscation task event, or sets stage to recognition, status to error and produces error event if error. | Python, OCR, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 9 | 3.5.13.4 | DOCX Digitizer | Component | Consumes one DOCX digitization task event, reads the DOCX file from S3, extracts document text, structure, metadata, embedded images, image text, saves obfuscation source object to S3, sets stage to recognition, status to success, produces obfuscation task event, or sets stage to recognition, status to error and produces error event if error. | Python, LibreOffice headless, python-docx, OCR, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 10 | 3.5.13.5 | XLSX Digitizer | Component | Consumes one XLSX digitization task event, reads the XLSX file from S3, extracts sheets, cells, values, comments, metadata, embedded images, image text, saves obfuscation source object to S3, sets stage to recognition, status to success, produces obfuscation task event, or sets stage to recognition, status to error and produces error event if error. | Python, LibreOffice headless, openpyxl, OCR, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 11 | 3.5.13.6 | PPTX Digitizer | Component | Consumes one PPTX digitization task event, reads the PPTX file from S3, extracts slides, text blocks, notes, layout, metadata, embedded images, image text, saves obfuscation source object to S3, sets stage to recognition, status to success, produces obfuscation task event, or sets stage to recognition, status to error and produces error event if error. | Python, LibreOffice headless, python-pptx, OCR, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 12 | 3.5.13.7 | DICOM Digitizer | Component | Consumes one DICOM digitization task event, reads the DICOM file from S3, extracts DICOM tags, identifiers, metadata, overlays, burned-in annotation signals, saves obfuscation source object to S3, sets stage to recognition, status to success, produces obfuscation task event, or sets stage to recognition, status to error and produces error event if error. | Python, pydicom, deid, OCR, OpenCV, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 13 | 3.5.13.8 | Text / HTML Digitizer | Component | Consumes one text or HTML digitization task event, reads the text or HTML file from S3, extracts text, structure, metadata, produces an obfuscation source object, saves obfuscation source object to S3, sets stage to recognition, status to success, produces obfuscation task event, or sets stage to recognition, status to error and produces error event if error. | Python, BeautifulSoup, lxml, html2text, charset-normalizer, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 14 | 3.5.13.9 | Obfuscator | Component | Consumes one obfuscation task event, reads obfuscation source object from S3, detects PII/PHI, normalizes and deduplicates findings, applies anonymization policy, saves obfuscated object to S3, sets stage to obfuscation, status to success, produces writer task event, or produces evaluation result task event if evaluation_flag is set to 1, or sets stage to obfuscation, status to error and produces error event if error. | Python, Presidio Analyzer, Presidio Anonymizer, spaCy NLP backend, Natasha shared resources, custom EntityRecognizers, regex, phonenumbers, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 15 | 3.5.13.10 | PDF Writer | Component | Consumes one PDF writer task event, reads the PDF file and obfuscated object from S3, rewrites text layer, rasterized/scanned page regions, embedded image regions, annotations, metadata, saves obfuscated PDF to S3, sets stage to writing, status to success, produces evaluation task event, or sets stage to writing, status to error and produces error event if error. | Python, PyMuPDF, pikepdf, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 16 | 3.5.13.11 | Image Writer | Component | Consumes one image writer task event, reads the image file and obfuscated object from S3, rewrites sensitive image regions, cleans embedded metadata, saves obfuscated image to S3, sets stage to writing, status to success, produces evaluation task event, or sets stage to writing, status to error and produces error event if error. | Python, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 17 | 3.5.13.12 | DOCX Writer | Component | Consumes one DOCX writer task event, reads the DOCX file and obfuscated object from S3, rewrites document content, embedded image regions, metadata, saves obfuscated DOCX to S3, sets stage to writing, status to success, produces evaluation task event, or sets stage to writing, status to error and produces error event if error. | Python, LibreOffice headless, python-docx, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 18 | 3.5.13.13 | XLSX Writer | Component | Consumes one XLSX writer task event, reads the XLSX file and obfuscated object from S3, rewrites cells, comments, sheets, embedded image regions, metadata, saves obfuscated XLSX to S3, sets stage to writing, status to success, produces evaluation task event, or sets stage to writing, status to error and produces error event if error. | Python, LibreOffice headless, openpyxl, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 19 | 3.5.13.14 | PPTX Writer | Component | Consumes one PPTX writer task event, reads the PPTX file and obfuscated object from S3, rewrites slide text, notes, embedded image regions, metadata, saves obfuscated PPTX to S3, sets stage to writing, status to success, produces evaluation task event, or sets stage to writing, status to error and produces error event if error. | Python, LibreOffice headless, python-pptx, OpenCV, Pillow, piexif, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 20 | 3.5.13.15 | DICOM Writer | Component | Consumes one DICOM writer task event, reads the DICOM file and obfuscated object from S3, removes sensitive DICOM tags, overlays, burned-in identifiers, metadata, saves obfuscated DICOM to S3, sets stage to writing, status to success, produces evaluation task event, or sets stage to writing, status to error and produces error event if error. | Python, pydicom, deid, OpenCV, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 21 | 3.5.13.16 | Text / HTML Writer | Component | Consumes one text or HTML writer task event, reads the text or HTML file and obfuscated object from S3, rewrites sensitive values, preserves document structure where possible, saves obfuscated file to S3, sets stage to writing, status to success, produces evaluation task event, or sets stage to writing, status to error and produces error event if error. | Python, BeautifulSoup, lxml, MinIO/S3 API  Client, Kafka Consumer, Kafka Producer |
| 22 | 3.5.13.17 | Evaluator | Component | Consumes one evaluation task event from its own topic, sets stage to evaluation, status to started, writes evaluation-start tags to S3, produces digitization task event for target Digitizer with immutable evaluation_flag, receives reference to residual obfuscated object from Obfuscator, evaluates residual findings, writes quality tags to S3, sets status to completed, or sets status to error and produces error event if evaluation fails. | Python, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 23 | 3.5.13.18 | File Deleter | Component | Receives consent withdrawal event, finds related files, deletes files, updates metadata/tags, or produces error event if error. | Python, MinIO/S3 API Client, Kafka Consumer, Kafka Producer |
| 24 | 3.5.13.19 | Obfuscation Error Handler | Component | Consumes one error task event from its own topic, normalizes error metadata, sets stage to failed pipeline stage, sets status to error, writes searchable error tags to S3, including failed component, error code, retryability, quarantine or manual review status. | Python, Kafka Consumer, MinIO/S3 API Client |
| 25 | 3.5.13.20 | Bus | Component | Routes pipeline tasks, stage results, evaluation and error events. | Kafka |
| 26 | 3.5.17 | Secure File Store | Component | Stores original and anonymized files, metadata and processing tags. | MinIO/S3, bucket encryption |
| 27 | 4 | Logging and Monitoring Service | External system | Collects logs and metrics from platform components; provides dashboards for log analysis, service health monitoring, and incident diagnostics. | OpenSearch, Prometheus, Grafana |
| 28 | 17 | Secrets Management System | External system | Manages secrets, certificates, and credentials. | HashiCorp Vault |


## Diagram Relationships

| # | Relation codes | Source code | Source object | Target code | Target object | Description | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5.A1 | 3.5.13 | File Anonymization Service | 17 | Secrets Management System | Obtains service, Kafka, S3 credentials, certificates | Vault API / HTTPS, mTLS |
| 2 | 5.A2 | 3.5.17 | Secure File Store | 17 | Secrets Management System | Obtains bucket encryption keys and storage service secrets | Vault API / HTTPS, mTLS |
| 3 | 63.1 | 3.5.13.1 | File Dispatcher | 3.2.10 | Ingestion Topics | Consuming file upload event | Kafka protocol / mTLS |
| 4 | 63.2 | 3.5.13.18 | File Deleter | 3.2.10 | Ingestion Topics | Consuming consent withdrawal events | Kafka protocol / mTLS |
| 5 | 64.1 | 3.5.13.1 | File Dispatcher | 3.5.17 | Secure File Store | Reading: file, object metadata. Writing: object tags: stage is discovery, status is success or error | S3 API / HTTPS, mTLS |
| 6 | 64.2 | 3.5.13.2 | PDF Digitizer | 3.5.17 | Secure File Store | Reading: PDF binary. Writing: obfuscation source object, object tags: stage is recognition, status is success or error | S3 API / HTTPS, mTLS |
| 7 | 64.3 | 3.5.13.3 | Image Digitizer | 3.5.17 | Secure File Store | Reading: image binary. Writing: obfuscation source object, object tags: stage is recognition, status is success or error | S3 API / HTTPS, mTLS |
| 8 | 64.4 | 3.5.13.4 | DOCX Digitizer | 3.5.17 | Secure File Store | Reading: DOCX binary. Writing: obfuscation source object, object tags: stage is recognition, status is success or error | S3 API / HTTPS, mTLS |
| 9 | 64.5 | 3.5.13.5 | XLSX Digitizer | 3.5.17 | Secure File Store | Reading: XLSX binary. Writing: obfuscation source object,  object tags: stage is recognition, status is success or error | S3 API / HTTPS, mTLS |
| 10 | 64.6 | 3.5.13.6 | PPTX Digitizer | 3.5.17 | Secure File Store | Reading: PPTX binary. Writing: obfuscation source object,  object tags: stage is recognition, status is success or error | S3 API / HTTPS, mTLS |
| 11 | 64.7 | 3.5.13.7 | DICOM Digitizer | 3.5.17 | Secure File Store | Reading: DICOM binary. Writing: obfuscation source object, object tags: stage is recognition, status is success or error | S3 API / HTTPS, mTLS |
| 12 | 64.8 | 3.5.13.8 | Text / HTML Digitizer | 3.5.17 | Secure File Store | Reading: text or HTML content. Writing: obfuscation source object, object tags: stage is recognition, status is success or error | S3 API / HTTPS, mTLS |
| 13 | 64.9 | 3.5.13.9 | Obfuscator | 3.5.17 | Secure File Store | Reading: obfuscation source object. Writing: obfuscated object or residual obfuscated object, object tags: stage is obfuscation, status is success or error | S3 API / HTTPS, mTLS |
| 14 | 64.10 | 3.5.13.10 | PDF Writer | 3.5.17 | Secure File Store | Reading: PDF binary, obfuscated object. Writing: obfuscated PDF, object tags: stage is writing, status is success or error | S3 API / HTTPS, mTLS |
| 15 | 64.11 | 3.5.13.11 | Image Writer | 3.5.17 | Secure File Store | Reading: image binary, obfuscated object. Writing: obfuscated image,  object tags: stage is writing, status is success or error | S3 API / HTTPS, mTLS |
| 16 | 64.12 | 3.5.13.12 | DOCX Writer | 3.5.17 | Secure File Store | Reading: DOCX binary, obfuscated object. Writing: obfuscated DOCX, object tags: stage is writing, status is success or error | S3 API / HTTPS, mTLS |
| 17 | 64.13 | 3.5.13.13 | XLSX Writer | 3.5.17 | Secure File Store | Reading: XLSX binary, obfuscated object. Writing: obfuscated XLSX, object tags: stage is writing, status is success or error | S3 API / HTTPS, mTLS |
| 18 | 64.14 | 3.5.13.14 | PPTX Writer | 3.5.17 | Secure File Store | Reading: PPTX binary, obfuscated object. Writing: obfuscated PPTX,  object tags: stage is writing, status is success or error | S3 API / HTTPS, mTLS |
| 19 | 64.15 | 3.5.13.15 | DICOM Writer | 3.5.17 | Secure File Store | Reading: DICOM binary, obfuscated object. Writing: obfuscated DICOM, object tags: stage is writing, status is success or error | S3 API / HTTPS, mTLS |
| 20 | 64.16 | 3.5.13.16 | Text / HTML Writer | 3.5.17 | Secure File Store | Reading: text or HTML file, obfuscated object. Writing: obfuscated text or HTML file,  object tags: stage is writing, status is success or error. | S3 API / HTTPS, mTLS |
| 21 | 64.17 | 3.5.13.17 | Evaluator | 3.5.17 | Secure File Store | Reading: original obfuscated object, residual obfuscated object. Writing: quality evaluation object, object tags: evaluation_status is started or completed or error | S3 API / HTTPS, mTLS |
| 22 | 64.18 | 3.5.13.18 | File Deleter | 3.5.17 | Secure File Store | Deletes objects, updates metadata/tags | S3 API / HTTPS, mTLS |
| 23 | 64.19 | 3.5.13.19 | Obfuscation Error Handler | 3.5.17 | Secure File Store | Writing: error object | S3 API / HTTPS, mTLS |
| 24 | 67, 129 | 3 | Enterprise Data, ML and AI Platform | 4 | Logging and Monitoring Service | Sending platform logs, metrics and component status | OpenSearch Bulk API / HTTPS, OpenMetrics / HTTPS |
| 25 | A.1 | 3.5.13.1 | File Dispatcher | 3.5.13.20 | Bus | Publishing: PDF digitization or image digitization or DOCX digitization or  XLSX digitization or PPTX digitization or DICOM digitization or  text/HTML digitization task event or error event | Kafka protocol / mTLS |
| 26 | A.2 | 3.5.13.2 | PDF Digitizer | 3.5.13.20 | Bus | Consuming: PDF digitization task event. Publishing: obfuscation task event or error event | Kafka protocol / mTLS |
| 27 | A.3 | 3.5.13.3 | Image Digitizer | 3.5.13.20 | Bus | Consuming: image digitization task event. Publishing: obfuscation task event or error event | Kafka protocol / mTLS |
| 28 | A.4 | 3.5.13.4 | DOCX Digitizer | 3.5.13.20 | Bus | Consuming: DOCX digitization task event. Publishing: obfuscation task event or error event | Kafka protocol / mTLS |
| 29 | A.5 | 3.5.13.5 | XLSX Digitizer | 3.5.13.20 | Bus | Consuming: XLSX digitization task event. Publishing: obfuscation task event or error event | Kafka protocol / mTLS |
| 30 | A.6 | 3.5.13.6 | PPTX Digitizer | 3.5.13.20 | Bus | Consuming: PPTX digitization task event. Publishing: obfuscation task event or error event | Kafka protocol / mTLS |
| 31 | A.7 | 3.5.13.7 | DICOM Digitizer | 3.5.13.20 | Bus | Consuming: DICOM digitization task event. Publishing: obfuscation task event or error event | Kafka protocol / mTLS |
| 32 | A.8 | 3.5.13.8 | Text / HTML Digitizer | 3.5.13.20 | Bus | Consuming: text/HTML digitization task event Publishing: obfuscation task event or error event | Kafka protocol / mTLS |
| 33 | A.9 | 3.5.13.9 | Obfuscator | 3.5.13.20 | Bus | Consuming: obfuscation task event. Publishing: writer task event or evaluation result task event or error event | Kafka protocol / mTLS |
| 34 | A.10 | 3.5.13.10 | PDF Writer | 3.5.13.20 | Bus | Consuming: PDF writer task event. Publishing: evaluation task event or error event | Kafka protocol / mTLS |
| 35 | A.11 | 3.5.13.11 | Image Writer | 3.5.13.20 | Bus | Consuming: image writer task event. Publishing: evaluation task event or error event | Kafka protocol / mTLS |
| 36 | A.12 | 3.5.13.12 | DOCX Writer | 3.5.13.20 | Bus | Consuming: DOCX writer task event. Publishing: evaluation task event or error event | Kafka protocol / mTLS |
| 37 | A.13 | 3.5.13.13 | XLSX Writer | 3.5.13.20 | Bus | Consuming: XLSX writer task event. Publishing: evaluation task event or error event | Kafka protocol / mTLS |
| 38 | A.14 | 3.5.13.14 | PPTX Writer | 3.5.13.20 | Bus | Consuming: PPTX writer task event. Publishing: evaluation task event or error event | Kafka protocol / mTLS |
| 39 | A.15 | 3.5.13.15 | DICOM Writer | 3.5.13.20 | Bus | Consuming: DICOM writer task event. Publishing: evaluation task event or error event | Kafka protocol / mTLS |
| 40 | A.16 | 3.5.13.16 | Text / HTML Writer | 3.5.13.20 | Bus | Consuming: Text/HTML writer task event. Publishing: evaluation task event or error event | Kafka protocol / mTLS |
| 41 | A.17 | 3.5.13.17 | Evaluator | 3.5.13.20 | Bus | Consuming: evaluation task event or evaluation result task event. Publishing: target digitization task event with evaluation flag (PDF digitization or image digitization or DOCX digitization or XLSX digitization or  PPTX digitization or DICOM digitization or text/HTML digitization) or error event | Kafka protocol / mTLS |
| 42 | A.18 | 3.5.13.18 | File Deleter | 3.5.13.20 | Bus | Producing error events if error | Kafka protocol / mTLS |
| 43 | A.19 | 3.5.13.19 | Obfuscation Error Handler | 3.5.13.20 | Bus | Consuming: error event | Kafka protocol / mTLS |


---

<p align="center"><a href="C3-Data-Marts-Layer">← Back</a> &nbsp;|&nbsp; <a href="C3-Search-&-RAG-Builder">Next →</a></p>
