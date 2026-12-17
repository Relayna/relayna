# Portable services

**Standard, interactive and conversational services all work on Spooltail or RabbitMQ + Redis in this preview.** Choose a mode for the decisions a caller can make. Choose a backend for work delivery and task storage. The same Python handler can run on either backend.

Use the coordinated `feat/portable-services` drafts of SDK, Protocol, Gateway, Studio, Examples, Deploy and Cortex. Component links open the default branches. Switch to the draft for preview code, commands and schemas. The [pinned quickstart](quickstart.md) still runs the Spooltail echo example.

## Choose a mode

| Mode | Spooltail | RabbitMQ + Redis | What the caller can do | Demo services |
| --- | --- | --- | --- | --- |
| `standard` | Yes | Yes | Submit a form, watch progress and read the result. No interaction endpoint. | `report` |
| `interactive` | Yes | Yes | Also send structured actions, such as answering a question or approving release. | `review` |
| `conversational` | Yes | Yes | Also discover how to handle follow-ups. Messages, partial text and revision history are individually advertised. | `search`, `filter`, `translate`, `summarize` |

All six combinations support status, history, server-sent events (SSE) and optional cancellation. None requires a model. Status streaming works even for a worker that never streams text.

A **conversation** can include all three modes. For instance, a coordinator can request a new report from a completed summary without sending chat to the report worker. Even a conversational service can have no task chat. The caller starts another `search` with refined parameters or runs `filter` over the returned sources. Only offer a message box when `natural_language` is true and `message` is available on that task.

## Try all three modes

