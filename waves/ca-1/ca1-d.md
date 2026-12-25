# ca1-d: Line wiring and status intake

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** M | **Status:** Code written, merged with `main`, checks part done

## Goal

Line wiring and status intake

## Design

- **Built:** operator command (instead of the planned platform-admin form) to register Bodhinox's own line for one workspace by hand; LiveKit inbound trunk and dispatch; `POST /api/voice/hooks/plivo` (signature check, store with job, then answer); job `voice.status`; sweep that closes stuck calls; "Voice health" page.
- **Migration:** maybe (webhook receipts). **Switch:** `VOICE_AGENT_ENABLED`.
- **Tests:** bad signature refused; duplicate webhook does nothing twice; stuck call closed by the sweep; rate limit and size cap on the public route.
- **Done when:** ten inbound test calls each give exactly one call row with the right end state.

## Done, with proof

Code written and pushed on `d/feat/ai-calling-agent-ca1`, commit 85ddf01b. Merged with `main` f44955fb in 6341af64, not pushed yet. On the merge: unit tests (22,895), type check, lint, build and voice service tests (586) passed. Database tests running. Browser tests: not checked.

Follow-ups from the design comparison built and reviewed by a second worker on 26 December 2026, commits 333cde5a and 4775c007; main d0058e65 merged in 0b98db91. Passed on the final code: unit tests (22,941), type check, lint, voice, privacy and tenancy database tests, voice service checks in Linux (604 tests). All AI calling browser tests passed (two on the second try). Full database run (5,817 passed) was made just before the follow-ups. Not pushed yet.

## Left

Nothing to build. First check with a real Plivo account: do its call records carry the time fields we read. Then a live call and "Done when".

## Decisions

None yet.

## Next step

Finish the tests and push the merge. Then [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
