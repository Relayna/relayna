# Relayna ecosystem changelog

## 1.15.0 - 2026-12-17

- Choose a [service mode and backend](docs/portable-services.md) independently. Standard queue workers, approval flows and conversational tasks can use Spooltail or RabbitMQ with Redis.
- Trace a [translation](docs/interactive-tasks.md) through a question, a durable reply and a final decision. Inspect the worker history in Studio.
- Follow [conversations across services](docs/conversational-services.md), including streamed drafts, restore, revision usage, source review and reruns of dependent workflow steps.
- Identify the [matching component sources](docs/releases.md) for the six-service demo. The pinned quickstart still runs the reference echo stack.

This version identifies the ecosystem guides after the repository split. Earlier combined package releases are in the [release archive](https://github.com/Relayna/relayna/releases).
