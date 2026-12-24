# Wave 14

**Status:** Finished and merged
**Pull request:** [#224](https://github.com/BodhinoxConnect/bodhinox_chat/pull/224), merged 2026-12-17 as `e90b57a5`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| igp-e | Automatic hiding of spam, links and abusive words | M | Done | [#224](https://github.com/BodhinoxConnect/bodhinox_chat/pull/224) `e90b57a5` |
| igp-f | AI flow generator for Instagram | M | Done | [#224](https://github.com/BodhinoxConnect/bodhinox_chat/pull/224) `e90b57a5` |
| v1.3-k | QR code or link per salesperson or team, and page tracking for the WhatsApp button | S | Done | [#224](https://github.com/BodhinoxConnect/bodhinox_chat/pull/224) `e90b57a5` |
| spam-a | WhatsApp spam protection | M | Done | [#224](https://github.com/BodhinoxConnect/bodhinox_chat/pull/224) `e90b57a5` |
| v1.4-a | Abandoned cart series with an expiring discount code | M | Done | [#224](https://github.com/BodhinoxConnect/bodhinox_chat/pull/224) `e90b57a5` |
| v1.4-p | Logged-in devices: IP and location, login alerts, new-device approval, owner control | M | Done | [#224](https://github.com/BodhinoxConnect/bodhinox_chat/pull/224) `e90b57a5` |

## What was built

### igp-e: Automatic hiding of spam, links and abusive words
- **Closes:** hide comments automatically.
- **Built:** Per account: hide comments with a link, with any of up to 100 blocked words, and (when AI comment replies are on) comments the AI labels spam. A pure matcher. A hidden comment starts no flow, rule or draft and creates an action row with source `auto` and a reason. Hide only, never delete.
- **Switch:** `INSTAGRAM_COMMENT_AUTO_HIDE_ENABLED` (also needs moderation on).

### igp-f: AI flow generator for Instagram
- **Closes:** AI flow generator for Instagram (AUTO-11).
- **Built:** The dialog sends the selected channel. The generator gets per-channel trigger and step lists: Instagram comment (any post only), story reply, story mention, default reply; private reply and comment reply steps; Instagram limits in the prompt. Output is rebuilt field by field, validated, and stored as a draft. The route refuses Instagram unless the switch, Instagram config and the workspace channel are all present.
- **Switch:** `AI_FLOW_GENERATOR_INSTAGRAM_ENABLED`.

### v1.3-k: QR code or link per salesperson or team, and page tracking for the WhatsApp button
- **Closes:** QR code per salesperson or team that assigns the chat.
- **Built:** `chat_links.assign_to` and `assign_mode` (if_unassigned / always). An attributed chat is assigned through the same function routing rules use, before the rules run; no eligible member falls through. Bulk "create a link for each teammate / team", a printable QR sheet, each member's own link in Profile, a per-salesperson report. The WhatsApp button from V1 batch C passes `?p=<path>` so clicks record the page.
- **Switch:** `CHAT_SOURCE_TRACKING_ENABLED`.

### spam-a: WhatsApp spam protection
- **Closes:** mark spam and keep it out of the inbox; block a customer on WhatsApp itself (brought forward from V3). Added by the owner on 16 Dec 2026.
- **Built:** A Spam view in the inbox with "Mark as spam" and "Not spam" on a chat. Spam chats leave the normal inbox views, counts, assignment and alerts; nothing is deleted. Automatic detection, set per workspace: links from unknown numbers, up to 100 blocked words, the same text repeated; an optional AI check, off by default and within the AI usage limits. Show why a chat was moved.
- **Switch:** `WHATSAPP_SPAM_PROTECTION_ENABLED`; the WhatsApp block has its own `WHATSAPP_BLOCK_USERS_ENABLED`.

### v1.4-a: Abandoned cart series with an expiring discount code
- **Closes:** abandoned cart series and expiring code (Bodhinox shop).
- **Built:** Up to 3 reminders, each with its own template and optional single-use coupon that expires after N hours. `abandoned_cart_steps` setting and table `storefront_session_reminders`. Step N+1 is queued only after step N settles; each step has its own intent key; the coupon is created once per session and step and reused on retry. The series stops on order, empty cart, opt-out or agent takeover.
- **Switch:** `CART_REMINDER_SERIES_ENABLED`.

### v1.4-p: Logged-in devices: IP and location, login alerts, new-device approval, owner control
- **Closes:** device list gaps.
- **Built:** Sessions store IP and a device hash (from a signed device cookie). A sign-in from an unknown device emails the user with a "This wasn't me" button that ends sessions and forces a password reset. Workspace setting "Approve new devices" holds the session until confirmed by email (10-minute link). Owners and admins see and sign out members' sessions. New table `account_security_settings`.
- **Switch:** `LOGIN_DEVICE_ALERTS_ENABLED`.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
