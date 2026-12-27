# ca3-d: Compliance gate

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** M | **Status:** First half pushed; second half with outgoing calls

## Goal

Compliance gate

## Design

- **Built:** `src/lib/voice/compliance/*`: one function that every dial must pass, returning a reason code; purpose; proof windows; consent events with channel `voice`; `voice_dnc_entries` (tenant and platform); opt-out phrases per language and key 9 in the service; quiet hours (reusing the send-window helpers and wave 34's quiet hours); attempt caps; abandoned and silent call monitor; `voice_complaints` and automatic pause; terms acceptance; regulated-sector question.
- **Migration:** yes (consent channel CHECK, `NOT VALID`). **Switch:** part of `VOICE_OUTBOUND_ENABLED`.
- **Tests:** each rule refuses with its code; the gate can only stop a call, never start one; opt-out in a call cancels all waiting requests for that contact; a WhatsApp marketing opt-out does not block a service call but a do-not-call entry does.

## Done, with proof

First half pushed: d8c0693ac on `d/feat/ai-calling-agent-ca3-d1`, level with `main` 8da85562c. Full run on it: typecheck, lint, build, 6,620 database tests, 36 load tests, 24,493 unit tests (one time-out passes alone), 1,188 voice service tests; browser: 22 files, 89 pass, one contact-list test timed out and passes three times alone. Real calls and native readers: not checked.

- Job 1, database: 5580d2cc2. 14 database test files (256 tests), 84 unit tests and typecheck pass. Second review: nothing serious; its two small points are fixed in e971b5d5d on `-ca3-d1-tables` (67 database tests, with both kinds of table owner).
- Job 2, opt-out in the call, app side: fd69dc284. 305 database tests in 13 files, 285 unit tests, typecheck and lint pass. Second review: nothing serious; the phrase rules were improved and rechecked, final in c4b6857cf on `-ca3-d1-phrases` (229 unit tests; 179 of 191 clear wishes found, 29 of 152 other sentences wrongly matched). They stay as they are until a native reader and real calls. Native readers of the Hindi and Telugu phrases, and the real voice service against the app: not checked.
- Job 3, the list, erasure and keeping time: 4ab13f20b and 3163771cf. 227 database tests after the last code change, 1,890 unit tests, typecheck and lint pass. Second review: nothing serious; its small points are fixed in ea0f963a9 (216 database tests, 2,496 unit tests) and rechecked.
- Jobs 4 and 5, opt-out by voice and by key 9 in the voice service: 2bcdc4daa, 5e9926cc3, b1343c168, 00f349a3c on `-ca3-d1-service`. 1,188 tests, ruff and mypy pass. Reviewed, fixed and rechecked. A real phone: not checked.
- Job 6, terms and sector question: 9a86c6f39 on `-ca3-d1-terms`. Its database tests, 2,013 unit tests, typecheck and build pass. Second review is done; its points are fixed in b1f60f7c7 on `-ca3-d1-terms-fix` (216 database tests; all 24,331 unit tests pass, one time-out only on a repeat). Rechecked; its last point is fixed in 495fd0193 (all line and terms database tests, lint and typecheck pass). The browser test of the number form fails until job 9 adds the sector question.
- Job 7, complaints of the workspace: 5eee1ea20 on `-ca3-d1-terms`. 102 database tests (one mistake in a new test fixed, its file repeated 5 times), 5,476 unit tests, typecheck and lint pass. Second review: nothing serious; its points are being fixed with job 3.
- Job 8, complaints for our staff, server side: bf334cb5a on `-ca3-d1-staff`. 89 database tests, 82 with the other kind of table owner, unit tests of the touched areas, typecheck and lint pass. Second review: nothing serious; its points are fixed in 7a6c2bdaa and rechecked.
- Job 9, customer screens: 4d1344fa6. Two browser test files (10 tests), 274 unit tests of the calling screens, typecheck and lint pass. Second review: nothing serious; its points are fixed in 61bbfe660 (537 component and language tests). Browser tests after that: in the full run.
- Job 10, tab Complaints in the console: 57be0bb68 on `-ca3-d1-staff`. 116 unit tests of the console, typecheck and lint pass; recorded, closed and taken off the list in a real browser, wide and narrow. Second review: nothing serious; wording fixed in 61bbfe660.
- Job 11, languages and documents: 644eee71a (Spanish, Portuguese, Korean, Hindi; 255 language tests pass; native readers: not checked) and ebed71374.
- Review of the whole feature at 6b675833c: nothing serious; 350 database tests pass. Its small points are fixed in e40b9f39b: a complaint can now also be recorded for a call with a hidden number.
- Voice service on the joined branch: 1,188 tests, ruff and mypy pass.

## Left

First half, for calls in, on `d/feat/ai-calling-agent-ca3-d1` (this laptop only, starts from ca3-b d308bb0a8): 1 database; 2 opt-out in the call, app side; 3 list, erasure and keeping time; 4 opt-out by voice in the voice service; 5 opt-out by key 9; 6 terms and sector question; 7 complaints of the workspace; 8 complaints for our staff; 9 customer screens; 10 console; 11 languages and documents.

All built, tested and pushed. Left: the pull request.

Second half, for outgoing calls, on `d/feat/ai-calling-agent-ca3-d2` (this laptop only, starts from ca3-c bf8546451), designed on 27 December 2026: 1 database, built: 532051ac8 (123 new and changed, 426 connected database tests, 98 with a plain table owner, 88 unit tests, typecheck and eslint pass), second review: nothing serious, four small points noted for later jobs; being built now: 2 the rules; 3 do-not-call list for calls out, also for all workspaces; 4 trunk check and consent for our own test call; 5 wiring and texts; 6 console; 7 documents; 8 whole check.

## Decisions

- The do-not-call list is kept by phone number, so it also covers callers who are no contact.
- Somebody on the list who calls in is still answered.
- WhatsApp opt-out and do-not-call are two separate wishes.
- The rules for calls out can only stop a call. No source of consent counts for a customer until the owner approves one, so the second half calls no customer.
- A line of a customer cannot go live before the calling terms are accepted. The text comes from the owner.

## Next step

Pull request of the first half (waits for the GitHub sign-in). Second half: finish and review jobs 2, 3 and 4, then job 5 joins them.
