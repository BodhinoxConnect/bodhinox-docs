# Wave 5

**Status:** Finished and merged
**Pull request:** [#212](https://github.com/BodhinoxConnect/bodhinox_chat/pull/212), merged 2026-12-16 as `351178e5`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.1-k | Push alerts that show the name and message | M | Done | [#212](https://github.com/BodhinoxConnect/bodhinox_chat/pull/212) `351178e5` |
| v1.2-w6 | Website chat: styling, branding, widget languages | M | Done | [#212](https://github.com/BodhinoxConnect/bodhinox_chat/pull/212) `351178e5` |
| v1.2-w8 | Website chat report | M | Done | [#212](https://github.com/BodhinoxConnect/bodhinox_chat/pull/212) `351178e5` |
| v2.0-c | Call permissions and calling the customer | L | Done | [#212](https://github.com/BodhinoxConnect/bodhinox_chat/pull/212) `351178e5` |
| v2.0-e | Call recording | L | Done | [#212](https://github.com/BodhinoxConnect/bodhinox_chat/pull/212) `351178e5` |

## What was built

### v1.1-k: Push alerts that show the name and message
- **Closes:** push alerts that show the name and message and open the chat.
- **Built:** RFC 8291 payload encryption in `web-push.ts`. Payload `{title, body, link, tag, count}` built at send time: contact name (masked where needed), first 120 characters or a media label, link to the chat, one push per conversation (max 5 per member per run, the rest summarised). Member setting "Show name and message in alerts" (default off) and a workspace setting to forbid it.
- **Switch:** `PUSH_PREVIEW_ENABLED`.

### v1.2-w6: Website chat: styling, branding, widget languages
- **Closes:** style the web chat widget in your brand.
- **Built:** `web_widgets.appearance` with a strict parser: brand colour with a contrast check, launcher icon (3 built-in or a media-library image), header text, avatar, greeting and away messages, bubble shape, system font, dark-mode follow. Built-in strings per language with owner overrides; fixed language or follow the browser.
- **Switch:** `WEBCHAT_ENABLED`.

### v1.2-w8: Website chat report
- **Closes:** website chat widget (report).
- **Built:** `GET /api/analytics/webchat`: sessions, chats started, leads, lead rate, first-response time, by day, country, device, browser, traffic source and top pages; CSV export; a small dashboard tile. Country comes from the shared `src/lib/geo/country.ts` (an edge header named by `GEO_COUNTRY_HEADER`, or a database file at `GEOIP_DB_PATH`); with neither, country is "Unknown".
- **Switch:** `WEBCHAT_ENABLED`.

### v2.0-c: Call permissions and calling the customer
- **Closes:** ask the customer for permission to call; making calls; call-back.
- **Built:** Table `whatsapp_call_permissions`. A permission request is sent inside the 24-hour window through the normal send path (or by an approved template outside it), guarded by our own limits (1 per 24 hours, 2 per 7 days). Replies update the permission and add a system line in the thread. Optional automatic request after a missed call.
- **Switch:** `WHATSAPP_CALLING_ENABLED` plus `WHATSAPP_CALLING_OUTBOUND_ENABLED`.

### v2.0-e: Call recording
- **Closes:** call recording.
- **Built:** The answering agent's browser mixes both sides and records (Opus, about 32 kbps, 5-second chunks) to a private `call-recordings` bucket kept out of the generic media routes. Table `whatsapp_call_recordings`. Workspace settings: mode off / all / ask (default off), retention 7 to 365 days (default 90). Recording can be turned on only by an admin who confirms customers are told; optional automatic notice message;
- **Switch:** `WHATSAPP_CALL_RECORDING_ENABLED`.
