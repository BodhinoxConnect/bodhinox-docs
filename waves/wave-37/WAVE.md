# Wave 37

**Status:** Finished and merged
**Pull request:** [#261](https://github.com/BodhinoxConnect/bodhinox_chat/pull/261), merged 2026-12-23 as `2efea55b`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v2.2-a | Android app in the Play Store | M | Moved to System C | see [System C](../../state/system-c.md) |
| v2.2-c | Flow builder canvas on a phone | M | Done | [#261](https://github.com/BodhinoxConnect/bodhinox_chat/pull/261) `2efea55b` |
| v2.2-e | Customer tickets, part 2: list, custom fields, due alerts, reports | M | Done | [#261](https://github.com/BodhinoxConnect/bodhinox_chat/pull/261) `2efea55b` |

## What was built

### v2.2-c: Flow builder canvas on a phone
- **Closes:** V3 "Phone app to create and manage automations" (the canvas part; the app itself is v2.2-a and v2.2-b).
- **Built:** `src/components/flows/flow-editor-shell.tsx` stops forcing the list view on small screens. The canvas gets touch support: pinch zoom, drag with a long press, a bottom sheet for step settings instead of the side panel, and a "+" on each step's exit instead of dragging lines. The list view stays as a choice.
- **Switch:** `FLOW_PHONE_CANVAS_ENABLED` (web only).

### v2.2-e: Customer tickets, part 2: list, custom fields, due alerts, reports
- **Closes:** the rest of the tickets row (priority, due date, custom fields).
- **Built:** A Tickets page with filters and saved views; custom fields reuse `custom_fields` with a new owner type "ticket"; a job alerts the assignee before the due time and marks overdue tickets (alerts through `src/lib/notifications/emit.ts`); report kinds "tickets opened, solved, overdue, time to solve" in `src/lib/analytics/report-kinds.ts`; webhook events `ticket.created`, `ticket.status_changed`;
- **Switch:** `CUSTOMER_TICKETS_ENABLED`.

Full results: [wave-37-results.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/backlog/wave-37-results.md)
