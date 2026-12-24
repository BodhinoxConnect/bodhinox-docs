# Wave 26

**Status:** Finished and merged
**Pull request:** [#236](https://github.com/BodhinoxConnect/bodhinox_chat/pull/236), merged 2026-12-19 as `7f0bf9a7`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v2.4-a | Run an automation again on old comments (7-day catch-up) | M | Done | [#236](https://github.com/BodhinoxConnect/bodhinox_chat/pull/236) `7f0bf9a7` |
| v2.4-e2 | Instagram post grid and link page analytics | M | Done | [#236](https://github.com/BodhinoxConnect/bodhinox_chat/pull/236) `7f0bf9a7` |
| v2.4-h | Account and audience insights | M | Done | [#236](https://github.com/BodhinoxConnect/bodhinox_chat/pull/236) `7f0bf9a7` |

## What was built

### v2.4-a: Run an automation again on old comments (7-day catch-up)
- **Closes:** cannot run a comment automation on older or missed comments; no preview of which comments would be caught.
- **Built:** For a live comment automation, "Run on recent comments": fetch comments of the chosen post(s) from the last 7 days through the Graph API, show a preview (count and a sample, no full export), then queue each matching comment through the SAME path as a live comment so the existing once-per-comment public reply and one private reply per comment rules apply.
- **Switch:** `IG_COMMENT_CATCHUP_ENABLED`.

### v2.4-e2: Instagram post grid and link page analytics
- **Closes:** no grid of Instagram posts; no clicks per link, history or revenue.
- **Built:** Grid of recent posts (cached, refreshed by a job, no token in the browser), each linking to a chosen link or product. Click tracking through a redirect that records link id and day counts only (no IP stored), plus revenue from orders that came from the page.
- **Switch:** `LINK_PAGE_V2_ENABLED`.

### v2.4-h: Account and audience insights
- **Closes:** no follower statistics (reach, gender, age, city, best time to post, growth).
- **Built:** Daily job reads Instagram account insights and stores daily figures; Insights screen gains an Account tab with growth, reach, audience breakdowns and best time to post. Degrade cleanly when Meta returns nothing (small accounts).
- **Switch:** `IG_INSIGHTS_ENABLED`.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
