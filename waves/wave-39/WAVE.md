# Wave 39

**Status:** Finished and merged
**Pull request:** [#263](https://github.com/BodhinoxConnect/bodhinox_chat/pull/263), merged 2026-12-23 as `2ac10f8b`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v2.2-g | Google Calendar for Bookings | L | Done | [#263](https://github.com/BodhinoxConnect/bodhinox_chat/pull/263) `2ac10f8b` |

## What was built

### v2.2-g: Google Calendar for Bookings
- **Closes:** V2.2 "Calendar and meeting app connections" (Google half); backlog top-25 item 22.
- **Built:** Each staff member connects their own Google Calendar (OAuth, the pattern of `src/lib/integrations/google-sheets`). Two one-way streams, not a merge: (1) our appointments are written to Google as events, keyed by our appointment id stored on the event, so an update edits the same event; (2) Google's busy times are read (free/busy only, no event titles) and block slots in `src/lib/appointments/availability.ts`.
- **Switch:** `GOOGLE_CALENDAR_ENABLED`.

Full results: [wave-39-results.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/backlog/wave-39-results.md)
