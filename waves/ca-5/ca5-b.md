# ca5-b: Trigger "AI call finished (outcome)" and action `start_call`

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-5](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

Trigger "AI call finished (outcome)" and action `start_call`

## Design

- **What is built:** Trigger "AI call finished (outcome)" and action `start_call`
- **Areas:** `src/types/index.ts`, `automations/*`
- **Migration:** No
- **Switch:** `VOICE_AUTOMATION_ENABLED`
- **Tests:** Loop guard: a call-finished rule cannot start an endless chain; consent gate applies

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
