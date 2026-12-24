# Wave 18 results (2026-12-17)

PR: https://github.com/BodhinoxConnect/bodhinox_chat/pull/228, branch feat/wave-18. Not merged yet when this was written.

PR #227 (wave 17) must be merged first; it already is, and this branch contains it. Five batches of wave 18 on one branch; every switch is off by default. **Merging deploys to production, and 11 additive migrations (`20270224100000` to `20270224500100`) must be applied before web and worker.**

## Public status page with incident emails (v1.4-n)
- **Why:** customers had no place to see whether a problem is on our side.
- **What changes:** a public `/status` page shows seven parts of the service, open and past incidents and 90 days of posted history. Visitors subscribe by email (confirmed by a link) and unsubscribe in one click. Super admins draft, publish, update and resolve incidents in Platform > Status page, and the worst open incident shows above the app.
- **Switch:** `STATUS_PAGE_ENABLED` (web and worker, exactly `true`); optional `STATUS_PAGE_URL` points to an outside page instead. Off: `/status` answers 404 and the footer has no link.
- **Migrations:** two additive, `20270224100000_status_page_tables` and `20270224100010_status_page_functions`. Both were edited before any deployment, so a local test database that applied the older versions must be rebuilt.
- **Owner actions:**
  - Before turning it on: point an outside uptime monitor at `GET /api/health`; check that the mail provider's DKIM signature covers the `List-Unsubscribe` and `List-Unsubscribe-Post` headers; add the status-email line from `docs/deployment/railway.md` to the privacy page.
  - Set `STATUS_PAGE_ENABLED=true` on Bodhinox-Worker first, then on Bodhinox-Web.
- **Limits:**
  - The page runs on the same web service and database as the app; if both are down, it is down too.
  - A temporary (4xx) refusal of one address stops the run without counting a try, and that row moves to the end of the queue so it cannot block the others.
  - An email the server rejects after receiving its whole text counts as unclear and is not retried. If the mail server is down through all 8 job tries, the remaining emails wait until staff email another update.
  - `robots.txt` is unchanged on purpose; the confirm and unsubscribe pages carry `noindex` and `no-referrer`.
  - Not changed here: digest, instant and device-login emails can still repeat if the connection drops after the message was sent (`isUndelivered` in `src/lib/notifications/digest.ts`).

## No Bodhinox name on shop and order pages (v1.4-g)
- **Why:** sellers want buyers to see their brand, not ours.
- **What changes:** an admin whose plan includes it can turn on "Hide the Bodhinox name from buyers" in Commerce > Online store. Shop pages, order links and the unsubscribe page then show the shop's own tab title and icon, and campaign emails without a sender name go out under the shop's name.
- **Switch:** `SHOP_WHITE_LABEL_ENABLED` (web and worker, exactly `true`) plus the new plan feature `shop_unbranded` (off on every plan). Off: nothing changes. While it is on, expired, revoked, unknown or malformed order links show a plain title and bag icon for every workspace.
- **Migration:** one additive, `20270224200000_shop_white_label`.
- **Owner actions:**
  - Decide which plans include `shop_unbranded` and set it in Platform > Plans, or give one workspace an override.
  - Set `SHOP_WHITE_LABEL_ENABLED=true` on Bodhinox-Web and Bodhinox-Worker and restart both.
  - Check whether the domain in `AUTH_EMAIL_FROM` shows the Bodhinox name; buyers still see it there.
- **Limits:**
  - Web addresses and the sending email address are still Bodhinox's.
  - If the branding lookup fails, or one client address opens more than 240 order pages a minute (counted per web process), the page shows the Bodhinox title and icon for that load.
  - Shop pages follow a change within 90 seconds; browsers may keep an old icon longer.
  - The settings browser test can need its one retry if it is the first to open `/dashboard` on a cold dev server.

## Bots answer voice notes (v1.5-b)
- **Why:** a customer who spoke instead of typing got no automatic answer.
- **What changes:** customer voice notes on WhatsApp and Instagram are written out, and the text then counts as if it was typed: keyword flows, then keyword automations, then the AI, with at most one answer. The AI answers only for an agent whose "Answer voice notes" is on. Notes without clear words are left for a person, and the chat is still routed. A spoken health or safety question goes to staff like a typed one.
- **Switch:** `AI_VOICE_REPLIES_ENABLED` (web and worker). It also needs `VOICE_TRANSCRIPTS_ENABLED`, the workspace's "Voice notes as text" and, for AI answers, "Answer voice notes" per agent. Off: nothing changes.
- **Migrations:** two additive, `20270224300000_voice_replies` and `20270224300010_voice_replies_transcripts`.
- **Owner actions:**
  - Turn on and test Voice notes as text (v1.5-a) first.
  - Set `AI_VOICE_REPLIES_ENABLED=true` on Bodhinox-Web and Bodhinox-Worker and restart both.
  - Turn on "Answer voice notes" for one agent of an internal workspace, then send from your own phone a note with a keyword, an ordinary question and a silent note.
