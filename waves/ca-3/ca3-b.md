# ca3-b: Line onboarding

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** L | **Status:** In progress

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
- Job 5, what a caller gets when no AI agent can answer: ac3132648. 427 database tests and 1,339 unit tests passed on 05c9e43c8; after the last fix the 85 database and 82 unit tests of the changed part pass. Second review done; one small improvement is being added.
- Job 7, customer routes: b22c7a508. 66 database tests, 1,889 unit tests and 94 route tests pass; second review done, nothing left.
- Jobs 1, 2, 5 and 7 are joined on the branch: c45555488, typecheck passes. All of this is on this laptop only.
- Job 6, fallback in the voice service: b442cd33a on a work branch. 1,096 tests, ruff and mypy pass. Second review done, nothing left. Not joined yet. Real calls: not checked.
- Job 9, staff console: 2fb4d9c2d on a work branch. 13 database tests pass; 4 unit tests wait for the translations. Second review done, fixes being made. Not opened in a browser yet.
- Job 8, customer screens: 3d2de22a3 on a work branch. 2,010 unit tests pass and 4 wait for the translations; 5 of 5 new browser tests, wallet 6 of 6, calls 12 and 1 on a second try. Second review running.

## Left

Ten jobs on `d/feat/ai-calling-agent-ca3-b` (starts from ca3-a): 1 database, 2 provider adapter and check job, 3 operator steps and outbound gate, 4 number rent, 5 fallback in the app, 6 fallback in the voice service, 7 customer routes, 8 customer screens, 9 console, 10 closing, purge and documents. Order: 1; then 2, 5, 7; 4 after 5; 3 after 2 and 4; 6 after 5; 8 after 7; 9 after 1; 10 last.

## Decisions

- Guided and by hand first: staff set up accounts, papers and numbers with the phone company. The app reads the state and refuses unsafe steps.
- No customer credentials and no papers are stored in the app. This replaces "credentials are encrypted" in Design.
- Every line has a fallback: a spoken message and a task for staff. Forwarding only to a number that staff have tested, never when the balance or a limit stops the call.
- Number rent comes only from free money in the ca3-a ledger, once per line and month. No price means no rent. A number is never given back automatically.
- Only a super admin can record the AI calling declaration.

## Next step

Job 4 (number rent) is being built; jobs 8 (customer screens) and 9 (staff console) are built and in review. Then jobs 3 and 10, translations, a review of the whole feature and the full tests. No provider account exists yet, so all tests use a stand-in.
