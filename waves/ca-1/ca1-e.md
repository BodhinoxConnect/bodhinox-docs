# ca1-e: Screens

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** M | **Status:** Code written, not tested on latest `main`

## Goal

Screens

## Design

- **Built:** Agent Voice tab; browser test call (a `web_test` call through a LiveKit room, token minted by the app); combined call list (`listCalls` reads voice rows plus WhatsApp rows that have no voice row); call detail; texts in all screen languages.
- **Areas:** `src/components/voice/`, `src/lib/calls/call-list.ts`, `src/components/calls/call-history/*`.
- **Migration:** no. **Switch:** `VOICE_AGENT_ENABLED`.
- **Tests:** combined list shows one line per call; visibility rules for members; Playwright: open a call, play, read the transcript.
- **Done when:** tests pass and the owner has made a test call in Telugu and one in Hindi.

## Done, with proof

Code written and pushed on `d/feat/ai-calling-agent-ca1`, commit 85ddf01b. Tests on this commit: not checked.

## Left

Merge `main` into the branch, compare the code with Design, run all checks, review, and prove "Done when".

## Decisions

None yet.

## Next step

Bring `main` into `d/feat/ai-calling-agent-ca1` and fix the conflicts.
