# System D, Delta

**Work:** [AI Calling Agent](../versions/ai-calling-agent.md), the separate Book_App project, and other work the owner names.

## Now

26 December 2026: full clean-up from [SYNC.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/systems/SYNC.md). Main folder is on `main` at 41b7a43c, the same as GitHub. All unfinished work is saved in `bodhinox-local-backups` on this laptop; the bundles were verified.

| Branch | What it is | State |
|---|---|---|
| `d/feat/ai-calling-agent-ca1` | CA-1 code, all five features | Code part done, tested and pushed: 96d8cf82e, level with `main` 8da85562c (pull requests 301 and 304 included). Pull request waits for the GitHub sign-in. A real call: not checked |
| `d/feat/ai-calling-agent-ca2` | CA-2 CRM brain | Merge after CA-1. ca2-a pushed: 15f975f7. ca2-b built on this laptop with CA-1 96d8cf82e merged in (7c88880dd); full tests and a second review are running. No pull request yet |
| `d/feat/voice-bakeoff-tools` | CA-0 test tools | To finish. Only on this laptop: it names supplier prices, so the owner decides about pushing |
| `d/fix/dev-reload-loop` | Stops the endless page reload in local development | Pushed, b9d6e906b, level with `main` 8da85562c. Typecheck, lint and the config tests (33) pass. Build and full suite not checked. Pull request waits for the GitHub sign-in |
| `fix/recording-play-audit` | Logs every play of a call recording | Pushed, 26a1bdab7, level with `main` 8da85562c. Pull request 269 is open. Typecheck, lint, 141 call tests and 105 recording database tests pass. Build and full suite not checked here |
| `feat/voice-ca1`, `-ca1-full`, `-ca1a` to `-ca1e`, `feat/ai-voice-ca1` | Older copies of CA-1 | To drop, when the owner agrees. Saved in the backup |

Book_App: `main` matches GitHub. One stash, "separate accounts for everyone (stopped by the owner)", is kept and backed up.

## How to work now

26 December 2026, owner: do not wait for the owner's review on any branch; decide, and keep our own tests and second reviews. Merge nothing into `main`. Work on a branch per task, raise its pull request, and keep every branch up to date with `main` and ready to merge. The owner merges them all when back.

## Next step

Finish ca2-b: full tests and second review of the merged code, push. Then ca2-c. Follow [the handoff](../waves/ca-1/HANDOFF.md): state, first steps, and the build plan for CA-1 to CA-8.

## Waiting for the owner

- Captured fields: may the AI write into empty contact fields by itself? Built as a setting per agent that is off, so staff approve every field.
- Plivo number, LiveKit project and Sarvam account, for CA-0 and the live part of CA-1.
- In-call actions on real phone calls: how is a call proven while it runs? Plivo's record comes only after the end. Suggested: ask Plivo live during the call. Until then phone calls get no actions.
- Choose how CA-1 goes live: merge with every switch off, or test on a separate deployment first.
- Run `gh auth login`, so pull requests can be opened from this laptop.
- Agree to delete the older CA-1 copies.
- Decide whether the bake-off tools may go on GitHub.
- Approve merging pull request 269. Release freeze: 29 December 2026 to 1 January 2027.
