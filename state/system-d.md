# System D, Delta

**Work:** [AI Calling Agent](../versions/ai-calling-agent.md), the separate Book_App project, and other work the owner names.

## Now

26 December 2026: full clean-up from [SYNC.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/systems/SYNC.md). Main folder is on `main` at f44955fb, the same as GitHub. All unfinished work is saved in `bodhinox-local-backups` on this laptop; the bundles were verified.

| Branch | What it is | State |
|---|---|---|
| `d/feat/ai-calling-agent-ca1` | CA-1 code, all five features | To finish. Merged with `main` in 6341af64, 0 commits behind; screens finished in 62010c48; pushed only up to 85ddf01b. All five features compared with their designs; follow-ups for ca1-a to ca1-d are being built. Database tests running, browser tests not checked |
| `d/feat/voice-bakeoff-tools` | CA-0 test tools | To finish. Only on this laptop: it names supplier prices, so the owner decides about pushing |
| `d/fix/dev-reload-loop` | Stops the endless page reload in local development | To finish. Pushed, 70903f9b. No pull request yet. Tests not checked |
| `fix/recording-play-audit` | Logs every play of a call recording | Pull request 269 is open. No conflicts with `main` |
| `feat/voice-ca1`, `-ca1-full`, `-ca1a` to `-ca1e`, `feat/ai-voice-ca1` | Older copies of CA-1 | To drop, when the owner agrees. Saved in the backup |

Book_App: `main` matches GitHub. One stash, "separate accounts for everyone (stopped by the owner)", is kept and backed up.

## Next step

Finish the ca1-a to ca1-d follow-ups; second review; database and browser tests; push; tell the owner. Then follow [the handoff](../waves/ca-1/HANDOFF.md): state, first steps, and the build plan for CA-1 to CA-8.

## Waiting for the owner

- Agree to delete the older CA-1 copies.
- Decide whether the bake-off tools may go on GitHub.
- Approve merging pull request 269. Release freeze: 29 December 2026 to 1 January 2027.
