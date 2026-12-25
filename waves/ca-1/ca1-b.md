# ca1-b: Internal voice API and service sign-in

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** L | **Status:** Code written, merged with `main`, checks part done

## Goal

Internal voice API and service sign-in

## Design

- **Built:** `src/lib/voice/internal-auth.ts` (HMAC over body, timestamp and one-time number; two secrets; replay table; single-use claim tied to a call row in `dialing` or `ringing` created in the last few minutes); per-call token (account, call, agent, allowed actions, expiry); routes `claim`, `inbound`, `session`, `knowledge`, `turns`, `metrics`, `recording-url`, `finish`; rate limit per token; size caps; `src/proxy.ts` allow-rule.
- **Inbound rule:** the workspace is resolved from the dialled number in `voice_lines`, never from anything the caller or the service sends.
- **Migration:** yes (replay table). **Switch:** same as ca1-a.
- **Tests:** wrong signature, old timestamp, replay, reused claim, expired token, token of call A used on call B, body that names another account, oversize body, burst limit. All refused, and no content in the refusal log.
- **Done when:** tests pass and the guardian review of the token and claim code is clean.

## Done, with proof

Code written on `d/feat/ai-calling-agent-ca1`.

Follow-ups from the design comparison built and reviewed by a second worker on 26 December 2026, commits 333cde5a and 4775c007; main d0058e65 merged in 0b98db91. Passed on the final code: unit tests (22,941), type check, lint, voice, privacy and tenancy database tests, voice service checks in Linux (604 tests). All AI calling browser tests passed (two on the second try). Pushed on 26 December 2026: 2fb310af on `d/feat/ai-calling-agent-ca1`, 0 commits behind `main` b71255ca. Passed on exactly this code: type check, lint, production build, unit tests (22,982; one needed a rerun without the 6 GB memory setting, which breaks its memory-limit check), full database tests (5,856). Browser tests ran on the code just before the last merge with `main` (0b98db91): all passed, 23 only on a second try or rerun; not run again on 2fb310af. A real phone call: not checked.

## Left

Nothing to build. A live call and "Done when".

## Decisions

None yet.

## Next step

Code part is done. The live part waits for the owner's accounts: [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
