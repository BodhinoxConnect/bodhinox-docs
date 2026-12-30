# System D, Delta

**Work:** [AI Calling Agent](../versions/ai-calling-agent.md), the separate Book_App project, and other work the owner names.

## Now

26 December 2026: full clean-up from [SYNC.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/systems/SYNC.md). Main folder is on `main` at 8da85562c, the same as GitHub. All unfinished work is saved in `bodhinox-local-backups` on this laptop; the bundles were verified.

| Branch | What it is | State |
|---|---|---|
| `d/feat/ai-calling-agent-ca1` | CA-1 code, all five features | Code part done, tested and pushed: 96d8cf82e, level with `main` 8da85562c (pull requests 301 and 304 included). Pull request waits for the GitHub sign-in. A real call: not checked |
| `d/feat/ai-calling-agent-ca2` | CA-2 CRM brain | Code of all five features done, tested and pushed: 9dc3a57b7. It contains CA-1 96d8cf82e, `main` 8da85562c and the build fix below. Merge after CA-1. Pull request waits for the GitHub sign-in. Real calls: not checked |
| `d/feat/ai-calling-agent-ca2-d`, `-ca2-e` | Work branches of CA-2, on this laptop only | Done. All their commits are in the CA-2 branch |
| `d/feat/ai-calling-agent-ca3-a` | ca3-a, prepaid balance | Code done, tested and pushed: 649358b1e. It contains CA-2 9dc3a57b7 and `main` 8da85562c. Merge after CA-2. Pull request waits for the GitHub sign-in. Real payments and real calls: not checked |
| `d/feat/ai-calling-agent-ca3-b` | ca3-b, line onboarding | Code done, tested and pushed: d308bb0a8. It contains ca3-a 649358b1e and `main` 8da85562c. Merge after ca3-a. Pull request waits for the GitHub sign-in. Real numbers and calls: not checked |
| `d/feat/ai-calling-agent-ca3-d1` | ca3-d, first half: do-not-call list, opt-out in the call, complaints, terms | Code done, reviewed, tested and pushed: d8c0693ac. It contains ca3-b d308bb0a8 and `main` 8da85562c. Merge after ca3-b. Pull request waits for the GitHub sign-in. Real calls: not checked |
| `d/feat/ai-calling-agent-ca3-f` | ca3-f, pilot kit | Code done, reviewed, tested and pushed: 9e9c2bcdd. It contains ca3-d1 d8c0693ac and `main` 8da85562c. Merge after ca3-d1. Pull request waits for the GitHub sign-in. Real calls: not checked |
| `d/feat/ai-calling-agent-ca3-c` | ca3-c, outgoing calls | Code done, reviewed, tested and pushed: caf6ead69, level with `main` 8da85562c. Merge after ca3-f. Pull request waits for the GitHub sign-in. Nobody can be dialled. Real calls: not checked |
| `d/feat/ai-calling-agent-ca3-d2` | ca3-d, second half: the rules every outgoing call must pass | On this laptop only, starts from ca3-c. Database part built and reviewed (532051ac8). Rules, do-not-call list and phone line parts: written in part, not committed, not reviewed, see [ca3-d](../waves/ca-3/ca3-d.md) |
| `d/fix/build-type-check-memory` | The production build checks the types of the app only, so it stays inside its 6 GB | Pushed, 1d46bc55b, on `main` 8da85562c. Build at 6 GB, config tests (41) pass, and a wrong type in the app still stops the build. Full suite not run: only build settings changed. Merge this one first. Pull request waits for the GitHub sign-in |
| `d/fix/hide-indian-digits` | Masks numbers in every digit set of the app's languages before an AI call | Pushed, b9153a45d, level with `main` 8da85562c. All unit tests (two files on a repeat, time-outs on a busy laptop) and typecheck pass; database tests (5,580), load, lint and build pass on cd0e911d, after which only this rule file and its test changed. Real provider call not checked. Pull request waits for the GitHub sign-in |
| `d/feat/voice-bakeoff-tools` | CA-0 test tools | To finish. Only on this laptop: it names supplier prices, so the owner decides about pushing |
| `d/fix/dev-reload-loop` | Stops the endless page reload in local development | Pushed, b9d6e906b, level with `main` 8da85562c. Typecheck, lint and the config tests (33) pass. Build and full suite not checked. Pull request waits for the GitHub sign-in |
| `fix/recording-play-audit` | Logs every play of a call recording | Pushed, 26a1bdab7, level with `main` 8da85562c. Pull request 269 is open. Typecheck, lint, 141 call tests and 105 recording database tests pass. Build and full suite not checked here |
| `feat/voice-ca1`, `-ca1-full`, `-ca1a` to `-ca1e`, `feat/ai-voice-ca1` | Older copies of CA-1 | To drop, when the owner agrees. Saved in the backup |

Book_App: `main` matches GitHub. One stash, "separate accounts for everyone (stopped by the owner)", is kept and backed up.

## How to work now

26 December 2026, owner: do not wait for the owner's review on any branch; decide, and keep our own tests and second reviews. Merge nothing into `main`. Work on a branch per task, raise its pull request, and keep every branch up to date with `main` and ready to merge. The owner merges them all when back.

## Next step

The second half of ca3-d, [ca3-d](../waves/ca-3/ca3-d.md): finish, test and review the rules, do-not-call and phone line parts, join them, then wire them in. After that ca3-e. Plan: [the handoff](../waves/ca-1/HANDOFF.md).

## Waiting for the owner

- Captured fields: may the AI write into empty contact fields by itself? Built as a setting per agent that is off, so staff approve every field.
- Plivo number, LiveKit project and Sarvam account, for CA-0 and the live part of CA-1.
- In-call actions on real phone calls: how is a call proven while it runs? Plivo's record comes only after the end. Suggested: ask Plivo live during the call. Until then phone calls get no actions.
- Choose how CA-1 goes live: merge with every switch off, or test on a separate deployment first.
- May agents see AI phone calls, with transcript and recording, of customers whose WhatsApp chat they can see? Built narrow: owners and admins only.
- The text of the calling terms for customers. Until it is there, no customer's number can go live; our own can.
- Rejected and cancelled number requests keep the legal name while the workspace exists. Should it be removed after some time?
- The workspace export holds no calling data yet. Is that acceptable for the pilot?
- Merge order when back: `d/fix/build-type-check-memory`, then CA-1, then CA-2, then ca3-a, then ca3-b, then ca3-d1, then ca3-f. The small fixes at any time.
- Run `gh auth login`, so pull requests can be opened from this laptop.
- Agree to delete the older CA-1 copies.
- Decide whether the bake-off tools may go on GitHub.
- Approve merging pull request 269. Release freeze: 29 December 2026 to 1 January 2027.
