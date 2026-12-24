# Wave 8

**Status:** Finished and merged
**Pull request:** [#216](https://github.com/BodhinoxConnect/bodhinox_chat/pull/216), merged 2026-12-16 as `79ca1823`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.1-n | Hindi, part 2 | L | Done | [#216](https://github.com/BodhinoxConnect/bodhinox_chat/pull/216) `79ca1823` |
| v1.1-q | Region formats, and German, French, Chinese | L | Done | [#216](https://github.com/BodhinoxConnect/bodhinox_chat/pull/216) `79ca1823` |
| v1.2-b | Store orders on the Orders page, in reports and in automations | M | Done | [#216](https://github.com/BodhinoxConnect/bodhinox_chat/pull/216) `79ca1823` |
| v1.2-d | Incoming webhook links | L | Done | [#216](https://github.com/BodhinoxConnect/bodhinox_chat/pull/216) `79ca1823` |
| v1.3-a | Alerts foundation and instant email for urgent alerts | M | Done | [#216](https://github.com/BodhinoxConnect/bodhinox_chat/pull/216) `79ca1823` |

## What was built

### v1.1-n: Hindi, part 2
- **Closes:** Hindi for campaigns, templates, automation, flows, sequences, AI, pipelines, appointments, booking pages, quick replies.
- **Built:** Translations only, following the glossary. Move any hard-coded English string found in these screens into the catalogues. Report coverage before and after.
- **Switch:** `APP_EXTRA_LOCALES`.

### v1.1-q: Region formats, and German, French, Chinese
- **Closes:** region formats and three more languages for the daily screens.
- **Built:** `accounts.region_format` with an optional member override; one helper `src/lib/format/region.ts` for dates, time, numbers (Indian grouping for en-IN and hi-IN), currency and week start, used by the existing formatters. `messages/de.json`, `fr.json`, `zh.json` for the part-1 namespaces.
- **Switch:** `REGION_FORMAT_ENABLED`; `APP_EXTRA_LOCALES` for the languages.

### v1.2-b: Store orders on the Orders page, in reports and in automations
- **Closes:** save Shopify and WooCommerce orders (screens).
- **Built:** Source badge, store order number (searchable), source filter, read-only detail with "Open in Shopify / WooCommerce", sidebar listing. Sales reports count them with a by-source split; stock and tax reports exclude them. Order automations and flows may filter on these sources again when the switch is on. Export includes source and store number.
- **Switch:** `EXTERNAL_ORDERS_ENABLED`.

### v1.2-d: Incoming webhook links
- **Closes:** Zapier, Pabbly and other tools (the part that works with every tool).
- **Built:** An admin creates a link with a field mapping (phone required), consent mapping and one action: save contact / send an approved template / start a flow. Tables `incoming_hooks` (hashed token) and `incoming_hook_receipts` (status and reason, never the body). `POST /api/hooks/in/[token]`: bounded body, rate limits, claim a receipt, queue `hooks.incoming`, answer 202 after commit.
- **Switch:** `INCOMING_HOOKS_ENABLED`.

### v1.3-a: Alerts foundation and instant email for urgent alerts
- **Closes:** instant email for urgent alerts.
- **Built:** Widen the three event checks once for `template_approved`, `ai_key_failing`, `automation_summary`, `task_due` (as a superset of `main`). `notification_email_queue.instant`. Table `workspace_alert_settings` (instant events, failure summary cadence). Urgent events: number_quality, flow_failed, webhook_disabled, usage_limit, ai_key_failing, sla_breach, handoff_unassigned.
- **Switch:** `INSTANT_ALERT_EMAIL_ENABLED`.
