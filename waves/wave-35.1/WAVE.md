# Wave 35.1

**Status:** Finished and merged
**Pull request:** [#259](https://github.com/BodhinoxConnect/bodhinox_chat/pull/259), merged 2026-12-22 as `bcd2512b`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| fix-m | No order edit while a payment is still being booked | S | Done | [#259](https://github.com/BodhinoxConnect/bodhinox_chat/pull/259) `bcd2512b` |
| fix-n | Daily limit for ad-lead auto-replies, and website-chat flows out of the quick-reply list | S | Done | [#259](https://github.com/BodhinoxConnect/bodhinox_chat/pull/259) `bcd2512b` |

## What was built

### fix-m: No order edit while a payment is still being booked
- **Closes:** a live gap found in the wave 35 review: an order can be edited while an ordinary payment link on it is already paid at the provider but not yet settled in our records. The totals then no longer match the money received.
- **Built:** `src/lib/commerce/order-edits.ts` refuses an edit that changes the amount while any payment on that order is paid or being processed but not settled, with a clear message ("A payment for this order is still being booked. Try again in a few minutes."). First prove the gap with a failing test.
- **Switch:** none; it only refuses.

### fix-n: Daily limit for ad-lead auto-replies, and website-chat flows out of the quick-reply list
- **Closes:** two limits recorded in waves 33 and 34.
- **Built:** (1) A workspace-wide daily limit for automatic first replies to ad leads (`src/lib/meta-ads/lead-followup.ts`): a setting in the existing follow-up dialog, default 200 a day, 1 to 5000, day counted in the workspace's time zone. The count and the claim to send are taken in one transaction so parallel jobs cannot pass the limit.
- **Switch:** (1) under the existing `AD_LEAD_FOLLOWUP_ENABLED`; (2) none.
