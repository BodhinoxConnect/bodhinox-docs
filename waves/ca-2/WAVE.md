# CA-2: CRM brain (AI Calling Agent)

**Status:** On System D. System D keeps this page current.

**Goal:** what the caller says becomes correct CRM data with proof, and the agent can act during the call.

**Features:** (1) capture goals per agent; (2) summary, outcome, sentiment, call-back time; (3) fields with confidence and proof; (4) approve list, no silent overwrite, undo; (5) call card in the inbox thread and timeline entry; (6) actions: customer facts, knowledge, booking, task, WhatsApp message, tag, deal, hand-off to staff; (7) memory of earlier chats and calls; (8) local numbers, dates, names, fillers, read-back; (9) pronunciation list and key terms; (10) safety lists in Indian scripts.

**Depends on:** CA-1. **Owner needs:** a native Hindi and a native Telugu reader; choice of default auto-write policy. **Cut:** live transfer, external CRM field sync (CA-5), overwrite of values that an older AI call wrote (later).

## Features

| Feature | What it is | Size | Status |
|---|---|---|---|
| [ca2-a](ca2-a.md) | Captured fields and approval | L | Code done, tested and pushed (15f975f7). 100 test calls not checked |
| [ca2-b](ca2-b.md) | In-call actions | L | Built on the laptop: server, voice service, settings screen, all reviewed. Merge with CA-1, full tests and push left |
| [ca2-c](ca2-c.md) | Context, memory and the spoken prompt | M | Not started |
| [ca2-d](ca2-d.md) | Language packs and words | M | Not started |
| [ca2-e](ca2-e.md) | Surfaces and housekeeping | M | Not started |

## Decisions

- 26 December 2026: the branch `d/feat/ai-calling-agent-ca2` starts from the CA-1 branch, because CA-1 is not in `main` yet. CA-1 is merged first.

## Next step

Build ca2-b, then ca2-c. State and first steps: [HANDOFF.md](../ca-1/HANDOFF.md), Part 2.
