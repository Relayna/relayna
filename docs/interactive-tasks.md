# Interactive tasks v1

A translation worker asks which meaning of “bank” to use. The caller answers, then changes the target language. Both decisions belong to the same translation task. A request to summarize the translation starts a new task.

**Preview.** The [pinned quickstart](quickstart.md) still runs the echo example. For this walkthrough, use the coordinated `feat/interactive-tasks-v1` drafts of [Deploy](https://github.com/Relayna/relayna-deploy), [Examples](https://github.com/Relayna/relayna-examples), Gateway, SDK and Spooltail (broker and Python client). Component links open the default branches. Switch to the drafts for preview instructions.

For a conversation spanning several services, see [Conversational services](conversational-services.md). For an approval without chat or a draft, try the [portable review worker](portable-services.md#try-all-three-modes) on Spooltail or RabbitMQ + Redis. The broker-specific setup below describes the original Spooltail preview.

## Discover what the service supports

**Each service opts in.** Registering an existing task service leaves its behavior unchanged. For each authorized [Gateway registration](https://github.com/Relayna/relayna-gateway/blob/main/docs/relayna-task-services.md), read `GET /services/{service}/relayna/capabilities`. Use the registration name as the service ID. Look for **both** additions to the SDK's `GET /relayna/capabilities` response.

- `feature_flags` includes `relayna.interactions.v1`.
- The top-level `interaction` object has `version` set to `"1.0"`, a `title`, a `description`, an `input_schema` for the task payload and an `actions` list. Each action has a `name`, a `title` and its own `input_schema`.

The optional generic client builds controls from these self-contained JSON Schema objects. The demo uses strings, booleans, integers, choices (`enum`), defaults and titles. Never fetch remote schema references. If either addition is missing or unsupported, keep the ordinary [task flow](architecture.md) and omit interaction controls. WebSocket feedback support alone is insufficient.

## Follow one answer

These examples show the Gateway requests. The demo browser uses a coordinator that checks session ownership and keeps Gateway credentials server-side.

Submit this translation with clarification enabled to `POST /v1/tasks?service=translate`. The global task ID starts with the registration name and a tilde.

```json
{
  "task_id": "translate~42",
  "payload": {"text": "Meet me at the bank.", "language": "French", "ask": true}
}
```

The worker can ask a question in an ordinary status event like this one.

```json
{
  "task_id": "translate~42",
  "event_id": "s1",
  "timestamp": "2026-12-15T10:00:00Z",
  "spec_version": "1.0",
  "status": "waiting_for_input",
  "meta": {
    "interaction": {
      "revision": 0,
      "allowed_actions": ["answer", "pause", "cancel"],
      "question": {
        "id": "q1",
        "prompt": "Which bank?",
        "choices": ["Financial institution", "Riverbank"],
        "expires_at": "2026-12-15T10:05:00Z"
      }
    }
  }
}
```

Only `revision` is required in ordinary `meta.interaction` updates. When present, `allowed_actions` narrows the choices for this task. Match the open question on this service and task, even if another task uses the same question ID. Respect its RFC 3339 expiry when supplied.

Gateway routes both of these requests to the SDK's `POST /tasks/{task_id}/interactions`. Choose one and keep the full returned task ID.

- `POST /services/translate/tasks/translate~42/interactions` uses the registered service route. This route also works for existing unqualified task IDs.
- `POST /v1/tasks/translate~42/interactions` uses the global route for IDs of the form `{service}~{id}`.

Answer with the question ID and revision from the event.

```json
{
  "interaction_id": "reply-7",
  "action": "answer",
  "input": {"answer": "Riverbank"},
  "question_id": "q1",
  "expected_revision": 0
}
```

Choose one stable `interaction_id` per decision using the task ID syntax. Send a lowercase `snake_case` action and an object `input`. The optional nonnegative integer `expected_revision` guards against changes since the caller read the task.

| Action | What the caller sends |
| --- | --- |
| `answer` | The current `question_id` and a string answer as above. |
| `approve` | The current approval `question_id` and `{"approved":true}` or `{"approved":false}` for `waiting_for_approval`. |
| `finish` | An empty input object `{}` and the displayed `expected_revision` when the service offers an editable draft. |
| `pause` or `resume` | An empty input object `{}` when the worker offers the action. |
| `change_language` | Input such as `{"language":"Thai"}` if the service advertises it. |
| `cancel` | Use the existing `POST /tasks/{task_id}/cancel` route when enabled. This reserved name never goes to `/interactions`. |

### Check the worker's decision

**HTTP 202 confirms durable receipt.** Spooltail has recorded the command. The worker can still reject it.

```json
{"task_id":"translate~42","interaction_id":"reply-7","status":"received","offset":8}
```

If the response is lost, retry the identical command with the same ID. While retained, it returns the original receipt even after sealing. Reusing the ID with a changed command or sending a new command after sealing returns `409`. Invalid commands, including replies without a `question_id`, return `422`.

Look for a `feedback` event with the same `interaction_id` on this task's timeline. Its `meta.interaction` records the action, disposition and revision.

```json
{"interaction_id":"reply-7","action":"answer","disposition":"applied","revision":1}
```

Suppose a language change still targets revision 0. The worker reports `rejected` and stays at revision 1. It can include a safe `reason`. Keep secrets and submitted inputs out of status metadata. Once `change_language` is allowed, a fresh command with a new ID and `expected_revision` of 1 can change the target to Thai at revision 2.

The worker can report `running`, `paused` or `revising` after a decision. Only `completed`, `failed` and `cancelled` end the task.

### Review and finish a draft

In the preview, a `running` event with `result.text` and `finish` in `allowed_actions` gives the user an editable draft. Show it immediately. When a content edit applies, hide the superseded text while the replacement is in progress. The translation worker starts the replacement without waiting for the older request to finish and tries to cancel obsolete work. A provider may still charge for work it already started.

To accept the Thai draft at revision 2, send this command on the same task.

```json
{"interaction_id":"finish-9","action":"finish","input":{},"expected_revision":2}
```

The preview rejects a missing or stale revision. A successful Finish advances the revision to 3 and starts finalization. Wait for `completed` before starting a related task. By default, the preview keeps drafts open until the user finishes or cancels. Operators can configure a numeric `INTERACTIVE_WINDOW_SECONDS` for automatic completion. Disable any separate upstream edit timer when the parent owns the session.

When approval is required the worker withholds draft text, offers `approve` and issues a new question after edits. Finish cannot bypass approval. Other services can use their own actions and completion policies.

### Resume the timeline

Use the existing status, history and server-sent events (SSE) routes. Resume history with `after` or SSE with `Last-Event-ID` using the last processed **status event ID**. Never use the receipt offset or revision as a replay cursor. On a gap, check latest status and restart from retained history. A missing decision remains unconfirmed. See the [Protocol wire contracts](https://github.com/Relayna/relayna-protocol/blob/main/contracts/v1.0/README.md).

## How the worker resumes safely

The [SDK service](https://github.com/Relayna/relayna-sdk/blob/main/docs/spooltail.md) opts in through `create_spooltail_status_router` with an `interaction` descriptor and an async `authorize_interaction` callback. Configure the private broker's `spooltail_ws_url` and give each service distinct work, status and feedback topics. Set `cancel_topic` separately to enable cancellation.

1. **Authorize.** Gateway enforces service grants. The private SDK service calls `authorize_interaction(request, task_id, command)` with the validated command before broker access. The demo's separate `authorize_feedback` callback denies direct feedback WebSocket writes.
2. **Wait.** Save the task checkpoint, including the revision, open question and last resolved feedback ID. Call `await context.defer(delay_ms=1000)` and return immediately. Spooltail's `DEFER` releases the lease until the next eligible claim. The SDK uses `Lease.deferrals` to exclude these waits from the retry budget.
3. **Resolve.** On reclaim, restore the checkpoint and page through `await context.feedback_history(after=last_resolved_id)` in broker order, up to 64 at a time. Each `feedback_id` equals the `interaction_id` and the payload contains the full command. Recheck the action, revision and question at application time. Reject missing, stale, mismatched or expired replies. Deduplicate effects by task and interaction ID and publish each decision through `context.publish_status`.
4. **Finish.** Call `await context.seal_feedback(after=last_resolved_id)` before finalizing the result. If new feedback won the race, resolve it and retry the seal. After a successful [Spooltail seal](https://github.com/Relayna/relayna-spooltail/blob/main/docs/workers.md#seal-feedback-before-publishing-artifacts), report `finalizing` and use the finalization ID to deduplicate external writes before completion.

## Start a related task

The Examples repository supplies two reference workers.

- **Translation** uses a small offline vocabulary or an adapter for an existing downstream text service. The worker handles language, glossary and tone changes. The downstream service keeps its original API.
- **Summary** extracts the first sentences as bullets and offers `set_length`. It can run locally or use a fresh [Cell](https://github.com/Relayna/relayna-cell/blob/main/docs/index.md) workload per revision. The supervisor keeps checkpoints and broker access outside the sandbox.

To summarize the completed translation, submit its text under a new ID such as `summarize~17`. The demo coordinator copies the text and adds three optional fields to the child payload. The worker repeats them in `meta.interaction` so readers can trace the summary to its source.

| Field | Example |
| --- | --- |
| `parent_service` | `translate` |
| `parent_task_id` | `translate~42` |
| `parent_revision` | `3` |

Authorize each task separately. The [Studio](https://github.com/Relayna/relayna-studio/blob/main/docs/index.md) preview shows a read-only timeline from status history. Answer questions in the originating client.
