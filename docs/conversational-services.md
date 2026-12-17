# Conversational services

Ask for a summary, check the sources first and adjust the translation without repeating the original request. The conversation keeps the context. Each service gets a separate task with its own permissions and history.

**Preview setup.** Component links open the default branches. Switch to the coordinated drafts before following `docs/interactive.md` in [Deploy](https://github.com/Relayna/relayna-deploy) and `interactive/README.md` in [Examples](https://github.com/Relayna/relayna-examples). Start a fresh local Compose project with the matching Cortex client and `INTERACTIVE_WINDOW_SECONDS=manual`. The [pinned quickstart](quickstart.md) still runs the echo example.

- **Four-service walkthrough.** The `feat/conversational-services-v1` drafts support source review, task messages and whole-draft restore. Use the `conversation` profile with `INTERACTIVE_CONVERSATION=1`.
- **Advanced walkthroughs.** Use the `feat/advanced-conversations` drafts for parallel searches, selective restore and revision usage. Add the `workflows` profile and `INTERACTIVE_WORKFLOWS=1` to the conversation setup. Check that `GET /api/services` reports `workflows_enabled: true` and lists the services you plan to use.
- **Portable services.** The [portable preview](portable-services.md) adds a choice of Spooltail or RabbitMQ + Redis for each service. It runs `report` in standard mode and adds an interactive `review` worker. Both can participate in a conversation without accepting task messages.

Use synthetic text. The fixture walkthroughs work without a planner or provider key. Only the [live streaming example](#watch-a-model-stream) needs a model. Cortex manages the demo session. For direct calls to the coordinator, send the same random UUID in `X-Demo-Session` on every request.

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

## Run two searches in parallel

In a new conversation on the advanced stack, send this request.

> Search for solar energy and wind energy in parallel, then summarize both in 3 bullets.

```mermaid
flowchart LR
    Solar["Search for solar energy"] --> Brief["Summarize both"]
    Wind["Search for wind energy"] --> Brief
    Brief -->|"Finish, then completed"| Done["Summary ready"]
```

Check for two distinct search task IDs. Either search can complete first. The summary starts only after both succeed. Open its task, review the draft and choose **Finish**. The offline summarizer extracts the first sentences in input order. With four sources per search, all three bullets can come from the solar results. Try five bullets to include wind.

To choose the services yourself, select **Build a workflow** in Cortex. Add two independent search steps. On the summary step, select both under **Use results from**, then choose **Run workflow**.

### Submit the graph through the API

To reproduce the graph with known node IDs, send `{"conversation_id":"<new UUID>"}` with a fresh UUID to `POST /api/conversations`. Use that ID in `POST /api/conversations/{id}/messages` and send this JSON.

```json
{
  "turn_id": "a8473747-fb22-4196-ad02-85851bc8a483",
  "workflow": {
    "nodes": [
      {"id": "solar", "service": "search", "payload": {"query": "solar energy"}},
      {"id": "wind", "service": "search", "payload": {"query": "wind energy"}},
      {"id": "brief", "service": "summarize", "depends_on": ["solar", "wind"], "payload": {"bullets": 3}}
    ]
  }
}
```

Use up to 12 nodes with unique IDs matching `[A-Za-z][A-Za-z0-9_-]{0,47}`. Each needs a payload. Omit `depends_on` for roots. For dependent nodes, omit `text` so the coordinator can supply results in dependency order. Use discovered `read_only` services with compatible inputs and a strategy other than `clarify`. Cycles and unknown dependencies are invalid.

### Rerun one branch

In Cortex, select the solar search, choose **Edit and re-run**, set the date to 2026-01-01 and choose **Re-run step**.

For the API example, read `GET /api/conversations/{id}` and record each entry's `id`, `generation` and `task_id` in `workflow.nodes` once the summary starts. Post this turn to the same messages endpoint. A rerun **replaces** the node payload, so repeat any settings you want to keep.

```json
{
  "turn_id": "6dd724f7-e24e-46eb-982b-4f48df55ada4",
  "rerun": {"node_id": "solar", "payload": {"query": "solar energy", "published_after": "2026-01-01"}}
}
```

| Node | What to check |
| --- | --- |
| `solar` | A new generation and task apply the date constraint. The fixture's 2025 costs entry disappears. |
| `wind` | The generation, task ID and result stay the same. |
| `brief` | The old summary is obsolete. A new generation uses the new solar result and the original wind result. Review and finish the replacement separately. |

Earlier tasks remain in history. If an old draft is still running, the coordinator requests cancellation. Follow the [current generation](architecture.md#how-a-workflow-advances) even if an older task later completes. A failed input blocks dependent steps. Rerun that input first.

To accept the replacement, send [Finish](interactive-tasks.md#review-and-finish-a-draft) to `POST /api/tasks/{id}/interactions` using the new summary task ID, a fresh UUID for `interaction_id` and the displayed revision. To stop the whole running workflow, send a fresh `turn_id` with `"decision":"cancel_workflow"` to the conversation instead. Check the linked tasks for their terminal outcomes.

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

All fields are required when a service opts in. The original [Spooltail integration](https://github.com/Relayna/relayna-sdk/blob/main/docs/spooltail.md) supplies both `interaction` and `conversation` to `create_spooltail_status_router`. With [RelaynaService](portable-services.md#build-a-standard-worker), choose `conversational` mode and supply both descriptors. The interaction descriptor can have an empty `actions` list. Keep the [structured interaction controls](interactive-tasks.md) and ordinary task history available to older services. Only offer actions supported by the current task state.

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

Find the status event whose `meta.conversation.reply_to` matches the interaction ID. Read the answer in `message`. A read-only question leaves both revisions unchanged.

Try these messages on a complete, editable translation in the advanced preview. Separate paragraphs with a blank line.

| Message | What to check |
| --- | --- |
| Preview a more formal version | The offline worker returns a sample without creating a version. |
| Make paragraph 1 formal | Only the first paragraph changes. |
| Apply that to the next paragraph | The worker repeats the preference on paragraph 2. |
| Explain paragraph 2 | The reply describes the settings used there. |
| Keep technical terms in English | Check which terms the worker recognized. For an exact preference, name a term in the source, such as “Keep EBITDA in English”. |

Workers can use `context.publish_interaction` with `message` and `conversation` to publish replies. Include at least one field in `meta.conversation` when present. Keep raw user input out of metadata and limit any `description` to 256 characters.

Send the displayed `meta.interaction.revision` as `expected_revision` on every conversation command. A 202 receipt means the command was recorded. [Check the worker's decision](interactive-tasks.md#check-the-workers-decision) before assuming an edit applied. Use the current, unexpired question ID for `answer` or `approve`. A gated task withholds unapproved text, partials and snapshots and offers neither Restore nor Finish. An edit invalidates the old approval question. Pause, resume, cancellation and the [feedback seal](interactive-tasks.md#how-the-worker-resumes-safely) still apply.

### Watch a model stream

For live translation or summary, configure the worker with `STREAM_KEY_FILE` pointing to a private provider key file, `STREAM_MODEL` (default `gpt-4.1-mini`) and optionally a trusted HTTPS `STREAM_BASE_URL`. This selects the streaming renderer over the translation child service, Cell summary or `SUMMARY_KEY_FILE` renderer. The worker sends text directly to an OpenAI-compatible provider. Keep the key outside the client directory.

1. Submit a long, single paragraph for translation without approval. The worker groups provider token deltas into short updates. Watch `result.text` grow **within the paragraph** over the task event stream. Each update replaces the previous text. A short response may finish in one update.
2. While the text is arriving, send “Make it formal”. Once applied, discard updates for the old interaction revision. The worker closes the superseded stream and can reuse unchanged completed segments. Cancellation is cooperative. An upstream service may keep working or bill for tokens already generated.
3. With `STREAM_INTELLIGENCE=1`, translate “We discussed equity.” When prompted, choose the intended meaning. Ask “Why did you translate equity that way?” and then “Make it appropriate for the board”. Check the explanation and the formal draft. A model can help interpret a request, but only the worker's supported edits can apply. Use the explicit controls to finish or approve.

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

### Restore one paragraph

On the advanced stack, start an offline `translate` task with `{"text":"Hello world.\n\nThanks.","language":"French"}`. The blank line separates two paragraphs. Leave approval off and wait for each complete draft before sending the next message on the same task.

| Version | Message | Expected offline draft |
| --- | --- | --- |
| 1 | Initial translation | Both paragraphs use the neutral tone. |
| 2 | Make paragraph 1 formal | Only paragraph 1 has a formal label. |
| 3 | Make paragraph 2 casual | Paragraph 1 stays formal and paragraph 2 gains a casual label. |
| 4 | Restore paragraph 2 from version 1 | Paragraph 1 stays formal and paragraph 2 returns to neutral. |

In Cortex, use **Version history** and **Compare with** to see word changes between 3 and 4. Then compare 1 and 4 to verify that the first edit survived. Open **Version branches**. Version 4 has `parent_content_revision: 3` because the worker edited version 3. Version 1 supplied just the second paragraph. A whole-draft restore of version 1 would branch directly from 1.

The worker copies the selected paragraph literally. Send “Reset paragraph 2” to translate it again using the current document settings. If the source and drafts have incompatible paragraph boundaries, the worker rejects the restore.

### Account for a revision

A worker can include `meta.revision_usage` alongside `meta.conversation` on a complete public snapshot in `running`, `revising` or `completed` status. For example, a worker might publish these fields in `meta`.

```json
{
  "conversation": {"content_revision": 4, "parent_content_revision": 3},
  "revision_usage": {"latency_ms": 320, "input_tokens": 100, "output_tokens": 40, "reused_segments": 1}
}
```

Count each `(task_id, content_revision)` once. Finish can repeat the same snapshot and usage. `latency_ms` measures worker rendering time. The `model`, token counts, reused segment count and `estimated_cost_usd` are optional. Missing values mean unknown.

For an estimate, configure `STREAM_INPUT_USD_PER_MILLION` and `STREAM_OUTPUT_USD_PER_MILLION` on the worker. With illustrative rates of $1 and $4 per million tokens, the counts above cost `(100 × 1 + 40 × 4) / 1,000,000 = $0.00026`.

For an opted-in registration, read `GET /services/{service}/tasks/{task_id}/revisions/usage` through Gateway, or `GET /v1/tasks/{task_id}/revisions/usage` with a qualified task ID. Check `history_truncated` before totaling `revisions`. These service estimates can omit superseded work, planner calls and other costs. [Gateway request charges](architecture.md#observability-and-usage) are separate.

## Resume a conversation

Deploy's coordinator stores the timeline and advances the chain server-side. Use the same `X-Demo-Session` header across reloads. Keep the demo on a trusted local machine. Anyone with the session value can act as its owner.

- Create a conversation with `POST /api/conversations` and a UUID `conversation_id`. Find its ID again with `GET /api/conversations`.
- Send a UUID `turn_id` to `POST /api/conversations/{id}/messages` with one operation per turn. Choose `text`, a `service` and `payload`, a `decision`, or on the advanced stack a `workflow` or `rerun`. Retry a lost response with the identical body and ID. Changed input needs a new ID.
- **Conversation stream.** Open `GET /api/conversations/{id}/events` with the session header. Each server-sent event carries full conversation detail in `data`, initially and on change. Reconnect for a fresh snapshot. On older coordinators, read `GET /api/conversations/{id}` while `busy` or `active_task_id` is set. Check `review_required` for a pending `continue` or `stop` decision.
- **Task stream.** Resume `GET /api/tasks/{id}/events` with the last status `event_id` in `Last-Event-ID` or fall back to [retained status history](interactive-tasks.md#resume-the-timeline). Confirm feedback and completion there. See the [Protocol contracts](https://github.com/Relayna/relayna-protocol/blob/main/contracts/v1.0/README.md) for event formats.
- **Idle conversation.** After `CONVERSATION_IDLE_SECONDS` (default 1,800), the coordinator suspends scheduling and watching. Tasks can still run. When detail shows `expired: true`, choose **Resume conversation** or send a new turn with `"decision":"resume"`. Recheck task status. Resuming cannot revive an expired worker question or reopen a completed task.

## Connect a service through an HTTP adapter

The operator registers an SDK worker in Gateway and mounts its scoped `{service}.key` in the coordinator's key directory. Discovery reads each registration's capabilities. The worker's `REST_CONFIG` selects a fixed endpoint, input schema, field mapping and result path. A user supplies only the declared inputs.

Try the `report` fixture with `{"text":"Demand rose.","title":"Energy"}` as its payload. The worker maps the fields to `document.content` and `document.heading` in a read-only POST and extracts `document.text`. Expect `result.text` to contain `# Energy`, a blank line and `Demand rose.` The task completes immediately. The fixture does not store a report.

See `interactive/rest.json` in Examples for the mapping. The OpenAPI importer produces a candidate for operator review. Check the destination, grants and side effects before using it. Operations marked `external` stay outside automatic workflows. The adapter requires explicit confirmation, an upstream that honors idempotency keys and no automatic retries for writes.

## Preview limits

- `search` requires `query` and accepts `language` and an ISO date in `published_after`. Both `search` and `filter` accept a `limit` of 1–10. Each source has three string fields (`title`, `url` and `snippet`). Workers encode the array of sources as JSON in `result.text` and may also return `result.sources`. Pass the JSON string as `text` to `filter`, optionally with a `keyword`.
- Translation takes up to 20,000 characters of `text` and a target `language`. Enable `ask` for clarification or `approval` for gated release. Summary accepts up to 20,000 characters, `bullets` (1–20) and `approval`. Check the combined size at joins. Offline translation leaves unknown words unchanged.
- The report fixture accepts up to 20,000 characters of text and an optional title up to 120 characters. Like search and filter, it has no draft or task chat. Start a new task or rerun the step to change its inputs.
