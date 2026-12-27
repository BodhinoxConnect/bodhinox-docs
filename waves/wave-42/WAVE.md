# Wave 42

**Status:** Ready to merge. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v2.3-d](v2.3-d.md) | Fallback engine, with SMS as the first fallback | L | Ready to merge | [Pull request 349](https://github.com/BodhinoxConnect/bodhinox_chat/pull/349), green at 979ed749f; 357 joined at 7fc867bfd, green |
| [v2.3-e](v2.3-e.md) | Email as the second fallback | S | Ready to merge | [Pull request 356](https://github.com/BodhinoxConnect/bodhinox_chat/pull/356), green at 1c2e1ce13; 357 joined at 7b92ddc6a, noon test corrected, all GitHub checks green at 014d6812e except CodeQL (six old alerts) |

## Plan

- **Needs first:** v2.3-b, then v2.3-d, then v2.3-e. fix-c is done.
- **Side by side:** Build beside wave 43. Merge wave 42 first. v2.3-e starts when v2.3-d is reviewed.
- **Workers:** guardian builds the engine, a second guardian reviews (double sends). Builder: forms and result lines. Maker: texts. See the feature pages.
- **Migration date:** 20270414; v2.3-d uses 10xxxx, v2.3-e uses 20xxxx. Check it against `main` again before the merge.
- **Owner supplies:** A test phone number without WhatsApp. Two decisions on email, three on SMS, in the feature pages.

**Files shared with other work:**

- Flow engine: after wave 41, before wave 44.
- `src/lib/whatsapp/ingest.ts`, `broadcast-core.ts`, `src/lib/commerce/order-followup.ts`: no other planned wave.
- `src/lib/needs-review/review.ts`: also waves 40, 54, 55 and pull request 272.

## Decisions

26 December 2026, planning:

- Only a certain failure (Meta code 131026) starts a fallback. Code 131049 is a separate tick, off.
- A small risk that both messages arrive remains, because Meta can report "delivered" after "failed". The page says how it is kept small.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

v2.3-d waits for the owner's merge. v2.3-e too (pull request 356, after 349).
