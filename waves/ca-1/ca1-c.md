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

Code written and pushed on `d/feat/ai-calling-agent-ca1`, commit 85ddf01b. Merged with `main` f44955fb in 6341af64, not pushed yet. On the merge: unit tests (22,895), type check, lint, build and voice service tests (586) passed. Database tests running. Browser tests: not checked.

## Left

Comparison with Design is running. Then database and browser tests, review, and "Done when".

## Decisions

None yet.

## Next step

Finish the tests and push the merge. Then [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
