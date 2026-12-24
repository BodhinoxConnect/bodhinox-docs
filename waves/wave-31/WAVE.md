# Wave 31

**Status:** Finished and merged
**Pull request:** [#250](https://github.com/BodhinoxConnect/bodhinox_chat/pull/250), merged 2026-12-22 as `1e06235e`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| fix-i | Money typing in comma-decimal regions | S | Done | [#250](https://github.com/BodhinoxConnect/bodhinox_chat/pull/250) `1e06235e` |
| fix-j | Calling fixes before the calling switch | M | Done | [#250](https://github.com/BodhinoxConnect/bodhinox_chat/pull/250) `1e06235e` |
| fix-k | Small repairs in switched-off features | S | Done | [#250](https://github.com/BodhinoxConnect/bodhinox_chat/pull/250) `1e06235e` |
| fix-l | AI housekeeping | S | Done | [#250](https://github.com/BodhinoxConnect/bodhinox_chat/pull/250) `1e06235e` |

## What was built

### fix-i: Money typing in comma-decimal regions
- **Closes:** section C: "500,00" is read as 50,000 (`src/lib/commerce/money.ts`, line 66). Blocks `REGION_FORMAT_ENABLED`.
- **Built:** `parseMoney` takes the workspace's region format. In a comma-decimal region a single comma followed by one or two digits is the decimal mark. Anything unclear ("1,234" in a comma-decimal region, two different marks in the wrong order) is refused with "type the amount again", never guessed. Every money input calls the one parser; add a lint test that no screen parses money by hand.
- **Switch:** none new.

### fix-j: Calling fixes before the calling switch
- **Closes:** section C: a call can ring nobody for up to 75 seconds; the "ringing for someone else" box cannot be closed; a joining teammate is not told the call is recorded; call scopes and events can be chosen while calling is off.
- **Built:** (1) `src/lib/calls/ring-targets.ts` re-checks presence when it picks the next person and moves on after 15 seconds of no ring acknowledgement from that browser. (2) `src/components/calls/call-watch-list.tsx` gets a close button and collapses to one line on a phone. (3) `bridge-bar.tsx` and `bridge-invite-banner.tsx` show "This call is being recorded" whenever recording is active.
- **Switch:** the existing calling switches.

### fix-k: Small repairs in switched-off features
- **Closes:** section C small items: shop checkout lacks `currency_unsupported` (`src/lib/commerce/checkout.ts`, line 582); automations cannot filter AI orders (`src/lib/events/trigger-filters.ts`, line 13); platform health does not check PayU;
- **Built:** each item is a few lines in the named file plus one test. For the CRM note: `src/lib/integrations/crm/chat-log.ts` keeps the failed range's cursor so the next run starts from it.
- **Switch:** none.

### fix-l: AI housekeeping
- **Closes:** the AI follow-ups backlog (`docs/backlog/ai-follow-ups-2026-12-06.md`) and section C: old Gemini key text (`messages/en.json`, lines 6544-6550); no automatic AI price refresh; monthly AI limit per plan not set;
- **Built:** (1) Correct the Gemini text in all languages (Opus). (2) A daily worker job refreshes `platform_ai_model_prices` from the OpenRouter catalogue (`src/lib/ai/openrouter-catalogue.ts`); a price that moves more than 50% is held for platform approval, not applied. (3) The monthly AI limit per plan reads from the plan (`src/lib/billing/entitlements-catalogue.ts`, line 18); the owner sets the numbers.
- **Switch:** none.
