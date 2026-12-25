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

Code written on `d/feat/ai-calling-agent-ca1`.

Follow-ups from the design comparison built and reviewed by a second worker on 26 December 2026, commits 333cde5a and 4775c007; main d0058e65 merged in 0b98db91. Passed on the final code: unit tests (22,941), type check, lint, voice, privacy and tenancy database tests, voice service checks in Linux (604 tests). All AI calling browser tests passed (two on the second try). Pushed on 26 December 2026: 2fb310af on `d/feat/ai-calling-agent-ca1`, 0 commits behind `main` b71255ca. Passed on exactly this code: type check, lint, production build, unit tests (22,982; one needed a rerun without the 6 GB memory setting, which breaks its memory-limit check), full database tests (5,856). Browser tests ran on the code just before the last merge with `main` (0b98db91): all passed, 23 only on a second try or rerun; not run again on 2fb310af. A real phone call: not checked.

## Left

Nothing to build. First check with a real Plivo account: do its call records carry the time fields we read. Then a live call and "Done when".

## Decisions

None yet.

## Next step

Code part is done. The live part waits for the owner's accounts: [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
