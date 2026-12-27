# ca3-f: Pilot kit

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** S | **Status:** In progress

## Goal

Pilot kit

## Design

- **Built:** onboarding checklist, runbook (stop-all, complaint, breach), pilot dashboard of the section 5.2 gates, weekly sample sheet for field accuracy.

## Done, with proof

- Job 12, database: ad17ed7fe. 170 database tests, 76 with the other kind of table owner, 229 unit tests, typecheck and lint pass. Reviewed; fixes in 001646b85 (57 database tests with each kind of owner, 499 unit tests pass), recheck in progress.
- Job 13, weekly sheet: bfc75c0e0. 42 database and 355 unit tests pass; 2 browser tests pass (keyboard, Arabic on a phone, lost answer while saving). Reviewed, no blocker; smaller points being fixed.
- Job 14, console tab Pilot: ad8fd2c1c, 1178b3a1b. Unit tests, typecheck and lint pass; seen in a real browser at 1280 and 390 wide, light and dark, with invented data.
- Languages: b636506df (Spanish, Portuguese, Korean, Hindi). 255 language tests pass. Native readers: not checked.
- Job 15, runbook and documents: 07946593c.

## Left

Review fixes, translations of changed texts, full test run, push. Branch: `d/feat/ai-calling-agent-ca3-f` (this laptop only, starts from ca3-d). Real calls: not checked.

## Decisions

- The sheet holds codes and counts only, no words and no numbers.
- Fewer than 20 calls or details: the dashboard says "too few", never green.

## Next step

Merge the review fixes, then the full test run and the push.
