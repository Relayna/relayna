# Ecosystem architecture

In the [reference stack](quickstart.md), an application submits a task through Gateway and an SDK worker receives it through Spooltail. Cell can isolate the execution. Studio assembles the evidence operators need to investigate it. The [portable preview](#choose-a-backend-per-service) also supports RabbitMQ + Redis.

```mermaid
flowchart LR
    Client["Client"] -->|"Submit or track"| Gateway["Gateway"]
    Gateway -->|"Authorized task API"| SDK["SDK service"]
    SDK -->|"Append work and read status"| Spooltail["Spooltail"]
    Spooltail -->|"Lease work"| Worker["SDK worker"]
    Worker -->|"Commit result and settle lease"| Spooltail
    Worker -->|"Launch and supervise"| Cell["Cell (optional)"]
    Cell -->|"Scoped inference"| Gateway
    Gateway -->|"Model request"| Model["Model provider"]
    SDK -.->|"Task history"| Studio["Studio"]
    Gateway -.->|"Task usage and request IDs"| Studio
    Cell -.->|"Correlated audit evidence"| Studio
```

## Walk a task through the stack

1. **Authorize and accept.** A client submits to Gateway with a key scoped to a registered service. Gateway applies access policy and routes the request to that service's SDK endpoint. The SDK acknowledges acceptance after Spooltail durably appends the work.
2. **Claim and run.** An SDK worker claims a timed lease, renews it while working, and reports progress. With Cell, the broker-connected supervisor stays outside the sandbox and launches an isolated workload under the configured execution and network policy.
3. **Settle and replay.** On terminal completion, Spooltail records the status and settles the work lease atomically. Clients can request the latest status, page through history, or resume an event stream using its cursor. A retention gap tells the client where the retained history starts.
4. **Investigate and recover.** Studio reads task status and history through the registered SDK service. It correlates Gateway usage and Cell evidence when configured. Operator retry and dead-letter recovery are available when the service advertises the required capabilities.

A supported cancellation request records intent. The worker reports the terminal outcome, so clients should follow status or events to confirm cancellation.

In the [interactive tasks preview](interactive-tasks.md), a worker can ask a question and release its lease while it waits. The application saves its progress, Spooltail records the reply, and the worker reports its decision on the same task timeline. Each service opts in independently.

## Choose a backend per service

In the [portable services preview](portable-services.md), each registration points to one SDK service. Its **mode** determines which requests a client can send. Its **backend** determines how the SDK delivers work and stores task state. A standard queue worker can share a workflow with a conversational service. Both can use the same backend or different ones.

```mermaid
flowchart TD
    Caller["Application or coordinator"] -->|"Scoped request"| Gateway["Gateway"]
    Gateway -->|"Task HTTP API and SSE"| Service["RelaynaService"]
    Service -->|"spooltail"| Native["Spooltail"]
    Service -->|"rabbitmq_redis"| Pair["RabbitMQ + Redis"]
    Native -->|"SDK task context"| Handler["Handler"]
    Pair -->|"SDK task context"| Handler
```

The SDK presents the same handler interface on either path. Clients use [capability discovery](portable-services.md#discover-a-service) to find forms, actions, cancellation and replay. A browser never needs broker credentials or a direct feedback socket.

On the RabbitMQ + Redis path, the SDK records the task and schedules delivery in Redis. RabbitMQ carries a persistent dispatch ticket. The worker checks the ticket against Redis to claim the task. If a publisher loses confirmation and sends the ticket twice, only one claim can succeed. Redis also records status, feedback and deadlines. Treat it as durable application storage and prevent eviction of task data.

The coordinator owns the conversation across registrations. For example, it can pass a completed report to a reviewer and submit the approved text for summarization. It waits for the reviewer's terminal result even when it has a receipt for the approval. Each step has its own task ID, history cursor and authorization check.

## Where conversation happens

In the [conversational services preview](conversational-services.md), Cortex shows the conversation and links each step to its task. Deploy's coordinator acts as the caller. It remembers earlier turns, discovers authorized services through Gateway and decides whether to send an interaction or start another task. It can use fixed rules or a configured planner. A service only needs to understand free text when it offers that capability itself.

| Service model | Who interprets the request? | Example |
| --- | --- | --- |
| Native deterministic worker | The caller supplies structured input. The SDK worker applies fixed rules. | `filter` removes duplicate sources locally or in Cell. |
| Native AI worker | The worker can use a model for the result and interpret follow-up messages within its task. | `summarize` can use a model or extract sentences offline. |
| Agent service | An agent behind the SDK can plan its own steps, choose permitted tools and ask for clarification. | A research agent could decide what evidence to gather. |
| External HTTP adapter | A configured SDK worker maps validated parameters to an existing API and normalizes the response. | `search` reads sources with GET. The optional `report` fixture formats text with a read-only POST. |

A **conversation** groups turns and tasks for one owner. A **task** is one service's durable unit of work. An **execution** is a run of that work. A worker can resume after a question, retry a failed attempt or recompute a draft under the same task ID. Once the task ends, a follow-up that needs more work starts a new task. Keep the parent link so the user can trace the result back to its inputs.

The preview gives each service a separate Gateway registration, key and private work and status storage. The coordinator keeps credentials out of the browser and checks session ownership before passing results between tasks. Use Cortex to make decisions and Studio to inspect the resulting task events.

### How a workflow advances

With workflows enabled, the coordinator stores a directed acyclic graph in the conversation. Each **node** names a discovered, authorized, read-only service and its inputs. A node can outlive several task IDs. Its **generation** identifies which run of that node can supply input to the next step.

1. **Dispatch ready nodes.** Independent searches can start together. A summary that depends on both waits for both tasks to complete. The coordinator passes their results as data to a compatible `text` field. Each submission goes through Gateway.
2. **Wait for decisions.** Status events drive progress. The worker handles questions and edits within its task. A partial result, an editable draft or an outstanding approval keeps dependent nodes waiting. Only a successful terminal result can satisfy a dependency.
3. **Replace a branch.** A [rerun](conversational-services.md#rerun-one-branch) invalidates the selected node and its descendants. The coordinator requests cancellation of obsolete work and schedules replacements as their inputs become ready. A late result from an old generation cannot release the join. Other branches keep their task IDs and results.

This graph describes dependencies across services. Within a task, a separate [revision history](conversational-services.md#track-drafts-and-select-a-revision) records how one draft led to another. Restoring a paragraph changes the draft on the same task. Rerunning a node starts fresh work.

## Sources of truth

| Information | Owner |
| --- | --- |
| Work delivery, lease fencing, committed status, and task history | Spooltail in the native profile |
| Portable RabbitMQ + Redis delivery, ownership and replay | RabbitMQ for dispatch tickets. Redis for the work record, claim, status, feedback and cancellation. |
| Conversation messages, task links, pending steps, source review, workflow generations and idle state | Deploy coordinator in the conversation preview |
| Editable task state and published snapshots | Preview worker's SQLite store. Clients reconstruct published revisions from retained status events. |
| Handler behavior and application side effects | Agent application and its SDK worker |
| Caller identity, service grants, model policy, and request usage | Gateway |
| Sandbox lifecycle, isolation policy, and primary audit evidence | Cell |
| Service registry, investigation views, and operational projections | Studio |
| Versioned HTTP, event, and identity contracts | Relayna Protocol |

A worker can run the same task again after a failure. Use a stable application idempotency key for external side effects. Spooltail's atomic broker completion fences stale lease holders. On RabbitMQ + Redis, account for redelivery and recover both stores together. The portable API makes no cross-store transaction guarantee.

Studio runs off the execution path. An operator can recover task evidence when Studio returns and the underlying sources still retain it. Previously accepted work can continue through a Gateway outage if the handler's dependencies are available. When Spooltail is unavailable, durable claims and settlements pause until it recovers.

### Waiting and recovery in the preview

A worker checkpoints its draft, feedback cursor and outstanding question before deferring work. On Spooltail, with `WORKER_WAKE=1` on the worker and `SPOOLTAIL_WAKE_DEFERRED=1` on the broker, feedback or cancellation can wake deferred work early. A deadline still matters for an unanswered question. After reclaim, the worker rechecks the revision and question, then [seals feedback](interactive-tasks.md#how-the-worker-resumes-safely) before completion.

The coordinator can resume pending work from its SQLite state after a restart. Keep the coordinator, broker and worker volumes together. A browser disconnect only closes a view. [Reconnect to the conversation](conversational-services.md#resume-a-conversation) to find the current task IDs, then use task history to confirm individual decisions.

**Scale boundary.** The Compose preview uses one coordinator process and local state. The advanced draft of the [Spooltail verification guide](https://github.com/Relayna/relayna-spooltail/blob/main/docs/verify.md) describes a test that parks 2,000 jobs, restarts the broker and wakes jobs one at a time. That test measures broker recovery and serial wake latency. It cannot establish how many simultaneous conversations a deployment can serve.

Before sizing a deployment, also measure open event streams, wake-to-decision latency under a burst of replies, checkpoint contention, retained history size and recovery after a coordinator restart. Cumulative text updates can store the same prefix many times. Account for that traffic separately from model tokens.

## Observability and usage

Use the task ID and attempt ID to associate broker events with execution evidence. A trace ID connects request spans and logs where telemetry is configured. Keep durable lifecycle events in the service's task store and detailed metrics, logs, and traces in their observability backends. Keep sandbox audit evidence in the Cell audit journal and large results in application-managed artifact storage.

Gateway meters task and inference requests according to the configured policy. Studio can display correlated request usage alongside execution evidence. Broader per-task accounting for tools, compute, and storage is described in the [roadmap](roadmap.md).

In the advanced preview, a worker can attach [render time and usage](conversational-services.md#account-for-a-revision) to a published version. Studio can show that evidence alongside the version's parent. A model request can span many progress events, and cancelled work can incur charges without producing a version. Reconcile provider billing and Gateway request records separately.

See the [v1.0 task and event contracts](https://github.com/Relayna/relayna-protocol/tree/main/contracts/v1.0) for endpoint, payload, and cursor details.
