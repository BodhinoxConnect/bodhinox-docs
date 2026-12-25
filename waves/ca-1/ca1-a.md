# ca1-a: Voice data base

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** L | **Status:** Code written, not tested on latest `main`

## Goal

Voice data base

## Design

- **Built:** tables `voice_settings`, `voice_lines`, `voice_agent_profiles`, `voice_calls`, `voice_call_turns`, `voice_call_events`, `voice_call_metrics`, `voice_call_recordings`; state machine `src/lib/voice/state.ts` (pure function, like `nextCallState`); permissions `voice.use`, `voice.settings`, `voice.review`; plan feature and limits; storage key helper beside `callRecordingKey`.
- **Areas:** `prisma/`, `src/lib/voice/`, `src/lib/auth/permissions.ts`, `src/lib/billing/entitlements-catalogue.ts`, `src/lib/storage/policy.ts`.
- **Migration:** yes. **Switch:** `VOICE_AGENT_ENABLED` (and `NEXT_PUBLIC_` copy).
- **Tests:** row-level security sweep lists all eight tables; a second workspace cannot read or write any row; state machine table test; plan gate refuses without the feature.
- **Done when:** tests pass and the migration lint is clean.

## Done, with proof

Code written and pushed on `d/feat/ai-calling-agent-ca1`, commit 85ddf01b. Tests on this commit: not checked.

## Left

Merge `main` into the branch, compare the code with Design, run all checks, review, and prove "Done when".

## Decisions

None yet.

## Next step

Bring `main` into `d/feat/ai-calling-agent-ca1` and fix the conflicts.