- **Limits:**
  - If the customer types something after the note and that is answered before the transcript is ready, the note gets no turn of its own and no keyword rule runs on it (shown as `voice_superseded` in the AI activity log).
  - The sensitive-question check also runs when the AI answer is queued, after routing and the away message, as for typed messages; the queued answer then stands down.
  - Chat assessment and automatic labels do not read transcripts.
  - If the AI answered an earlier message and then stands down on the note in its own delayed job, the chat can stay marked as bot-owned (rare).
  - Not tested: an Instagram voice note end to end on the database, a spoken "by meaning" flow trigger, and the agent editor row in a real browser.

## Automation health (v1.5-k)
- **Why:** members had to open each flow and rule to find out why it stopped working.
- **What changes:** an Automation health page, opened from a Health button in My Automations and Rules, lists problems in live flows, rules and sequences over the last 7 days, worst first, each with a link to where it is fixed. "Why is this failing?" in the flow and rule editors shows the same for one item. "Explain with Khaga" adds plain words on request and sees only codes and counts.
- **Switch:** `AI_AUTOMATION_DOCTOR_ENABLED` (web and worker, exactly `true`). Off: no page, button or check.
- **Migration:** one additive, `20270224400000_automation_health_runs` (forced RLS, only the worker writes).
- **Owner actions:**
  - Decide whether every member, viewers included, may see the weekly counts of why the AI did not reply (for example, the plan's AI limit was reached). Until now only admins could read them.
  - Look at the Health page, the side sheet and the phone width in a browser, and have native speakers read the es, ko, pt and hi texts.
  - Once both services run this release, set `AI_AUTOMATION_DOCTOR_ENABLED=true` on both together.
- **Limits:**
  - A repaired rule or sequence keeps its earlier failures for up to 7 days; "Last failure" shows whether it still happens. The same applies to a flow repaired outside the flow, such as a fixed webhook server.
  - Paused flows still show stuck runs, because their running chats are meant to finish.
  - Sequence messages skipped as `template_unavailable` are not counted, so a template of another WhatsApp account, or one that needs more than body values, is not reported.
  - Workspaces that only use sequences are checked only by Check again. Regex, intent and "does not contain" triggers are not compared for clashes.
  - The page has not been looked at in a browser.

## Recorded calls written out as text (v2.0-e2)
- **Why:** staff had to listen to a whole call to find what was agreed.
- **What changes:** recorded WhatsApp calls can be written out as text, shown under the call in the chat and in Call history. New recordings are written out automatically once the workspace turns it on; staff with the AI assistant permission can ask for an older call or try a failed one again (five requests per recording). The text is deleted with its recording, call or contact. Nothing is sent to customers.
- **Switch:** no new variable. It needs `WHATSAPP_CALL_RECORDING_ENABLED` (with `WHATSAPP_CALLING_ENABLED` and their `NEXT_PUBLIC_` build variables), AI on, the `AI_TRANSCRIBE_*` settings on web and worker, and "Write out recorded calls" per workspace (off by default). Where recording and the provider are already on, that workspace switch appears with this release, off.
- **Migrations:** five additive, `20270224500000_call_transcripts` to `20270224500100_validate_call_transcripts_fkeys`.
- **Owner actions:**
  - Before a workspace turns it on, check that the consent wording, privacy notice and provider terms say that call audio goes to an AI provider.
  - Decide whether turning it on should ask for its own consent confirmation. Today only recording is confirmed; the hint text mentions the AI provider.
  - Test in an internal workspace with one Chrome and one Safari recording, in English and Hindi.
  - If the worker has only one bulk slot, raise `WORKER_BULK_SLOTS` first, or campaigns wait up to 3 minutes while a call is written out.
- **Limits:**
  - Transcripts run one at a time across all workspaces, so many calls ending together queue up.
  - Automatic retries inside one request (up to three) count once against the AI budget.
  - A transcript whose worker is gone for good shows as failed only after two hours.
  - Calls over 20 minutes or 16 MiB are not written out.
  - Not verified: whether the provider accepts real Chrome WebM and Safari MP4 recordings. The fix that lets a newer call list state replace the local one has no test of its own.

## Changed while combining the batches
Wave 17's last review fix made the held seconds part of an audio file's length, and v2.0-e2 was built before it. Without a change, the token hold for a call recording without readable frames would have been broken. It now holds tokens for the length in our own records.

## Before redeploying an older release
Turn the switches off and wait until no job of the types `status.*`, `ai.voice_followup`, `automations.health_scan` or `whatsapp.call_transcribe` is pending or running; an older worker fails them as unknown. The queries are in `docs/deployment/railway.md`.

## Tests
Run locally on the combined branch:
- `npm run typecheck`: no errors. ESLint on all 183 changed code files: no errors, 1 warning (missing hook dependencies in `edit-automation.tsx`).
- 155 selected unit test files (every one this branch changes, plus the messages, schema, migration, job, billing, call, support and flag inventory files): all passed, but one test needed a second run. `limits-policy.test.ts`, which reads all server code, timed out at 30 seconds in the first run (1,545 of 1,546 passed in 154 files) and passed on its own together with the status page component test (20 of 20).
- All migrations applied to an empty local PostgreSQL 18.
- 7 real-database test files on that database, 123 tests passed: the row-security sweep and the cross-workspace route test (33), and one file for each batch (90).

Not run locally: the full unit, database and browser suites, `npm run build` and the Docker builds. They run in this PR's GitHub checks.
