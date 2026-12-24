# ca3-b: Line onboarding

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** L | **Status:** Not started

## Goal

Line onboarding

## Design

- **Built:** `voice_provider_accounts`; adapter `src/lib/voice/telephony/plivo.ts` behind an interface (Vobiz later); sub-account per workspace; KYC steps and state; number search and rent; LiveKit trunk per number; AI-calling declaration state that only platform admin can set; Numbers screen; number rent in the ledger.
- **Migration:** yes. **Switch:** `VOICE_LINES_ENABLED`.
- **Tests:** a workspace cannot see or use another's sub-account or number; credentials are encrypted and never returned by any browser API; outbound refused while KYC or the declaration is missing.
- **To confirm before switch-on:** the India media choice in section 4.1, Plivo's sub-account KYC API, how the declaration under Regulation 4 is filed and confirmed, limits per sub-account.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
