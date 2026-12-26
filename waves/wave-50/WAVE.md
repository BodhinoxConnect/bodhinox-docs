# Wave 50

**Status:** Merged as bc97b00bb on 26 December 2026, switch off; waiting for Railway. Branch `a/feat/custom-roles`. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v3.2-a](v3.2-a.md) | Custom roles, foundation | L | Merged, switch off | bc97b00bb |

## Plan

- **Needs first:** v3.2-c (done). Nothing else.
- **Side by side:** Wave 40 can be built beside it. Merge wave 50 first.
- **Workers:** guardian builds A, B and C, a second guardian reviews. Builder: browser access. Maker: texts. Tester: extra tests.
- **Migration date:** 20270410, five files. Check it against `main` again before the merge.
- **Owner supplies:** Nothing to supply. Three decisions, in the feature page.

**Files shared with other work:**

- `src/lib/inbox/inbox-scope.ts`: also wave 51 and wave 43, both later.
- `src/lib/auth/session.ts` and `permissions.ts`: also wave 51, later. Wave 41 (v2.3-c) works on sign-in: build it after this wave is merged.
- Pull request 271 (phone app) decides features by role. If it is merged first, this wave updates its route.
- System D: the calling branch adds routes of its own. Whichever merges second adds them to the path table.

## Decisions

26 December 2026, planning:

- Rights are set per area of the app (16 areas), checked in one place. The older "one rank lower" rule alone would still let a restricted admin read chats.
- After this wave every new route in any wave must have an area in `src/lib/auth/route-areas.ts`; the inventory test fails without it.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Check on Railway that web and worker are SUCCESS on bc97b00bb. The switch goes on only with v3.2-b (wave 51).
