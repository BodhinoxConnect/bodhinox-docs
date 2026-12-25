# ca1-d: Line wiring and status intake

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** M | **Status:** Code written, not tested on latest `main`

## Goal

Line wiring and status intake

## Design

- **Built:** platform-admin form to register Bodhinox's own line for one workspace by hand; LiveKit inbound trunk and dispatch; `POST /api/voice/hooks/plivo` (signature check, store with job, then answer); job `voice.status`; sweep that closes stuck calls; "Voice health" page.
- **Migration:** maybe (webhook receipts). **Switch:** `VOICE_AGENT_ENABLED`.
- **Tests:** bad signature refused; duplicate webhook does nothing twice; stuck call closed by the sweep; rate limit and size cap on the public route.
- **Done when:** ten inbound test calls each give exactly one call row with the right end state.

## Done, with proof

Code written and pushed on `d/feat/ai-calling-agent-ca1`, commit 85ddf01b. Tests on this commit: not checked.

## Left

Merge `main` into the branch, compare the code with Design, run all checks, review, and prove "Done when".

## Decisions

None yet.

## Next step

Bring `main` into `d/feat/ai-calling-agent-ca1` and fix the conflicts.
