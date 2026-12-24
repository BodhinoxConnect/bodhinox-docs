# Wave 35

**Status:** Finished and merged
**Pull request:** [#254](https://github.com/BodhinoxConnect/bodhinox_chat/pull/254), merged 2026-12-22 as `6a5e868c`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| ie-b | Cleaner lists, pasted numbers and tracking tags on links | M | Done | [#254](https://github.com/BodhinoxConnect/bodhinox_chat/pull/254) `6a5e868c` |
| ie-e | Campaign cost cap and live spend | M | Done | [#254](https://github.com/BodhinoxConnect/bodhinox_chat/pull/254) `6a5e868c` |
| ie-f | Cash-on-delivery to prepaid, and payment reminders | M | Done | [#254](https://github.com/BodhinoxConnect/bodhinox_chat/pull/254) `6a5e868c` |
| ie-g | IndiaMART leads | M | Done | [#254](https://github.com/BodhinoxConnect/bodhinox_chat/pull/254) `6a5e868c` |

## What was built

### ie-b: Cleaner lists, pasted numbers and tracking tags on links
- **Closes:** backlog top-25 items 8, 17 and 25.
- **Built:** (1) A "Check numbers" step before sending in the campaign wizard: adds the workspace's default country code to 10-digit numbers, removes duplicates and impossible numbers, and shows the counts (`src/lib/whatsapp/phone-utils.ts`, `src/lib/broadcast-csv.ts`). (2) "Paste numbers" as an audience source: up to 500 numbers become a one-off list (`src/lib/audience/lists.ts`) after the same check;
- **Switch:** `CAMPAIGN_LIST_TOOLS_ENABLED`.

### ie-e: Campaign cost cap and live spend
- **Closes:** backlog top-25 item 9.
- **Built:** The wizard already estimates cost (`src/lib/analytics/campaign-cost.ts`). Add an optional cap in rupees per campaign and per month. The dispatch pass in `src/lib/whatsapp/broadcast-core.ts` adds the estimated cost of each batch before sending and pauses the campaign with reason `cost_cap` when the next batch would pass the cap.
- **Switch:** `CAMPAIGN_COST_CAP_ENABLED`.

### ie-f: Cash-on-delivery to prepaid, and payment reminders
- **Closes:** backlog top-25 items 11 and 12.
- **Built:** (1) After a cash-on-delivery order is confirmed, one message offers "Pay now and save X" with a payment link for the order total minus an owner-set discount (`src/lib/payments/links.ts`). Settlement switches the order to prepaid; the settlement code stays the only writer of money. (2) Unpaid payment links get up to two reminders at owner-set gaps, stopped the moment the link is paid, cancelled or expired.
- **Switch:** `COD_TO_PREPAID_ENABLED`, `PAYMENT_REMINDERS_ENABLED`.

### ie-g: IndiaMART leads
- **Closes:** backlog top-25 item 23.
- **Built:** A connection that stores the seller's IndiaMART CRM key (encrypted). A worker job pulls new leads on the interval IndiaMART allows (to confirm the API, its rate limit and its fields) into contacts with source "IndiaMART", and fires the same "new lead" trigger as ie-d. Folder `src/lib/integrations/indiamart/`, built on the incoming-lead path of `meta_leads` where it fits.
- **Switch:** `INDIAMART_ENABLED`.
