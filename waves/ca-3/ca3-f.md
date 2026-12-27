# ca3-f: Pilot kit

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-3](WAVE.md) | **Size:** S | **Status:** Code done, pushed, waits for merge

## Goal

Pilot kit

## Design

- **Built:** onboarding checklist, runbook (stop-all, complaint, breach), pilot dashboard of the section 5.2 gates, weekly sample sheet for field accuracy.

## Done, with proof

- Job 12, database: ad17ed7fe. 170 database tests, 76 with the other kind of table owner, 229 unit tests, typecheck and lint pass. Reviewed; fixes in 001646b85 (57 database tests with each kind of owner, 499 unit tests pass), rechecked.
- Job 13, weekly sheet: bfc75c0e0. 42 database and 355 unit tests pass; 2 browser tests pass (keyboard, Arabic on a phone, lost answer while saving). Reviewed, points fixed in dc4afa2f0.
- Job 14, console tab Pilot: ad8fd2c1c, 1178b3a1b. Unit tests, typecheck and lint pass; seen in a real browser at 1280 and 390 wide, light and dark, with invented data.
- Languages: b636506df (Spanish, Portuguese, Korean, Hindi). 255 language tests pass. Native readers: not checked.
- Job 15, runbook and documents: 07946593c.
- Whole branch 9e9c2bcdd, 27 December 2026: typecheck, lint and build pass. Database tests 6,644 of 6,645 and unit tests 24,531 of 24,532; the two others pass alone. Load tests 36 pass. Browser tests, 23 files: 91 of 92 pass, 8 of them on the second try. The other, two workspaces side by side, ran out of time while loading and showed no data of the other workspace; alone, 5 of 6 tries pass, the first during the cold start of the test server did not. Pushed.

## Left

The pull request (waits for the GitHub sign-in) and the merge, after ca3-d1. Branch: `d/feat/ai-calling-agent-ca3-f`. Real calls and native readers: not checked.

## Decisions

- The sheet holds codes and counts only, no words and no numbers.
- Fewer than 20 calls or details: the dashboard says "too few", never green.

## Next step

Open the pull request.
