# Wave 38

**Status:** Finished and merged
**Pull request:** [#262](https://github.com/BodhinoxConnect/bodhinox_chat/pull/262), merged 2026-12-23 as `de8c9ed8`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v2.2-b | iPhone app in the App Store | L | Moved to System D | see [System D](../../state/system-d.md) |
| v2.2-h | Bookings made in Calendly and Zoho Bookings | M | Done | [#262](https://github.com/BodhinoxConnect/bodhinox_chat/pull/262) `de8c9ed8` |

## What was built

### v2.2-h: Bookings made in Calendly and Zoho Bookings
- **Closes:** V2.2 "Calendar and meeting app connections" (the other-apps half).
- **Built:** A booking made in another app arrives as a signed webhook and is saved as a read-only appointment with `source` set to the app, the same way store orders are saved read-only. Then the existing appointment messages work for it: confirmation and reminders (`src/lib/appointments/reminders.ts`).
- **Switch:** `EXTERNAL_BOOKINGS_ENABLED`.

Full results: [wave-38-results.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/backlog/wave-38-results.md)
