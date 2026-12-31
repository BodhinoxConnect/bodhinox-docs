# Wave 40

**Status:** Live since 31 December 2026. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v2.3-a](v2.3-a.md) | SMS foundation with India DLT details | L | Live, 31 December 2026 | [299](https://github.com/BodhinoxConnect/bodhinox_chat/pull/299), live 11:46 |

## Plan

- **Needs first:** The owner has chosen a provider. Code can start on test data; "done" needs a real account.
- **Side by side:** Build beside wave 50 or 51. Merge after wave 51, so the migration date stays the newest.
- **Workers:** guardian builds tables, keys, sending and reports, a second guardian reviews. Builder: settings screens. Maker: texts. See the feature page.
- **Migration date:** 20270412, four files. Check it against `main` again before the merge.
- **Owner supplies:** Provider account with SMS, DLT entity id, sender name, one approved template, a test phone.

**Files shared with other work:**

- Mostly new folders (`src/lib/sms/`).
- `src/lib/needs-review/review.ts`: also waves 42, 54, 55 and pull request 272.
- `src/lib/billing/entitlements-catalogue.ts`, `src/lib/runtime/staging-guard.ts`: also wave 43.
- `src/lib/jobs/data-retention.ts`: also waves 41, 42, 51, 54 and pull request 272.

## Decisions

26 December 2026, planning:

- First provider: Exotel (the recommended answer).
- No provider we compared documents a signature on its reports, so we sign each report address ourselves.
- Exotel's report format is UNVERIFIED until a real test account sends one.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Build the settings screens and texts on branch `a/feat/sms-foundation`. Owner: Exotel account and DLT registration.
