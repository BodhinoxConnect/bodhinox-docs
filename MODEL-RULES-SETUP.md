# New model rules: what to do on Systems B, C and D

**Date:** 31 December 2026. System A already works this way. It takes about 3 minutes on each laptop.

## The rules

| Model | Effort | Used for |
|---|---|---|
| Haiku | medium or high | Small regular work without coding, handoff notes, everything else that is not coding |
| Sonnet | medium only | Low to medium coding |
| Opus | low | Medium to complex coding |
| Opus | medium | Hard, complex, security and the most important work, and every review |
| Fable, and Opus at high effort | never | Only when you ask for it in the chat |

If a worker fails once, the next stronger one takes the job.

## Steps

Do these on each laptop, in PowerShell.

1. Get the new plugin:

   ```powershell
   claude plugin marketplace update bodhinox
   ```

   ```powershell
   claude plugin update bodhinox-usage@bodhinox
   ```

2. Close Claude and open it again, so that the new version is loaded. Chats that were already open keep the old rules until then.
3. In the new chat, type the line for that laptop:
   - Bravo: `/system b`
   - Charlie: `/system c`
   - Delta: `/system d`

   This writes the rules into `.claude/CLAUDE.md` in your user folder and sets the normal effort to medium in `.claude/settings.json`. It first saves copies of both files in `.claude/bodhinox-usage`, in a folder whose name starts with `old-settings`.
4. The project's own files (`CLAUDE.md` and `docs/systems/RULES.md`) come with the next update of the main folder from GitHub, once the pull request with these rules is merged.

## Check that it worked

1. This command must show version 1.0.24 or newer:

   ```powershell
   (Invoke-RestMethod http://127.0.0.1:4777/api/health).version
   ```

   If it still shows an older version, restart the laptop and open Claude again.
2. Open http://127.0.0.1:4777. In **Agents**, the model is the heading and the task is below it. Five agents show before the list scrolls. After **Storage** there is a count of live agents.
3. Ask Claude: "Which models may you use, and for what?" The answer must match the table above.

## What changed in the plugin

- Six workers instead of eight: finder and helper (Haiku), tester (Sonnet medium), maker (Opus low), builder and guardian (Opus medium). Runner and typist are gone.
- A worker on Fable or at high effort on Opus is refused unless you asked for it.
- Haiku writes the handoff notes.
