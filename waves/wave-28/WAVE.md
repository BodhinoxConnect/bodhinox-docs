# Wave 28

**Status:** Finished and merged
**Pull request:** [#238](https://github.com/BodhinoxConnect/bodhinox_chat/pull/238), merged 2026-12-19 as `076ff6c2`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v2.4-c | A comment on an ad or boosted post sends a DM | M | Done | [#238](https://github.com/BodhinoxConnect/bodhinox_chat/pull/238) `076ff6c2` |
| v2.4-d | Set up the auto DM before a post is published | L | Done | [#238](https://github.com/BodhinoxConnect/bodhinox_chat/pull/238) `076ff6c2` |

## What was built

### v2.4-c: A comment on an ad or boosted post sends a DM
- **Closes:** cannot pick an ad (active or paused, including ads that are not normal profile posts) for a comment automation; ad comments have no special handling.
- **Built:** Ad picker in the comment trigger using the existing Meta Ads connection (list ads with their creative's Instagram media id). Comment webhooks for ad media are matched to the chosen ad. Facebook ad comments only if the existing Page webhook already receives them; otherwise list as cut.
- **Switch:** `IG_AD_COMMENTS_ENABLED` (also needs `META_ADS_ENABLED`).

### v2.4-d: Set up the auto DM before a post is published
- **Closes:** cannot attach an auto DM to a post before it exists.
- **Built:** Two parts. (1) Draft automation with a short code (e.g. `#bx12`): when a new post's caption contains the code, the draft automation is bound to that post and switched on. (2) Schedule a post (image, carousel or reel already uploaded to our media library) with Instagram content publishing at a set time, with its auto DM attached;
- **Switch:** `IG_SCHEDULED_POSTS_ENABLED`.

## Left after release

### Owner actions

1. Deploy: the CI migrate job must finish before web and worker deploy. The code writes `ad_id` on every Instagram comment insert; without migration 20270306100000 every comment insert fails.
2. Before turning on `IG_AD_COMMENTS_ENABLED`: from a test account comment on a live boosted post and confirm ad comments arrive (count query in docs/deployment/railway.md), and that Instagram accepts a private reply to an ad comment.
3. Switches, all off by default, set on Bodhinox-Web and Bodhinox-Worker with `INSTAGRAM_ENABLED`:
   - `IG_AD_COMMENTS_ENABLED=true` for "Only comments on my ads".
   - `IG_CAPTION_CODE_ENABLED=true` for "A post with my code". Add `IG_COMMENT_CATCHUP_ENABLED=true` so owners can answer comments made before the link.

### Known limits

- Comments in the roughly 2 minutes before a caption code links are answered only through catch-up.
- Caption-code triggers work on active flows only (not drafts with test usernames).
- The trigger editor sends one extra status request for the ad switch on each open.
- Not built: ad picker, Meta Ads API connection, Facebook ad comments, matching a boosted ad to its organic post.
- When a comment on a caption-code post arrives through an ad, the caption-code automation answers it, ahead of any "any ad" automation (tested).
