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

Code written and pushed on `d/feat/ai-calling-agent-ca1`, commit 85ddf01b. Merged with `main` f44955fb in 6341af64, not pushed yet. On the merge: unit tests (22,895), type check, lint, build and voice service tests (586) passed. Database tests running. Browser tests: not checked.

Follow-ups from the design comparison built and reviewed by a second worker on 26 December 2026, commits 333cde5a and 4775c007; main d0058e65 merged in 0b98db91. Passed on the final code: unit tests (22,941), type check, lint, voice, privacy and tenancy database tests, voice service checks in Linux (604 tests). All AI calling browser tests passed (two on the second try). Full database run (5,817 passed) was made just before the follow-ups. Not pushed yet.

## Left

Nothing to build. A live call and "Done when".

## Decisions

None yet.

## Next step

Finish the tests and push the merge. Then [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
