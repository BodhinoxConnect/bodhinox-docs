# ca1-e: Screens

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** M | **Status:** Code written, merged with `main`, checks part done

## Goal

Screens

## Design

- **Built:** Agent Voice tab; browser test call (a `web_test` call through a LiveKit room, token minted by the app); combined call list (`listCalls` reads voice rows plus WhatsApp rows that have no voice row); call detail; texts in all screen languages.
- **Areas:** `src/components/voice/`, `src/lib/calls/call-list.ts`, `src/components/calls/call-history/*`.
- **Migration:** no. **Switch:** `VOICE_AGENT_ENABLED`.
- **Tests:** combined list shows one line per call; visibility rules for members; Playwright: open a call, play, read the transcript.
- **Done when:** tests pass and the owner has made a test call in Telugu and one in Hindi.

## Done, with proof

Code written and pushed on `d/feat/ai-calling-agent-ca1`, commit 85ddf01b. Merged with `main` f44955fb in 6341af64, not pushed yet. Screen fixes finished in 62010c48 (1,103 affected tests and lint passed). On the merge: unit tests (22,895), type check, lint, build and voice service tests (586) passed. Database tests running. Browser tests: not checked.

Follow-ups from the design comparison built and reviewed by a second worker on 26 December 2026, commits 333cde5a and 4775c007; main d0058e65 merged in 0b98db91. Passed on the final code: unit tests (22,941), type check, lint, voice, privacy and tenancy database tests, voice service checks in Linux (604 tests). All AI calling browser tests passed (two on the second try). Full database run (5,817 passed) was made just before the follow-ups. Not pushed yet.

## Left

Compared with Design on 26 December 2026: built. The small screen fixes are committed. Left: the owner's test calls in Telugu and Hindi, and "Done when".

## Decisions

None yet.

## Next step

Finish the tests and push the merge. Then [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
