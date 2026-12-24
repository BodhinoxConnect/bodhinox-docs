# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | Pull request 275 (8ffde238) reviewed; 14 GitHub checks passed, database tests still running; not merged |
| 2. Shared look | Committed locally as 37581c87 on feat/p4-shared-look (worktree p4-2-look) with texts in all languages; type check and guardian review running; tests and look on screen not done; not pushed, no pull request yet |
| 3. Inbox, Contacts, Home | Conflicts resolved and sample screens removed in the local branch local/p4-trial-merge (never pushed or merged); not fully tested |
| 4. Campaigns, Templates, Automation, Instagram | same |
| 5. Khaga Ads Manager | same |
| 6. Settings and Khaga AI | same |
| 7. Analytics | same; conflicts resolved, not tested |
| 8. Online store, 18 migrations | same |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Merge part 1 when its checks are green. Finish part 2: fix type check and review findings, unit tests, lint, pull request. Texts for parts 3 to 8 are translated (../p4-i18n) and go in with ../p4-keys.cjs --write, then npm run i18n:fill -- prune.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
