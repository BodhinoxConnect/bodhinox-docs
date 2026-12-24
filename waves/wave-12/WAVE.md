# Wave 12

**Status:** Finished and merged
**Pull request:** [#222](https://github.com/BodhinoxConnect/bodhinox_chat/pull/222), merged 2026-12-17 as `fc3592ea`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| igp-b | Owner-set hourly limits and per-post public reply cap | M | Done | [#222](https://github.com/BodhinoxConnect/bodhinox_chat/pull/222) `fc3592ea` |
| v1.3-g | AI rewrite and polish of the typed message | S | Done | [#222](https://github.com/BodhinoxConnect/bodhinox_chat/pull/222) `fc3592ea` |
| v1.3-i | Tasks on leads, part 2 | M | Done | [#222](https://github.com/BodhinoxConnect/bodhinox_chat/pull/222) `fc3592ea` |
| v1.3-l | Plain reason, advice and next step when a message fails in chat | S | Done | [#222](https://github.com/BodhinoxConnect/bodhinox_chat/pull/222) `fc3592ea` |
| v1.3-p | Campaigns: automatic tag on failed contacts, combined report | S | Done | [#222](https://github.com/BodhinoxConnect/bodhinox_chat/pull/222) `fc3592ea` |

## What was built

### igp-b: Owner-set hourly limits and per-post public reply cap
- **Closes:** owner-set hourly sending limit; cap on number of public replies.
- **Built:** Per account: comment DMs per hour (1 to 700), public replies per hour, public replies per post, and "reply publicly to 1 in N comments". Over the DM limit, DMs wait as the 700 guard does today. Over a public limit the public reply is skipped (outcome `capped`, logged as info) and the DM still goes. `public_reply_at` is recorded to count per hour. Fields on the settings card with "sent in the last hour".
- **Switch:** `INSTAGRAM_OWNER_LIMITS_ENABLED`.

### v1.3-g: AI rewrite and polish of the typed message
- **Closes:** AI rewrites and polishes your message.
- **Built:** A Polish menu in the composer: fix grammar, shorter, simpler, friendlier, more formal, brand tone, custom prompts. `rewriteDraft` is built like translate: one AI task, feature `rewrite`, output guards (no added links or facts). The result replaces the draft with Undo; nothing is sent. Workspace switch, brand tone, up to 10 custom prompts (`ai_rewrite_prompts`).
- **Switch:** `AI_REWRITE_ENABLED` plus the workspace switch.

### v1.3-i: Tasks on leads, part 2
- **Closes:** tasks from a lead, deal or chat message; deal closing-date reminders.
- **Built:** Task lists on the deal card and form with an open-task badge (one grouped query); a Tasks section in the contact sidebar; a "Create task" message action (the message text is not copied into the title); open tasks in the chat header. Daily job `deals.closing_reminders` creates one system task per deal and close date and notifies the owner.
- **Switch:** `TASKS_ON_LEADS_ENABLED`.

### v1.3-l: Plain reason, advice and next step when a message fails in chat
- **Closes:** plain reason when a message fails in chat.
- **Built:** Uses the catalogue from v1.1-g, adding any missing codes and Bodhinox's own refusals (plan limit, suspended, bot paused, Instagram window). The failed bubble shows the reason, one line of advice and one action (Send a template, Retry only for definitely-rejected sends, open Meta billing). Meta's raw code stays under Details. Same text in the Failed view and campaign recipient failures.
- **Switch:** none (wording only).

### v1.3-p: Campaigns: automatic tag on failed contacts, combined report
- **Closes:** campaign failure reasons and grouped results.
- **Built:** `broadcasts.failed_tag_id` and join table `broadcast_failed_tags`. A recipient that finally fails gets the tag in the same transaction; a later delivery removes it only if this campaign added it. Optional "only numbers not on WhatsApp". Combined report for up to 20 campaigns or a template family: totals, rates, grouped failure reasons, unique contacts, CSV.
- **Switch:** `CAMPAIGN_FAILURE_TAG_ENABLED`.
