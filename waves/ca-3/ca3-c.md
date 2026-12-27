# ca3-c: Outbound dialling

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** L | **Status:** Not started

## Goal

Outbound dialling

## Design

- **Built:** `voice_call_requests`; job `voice.dial`; `dispatchOnce` with `NotDispatchedError` from the adapter; one live call per contact (partial unique index across channels); retry ladder; answering-machine detection; unclear results to needs-review kind `voice_dial`; read-only lookup job; `assertOutboundAllowed`; pause switch.
- **Migration:** yes. **Switch:** `VOICE_OUTBOUND_ENABLED`.
- **Tests:** worker killed after the request was sent gives one review item and no second dial; job retried ten times dials once; busy follows the ladder and stops at the cap; two requests for one contact give one live call; pause switch stops a queued dial.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code, then start the branch. A detailed design is being written (27 December 2026).
