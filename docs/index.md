# Relayna ecosystem

Relayna runs asynchronous agent tasks. Start with the [local quickstart](quickstart.md) to submit an echo task, replay its events, and find its result in Studio.

## Choose a starting point

- **Run the stack.** [Deploy](https://github.com/Relayna/relayna-deploy) provides Compose and Helm configurations. [Examples](https://github.com/Relayna/relayna-examples) shows how to submit a task and run a worker.
- **Build a worker.** Use the Python [SDK](https://github.com/Relayna/relayna-sdk) to write a handler. In the reference stack, [Spooltail](https://github.com/Relayna/relayna-spooltail) leases work to the handler and stores task events.
- **Choose a service mode (preview).** [Build a portable service](portable-services.md) on Spooltail or RabbitMQ + Redis. Start with a queue worker, add an approval step or offer editable drafts. Try all three modes in one workflow.
- **Try interactive tasks (preview).** [Follow a translation](interactive-tasks.md) from a worker's question to an answer, a revised result, and a separate summary task. This requires the matching [component builds](releases.md).
- **Combine services in a conversation (preview).** [Review search results](conversational-services.md) before translation, [restore one paragraph](conversational-services.md#restore-one-paragraph) or [run two searches in parallel](conversational-services.md#run-two-searches-in-parallel) and summarize both.
- **Control access and execution.** [Gateway](https://github.com/Relayna/relayna-gateway) applies access policy to task and model requests. [Cell](https://github.com/Relayna/relayna-cell) can run the workload in a sandbox.
- **Trace a task.** Use [Studio](https://github.com/Relayna/relayna-studio) to inspect the task timeline and [Protocol](https://github.com/Relayna/relayna-protocol) to interpret the status and result fields.

Open the **[component directory](components.md)** for setup guides, runnable examples, and troubleshooting links for all eight repositories.

## Plan a deployment

Follow a request through the [architecture](architecture.md), then [choose a deployment profile](deployment-profiles.md) for the access, monitoring, and isolation you need. The [roadmap](roadmap.md) describes remaining production work.
