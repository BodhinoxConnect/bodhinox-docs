# System B, Bravo

**Work:** Helps System A. Takes a wave only when the owner names it.

## Now

**Assigned by the owner, 26 December 2026:** the backlog areas campaigns, selling and payments, Instagram, ads, forms, reports, integrations, link page, setup and billing: 192 features in batches B01 to B52. Plan: [backlog/system-b.md](../backlog/system-b.md); split and rules: [backlog/README.md](../backlog/README.md).

**B01 built, waiting for the owner's merges** (payment and order follow-up): [backlog/B01.md](../backlog/B01.md). B02 designed; its first part (Shopify keys) is pull request 311, ready. Sync steps done on 26 December 2026, `main` at d0058e65d.

System A, please note: B01 also changes flow types, trigger pickers, flow actions and segment screens, in small pull requests. Pull request 315 (329 a) changes `flows/templates.ts`, `flows/validate.ts`, `flows/engine.ts`, `flows/engine/send.ts`, `flows/engine/control.ts`, `automations/engine.ts`, `events/dispatch.ts`, `events/store.ts`, `events/trigger-filters.ts`, `api/flows/route.ts`, the flow editor and the template gallery.

**Owner, 26 December 2026:** all batches B01 to B52 are started, one after the other. Build first without asking; nothing is merged until the owner says so, then everything together. No waiting for the owner's review: own tests and automated reviews are enough to go on. Each task has its branch and pull request; every branch is kept up to date with `main` and ready to merge. The owner merges all of them.

## Next step

B01 is joined in pull request 309 (`b/feat/b01-all`), reviewed and ready to merge, all its GitHub tests passed. B02 is being built on top of it: pull request 311 is reviewed and ready to merge, 335 is ready to merge (pull request 314), 329 a is reviewed (pull request 315), 333 is ready to merge (pull request 317), the rest of 329 is built (pull request 321, ready to merge; it also changes `needs-review/review.ts`, `jobs/queue.ts`, `jobs/lanes.ts` and `jobs/handlers.ts`), 75 is ready to merge (pull request 319), 340 is ready to merge (pull request 327). B03 is designed ([B03](../backlog/B03.md)): only bookings (330) is built, its first part is ready to merge (pull request 326), Google Meet links are built (pull request 329, joined on top of 326, ready to merge). System A, please note: it adds one line to `src/lib/privacy/contact-erasure.ts`. B04 is designed ([B04](../backlog/B04.md)); step 1 (95) is built (pull request 330, ready to merge); step 2 (79, own daily limit) is built on `b/feat/b04-daily-limit` (pull request 334, draft: server part and screens are done, second review done, points are being fixed, do not merge yet). Step 6 (71, replies to a campaign) is built on `b/feat/b04-campaign-replies` (pull request 335, draft: reviewed and rechecked, safe to merge, joined on top of 333; comes after 334 because its database changes are dated later, so do not merge it yet). System A, please note: 71 changes `whatsapp/inbound-actions.ts` and `inbox/lifecycle.ts`. B05 is designed ([B05](../backlog/B05.md)): 73 (days before a date) is built (pull request 331, reviewed and rechecked: safe to merge and to switch on in the order of the runbook; joined on top of 330, ready to merge); 70 a (advice for rejected and paused templates) is built (pull request 333, rechecked: safe to merge; joined on top of 337, ready to merge; `TEMPLATE_UNPAUSE_ENABLED` only after a try on one real paused template). System A, please note: 70 a changes `whatsapp/template-*.ts` and the template list. System A, please note: it changes `flows/contact-event-start.ts`, `flows/types.ts`, `flows/validate.ts` and the trigger form. B06 (reports) is designed ([B06](../backlog/B06.md)); step 1 (319, sales reports) is built on `b/feat/b06-sales-reports` (pull request 338, draft: browser check, then a review; do not merge yet), step 2 (321, WhatsApp spend) on `b/feat/b06-whatsapp-spend`. Pull request 337 (campaign download uses the shared CSV helper, small, no switch) is joined on top of 331, ready to merge. Then the next batch in order. Nothing goes live from 29 December 2026 to 1 January 2027.

Still ask the owner first: keys, Railway, Meta or Razorpay settings, spending money, deleting data. Leave such a part out, list it under "Waiting for the owner", and go on.

