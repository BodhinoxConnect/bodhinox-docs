# CA-0: Bake-off (AI Calling Agent)

**Status:** On System D. System D keeps this page current.

**Goal:** prove on real Indian phone calls that the voice, the speed and the accuracy are good enough, and choose the parts, before heavy building.

**What the owner sees:** (1) a short report with pass or fail per gate and per language; (2) sound samples of the chosen voices; (3) a clear "go", "go with changes" or "use the ready-made runtime for the pilot".

**Gates (all measured on our own phone audio).**

| Gate | Pass |
|---|---|
| G1 Hearing | Word errors at most 10% Hindi and English, at most 22% Telugu, in streaming mode. Names, numbers, amounts and dates right at least 90% Hindi and English, 80% Telugu, with key terms and read-back |
| G2 Voice | Blind score at least 4.0 of 5 over a real call, and at least 85% of the hidden human recordings. Wrong reading of numbers, dates or names in at most 5% of test sentences |
| G3 Speed | Reply delay p50 at most 1.0 s and p95 at most 2.0 s on live calls |
| G4 Interruption | Agent stops within 0.5 s in at least 90% of cases; false stops at most 5% of turns |
| G5 Task | At least 80% of scripted tasks done in Hindi and English, 70% in Telugu. Tool calls right at least 95%. Wrong-language replies at most 2% |
| G7 Own engine against ready-made | Our engine is not more than 0.2 s slower at p50 and not more than 10 points lower on task completion than Sarvam Voice Agents |

If Hindi fails G1 to G5, stop and rethink. If only G7 fails, the pilot uses the ready-made runtime through the adapter. A language that fails does not open.

**Depends on:** nothing. **Owner needs:** accounts, KYC papers, 12 or more native listeners per pilot language, people to record calls, a small budget. **Cut:** Malayalam, Punjabi, Odia, Marathi, Bengali, Gujarati (tested when their turn comes); Smallest, Soniox and Chirp voices unless a first-choice part fails.

## Features

| Feature | What it is | Size | Status |
|---|---|---|---|
| [ca0-a](ca0-a.md) | Accounts and one test line | S | Not started |
| [ca0-b](ca0-b.md) | Test audio | M | Not started |
| [ca0-c](ca0-c.md) | Test harness in `services/voice/bakeoff/` | M | Code written, not checked |
| [ca0-d](ca0-d.md) | Three small live agents on the test line with one fixed script (clinic lead) | M | Not started |
| [ca0-e](ca0-e.md) | Report and decision | S | Not started |

## Decisions

None yet.

## Next step

Start with the first feature that is not done.
