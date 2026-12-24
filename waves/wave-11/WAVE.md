# Wave 11

**Status:** Finished and merged
**Pull request:** [#221](https://github.com/BodhinoxConnect/bodhinox_chat/pull/221), merged 2026-12-17 as `fc82d814`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| igp-a | Ignore replies under comments, and the Instagram automation settings card | S | Done | [#221](https://github.com/BodhinoxConnect/bodhinox_chat/pull/221) `fc82d814` |
| v1.1-p | Right-to-left layout and Arabic | L | Done | [#221](https://github.com/BodhinoxConnect/bodhinox_chat/pull/221) `fc82d814` |
| v1.3-n | Message log across campaigns, chats and automations | M | Done | [#221](https://github.com/BodhinoxConnect/bodhinox_chat/pull/221) `fc82d814` |
| v1.3-o | API call log, webhook success rate, Resend for failed deliveries | M | Done | [#221](https://github.com/BodhinoxConnect/bodhinox_chat/pull/221) `fc82d814` |
| v1.4-o | Audit log records IP address and every sign-in | S | Done | [#221](https://github.com/BodhinoxConnect/bodhinox_chat/pull/221) `fc82d814` |

## What was built

### igp-a: Ignore replies under comments, and the Instagram automation settings card
- **Closes:** ignore replies under comments and your own messages.
- **Built:** Read `parent_id` from the comments webhook and store `parent_comment_id`. With the account switch on (default on), a thread reply starts no flow, rule or AI draft. A second own-comment guard compares the username (never stored or logged). `GET/PATCH /api/instagram/accounts/[id]/settings` and a settings card on Instagram > Comments.
- **Switch:** `INSTAGRAM_IGNORE_THREAD_REPLIES_ENABLED`.

### v1.1-p: Right-to-left layout and Arabic
- **Closes:** right-to-left support and Arabic for the daily screens.
- **Built:** `<html dir>` from the locale. Convert physical CSS to logical properties in the shell, UI primitives, inbox, contact panel, settings shell, dialogs and tables; an ESLint rule stops new physical classes. Directional icons flip. Customer text, names and numbers use `dir="auto"` / `<bdi>`. `messages/ar.json` for the part-1 namespaces with Arabic plural forms and font.
- **Switch:** `APP_EXTRA_LOCALES` (ar only when listed).

### v1.3-n: Message log across campaigns, chats and automations
- **Closes:** message-by-message log with export.
- **Built:** Reports > Message log: every outbound message with time, customer, channel, number, source (derived: campaign, AI, automation, API, team member), type, status, plain failure reason and price category. Filters, exact phone search, keyset paging, 90 days per query. Export as a queued job to private storage (max 500,000 rows) with a signed link; message text only when an admin ticks it.
- **Switch:** `MESSAGE_LOG_ENABLED`.

### v1.3-o: API call log, webhook success rate, Resend for failed deliveries
- **Closes:** API and webhook logs.
- **Built:** Table `api_request_log` (key, method, route template, status, duration, request id), written once per `/api/v1` call without ever failing the call; `X-Request-Id` on responses; 30 days. Success rate per webhook endpoint. `webhook_failed_payloads` (encrypted, only after the last failed attempt, 7 days, 200 per endpoint) and a Resend route that queues a fresh delivery with the same payload id.
- **Switch:** `API_LOGS_ENABLED`.

### v1.4-o: Audit log records IP address and every sign-in
- **Closes:** IP in the audit log; ordinary logins recorded.
- **Built:** One trusted `requestIp()` helper (rightmost forwarded hop) replacing the two copies. `audit_logs.ip`, filled by default from a transaction-local setting that `withTenant` sets, so existing writers need no edits. New entries: password sign-in, sign-out, sessions revoked, password reset, failed second step (throttled). IP filter and CSV column. IPs nulled after 180 days.
- **Switch:** none (safety work).
