# Wave 34

**Status:** Finished and merged
**Pull request:** [#253](https://github.com/BodhinoxConnect/bodhinox_chat/pull/253), merged 2026-12-22 as `dbef36b6`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| ie-a | Quiet hours and a per-person limit for automated marketing | M | Done | [#253](https://github.com/BodhinoxConnect/bodhinox_chat/pull/253) `dbef36b6` |
| ie-c | Chat with any new number, and assignment by workload | S | Done | [#253](https://github.com/BodhinoxConnect/bodhinox_chat/pull/253) `dbef36b6` |
| ie-d | Ad leads answered at once, and ad chats gathered | M | Done | [#253](https://github.com/BodhinoxConnect/bodhinox_chat/pull/253) `dbef36b6` |
| ie-h | Fixed question-and-answer pairs | M | Done | [#253](https://github.com/BodhinoxConnect/bodhinox_chat/pull/253) `dbef36b6` |

## What was built

### ie-a: Quiet hours and a per-person limit for automated marketing
- **Closes:** backlog top-25 items 14 and 15.
- **Built:** Two workspace settings in a new table `send_guard_settings`: quiet hours for automated messages (default 21:00 to 09:00 in the contact's time zone when known, else the workspace's), and a limit of marketing messages per person per 7 days. One function `checkSendGuard(contact, category, now)` is called where campaigns, sequences, flows and store-event rules build an outbound intent.
- **Switch:** `SEND_GUARD_ENABLED`.

### ie-c: Chat with any new number, and assignment by workload
- **Closes:** backlog top-25 items 18 and 19.
- **Built:** (1) "New message" accepts a typed number that is not a saved contact: it creates the contact and offers approved templates only (no open window exists). Reuses `src/lib/inbox/open-by-phone.ts`. (2) Routing gains the method "fewest open chats" beside round robin in `src/lib/inbox/routing.ts`, using the open-chat count already kept for `max_open_conversations`.
- **Switch:** `INBOX_NEW_NUMBER_ENABLED`, `ROUTING_WORKLOAD_ENABLED`.

### ie-d: Ad leads answered at once, and ad chats gathered
- **Closes:** backlog top-25 items 5 and 7 (item 6, the list of leads per ad, already has its data in `meta_leads`; add the list view here).
- **Built:** (1) A new automation trigger "Facebook or Instagram lead form filled": when a row lands in `meta_leads`, send one approved template to the lead's number if the form carried WhatsApp consent wording the owner confirmed. (2) Inbox view "From ads": chats with an `ad_referrals` row, with a countdown of Meta's free 72-hour window (to confirm the window length). (3) Leads per ad: a table under Ads, export as CSV.
- **Switch:** `AD_LEAD_FOLLOWUP_ENABLED`.

### ie-h: Fixed question-and-answer pairs
- **Closes:** backlog top-25 item 3.
- **Built:** A new knowledge type "Exact answers" in AI Knowledge: a question, up to five other wordings, and the answer. Before the AI writes a reply, `src/lib/ai/intent-match.ts` compares the message with these pairs; above a strict score the stored answer is sent word for word and logged as `exact_answer`. Below it the normal AI answer runs, with the pairs given to it as context.
- **Switch:** `AI_EXACT_ANSWERS_ENABLED`.
