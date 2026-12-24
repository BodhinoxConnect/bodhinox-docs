# Wave 9

**Status:** Finished and merged
**Pull request:** [#217](https://github.com/BodhinoxConnect/bodhinox_chat/pull/217), merged 2026-12-16 as `c50fbf4a`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| igp-d | Comment moderation by hand | M | Done | [#217](https://github.com/BodhinoxConnect/bodhinox_chat/pull/217) `c50fbf4a` |
| v1.1-o | Hindi, part 3 | L | Done | [#217](https://github.com/BodhinoxConnect/bodhinox_chat/pull/217) `c50fbf4a` |
| v1.2-e | Public API additions for automation tools | M | Done | [#217](https://github.com/BodhinoxConnect/bodhinox_chat/pull/217) `c50fbf4a` |
| v1.3-b | Template approved alert, Send now link, campaigns that send on approval | M | Done | [#217](https://github.com/BodhinoxConnect/bodhinox_chat/pull/217) `c50fbf4a` |
| v1.3-c | Alert when the AI keeps failing on the workspace's own key, and credit forecast | S | Done | [#217](https://github.com/BodhinoxConnect/bodhinox_chat/pull/217) `c50fbf4a` |
| v1.3-e | Low balance alerts | S | Done | [#217](https://github.com/BodhinoxConnect/bodhinox_chat/pull/217) `c50fbf4a` |

## What was built

### igp-d: Comment moderation by hand
- **Closes:** hide, delete or switch off comments (manual).
- **Built:** A "Moderate" segment: pick an account and a post, read its comments live from Meta (no comment text stored), then Hide, Unhide or Delete a comment, or turn comments on the post off or on. Table `instagram_comment_actions`; each action is a row plus job `instagram.comment_action`, queued before the 202, run through `dispatchOnce`. Delete needs a confirm sheet.
- **Switch:** `INSTAGRAM_COMMENT_MODERATION_ENABLED`.

### v1.1-o: Hindi, part 3
- **Closes:** Hindi for store, commerce, ads, analytics, billing, integrations, emails, public pages; Hindi becomes mandatory.
- **Built:** Finish `hi.json` to 100%, then add `hi` to the strict-parity set so later batches must add Hindi. Update contributor wording. Legal pages stay English unless a lawyer supplies translations.
- **Switch:** `APP_EXTRA_LOCALES`.

### v1.2-e: Public API additions for automation tools
- **Closes:** Zapier, Pabbly and other tools (API gaps).
- **Built:** `GET /api/v1/tags`, `/flows`, `/templates`, `/custom-fields`, `/numbers`; add and remove named tags on a contact; find a contact by exact phone; `GET /api/v1/webhooks/samples/{event}` with fake data in the real envelope; a receiver answering HTTP 410 disables that endpoint at once; scopes `templates:read` and `flows:read`; one docs chapter.
- **Switch:** none (additive, under existing API-key scopes).

### v1.3-b: Template approved alert, Send now link, campaigns that send on approval
- **Closes:** alert on template approval and send automatically.
- **Built:** `notifyTemplateApproved` when a template moves to APPROVED, with a link that opens the campaign wizard prefilled. The wizard may pick a PENDING template: the campaign is stored paused with reason `awaiting_template`.
- **Switch:** `TEMPLATE_APPROVAL_AUTOSEND_ENABLED`.

### v1.3-c: Alert when the AI keeps failing on the workspace's own key, and credit forecast
- **Closes:** alert on own AI key failures; AI credit run-out forecast.
- **Built:** `recordWorkspaceKeyFailure` beside the platform-key counter; table `ai_workspace_key_failures` (reason code only). 3 fixable failures in 30 minutes, or 10 in a day, notify owners and admins once (`ai_key_failing`), with a banner and a Test key button in AI settings. A pure `creditRunway` function shows "credits run out on …" on the usage screens, hidden with under 3 days of data.
- **Switch:** none (safety alert and a read-only figure).

### v1.3-e: Low balance alerts
- **Closes:** low balance alerts.
- **Built:** Editable usage thresholds (default 80, 90, 100 with the switch on; at most 4; 100 always) and chosen recipients, stored on `workspace_alert_settings`. Because Meta gives no balance, add "warn me when estimated WhatsApp charges this month pass X", computed from stored Meta pricing, once per month, clearly labelled an estimate. Alerts card under Plan & usage.
- **Switch:** `USAGE_ALERT_SETTINGS_ENABLED`.
