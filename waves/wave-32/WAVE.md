# Wave 32

**Status:** Finished and merged
**Pull request:** [#251](https://github.com/BodhinoxConnect/bodhinox_chat/pull/251), merged 2026-12-22 as `7c4d6f24`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| left-a | Calling hours, missed-call message, call button in templates | M | Done | [#251](https://github.com/BodhinoxConnect/bodhinox_chat/pull/251) `7c4d6f24` |
| left-b | Send existing contacts and later changes to the CRM | M | Done | [#251](https://github.com/BodhinoxConnect/bodhinox_chat/pull/251) `7c4d6f24` |
| left-c | Small missing pieces | M | Done | [#251](https://github.com/BodhinoxConnect/bodhinox_chat/pull/251) `7c4d6f24` |
| left-d | AI takes orders for physical goods | M | Done | [#251](https://github.com/BodhinoxConnect/bodhinox_chat/pull/251) `7c4d6f24` |

## What was built

### left-a: Calling hours, missed-call message, call button in templates
- **Closes:** V2.0 cuts marked "worth building"; backlog top-25 item 24.
- **Built:** `whatsapp_call_settings` gains calling hours per number, taken from the workspace working hours (`src/lib/inbox/working-hours.ts`) or its own week. Outside hours the call is declined at the webhook and a missed call is recorded. A missed call (outside hours or unanswered) may send one free-form message;
- **Switch:** `WHATSAPP_CALL_HOURS_ENABLED`.

### left-b: Send existing contacts and later changes to the CRM
- **Closes:** V2.1 cut: only new contacts reach the CRM.
- **Built:** A "Send existing contacts" button per connection starts a queued job that walks contacts in pages through `src/lib/integrations/crm/push-contact.ts` and `sync-queue.ts`, with a preview count first and a cap per run. Later changes: the existing `contact.updated` event (at most one per contact every 10 seconds) queues a push for linked contacts only.
- **Switch:** `CRM_BACKFILL_ENABLED`.

### left-c: Small missing pieces
- **Closes:** cuts marked "yes, small": keep a customer-deleted message's text with a label (owner chooses per workspace); cash-on-delivery question for on-hold WooCommerce orders; shared-post trigger with a chosen post and a delay;
- **Built:** eight small changes, each behind the switch of the feature it extends. Deleted message: `src/lib/inbox/deleted-message.ts` reads a workspace setting "erase" or "keep with label"; default stays erase. Wording report: count sends and replies per wording from the wording stored on the outbound intent. Form picker: the button step lists the workspace's web forms and inserts the `/f/<key>` link.
- **Switch:** existing switches.

### left-d: AI takes orders for physical goods
- **Closes:** V1.5 cut: the AI makes orders only for download-only carts.
- **Built:** The AI may create the order only when the contact has a saved delivery address (`shop_customer_addresses` or one confirmed in this chat by a WhatsApp address message) and the shop's shipping rate for that address is known. It then shows the full total with shipping and asks for a yes before `src/lib/ai/reply-commerce.ts` creates the order and payment link. In every other case it sends the cart link, as today.
- **Switch:** the existing `AI_ORDER_TAKING_ENABLED` plus a workspace setting "AI may take orders for goods that ship".
