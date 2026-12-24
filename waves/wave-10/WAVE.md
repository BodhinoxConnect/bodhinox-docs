# Wave 10

**Status:** Finished and merged
**Pull request:** [#218](https://github.com/BodhinoxConnect/bodhinox_chat/pull/218), merged 2026-12-16 as `e12ebb55`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.2-f | Zapier, Make and n8n packages, and the in-app setup page | L | Done | [#218](https://github.com/BodhinoxConnect/bodhinox_chat/pull/218) `e12ebb55` |
| v1.3-d | Daily or weekly summary of failed automations | S | Done | [#218](https://github.com/BodhinoxConnect/bodhinox_chat/pull/218) `e12ebb55` |
| v1.3-f | Failure path on message steps in flows | M | Done | [#218](https://github.com/BodhinoxConnect/bodhinox_chat/pull/218) `e12ebb55` |
| v1.3-h | Tasks on leads, part 1 | M | Done | [#218](https://github.com/BodhinoxConnect/bodhinox_chat/pull/218) `e12ebb55` |
| v1.3-m | Delivery time limit (TTL) on templates | S | Done | [#218](https://github.com/BodhinoxConnect/bodhinox_chat/pull/218) `e12ebb55` |

## What was built

### v1.2-f: Zapier, Make and n8n packages, and the in-app setup page
- **Closes:** Zapier, Pabbly and other tools (ready-made apps).
- **Built:** `integrations/zapier` (API-key auth, REST-hook triggers, actions, search, dropdowns), `integrations/make`, `integrations/n8n`; a partner pack and guides for Pabbly, viaSocket, Integrately and Zoho Flow; Settings > Integrations > Automation tools with cards driven by `AUTOMATION_TOOL_LINKS`; a CI job for the packages.
- **Switch:** `AUTOMATION_TOOLS_ENABLED` (hides the page).

### v1.3-d: Daily or weekly summary of failed automations
- **Closes:** summary of failed automations for owners.
- **Built:** A scheduler queues `automations.failure_summary` per workspace at 09:00 local time (weekly on Mondays). The job counts failed flow runs, rule failures and sequence step failures, plus runs handed over or recovered; nothing is sent when the total is zero. One notification with the top 5 names and a link to the filtered logs; the last-sent date is saved in the same transaction. Off / Daily / Weekly control.
- **Switch:** `AUTOMATION_FAILURE_SUMMARY_ENABLED`.

### v1.3-f: Failure path on message steps in flows
- **Closes:** a failure path on message steps in flows.
- **Built:** Every customer-facing send step gets an optional "Failed" port (`failure_next`). One helper decides: an unclear outcome never takes the failure path; a transient failure waits for V1-D's retry result; a definite refusal logs the reason code, sets `last_error_code` and continues at `failure_next`. Unwired = today's behaviour. Recovered runs end "completed" with a run event. Loops refused at publish.
- **Switch:** `FLOW_SEND_FAILURE_PATH_ENABLED`.

### v1.3-h: Tasks on leads, part 1
- **Closes:** tasks and reminders on leads (model, API, My tasks, reminders).
- **Built:** `tasks` gains `deal_id`, `conversation_id`, `message_id`, `note`, `remind_at`, `reminded_at` with composite foreign keys, and kind `deal_closing`. Generic logic moves to `src/lib/tasks/` (re-exported for appointments). `/api/tasks`; a task on a chat is visible only if the chat is. Job `tasks.reminders_due` fires each reminder once (`task_due`). New page `/tasks` "My tasks".
- **Switch:** `TASKS_ON_LEADS_ENABLED`.

### v1.3-m: Delivery time limit (TTL) on templates
- **Closes:** how long a message keeps trying to deliver.
- **Built:** `whatsapp_templates.message_send_ttl_seconds` (null = Meta default). A "Stop trying to deliver after" control with ranges per category; sent on create and edit; read back by template sync; shown read-only in the campaign wizard and the flow template step. Warn before editing an approved template. Marketing TTL stays "Meta default" until v1.4-e and Meta's confirmation.
- **Switch:** `TEMPLATE_TTL_ENABLED`.
