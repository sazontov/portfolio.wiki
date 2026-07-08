This page describes the C3-level architecture of the Metadata Layer within the Enterprise Data, ML and AI Platform for MedIntegra, a fictional medical services integrator.

The C3 diagram reveals the internal structure of the metadata layer: metadata sources, ingestion components, message broker, event processors, DataHub GMS, metadata stores, user interface, embedded MCP server.

![C3 — Metadata Layer](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DataHub-C3.svg)

[Open the diagram in full size](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/DataHub-C3.svg)

Metadata Layer forms an enterprise-wide understanding of data and its movement across the entire company scope: from sources, stores, streams, APIs, files, business applications, analytical tools to AI services and infrastructure components. The layer collects and links metadata about data origin, processing flows, created structures, derived representations, usage locations, consumers, data exchange at the boundaries of the corporate scope.

The technological foundation of the layer is [DataHub](https://github.com/datahub-project/datahub), an open-source metadata management platform.

The metadata layer answers questions about data origin, loading processes, built structures, downstream dependencies, consuming services, applications, AI scenarios, owners, domains, access policies, governance rules.

In addition, the Metadata Layer acts as an enterprise semantic layer. It links technical platform objects with business entities, domains, glossary, owners, data lineage, contracts, schemas, tags, documentation, execution statuses, runtime metadata, technical observability.

This semantic layer is needed by practitioners.

- A Data Engineer uses it to understand sources, data loading and transformation flows, assets, jobs, dbt models, dlt processes, dependencies.
- A Data Analyst uses it to find prepared data, understand the composition of marts, dimensions, metrics, data lineage.
- A Data Scientist uses it to analyze the lineage of datasets, features, data versions, models, computational artifacts.
- A Data Steward uses it to manage the glossary, owners, domains, descriptions, quality, governance context.
- An AI Engineer uses it to connect MCP resources, prompts, tools, workflows, agents, platform data into a single managed environment.

The same layer is needed by AI systems. AI agents, assistants, MCP services use machine-readable context: what data exists, what it means, how it is related, where it is located, what constraints it has, who owns it, which downstream consumers depend on the result, which tools are available, which MCP capabilities can be invoked, which data is suitable for a specific scenario. Metadata Layer provides this context through the MCP server embedded into DataHub.

Ingestion Sources components extract metadata from connected metadata sources and publish events to the message broker.

Event processors receive metadata change events, Metadata Change Proposal events, from the message broker and send them to the DataHub GMS service.

DataHub GMS validates Metadata Change Proposal events, maps them to the internal DataHub model, performs the initial write of metadata to the Metadata Store based on PostgreSQL. After metadata is persisted, GMS forms change log events, Metadata Change Log events, and publishes them to Kafka.

Next, event processors use Metadata Change Log events to update derived metadata representations. For the graph representation, they extract relationships between objects, data lineage, dependencies, then write graph nodes, relationships, properties to the Graph Store based on Neo4j.

For the search and semantic representation, event processors prepare textual descriptions of metadata objects, request embeddings from AI computation services in the AI layer, then store the received vectors together with search documents in the Search Index based on OpenSearch. This is how the metadata layer forms an index for text and semantic search over objects.

DataHub GMS is the core for processing metadata and requests to it. Requests come from DataHub Frontend and from the MCP Server embedded into DataHub. GMS processes requests to the catalog, metadata objects, lineage, graph relationships, search index.

For semantic search, DataHub GMS accepts a search query, sends the query text to AI computation services in the AI layer, receives the query embedding and uses it to search for relevant objects in OpenSearch. Results are returned to the calling component: DataHub Frontend or the embedded DataHub MCP Server.

DataHub Frontend provides a user interface for working with metadata.

MCP Server provides AI systems with controlled access to metadata, MCP prompts, resources, tools for performing related actions.

Developers extend the metadata layer through additional ingestion components, event processors, MCP resources, MCP tools, MCP prompts, integrations with new platform services. This extension connects new stores, runtime services, pipeline tools, AI components, business applications to the shared semantic scope of the platform.

Access Layer and Identity Provider provide controlled access to the user interface.

Thus, the Metadata Layer creates a foundation for managing company data.

## Diagram objects

todo

## Diagram relationships

todo

