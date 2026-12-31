# Wave 55

**Status:** Live since 31 December 2026. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v3.3-e](v3.3-e.md) | Post calendar, and the auto DM attached before publishing | M | Live, 31 December 2026 | [380](https://github.com/BodhinoxConnect/bodhinox_chat/pull/380), main 2510a60df, live 15:32 |
| [v3.4-a](v3.4-a.md) | Hot-lead alerts, routing and scoring rules | M | Live, 31 December 2026 | [380](https://github.com/BodhinoxConnect/bodhinox_chat/pull/380), main 2510a60df, live 15:32 |

## Plan

- **Needs first:** v3.3-e after waves 53 and 54. v3.4-a after waves 43 and 51 (same files); v3.0-d is done, but its switch must be on.
- **Side by side:** Both features side by side, and beside wave 56.
- **Workers:** guardian: migrations, binding, first comment, review of `lifecycle.ts`. Builder: calendar routes, scoring, alert, routing. Maker: screens and texts. Tester: tests.
- **Migration date:** 20270420; v3.3-e uses 10xxxx, v3.4-a uses 20xxxx. Check it against `main` again before the merge.
- **Owner supplies:** One real scheduled post and a second person to comment on it. Four decisions, in the feature pages.

**Files shared with other work:**

- `src/lib/instagram/` (graph, jobs, wizards): after waves 53 and 54.
- `src/lib/inbox/routing.ts`, `lifecycle.ts`: after wave 43.
- `src/lib/notifications/emit.ts`: after wave 51.
- AI features panel: also wave 56 (v3.4-c). Merge v3.4-a first.

## Decisions

26 December 2026, planning:

- The auto DM depends on Meta using the same id for the published post and its comments. UNVERIFIED: check it with one real post before building the binding.
- Scoring points are added by our code, not by the AI model.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Owner, 30 December 2026: build it. It starts on the branch of the wave before it, without waiting for a merge. The older note:

Building waits for the owner's go. After wave 54 has published one real post: compare the two ids, then start v3.3-e.