The Docker Desktop demo uses **Spooltail for all six registrations**. To build your own, follow the portable Compose instructions in [Deploy](https://github.com/Relayna/relayna-deploy) with the matching [Examples](https://github.com/Relayna/relayna-examples) workers, SDK, Gateway, Studio, coordinator and Cortex client. Use the Spooltail broker and client revisions specified by Deploy. Record the component revisions for your run.

Use a fresh project and private volumes. Layer `profiles/interactive.compose.yaml` and `profiles/portable.compose.yaml` over `compose.yaml`. Enable the `gateway`, `studio`, `conversation`, `workflows` and `portable` profiles together. These settings select Spooltail and leave editable drafts open for an explicit decision.

```sh
export INTERACTIVE_PORTABLE=1 INTERACTIVE_CONVERSATION=1 INTERACTIVE_WORKFLOWS=1
export WORKER_WAKE=1 INTERACTIVE_WINDOW_SECONDS=manual
export PORTABLE_BACKEND=spooltail
```

Leave per-service backend overrides unset. Check the resolved service list before starting. It should contain neither `rabbitmq` nor `service-redis`. Other components can have their own Redis dependencies. Keep host listeners on loopback and use synthetic data. Anyone with the demo session ID can act as that session's owner.

In Cortex, choose **Build a workflow**. Start with `report` using the title “Energy” and the text “Demand rose. Costs fell.” Add `review` and select the report under **Use results from**. Add `summarize`, select the review and set the bullet count to two. Check each service's mode and backend, then choose **Run workflow**.

To run the same graph through the coordinator API, send the same random UUID in `X-Demo-Session` on every request. Check `GET /api/services` for all six IDs and `workflows_enabled: true`. Create a conversation with a fresh UUID as `conversation_id` in `POST /api/conversations`. Send this turn to `POST /api/conversations/{id}/messages`, using a new `turn_id` for each independent run.

```json
{
  "turn_id": "7b2d43db-2407-4aca-842f-73a74ffd47ab",
  "workflow": {
    "nodes": [
      {"id":"draft","service":"report","payload":{"text":"Demand rose. Costs fell.","title":"Energy"}},
      {"id":"gate","service":"review","depends_on":["draft"],"payload":{}},
      {"id":"brief","service":"summarize","depends_on":["gate"],"payload":{"bullets":2}}
    ]
  }
}
```

Read `workflow.nodes` from `GET /api/conversations/{id}` and follow the linked tasks through `GET /api/tasks/{id}/history`. Dependent nodes omit `text` because the coordinator supplies the completed parent's result.

**Report.** The read-only HTTP fixture returns `# Energy`, a blank line and the supplied text in `result.text`. The task completes without edits or approval. The fixture stores no document.

**Review.** The worker enters `waiting_for_approval` without publishing a draft. Inspect the completed report. The demo question expires after five minutes, even with manual Finish. Choose **Approve** on the review task or send the following command to `POST /api/tasks/{id}/interactions`. Substitute the current `meta.interaction.question.id` and `meta.interaction.revision`, and generate a fresh UUID for the decision.

```json
{
  "interaction_id": "5a41fa29-4276-44d0-95f3-de4b96bf8754",
  "action": "approve",
  "question_id": "replace-with-current-id",
  "expected_revision": 0,
  "input": {"approved": true}
}
```

**Summary.** Approval releases the original text. Only after review completes can the summary start. Edit the bullet count if desired, then [finish the complete draft](interactive-tasks.md#review-and-finish-a-draft) and check for `completed`. Review itself never needs Finish.

Repeat with `{"approved":false}` on a new review. The decision can be applied successfully while the task ends in `failed`. Verify that no summary starts. A separate [source review](conversational-services.md#review-sources-before-translating) or a planner decision can never approve a worker's question.

## Build a standard worker

Use Python 3.13 or later with the preview [SDK](https://github.com/Relayna/relayna-sdk). Configure one backend before constructing `RelaynaService`. A RabbitMQ + Redis installation needs no Spooltail client. For Spooltail, include the matching Python client and the SDK's `spooltail` extra for interactions.

| Backend | Worker settings | Operating conditions |
| --- | --- | --- |
| `spooltail` | `SPOOLTAIL_TARGET` and, for interactions, `SPOOLTAIL_WS_URL` | Private broker and distinct service topics. Use a compatible broker for [deferred wake-ups](architecture.md#waiting-and-recovery-in-the-preview). |
| `rabbitmq_redis` | `RELAYNA_AMQP_URL_FILE` and `RELAYNA_REDIS_URL_FILE` | Private RabbitMQ and dedicated persistent Redis. For each connection, set either the file path or the corresponding direct URL (`RELAYNA_AMQP_URL` or `RELAYNA_REDIS_URL`). Keep credentials out of discovery, browser code and logs. |

Set `RELAYNA_BACKEND` explicitly. The SDK defaults to `rabbitmq_redis` and `RELAYNA_MODE` defaults to `standard`. The Compose demo selects `spooltail` explicitly. Constructor arguments take precedence over the environment. This example fixes the mode in code and reads the backend from the environment.

```python
import asyncio

from relayna import RelaynaService

service = RelaynaService(
    name="echo",
    mode="standard",
    descriptor={
        "version": "1.0",
        "title": "Echo",
        "description": "Return the submitted text.",
        "input_schema": {
            "type": "object",
            "properties": {"text": {"type": "string", "minLength": 1}},
            "required": ["text"],
            "additionalProperties": False,
        },
        "actions": [],
    },
    side_effects="read_only",
    output="text",
    cancellation=True,
)


async def handle(task, context):
    await context.publish_status(status="running")
    await context.publish_status(status="completed", result={"text": task.payload["text"]})


async def run_worker():
    async with service:
        await service.ping()
        await service.run_forever(handle)


if __name__ == "__main__":
    asyncio.run(run_worker())
```

Save this as `echo_worker.py` and run it with the preview SDK. In a separate Python process with the same settings, submit work without a web server.

```python
import asyncio
from uuid import uuid4

from echo_worker import service


async def submit():
    async with service:
        task_id = await service.submit(f"echo~{uuid4().hex}", {"text": "Hello"})
        print(task_id)
        async with asyncio.timeout(30):
            while True:
                record = await service.latest(task_id)
                if record and record.event["status"] in {"completed", "failed", "cancelled"}:
                    print(record.event)
                    return
                await asyncio.sleep(0.25)


asyncio.run(submit())
```

Check for `completed` and `result.text` equal to `Hello`. If the producer times out, use the printed task ID to check status. The timeout only ends the local wait.

For FastAPI, mount `app.include_router(service.router())` behind application authorization. Enter the service context in the app lifespan, check connectivity, start `service.run_forever(handle)` in a background task and call `service.stop()` before awaiting shutdown. See `interactive/service.py` in Examples for the complete wiring.

- **Add interactions** by setting `mode="interactive"`, defining the actions and their input schemas, and supplying an async `authorize_interaction(request, task_id, command)` callback. Checkpoint the question, revision and feedback cursor before deferring. On resume, recheck each decision and report its disposition. If sealing raises `relayna.FeedbackPendingError`, process the outstanding feedback and retry the seal.
- **Add conversation support** by setting `mode="conversational"`, keeping the authorization callback and passing a [conversation descriptor](conversational-services.md#choose-how-to-handle-a-follow-up) in the `conversation` argument. Advertise only implemented strategies, actions and draft features. Withhold partials and snapshots until any required approval is resolved.

## Discover a service

Use Protocol's [SDK OpenAPI](https://github.com/Relayna/relayna-protocol/blob/main/contracts/v1.0/openapi.yaml), [Gateway OpenAPI](https://github.com/Relayna/relayna-protocol/blob/main/contracts/v1.0/gateway.openapi.yaml) and [capability schema](https://github.com/Relayna/relayna-protocol/blob/main/contracts/v1.0/schemas/service-capability.schema.json). On `feat/portable-services`, see the six discovery examples in SDK OpenAPI and `contracts/v1.0/schemas/service-profile.schema.json` for the exact form constraints.

Read `GET /relayna/capabilities` through each authorized [Gateway registration](https://github.com/Relayna/relayna-gateway/blob/main/docs/relayna-task-services.md) at `GET /services/{service}/relayna/capabilities`. Use the registration ID for routing. Validate the following together.

| Check | What to require |
| --- | --- |
| Portable service | `feature_flags` includes `relayna.service.v1` and `relayna.task_history.v1`. The top-level `service_profile` has `version: "1.0"`. Its `backend` matches `topology_kind`. Only Spooltail can advertise `spooltail.*` features. |
| Form and result | The profile supplies `title`, `description`, a flat object `input_schema` with string, integer or boolean fields, `output` (`text` or `sources`) and `side_effects` (`read_only` or `external`). Reject remote schema references. |
| `mode` | Standard omits interaction and conversation flags and descriptors. Interactive adds `relayna.interactions.v1` and `interaction` with matching title and input schema. Conversational adds that pair plus `relayna.conversation.v1` and `conversation` with matching output and side effects. Both descriptors use version `"1.0"`. |
| Cancellation | The profile's `cancellation` boolean agrees with the presence of `relayna.cancel.v1`. Use the dedicated cancel route. |

The coordinator's `GET /api/services` presents each portable entry with `id`, `service_profile` and a normalized `interaction` form. For standard services this form has `actions: []`. Only conversational entries have a `conversation` descriptor. Determine the mode from the validated profile. An empty action list also occurs on `search` and `filter`.

For portable interactions through the coordinator, include the displayed `expected_revision` and select an action from the current `allowed_actions`. If the coordinator returns 409, refresh the task and recheck the decision before retrying.

### Call the task API

Use these paths on the SDK service or prefix them with `/services/{service}` through Gateway. Preserve the entire task ID, including the `{service}~` prefix for [global routes](interactive-tasks.md#follow-one-answer). No raw WebSocket connection is required.

| Request | What to check |
| --- | --- |
| `POST /tasks` | Send `{"task_id":"echo~1","payload":{"text":"Hello"}}` to the echo service. A 202 confirms acceptance. Retry lost responses with identical input and ID. Changed input under a retained ID conflicts. |
| `GET /status/{task_id}` | Read `event.status` and any `event.result`. A 404 can precede the first event. |
| `GET /history/{task_id}?after={event_id}` | Read up to 64 events after the exclusive cursor. Omit `after` for the first page. |
| `GET /events/{task_id}` | Resume SSE with the last processed status `event_id` in `Last-Event-ID`. On a gap or history 410, read latest status and restart retained history. Missing decisions remain unconfirmed. |
| `POST /tasks/{task_id}/interactions` | For supported actions, check `allowed_actions` when supplied, the revision and any open question. Match the 202 receipt to a [feedback decision](interactive-tasks.md#check-the-workers-decision) by `interaction_id`. Receipt offsets and revisions cannot resume status replay. |
| `POST /tasks/{task_id}/cancel` | Send an empty body when enabled. Portable cancellation is graceful. A 202 confirms the request. Wait for `cancelled`, `failed` or `completed` to learn the actual outcome. |

A Gateway grant is required for each service. Keep [task request usage and revision estimates](conversational-services.md#account-for-a-revision) separate. Studio can inspect retained task events. Native broker statistics and recovery controls require their own advertised support.

## Migrate an existing service

1. **Preserve existing clients.** Keep existing RabbitMQ + Redis workers and native Spooltail routers in place. Legacy query-based `GET /history` remains separate from the portable task path. If neither the service flag nor the profile is present, use the existing capability rules. Hide unsupported controls on an incomplete or inconsistent opt-in.
2. **Add a separate registration.** Give the new service its own credentials, work namespace and checkpoints. Start with the smallest mode that preserves the required behavior. Check discovery, replay and results through Gateway before routing clients to it.
3. **Guard automated steps.** Only schedule authorized, compatible `read_only` services automatically. Use actual completed text or validated sources. Stop on missing output. Require explicit confirmation and application idempotency for external writes. A retry or cancellation cannot undo an external effect.
4. **Drain before switching.** Stop new submissions to the old registration, resolve open questions and drafts, and check terminal outcomes. Keep the old backend, coordinator state and worker checkpoints available for existing task IDs and audit. Changing the backend moves no queues, history, pending decisions or snapshots. Route new tasks to the verified registration. To roll back, drain it and restore the prior routing and matching state.

## Test both backends

Use two disposable Compose projects, one at a time, with fresh state, distinct loopback ports and the same component builds. Keep the live Docker Desktop project on Spooltail. Follow Deploy's preview setup and verification instructions for each project.

| Run | Compose selection | Expected discovery |
| --- | --- | --- |
| Spooltail | Use the [portable setup](#try-all-three-modes) without the RabbitMQ overlay. | All six profiles say `spooltail`. |
| RabbitMQ + Redis | Add `profiles/portable-rabbit.compose.yaml` last and set `PORTABLE_BACKEND=rabbitmq_redis` before startup. Clear any per-service overrides. | All six profiles say `rabbitmq_redis`, with no `spooltail.*` flags. The base reference service can still use Spooltail. |

The test overlay supplies private RabbitMQ 4 and Redis 7 with append-only persistence and file-based connection settings. To test a mixed workflow in another disposable project, include the test overlay and set a per-service override such as `TRANSLATE_BACKEND=rabbitmq_redis` with `PORTABLE_BACKEND=spooltail`.

On **each** backend, run [Deploy](https://github.com/Relayna/relayna-deploy)'s `verify-portable` check with the same project, files and profiles used at startup. The Compose command ends in `run --rm --no-deps interactive-provision verify-portable`. Expect `Portable services passed` after all six services, approval and a separate cancellation. For direct worker integration tests, see `interactive/tests/test_portable.py` in [Examples](https://github.com/Relayna/relayna-examples). Set `PORTABLE_TEST_BACKENDS` to the backend under test and provide its disposable connection settings. Leaving it unset skips those tests.

Repeat the three-mode walkthrough with approval and decline. Also check the following cases.

- Submit `report` twice with the same ID and input. Check for one logical result and no chat controls. Reconnect to the status stream from a prior event.
- Cancel a waiting `review` and verify its terminal status. On a fresh review, retry an identical approval and verify one decision. Check that a stale question cannot release text.
- [Search, filter and translate](conversational-services.md#review-sources-before-translating). Check explicit source review, edit and restore a complete translation, then finish it. Match task IDs in Studio. A superseded draft must never release the next step.

The preview uses a single coordinator and local SQLite checkpoints. These checks cover functional behavior. Measure failure recovery, storage retention and concurrent load separately for each [backend](architecture.md#choose-a-backend-per-service).
