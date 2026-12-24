# Wave 26 results (2026-12-19)

Bundle branch: `feat/wave-26` (pushed, head 1f0d8876). Built on `feat/wave-25` (PR 235, still open), so the wave PR is NOT opened yet: open it once PR 235 is merged into main (merge origin/main into feat/wave-26 first).
Batches, in merge order: v2.4-a (`feat/v2-4-a`), v2.4-e2 (`feat/v2-4-e2`), v2.4-h (`feat/v2-4-h`).
Migrations (no renames needed; all after wave 25's newest, 20270303300200): 20270304100000/100010/100020 (v2.4-a), 20270304200000_link_page_analytics (v2.4-e2), 20270304300000_instagram_insights_daily (v2.4-h).

## v2.4-a Run a comment automation on recent comments
- Switch: `IG_COMMENT_CATCHUP_ENABLED=true` (exactly) on Bodhinox-Web and Bodhinox-Worker, with `INSTAGRAM_ENABLED=true`; default off. Off: `commented_at` and `catchup_run_id` stay NULL, routes answer 503, menu item hidden, behaviour as before.
- Owner actions:
  - After deploy, run the railway.md checks for v2.4-a (FK validated, catch-up index valid).
  - To switch on: set the variable on web and worker, restart both, then test with a comment posted before the automation was turned on; it should get one DM.
- Limits:
  - Meta has not confirmed the 7-day private-reply window for old comments; a refused DM is marked rejected, an expired one expired, neither is resent.
  - Post-ownership check (any-post scope) reads Graph's owner field, falling back to username; not verified against a live multi-account Facebook-login token.
  - Nit not fixed: the menu item and preselected posts come from the editor draft, the server uses the published version; if they differ the server refuses (flow_not_eligible / invalid_request) and nothing is sent.
  - de/fr/zh/ar have no Flows.catchup keys and fall back to en.
  - For a catch-up, the repeat rule counts only comments something took as earlier.
  - graphify update not run in the batch worktree.

## v2.4-e2 Link page Instagram grid and click counts
- Switch: `LINK_PAGE_V2_ENABLED` (existing, default off; web and worker). The web form block also needs `WEB_FORMS_ENABLED`. Off: link page, its APIs and the worker unchanged.
- Owner actions:
  - None beyond the existing railway.md switch-on steps.
  - Wave PR body must say finding 2 was fixed with a trigger (`grid_account_changed` clears refreshed_at/error_code on account change), not the suggested app-role GRANT, so admins still cannot set refreshed_at.
- Limits:
  - Revenue attribution not built (master plan 10.1: counts only).
  - The 6-hourly sweep still queues a job for a workspace without the instagram feature; the job returns no_feature without calling Meta.
  - After an account switch, the admin card lists the old account's tiles until the new refresh replaces them (public page hides them).
  - Link page save and stats still need the 'storefront' plan feature (gap carried from v2.4-e1).
  - A post key (t-<id>) resolves for any cached tile and opens its stored Instagram link (needed for the fallback).

## v2.4-h Instagram account and audience insights
- Switch: `IG_INSIGHTS_ENABLED=true` (exactly) on Bodhinox-Web and Bodhinox-Worker, with `INSTAGRAM_ENABLED`; default off.
- Owner actions:
  - Update the master plan's v2.4-h section (DTO, change-list items 2, 6, 11, 13, 15) to drop "Best time to post" (cut under rule 10.1).
  - Before switching on: App Review must grant instagram_business_manage_insights (Instagram Login) and instagram_manage_insights + pages_read_engagement (Facebook Page login); add instagram_manage_insights to the Unified Login configuration in Meta.
  - After switching on, check on one live account that follower_demographics accepts timeframe=this_month and that the day mapping date(end_time) - 1 is right.
- Limits:
  - Meta contract unconfirmed live (timeframe=this_month; date(end_time) - 1).
  - Only subcode 2108006 is treated as "not enough followers" before any insights call succeeded; other code 10/200 refusals on the first call mark the day no_permission.
  - 80002 counted as a throttle only inside the insights job (shared isMetaThrottle unchanged).
  - Connect-time sync dedupe key includes a ms timestamp: each connect queues its own read-only sync (max 2 attempts).
  - Best time to post not built.

## Integration notes
- Conflicts: docs (bodhinox-functionality.md, railway.md, feature-flags.md) kept both sides; data-retention.ts/.test.ts merged all three new sweep steps (catch-up runs, link page clicks, insights; per-workspace context count 21); instagram/config.ts, config.test.ts, jobs.ts kept both switches and both job types; migration-checksums.json taken from main and regenerated (625 entries).
- Added in the bundle: cross-tenant.routes cases for GET/POST instagram/flows/[id]/comment-catchup, EXEMPT entry for .../[runId]/start (covered by comment-catchup.integration.test.ts), and the three new GET routes (link-page grid, link-page stats, analytics/instagram-account) in the list-leak test.
