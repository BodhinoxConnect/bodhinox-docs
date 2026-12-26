# CA-3: Lines, money, rules, and the first outside pilot (AI Calling Agent)

**Status:** On System D. System D keeps this page current.

**Goal:** a small number of real businesses use their own number, pay per minute, and get inbound answering and call-back to new leads, safely.

**Features:** (1) connect a business number with guided KYC; (2) prepaid balance, top-up, invoices; (3) spend caps; (4) "AI call this contact"; (5) instant call-back to new leads with a duplicate guard; (6) retry ladder; (7) voicemail detection; (8) do-not-call and opt-out in the call; (9) purpose and proof checks; (10) calling hours; (11) review of unclear dials; (12) alerts; (13) complaint log.

**Depends on:** CA-2; waves 34 and 35 in `main`; Razorpay billing working; the legal questions answered; privacy and terms pages updated. **Owner needs:** three to five friendly pilot businesses with GST papers; price decision. **Cut:** campaigns, promotional calls, transfer, 140 and 1600 numbers.

**Pilot gate before CA-4:** two weeks of real calls for the pilot tenants meet the pilot column of section 5.2, no complaint reaches an operator, and metering matches the bills.

## Features

| Feature | What it is | Size | Status |
|---|---|---|---|
| [ca3-a](ca3-a.md) | Wallet and metering | L | Code done, pushed, waits for merge |
| [ca3-b](ca3-b.md) | Line onboarding | L | Code done, pushed, waits for merge |
| [ca3-c](ca3-c.md) | Outbound dialling | L | Not started |
| [ca3-d](ca3-d.md) | Compliance gate | M | First half (calls in) in progress |
| [ca3-e](ca3-e.md) | Lead call-back and manual calls | M | Not started |
| [ca3-f](ca3-f.md) | Pilot kit | S | In progress |

## Decisions

None yet.

## Next step

ca3-d, first half: do-not-call list, opt-out in the call, complaints, terms. Then ca3-f, the pilot kit.
