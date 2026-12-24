# Wave 46

**Status:** Finished and merged
**Pull request:** [#265](https://github.com/BodhinoxConnect/bodhinox_chat/pull/265), merged 2026-12-23 as `6593839c`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v3.0-b | More chat list filters | M | Done | [#265](https://github.com/BodhinoxConnect/bodhinox_chat/pull/265) `6593839c` |
| v3.0-d | Routing on contact fields, agent status, contact owner | M | Done | [#265](https://github.com/BodhinoxConnect/bodhinox_chat/pull/265) `6593839c` |
| v3.0-e | Business-hours reply times, Excel files and chart pictures | M | Done | [#265](https://github.com/BodhinoxConnect/bodhinox_chat/pull/265) `6593839c` |

## What was built

### v3.0-b: More chat list filters
- **Closes:** V3 "Filter the chat list".
- **Built:** New filters in `src/lib/inbox/inbox-filters.ts` and `conversation-list.ts`: last message date range, came from a campaign (through `broadcast_recipients`), a contact custom field, who replied last (customer or team), and a Blocked view. Inside a chat, a "notes only" toggle. Every filter is added to the one query builder that already applies visibility, so no filter can show a hidden chat.
- **Switch:** `INBOX_FILTERS_V2_ENABLED`.

### v3.0-d: Routing on contact fields, agent status, contact owner
- **Closes:** V3 "Automatic assignment and routing rules" (contact fields), "Agent available or away status", "Lead stages and contact owner" (owner).
- **Built:** (1) Routing rules (`src/lib/inbox/routing-contract.ts`) gain conditions on contact fields and custom fields, and skip members who are outside their shift (`isOpen` from v3.0-c). (2) Presence gains Busy (`src/lib/presence-manual.ts`): Busy members get no automatic chats; an admin can set a member's status; members go offline automatically at the end of their shift.
- **Switch:** `ROUTING_V2_ENABLED`, `AGENT_STATUS_V2_ENABLED`, `CONTACT_OWNER_AUTO_ENABLED`.

### v3.0-e: Business-hours reply times, Excel files and chart pictures
- **Closes:** V3 "Reply and resolution time reports", "Download and scheduled reports".
- **Built:** (1) `src/lib/analytics/first-reply.ts` gets a second measure that counts only open minutes, using `isOpen` from v3.0-c; reports show both, and the owner picks the default. Old days are not recomputed; the new measure starts from the switch-on date and says so. (2) One Excel writer module, `src/lib/reports/xlsx.ts`, used by downloads and scheduled reports (`src/lib/analytics/report-download.ts`);
- **Switch:** `REPORT_BUSINESS_HOURS_ENABLED`, `REPORT_XLSX_ENABLED`.

## Left after release

### What the owner must do or decide

1. **Switches:** set them when wanted, worker first where the table says so, and wait until the worker is live before setting web.
2. **Automatic owner:** an admin also turns on "Make the assignee the contact's owner" in Settings > Inbox > Automatic assignment.
3. **Business hours:** an admin presses Start measuring in Analytics > Conversations. Measuring starts that day; earlier days show a dash.
4. **Excel and pictures:** after the pull request's build passes, open one Excel report and press Download picture on a chart card. Neither was checked in a browser.
5. **Confirm:** a scheduled Excel report is emailed as the usual sign-in link, not as an attachment as the master plan's test line says. This was a deliberate design choice.

### Known limits

- No screen of this wave was checked in a real browser.
- **v3.0-b:** returning to the newest message when notes only ends, and scrolling to a message after a jump, are untested in a browser, and there is no Playwright spec. If notes only is turned on while a jump to an old message is still loading, the jump can say the message was not found. Not covered: search inside notes, "replied to a campaign", relative dates in saved views, several custom field conditions at once, a count beside Blocked. The campaign picker lists the 100 newest campaigns.
- **v3.0-d:** a call that rings for everyone still rings in a tab an off-shift member left open. Chats assigned by a flow, an automation or the AI hand-off set no owner. A flow or automation step that names one member assigns to them outside their shift too. If every member is off shift, the round robin of flows and automations assigns nobody. With `ROUTING_V2_ENABLED` turned off again, a rule with contact conditions matches no chat; it can still be edited or turned off, but its contact conditions are locked.
- **v3.0-e:** a reply that reaches Bodhinox more than 48 hours after it was sent gets no business-hours time. If two waits in one chat start at the same instant, only the one with the later answer gets one. Revenue in the service and ads reports stays text in Excel, because the cell includes the currency. Stored times are deleted after 400 days. A release older than this one treats an Excel report as CSV and cannot find its file.

Full results: [wave-46-results.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/backlog/wave-46-results.md)
