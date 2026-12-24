# Wave 7

**Status:** Finished and merged
**Pull request:** [#215](https://github.com/BodhinoxConnect/bodhinox_chat/pull/215), merged 2026-12-16 as `0ce089c8`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.1-i | Consent status on each contact | L | Done | [#215](https://github.com/BodhinoxConnect/bodhinox_chat/pull/215) `0ce089c8` |
| v1.1-l | New alert choices: every new message, and new leads | M | Done | [#215](https://github.com/BodhinoxConnect/bodhinox_chat/pull/215) `0ce089c8` |
| v1.1-m | Language groundwork and Hindi, part 1 | L | Done | [#215](https://github.com/BodhinoxConnect/bodhinox_chat/pull/215) `0ce089c8` |
| v1.2-a | Save Shopify and WooCommerce orders as real orders | L | Done | [#215](https://github.com/BodhinoxConnect/bodhinox_chat/pull/215) `0ce089c8` |
| v1.2-c | More webhook events: contacts, tags, chat assignment and close, new deals | M | Done | [#215](https://github.com/BodhinoxConnect/bodhinox_chat/pull/215) `0ce089c8` |

## What was built

### v1.1-i: Consent status on each contact
- **Closes:** consent status on each contact.
- **Built:** Append-only table `contact_consent_events` (channel, kind, state, source, policy version), written by every consent path including the website chat form (source `form`), shown as a timeline. SMS and privacy consent columns on contacts (recorded for later use).
- **Switch:** `CONSENT_STATUS_V2_ENABLED` (history is written from day one; the rest is hidden while off).

### v1.1-l: New alert choices: every new message, and new leads
- **Closes:** alert options for all chats and new leads.
- **Built:** Events `new_message_any` (a customer wrote in a chat that is unassigned or mine) and `new_lead` (first-ever message from a contact). Off by default; push on for owners of workspaces with 3 or fewer members, set when the member is created. Emitted from the inbound path after consent and block checks; preferences are read first so large teams do not create rows for everyone.
- **Switch:** `NOTIFY_ALL_CHATS_ENABLED`.

### v1.1-m: Language groundwork and Hindi, part 1
- **Closes:** app in several languages (groundwork and daily screens in Hindi).
- **Built:** `ALL_LOCALES` (en, es, ko, pt, hi, ar, de, fr, zh) with direction and font; pickers show the four existing languages plus those in `APP_EXTRA_LOCALES`. Database checks widened to all nine codes. Per-key fallback to English in the server, worker and browser catalogues. Parity tests: strict for the four, "no extra keys, same ICU arguments" for the rest, plus `scripts/i18n-coverage.ts`.
- **Switch:** `APP_EXTRA_LOCALES` (empty by default).

### v1.2-a: Save Shopify and WooCommerce orders as real orders
- **Closes:** save Shopify and WooCommerce orders as real orders (ingest).
- **Built:** `upsertExternalOrder` in `src/lib/integrations/external-orders.ts`, called in the same worker transaction that claims the webhook receipt: insert or update on `(account_id, source, external_id)` with a status that never moves backwards. Status mapping for both stores; line items from the webhook body (max 500); no Bodhinox stock touched. New columns `external_number`, `external_store_id`, `external_updated_at`.
- **Switch:** `EXTERNAL_ORDERS_ENABLED`.

### v1.2-c: More webhook events: contacts, tags, chat assignment and close, new deals
- **Closes:** more webhook events for your own software.
- **Built:** New events `contact.created`, `contact.updated`, `contact.tag_added`, `contact.tag_removed`, `conversation.assigned`, `conversation.closed`, `deal.created`. Row triggers queue one `webhooks.record_event` job (ids only), and only when the workspace has an endpoint subscribed to that event; skipped during bulk actions and imports. The worker builds the payload at dispatch time and delivers once.
- **Switch:** `WEBHOOK_CRM_EVENTS_ENABLED` (events cannot be subscribed while off, so triggers stay idle).
