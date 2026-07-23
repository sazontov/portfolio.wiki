This C3 model describes the production execution environment for AI agents and AI assistants. It combines four classes of capabilities: a personal AI agent for the user, an AI assistant embedded in a business application, AI Enterprise for managing a digital organization, and AI Evolution Agent for the governed evolution of memory, knowledge, and skills.

The modules address different objectives. User Hermes Agent supports a specific user and performs their tasks. The embedded AI assistant provides assistance directly within the domain interface of a business application. AI Enterprise connects corporate goals, roles, tasks, budgets, and autonomous workers. AI Evolution Agent transforms accumulated experience into verifiable changes to memory, Knowledge Base, and skills.

[![C3 AI Agents & Assistans](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MAS-C3.svg)](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MAS-C3.svg)

[Open the full-size diagram](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/MAS-C3.svg)

## Purpose and Model Boundaries

The model components support production AI operations. This environment runs published versions of agents, assistants, workflows, models, skills, and policies. Kubernetes manages workload placement and resources, Access Layer accepts secure user and application traffic, Identity Provider confirms identity, MCP Server provides controlled access to platform capabilities, and Computational Services Runtime executes and proxies model inference.

Development, experimental configuration, testing, quality evaluation, and preparation of versions for publication are performed in Data & AI Lab. Its architecture and processes are described in [C3 Data & AI Lab](C3-Data-&-AI-Lab). The production environment receives validated artifacts with a defined version, configuration, access policies, resource requirements, and observability conditions.

The article uses two distinct representations of system behavior:

- **technical pipeline** shows the sequence of component calls, data transfers, and result returns;
- **use case** describes achievement of a user goal: actors, trigger, preconditions, system responses to user actions, alternatives, and postconditions.

## 1. Personal User AI Agent

User Hermes Agent is a personal digital worker assigned to the user’s identity. The user conducts a dialogue with it, defines goals, sets constraints, schedules execution, monitors progress, and receives results. The agent preserves continuity between sessions, uses authorized enterprise capabilities, and accumulates governed interaction experience.

### 1.1. Technology Foundation

