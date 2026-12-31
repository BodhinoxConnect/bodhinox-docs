# System A, Alpha

**Work:** All waves except the calling agent and the phone apps.

## Now

### Merging, 31 December 2026 (newer than everything below)

All seven waves (44, 52 to 57) are built, reviewed and looked at. The waves chat now merges System A's pull requests into `main` in 4 groups (the owner, 31 December 2026: "Yes, 4 groups"). Order, heads and progress: [MERGE-LIST.md](../MERGE-LIST.md), "Merge order since the last pass".

- Live: 370, 372, 310, 299, group 1 (312 to 341) and group 2 (346 to 365). Group 3 (367 and its nine, 2510a60df) is LIVE since 15:32. Railway missed that merge; its release was started by hand (redeploy with the commit id, web and worker). 391 (a17e9b968) is LIVE since 16:19. The main folder on this laptop is at the same commit. Group 4 waits for the owner: 11 manual backups exist, 10 are allowed, and only the owner can delete the two oldest (before-system-b-2026-12-30, before-ig-photo-retry-2026-12-30) in the Railway dashboard. 388 (6545ec572) is all green and contains 367. Next step: backup before-group-4-2026-12-31, then merge 388 and check that Railway starts the release.
- Then late A06 changes (`a/fix/a06-late-changes`) and A07 (`a/feat/a07-contacts`, [backlog/A07.md](../backlog/A07.md)), both built and reviewed.
- New model rules for every system: [MODEL-RULES-SETUP.md](../MODEL-RULES-SETUP.md). System A has them; its pull request 391 waits for its checks.
- Paused by the owner: preparing the pull requests of Systems B, C and D.

### Handoff, 30 December 2026

The owner asked for a new chat that completes the 7 pending waves: 44 and 52 to 57. This section is newer than the table below. 30 December 2026, 18:04: the owner merged System B's pull requests, `main` is now be8587056; System A's branches must take it in ([MERGE-LIST.md](../MERGE-LIST.md)).

**Who does what**

| Chat | Work | State |
|---|---|---|
| New waves chat | Waves 44, 52, 53, 54, 55, 56, 57 and the review of pull request 370 | Working since 30 December 2026 |
| Old waves chat ("Alpha_Plan all remaining waves") | None | Stopped 27 December 2026 at the weekly limit. Do not start it again: two chats would change the same files |
| Backlog chat ("Alpha_Backlog Waves System A") | A06 part 2 (367), A07 and on | Stopped the same day. The owner has not restarted it |

**Waves: 58 in all**

| State | Waves |
|---|---|
| Live (46) | 1 to 39, 35.1, 45 to 50. Wave 50 with its switch off |
| Ready, the owner merges (5) | 51 (310, 328), 40 (299), 41 (332, 340), 42 (349, 356), 43 (360, 362) |
| Being built (6) | 44, 52, 53, 54, 55, 56: see the table below. RCS (v2.3-h) stays on hold |
| Not started (1) | [57](../waves/wave-57/WAVE.md): planned |

**The waves in work, 30 December 2026.** Everything has its switch off. Wave 54 goes first (owner, 30 December 2026: "finish this features on priority").

