# ca3-c: Outbound dialling

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** L | **Status:** Code done, pushed, waits for merge

## Goal

Outbound dialling

## Design

- **Built:** `voice_call_requests`; job `voice.dial`; `dispatchOnce` with `NotDispatchedError` from the adapter; one live call per contact (partial unique index across channels); retry ladder; answering-machine detection; unclear results to needs-review kind `voice_dial`; read-only lookup job; `assertOutboundAllowed`; pause switch.
- **Migration:** yes. **Switch:** `VOICE_OUTBOUND_ENABLED`.
- **Tests:** worker killed after the request was sent gives one review item and no second dial; job retried ten times dials once; busy follows the ladder and stops at the cap; two requests for one contact give one live call; pause switch stops a queued dial.

## Done, with proof

Pushed on 30 December 2026: `d/feat/ai-calling-agent-ca3-c` at caf6ead69, level with `main` 8da85562c. Joined branch 74475ed3a: typecheck, lint and all 1,289 voice service tests pass.

- Design: written and read through (27 December 2026).
- Job 1, tables: febbf8bd9, 6ea4051c1. 15 table tests pass; reviewed.
- Job 2, gate and switches: 50a5738c0, review fixes 85c59cb4f. 49 unit and 86 database tests pass.
- Job 3, LiveKit and internal API: 96b4ab9c0, review fixes 2bf91bcf9. 224 unit and 275 database tests of the parts it touches pass. Reviewed.
- Job 4, the dial: 8cc527965. 46 tests of its own, 526 connected database tests and 1,710 unit tests pass; typecheck passes. Reviewed: one call gave at most one dial in every crash and race tried. Review fixes for jobs 4, 7 and 8: 86d1fafbe, 1,707 database tests, typecheck and eslint pass; second look done: all findings closed, WhatsApp sending unchanged, four small points closed in 9f6659b46.
- Job 7, erasure, retention and merging: 17a114b95 on `d/feat/ai-calling-agent-ca3-c-erasure`. Its own and the connected database tests, 53 unit tests, typecheck and eslint pass. Reviewed, fixes in 86d1fafbe.
- Job 8, review list and texts: 45339f886 on `d/feat/ai-calling-agent-ca3-c-list`. 91 database tests, typecheck and eslint pass. Texts in es, pt, ko and hi: e09180347, 358 unit and language tests pass; native readers: not checked. Reviewed, fixes in 86d1fafbe. In a browser: its new test passes (caf6ead69), computer and phone, light and dark.
- Jobs 7 and 8 joined into `d/feat/ai-calling-agent-ca3-c`: 838e8bdd8, with all translations d482d1624. 1,151 unit and language tests of the parts it touches pass.
- Job 5, proof from Plivo's record and lookup: 0ac9abe4c, 9f6659b46 (with the four small points of the second look). 398 database tests on a new database, typecheck and eslint pass. Reviewed, fixes in 6b768b160 (every connected database test, 2,374 unit and document tests, typecheck and eslint pass, a few on a repeat); rechecked: nothing serious; its two small points fixed in bf8546451 (177 database tests, 99 unit tests, typecheck and eslint pass; each rule removed on purpose is noticed). Plivo's real answers: not checked.
- Job 9, documents and switches: f45c2bed8. 56 tests of the lists pass.
- Job 6, voice service: 1a240a376, 3e32f7d11 (answering machines), 69160540a, 29087e6ef. Reviewed. All 1,296 tests, lint, format and types pass on f45c2bed8. Real calls, Sarvam's judgement of machines, native readers: not checked.

## Left

Pull request (waits for the GitHub sign-in). Whole check: typecheck, lint, build, 6,849 database tests and 36 load tests pass on bf8546451; 4 of 24,621 unit tests failed because of an outdated stand-in in one test file, fixed in 91f0ca502, that file passes. Browser tests, 24 files: 90 passed, 2 Arabic screen tests passed on the second try, 1 contact list test failed; it and the Arabic tests were then run alone twice and passed (the Arabic desktop one once more on a second try). Real calls: not checked.

## Decisions

- Until the second half of ca3-d no customer can be dialled: no role of the app may create a request, the rules function refuses everything, the switch is off, and no line has an outbound trunk.
- One live call per phone number, not per contact, so merging contacts keeps working.
- An unclear dial always goes to a person. A missing record never counts as "not dialled".

First test call by us: with a separate test workspace of ours that goes the customer way (own sub-account, accepted application, number). Our own line without a sub-account is refused by the gate.

## Next step

The calling rules, [ca3-d](ca3-d.md).
