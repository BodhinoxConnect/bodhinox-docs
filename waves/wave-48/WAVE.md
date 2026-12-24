# Wave 48

**Status:** Finished and merged
**Pull request:** [#267](https://github.com/BodhinoxConnect/bodhinox_chat/pull/267), merged 2026-12-23 as `92087e26`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v3.1-b | Lists from a file, frozen segments, retargeting by button or form answer | M | Done | [#267](https://github.com/BodhinoxConnect/bodhinox_chat/pull/267) `92087e26` |
| v3.1-c | Campaign labels, archive, and the orders behind the number | S | Done | [#267](https://github.com/BodhinoxConnect/bodhinox_chat/pull/267) `92087e26` |
| v3.1-e | AI help for templates | S | Done | [#267](https://github.com/BodhinoxConnect/bodhinox_chat/pull/267) `92087e26` |

## What was built

### v3.1-b: Lists from a file, frozen segments, retargeting by button or form answer
- **Closes:** V3 "Segments and lists", "Retargeting".
- **Built:** (1) Contact import can put every imported row into a new or existing list (`src/lib/contacts/import.ts`, `src/lib/audience/lists.ts`). (2) "Freeze" a segment: copy its members now into a list named with the date (`segments.ts`, `membership.ts`), as a queued job for large segments.
- **Switch:** `AUDIENCE_TOOLS_ENABLED`.

### v3.1-c: Campaign labels, archive, and the orders behind the number
- **Closes:** V3 "Campaign list and organising", "Campaign spend and return (ROI)".
- **Built:** Labels on campaigns (a small table, reuse the label picker UI), an Archive action and view on `src/app/(dashboard)/broadcasts/page.tsx`, and on the campaign page the order count becomes a link to the list of attributed orders (`src/lib/broadcasts/attribution.ts`).
- **Switch:** `CAMPAIGN_ORGANISE_ENABLED`.

### v3.1-e: AI help for templates
- **Closes:** V3 "AI writes templates and campaigns".
- **Built:** In the template editor: "Rewrite", "Shorter", "Longer" on text you typed, a category suggestion with a one-line reason, and a structure check (variable at the very start or end, too many variables, missing sample values) before you submit. Built on `src/lib/whatsapp/template-ai.ts` and the rewrite rules in `src/lib/ai/assist/rewrite-rules.ts`. The owner still presses Submit and can change the category.
- **Switch:** `TEMPLATE_AI_TOOLS_ENABLED`.

## Left after release

### What the owner must do or decide

1. **Audience tools:** set the switch only when web and worker both show SUCCESS on this release, worker first. Then follow the check in `docs/deployment/railway.md`, "Audience tools".
2. **Tidy campaign list:** look at the label chips, the label filter at phone width and the orders window in a browser before the switch. Nobody has checked them visually yet.
3. **AI help for templates:** try it once with a real AI key after turning it on; it was tested only with the AI provider faked. Two numbers differ from the master plan: the output limit is 8,192 tokens (plan: 1,500) and the variable check warns below 1.5 words per variable (plan: 3).

### Known limits

- **v3.1-b:** a list that is still being copied, or whose copy failed, cannot be used yet. The list pickers leave it out and its members cannot be changed. A campaign, preview, freeze or new segment that names it is refused; a saved segment with "not in" that list matches nobody, and a flow gets no answer for the segment. A scheduled send that starts before the copy is done is refused too, not delayed.
- **v3.1-b:** a segment that grows between the size check and the copy can copy slightly more than 5,000 people in the request. An import into a new list that adds nobody leaves the empty list, with a warning. If the background queue is over 30 minutes behind, a waiting list shows as failed until its job fills it. A copy running longer than the 90-second job lease was not tested, and the screens were not checked in a browser.
- **v3.1-c:** a send left open by a crashed worker blocks archiving until an admin settles it in Settings > Needs review. An API campaign archived between batches comes back to the list with its next batch; the screen does not say so. If a campaign is cancelled and archived just before the worker records a send already started, a later unknown outcome leaves it archived, but it still shows in Needs review. The orders window shows the newest 1,000 orders. Audience pickers, the combined report, the wizard and the public API still list archived campaigns.
- **v3.1-e:** a rewrite that drops or changes a web address or an @name is refused, and that try is still charged. Suggest category sends the header, body, footer and button texts to the AI provider as written. How the editor applies a rewrite, Undo, the locks during a rewrite and the "Use this" button have no automated test. The words-per-variable limit is our own estimate, because Meta publishes none; it only warns.
- **Languages:** the new texts exist in English, Spanish, Korean, Portuguese and Hindi. The other 12 languages show them in English.

Full results: [wave-48-results.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/backlog/wave-48-results.md)
