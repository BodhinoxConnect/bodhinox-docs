# ca1-c: Voice service

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** L | **Status:** Code written, merged with `main`, checks part done

## Goal

Voice service

## Design

- **Built:** `services/voice/` in Python with LiveKit Agents: Sarvam STT (8 kHz, code-mix, key terms), Sarvam LLM with the backup LLM, Bulbul voice; turn-taking and interruption settings from section 5.3; noise removal; fixed opener built by code, not by the model (business name, "AI assistant", recording notice); language follow; silence and confusion handling; time limit with polite close; failure line; turn batches and metrics to the app (a failed post never stops the call); recording captured and sent to a one-time upload address; engine adapter interface so Sarvam Voice Agents or Pipecat can replace the engine; Dockerfile; pull-request checks.
- **Areas:** `services/voice/**`, `.github/workflows/` (pull requests only, path filter).
- **Migration:** no. **Switch:** the service refuses sessions the app does not grant.
- **Tests:** unit tests for the opener, number of words before stop, time limit, failure line; a replay test with recorded audio from CA-0 that checks the first sentence and the delay; log test (no content); LiveKit agent observability is off (checked in the deployed settings).
- **Done when:** a call to the test line meets G3 and G4 and the opener check passes on 50 calls in a row.

## Done, with proof

Code written on `d/feat/ai-calling-agent-ca1`.

Follow-ups from the design comparison built and reviewed by a second worker on 26 December 2026, commits 333cde5a and 4775c007; main d0058e65 merged in 0b98db91. Passed on the final code: unit tests (22,941), type check, lint, voice, privacy and tenancy database tests, voice service checks in Linux (604 tests). All AI calling browser tests passed (two on the second try). Pushed on 26 December 2026: 2fb310af on `d/feat/ai-calling-agent-ca1`, 0 commits behind `main` b71255ca. Passed on exactly this code: type check, lint, production build, unit tests (22,982; one needed a rerun without the 6 GB memory setting, which breaks its memory-limit check), full database tests (5,856). Browser tests ran on the code just before the last merge with `main` (0b98db91): all passed, 23 only on a second try or rerun; not run again on 2fb310af. A real phone call: not checked.

## Left

Later: backup AI model (CA-0 or the owner names it), final voices and speeds (CA-0 listening test), replay test with recorded audio (CA-0), totals after a crash and takeover, and a rare "are you still there?" spoken over a caller who talks six seconds without a pause right after a connection break. Then a live call and "Done when".

## Decisions

None yet.

## Next step

Code part is done. The live part waits for the owner's accounts: [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
