# ca3-a: Wallet and metering

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** L | **Status:** Not started

## Goal

Wallet and metering

## Design

- **Built:** `voice_wallets`, `voice_wallet_ledger` (append-only, paise, once-only key per entry), `voice_rate_cards`; metric `voice_seconds` in the usage ledger; hold before dial or answer, settle at the end, release on failure; caps; top-up through the existing Razorpay add-on checkout; invoice lines with GST; low-balance alerts; trust limits per tenant in platform admin.
- **Migration:** yes. **Switch:** `VOICE_WALLET_ENABLED`.
- **Tests:** two calls at once cannot spend the same rupee; settle twice charges once; a crash between hold and settle is swept and released; balance never negative; cap stops the next call; top-up webhook twice credits once.
- **Done when:** tests pass, and seven days of shadow metering in CA-1 match Plivo's and Sarvam's bills within 3%.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