| Work | Branch, commit | Done | Running or left |
|---|---|---|---|
| Pull request 370 | `a/fix/link-keeps-stop`, c0243b94b | READY: reviewed three times, findings fixed, new `main` joined, all GitHub checks green | Waits for the owner's merge |
| Wave 44 | `a/feat/messenger-flows`, 8ead537ad (pull request 371, draft, now on top of 362) | All pieces built and reviewed, findings fixed; screens looked at; browser tests 8 of 8 | All GitHub tests green at 8ead537ad; CodeQL red only for six alerts already open on `main`. Left: the new `main` from below, pull request ready |
| New `main` into the branches | `a/sync/main-chain` | be8587056 is in 370, 310, 299, 312, 316, 323, 325, 328, 332, 340, 336, 341, 346, 348, 352 and 357 (the last six: 126f3011b, d1c557df1, b512dc782, 2d0cec942, 0ea04d36e, f1621d1c4; before them: 7cf64179a, e09eae34f, e9729df41, aa2f3e7d0, db2d74f1e, d1205d73d, eba6d2116) | 31 December 2026: also in 349 (38e389b92), 356 (2bb23ecdf), 359 (8a3c74973), 365 (94c9cbcaa), 367 (32347a084), 360 (298265f67), 362 (8a72fc768); quick and database tests pass on the laptop. Also in 371 (abe1e2efb), 376 (eba203cd6), 377 (8315a18d1), 373 (af01a9895): 23,680 quick tests pass, all 1,014 migrations run from an empty database. The second review of 367 is done, three faults fixed. 380 (537716cb8), 381 (469a686df), 382 (a5a2292f4) have it too: 23,841 quick tests pass. **The last pass is done: bb8bc191a, 370 and 372 are in every pull request from 310 to 382 and in 367 (order and heads in MERGE-LIST.md). The owner said yes to merging on 31 December 2026; merging one at a time since 07:13, progress in MERGE-LIST.md. Next: 372, then 310.** History: then one last pass with the newest `main`. `main` moved on to bb8bc191a (375) meanwhile, and 364, 368 and 369 of System B go before ours: one last pass over the whole line brings the newest `main` in, just before the owner merges. The owner agreed on 30 December 2026 to update the backlog pull requests too, on GitHub only: the worktrees `a03-*` and `a04-*` stay untouched, so their local branches will be behind |
| Wave 52, v3.3-a and v3.3-c | `a/feat/comment-keywords`, 7c873b618 ([pull request 376](https://github.com/BodhinoxConnect/bodhinox_chat/pull/376), draft, on top of wave 44) | Built, reviewed, fixed; screens looked at in a browser; 4 browser tests pass; 12 languages; wave 44 (d8d3ff0aa) joined | All GitHub tests green at 7c873b618; wave 44's last fixes joined at 5317d4738, all GitHub tests green there too. Left: the new `main`, pull request ready |
| Wave 53, v3.4-b | `a/feat/ai-contact-details`, b31a27d80 (v3.3-b joined; [pull request 377](https://github.com/BodhinoxConnect/bodhinox_chat/pull/377), draft, on top of wave 52) | Server side built and reviewed, five findings fixed; screens built and looked at, browser test 2 of 2; 12 languages | GitHub run on b31a27d80: one unit test of 24,036 was out of date, fixed in b2917686e; everything else green. Waves 44 and 52 joined and pushed at bf55fbd03 (with the last screen fixes), all GitHub tests green there. Left: the new `main`, pull request ready |
| Wave 53, v3.3-b | Joined into the branch above | Built, reviewed; all screens looked at, two faults of the trigger panel fixed (8aa179f6b, 45bae4cc4) | Nothing on its own |
| Wave 54, v3.3-d | `a/feat/instagram-posts-screens`, 8227ae41b ([pull request 373](https://github.com/BodhinoxConnect/bodhinox_chat/pull/373), draft, on top of wave 52) | Built, reviewed, screens looked at, 12 languages, posting can be limited to chosen workspaces (`IG_PUBLISHING_ACCOUNTS`), App Review guide written; the fix for the one red browser test (wave 52's) is joined | All GitHub tests green at 8227ae41b. Now on top of wave 53, all GitHub tests green at bfd7e41a6. Left: the new `main`, pull request ready |
| Wave 55, v3.4-a | `a/feat/hot-leads-screens`, 278604a69 ([pull request 380](https://github.com/BodhinoxConnect/bodhinox_chat/pull/380), draft, on top of wave 54) | Server side built and reviewed, three findings fixed; screens built and looked at, browser tests 4 of 4; 12 languages; waves 53 and 54 joined | All GitHub tests green on 1fa70e02a; the calendar joined after that, all GitHub tests green on 278604a69 (31 December 2026). Left: the new `main`, pull request ready |
| Wave 57, v3.4-e | `a/feat/ai-crm-updates`, `a/feat/ai-crm-updates-adapters` (from f12ea28b4) | Started 31 December 2026. Server side built with the CRM field types (2a4fcf35b): 1,367 unit and 24 new database tests pass | Second review done, nine smaller faults fixed (61941c97b). Screens built and looked at, joined, pull request [382](https://github.com/BodhinoxConnect/bodhinox_chat/pull/382), draft. Screens reviewed, five faults fixed (9adaa5f2d). Running: GitHub tests. Left: the new `main` |
| Wave 55, v3.3-e | `a/feat/post-calendar` (4bc4aa19d), `a/feat/post-calendar-screens` | Complete: server side reviewed, five findings fixed; screens built and looked at, browser tests 13 of 13; 12 languages. Joined into pull request 380 | See v3.4-a |
| Wave 56, v3.4-d | `a/feat/ai-crm-deals` (3ef475722), `a/feat/ai-crm-deals-screens` | Server side built; 1,030 unit test runs and 18 new database tests pass. Screens built (85bf0f0df) and looked at: 99 unit, browser tests 5 of 5, 12 languages | Second review done, its findings fixed (f4c444a5d); both joined into `a/feat/auto-translate-screens` (f12ea28b4), checked with Messenger (0105ed5a9): no code fault, 2,614 unit and 25 deal database tests pass. All GitHub tests of 381 green at d69a11189. Left: the new `main` |
| Wave 56, v3.4-c | `a/feat/auto-translate-screens`, 4ff2e7e6d ([pull request 381](https://github.com/BodhinoxConnect/bodhinox_chat/pull/381), draft, on top of wave 55) | Server side built and reviewed, three findings fixed; screens built and looked at, browser tests 4 of 4; 12 languages; waves 53 to 55 (hot leads) joined | v3.4-d and the post calendar joined; all GitHub tests green at d69a11189 (31 December 2026). Left: the new `main`, pull request ready |

**Backlog:** System A has A01 live with switches off, A02 to A06 mostly ready, A07 in work ([list](../backlog/system-a.md)). System B: [state/system-b.md](system-b.md). Nothing of System B is merged; its pull requests go before ours ([MERGE-LIST.md](../MERGE-LIST.md)).

**Do not touch:** three worktrees hold uncommitted backlog work that exists only on this laptop: `a03-find-tools` (27 files, 2 commits not pushed), `a04-close-rules` (19 files), `a03-team-tools` (11 files).

**Next steps of the new waves chat, in order**

1. Wave 54 first: publishing worker and routes, screens, review, pull request, App Review guide.
2. Wave 44: join the pieces, translations, browser test, full GitHub tests, then pull request 371 ready on top of 362.
3. Finish 52, then 53 and 54, then 55 and 56, and 57 alone ([BUILDING.md](../BUILDING.md)). "Merged first" in the wave pages now means "in the branch below", because the owner merges everything later.
4. Each wave: tests, review by a second worker, screens looked at, all GitHub tests green, a row in MERGE-LIST.md, this page updated. No merge into `main`.

**Changed by the owner on 30 December 2026:** "after the waves completed merge all the build backlogs and completed waves merge to main". When waves 44 and 52 to 57 are complete, the waves chat of System A merges the built backlog and wave pull requests itself, one at a time, by the steps below. Until then nothing is merged. Pull requests of Systems B and C stay with their own chats and the owner; 324 stays unmerged. Asked whether to wait for the end of the launch freeze (1 January 2027), the owner answered: "Merge right away". So the freeze does not hold back these merges once the waves are complete.

**No merges into main since 26 December 2026, 09:00 (owner), until then:** "do NOT merge anything into main. Work on the branch for each task, raise the pull request, and keep every branch up to date with main and ready to merge. I will merge them all into main at once after I am back."

Order, dates and state of every pull request of both chats: [MERGE-LIST.md](../MERGE-LIST.md).

26 December 2026: two chats build on this laptop.

| Chat | Work | State |
|---|---|---|
| Waves | Small launch fixes, branch `a/fix/launch-access-privacy` | LIVE 26 December 2026: web and worker SUCCESS on Railway. [Pull request 292](https://github.com/BodhinoxConnect/bodhinox_chat/pull/292). Merged as b71255ca on 26 December 2026, tag live-before-launch-fixes-2026-12-26, backup before-launch-fixes-2026-12-26. Left: the Facebook Page check on a test Page with two people (docs/deployment/railway.md) |
| Waves | Wave 50 (custom roles), branch `a/feat/custom-roles` | Merged as bc97b00bb on 26 December 2026 ([pull request 298](https://github.com/BodhinoxConnect/bodhinox_chat/pull/298)), switch off, tag live-before-wave-50-2026-12-26, backup before-wave-50-2026-12-26. LIVE 26 December 2026: web and worker SUCCESS on Railway |
| Waves | Wave 40 (SMS), branch `a/feat/sms-foundation` | Server, screens and translations built, draft [pull request 299](https://github.com/BodhinoxConnect/bodhinox_chat/pull/299). Screen and server fixes done, rechecked (d1cf23674). Main with wave 50 merged in, SMS follows custom roles (15d3ce394), checked by a second worker: fit to release. All GitHub checks green at 1436a8882. Now on top of pull request 310 and main with 301 (cad9a5938), one unsteady test replaced, full GitHub tests green at 51a2d1066 except the CodeQL alerts that come with 310. Waits for the owner's merge |
| Waves | Wave 51, first part (public API additions, v3.2-e), branch `a/feat/api-v1-extras` on top of wave 50's branch | Bulk contact update built (f13e03f5f) and reviewed, small fixes to come; files built (8211b71b9) and reviewed; lists, segments and documents built (29ce1722e) and reviewed; fixes from the first two reviews done (62355e4c6) and rechecked; all fixes and extra tests done, last review finding fixed, main (41b7a43c9) merged in (6422e8f6b). [Pull request 310](https://github.com/BodhinoxConnect/bodhinox_chat/pull/310) open, full GitHub tests green at 98df359b6 except CodeQL alerts 3 and 7, which the owner allowed on it. Main with backlog's 301 merged in (1a08b1b2f); one database test failed there, fixed in 2e285f159 (a file waiting on a draft campaign counts as in use), full GitHub tests green there except the two allowed CodeQL alerts. Waits for the owner's merge. Released before the second part. Changes `src/app/api/v1/`, `src/lib/api/v1/`, `src/lib/api-keys/`, contact erasure and retention. Merges after wave 50 |
| Waves | Wave 51, second part (team leads, billing admin, roles screen, v3.2-b), branch `a/feat/team-leads-roles` | Server side built and reviewed (dd754a44d); screen fixes for custom roles built (6aa5b8a7e); server fixes from the review built (8ca3240be), second review done and its fixes built (44896c680); roles screen built (0eacd3ed3) and reviewed: fit with the switch off; its fixes, the lead mark and the billing admin start page built and reviewed, buttons a custom role may not use are hidden (603179559); the backlog chat's A05 part 1 (aba6f2370, with 310, 299, 312, 316, 323) merged in and migrations re-dated (9c29e313f), translations done (02b299cda); last review done: fit to merge with the switches off; its small fixes and the last tests built (d93730096); [pull request 328](https://github.com/BodhinoxConnect/bodhinox_chat/pull/328), all GitHub tests green at d93730096 except five CodeQL alerts that are already on main; screens looked at (computer, phone, dark), two small fixes (a625c88ce), pull request ready, all GitHub tests green on that commit except CodeQL. Waits for the owner's merge. Changes `src/lib/inbox/inbox-scope.ts`, `src/lib/teams/`, `src/lib/notifications/emit.ts`, team reports |
| Waves | Wave 41, first feature (SMS in campaigns, flows and store notices, v2.3-b), branch `a/feat/sms-campaigns` on top of wave 40's branch | READY at 74a26a604, [pull request 332](https://github.com/BodhinoxConnect/bodhinox_chat/pull/332): built, reviewed twice, screens looked at, all GitHub tests green; CodeQL red only for five alerts already open on main. Waits for the owner's merge. Not checked: a real SMS |
| Waves | Wave 41, second feature (login codes by SMS, v2.3-c), branch `a/feat/sms-login-codes` on top of `a/feat/sms-campaigns` | Built, reviewed and rechecked, screens looked at, [pull request 340](https://github.com/BodhinoxConnect/bodhinox_chat/pull/340). All fixes and 332 (74a26a604) joined. READY at 7182e7715: all GitHub tests green, CodeQL red only for six alerts already open on main. Waits for the owner's merge. Not checked: a real SMS |
| Waves | Wave 42, first feature (backup SMS when WhatsApp cannot deliver, v2.3-d), branch `a/feat/send-fallback` | Started 26 December 2026: engine built (32967661e), reviewed: fit with the switch off; its fixes (`a/fix/fallback-review`) are being built; campaign hook built (65e09871c). Everything built, reviewed, rechecked and translated; backlog 346 joined (cb2fef875); draft [pull request 349](https://github.com/BodhinoxConnect/bodhinox_chat/pull/349). READY 27 December 2026 at 979ed749f (inbox fix of 352 joined): all GitHub tests green, CodeQL red only for six alerts already open on main. Waits for the owner's merge. Not checked: a real SMS. Second feature (backup email, v2.3-e), branch `a/feat/fallback-email`: [pull request 356](https://github.com/BodhinoxConnect/bodhinox_chat/pull/356), READY at 1c2e1ce13: all GitHub checks green, CodeQL red only for six alerts already open on `main`. Waits for the owner's merge. Changes `src/lib/fallback/`, `src/lib/whatsapp/ingest.ts`, retention |
| Waves | Wave 43 (Facebook Messenger in the inbox, v2.3-f), branches `a/fix/page-subscription` (one shared Page subscription, from `main`) and `a/feat/messenger-inbox` (on top of `a/feat/fallback-email`) | Started 27 December 2026. First part [pull request 360](https://github.com/BodhinoxConnect/bodhinox_chat/pull/360) READY at 7af224969, waits for the owner's merge. Messenger tables and access rules built and reviewed (a815cd3ee); draft [pull request 362](https://github.com/BodhinoxConnect/bodhinox_chat/pull/362); connecting a Page built on `a/feat/messenger-connect` and reviewed; everything built, reviewed and translated, 359 joined (d2f3370ad); all GitHub tests green there except one database test, which lacked two values Messenger needs; fixed. READY at 7f02dc7b1: all GitHub tests green, CodeQL red only for six alerts already open on `main`; waits for the owner. Not checked: a real Page. Found on the way: a STOP lost when contacts are linked, live on Instagram today: [pull request 370](https://github.com/BodhinoxConnect/bodhinox_chat/pull/370), in review. Wave 44 (Messenger in flows and the AI) is being built on top. Changes `src/lib/instagram/` (login, connection), `src/lib/meta-ads/connection.ts`, `src/lib/inbox/`, contact identities, merge and erasure, `src/app/api/meta/page-webhook/` |
| Backlog | A01 to A05 and on. The owner told this chat on 26 December 2026 about 09:10: nothing is merged into `main` until the owner is back; pull requests are kept ready | See [backlog/system-a.md](../backlog/system-a.md) |

The owner started the waves on 26 December 2026: "finish all these waves with out my permission please proceed". All 13 waves are planned; order, shared files and migration dates are in [BUILDING.md](../BUILDING.md). RCS (v2.3-h) stays on hold.

### Finished before: the redesign

DONE 25 December 2026: System B's redesign (branch `V1_UI_Change_P4`) is live in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | LIVE 24 December 2026: 2767b133 (pull request 276), web and worker SUCCESS on Railway; tag live-before-redesign-part-2-2026-12-24 at 765fdd20 |
| 3. Inbox, Contacts, Home | LIVE 24 December 2026: f91b7709 (pull request 278), web and worker SUCCESS on Railway; tag live-before-redesign-part-3-2026-12-24 at 2767b133 |
| 4. Campaigns, Templates, Automation, Instagram | LIVE 24 December 2026: 3c4e9c1e (pull request 277), web and worker SUCCESS on Railway; tag live-before-redesign-part-4-2026-12-24 at f91b7709 |
| 5. Khaga Ads Manager | LIVE: 3b0e0d21 (pull request 279), web and worker both SUCCESS on Railway 25 December 2026; tag live-before-redesign-part-5-2026-12-24 |
| 6. Settings and Khaga AI | LIVE 0b1c5acf (pull request 281) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-part-6-2026-12-25 |
| 7. Analytics | LIVE fc3f4ee8 (pull request 280) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-part-7-2026-12-25 |
| 8. Online store, 18 migrations | LIVE b7e5b087 (pull request 282) 25 December 2026, migrate job, web and worker SUCCESS; released without a new database backup by the owner's decision; tag live-before-redesign-part-8-2026-12-25 |
| Remaining items | LIVE 253c2e52 (pull request 284) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-missed-items-2026-12-25. Settings > Shop, Campaigns > Add campaign, date buttons in five booking flows, size and colour change, translations. Looked at live: old store settings link, Add campaign menu, chat link with the workspace's own number. Not checked live: size and colour change (no published demo shop), date buttons |

Rules for all systems are in `main` since 25 December 2026: `docs/systems/` (pull request 285, 4d2a23ed, documents only). Daily sync steps for work in progress: `docs/systems/SYNC.md`, "In the middle of work" (pull request 286, f44955fb). Next for Bravo, Charlie and Delta: `docs/systems/SYNC.md` steps 1 to 6 on each laptop.

## Next step

**Building now (owner, 26 December 2026: "Build all 10"):** batch A01, ten everyday chat tools. State and exact next step: [backlog/A01.md](../backlog/A01.md). After it, all other batches in order (owner, same day): [backlog/system-a.md](../backlog/system-a.md).

**Waves chat:** see the handoff of 30 December 2026 at the top. Before that: wave 43 is ready (pull requests 360, 362); build wave 44 (`a/feat/messenger-automation`, `a/feat/messenger-flows`; wave 42 is ready: pull requests 349, 356). Keep all branches up to date with main. No merges (see Now). Then the order in [BUILDING.md](../BUILDING.md). Nothing but launch fixes goes live from 29 December 2026 to 1 January 2027.

The store builder is complete in main; it opens only after a shop address is saved. Not checked live: a published shop and checkout, online payment, buyer sign-in.

## Waiting for the owner

- SMS provider and DLT registration (wave 40). Meta App Review for Messenger (wave 43) and for Instagram publishing (wave 54): both can start now.
- The open questions in the feature pages. Until the owner says otherwise, the recommended answer is built.
- A native speaker should read the new translations. (25 December 2026, later the same day: daily Railway backup is on, and only the 6 newest manual backups are kept. See RULES.md.)
