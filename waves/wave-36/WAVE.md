# Wave 36

**Status:** Finished and merged
**Pull request:** [#260](https://github.com/BodhinoxConnect/bodhinox_chat/pull/260), merged 2026-12-22 as `22e3f6e0`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v2.2-d | Customer tickets, part 1: data, chat panel, statuses | L | Done | [#260](https://github.com/BodhinoxConnect/bodhinox_chat/pull/260) `22e3f6e0` |
| v2.2-f | Website pop-ups that collect WhatsApp numbers | M | Done | [#260](https://github.com/BodhinoxConnect/bodhinox_chat/pull/260) `22e3f6e0` |

## What was built

### v2.2-d: Customer tickets, part 1: data, chat panel, statuses
- **Closes:** V2.2 "Support tickets linked to chats".
- **Built:** New tables `tickets` (number per workspace, subject, status open/pending/solved/closed, priority, due date, assignee, team, contact, the chat it came from) and `ticket_events` (history). A ticket is opened from a chat or a message ("Make a ticket"); the chat shows its tickets in the contact panel. Tickets follow the same visibility rule as their chat (`src/lib/inbox/visibility-sql.ts`).
- **Switch:** `CUSTOMER_TICKETS_ENABLED`.

### v2.2-f: Website pop-ups that collect WhatsApp numbers
- **Closes:** V2.2 "Website pop-ups".
- **Built:** Pop-ups are a new display type of the existing chat widget (`src/widget-loader`, `src/lib/webchat/display-rules.ts`): welcome, timed, exit-intent (desktop) and coupon. The visitor does not get a message because they typed a number. The pop-up's button is "Get it on WhatsApp": it opens WhatsApp with a ready text that carries a short code.
- **Switch:** `WEBCHAT_POPUPS_ENABLED`.
