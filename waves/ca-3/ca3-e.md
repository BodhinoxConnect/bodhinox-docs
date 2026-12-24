# ca3-e: Lead call-back and manual calls

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

Lead call-back and manual calls

## Design

- **Built:** rule "call new lead" for web forms, incoming hooks, Meta lead ads (wave 34), IndiaMART (wave 35) and a new `POST /api/v1/calls`; duplicate window; delay setting; "AI call" button on a contact; requests list.
- **Migration:** small. **Switch:** `VOICE_LEAD_CALLBACK_ENABLED`.
- **Tests:** the same lead twice gives one request; a lead outside calling hours waits for the next window; the API refuses without scope and when the switch is off.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
