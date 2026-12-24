# Wave 2

**Status:** Finished and merged
**Pull request:** [#205](https://github.com/BodhinoxConnect/bodhinox_chat/pull/205), merged 2026-12-15 as `54744c69`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.1-f | Teammate typing and two-people-in-one-chat warning | M | Done | [#205](https://github.com/BodhinoxConnect/bodhinox_chat/pull/205) `54744c69` |
| v1.1-g | Failed-message report with advice and a Meta-limits view | M | Done | [#205](https://github.com/BodhinoxConnect/bodhinox_chat/pull/205) `54744c69` |
| v1.2-w2 | Website chat: public visitor API and inbound pipeline | L | Done | [#205](https://github.com/BodhinoxConnect/bodhinox_chat/pull/205) `54744c69` |
| v2.0-a | Calling foundation | L | Done | [#200](https://github.com/BodhinoxConnect/bodhinox_chat/pull/200) `b6876444` |
| v2.1-a | WhatsApp Pay foundation | L | Done | [#201](https://github.com/BodhinoxConnect/bodhinox_chat/pull/201) `6aa7307a` |

## What was built

### v1.1-f: Teammate typing and two-people-in-one-chat warning
- **Closes:** warning when two people work on the same chat.
- **Built:** Table `conversation_presence` (viewing/typing per member per chat; rows older than 10 minutes are cleaned). `POST /api/presence/conversation` upserts the caller's row and returns who else is there (20 s viewing, 6 s typing). A client hook beats every 8 s and pings "typing" at most every 3 s. UI: "Priya is also here", "Priya is typing…", a non-blocking warning on Send with "Send anyway", and an eye dot in the list.
- **Switch:** `INBOX_COLLISION_ENABLED`.

### v1.1-g: Failed-message report with advice and a Meta-limits view
- **Closes:** reasons why messages failed.
- **Built:** The single catalogue `src/lib/whatsapp/failure-reasons.ts`: Meta code → group (meta_limit, payment, window_closed, recipient, template, media, account, connection, our_side, unknown), plain title, advice, `retry` (now / later / after_customer_replies / never) and optional `action`. Report query over failed messages and campaign recipients, de-duplicated by Meta message id, capped at 92 days.
- **Switch:** `FAILURE_REPORT_ENABLED`.

### v1.2-w2: Website chat: public visitor API and inbound pipeline
- **Closes:** website chat widget (server side, text only).
- **Built:** Public routes under `/api/public/webchat/[key]/`: `GET config`, `POST session`, `POST messages` (bearer visitor token, 4,000 characters, `client_message_id` for de-duplication), `GET messages?after=` (the visitor's own chat only), `POST read`.
- **Switch:** `WEBCHAT_ENABLED`.

### v2.0-a: Calling foundation
- **Closes:** receiving side of calling; Calling API client and `calls` webhook; call data.
- **Built:** Tables `whatsapp_calls` (direction, status, times, duration, who answered, SDP columns nulled at call end, newest event time so replays change nothing) and `whatsapp_call_settings` per number. Meta client for call settings and call actions. A dedicated `calls` branch in the webhook (today such events would be mistaken for message statuses) with a pure state machine.
- **Switch:** `WHATSAPP_CALLING_ENABLED` (and the `NEXT_PUBLIC_` mirror).

### v2.1-a: WhatsApp Pay foundation
- **Closes:** pay inside the chat (part 1 of 3).
- **Built:** Razorpay gateway only. Tables `whatsapp_pay_configs` (per number: configuration name, goods type) and `whatsapp_pay_requests` (unique reference of at most 35 characters, INR, amount up to Rs 5,00,000, items, status; only the worker may change status). `sendOrderDetailsMessage` posts the native `order_details` bubble with Review and Pay.
- **Switch:** `WHATSAPP_PAY_ENABLED`.
