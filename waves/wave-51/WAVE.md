# Wave 51

**Status:** v3.2-e in progress, v3.2-b starts when wave 50's review fixes are done. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v3.2-b](v3.2-b.md) | Team leads, billing admin, and the roles screen | M | Not started | - |
| [v3.2-e](v3.2-e.md) | Public API additions | M | In progress | - |

## Plan

- **Needs first:** Wave 50 merged. v3.2-e does not need the roles themselves, but changes the same folder.
- **Side by side:** The two features can be built side by side. Wave 40 may still be in work beside it.
- **Workers:** guardian: visibility, billing admin, bulk job, media. Builder: screens, lists and segments. Maker: texts and documents. Tester: extra tests.
- **Migration date:** 20270411; v3.2-b uses 10xxxx, v3.2-e uses 20xxxx. Check it against `main` again before the merge.
- **Owner supplies:** Nothing to supply. Five decisions, in the feature pages.

**Files shared with other work:**

- `src/lib/inbox/inbox-scope.ts`: wave 50 before, wave 43 after.
- `src/lib/notifications/emit.ts`: also wave 55 (v3.4-a), later.
- `src/lib/analytics/queries.ts`, `insights.ts`: also wave 43, later.
- `src/lib/jobs/data-retention.ts`: also waves 40, 41, 42, 54 and pull request 272.
- `src/types/index.ts`: also wave 41.

## Decisions

26 December 2026, planning:

- A third chat setting, "Only their own chats", is added: without it a team lead has no more power than any agent today. The owner still has to agree.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Building waits for the owner's go. After wave 50 is merged: start both features, v3.2-b first in the merge.
