# Wave 52

**Status:** Live since 31 December 2026. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v3.3-a](v3.3-a.md) | Better comment keywords, and 5 public reply wordings | M | Live, 31 December 2026 | [376](https://github.com/BodhinoxConnect/bodhinox_chat/pull/376), main 2510a60df, live 15:32 |
| [v3.3-c](v3.3-c.md) | Connect several Instagram accounts in one go | S | Live, 31 December 2026 | [376](https://github.com/BodhinoxConnect/bodhinox_chat/pull/376), main 2510a60df, live 15:32 |

## Plan

- **Needs first:** v3.3-a after wave 44 (flow engine). v3.3-c after wave 43 (account connection).
- **Side by side:** The two features can be built side by side. If Meta delays waves 43 and 44, this wave can go first; the later wave then brings `main` in.
- **Workers:** guardian: public reply rotation, account connecting, migrations, review. Builder: matching and suggestions. Maker: screens and texts. Tester: extra tests.
- **Migration date:** 20270417, two files (v3.3-a); none for v3.3-c. Check it against `main` again before the merge.
- **Owner supplies:** A Facebook login that manages two test Instagram accounts, and a second person to comment.

**Files shared with other work:**

- Flow engine, `src/lib/instagram/wizard-form.ts`, `config.ts`: then wave 53 (v3.3-b).
- `src/lib/instagram/unified-login.ts`: after wave 43, then wave 54.
- `src/lib/instagram/process-webhook.ts`, `comment-catchup.ts`: then wave 55.

## Decisions

26 December 2026, planning:

- Public replies rotate through a small new table per Instagram account; the DM table cannot be shared.
- "Owner-set minimum" is read as the fewest wordings an automation must have. The owner should confirm.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Owner, 30 December 2026: build it. It starts on the branch of the wave before it, without waiting for a merge. The older note:

Building waits for the owner's go. After wave 44 is merged: start both features.
