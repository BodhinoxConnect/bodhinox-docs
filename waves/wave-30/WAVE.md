# Wave 30

**Status:** Finished and merged
**Pull request:** [#249](https://github.com/BodhinoxConnect/bodhinox_chat/pull/249), merged 2026-12-22 as `ea6bced7`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| fix-f | Inbox template sends and campaign test sends use Meta's marketing route | M | Done | [#249](https://github.com/BodhinoxConnect/bodhinox_chat/pull/249) `ea6bced7` |
| fix-g | Shopify refunds reach the app | M | Done | [#249](https://github.com/BodhinoxConnect/bodhinox_chat/pull/249) `ea6bced7` |
| fix-h | Link page free on every plan | S | Done | [#249](https://github.com/BodhinoxConnect/bodhinox_chat/pull/249) `ea6bced7` |

## What was built

### fix-f: Inbox template sends and campaign test sends use Meta's marketing route
- **Closes:** section C and V1.4 cut: these two sends still use the old route. Recorded deadlines: 13 April 2027 for new accounts and 13 October 2027 for all (to confirm in Meta's documents).
- **Built:** `src/lib/whatsapp/send-message.ts` (about line 536) and `src/lib/broadcasts/test-send.ts` (about line 140) call the route chooser in `src/lib/whatsapp/marketing-route.ts` that campaigns already use: marketing-category templates go by the marketing route when `WHATSAPP_MARKETING_API_ENABLED` is on and the account is eligible; everything else is unchanged.
- **Switch:** the existing `WHATSAPP_MARKETING_API_ENABLED`.

### fix-g: Shopify refunds reach the app
- **Closes:** section C: refunds without a cancellation, and partial refunds, never arrive (only created, paid, fulfilled and cancelled are subscribed in `src/lib/integrations/shopify/admin-api.ts`, lines 16-19).
- **Built:** Subscribe `refunds/create`. `src/lib/integrations/external-orders.ts` records the refund on the read-only store order: refunded amount, and status "partly refunded" or "refunded". Reports and best-customer figures subtract refunded amounts. An existing store re-subscribes through a one-time job per store, queued, idempotent by store id.
- **Switch:** the existing `EXTERNAL_ORDERS_ENABLED`.

### fix-h: Link page free on every plan
- **Closes:** the owner's decision of 18 December, not met: the page still needs the shop plan and a published shop.
- **Built:** The link page gets its own "published" flag in `shop_link_page` and its own entitlement (`link_page`, on for every plan in a new plan version). The public route under `src/app/s/[handle]/links` renders with no shop: product blocks and the shop button are hidden when no shop is published. The handle is claimed from the link page settings when there is no shop.
- **Switch:** the existing `LINK_PAGE_V2_ENABLED`.
