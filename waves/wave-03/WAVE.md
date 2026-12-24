# Wave 3

**Status:** Finished and merged
**Pull request:** [#208](https://github.com/BodhinoxConnect/bodhinox_chat/pull/208), merged 2026-12-15 as `c72533d9`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.2-w3 | Website chat in the team inbox: read, reply, files | L | Done | [#208](https://github.com/BodhinoxConnect/bodhinox_chat/pull/208) `c72533d9` |
| v1.2-w4 | Website chat: the embeddable widget | L | Done | [#208](https://github.com/BodhinoxConnect/bodhinox_chat/pull/208) `c72533d9` |
| v2.0-b | Answer calls in the inbox | L | Done | [#208](https://github.com/BodhinoxConnect/bodhinox_chat/pull/208) `c72533d9` |
| v2.0-f | Call reports | M | Done | [#208](https://github.com/BodhinoxConnect/bodhinox_chat/pull/208) `c72533d9` |
| v2.1-b | WhatsApp Pay: status webhook, verified settlement, order status, reconcile | L | Done | [#208](https://github.com/BodhinoxConnect/bodhinox_chat/pull/208) `c72533d9` |

## What was built

### v1.2-w3: Website chat in the team inbox: read, reply, files
- **Closes:** website chat widget (agent side).
- **Built:** Channel badge, glyph, filter and saved filters for `webchat`; member channel access can include or exclude it. Sidebar "Website visit" facts. The single send route gets a third branch, `src/lib/webchat/composer-send.ts`: status `sent`, then `delivered` when the visitor's poll returns it and `read` on `POST read`.
- **Switch:** `WEBCHAT_ENABLED`.

### v1.2-w4: Website chat: the embeddable widget
- **Closes:** website chat widget (what the business pastes on its site).
- **Built:** Loader `public/widget/v1.js` (under 6 KB gzipped, no dependencies, built from `src/widget-loader`): reads the widget key, fetches config, adds a launcher and a sandboxed iframe to `/widget/frame/<key>`, talks by `postMessage` with strict origin checks, exposes `BodhinoxChat.open/close/toggle`.
- **Switch:** `WEBCHAT_ENABLED` (loader renders nothing when off).

### v2.0-b: Answer calls in the inbox
- **Closes:** receiving calls and call alerts; hold, mute, call waiting, weak network warning.
- **Built:** The agent's browser is the audio endpoint; the server only relays SDP. Routes: claim (atomic, one winner), answer, reject, hang up, active. Unclear Meta results are not retried; the webhook or the sweep settles them.
- **Switch:** `WHATSAPP_CALLING_ENABLED`.

### v2.0-f: Call reports
- **Closes:** call reports.
- **Built:** A Calls tab in Analytics: incoming, outgoing, answered, missed, answer rate, talk time, ring time, missed calls returned within an hour, by hour and weekday, per agent and per number. A new downloadable report kind `call_summary` (CSV and PDF, schedulable). A daily rollup table `analytics_daily_calls` if the load test shows it is needed.
- **Switch:** `WHATSAPP_CALLING_ENABLED`.

### v2.1-b: WhatsApp Pay: status webhook, verified settlement, order status, reconcile
- **Closes:** pay inside the chat (part 2 of 3).
- **Built:** Payment status entries in the webhook only queue `payments.whatsapp_pay_event`. Settlement needs two proofs: Meta's payment lookup and a Razorpay payment fetch with the tenant's own keys, with matching reference, currency and amount; otherwise a payment exception is opened. `settle.ts` is generalised so a verified payment has a source (link or WhatsApp Pay).
- **Switch:** `WHATSAPP_PAY_ENABLED` (already-sent requests still settle when it is turned off).
