# System D, Delta

**Work:** [AI Calling Agent](../versions/ai-calling-agent.md), the separate Book_App project, and other work the owner names.

## Now

26 December 2026: full clean-up from [SYNC.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/systems/SYNC.md). Main folder is on `main` at 41b7a43c, the same as GitHub. All unfinished work is saved in `bodhinox-local-backups` on this laptop; the bundles were verified.

| Branch | What it is | State |
|---|---|---|
| `d/feat/ai-calling-agent-ca1` | CA-1 code, all five features | Code part done, tested and pushed: 9fc49423, with custom staff roles (pull request 298). `main` has since moved on by pull request 304; it comes in after ca2-a. No pull request yet. A real call: not checked |
| `d/feat/ai-calling-agent-ca2` | CA-2 CRM brain | ca2-a: server part, screens and second review done (e3cd0206), in `C:\Dev\bodhinox_voice_ca2`. Now being put on top of CA-1 9fc49423 and fitted to custom staff roles. Not pushed yet |
| `d/feat/voice-bakeoff-tools` | CA-0 test tools | To finish. Only on this laptop: it names supplier prices, so the owner decides about pushing |
| `d/fix/dev-reload-loop` | Stops the endless page reload in local development | To finish. Pushed, 70903f9b. No pull request yet. Tests not checked |
| `fix/recording-play-audit` | Logs every play of a call recording | Pull request 269 is open. No conflicts with `main` |
| `feat/voice-ca1`, `-ca1-full`, `-ca1a` to `-ca1e`, `feat/ai-voice-ca1` | Older copies of CA-1 | To drop, when the owner agrees. Saved in the backup |

Book_App: `main` matches GitHub. One stash, "separate accounts for everyone (stopped by the owner)", is kept and backed up.

## Next step

Finish ca2-a: fit it to custom staff roles, full tests, push. Then bring in the newest `main` once, then ca2-b. Follow [the handoff](../waves/ca-1/HANDOFF.md): state, first steps, and the build plan for CA-1 to CA-8.

## Waiting for the owner

- Captured fields: may the AI write into empty contact fields by itself? Built as a setting per agent that is off, so staff approve every field.
- Plivo number, LiveKit project and Sarvam account, for CA-0 and the live part of CA-1.
- Choose how CA-1 goes live: merge with every switch off, or test on a separate deployment first.
- Run `gh auth login`, so pull requests can be opened from this laptop.
- Agree to delete the older CA-1 copies.
- Decide whether the bake-off tools may go on GitHub.
- Approve merging pull request 269. Release freeze: 29 December 2026 to 1 January 2027.
