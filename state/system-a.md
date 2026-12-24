# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | Pull request 275 (8ffde238) reviewed; 14 GitHub checks passed, 1 still running; not merged |
| 2. Shared look | Cut from the trial into local branch feat/p4-shared-look (worktree p4-2-look), not committed; type check running; no pull request yet |
| 3. Inbox, Contacts, Home | Conflicts resolved and sample screens removed in the local branch local/p4-trial-merge (never pushed or merged); not fully tested |
| 4. Campaigns, Templates, Automation, Instagram | same |
| 5. Khaga Ads Manager | same |
| 6. Settings and Khaga AI | same |
| 7. Analytics | same; conflicts resolved, not tested |
| 8. Online store, 18 migrations | same |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Merge part 1 when its checks are green. Finish part 2: type check, texts (../p4-keys.cjs --write), unit tests, review, pull request.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
