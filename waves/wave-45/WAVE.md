# Wave 45

**Status:** Finished and merged
**Pull request:** [#264](https://github.com/BodhinoxConnect/bodhinox_chat/pull/264), merged 2026-12-23 as `113f66ae`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v3.0-a | Resolve hands back to the bot, writes a summary, and archive | M | Done | [#264](https://github.com/BodhinoxConnect/bodhinox_chat/pull/264) `113f66ae` |
| v3.0-c | Holidays, hours per team and number, shifts, away reply as a note | M | Done | [#264](https://github.com/BodhinoxConnect/bodhinox_chat/pull/264) `113f66ae` |
| v3.0-g | Message sound and team default alerts | S | Done | [#264](https://github.com/BodhinoxConnect/bodhinox_chat/pull/264) `113f66ae` |
| v3.0-h | "Asked about this product", and a product carousel | S | Done | [#264](https://github.com/BodhinoxConnect/bodhinox_chat/pull/264) `113f66ae` |

## What was built

### v3.0-a: Resolve hands back to the bot, writes a summary, and archive
- **Closes:** V3 "Take over from the bot and hand back", "AI chat summaries" (summary on resolve), "Bulk actions on chats" (archive).
- **Built:** (1) On resolve, `src/lib/inbox/conversation-actions.ts` calls the same release as `resumeFromInbox` (`src/lib/inbox/automation-pause.ts`): the assignee is cleared and the AI reply count restarts, so the next customer message goes to the bot. A workspace setting can turn this off.
- **Switch:** `RESOLVE_HANDBACK_ENABLED`, `RESOLVE_SUMMARY_ENABLED`, `INBOX_ARCHIVE_ENABLED`.

### v3.0-c: Holidays, hours per team and number, shifts, away reply as a note
- **Closes:** V3 "Working hours and away reply"; the shift part of "Automatic assignment and routing rules".
- **Built:** `src/lib/inbox/working-hours.ts` becomes a resolver: hours for a chat = the number's own week if set, else the team's, else the workspace's; minus holidays (a new table of dates, single or yearly). New `agent_shifts` (member, weekday, from, to). Outside hours the away reply can be sent to the customer as today, or written as a private note instead.
- **Switch:** `WORKING_HOURS_V2_ENABLED` (off = today's single schedule).

### v3.0-g: Message sound and team default alerts
- **Closes:** V3 "Browser and sound alerts for new messages".
- **Built:** A short sound on a new message while the app is open, with on/off and volume in `notification_preferences` (`src/lib/notifications/preferences.ts`, `browser-notify.ts`). An admin can save "default alerts for new members"; it applies when a member joins and never overwrites a member's own choices. One sound per burst (at most one every 3 seconds).
- **Switch:** `MESSAGE_SOUND_ENABLED` (web).

### v3.0-h: "Asked about this product", and a product carousel
- **Closes:** V3 "WhatsApp catalogue, cart and orders" and "Send products in chat".
- **Built:** (1) When an inbound WhatsApp message carries a product reference, `src/lib/whatsapp/process-webhook.ts` stores the product id on the message and the bubble shows the product card (name, price, picture from `products`). (2) A swipeable product carousel as an ordinary chat message: build it only if Meta's documents confirm an interactive carousel outside templates (to confirm).
- **Switch:** `PRODUCT_INQUIRY_ENABLED`; `PRODUCT_CAROUSEL_ENABLED`.

## Left after release

### What the owner must do or decide

1. **Handback applies to every workspace at once** when switched on. The workspace setting starts on, it covers bulk resolves, and it switches AI replies back on where a flow or the AI had handed the chat to a person. Confirm this is wanted, and tell customers whose AI answers chats.
2. **Confirm two choices the plan does not specify:** AI summaries are off in each workspace until an admin turns them on, and bulk resolves never write summaries.
3. **Message sound:** check that the push (VAPID) keys are set on Railway web and worker (not checked in this build), and listen to the chime in a desktop browser and on a phone, also after locking the phone.
4. **Carousel:** send one real carousel from a test number to a current WhatsApp client before customers get it.
5. **Working hours:** when it is on for good, have a `holidays` entry added to `src/lib/settings/settings-index.ts` so the settings search finds the new cards.

### Known limits

- No screen of this wave was checked in a real browser; the sound was tested only with a fake audio device; the product card and carousel were not tried against live WhatsApp.
- **v3.0-a:** if saving a summary note fails after the AI answered, a retry (at most two) asks the AI again; the workspace is not charged twice, but the platform's AI key is. Resolving, reopening and resolving again queues a new summary each time, limited by the 120 per minute route limit and the workspace AI budget. `summary_queued` can be true with no note later (too few messages, or no AI quota left). Resolves by a flow, auto-resolve, the data gateway or the phone apps only close the chat. A chat archived first and marked as spam later shows in Spam, and returns to Archived when taken out. The cross-tenant route test covers only unarchive; archiving another workspace's chat is tested at library level.
- **v3.0-c:** shifts are stored but routing does not use them yet. The website chat follows workspace hours and holidays only. A private away note may show in an open chat only after a reload. Inbox cards still resend the time zone, week and away text as they were when loaded, as before this wave.
- **v3.0-g:** new-member defaults apply at the member's first dashboard load, so alerts raised between joining and that load use the built-in defaults, email included. A second tab on another page still chimes for a chat open in the first. Other browsers and devices pick up a changed sound choice at their next page load. A tab nobody has clicked in stays silent.
- **v3.0-h:** product questions that arrived before the worker switch was on show no card. The carousel is not available in flows or AI replies, and Meta's `catalog_id` is not stored.

Full results: [wave-45-results.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/backlog/wave-45-results.md)
