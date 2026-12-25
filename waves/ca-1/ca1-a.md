# ca1-a: Voice data base

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-1](WAVE.md) | **Size:** L | **Status:** Code written, merged with `main`, checks part done

## Goal

Voice data base

## Design

- **Built:** tables `voice_settings`, `voice_lines`, `voice_agent_profiles`, `voice_calls`, `voice_call_turns`, `voice_call_events`, `voice_call_metrics`, `voice_call_recordings`; state machine `src/lib/voice/state.ts` (pure function, like `nextCallState`); permissions `voice.use`, `voice.settings`, `voice.review`; plan feature and limits; storage key helper beside `callRecordingKey`.
- **Areas:** `prisma/`, `src/lib/voice/`, `src/lib/auth/permissions.ts`, `src/lib/billing/entitlements-catalogue.ts`, `src/lib/storage/policy.ts`.
- **Migration:** yes. **Switch:** `VOICE_AGENT_ENABLED` (and `NEXT_PUBLIC_` copy).
- **Tests:** row-level security sweep lists all eight tables; a second workspace cannot read or write any row; state machine table test; plan gate refuses without the feature.
- **Done when:** tests pass and the migration lint is clean.

## Done, with proof

Code written and pushed on `d/feat/ai-calling-agent-ca1`, commit 85ddf01b. Merged with `main` f44955fb in 6341af64, not pushed yet. On the merge: unit tests (22,895), type check, lint, build and voice service tests (586) passed. Database tests running. Browser tests: not checked.

## Left

Comparison with Design is running. Then database and browser tests, review, and "Done when".

## Decisions

None yet.

## Next step

Finish the tests and push the merge. Then [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
