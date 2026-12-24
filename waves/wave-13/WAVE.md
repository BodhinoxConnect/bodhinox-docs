# Wave 13

**Status:** Finished and merged
**Pull request:** [#223](https://github.com/BodhinoxConnect/bodhinox_chat/pull/223), merged 2026-12-17 as `94c44293`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| igp-c | Backup public reply when Instagram refuses the DM | S | Done | [#223](https://github.com/BodhinoxConnect/bodhinox_chat/pull/223) `94c44293` |
| v1.3-j | Tracked chat links and QR codes | M | Done | [#223](https://github.com/BodhinoxConnect/bodhinox_chat/pull/223) `94c44293` |
| v1.3-q | Control read receipts (blue ticks) | S | Done | [#223](https://github.com/BodhinoxConnect/bodhinox_chat/pull/223) `94c44293` |
| v1.4-h | Shop spending shown on the contact | S | Done | [#223](https://github.com/BodhinoxConnect/bodhinox_chat/pull/223) `94c44293` |

## What was built

### igp-c: Backup public reply when Instagram refuses the DM
- **Closes:** backup public reply when Instagram refuses the DM.
- **Built:** On a comment trigger the owner picks "Always" or "Only if Instagram refuses the DM" and writes up to 3 backup replies. A new in-memory outcome `refused` marks a Meta refusal (not our own blocks, not throttles). On `refused` the step posts one backup reply through the same once-per-comment intent, respecting igp-b's caps.
- **Switch:** `INSTAGRAM_BACKUP_PUBLIC_REPLY_ENABLED`.

### v1.3-j: Tracked chat links and QR codes
- **Closes:** track which QR code, link or page brought the customer.
- **Built:** Extends V1 batch C's link maker. Tables `chat_links`, `chat_link_clicks` (host, path without query, device; 90 days), `chat_link_attributions`. Public `/c/<code>` records the click and redirects to `wa.me` with the prefill plus `(ref CODE)`. An inbound stage matches the ref against this workspace's codes and writes one attribution per message.
- **Switch:** `CHAT_SOURCE_TRACKING_ENABLED`.

### v1.3-q: Control read receipts (blue ticks)
- **Closes:** control read receipts sent to customers.
- **Built:** `workspace_inbox_settings.send_read_receipts` (default off). When on, opening a WhatsApp chat with unread messages (or bulk mark-as-read) queues `whatsapp.mark_read` for the latest inbound message; the worker calls Meta's mark-as-read. Skipped for viewers, Instagram, history rows, bad numbers and suspended workspaces. A 4xx is dropped; a 5xx is retried a few times.
- **Switch:** `READ_RECEIPTS_ENABLED`.

### v1.4-h: Shop spending shown on the contact
- **Closes:** total spend, buying frequency, favourite categories.
- **Built:** Extend `contactCommerceSummary` with one bounded aggregate: paid orders, net spend per currency, average order, first and last order, average days between orders, top 3 categories. Agent and above only.
- **Switch:** `CONTACT_SHOP_STATS_ENABLED`.
