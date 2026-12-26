# ca3-b: Line onboarding

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** L | **Status:** Code done, tested and pushed; waits for merge

## Goal

Line onboarding

## Design

- **Built:** `voice_provider_accounts`; adapter `src/lib/voice/telephony/plivo.ts` behind an interface (Vobiz later); sub-account per workspace; KYC steps and state; number search and rent; LiveKit trunk per number; AI-calling declaration state that only platform admin can set; Numbers screen; number rent in the ledger.
- **Migration:** yes. **Switch:** `VOICE_LINES_ENABLED`.
- **Tests:** a workspace cannot see or use another's sub-account or number; credentials are encrypted and never returned by any browser API; outbound refused while KYC or the declaration is missing.
- **To confirm before switch-on:** the India media choice in section 4.1, Plivo's sub-account KYC API, how the declaration under Regulation 4 is filed and confirmed, limits per sub-account.

## Done, with proof

- Design checked against the ca3-a code (649358b1e), 26 December 2026. Kept on System D's laptop.
- Job 1, database: 9bbc49d0b (this laptop only). 24 of 24 new database tests, tenant isolation 46 of 46, wallet 35 of 35, 486 other calling database tests, 1,902 unit tests and the typecheck pass, also with a database owner without special rights. Second review by reading before the test run, remarks worked in. Full tests still to come.
- The switch `VOICE_LINES_ENABLED`: 9db6c63bc (this laptop only).
- Job 2, provider link and check job: 138d2f027. 24 database tests and 389 unit tests pass; second review done, nothing left.
- Job 5, what a caller gets when no AI agent can answer: ac3132648. 427 database tests and 1,339 unit tests passed on 05c9e43c8; after the last fix the 85 database and 82 unit tests of the changed part pass. Second review done, its last small improvement is in 622d4f642.
- Job 7, customer routes: b22c7a508. 66 database tests, 1,889 unit tests and 94 route tests pass; second review done, nothing left.
- Job 6, fallback in the voice service: b442cd33a. 1,096 tests, ruff and mypy pass. Second review done, nothing left. Real calls: not checked.
- Job 9, staff console: bd94f0bd6, with Spanish, Portuguese, Korean and Hindi. 13 database tests and 141 screen and language tests pass. Second review and recheck done, nothing left. Opened in a real browser with the joined code, wide and phone size: request, link and dialogs work, focus goes to the result, nothing scrolls sideways.
- Job 8, customer screens: 9a57629ab, with Spanish, Portuguese, Korean and Hindi. 240 component tests and 5 of 5 new browser tests pass. Second review and recheck done, nothing left.
- Job 4, number rent: a58fb1f6d. 28 new database tests, 484 database tests of the parts around it and 2,679 unit tests pass. Second review done: no double charge, no negative balance and no deadlock in 40 rounds of parallel runs; its remarks are worked in (9feb2b41f): 507 tests on the real database and 2,418 unit and language tests pass. Recheck done, nothing left (2d7b442c9).
- Job 3, operator steps and the gate for outgoing calls: 3005a7058. Second review done and its remarks worked in; every step that brings a number into use is refused for a workspace that is being deleted. 290 database tests and 1,537 unit tests pass. Recheck done: 623 tests, nothing left.
- Job 10, closing, purge and documents: ac52598ed. Second review done and its remarks worked in: exactly one staff task per number after a deletion. 1,021 database tests and 2,290 unit tests pass (one old test text was corrected and passes on a repeat). Recheck done, its last remark is in 49bc6ab65.
- All ten jobs are joined: 49bc6ab65, on this laptop only. Typecheck passes. Database, browser and full tests of the joined code: not run yet. Review of the whole feature: nothing serious; its remarks are worked in, checked a second time and joined: d308bb0a8. New: a staff task when a customer wants to give a number back or takes back an approved request, a rule for months that are unpaid when a workspace is being deleted, and one test over the whole life of a number. Voice service on the joined code: 1,096 tests, ruff and mypy pass. Full tests of d308bb0a8, level with `main` 8da85562c: typecheck, lint, build pass; 6,479 database tests pass; 36 load tests pass (11 skipped); 24,316 unit tests pass and 3 that hit the time limit pass alone; 21 browser test files: 84 pass, 1 passed on the second try. Pushed.

## Left

The code is done. Left: the pull request (waits for the GitHub sign-in), and real numbers and calls, which need the accounts.

How it was built: ten jobs on `d/feat/ai-calling-agent-ca3-b` (starts from ca3-a): 1 database, 2 provider adapter and check job, 3 operator steps and outbound gate, 4 number rent, 5 fallback in the app, 6 fallback in the voice service, 7 customer routes, 8 customer screens, 9 console, 10 closing, purge and documents. Order: 1; then 2, 5, 7; 4 after 5; 3 after 2 and 4; 6 after 5; 8 after 7; 9 after 1; 10 last.

## Decisions

- Guided and by hand first: staff set up accounts, papers and numbers with the phone company. The app reads the state and refuses unsafe steps.
- No customer credentials and no papers are stored in the app. This replaces "credentials are encrypted" in Design.
- Every line has a fallback: a spoken message and a task for staff. Forwarding only to a number that staff have tested, never when the balance or a limit stops the call.
- Number rent comes only from free money in the ca3-a ledger, once per line and month. No price means no rent. A number is never given back automatically.
- Only a super admin can record the AI calling declaration.
- Late payment of the monthly price: once calls were stopped, the paid month starts 7 days before the payment. The customer pays for the days the line worked and does not lose most of a month.
- The monthly price is asked only when a price per minute is set too, because only then can a customer add money.

## Next step

Raise the pull request once GitHub is signed in; merge after ca3-a. No provider account exists yet, so all tests use a stand-in.
