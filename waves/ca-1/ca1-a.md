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

Code written on `d/feat/ai-calling-agent-ca1`.

Follow-ups from the design comparison built and reviewed by a second worker on 26 December 2026, commits 333cde5a and 4775c007; main d0058e65 merged in 0b98db91. Passed on the final code: unit tests (22,941), type check, lint, voice, privacy and tenancy database tests, voice service checks in Linux (604 tests). All AI calling browser tests passed (two on the second try). Pushed on 26 December 2026: 2fb310af on `d/feat/ai-calling-agent-ca1`, 0 commits behind `main` b71255ca. Passed on exactly this code: type check, lint, production build, unit tests (22,982; one needed a rerun without the 6 GB memory setting, which breaks its memory-limit check), full database tests (5,856). Browser tests ran on the code just before the last merge with `main` (0b98db91): all passed, 23 only on a second try or rerun; not run again on 2fb310af. A real phone call: not checked.

## Left

Before recordings are relied on: a staging check that the storage refuses a wrong length, a wrong checksum and a second upload (needs the owner). Then a live call and "Done when".

## Decisions

None yet.

## Next step

Code part is done. The live part waits for the owner's accounts: [HANDOFF.md](HANDOFF.md), Part 3, CA-1.
