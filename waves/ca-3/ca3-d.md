# ca3-d: Compliance gate

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

Compliance gate

## Design

- **Built:** `src/lib/voice/compliance/*`: one function that every dial must pass, returning a reason code; purpose; proof windows; consent events with channel `voice`; `voice_dnc_entries` (tenant and platform); opt-out phrases per language and key 9 in the service; quiet hours (reusing the send-window helpers and wave 34's quiet hours); attempt caps; abandoned and silent call monitor; `voice_complaints` and automatic pause; terms acceptance; regulated-sector question.
- **Migration:** yes (consent channel CHECK, `NOT VALID`). **Switch:** part of `VOICE_OUTBOUND_ENABLED`.
- **Tests:** each rule refuses with its code; the gate can only stop a call, never start one; opt-out in a call cancels all waiting requests for that contact; a WhatsApp marketing opt-out does not block a service call but a do-not-call entry does.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
