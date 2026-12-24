# ca1-e: Screens

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

Screens

## Design

- **Built:** Agent Voice tab; browser test call (a `web_test` call through a LiveKit room, token minted by the app); combined call list (`listCalls` reads voice rows plus WhatsApp rows that have no voice row); call detail; texts in all screen languages.
- **Areas:** `src/components/voice/`, `src/lib/calls/call-list.ts`, `src/components/calls/call-history/*`.
- **Migration:** no. **Switch:** `VOICE_AGENT_ENABLED`.
- **Tests:** combined list shows one line per call; visibility rules for members; Playwright: open a call, play, read the transcript.
- **Done when:** tests pass and the owner has made a test call in Telugu and one in Hindi.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
