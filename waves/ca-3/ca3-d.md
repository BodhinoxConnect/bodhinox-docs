# ca3-d: Compliance gate

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** M | **Status:** First half in progress

## Goal

Compliance gate

## Design

- **Built:** `src/lib/voice/compliance/*`: one function that every dial must pass, returning a reason code; purpose; proof windows; consent events with channel `voice`; `voice_dnc_entries` (tenant and platform); opt-out phrases per language and key 9 in the service; quiet hours (reusing the send-window helpers and wave 34's quiet hours); attempt caps; abandoned and silent call monitor; `voice_complaints` and automatic pause; terms acceptance; regulated-sector question.
- **Migration:** yes (consent channel CHECK, `NOT VALID`). **Switch:** part of `VOICE_OUTBOUND_ENABLED`.
- **Tests:** each rule refuses with its code; the gate can only stop a call, never start one; opt-out in a call cancels all waiting requests for that contact; a WhatsApp marketing opt-out does not block a service call but a do-not-call entry does.

## Done, with proof

Nothing yet.

## Left

First half, for calls in, on `d/feat/ai-calling-agent-ca3-d1` (this laptop only, starts from ca3-b d308bb0a8): 1 database; 2 opt-out in the call, app side; 3 list, erasure and keeping time; 4 opt-out by voice in the voice service; 5 opt-out by key 9; 6 terms and sector question; 7 complaints of the workspace; 8 complaints for our staff; 9 customer screens; 10 console; 11 languages and documents.

Second half, with outgoing calls: the gate that every dial must pass.

## Decisions

- The do-not-call list is kept by phone number, so it also covers callers who are no contact.
- Somebody on the list who calls in is still answered.
- WhatsApp opt-out and do-not-call are two separate wishes.
- A line of a customer cannot go live before the calling terms are accepted. The text comes from the owner.

## Next step

Job 1, database.
