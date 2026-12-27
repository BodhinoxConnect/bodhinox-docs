# ca3-c: Outbound dialling

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** L | **Status:** In progress

## Goal

Outbound dialling

## Design

- **Built:** `voice_call_requests`; job `voice.dial`; `dispatchOnce` with `NotDispatchedError` from the adapter; one live call per contact (partial unique index across channels); retry ladder; answering-machine detection; unclear results to needs-review kind `voice_dial`; read-only lookup job; `assertOutboundAllowed`; pause switch.
- **Migration:** yes. **Switch:** `VOICE_OUTBOUND_ENABLED`.
- **Tests:** worker killed after the request was sent gives one review item and no second dial; job retried ten times dials once; busy follows the ladder and stops at the cap; two requests for one contact give one live call; pause switch stops a queued dial.

## Done, with proof

All on this laptop only. Typecheck and lint of the joined branch: not run yet.

- Design: written and read through (27 December 2026).
- Job 1, tables: febbf8bd9, 6ea4051c1. 15 table tests pass; reviewed.
- Job 2, gate and switches: 50a5738c0, review fixes 85c59cb4f. 49 unit and 86 database tests pass.
- Job 3, LiveKit and internal API: 96b4ab9c0, joined in 432ea50c2. Reviewed; review fixes in progress.
- Job 6, voice service: 1a240a376, 3e32f7d11 (answering machines), 69160540a, 29087e6ef. 1,284 tests pass, 1 waits for the contract change of job 3. Reviewed. Real calls, Sarvam's judgement of machines, native readers: not checked.

## Left

Review fixes of job 3; then 4 the dial, 5 proof and lookup, 7 erasure and retention, 8 review list and texts, 9 documents and the whole check.

## Decisions

- Until the second half of ca3-d no customer can be dialled: no role of the app may create a request, the rules function refuses everything, the switch is off, and no line has an outbound trunk.
- One live call per phone number, not per contact, so merging contacts keeps working.
- An unclear dial always goes to a person. A missing record never counts as "not dialled".

## Next step

Finish job 3's fixes on `d/feat/ai-calling-agent-ca3-c`, merge `-ca3-c-service` into it, typecheck and lint, then job 4.
