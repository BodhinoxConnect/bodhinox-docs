# ca3-a: Wallet and metering

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** L | **Status:** Code done and pushed, waits for merge

## Goal

Wallet and metering

## Design

- **Built:** `voice_wallets`, `voice_wallet_ledger` (append-only, paise, once-only key per entry), `voice_rate_cards`; metric `voice_seconds` in the usage ledger; hold before dial or answer, settle at the end, release on failure; caps; top-up through the existing Razorpay add-on checkout; invoice lines with GST; low-balance alerts; trust limits per tenant in platform admin.
- **Migration:** yes. **Switch:** `VOICE_WALLET_ENABLED`.
- **Tests:** two calls at once cannot spend the same rupee; settle twice charges once; a crash between hold and settle is swept and released; balance never negative; cap stops the next call; top-up webhook twice credits once.
- **Done when:** tests pass, and seven days of shadow metering in CA-1 match Plivo's and Sarvam's bills within 3%.

## Done, with proof

- Design checked against the CA-2 code (dab7661f7), 26 December 2026. Kept on System D's laptop.
- Job 1, database: ba3c5d355, 68407dfc2 (this laptop only). Wallet tests 23 of 23, tenant isolation sweep 46 of 46, typecheck passes. Full tests still to come.
- Job 2, hold and settling: 859926ac3, 072dd9d27 (this laptop only). 34 of 34 new database tests, 16 existing database test files and 283 unit tests pass. Full tests still to come.
- Job 3, top-up: 90e63021e, ec726c161 (this laptop only). 20 of 20 new database tests, the existing billing tests and the typecheck pass, with a stand-in for the payment company. Real payments not checked.
- Review remarks on jobs 1 to 3 worked in: d66cb624a, 3ccf5e215, 5aa4ecd9b (this laptop only). Wallet tests 24 of 24, top-up 22 of 22, settling 36 of 36, tenant isolation 46 of 46, typecheck pass. Rechecked by the reviewer: nothing left to fix.
- Job 4, staff console: 8e0472a66, 841f57e39 (this laptop only). 6 of 6 new database tests, 566 unit and screen tests, typecheck pass. Three of the screen tests pass only with the new texts, which job 5 adds. Second review done, remarks worked in: 1d55f15f3 (wallet tests 32 of 32, console 6 of 6, top-up 23 of 23, settling 36 of 36, tenant isolation 46 of 46). Recheck done, remarks worked in: 4538f94f9, b6d8c2679.
- Job 5, customer screens, notices: c9957716a, f27b6cf1b, 23c316781, 43dd6daa8 (this laptop only). View 7 of 7, notices 6 of 6, settling 36 of 36, 6 browser tests (one on its second try), typecheck pass. Customer texts in all 17 languages; the new staff texts in 13. Second review done, no blockers, remarks worked in: 9e3fa1a87, 8c3536dec.
- Job 6, documents: 5b1db47a6, 25ba060ed.
- Full tests on 649358b1e, 26 December 2026: typecheck, lint and build pass; 6,202 database tests; 36 load tests (11 skipped); 24,108 unit tests, 1 time-out that passes alone; 79 browser tests in 20 files, 1 failure in unchanged contacts code that passes twice alone. Not run: the rest of the browser suite.
- Pushed: 649358b1e on `d/feat/ai-calling-agent-ca3-a`. It contains CA-2 9dc3a57b7 and `main` 8da85562c.

## Left

- Open the pull request (waits for the GitHub sign-in). Merge after CA-2.
- The seven days of shadow metering, which need real calls.

## Decisions

- The balance is stored, and the database refuses a balance below zero. Only a new row in the append-only ledger changes it.
- The whole longest call is held before the call is answered, so a balance never ends during a call. A low balance makes the call shorter; below 2 minutes it is refused.
- A call is charged once, in a job, after the phone company confirms it, by the smaller of the two lengths. Never charged: browser tests, unanswered calls, failures on our side, calls that are not confirmed.
- Top-up is a one-time payment order in the existing payment window, not an add-on: an add-on is billed later, so it would be credit. Only the signed webhook credits it.
- Free credit is never paid out in cash: paid money counts as spent first (System D default, the owner can change it).
- Shadow metering needs no table; it is a report from stored rows. `voice_seconds` in the usage ledger is left out, because `voice_calls` has it.
- Without a price, or with the switch off, calls behave as today and nothing is charged. No price is written in code or documents.

## Not checked

Real payment events, what a refused caller hears, real call lengths, and the match with the bills within 3%.

## Next step

- Jobs 1 to 3 had their second review on 26 December 2026; its remarks are worked in and rechecked. Runbook: a part refund before the credit needs a credit by staff.
- Job 4 was reviewed on 26 December 2026; all remarks are worked in (last: 4538f94f9), last recheck done, English wording final (b6d8c2679). Job 5 was reviewed on 26 December 2026: no blockers, remarks worked in (9e3fa1a87, 8c3536dec), rechecked, last points in 649358b1e. Staff texts are in all 13 console languages, not read by native speakers (Arabic, German, French and Chinese show the staff console in English on `main` too). Next: open the pull request, then the owner merges.
