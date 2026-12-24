# Wave 1

**Status:** Finished and merged
**Pull requests:** one per feature, see the table
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.1-a | Two-replica readiness and staging support | M | Done | [#204](https://github.com/BodhinoxConnect/bodhinox_chat/pull/204) `25467c67` |
| v1.1-b | Error tracking, slow-query tracking, memory limits | M | Done | [#199](https://github.com/BodhinoxConnect/bodhinox_chat/pull/199) `ce74a937` |
| v1.1-c | AI and bots stand down when the owner replies from the phone app | M | Done | [#202](https://github.com/BodhinoxConnect/bodhinox_chat/pull/202) `3d539459` |
| v1.1-d | Alert when the AI hands over and nobody is assigned | S | Done | [#203](https://github.com/BodhinoxConnect/bodhinox_chat/pull/203) `dae56c7d` |
| v1.2-w1 | Website chat: data model, third channel, widget admin | L | Done | [#198](https://github.com/BodhinoxConnect/bodhinox_chat/pull/198) `33aa48da` |

## What was built

### v1.1-a: Two-replica readiness and staging support
- **Closes:** staging environment, 2 copies of web and worker, move to Singapore (code side).
- **Built:** (1) Move worker alert state from process memory to a one-row worker-only table `ops_alert_state`, updated by compare-and-set so one replica sends each alert. (2) Shared send pacing: table `whatsapp_send_budget` and definer function `crm_take_send_budget(config_id, wanted, per_second)` (80/s, 20/s for phone-app numbers), called from the campaign dispatch pass; zero granted means a short sleep, not a failure.
- **Switch:** none for pacing and alert state; `APP_ENV=staging` turns on the staging guards.

### v1.1-b: Error tracking, slow-query tracking, memory limits
- **Closes:** error tracking (no customer content), slow-query tracking, memory limits.
- **Built:** `src/lib/ops/error-report.ts` using `@sentry/node` on server and worker only, with a scrubber that keeps error name, stack, route template, job type, release and a hashed account id; messages are replaced unless the error is one of our typed errors. Hooks: `src/instrumentation.ts`, worker job failures, unhandled rejections, and a first-party `POST /api/ops/client-error` (4 KB cap, rate limited, no free text).
- **Switch:** `ERROR_TRACKING_ENABLED` (+ `ERROR_TRACKING_DSN`). Slow-query log and memory caps ship on.

### v1.1-c: AI and bots stand down when the owner replies from the phone app
- **Closes:** the AI stops when the owner replies from the WhatsApp Business phone app.
- **Built:** In `applyEchoes`, a new echo row (never history, never older than 24 h) sets `conversations.phone_app_reply_at`, `bot_paused`, `bot_paused_until` and stamps `whatsapp_config.phone_app_last_seen_at`, in the same transaction as the echo. Pause length is a new AI setting (default 240 minutes, 15 to 1440).
- **Switch:** `AI_ON_PHONE_APP_NUMBERS_ENABLED` (off = today's rule). The echo-driven pause itself ships on.

### v1.1-d: Alert when the AI hands over and nobody is assigned
- **Closes:** alert when the AI hands a chat over and no one is assigned.
- **Built:** New event `handoff_unassigned` (push on by default). Sent from `pauseConversationForStaff` when no agent ends up assigned, to owners, admins and agents who may see the chat. Title "A chat is waiting for a person", body is the contact name only. One reminder per chat after N minutes (workspace setting `handoff_reminder_minutes`, default 15, 0 = off) through job `inbox.handoff_reminder`.
- **Switch:** none (safety fix).

### v1.2-w1: Website chat: data model, third channel, widget admin
- **Closes:** website chat widget (foundation); how many widgets.
- **Built:** Tables `web_widgets` (public key, allowed domains, appearance, display rules, pre-chat form), `web_visitors` (hashed token), `web_chat_sessions` (page, referrer host, UTM, device, country, lead flag, consent). `conversations.web_widget_id`, a wider channel check (NOT VALID then validated) and a unique index built CONCURRENTLY. Keep `Channel` as it is and widen only `ConversationChannel` with `'webchat'`.
- **Switch:** `WEBCHAT_ENABLED`.
