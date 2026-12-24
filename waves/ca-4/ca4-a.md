# ca4-a: `voice_campaigns`

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-4](WAVE.md) | **Size:** L | **Status:** Not started

## Goal

`voice_campaigns`

## Design

- **What is built:** `voice_campaigns`, `voice_campaign_recipients`; scheduler that feeds `voice_call_requests` no faster than free lines allow; fair share between workspaces; caps; pause and resume; skip recently called
- **Areas:** `src/lib/voice/campaigns/`
- **Migration:** Yes
- **Switch:** `VOICE_CAMPAIGNS_ENABLED`
- **Tests:** 1,000 recipients never exceed line count; pause stops within one cycle; restart does not redial finished rows; cap ends the campaign; load test

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
