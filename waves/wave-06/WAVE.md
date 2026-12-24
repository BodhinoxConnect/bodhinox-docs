# Wave 6

**Status:** Finished and merged
**Pull request:** [#214](https://github.com/BodhinoxConnect/bodhinox_chat/pull/214), merged 2026-12-16 as `3430d240`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.1-h | WhatsApp opt-out: own keywords, confirmation, resubscribe button, one switch for all channels | M | Done | [#214](https://github.com/BodhinoxConnect/bodhinox_chat/pull/214) `3430d240` |
| v1.1-r | Bulk mark as unread, and "customer deleted this message" | M | Done | [#214](https://github.com/BodhinoxConnect/bodhinox_chat/pull/214) `3430d240` |
| v1.2-w7 | Website chat: where, when and how the widget appears | M | Done | [#214](https://github.com/BodhinoxConnect/bodhinox_chat/pull/214) `3430d240` |
| v2.0-g | Calling in the public API and call events for webhooks | M | Done | [#214](https://github.com/BodhinoxConnect/bodhinox_chat/pull/214) `3430d240` |
| v2.0-h | Hand a ringing call to a teammate, join a live call, warm transfer | L | Done | [#214](https://github.com/BodhinoxConnect/bodhinox_chat/pull/214) `3430d240` |

## What was built

### v1.1-h: WhatsApp opt-out: own keywords, confirmation, resubscribe button, one switch for all channels
- **Closes:** opt-out and opt-in handling.
- **Built:** Table `consent_settings` (own opt-out and opt-in words, two replies, resubscribe button, all-channels flag). The WhatsApp inbound path reads it, records consent, then sends the confirmation once through an outbound intent keyed to the inbound message. With the button on, the opt-out reply carries one button whose exact id is the only button that can opt someone back in.
- **Switch:** `WHATSAPP_CONSENT_SETTINGS_ENABLED`.

### v1.1-r: Bulk mark as unread, and "customer deleted this message"
- **Closes:** bulk mark as unread; show "customer deleted this message".
- **Built:** (A) Add `unread` to the bulk action union, calling the existing helper with the same audit and visibility rules. (B) Recognise Meta's delete notice, find the exact customer row in the same account and conversation, set `deleted_by_customer_at` and clear the text, media and payload; neutral marker in the list preview; no job, no alert. The same for a phone-app "revoke" echo on business rows. Tombstone bubble;
- **Switch:** none (two register fixes).

### v1.2-w7: Website chat: where, when and how the widget appears
- **Closes:** control where, when and how many website widgets appear.
- **Built:** `display_rules` with one shared pure module used by settings and the loader: page rules (up to 30 patterns with `*`), device, side and offsets, auto-open after seconds or scroll (once per visitor per day), teaser bubble, hide the launcher, schedule. Own buttons with `data-bodhinox-chat` and `BodhinoxChat.on()`. Duplicate widget; routing-rule condition "widget"; one widget per page;
- **Switch:** `WEBCHAT_ENABLED`.

### v2.0-g: Calling in the public API and call events for webhooks
- **Closes:** Calling API and call events; groundwork for CRM call logging.
- **Built:** Webhook events `call.ringing`, `call.answered`, `call.ended`, `call.missed`, `call.permission_updated`, `call.recording_ready`, emitted through the domain event feed in the same transaction as the state change. The new types are explicitly excluded from flow triggers. Scopes `calls:read` and `calls:write`; `GET /api/v1/calls`, `/calls/{id}`, `/calls/permissions`, `POST /calls/permissions/request` (idempotency key).
- **Switch:** `WHATSAPP_CALLING_ENABLED`.

### v2.0-h: Hand a ringing call to a teammate, join a live call, warm transfer
- **Closes:** transfer and join a call.
- **Built:** Part 1 (before answer): "Send to…" rewrites the ring targets (`ring_user_ids`); an admin can take over. Part 2 (during a call): a second agent joins through the first agent's browser over a second peer connection, signalled through `whatsapp_call_bridges`; the first browser mixes audio so everyone hears the right people; listen-only toggle;
- **Switch:** `WHATSAPP_CALL_BRIDGE_ENABLED` for part 2; part 1 under `WHATSAPP_CALLING_ENABLED`.
