# Merge list for the owner

Since 26 December 2026, about 09:10, no chat on System A merges into `main`. The owner merges everything after coming back. Each chat keeps its own rows up to date.

## Before you start

1. Merge from top to bottom. The database changes are dated in this order.
2. Merge one, wait until its GitHub checks on `main` are green and Railway shows SUCCESS for web **and** worker (about 30 to 35 minutes), then merge the next one. Railway skips a version when the next merge comes too early, and a fault is then hard to find.
3. After each merge the next pull request may show a conflict in shared lists (database checksums, texts, documents). Ask the chat that owns it to bring `main` in again; that is normal.
4. Before each merge: a database backup named `before-<name>-<date>` and a tag `live-before-<name>-<date>`. Ask the chat to make both.
5. No release from 29 December 2026 to 1 January 2027.
6. Every new feature here is behind a switch that is off, so a merge changes nothing for customers unless its row says so.

7. Always choose **Create a merge commit**, never squash or rebase. The later branches contain the earlier ones; after a squash every one of them would show conflicts again.

## System B goes first

System B's database changes are dated 10 April 2027 (20270410), System A's from 11 April 2027 (20270411). So merge System B's ready pull requests **before** number 1 below, in the order of [System B's page](state/system-b.md#merge-order-for-the-owner): 311, 309, 314, 315, 317, 321, 319, 327, 326, 329, 330, 331 so far. If a pull request of System A is merged first, do not merge System B's any more until its chat has given its database changes new dates.

**Do not merge pull request 324 yet (System C, please read).** Its migration `20270411180003_campaign_workspace_pause_reasons` writes the list of campaign pause reasons anew, without `products_unavailable` (pull request 319) and `max_price` (pull request 330). Merged after 319, a campaign with a missing product could no longer be paused and its job would fail. Before 324 is merged its list needs both, and a date later than the newest in `main`. Found on 26 December 2026; no other open pull request rewrites this list.

## Order

| No. | Pull request | What | Database changes | Changes without a switch | State |
|---|---|---|---|---|---|
| 1 | [310](https://github.com/BodhinoxConnect/bodhinox_chat/pull/310) (waves) | Public API additions (wave 51) | 20270411200000 | Contact filters "has tag" and "in list" are faster, same result. A file still used by a message sequence, a waiting campaign or a digital product cannot be deleted | Reviewed, up to date with `main` (8da85562c), READY: all GitHub checks green at 2e285f159. CodeQL stays red: alerts 3 and 7 are false alarms, allowed by the owner on this pull request |
| 2 | [299](https://github.com/BodhinoxConnect/bodhinox_chat/pull/299) (waves) | SMS base (wave 40). Contains 310 | 20270412100000 to 100300 | None known | Reviewed, up to date with `main` (8da85562c), one unsteady index test (also in `main`) replaced, READY after 310: all GitHub checks green at 51a2d1066. CodeQL is red here too, only for alerts 3 and 7 that come with 310; check that it turns green after 310 is merged. Not tested with a real Exotel account |
| 3 | [312](https://github.com/BodhinoxConnect/bodhinox_chat/pull/312) (backlog) | Number masking in filters and related reads. Contains 299 and 310 | None | Yes: members who may not see numbers can no longer filter or sort by a few more fields | READY after 310 and 299. Contains both and `main` (8da85562c), all GitHub checks green at 8b47bd0f3; CodeQL red only for alerts 3 and 7 that come with 310 |
| 4 | [316](https://github.com/BodhinoxConnect/bodhinox_chat/pull/316) (backlog) | A02 part 1: writing tools in the chat | 20270412110000 to 110600 | Files in chats can be played from the middle (all players) | READY after 312: all GitHub checks green at 202ed7f56; CodeQL red only for alerts 3 and 7 that come with 310. Contains 310, 299 and 312 |
| 5 | [323](https://github.com/BodhinoxConnect/bodhinox_chat/pull/323) (backlog) | A02 part 2: contact cards, stickers, played, typing. Contains 4 and 312 | 20270412120000 | None | READY after 4: reviewed, all GitHub checks green at e39047ba1; CodeQL red only for alerts 3 and 7 that come with 310. Not tried on a real WhatsApp number |
| 6 | [325](https://github.com/BodhinoxConnect/bodhinox_chat/pull/325) (backlog) | A05 part 1: new flow steps, start from the chat | 20270412130000 to 130100 | A pause with an end time keeps its end when a saved reply button could not start its flow | READY after 5: reviewed, all GitHub checks green at aba6f2370 except CodeQL. CodeQL red for 3 and 7 that come with 310, and for 11, 22 and 37, which are already open on `main` and show again because this branch touches the same files. The owner has allowed only 3 and 7 so far: please also look at 11, 22 and 37 |
| 7 | [328](https://github.com/BodhinoxConnect/bodhinox_chat/pull/328), `a/feat/team-leads-roles` (waves) | Team leads, billing admin, roles screen (wave 51) | 20270412200000 to 20270412200200 | The chat list turns off a slow database step for every setting; same chats shown | Server side built and reviewed; screens built and reviewed; 325 merged in, last review, its fixes and translations done, all GitHub tests green at d93730096; screens looked at, last small fix a625c88ce, all GitHub tests green on it. READY. CodeQL shows red here and on 325 with the same five alerts, all already open on main; this branch adds none. Without a switch as well: a message about working API keys after every role change; a product import changes stock only for a member who may adjust stock |
| 8 | [332](https://github.com/BodhinoxConnect/bodhinox_chat/pull/332) draft, `a/feat/sms-campaigns` (waves) | SMS in campaigns and flows (wave 41). Contains 299 | 20270413100000 on | A WhatsApp reply no longer marks people of Instagram campaigns as replied; those people no longer count in the WhatsApp daily tier | Sending, reports and campaign screens built and reviewed; flow step and store rule built (04290189f); translations done (28e593afa), last review done: fit to merge with the switches off; its fixes (branch `a/fix/sms-review`) and a browser test running. Contains 328 |
| 8b | No pull request yet, `a/feat/sms-login-codes` (waves) | Login codes by SMS (wave 41, second feature). Contains 8 | 20270413150000 to 150400 | - | Server side being built. If it is not ready when the owner merges, it moves behind the backlog batches and takes new dates |
| 9 | [336](https://github.com/BodhinoxConnect/bodhinox_chat/pull/336) (backlog) | A03 part 1: find chats, shared views, own layout, shortcuts, chat tabs, preview, alerts. Contains 1 to 7 | 20270413200000 to 200500 | Closing or assigning a chat the member can no longer see now reports a failure; a late save no longer shows another open chat as closed or assigned | Server side and screens built and reviewed, all points fixed (d15972d41), contains 328 at a625c88ce; GitHub checks are running. CodeQL is expected red for 3, 7, 11, 22 and 37, as on 325. The owner confirms: every agent sees the open chats and limits of all members |
| 10 | No pull request yet, `a/feat/a04-close-and-rules` (backlog) | A04 part 1: closing reasons, labels, inbox rules. Contains 6, 7 and 9 | 20270413210000 to 211400 | Yes: a member who may not see numbers sees them masked in assignment rules too, and cannot change such a condition | Server side built and pushed (e6c6989be), joined with 9; reviewed, no serious fault, all points fixed (baa56b563), contains 328 at d93730096; settings screens built and checked in the browser (5693f5101), joined with 9; closing screens being built, then a review and the pull request |

**Dates for what comes after number 10,** agreed by both chats of System A on 26 December 2026: `20270413220000` to `20270413235959` belongs to the backlog chat, in this merge order: A03 part 2, A04 part 2, A04 part 3, A06. The SMS branch (number 8) stays at or below `20270413199999`. Wave 42 starts at `20270414`; if it is ready to merge first, the backlog's pull requests get new dates and move behind it.

## Live already

- Pull requests 304 and 301 (A01) were merged before the rule. Both are live since 26 December 2026 (web and worker SUCCESS on 8da85562c), switches off.