The foundation is [Hermes Agent](https://hermes-agent.nousresearch.com/docs/) under the MIT license. Hermes provides a model-provider-independent agent runtime, tools, an MCP client, persistent memory, skills, schedules, subagents, Web Dashboard, and API.

The user works with the agent through [Web Dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard), [API Server](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server), a terminal, or SSH. All channels connect to the same Hermes Agent Runtime and the same user-session model, so switching interfaces preserves the work context and state.

#### Hermes Agent Loop

![Hermes Agent Loop](https://raw.githubusercontent.com/sazontov/portfolio/refs/heads/main/Agent-Loop.png)

The agent loop represents the recurring internal logic for executing one user turn:

`context → model-based decision → action → observation → updated context`.

Before the first iteration, Hermes adds the user message to the history and builds the effective context from system instructions, the active part of the conversation, relevant memory, selected skills, and schemas of available tools. As the context-window limit approaches, the runtime compresses the history while preserving information required to continue the work.

Each iteration includes:

1. sending the current context, constraints, and descriptions of available actions to the model;
2. receiving a text response, a clarification request, or one or more tool calls;
3. validating the parameter structure and the applicable user-approval policy;
4. executing authorized actions;
5. including the result, controlled error, or rejection in the context of the next iteration.

The loop ends with a final response, a request for user participation, achievement of the completion criterion, exhaustion of the configured limit, cancellation, or a controlled error. The runtime also handles retries, model fallback, progress callbacks, and state persistence. Details are provided in [Hermes Agent Loop Internals](https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop).

### 1.2. Technical Pipeline

The primary route of an interactive request is:

`Access Layer → Hermes Interaction Interface → Custom Session Manager / Hermes Agent Runtime → Base Model Client / MCP Connection Manager / A2A Adapter → Hermes Interaction Interface → Access Layer`.

1. Access Layer receives a request from a web, REST, WebSocket, terminal, or SSH channel and forwards it to Hermes Interaction Interface of the dedicated User Hermes Agent. The message is accompanied by the verified user context and a session identifier when the conversation is being continued.
2. Hermes Interaction Interface calls Custom Session Manager. The component creates, selects, or restores a session and retrieves its metadata and history. Persistent Session Memory is loaded through MCP Memory Manager.
3. Hermes Interaction Interface passes the message and attached input to Hermes Agent Runtime. The runtime requests relevant User Memory, Agent Memory, and Interaction History from MCP Memory Manager and available skill definitions and content from MCP Skill Repository.
4. MCP Memory Manager and MCP Skill Repository use MCP Connection Manager. It establishes a client session with HTTP/SSE Transport Server, discovers authorized MCP Server capabilities, and retrieves data through the corresponding MCP servers.
5. Hermes Agent Runtime assembles the model-turn context and passes it to Base Model Client. The client converts the internal Hermes representation into the active model format and calls Computational Services Runtime, which returns a model message, tool calls, usage metadata, or a controlled error.
6. Tool calls are sent through MCP Connection Manager to MCP Server. The call preserves the user–agent context, passes capability authorization and pre-validation and post-validation chains, and then returns the result to the agent loop.
7. When execution requires an independent agent, Hermes Agent Runtime calls A2A Adapter. The adapter retrieves the target agent’s Agent Card, sends a Message or Task through Other A2A Adapter, and returns statuses, streamed events, and Artifacts.
8. The observation from the model, MCP capability, or another agent is included in the next iteration. The loop continues until a result is produced or user participation is required.
9. Custom Session Manager and MCP Memory Manager persist messages, tool calls, results, execution metadata, Session Memory, and Interaction History. Significant persistent information is written to the authorized User Memory or Agent Memory scope.
10. Hermes Interaction Interface sends the progress stream, clarification, approval request, or final result through Access Layer to the original user channel.

A scheduled task enters the pipeline when Hermes Agent Runtime is started by a scheduler event. Each run receives its own execution identifier and then follows the same context-restoration, agent-loop, persistence, and result-delivery stages.

### 1.3. Security

Identity Provider authenticates the user, while Access Layer validates the token and routes the request to the instance assigned to the user identity. User and agent contexts are preserved during subsequent access to platform data and operations.

A dedicated Kubernetes Pod isolates the processes, working files, active tool sessions, and network connections of a specific agent. The workload is assigned separate Service Account, NetworkPolicy, resource requests, limits, quotas, and timeouts. This boundary contains failures, uncontrolled agent loops, and resource exhaustion and enables accurate usage accounting.

Persistent memory, Knowledge Base, skills, and history are stored in Agent Data Store. User Hermes Agent accesses them through specialized MCP capabilities; PostgreSQL credentials remain with MCP services. Capability Auth maps the user, agent, and requested capability, while Tool Guard Middleware validates the request before execution and the result before returning it to the agent. Detailed call processing is described in [C3 MCP Server](C3-MCP-Server).

Model requests and model responses pass through Computational Services Runtime policies. Input and output LLM guardrails are described in [C3 Computational Services Runtime](C3-Computational-Services-Runtime). Secrets Management System, implemented with HashiCorp Vault, supplies services with secrets and certificates. Logging and Monitoring Service correlates logs and metrics with user, agent, session, execution, MCP call, and model request identifiers.

### 1.4. Integration Purposes

The integration between Access Layer and Hermes Interaction Interface creates a single secure entry point for browser, API, WebSocket, terminal, and SSH access. Access Layer is responsible for the external network boundary and routing to the required user instance, while Hermes Interaction Interface converts requests from different channels into a common message and session model. The user can continue the same work through another interface while preserving history, state, and access rules.

The connection between Hermes Agent Runtime and Computational Services Runtime through Base Model Client separates the agent loop from a specific model provider. Hermes creates a model request in its own structure, Base Model Client adapts the format, and Computational Services Runtime selects an internal or external model, applies operational policies, and returns a unified result. Replacing the model does not require changes to the personal-agent logic.

Integration with MCP Server separates executable agent code from memory, knowledge, skills, and enterprise operations. MCP Connection Manager discovers available capabilities and maintains client sessions; MCP Memory Manager and MCP Skill Repository use this route for governed data reads and writes. Centralization provides consistent access validation, audit, and the ability to replace the agent Pod without losing accumulated state.

A2A Adapter enables interaction with independent agents over the [A2A Protocol](https://a2a-protocol.org/latest/). The adapter first retrieves an Agent Card and determines the supported capabilities of the other agent, then sends a Message or Task and receives execution state, streamed events, and Artifacts. The mechanism delegates a specialized part of the work to an agent with its own runtime and lifecycle without exposing the internal state of User Hermes Agent or coupling participants to a shared implementation.

Integrations with Secrets Management System and Logging and Monitoring Service provide operational governance. The former prevents persistent secrets from being stored in the agent configuration and supports centralized rotation. The latter collects events, metrics, and component states to reconstruct the complete path of a user task from the input message to model and tool calls.

### 1.5. Core Use Cases

#### UC-P1. Dialogue, Session Configuration, and Goal Definition

**Goal:** start or continue a meaningful dialogue, apply permitted settings, and agree on the goal of subsequent work.

**Primary actor:** user.

**Participants:** User Hermes Agent.

**Trigger:** the user sends a message in an existing or new session.

**Preconditions:**

- the user is authenticated and has access to the personal agent;
- the User Hermes Agent instance is available;
- permitted models, tools, and skills are assigned to the user.

**Main success scenario:**

1. The user selects an existing session or creates a new one, configures available settings, and sends a message containing the goal.
2. User Hermes Agent restores or creates the session, applies permitted settings, and returns its understanding of the goal, a substantive response, or one specific clarification request.
3. The user confirms the interpretation of the goal or provides the requested clarification.
4. User Hermes Agent updates the context and returns a final response or an execution plan with explicitly identified constraints and actions requiring approval.
5. The user accepts the response, adjusts the plan, or confirms transition to execution.
6. User Hermes Agent confirms the accepted state, persists the dialogue, and provides the result or the identifier of the prepared task.

**Alternative scenarios:**

- the selected setting is outside the assigned policy — the agent displays permitted values and waits for the user’s selection;
- the context is insufficient — the agent formulates a clarification question and continues the scenario after receiving the answer;
- an attachment does not meet the supported format or limit — the agent reports the constraint and proposes an acceptable transfer method;
- the model service is temporarily unavailable — the agent applies the configured fallback or returns a controlled status.

**Postconditions:** the goal and constraints are recorded in the session; the user has received a response or an agreed plan; the state is available for continuing the dialogue.

#### UC-P2. Task Scheduling

**Goal:** schedule one-time or recurring execution of a personal task and obtain an observable schedule.

**Primary actor:** user.

**Participants:** User Hermes Agent, Hermes scheduler.

**Trigger:** the user asks to perform an action at a specified time or create a recurring schedule.

**Preconditions:**

- the user is authenticated;
- the task is formulated in an executable form;
- the selected result-delivery channel is available to the agent.

**Main success scenario:**

1. The user provides the task description, date and time or recurrence rule, time zone, and expected delivery method.
2. User Hermes Agent normalizes the schedule and shows the user the exact task wording, time zone, next run, recurrence rule, and result channel.
3. The user confirms the proposed schedule.
4. User Hermes Agent creates the task and returns its identifier, state, next-run time, and available management commands.
5. At the scheduled time, the scheduler starts the agent loop and publishes execution state in the user session.
6. User Hermes Agent completes the task and delivers the result or a controlled error status through the selected channel.

**Alternative scenarios:**

- the time expression is ambiguous — the agent displays its interpretation and requests a time zone or exact time;
- the user rejects the proposed schedule — the agent retains the original task without activation and accepts a correction;
- the required capability is temporarily unavailable — the run follows the configured retry policy, and the user receives its state;
- the task is paused by the user — the scheduler retains the configuration and skips runs until resumption.

**Postconditions:** the schedule is associated with its owner; the next-run time and state are available to the user; each run has an independent status and result.

#### UC-P3. Composite Task Execution

**Goal:** obtain the result of a task requiring multiple model, tool, or inter-agent actions.

**Primary actor:** user.

**Participants:** User Hermes Agent, MCP Server, and Other Hermes Agent when required.

**Trigger:** the user confirms execution of the agreed goal.

**Preconditions:**

- the user is authenticated;
- the goal, completion criteria, and constraints are agreed;
- the required models and authorized capabilities are available to the agent;
- an approval policy is defined for significant actions.

**Main success scenario:**

1. The user provides the goal and completion criteria or confirms a previously proposed plan.
2. User Hermes Agent analyzes dependencies and returns a sequence of stages, expected results, and a list of actions that will require user participation.
3. The user confirms the plan or provides an adjustment.
4. User Hermes Agent executes the agent loop, invokes models and authorized tools, and sends progress events to the user.
5. When a significant action is reached, User Hermes Agent shows the specific operation, its parameters, and expected effect.
6. The user approves or rejects the action.
7. User Hermes Agent executes the approved branch or revises the plan and then returns the outcome, Artifacts, and information about the achieved criteria.
8. The user accepts the result or provides comments.
9. User Hermes Agent records the result or creates the next clarification cycle and reports the current task state.

**Alternative scenarios:**

- a tool returns a controlled error — the agent applies retry or fallback or proposes an alternative to the user;
- a separate part requires an independent worker — A2A Adapter sends a Task and includes the resulting Artifact in the overall result;
- the user rejects an action — the agent removes the branch and presents a revised plan;
- the configured limit is reached — the agent returns the achieved state, incomplete items, and a recommendation for continuation.

**Postconditions:** the result and history are associated with the execution identifier; user decisions and tool actions are traceable; the state can be continued or completed.

### 1.6. User Capabilities

User capabilities are confirmed by the Hermes documentation:

- **browser chat, streamed Markdown output, tool-call cards, clarification requests, and approval prompts** — [Web Dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard);
- **creation, selection, resumption, renaming, export, and deletion of sessions** — [Web Dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard) and [Sessions API](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server);
- **model selection and management of available agent settings** — [Configuring Models](https://hermes-agent.nousresearch.com/docs/user-guide/configuring-models);
- **a persistent goal that continues work between turns** — [Persistent Goals](https://hermes-agent.nousresearch.com/docs/user-guide/features/goals);
- **planning and tracking stages of a composite task through `todo`** — [Built-in Tools Reference](https://hermes-agent.nousresearch.com/docs/reference/tools-reference);
- **a visual task board and collaboration among named agents** — [Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban);
- **one-time and recurring tasks with pause, resume, edit, trigger, and remove operations** — [Scheduled Tasks](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron);
- **delivery of a task result to the originating chat, a file, or a configured channel** — [Scheduled Tasks](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron);
- **web, browser, terminal, file, memory, and other tools** — [Tools & Toolsets](https://hermes-agent.nousresearch.com/docs/user-guide/features/tools);
- **on-demand inclusion of procedures and management of custom skills** — [Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills);
- **memory of preferences, projects, and learned facts across sessions** — [Persistent Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory);
- **delegation of parallel work to isolated subagents** — [Subagent Delegation](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation);
- **management of sessions and background tasks from an external interface over REST and SSE** — [Hermes API Server](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server).

### 1.7. Separation of Agent Code and Governed Data

The primary principle of the Hermes extension is:

> **The agent is executable code; memory, knowledge, history, and skills are data.**

User Hermes Agent code is built, tested, versioned, and deployed as a replaceable software artifact. User Memory, Agent Memory, Session Memory, Interaction History, Knowledge Base, and skills are stored in PostgreSQL within Agent Data Store and have their own scopes, versions, publication states, and retention periods. The agent accesses these data through MCP interfaces.

This separation preserves knowledge when code is updated or a Pod is replaced, provides centralized access auditing, enables independent backup and recovery of data, supports governed distribution of Shared Skills, and enables systematic analysis of experience by AI Evolution Agent.

Custom Hermes modules implement this principle through runtime extension points:

- **Custom Session Manager** extends `gateway.session.SessionStore` and `AsyncSessionStore` by introducing `SessionPersistence`. The component associates dialogue creation, selection, resumption, renaming, reset, and completion with persistent Session Memory and Interaction History. Session state continues to exist independently of the Hermes process.
- **MCP Memory Manager** connects `agent.memory_manager.MemoryManager` to a custom `MemoryProvider`. It retrieves relevant User Memory and Agent Memory before a model turn, writes Interaction History after an action, synchronizes Session Memory, and forwards operations to MCP Connection Manager. Memory becomes a governed dataset for security, observability, and evolution.
- **MCP Skill Repository** introduces the `SkillStore` ABC and the `MCPSkillStore` implementation and adapts `tools.skills_tool`, `tools.skill_manager_tool`, `agent.skill_utils`, and `agent.prompt_builder`. The repository discovers, reads, creates, modifies, versions, and activates Base, Shared, and User Skills through Skills MCP Server. The database is the source of truth, while the runtime retrieves content on demand.
- **MCP Connection Manager** extends the standard `tools.mcp_tool` and manages client sessions, capability discovery, reconnection, and namespaced routing. Requests to memory, skills, and enterprise tools pass through it.
- **A2A Adapter** extends Hermes Plugin API with client and server capabilities from `a2aproject/a2a-python`. The component handles Agent Card, Message, Task, statuses, streamed events, and Artifact during interaction between independent agents.

### 1.8. Isolated Execution Instance

The architecture assigns a separate User Hermes Agent instance in a Kubernetes Pod to each user identity. This corresponds to the long-running nature of a personal agent process: Hermes maintains active tool sessions, working files, background operations, local connections, and its own execution context.

The Pod boundary provides unambiguous process attribution, a separate workload identity, individual network policies, resources and quotas, failure containment, independent version updates, and accurate accounting of model and tool costs. Persistent data are externalized to Agent Data Store, so the Pod remains a replaceable compute unit.

Hermes supports independent profiles with their own config, credentials, memory, sessions, and skills: [Profiles: Running Multiple Agents](https://hermes-agent.nousresearch.com/docs/user-guide/profiles). In this architecture, logical profile isolation is reinforced by Kubernetes workload isolation and secure access to external state.

### 1.9. Memory, Skills, and Knowledge Base

Hermes built-in memory is intended for compact context that continuously participates in prompt construction. Skills contain longer procedures and are loaded on demand according to the progressive-disclosure principle. The memory-provider interface retrieves context before a turn, synchronizes interaction after the response, and handles session completion: [Persistent Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory), [Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills), [Memory Providers](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers).

Agent Data Store separates data by purpose:

- **User Memory** — long-term facts about the user, preferences, settings, goals, and persistent personal context;
- **Agent Memory** — observations, decisions, execution experience, learned context, and persistent internal agent state;
- **Session Memory** — temporary context, working state, and intermediate results of an active session;
- **Interaction History** — messages, tool calls, responses, and interaction events;
- **Knowledge Base** — structured facts, entities, relations, rules, hypotheses, and domain models;
- **Base Skills** — the initial trusted set of platform skills;
- **Shared Skills** — governed reusable versions for a group of agents or a domain;
- **User Skills** — personal instances, settings, and adaptations for a specific user.

Before a model turn, MCP Memory Manager retrieves the relevant memory volume, while MCP Skill Repository discovers suitable skills by metadata and loads their content when required. Knowledge Base is queried as a structured source of facts and rules. After execution, Interaction History and Session Memory record the course of work, while confirmed information is written to the corresponding memory or knowledge scope.

Centralized storage creates a common source for observability and evolution. AI Evolution Agent identifies recurring successful working methods, contradictions, and outdated information and creates proposals for improving memory, Knowledge Base, and Shared Skills. Governed publication distributes validated knowledge among agents while preserving personal-data boundaries.

## 2. AI Assistant Embedded in a Business Application

The AI assistant provides contextual assistance directly within a web, mobile, or desktop application. The user continues working with familiar business objects, while the application sends the assistant a question, the context of the current screen, and the user identity. In response, it receives guidance, a clarification request, a proposed action, execution state, or the result of an authorized operation.

The module’s primary purpose is production execution of embedded AI assistants. Workflow design and testing are performed in Data & AI Lab; its architecture and processes are described in [C3 Data & AI Lab](C3-Data-&-AI-Lab). AI Automation Runtime runs published and controlled versions.

### 2.1. Technology Foundation

Automation Engine is built on n8n. A published workflow receives a request through Chat Trigger, Webhook, or API, connects model-based and deterministic steps, and performs branching, validations, human approval, MCP calls, and error handling. The core mechanisms are described in [n8n Advanced AI](https://docs.n8n.io/advanced-ai/), [Chat Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.chattrigger/), and [AI Agent node](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/).

Supabase provides an application backend for long-running dialogues and asynchronous operations: PostgreSQL, Data API, Auth, Row Level Security, Realtime, Storage, and Edge Functions. Computational Services Runtime performs model inference, MCP Server provides authorized platform capabilities, and Business Application remains responsible for the domain user interface and business objects.

n8n is distributed as a self-hosted fair-code product under the Sustainable Use License. Production-use conditions are recorded in the technology registry and verified against the [n8n license](https://docs.n8n.io/sustainable-use-license/).

### 2.2. Technical Pipeline

The primary request route is:

`Business Application → Access Layer → Automation Engine → Supabase / Computational Services Runtime / MCP Server → Access Layer → Business Application`.

1. Business Application creates an assistant request from the user message and the available context of the current screen. The verified identity, session identifier, and integration-contract version are sent through Access Layer.
2. Access Layer forwards the request to the published Automation Engine entry point. Chat Trigger, Webhook, or API creates an n8n execution and associates it with the user session.
3. Automation Engine reads the published workflow definition, execution state, execution history, and chat memory from the AI Automation database. Application records and interface state are requested from Supabase through Data API.
4. The workflow validates the input structure, normalizes the context, and selects a deterministic or agent-based branch. An invalid request is terminated before the model call with a controlled response to the application.
5. AI Agent node or another model node sends the prompt, available tools, and model parameters to Computational Services Runtime through LiteLLM Proxy API. The runtime returns a model response, tool call, usage metadata, or an error.
6. A request for a platform operation is sent from Automation Engine to HTTP/SSE Transport Server. MCP Server validates the user–agent context, executes the authorized capability, and returns the result to the n8n execution.
7. When an operation requires a user decision, Automation Engine pauses the corresponding branch and returns the action description, parameters, and expected effect to Business Application. After approval, the application resumes the same execution.
8. Automation Engine writes dialogue and execution state to AI Automation. Supabase stores application data and publishes a Realtime event when the interface requires an asynchronous update.
9. A response, clarification request, operation approval, progress event, or final result returns through Access Layer to Business Application. The application displays the result in the context of the original business object.

### 2.3. Security

Business Application sends the verified user context through Access Layer. The platform associates the request with a published assistant version and a specific session. Workflow input is validated before the model call, and parameters of significant operations are validated again before execution.

For actions that affect business state, n8n supports pausing and requesting a user decision through [human-in-the-loop for tool calls](https://docs.n8n.io/advanced-ai/human-in-the-loop-tools/). Approval applies to a specific action and its parameters, so modifying the request requires a new decision.

Supabase Auth associates the application session with a JWT. PostgreSQL grants and Row Level Security restrict tables and rows: [Securing your API](https://supabase.com/docs/guides/api/securing-your-api). Realtime channels use dedicated authorization policies: [Realtime Authorization](https://supabase.com/docs/guides/realtime/authorization). Server-side credentials remain with backend components, while the client receives only keys and claims for its scope.

MCP calls preserve the user–agent context, while model requests pass through Computational Services Runtime policies. Secrets Management System provides Automation Engine and Supabase with the required secrets and certificates. Logging and Monitoring Service correlates the n8n execution ID with model calls, MCP operations, data changes, and notifications.

### 2.4. Integration Purposes

The connection between Business Application and Automation Engine through Access Layer embeds AI into an existing domain interface without moving business logic into a chat. The application selects which context of the current object may be transferred and displays the response alongside the user’s business operation. Automation Engine receives a standardized request and returns messages and events in the format defined by the application integration contract.

Integration between Automation Engine and Supabase supports dialogues and operations that last longer than a single HTTP request. n8n manages the sequence of steps, while Supabase persists application state and transmits changes through Realtime. The user can close the screen, return to work, and receive the current result without maintaining one network connection for the entire execution period.

Computational Services Runtime is placed between n8n and the models so that workflows use a unified model interface. This route centralizes model selection, routing, limits, usage accounting, and LLM guardrails. A published assistant retains the same logic when the internal model or external provider changes.

Integration with MCP Server provides platform data and operations to the assistant as controlled capabilities. Automation Engine discovers available tools, resources, and prompts through HTTP/SSE Transport Server and invokes only authorized functions. A domain change is executed by the service that owns the corresponding object, while n8n coordinates the dialogue, approval, and return of the result.

Secrets Management System and Logging and Monitoring Service complete the production route. External API secrets and service certificates are delivered centrally to the runtime, while logs and metrics correlate the user message, n8n execution, model response, MCP call, and application-state change.

### 2.5. Core Use Cases

#### UC-A1. Receiving Contextual Guidance

**Goal:** receive an explanation or recommendation concerning the current object directly in the business application.

**Primary actor:** business-application user.

**Participants:** Business Application, AI assistant.

**Trigger:** the user sends a question from the business-object interface.

**Preconditions:**

- the user is authenticated in Business Application;
- a published assistant version is assigned to the application;
- Business Application can create an authorized context for the current object.

**Main success scenario:**

1. The user opens the assistant in the context of the current object and sends a question.
2. Business Application confirms receipt of the request, and the AI assistant analyzes the provided context and returns a substantive response or one clarification request.
3. The user provides the requested clarification.
4. The AI assistant continues the same dialogue and returns a streamed final response containing the conclusion and permitted next actions.
5. The user closes the dialogue or asks a related question.
6. Business Application persists the session state and displays the response in the context of the original object.

**Alternative scenarios:**

- the provided context is insufficient — the assistant requests a specific missing value;
- the user does not have access to the required object — the application returns a controlled rejection without sending data to the model;
- the model service is temporarily unavailable — the workflow applies the configured error handler and reports the status to the user;
- the dialogue requires a specialist — the workflow routes the request to the designated human fallback branch.

**Postconditions:** the response is displayed to the user and associated with the session; the business-object state remains unchanged.

#### UC-A2. Executing an Authorized Business Operation

**Goal:** prepare, approve, and execute an assistant-supported operation on a business object.

**Primary actor:** business-application user.

**Participants:** Business Application, AI assistant, service that owns the business operation.

**Trigger:** the user formulates a command or selects an action proposed by the assistant.

**Preconditions:**

- the user is authenticated;
- the operation is included in the published workflow;
- the user has the required domain permission;
- approval is configured for a significant change.

**Main success scenario:**

1. The user requests an operation on the current object.
2. The AI assistant extracts the parameters and shows the user a proposed action, expected effect, and values requiring verification.
3. The user corrects the parameters or approves the proposal.
4. The AI assistant performs repeated validation, invokes the authorized capability, and returns execution state.
5. The user receives the result in the application interface and sees the updated business-object state.
6. Business Application confirms completion of the operation and preserves the association between the result and the user session.

**Alternative scenarios:**

- required parameters are missing — the assistant displays the missing values and waits for a response;
- the user rejects the proposal — the workflow terminates the branch without changing the object;
- the required permission is absent — the system returns a rejection with a permitted next action;
- a version conflict is detected — the application displays the current state and proposes regenerating the operation;
- the operation is executed asynchronously — the user receives an identifier and a Realtime notification when the status changes.

**Postconditions:** the approved operation is executed once or completed with a controlled status; the result is reflected in Business Application and associated with the execution ID.

### 2.6. User Capabilities

User capabilities of the embedded assistant are confirmed by the n8n and Supabase documentation:

- **chat in the application’s own interface or hosted chat** — [n8n Chat Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.chattrigger/);
- **a coherent dialogue with session memory** — [Chat Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.chattrigger/) and [Chat Memory Manager](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.memorymanager/);
- **streamed display of the response during execution** — [Streaming responses](https://docs.n8n.io/workflows/components/streaming/);
- **selection of authorized tools by the agent** — [n8n AI Agent node](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/);
- **invocation of internal and external APIs for an application operation** — [Call APIs from AI workflows](https://docs.n8n.io/advanced-ai/examples/api-workflow-tool/);
- **user approval of selected tool calls** — [Human-in-the-loop for tool calls](https://docs.n8n.io/advanced-ai/human-in-the-loop-tools/);
- **routing a question to a human through a fallback branch** — [Human fallback](https://docs.n8n.io/advanced-ai/examples/human-fallback/);
- **receiving updates without periodic polling** — [Supabase Realtime](https://supabase.com/docs/guides/realtime/subscribing-to-database-changes);
- **working with files within application policies** — [Supabase Storage](https://supabase.com/docs/guides/storage);
- **access to authorized rows of application data** — [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security).

### 2.7. Application State and Supabase User Services

Supabase connects stateless Business Application API calls with long-running workflow execution. n8n is responsible for the sequence of actions, while Supabase provides persistent application state, a secure Data API, user identity, event delivery, and file services.

PostgreSQL stores sessions, messages, execution state, and application records: [Database](https://supabase.com/docs/guides/database/overview). Data API provides a data interface and applies RLS: [Data REST API](https://supabase.com/docs/guides/api). Auth manages application identity: [Supabase Auth](https://supabase.com/docs/guides/auth). Realtime transmits state changes: [Subscribing to Database Changes](https://supabase.com/docs/guides/realtime/subscribing-to-database-changes). Storage stores attachments under access policies: [Supabase Storage](https://supabase.com/docs/guides/storage). Edge Functions execute compact server-side handlers: [Edge Functions](https://supabase.com/docs/guides/functions).

The common PostgreSQL foundation coordinates Data API, Auth, Storage metadata, and Realtime. Row Level Security applies to user and server requests according to the role and JWT, while Automation Engine receives only the data required by a specific workflow.

## 3. AI Enterprise

AI Enterprise forms a governed digital organization from people and autonomous agents. Corporate goals are decomposed into projects and tasks, tasks are assigned to roles and workers, execution is started through adapters, and statuses, approvals, costs, results, and decision history are available in a unified management system.

### 3.1. Technology Foundation

The foundation is [Paperclip](https://github.com/paperclipai/paperclip) under the MIT license. Paperclip manages companies, missions, goal hierarchies, organizational structures, roles, tasks, comments, approvals, budgets, heartbeat runs, execution states, costs, and audit events.

Paperclip separates organization management from direct work execution. Each agent connects through an adapter with its own configuration. The model supports local CLI/session adapters, processes and scripts, HTTP/webhook calls, and external adapter plugins. Agents of different types and runtimes can work within the same organization: [Paperclip Product Definition](https://github.com/paperclipai/paperclip/blob/master/doc/PRODUCT.md#agent-execution), [Bring Your Own Agent](https://github.com/paperclipai/paperclip#-bring-your-own-agent).

In the target architecture, Other Hermes Agent is the primary worker for corporate tasks. Paperclip assigns work to it according to its role and transfers context through Hermes SSH Adapter. User Hermes Agent participates in the corporate process for explicitly personal user tasks; the primary digital-organization flow uses separate Other Hermes Agent instances.

#### Enterprise Multi-Agent Model

A personal agent augments one user. AI Enterprise extends the agent-based approach to the organizational level: specialized agents receive roles, managers, areas of responsibility, budgets, and measurable outcomes. Work is decomposed, executed in parallel, transferred between workers, validated, and kept associated with the business goal.

The multi-agent model is an independent direction in the evolution of enterprise AI. It enables the organization to:

- direct agent work through strategic and operational goals;
- improve quality through professional specialization;
- use reporting lines for delegation and escalation;
- execute related parts of an initiative in parallel;
- combine autonomous execution with approvals, budgets, and audit;
- transform accumulated results, skills, and knowledge into an organizational asset.

#### Selecting Hermes for Primary Execution

Paperclip supports a heterogeneous set of agents, while the target architecture standardizes the primary workload on Hermes. At the time this article was prepared, Hermes provided the best fit for the combined requirements of the open source platform: MIT license, a mature agent loop, model-provider independence, MCP client, tools, persistent memory, memory providers, skills, schedules, profiles, API, user interface, and delegation.

The criteria are confirmed by [Hermes Agent documentation](https://hermes-agent.nousresearch.com/docs/), [Agent Loop Internals](https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop), [MCP integration](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp), [Memory Providers](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers), [Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills), [Scheduled Tasks](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron), and [Profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles).

### 3.2. Technical Pipeline

The primary route of a corporate task is:

`Access Layer → Paperclip Server → Hermes SSH Adapter → Other Hermes Agent → Hermes SSH Adapter → Paperclip Server → Access Layer`.

1. Access Layer receives an operator request to Paperclip GUI or API and passes the verified user context to Paperclip Server.
2. Paperclip Server creates or updates a corporate task, associates it with the company scope, project, and goal, and validates the worker, dependencies, approvals, and available budget.
3. When the conditions are satisfied, Paperclip creates a heartbeat run. The Other Hermes Agent configuration, Task, goal context, execution context, and persisted session state are passed to Hermes SSH Adapter.
4. Hermes SSH Adapter converts the Paperclip execution model into a Hermes CLI command, establishes an authenticated SSH connection to the target instance, and sends the task.
5. Other Hermes Agent restores the working session and executes the standard agent loop. Model requests are sent to Computational Services Runtime, while data and enterprise operations are accessed through MCP Server.
6. When part of the task requires another independent worker, A2A Adapter discovers it through its Agent Card, sends the Task, and receives status, streamed events, and Artifacts. The received results are included in the original execution.
7. Other Hermes Agent returns command output, progress events, status, usage, Artifacts, and session state through Hermes SSH Adapter. The adapter converts them into the Paperclip run model.
8. Paperclip Server updates the task and costs and determines the next transition: continuation, `in_review`, `done`, `blocked`, retry, escalation, or stop.
9. Access Layer returns the updated task card, results, pending approvals, and cost indicators to the operator.

Hermes SSH Adapter is created on the basis of the open source [`hermes-paperclip-adapter`](https://github.com/NousResearch/hermes-paperclip-adapter). The target implementation adapts `execute()` and `testEnvironment()` and adds an SSH execution client so that Paperclip can manage Hermes running in a separate Kubernetes workload.

### 3.3. Security

Identity Provider authenticates the operator, while Access Layer passes the verified user context to Paperclip Server. Management objects belong to a defined company scope, tasks are assigned to a specific agent, and state-changing actions are associated with an actor and persisted in the activity log.

Before a heartbeat, Paperclip validates agent state, dependencies, budget, and approvals. The budget hard limit stops new executions when the configured boundary is reached: [Paperclip Cost Control](https://github.com/paperclipai/paperclip#-cost-control). Review gates and operator decisions govern transitions between task states.

Hermes SSH Adapter uses an authenticated SSH connection. Other Hermes Agent runs with separate Service Account, Pod, NetworkPolicy, secrets, quotas, and resource limits. The worker accesses enterprise data and operations through MCP Server within the assigned agent scope.

Secrets Management System supplies the adapter and agents with keys, certificates, and other credentials. Logging and Monitoring Service receives heartbeat, task status, approvals, usage, costs, adapter calls, and errors and correlates the Paperclip task with its run, Hermes session, MCP calls, and Artifacts.

### 3.4. Integration Purposes

The connection between Access Layer and Paperclip Server provides operators with a unified secure interface for managing the digital organization. Through it, the user sees goals, roles, tasks, budgets, approvals, and results rather than individual technical agent calls. This supports management of autonomous work in enterprise terms and preserves a unified decision context.

Integration between Paperclip Server and Other Hermes Agent through Hermes SSH Adapter separates the management model from the agent runtime. Paperclip decides to whom and under what conditions work is assigned; Hermes performs the professional task. The adapter translates Task and execution context into a Hermes CLI/SSH call and then normalizes output, states, usage, and Artifacts back into the Paperclip model. Paperclip therefore preserves a unified task lifecycle when different types of workers are connected.

Computational Services Runtime and MCP Server provide computations and enterprise capabilities to Other Hermes Agent. The former unifies access to models and applies model policies. The latter associates every data request or operation with the agent identity and an authorized capability. Organizational task assignment therefore does not replace the agent’s domain permissions.

A2A is used for direct interaction between independent agents within an execution. An agent discovers a partner through its Agent Card, sends it a formalized Task, observes its state, and receives an Artifact. The protocol gives agents with different owners and implementations a common collaboration mechanism, while Paperclip continues to account for the overall result in the original corporate task.

Integrations with Secrets Management System and Logging and Monitoring Service support secure operation of the distributed team. Centralized secret delivery enables rotation of SSH and service credentials, while end-to-end log correlation shows which goal produced the task, which agent received it, which resources were used, and which decision completed the execution.

### 3.5. Core Use Cases

#### UC-E1. Forming a Digital Organization

**Goal:** create a governed agent structure associated with the enterprise mission and goals.

**Primary actor:** AI Enterprise operator.

**Participants:** Paperclip Server, business-domain owners.

**Trigger:** the operator creates a new digital organization, domain, or team.

**Preconditions:**

- the operator is authenticated and authorized to manage the company scope;
- the mission and business goals are defined;
- available adapter types are registered.

**Main success scenario:**

1. The operator defines the name, mission, and high-level goals of the digital organization.
2. Paperclip Server creates a draft company scope, builds the initial goal hierarchy, and displays the result to the operator.
3. The operator adds roles, reporting lines, agents, budgets, approval policies, and adapter configurations.
4. Paperclip Server validates the structure and returns an updated organizational model or specific violations after each change.
5. The operator corrects the identified violations and requests activation.
6. Paperclip Server revalidates goals, reporting lines, assignments, and policies, activates the organization, and reports readiness for task assignment.

**Alternative scenarios:**

- a role has no worker — the system retains the open position and displays it in the structure;
- adapter validation fails — the system saves the configuration as a draft and returns the reason;
- a reporting line creates a cycle — the system blocks the change and displays the conflicting relationships;
- the policy requires additional approval — activation enters a decision-pending state.

**Postconditions:** the active digital organization contains a mission, goal hierarchy, roles, agents, adapters, budgets, and policies and is ready for work assignment.

#### UC-E2. Assigning and Executing a Corporate Task

**Goal:** associate work with a corporate goal, assign an autonomous worker, and receive a controlled result.

**Primary actor:** AI Enterprise operator.

**Participants:** Paperclip Server, Hermes SSH Adapter, Other Hermes Agent.

**Trigger:** the operator creates a task or moves a prepared task into a ready state.

**Preconditions:**

- the digital organization and goal hierarchy are active;
- Other Hermes Agent is registered with a role, capabilities, and adapter;
- the budget permits execution;
- blocking dependencies are complete.

**Main success scenario:**

1. The operator defines the goal, description, completion criteria, priority, due date, and preferred worker.
2. Paperclip Server validates the task’s association with the goal hierarchy, dependencies, budget, and worker capabilities and displays a ready task card or the reasons for blocking.
3. The operator confirms assignment to Other Hermes Agent and moves the task into execution.
4. Paperclip Server creates a heartbeat run, starts the agent through Hermes SSH Adapter, and returns the run ID and initial state to the operator.
5. Other Hermes Agent performs the work, while Paperclip Server displays progress events, usage, intermediate Artifacts, and status changes to the operator.
6. When a review gate is reached, Paperclip Server presents the result and decision options to the operator.
7. The operator accepts the result or returns the task for revision with a comment.
8. Paperclip Server records the decision, completes the task or starts the next cycle, and displays the final status and costs.

**Alternative scenarios:**

- a dependency remains in progress — the system assigns the task the `blocked` state and displays the blocking object;
- the budget is exhausted — a new run is not started, and the operator receives the reason and available actions;
- the agent is temporarily unavailable — retry, reassignment, or escalation is applied according to policy;
- the agent requests approval — Paperclip moves the task into a waiting state and notifies the authorized user;
- the result does not satisfy the criteria — the operator returns the task with comments while retaining the previous Artifact and history.

**Postconditions:** the task has a final or governed intermediate state; the result, Artifacts, costs, and decision history are available to the operator.

#### UC-E3. Control, Approval, and Intervention

**Goal:** assess the state of autonomous work and make a management decision.

**Primary actor:** operator or authorized approver.

**Participants:** Paperclip Server, assigned agent.

**Trigger:** Paperclip reports a pending approval, blocked task, budget alert, error, or `in_review` result.

**Preconditions:**

- the user is authenticated;
- the object belongs to an accessible company scope;
- the user’s role permits the selected management action.

**Main success scenario:**

1. Paperclip Server notifies the user of an event requiring a decision.
2. The user opens the event card.
3. Paperclip Server displays the task or agent state, comments, Artifacts, usage, costs, event reason, and permitted actions.
4. The user selects approval, rejection, return, suspension, reassignment, or budget modification and adds a comment.
5. Paperclip Server validates authorization and transition admissibility, applies the decision, and returns the new state of the affected objects.
6. The user receives confirmation and sees the next scheduled step or final completion.

**Alternative scenarios:**

- the state changed concurrently — the system returns the current version and proposes repeating the decision;
- authorization restricts the action — the system rejects the command and displays available options;
- the budget is increased — the system permits the next heartbeat according to policy;
- the task is reassigned — the next run is sent to the new worker while preserving history.

**Postconditions:** the decision is recorded with the actor, time, and reason; task, agent, approval, and budget states are consistent.

### 3.6. User Capabilities

AI Enterprise capabilities are confirmed by the Paperclip documentation:

- **management of multiple companies from one deployment** — [Multi-Company](https://github.com/paperclipai/paperclip#-multi-company);
- **definition of a mission and association of work with a goal hierarchy** — [Goal Alignment](https://github.com/paperclipai/paperclip#-goal-alignment);
- **a visual organizational structure with roles and reporting lines** — [Org Chart](https://github.com/paperclipai/paperclip#-org-chart);
- **connection of agents from different runtimes through adapters** — [Bring Your Own Agent](https://github.com/paperclipai/paperclip#-bring-your-own-agent) and [Agent Execution](https://github.com/paperclipai/paperclip/blob/master/doc/PRODUCT.md#agent-execution);
- **tasks, comments, work products, and decision traceability** — [Ticket System](https://github.com/paperclipai/paperclip#-ticket-system);
- **scheduled and event-driven heartbeat runs** — [Heartbeats](https://github.com/paperclipai/paperclip#-heartbeats);
- **approvals and review gates** — [The Four Pillars](https://github.com/paperclipai/paperclip#the-four-pillars);
- **pause, terminate, and override of agent actions** — [Governance](https://github.com/paperclipai/paperclip#%EF%B8%8F-governance);
- **monthly agent budgets and stopping execution when a limit is reached** — [Cost Control](https://github.com/paperclipai/paperclip#-cost-control);
- **a dashboard with agent, task, cost, and pending-approval states** — [Paperclip V1 Implementation Spec](https://github.com/paperclipai/paperclip/blob/master/doc/SPEC-implementation.md#2-v1-outcomes);
- **work audit and operator intervention** — [Paperclip V1 Outcomes](https://github.com/paperclipai/paperclip/blob/master/doc/SPEC-implementation.md#2-v1-outcomes);
- **management from a mobile interface** — [Paperclip README](https://github.com/paperclipai/paperclip#paperclip-is-right-for-you-if).

### 3.7. Architectural Advantages

- **Digital organization.** The enterprise manages a set of specializations, roles, and responsibility relationships rather than isolated agent chats.
- **Traceability to a business goal.** Each task preserves its association with the goal hierarchy and project context.
- **Heterogeneous worker composition.** The adapter model combines different runtimes, models, and execution methods within one organizational structure.
- **Standardized execution on Hermes.** The primary open source workload uses a unified agent loop, MCP access, memory, skills, and observable execution.
- **Governed autonomy.** Heartbeats support independent work, while approvals, pause, and override preserve operator control.
- **Parallelism and specialization.** Multiple agents execute related parts of an initiative according to professional roles.
- **Financial governance.** Usage and costs are associated with agents, projects, and company scope; budgets constrain consumption.
- **Accumulation of organizational experience.** Artifacts, Interaction History, Shared Skills, and Knowledge Base improve subsequent work.
- **Extensibility.** A new agent type connects through an adapter without changing the goal, task, and management model.
- **Foundation for a multi-agent enterprise.** The digital organizational model creates a sustainable form of collaboration between people and autonomous workers.

## 4. AI Evolution Agent

AI Evolution Agent is built on Hermes and runs as a specialized production agent. Its purpose is to transform accumulated data about agent work into governed improvements to memory, Knowledge Base, and skills. The agent analyzes facts and interaction history, identifies duplication, contradictions, and persistent successful working methods, creates change proposals, evaluates them, and supports publication of approved versions.

A continuous evolution process is required because simple accumulation of history gradually increases noise, duplication, and the probability of using outdated context. AI Evolution Agent creates a controlled `evidence → proposal → evaluation → approval → promotion → observation` cycle in which every change has provenance, is compared with the current version, and can be rolled back.

### 4.1. Technology Foundation

AI Evolution Agent is deployed as a separate Hermes workload in Kubernetes. Hermes provides the agent loop, model runtime, tools, MCP client, and schedules. The AI Evolution Agent profile contains system instructions for analysis, assigned models, authorized MCP capabilities, evaluation criteria, and schedules.

Evolution MCP Server is implemented with FastMCP, SQLAlchemy, asyncpg, and Pydantic. It provides tools, resources, and prompts for execution evidence, change proposals, evaluations, approval states, promotion history, and rollback. Agent Memory MCP Server, Knowledge Base MCP Server, and Skills MCP Server provide governed access to the corresponding Agent Data Store data.

Hermes includes agent-managed skills, write approval, and Curator mechanisms that confirm the runtime’s suitability for evolution tasks: [Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills), [Curator](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator). The platform implementation supplements them with formal evidence, proposal, evaluation, approval, promotion, and rollback objects.

### 4.2. Technical Pipeline

The pipeline contains an inbound route and three execution branches:

- `Access Layer or schedule → AI Evolution Agent`;
- `AI Evolution Agent → HTTP/SSE Transport Server → MCP Server → domain MCP server → Agent Data Store`;
- `AI Evolution Agent → Computational Services Runtime`;
- `AI Evolution Agent → Access Layer → user`.

1. Analysis is started by a verified request through Access Layer or by an AI Evolution Agent schedule. The task contains the scope, period, object types, and evaluation criteria.
2. AI Evolution Agent establishes an MCP session with HTTP/SSE Transport Server and requests authorized evidence and active versions.
3. MCP Server routes requests to Agent Memory MCP Server, Knowledge Base MCP Server, Skills MCP Server, and Evolution MCP Server. They read User Memory, Agent Memory, Interaction History, Knowledge Base, Base Skills, Shared Skills, User Skills, and Evolution records from PostgreSQL within the assigned access scope.
4. AI Evolution Agent groups facts and events and identifies duplicates, contradictions, outdated records, recurring errors, and successful execution methods. It calls Computational Services Runtime for semantic analysis, comparison, and evaluation.
5. Based on the evidence, the agent creates a candidate version and a proposal with provenance, expected effect, risks, and comparison results against the active version. Evolution MCP Server stores the proposal and approval state in Evolution.
6. An authorized user receives the proposal through the AI Evolution Agent interface, reviews the diff and evaluation, and makes a decision.
7. After approval, AI Evolution Agent invokes the corresponding MCP server: it updates the authorized memory or Knowledge Base scope or publishes a new User Skill or Shared Skill. Evolution MCP Server records the promotion history and new active version.
8. Subsequent executions are associated with the published version. The agent analyzes quality indicators and creates a stability signal, corrective proposal, or rollback request.
9. When a rollback is approved, the target MCP server restores the selected stable version, while Evolution MCP Server records the decision and reason.

### 4.3. Security

AI Evolution Agent uses a separate agent identity, Service Account, Kubernetes Pod, NetworkPolicy, resource limits, and schedule. A user-initiated run passes through Identity Provider and Access Layer. An automatic run uses an assigned service identity and a predefined analysis scope.

Reading and modifying User Memory, Agent Memory, Interaction History, Knowledge Base, Base Skills, Shared Skills, User Skills, and Evolution are performed through MCP Server. Capability Auth validates the user–agent mapping, Tool Guard Middleware applies validation chains, and the specialized MCP server limits the operation to its domain scope.

A candidate version is stored separately from the active version. Promotion requires the configured approval for the target scope. User, Shared, and Base scopes have their own ownership and publication rules. Provenance, diff, evaluation, decision, and promotion history form an audit trail of the change.

Secrets Management System provides the agent with service credentials and certificates. Computational Services Runtime applies LLM guardrails to model-based analysis. Logging and Monitoring Service receives analysis logs, proposals, evaluations, approvals, promotions, and rollback events and calculates operational metrics for the evolution process.

### 4.4. Integration Purposes

The integration between Access Layer and AI Evolution Agent provides the system owner with a governed analysis and approval interface. The user selects the scope and criteria, monitors progress, receives a proposal with evidence and diff, and makes a version decision. Hermes network channels support one analysis lifecycle and return streamed events without exposing internal database access.

The connection to MCP Server gives AI Evolution Agent a unified secure method for working with memory, history, Knowledge Base, skills, and Evolution records. Specialized MCP servers preserve domain data boundaries, while Capability Auth and Tool Guard Middleware apply the same rules to evidence reads and result publication. The agent analyzes centralized state without receiving direct PostgreSQL credentials or transferring copies of governed data into its own Pod.

Computational Services Runtime provides models for extracting patterns, comparing a candidate against the baseline, and evaluating quality. The centralized model path applies consistent limits and LLM guardrails to automated analysis and user requests to AI Evolution Agent.

User Hermes Agent and Other Hermes Agent create Interaction History, execution evidence, and new observations during normal work. After improvements are approved, they receive current memory, Knowledge Base, and skills through their own MCP managers. This integration closes the system learning loop: working agents produce experience, AI Evolution Agent transforms it into a proposal, and the published version returns to production use.

Secrets Management System supports secure credential delivery, while Logging and Monitoring Service associates a proposal with its source evidence, model requests, user decision, and subsequent quality indicators. This makes the evolution process reproducible and auditable.

### 4.5. Core Use Cases

#### UC-V1. Experience Analysis and Proposal Creation

**Goal:** identify a sustainable improvement and prepare a verifiable candidate version.

**Primary actor:** system owner or owner of the scope being modified.

**Participants:** AI Evolution Agent.

**Trigger:** the user starts an analysis, a schedule is reached, or an operational metric creates a validation event.

**Preconditions:**

- authorized execution evidence and feedback have been accumulated;
- the active version of the selected object is defined;
- evaluation criteria are configured;
- the user or service identity has access to the selected scope.

**Main success scenario:**

1. The user selects the period, object type, scope, and analysis criteria.
2. AI Evolution Agent displays the identified active version, available evidence categories, and evaluation plan.
3. The user confirms the start.
4. AI Evolution Agent collects evidence, performs analysis, and sends progress events to the user.
5. AI Evolution Agent creates a proposal and displays the candidate diff, provenance, evaluation results, risks, and expected effect.
6. The user opens the proposal details.
7. AI Evolution Agent returns the complete decision package and records the proposal in a pending-approval state.

**Alternative scenarios:**

- evidence is insufficient — the agent displays the missing categories and retains the analysis in a waiting state;
- the sources contain contradictions — the agent creates a conflict list and requests an expanded scope or a manual decision;
- the candidate reduces evaluation metrics — the agent stores the results and returns the proposal for revision;
- model-based analysis fails — the active version remains unchanged, and the user receives a controlled status.

**Postconditions:** a traceable proposal with a candidate version, provenance, evaluation, and approval state has been created; the active version is preserved as the baseline.

#### UC-V2. Approval, Publication, and Version Rollback

**Goal:** make a governed decision concerning a candidate version and control the publication result.

**Primary actor:** system owner or owner of the scope being modified.

**Participants:** AI Evolution Agent.

**Trigger:** a proposal enters `pending approval` or a degradation alert is created.

**Preconditions:**

- the proposal contains a diff, provenance, evaluation, and target scope;
- the user is authorized to make the decision;
- the active version and candidate version are available for comparison.

**Main success scenario:**

1. The user selects a proposal and specifies a preliminary decision: approve, reject, or revise.
2. AI Evolution Agent displays the exact target scope, expected change to the active version, risks, and consequences of the selected decision.
3. The user confirms the decision and adds a comment.
4. AI Evolution Agent verifies that the versions are current, applies the decision, and returns the identifier of the published version or the status of the closed proposal.
5. After new executions have accumulated, AI Evolution Agent displays stability metrics and reports a confirmed improvement or degradation.
6. The user retains the version, requests a corrective proposal, or selects rollback.
7. AI Evolution Agent applies the selected action and returns the confirmed active version and history record.

**Alternative scenarios:**

- the proposal is rejected — the active version is preserved, and the reason is recorded in Evolution;
- the approval period expires — the candidate remains in history without publication;
- a version conflict is detected — the agent displays the new active version and requires a repeated comparison;
- degradation is confirmed — the agent creates a rollback preview and applies the rollback after the user’s decision.

**Postconditions:** the active version corresponds to the latest approved decision; evaluation, approval, promotion, and rollback history is preserved.

### 4.6. User Capabilities

AI Evolution Agent interface capabilities use documented Hermes functions:

- **starting analysis and monitoring work in the browser interface** — [Hermes Web Dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard);
- **managing sessions and receiving streamed events through the API** — [Hermes API Server](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server);
- **one-time and recurring scheduled validations** — [Scheduled Tasks](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron);
- **viewing and managing persistent memory** — [Persistent Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory);
- **agent creation and modification of skills with write approval** — [Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills);
- **analysis of skill usage, drift detection, and preparation of consolidation or patch changes** — [Hermes Curator](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator).

Platform evolution capabilities are described in the [Evolution section of “C3 MCP Server”](C3-MCP-Server#evolution): selecting the analysis scope, viewing provenance and candidate diff, comparing the candidate with the baseline, `approve`, `reject`, and `revise` decisions, promotion to User, Shared, or Base scope, monitoring the quality of the published version, and rollback.

### 4.7. Architectural Advantages

- **Governed evolution.** Evidence, candidate, evaluation, approval, and promotion form a controlled change process.
- **Traceability.** Provenance, diff, metrics, decision, and promotion history are retained for every version.
- **Memory and knowledge quality.** Duplicates, contradictions, outdated information, and weak patterns are identified before publication.
- **Scope separation.** Personal adaptations remain in User scope, reusable versions are promoted to Shared scope, and the trusted foundation is managed in Base scope.
- **Knowledge exchange.** Successful execution experience is transformed into governed Shared Skills and an updated Knowledge Base.
- **Reversibility.** Version history and post-promotion monitoring support restoration of a stable version.
- **Centralized analysis.** Memory, history, knowledge, skills, and evidence are available as governed data through MCP.
- **Isolated execution.** A dedicated Hermes workload, identity, and limits separate the evolution process from the interactive work of personal and corporate agents.

## Conclusion

This C3 model describes the production operation of four complementary forms of AI. User Hermes Agent provides the user with a long-running personal worker. n8n and Supabase support AI assistants embedded in business applications. Paperclip and Hermes form AI Enterprise — a governed multi-agent organization with goals, roles, tasks, budgets, and autonomous workers. AI Evolution Agent, built on Hermes, transforms accumulated experience into controlled evolution of memory, knowledge, and skills.

The architectural principle of separating executable agent code from its data connects security, observability, operational resilience, and evolution. MCP provides a secure access boundary, Agent Data Store preserves governed state, and AI Evolution Agent uses centralized experience to improve quality and share knowledge.

The multi-agent model extends AI from assistance to an individual user to a digital organization. Paperclip supports a heterogeneous set of workers, while Hermes is selected as the primary open source runtime in this architecture because of the completeness of its agent loop, tools, MCP integration, memory, skills, scheduling, and user interfaces.

## Diagram Objects

> **Placeholder:** C3 diagram objects table.

## Diagram Relationships

> **Placeholder:** C3 diagram relationships table.
