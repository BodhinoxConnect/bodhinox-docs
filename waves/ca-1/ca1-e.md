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

Code written on `d/feat/ai-calling-agent-ca1`.

Follow-ups from the design comparison built and reviewed by a second worker on 26 December 2026, commits 333cde5a and 4775c007; main d0058e65 merged in 0b98db91. Passed on the final code: unit tests (22,941), type check, lint, voice, privacy and tenancy database tests, voice service checks in Linux (604 tests). All AI calling browser tests passed (two on the second try). Pushed on 26 December 2026: 2fb310af on `d/feat/ai-calling-agent-ca1`, 0 commits behind `main` b71255ca. Passed on exactly this code: type check, lint, production build, unit tests (22,982; one needed a rerun without the 6 GB memory setting, which breaks its memory-limit check), full database tests (5,856). Browser tests ran on the code just before the last merge with `main` (0b98db91): all passed, 23 only on a second try or rerun; not run again on 2fb310af. A real phone call: not checked.

## Left

Compared with Design on 26 December 2026: built. The small screen fixes are committed. Left: the owner's test calls in Telugu and Hindi, and "Done when".

## Decisions

None yet.

## Next step

Code part is done. The live part waits for the owner's accounts: [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
