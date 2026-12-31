# Wave 53

**Status:** Live since 31 December 2026. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v3.3-b](v3.3-b.md) | Default DM reply options, follow gate memory, time and link checks | S | Live, 31 December 2026 | [377](https://github.com/BodhinoxConnect/bodhinox_chat/pull/377), main 2510a60df, live 15:32 |
| [v3.4-b](v3.4-b.md) | AI tidies contact details: removes tags, and reads call transcripts | S | Live, 31 December 2026 | [377](https://github.com/BodhinoxConnect/bodhinox_chat/pull/377), main 2510a60df, live 15:32 |

## Plan

- **Needs first:** v3.3-b after v3.3-a and pull request 287. v3.4-b depends on nothing.
- **Side by side:** Both features side by side, and beside wave 54.
- **Workers:** guardian: migrations and customer data. Builder: replies, follow gate, tag removal, call job. Maker: screens and texts. Tester: tests.
- **Migration date:** 20270418; v3.3-b uses 10xxxx, v3.4-b uses 20xxxx. Check it against `main` again before the merge.
- **Owner supplies:** A test Instagram account and a second person to follow and unfollow. Three decisions, in the feature pages.

**Files shared with other work:**

- Flow engine: last of the planned waves.
- `src/lib/instagram/profile.ts`: pull request 287.
- `src/lib/instagram/wizards.ts`, `wizard-form.ts`, `config.ts`: then waves 54 and 55.
- AI features panel: also waves 55 and 56. Contact profile screen: also wave 56.

## Decisions

26 December 2026, planning:

- v3.4-b reads WhatsApp call recordings only. Transcripts of the AI calling agent (System D) are left out.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Owner, 30 December 2026: build it. It starts on the branch of the wave before it, without waiting for a merge. The older note:

Building waits for the owner's go. After wave 52 is merged: start both features.
