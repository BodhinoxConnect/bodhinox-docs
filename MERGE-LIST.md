# Merge list for the owner

Since 26 December 2026, about 09:10, no chat on System A merges into `main`. The owner merges everything after coming back. Each chat keeps its own rows up to date.

## Before you start

1. Merge from top to bottom. The database changes are dated in this order.
2. Merge one, wait until its GitHub checks on `main` are green and Railway shows SUCCESS for web **and** worker (about 30 to 35 minutes), then merge the next one. Railway skips a version when the next merge comes too early, and a fault is then hard to find.
3. After each merge the next pull request may show a conflict in shared lists (database checksums, texts, documents). Ask the chat that owns it to bring `main` in again; that is normal.
4. Before each merge: a database backup named `before-<name>-<date>` and a tag `live-before-<name>-<date>`. Ask the chat to make both.
5. No release from 29 December 2026 to 1 January 2027.
6. Every new feature here is behind a switch that is off, so a merge changes nothing for customers unless its row says so.

## Order

| No. | Pull request | What | Database changes | Changes without a switch | State |
|---|---|---|---|---|---|
| 1 | [310](https://github.com/BodhinoxConnect/bodhinox_chat/pull/310) (waves) | Public API additions | 20270411200000 | Waves chat fills this in | Waves chat fills this in |
| 2 | [312](https://github.com/BodhinoxConnect/bodhinox_chat/pull/312) (backlog) | Number masking in filters and related reads | None | Yes: members who may not see numbers can no longer filter or sort by a few more fields | Reviewed, up to date with `main` (8da85562c), GitHub checks running again |
| 3 | [299](https://github.com/BodhinoxConnect/bodhinox_chat/pull/299) (waves) | SMS | 20270412100000 to 100300 | Waves chat fills this in | Waves chat fills this in |
| 4 | No pull request yet, `a/feat/a02-composer` (backlog) | A02 part 1: writing tools in the chat | 20270412110000 to 110600 | Files in chats can be played from the middle (all players) | Last fixes being built |
| 5 | No pull request yet, `a/feat/a02-whatsapp-extras` (backlog) | A02 part 2: contact cards, stickers, played, typing. Contains 4 and 312 | 20270412120000 | None | Screens being built |
| 6 | No pull request yet, `a/feat/a05-flow-steps` (backlog) | A05 part 1: new flow steps, start from the chat | Dates to be set | A pause with an end time keeps its end when a saved reply button could not start its flow | Fixes and browser test being built |

## Live already

- Pull requests 304 and 301 (A01) were merged before the rule. 301 is going live on 26 December 2026.
