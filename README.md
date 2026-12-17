# Relayna

**Ecosystem guide 1.15.0** · [Changelog](CHANGELOG.md) · [Component versions](docs/releases.md)

Relayna runs asynchronous agent tasks. In the reference stack, applications submit work through Gateway, SDK workers claim it from Spooltail, and operators follow each task in Studio. Cell can isolate the workload when it needs a sandbox.

**[Quickstart](docs/quickstart.md)** · [Component guides](docs/components.md) · [Architecture](docs/architecture.md) · [Deployment profiles](docs/deployment-profiles.md) · [Roadmap](docs/roadmap.md)

## Where to start

To see the components work together, [run the local reference stack](docs/quickstart.md). The smoke test submits an echo task and prints a task ID you can look up in Studio.

To build a worker, [choose a service mode and backend](docs/portable-services.md). The portable preview supports standard, interactive and conversational services on both Spooltail and RabbitMQ + Redis. The Docker Desktop demo uses Spooltail for all six services.

The [interactive tasks preview](docs/interactive-tasks.md) follows a translation that pauses for clarification. It requires a service that opts in and the matching [component builds](docs/releases.md).

In the [conversational services preview](docs/conversational-services.md), review sources and turn a Thai translation into a three-bullet summary. With workflows enabled, [run two searches in parallel](docs/conversational-services.md#run-two-searches-in-parallel) and rerun one without repeating the other.

To try a single component, choose a guide below.

| Repository | Responsibility | First step |
| --- | --- | --- |
| [Relayna Deploy](https://github.com/Relayna/relayna-deploy) · [Docs](https://relayna.github.io/relayna-deploy/) | Docker Compose, Helm, and deployment profiles | [Choose a profile](https://github.com/Relayna/relayna-deploy#deployment-profiles) |
| [Relayna Examples](https://github.com/Relayna/relayna-examples) · [Docs](https://relayna.github.io/relayna-examples/) | Runnable clients, workers, and Cell workloads | [Run the examples](https://github.com/Relayna/relayna-examples#readme) |
| [Relayna SDK](https://github.com/Relayna/relayna-sdk) · [Docs](https://relayna.github.io/relayna-sdk/) | Python task submission, execution, and status reporting | [Run a Spooltail task](https://github.com/Relayna/relayna-sdk/blob/main/docs/quickstart-spooltail.md) |
| [Relayna Spooltail](https://github.com/Relayna/relayna-spooltail) · [Docs](https://relayna.github.io/relayna-spooltail/) | Durable work, leases, and replayable events | [Inspect a task](https://github.com/Relayna/relayna-spooltail/blob/main/docs/dashboard.md) |
| [Relayna Gateway](https://github.com/Relayna/relayna-gateway) · [Docs](https://relayna.github.io/relayna-gateway/) | Task and inference access, routing, policy, and usage | [Register a task service](https://github.com/Relayna/relayna-gateway/blob/main/docs/relayna-task-services.md) |
| [Relayna Cell](https://github.com/Relayna/relayna-cell) · [Docs](https://relayna.github.io/relayna-cell/) | Isolated execution, network policy, and audit evidence | [Set up a Linux host](https://github.com/Relayna/relayna-cell/blob/main/docs/linux-setup.md) |
| [Relayna Studio](https://github.com/Relayna/relayna-studio) · [Docs](https://relayna.github.io/relayna-studio/) | Service registration, task investigation, and recovery | [Explore Studio](https://github.com/Relayna/relayna-studio/blob/main/docs/index.md) |
| [Relayna Protocol](https://github.com/Relayna/relayna-protocol) · [Docs](https://relayna.github.io/relayna-protocol/) | Shared contracts and compatibility checks | [Read the v1.0 contracts](https://github.com/Relayna/relayna-protocol/tree/main/contracts/v1.0) |

## Documentation and releases

The [documentation site](https://relayna.github.io/relayna/) explains how the components fit together. Each repository maintains its own setup and operating guides. See the [migration notes](docs/releases.md) for SDK and Studio releases, source installs, and the [combined release archive](https://github.com/Relayna/relayna/releases).
