# ca5-a: Flow node `ai_call` with a new capability

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-5](WAVE.md) | **Size:** L | **Status:** Not started

## Goal

Flow node `ai_call` with a new capability

## Design

- **What is built:** Flow node `ai_call` with a new capability, validation, engine case that waits for `voice.call.completed` like `book_appointment` waits; timeout branch
- **Areas:** Flow engine files, `node-registry.ts`, builder UI
- **Migration:** Small
- **Switch:** `VOICE_FLOW_STEP_ENABLED`
- **Tests:** Flow resumes once per call; publish refused when no line or balance; replay of the event does not branch twice

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
