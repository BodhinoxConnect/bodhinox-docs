# Wave 4

**Status:** Finished and merged
**Pull request:** [#210](https://github.com/BodhinoxConnect/bodhinox_chat/pull/210), merged 2026-12-16 as `6b984d15`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.1-e | Warn before Meta's 14-day phone-app disconnect | S | Done | [#210](https://github.com/BodhinoxConnect/bodhinox_chat/pull/210) `6b984d15` |
| v1.1-j | Installable web app | M | Done | [#210](https://github.com/BodhinoxConnect/bodhinox_chat/pull/210) `6b984d15` |
| v1.2-w5 | Website chat: visitor details, consent form, starter questions | M | Done | [#210](https://github.com/BodhinoxConnect/bodhinox_chat/pull/210) `6b984d15` |
| v2.0-d | Call history, missed-call list, calls in the chat and timeline | M | Done | [#210](https://github.com/BodhinoxConnect/bodhinox_chat/pull/210) `6b984d15` |
| v2.1-c | WhatsApp Pay in flows, orders, bookings, refunds and the payments screen | M | Done | [#210](https://github.com/BodhinoxConnect/bodhinox_chat/pull/210) `6b984d15` |

## What was built

### v1.1-e: Warn before Meta's 14-day phone-app disconnect
- **Closes:** warn the owner before Meta's 14-day phone-app disconnect.
- **Built:** `phone_app_last_seen_at` (from v1.1-c) is stamped on every echo and app-state-sync webhook. An hourly sweep queues `whatsapp.phone_app_inactivity` for numbers silent 10+ days; owners and admins are told at day 10, 12 and 13 through the `number_quality` event, plus a direct email at day 12 and 13 (removed when v1.3-a lands).
- **Switch:** none (only acts on coexistence numbers).

### v1.1-j: Installable web app
- **Closes:** installable phone app (the install part).
- **Built:** `src/app/manifest.ts` (name, icons, shortcuts, `start_url /inbox?source=pwa`), Apple meta tags, a static offline page, and a minimal service-worker fetch handler that serves only that page for failed navigations. The worker is registered at sign-in for everyone. Install prompt on Android and desktop Chromium; an "Add to Home Screen" sheet on iPhone. Safe-area insets, back gesture and unread badge in standalone mode.
- **Switch:** `PWA_INSTALL_ENABLED`.

### v1.2-w5: Website chat: visitor details, consent form, starter questions
- **Closes:** ask visitor details or consent before web chat.
- **Built:** Pre-chat form per widget: off / before / after the first message; name, email, phone; up to 5 questions mapped to contact custom fields; a consent box with the owner's text, policy link and version; an optional separate WhatsApp offers opt-in. `POST .../details` writes the contact, custom fields, `became_lead` and consent on the session.
- **Switch:** `WEBCHAT_ENABLED`.

### v2.0-d: Call history, missed-call list, calls in the chat and timeline
- **Closes:** call history and missed-call list.
- **Built:** Page `/inbox/calls` with tabs All / Missed / Incoming / Outgoing, filters and keyset paging; unreturned missed calls first. `GET /api/calls` and a CSV export (needs `contacts.export`, capped at 50,000 rows, audited). Calls appear in the thread as a centred line, merged by time (not stored as messages). A missed-call glyph in the list. Calls in the contact timeline.
- **Switch:** `WHATSAPP_CALLING_ENABLED`.

### v2.1-c: WhatsApp Pay in flows, orders, bookings, refunds and the payments screen
- **Closes:** pay inside the chat (part 3 of 3).
- **Built:** The flow payment step gets "link" or "pay in chat with fallback to link", with the same three exits. Order and booking payment jobs use pay in chat when eligible, with real bill lines; one live payment instrument per order. Refunds stay on the existing Razorpay path (Meta's refund endpoint is not used). Payments screen lists requests with re-check and cancel. New webhook event `whatsapp_pay.paid`.
- **Switch:** `WHATSAPP_PAY_ENABLED`.
