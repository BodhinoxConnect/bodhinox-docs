# CA-1: Call core (AI Calling Agent)

**Status:** On System D. System D keeps this page current.

**Goal:** an AI agent answers a real phone call on Bodhinox's own number, and the call shows in the app with recording and transcript.

**Features:** (1) voice profile on an agent; (2) test call in the browser; (3) AI answers inbound calls on the line; (4) honest opening and recording notice; (5) one call list for phone and WhatsApp calls; (6) call detail with player, transcript and timings; (7) time limit, silence handling, polite ending; (8) platform "Voice health" page.

**Depends on:** CA-0 passed; pull requests #250 and #251 merged. **Owner needs:** Plivo number live; LiveKit project; secrets set in LiveKit Cloud and Railway by the owner. **Cut from this wave:** outbound calls, CRM writes, charging (seconds are counted but not billed), transfer, live transcript, tenant self-service.

## Features

| Feature | What it is | Size | Status |
|---|---|---|---|
| [ca1-a](ca1-a.md) | Voice data base | L | Code done, tested and pushed (96d8cf82e). Live call not checked |
| [ca1-b](ca1-b.md) | Internal voice API and service sign-in | L | Code done, tested and pushed (96d8cf82e). Live call not checked |
| [ca1-c](ca1-c.md) | Voice service | L | Code done, tested and pushed (96d8cf82e). Live call not checked |
| [ca1-d](ca1-d.md) | Line wiring and status intake | M | Code done, tested and pushed (96d8cf82e). Live call not checked |
| [ca1-e](ca1-e.md) | Screens | M | Code done, tested and pushed (96d8cf82e). Live call not checked |

## Decisions

- 26 December 2026: the branch stays up to date with `main` and goes into `main` only when CA-1 is completely done.
- 26 December 2026, owner: when the CA-1 code is finished, tested and pushed, open a new session, give it HANDOFF.md, and go on with the next waves without stopping. Merging into `main`, accounts, keys and spending still need the owner.
- 26 December 2026, owner (night): go on step by step without asking for approvals. Read as: build, test, commit, push branches and start the next session. Not read as: merging into `main` (goes live), deleting old copies, accounts, keys or spending; those stay on the waiting list.

## Proof for 96d8cf82e

26 December 2026, on this laptop.

| Check | Result |
|---|---|
| Typecheck, lint, production build | Passed |
| Unit tests | 23,149: seven hit the 5-second limit on a busy laptop and passed when their four files ran again |
| Database tests | 5,933 passed, 1 failed: the index check in `retarget-outcomes.integration.test.ts`, which also fails with only `main` on a used database. Load: 36 passed, 11 skipped |
| Browser tests | The 17 affected files: 62 passed, 1 of them on the second try. The full browser suite last ran on 0b98db91 |
| Second review of the merges with `main` (custom staff roles, chat delete, chat tools) | Done, nothing to fix before the push |
| Real call, live providers | Not checked |

Before the calling switch goes on, look through the custom staff roles that exist: each gets the calling features its Calls level allows.

## Next step

Follow [HANDOFF.md](HANDOFF.md): state of the work, first steps, and the plan for CA-1 to CA-8.
