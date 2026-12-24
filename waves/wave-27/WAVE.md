# Wave 27

**Status:** Finished and merged
**Pull request:** [#237](https://github.com/BodhinoxConnect/bodhinox_chat/pull/237), merged 2026-12-19 as `6e4a69d8`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v2.4-b | Sharing your post or reel into a DM starts a reply | M | Done | [#237](https://github.com/BodhinoxConnect/bodhinox_chat/pull/237) `6e4a69d8` |
| v2.4-g | Send collected leads to email marketing tools | M | Done | [#237](https://github.com/BodhinoxConnect/bodhinox_chat/pull/237) `6e4a69d8` |
| v2.4-i | Several wordings of one DM | M | Done | [#237](https://github.com/BodhinoxConnect/bodhinox_chat/pull/237) `6e4a69d8` |

## What was built

### v2.4-b: Sharing your post or reel into a DM starts a reply
- **Closes:** nothing happens when someone shares your post or reel into your DM.
- **Built:** New trigger "Shared post into DM": any post, a chosen post, or the next post published; optional delay (queued job, never a sleep). Parse the shared-media DM payload defensively; unknown shapes are ignored and logged by type only.
- **Switch:** `IG_SHARE_TRIGGER_ENABLED`.

### v2.4-g: Send collected leads to email marketing tools
- **Closes:** no direct connection to Mailchimp, Klaviyo or Kit.
- **Built:** Connections by each customer's own API key (encrypted, never shown again), choose a list or audience, and push name, email and consent when a lead is captured (flow step and form/link page sign-up). Queued, retried, never pushes a contact without email consent.
- **Switch:** `EMAIL_TOOLS_ENABLED`.

### v2.4-i: Several wordings of one DM
- **Closes:** register IGAUTO-09: one fixed DM text per automation.
- **Built:** Up to 5 wordings on a DM step, rotated (round robin per automation) so repeated sends look less like spam; same variables and checks as the single text.
- **Switch:** `DM_VARIATIONS_ENABLED`.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
