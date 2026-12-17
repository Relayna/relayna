# Component directory

Use the [Relayna ecosystem repository](https://github.com/Relayna/relayna) for the [architecture](architecture.md) and [deployment profiles](deployment-profiles.md). For commands, code, and troubleshooting, follow the links to the component that owns the work.

## Run the stack or try a client

- **[Deploy](https://github.com/Relayna/relayna-deploy)** ([documentation](https://relayna.github.io/relayna-deploy/)) packages the reference stack. [Choose a profile](https://github.com/Relayna/relayna-deploy#deployment-profiles), [start Compose](https://github.com/Relayna/relayna-deploy#run-the-reference-stack), or [install the Helm chart locally](https://github.com/Relayna/relayna-deploy#install-the-helm-chart-locally).
- **[Examples](https://github.com/Relayna/relayna-examples)** ([documentation](https://relayna.github.io/relayna-examples/)) provides [run instructions](https://github.com/Relayna/relayna-examples#readme) and working code. Start with the [HTTP task client](https://github.com/Relayna/relayna-examples/blob/main/submit_task.py) to see what a caller sends, or the [native worker](https://github.com/Relayna/relayna-examples/blob/main/worker/run.py) to see how a task gets its result.

## Build and debug a worker

For the [portable services preview](portable-services.md), start with the [SDK example](portable-services.md#build-a-standard-worker) and check the [API contracts](portable-services.md#discover-a-service) before enabling controls in a client.

- **[SDK](https://github.com/Relayna/relayna-sdk)** ([documentation](https://relayna.github.io/relayna-sdk/)) connects Python handlers to a broker. Run a first task with [Spooltail](https://github.com/Relayna/relayna-sdk/blob/main/docs/quickstart-spooltail.md) or [RabbitMQ and Redis](https://github.com/Relayna/relayna-sdk/blob/main/docs/quickstart-rabbitmq.md). See the [integration guide](https://github.com/Relayna/relayna-sdk/blob/main/docs/getting-started.md) for FastAPI and worker setup.
- **[Spooltail](https://github.com/Relayna/relayna-spooltail)** ([documentation](https://relayna.github.io/relayna-spooltail/)) stores work and event history. Follow the [worker example](https://github.com/Relayna/relayna-spooltail/blob/main/examples/worker.py) from claim to completion. If a task stalls, inspect its lease and events in the [broker dashboard](https://github.com/Relayna/relayna-spooltail/blob/main/docs/dashboard.md).

## Govern requests and isolate workloads

- **[Gateway](https://github.com/Relayna/relayna-gateway)** ([documentation](https://relayna.github.io/relayna-gateway/)) controls access to services and models. [Start Gateway](https://github.com/Relayna/relayna-gateway/blob/main/docs/getting-started.md), [register an SDK task service](https://github.com/Relayna/relayna-gateway/blob/main/docs/relayna-task-services.md), or [inspect requests in the console](https://github.com/Relayna/relayna-gateway/blob/main/docs/admin-portal.md).
- **[Cell](https://github.com/Relayna/relayna-cell)** ([documentation](https://relayna.github.io/relayna-cell/)) isolates workloads and records audit evidence. Check the [Linux host requirements](https://github.com/Relayna/relayna-cell/blob/main/docs/linux-setup.md), use the [operator CLI](https://github.com/Relayna/relayna-cell/blob/main/docs/cli.md), or [investigate a sandbox session](https://github.com/Relayna/relayna-cell/blob/main/docs/dashboards.md).

## Investigate a task or check a contract

- **[Studio](https://github.com/Relayna/relayna-studio)** ([documentation](https://relayna.github.io/relayna-studio/)) brings together service health, task history, and recovery actions. Start with the [Studio guides](https://github.com/Relayna/relayna-studio/blob/main/docs/index.md) and [backend setup](https://github.com/Relayna/relayna-studio/blob/main/docs/studio-backend.md). Check the [Recovery Center guide](https://github.com/Relayna/relayna-studio/blob/main/docs/studio-recovery-center.md) before retrying failed work.
- **[Protocol](https://github.com/Relayna/relayna-protocol)** ([documentation](https://relayna.github.io/relayna-protocol/)) defines the shared task, status, and result formats. Compare a payload with the [v1.0 contracts](https://github.com/Relayna/relayna-protocol/tree/main/contracts/v1.0) or [reproduce the compatibility checks](https://github.com/Relayna/relayna-protocol/blob/main/docs/quickstart.md).

## Match the guide to your checkout

Each documentation site follows its repository's default branch. The [local quickstart](quickstart.md) uses a specific Deploy revision. When reproducing that run, use its [pinned component revisions](https://github.com/Relayna/relayna-deploy/blob/fe8df352554e2e961ef27463e6ab673c76c08ade/sources.json). For published SDK and Studio packages, see [releases and migration](releases.md).
