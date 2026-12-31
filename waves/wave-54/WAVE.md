# Wave 54

**Status:** Live since 31 December 2026. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v3.3-d](v3.3-d.md) | Create and schedule Instagram posts, reels and stories | L | Live, 31 December 2026 | [373](https://github.com/BodhinoxConnect/bodhinox_chat/pull/373), main 2510a60df, live 15:32 |

## Plan

- **Needs first:** v3.3-c merged. Merge pull request 287 first. Meta approval for publishing before the switch goes on.
- **Side by side:** Alone in its wave. Build beside wave 53; merge wave 53 first.
- **Workers:** guardian: migrations, logins, publishing, upload, review. Builder: Graph calls and routes. Maker: screens and texts. Tester: extra tests.
- **Migration date:** 20270419, three files. Check it against `main` again before the merge.
- **Owner supplies:** Meta App Review for content publishing with a screen recording, business verification, a test account that may publish real posts. Start this early.

**Files shared with other work:**

- `src/lib/instagram/graph.ts`: pull request 287, then wave 55.
- `src/lib/instagram/unified-login.ts`, `connection.ts`: after waves 43 and 52.
- `src/lib/needs-review/review.ts`, `src/lib/jobs/queue.ts`, `lanes.ts`: then wave 55.
- Notification type check: also v3.4-a in wave 55. The later one keeps every value of the earlier one.

## Decisions

26 December 2026, planning:

- Connected Instagram accounts must connect again once: no login asks for the publishing permission today.
- The daily limit is read from Meta, because its pages name two different numbers.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Owner, 30 December 2026: build it. It starts on the branch of the wave before it, without waiting for a merge. The older note:

Building waits for the owner's go. Owner: start the App Review. After wave 52 is merged: branch `a/feat/instagram-publishing`.
