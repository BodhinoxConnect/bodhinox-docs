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

## Left

Comparison with Design is running. Then database and browser tests, review, and "Done when".

## Decisions

None yet.

## Next step

Finish the tests and push the merge. Then [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
