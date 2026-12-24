# ca1-b: Internal voice API and service sign-in

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** L | **Status:** Not started

## Goal

Internal voice API and service sign-in

## Design

- **Built:** `src/lib/voice/internal-auth.ts` (HMAC over body, timestamp and one-time number; two secrets; replay table; single-use claim tied to a call row in `dialing` or `ringing` created in the last few minutes); per-call token (account, call, agent, allowed actions, expiry); routes `claim`, `inbound`, `session`, `knowledge`, `turns`, `metrics`, `recording-url`, `finish`; rate limit per token; size caps; `src/proxy.ts` allow-rule.
- **Inbound rule:** the workspace is resolved from the dialled number in `voice_lines`, never from anything the caller or the service sends.
- **Migration:** yes (replay table). **Switch:** same as ca1-a.
- **Tests:** wrong signature, old timestamp, replay, reused claim, expired token, token of call A used on call B, body that names another account, oversize body, burst limit. All refused, and no content in the refusal log.
- **Done when:** tests pass and the guardian review of the token and claim code is clean.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