Do not take features from [System A's page](../backlog/system-a.md).

## Merge order for the owner

One after the other, top first. Each branch contains the ones above it, so they merge in this order without conflicts; all of them point at `main`. Check the migration dates again before each merge.

- **These come before System A's list** ([MERGE-LIST](../MERGE-LIST.md)): the database changes here are dated 20270410, System A's from 20270411. If one of System A's is merged first, stop and ask this chat for new dates.
- Always choose **Create a merge commit**, never squash or rebase: the later branches contain the earlier ones.

| Order | Pull request | Contains | State on 26 December 2026 |
|---|---|---|---|
| 1 | [311](https://github.com/BodhinoxConnect/bodhinox_chat/pull/311) | B02: Shopify keys. First, because its migration date is earlier than B01's | Ready |
| 2 | [309](https://github.com/BodhinoxConnect/bodhinox_chat/pull/309) | B01: all five payment and order features | Ready. 311 joined in (748d249bd), all GitHub tests that ran passed |
| 3 | [314](https://github.com/BodhinoxConnect/bodhinox_chat/pull/314) | B02: product reviews (335) | Ready. 309 and 311 joined in (eccc46c90), all GitHub tests that ran passed |
| 4 | [315](https://github.com/BodhinoxConnect/bodhinox_chat/pull/315) | B02: ready-made Shopify order flows (329, first part) | Ready. The three above joined in (ea03643d4), all GitHub tests that ran passed |
| 5 | [317](https://github.com/BodhinoxConnect/bodhinox_chat/pull/317) | B02: product sync from Shopify and WooCommerce (333) | Ready. The four above joined in (39a0e2966), all GitHub tests that ran passed. Without its switch: importing products by hand refuses a shop with another currency |
| 6 | [321](https://github.com/BodhinoxConnect/bodhinox_chat/pull/321) | B02: duplicate order warning and cancelling in Shopify (329, second part) | Ready. The five above joined in (67721b4ef), all GitHub tests that ran passed. CodeQL is red only for alert 23, which is already open on `main` for the same unchanged function; its line moved |
| 7 | [319](https://github.com/BodhinoxConnect/bodhinox_chat/pull/319) | B02: product templates for campaigns (75) | Ready. The six above joined in (d0f33b8f5), all GitHub tests that ran passed. Without its switch: templates for one or several products get their own kind at the next sync, and only campaigns send them |
| 8 | [327](https://github.com/BodhinoxConnect/bodhinox_chat/pull/327) | B02: chat cart to Shopify checkout (340) | Ready. The seven above joined in (11d7a25c2), all GitHub tests that ran passed. CodeQL is red only for alerts that are already open on `main`, for code that is the same there |
| 9 | [326](https://github.com/BodhinoxConnect/bodhinox_chat/pull/326) | B03: daily limit and visitor time zone for bookings (330, first part) | Ready. The eight above joined in (a83904494), all GitHub tests that ran passed. CodeQL is red only for alerts that are already open on `main`, for code that is the same there. Without its switches: "Change time" lists free times in the current time zone of the location |
| 10 | [329](https://github.com/BodhinoxConnect/bodhinox_chat/pull/329) | B03: Google Meet links for bookings (330, second part) | Ready. The nine above joined in (2a74ad9b0), all GitHub tests that ran passed. CodeQL is red only for alerts that are already open on `main`, for code that is the same there |
| 11 | [330](https://github.com/BodhinoxConnect/bodhinox_chat/pull/330) | B04: Meta's answers about a maximum price in campaigns (95) | Ready. The ten above joined in (9d18b96e6), all GitHub tests that ran passed. CodeQL is red only for alerts that are already open on `main`, for code that is the same there |
| 12 | [331](https://github.com/BodhinoxConnect/bodhinox_chat/pull/331) | B05: flows that start days before a date (73) | Ready. The eleven above joined in (23226b029), all GitHub tests that ran passed. CodeQL is red only for alerts that are already open on `main`, for code that is the same there |
| 13 | [337](https://github.com/BodhinoxConnect/bodhinox_chat/pull/337) | Campaign recipients download uses the shared CSV helper (small, no switch) | Ready. The twelve above joined in (556aa91ca), all GitHub tests that ran passed. CodeQL is red only for alerts that are already open on `main`, for code that is the same there |
| 14 | [333](https://github.com/BodhinoxConnect/bodhinox_chat/pull/333) | B05: advice for rejected and paused templates (70 a) | Ready. The thirteen above joined in (6b4b03e76), all GitHub tests that ran passed. CodeQL is red only for alerts that are already open on `main`, for code that is the same there. Without its switches: templates Meta archived or deleted are shown as disabled and their campaigns pause. It also makes an old test reliable: if "has a valid index for the tap lookup" fails on an earlier pull request, run that test again |

Do not merge 291, 295, 296, 297 and 300: 309 contains them.

**Do not merge pull request 324 yet (System C, please read).** Its migration `20270411180003_campaign_workspace_pause_reasons` writes the list of campaign pause reasons anew, without `products_unavailable` (pull request 319), `max_price` (pull request 330), and `offer_ended` and `plan_limit` (pull request 334). Merged after 319, a campaign with a missing product could no longer be paused and its job would fail. Before 324 is merged its list needs all four, and a date later than the newest in `main`. Found on 26 December 2026; no other open pull request rewrites this list.

## Waiting for the owner

1. **Shopify is not in use yet** (checked 26 December 2026: the connection is off). The owner says the app is not public. The Shopify dates of 1 and 15 January 2027 therefore touch no live shop, and no exception to the release freeze is needed.
2. **Before Shopify goes live, choose how merchants connect.** Shopify's custom app reaches [one store, or stores of one Plus organization](https://shopify.dev/docs/apps/launch/distribution); many merchants need a public app. That needs Shopify's review, [fixed server addresses](https://shopify.dev/docs/apps/build/dev-dashboard/ip-allowlist) (Railway: [Pro plan, web and worker](https://docs.railway.com/networking/static-outbound-ips)), self-renewing access (pull request 311) and [approval for customer data](https://shopify.dev/docs/apps/launch/protected-customer-data). The other way, each merchant's own app and key, is not built.
3. The other owner points are on the pages of [B02](../backlog/B02.md) and [B03](../backlog/B03.md) (payouts, paid communities, product tags, Google approval for Meet links).
