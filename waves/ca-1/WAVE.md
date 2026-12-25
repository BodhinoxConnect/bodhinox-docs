# CA-1: Call core (AI Calling Agent)

**Status:** On System D. System D keeps this page current.

**Goal:** an AI agent answers a real phone call on Bodhinox's own number, and the call shows in the app with recording and transcript.

**Features:** (1) voice profile on an agent; (2) test call in the browser; (3) AI answers inbound calls on the line; (4) honest opening and recording notice; (5) one call list for phone and WhatsApp calls; (6) call detail with player, transcript and timings; (7) time limit, silence handling, polite ending; (8) platform "Voice health" page.

**Depends on:** CA-0 passed; pull requests #250 and #251 merged. **Owner needs:** Plivo number live; LiveKit project; secrets set in LiveKit Cloud and Railway by the owner. **Cut from this wave:** outbound calls, CRM writes, charging (seconds are counted but not billed), transfer, live transcript, tenant self-service.

## Features

| Feature | What it is | Size | Status |
|---|---|---|---|
| [ca1-a](ca1-a.md) | Voice data base | L | Code written, merged with `main`, compared with the design, follow-ups being built |
| [ca1-b](ca1-b.md) | Internal voice API and service sign-in | L | Code written, merged with `main`, compared with the design, follow-ups being built |
| [ca1-c](ca1-c.md) | Voice service | L | Code written, merged with `main`, compared with the design, follow-ups being built |
| [ca1-d](ca1-d.md) | Line wiring and status intake | M | Code written, merged with `main`, compared with the design, follow-ups being built |
| [ca1-e](ca1-e.md) | Screens | M | Code written, merged with `main`, compared with the design and finished in 62010c48; browser tests not checked |

## Decisions

- 26 December 2026: the branch stays up to date with `main` and goes into `main` only when CA-1 is completely done.
- 26 December 2026, owner: when the CA-1 code is finished, tested and pushed, open a new session, give it HANDOFF.md, and go on with the next waves without stopping. Merging into `main`, accounts, keys and spending still need the owner.
- 26 December 2026, owner (night): go on step by step without asking for approvals. Read as: build, test, commit, push branches and start the next session. Not read as: merging into `main` (goes live), deleting old copies, accounts, keys or spending; those stay on the waiting list.

## Next step

Follow [HANDOFF.md](HANDOFF.md): state of the work, first steps, and the plan for CA-1 to CA-8.
