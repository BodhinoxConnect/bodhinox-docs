# ca4-c: Audience condition "last AI call outcome"

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-4](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

Audience condition "last AI call outcome"

## Design

- **What is built:** Audience condition "last AI call outcome"; follow-up rule per outcome through the existing send path
- **Areas:** `src/lib/audience/filter.ts`, `src/lib/voice/`
- **Migration:** Small
- **Switch:** Same
- **Tests:** Filter SQL per outcome; follow-up obeys consent and is sent once

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
