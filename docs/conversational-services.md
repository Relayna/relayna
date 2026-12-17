# Conversational services v1

Ask for a summary, check the sources first and adjust the translation without repeating the original request. The conversation keeps the context. Each service gets a separate task with its own permissions and history.

**Preview setup.** Use the coordinated `feat/conversational-services-v1` drafts. Follow `docs/interactive.md` in [Deploy](https://github.com/Relayna/relayna-deploy) to enable the `conversation` Compose profile, mount the Cortex client and run all four [Examples](https://github.com/Relayna/relayna-examples) services. Use manual completion for this walkthrough. Component links open the default branches. The [pinned quickstart](quickstart.md) still runs the echo example.

## Review sources before translating

Start a conversation in Cortex and send this request.

> Search for electric vehicles in Thailand, remove duplicates, let me review the sources, then translate into Thai and summarize in 3 bullets.

```mermaid
flowchart TD
    Search["1 · search"] -->|"Source list"| Filter["2 · filter"]
    Filter --> Review{"Review sources"}
    Review -->|Stop| EndHere["Keep results and stop"]
    Review -->|Continue| Translate["3 · translate"]
    Translate -->|"Edit or restore"| Translate
    Translate -->|"Finish and wait for completion"| Summary["4 · summarize"]
    Summary -->|"Finish"| Done["Completed summary"]
```

1. **Inspect the sources.** Open the linked `search` and `filter` tasks to compare the original list with the deduplicated list. Both tasks have already completed. Check the titles, URLs and snippets. Matching URLs can identify duplicates, but two different sites can carry the same story.
2. **Choose Continue or Stop.** The coordinator waits for a button press. **Stop** leaves the completed results available and skips translation and summary. **Continue** sends the reviewed material to `translate`. It grants no approval to release a worker's output.
3. **Review the Thai draft.** Watch the translation arrive in segments. Send “Make it formal” to the translation task and compare the complete drafts. Restore the earlier draft if you prefer it. Choose **Finish** to accept the current draft. The coordinator waits for completion before starting `summarize`.
4. **Check the summary.** Review the three bullets. To change the length, use `set_length` on this task. Choose **Finish** again and check for `completed`. A failed or cancelled task cannot supply the next step's input.

For a shorter test, send “Search for solar energy” and then “Only include results from 2026” in the same conversation. Look for **two search task IDs**. The caller carries the query forward and adds a date constraint. The first result remains available. Both walkthroughs work with the planner disabled.

## Choose how to handle a follow-up

The [caller and service](architecture.md#where-conversation-happens) can each interpret a request. For example, the caller can turn a date refinement into structured search input. A translation worker can answer a question about its own draft. Using a model to produce output does not by itself enable service messages.

The coordinator's `GET /api/services` lists each service ID, its interaction schema and any conversation descriptor. For direct discovery, read `GET /services/{service}/relayna/capabilities` through the [Gateway registration](https://github.com/Relayna/relayna-gateway/blob/main/docs/relayna-task-services.md). Look for `relayna.conversation.v1` in `feature_flags` and a top-level `conversation` object like this one for translation.

```json
{
  "version": "1.0",
  "natural_language": true,
  "strategy": "incremental",
  "streaming": true,
  "revisions": true,
  "side_effects": "read_only",
  "output": "text"
}
```

All fields are required when a service opts in. The [SDK service](https://github.com/Relayna/relayna-sdk/blob/main/docs/spooltail.md) supplies both `interaction` and `conversation` to `create_spooltail_status_router`. The interaction descriptor can have an empty `actions` list. Keep the [structured interaction controls](interactive-tasks.md) and ordinary task history available to older services. Only offer actions supported by the current task state.

| Strategy | When to use it |
| --- | --- |
| `reexecute` | New parameters require fresh data. Start another `search` task. |
| `postprocess` | The data is already available. Give `filter` the previous sources without repeating the search. |
| `incremental` | An open task can reuse unchanged work. Recompute affected translation segments. |
| `live` | The service can revise an active draft, such as a summary with a new bullet count. |
| `clarify` | Resolve missing input by answering the worker's current question before proceeding. |
| `read_only` | Inspect or explain existing work without changing it. |

The strategy describes how to handle a follow-up. Separately, `side_effects` describes whether the service reads data or can make external changes. The planner cannot automatically start an `external` service, select arbitrary HTTP endpoints, access secrets, approve results or finish tasks. Treat retrieved text as untrusted data and keep it out of planning instructions.

## Talk to a running task

When `natural_language` is true and `message` is allowed, use the existing `POST /tasks/{task_id}/interactions` on the SDK service. For example, at interaction revision 4 send the following command through the [interaction routes](interactive-tasks.md#follow-one-answer).

```json
{
  "interaction_id": "16df8d46-9fcc-456a-ab0f-b45326cc5c01",
  "action": "message",
  "input": {"text": "What tone are you using?"},
  "expected_revision": 4
}
```

Find the status event whose `meta.conversation.reply_to` matches the interaction ID. Read the answer in `message`. A read-only question leaves both revisions unchanged. On a translation with two paragraphs separated by a blank line, try “Make paragraph 2 formal” to edit just that paragraph, then “Explain paragraph 2” to inspect the change.

Workers can use `context.publish_interaction` with `message` and `conversation` to publish replies. Include at least one field in `meta.conversation` when present. Keep raw user input out of metadata and limit any `description` to 256 characters.

Bind mutations to the displayed `meta.interaction.revision` using `expected_revision`. Check the worker's decision after receipt. Use the current, unexpired question ID for `answer` or `approve`. A gated task withholds unapproved text, partials and snapshots and offers neither Restore nor Finish. An edit invalidates the old approval question. Pause, resume, cancellation and the [feedback seal](interactive-tasks.md#how-the-worker-resumes-safely) still apply.

## Track drafts and select a revision

| Identifier | What it tells you |
| --- | --- |
| `meta.interaction.revision` | Which state a command targets. A pause can advance this number without changing the text. |
| `meta.conversation.sequence` | Which partial is newer within the current interaction revision. Replace the displayed text with the full cumulative `result.text`. Clear it when an edit supersedes the work. |
| `meta.conversation.content_revision` | Which complete snapshot of `result.text` the worker published, starting at 1 per task. A repeated announcement keeps the same number. |
| `event_id` | Where to resume status history or a server-sent event stream. |

A draft marked `partial: true` cannot be finished or restored. A complete snapshot can exist while its task is still running.

**Restore creates a branch.** Suppose the worker has published content revisions 1 and 2. Send `restore` with `input` set to `{"content_revision":1}` and `expected_revision` set to the current interaction revision. The worker publishes content revision 3 with `parent_content_revision: 1`. Revision 2 remains available for comparison.

Once the parent task completes, select an earlier snapshot for a separate child with top-level `parent_task_id` and `content_revision` on the coordinator's `POST /api/tasks`. The coordinator supplies the selected text and [parent fields](interactive-tasks.md#start-a-related-task). The child's `parent_revision` still refers to the parent's **interaction** revision.

## Resume a conversation

Deploy's coordinator stores the timeline and advances the chain server-side. Use the same `X-Demo-Session` header across reloads. Keep the demo on a trusted local machine. Anyone with the session value can act as its owner.

- Create a conversation with `POST /api/conversations` and a UUID `conversation_id`. Find its ID again with `GET /api/conversations`.
- Send a UUID `turn_id` and either `text`, a structured `service` and `payload`, or an explicit review `decision` (`continue` or `stop`) to `POST /api/conversations/{id}/messages`. Retry an identical turn with the same ID. Changed input needs a new ID.
- Read `GET /api/conversations/{id}` about once a second while `busy` or `active_task_id` is set. An idle coordinator can still be awaiting review (`review_required`) or a task decision. Open the linked task to act on it.
- Resume `GET /api/tasks/{id}/events` with `Last-Event-ID` or fall back to [retained status history](interactive-tasks.md#resume-the-timeline). See the [Protocol contracts](https://github.com/Relayna/relayna-protocol/blob/main/contracts/v1.0/README.md) for event formats.

## Preview limits

- `search` requires `query` and accepts `language` and an ISO date in `published_after`. Both `search` and `filter` accept a `limit` of 1–10. Each source has three string fields (`title`, `url` and `snippet`). Workers encode the array of sources as JSON in `result.text` and may also return `result.sources`. Pass the JSON string as `text` to `filter`, optionally with a `keyword`.
- Translation takes up to 20,000 characters of `text` and a target `language`. Enable `ask` for clarification or `approval` for gated release. Summary accepts `text`, `bullets` and `approval`.
- The local search fixture supplies sample results. Offline translation leaves unknown words unchanged and offline summaries extract sentences. Live providers can receive submitted text and incur charges, including for work superseded by an edit. Use synthetic inputs.
