# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | Merged as 765fdd20 (pull request 275, all checks passed; tag live-before-redesign-part-1-2026-12-24); Railway deploy waiting, not confirmed live |
| 2. Shared look | Local commits 37581c87 and 5692e13c on feat/p4-shared-look, plus uncommitted review fixes; type check, unit tests and lint passed before the fixes; guardian review done (12 findings, fixed except language catch-up); browser tests and look on screen running; not pushed. Delete e2e/zz-tour.spec.ts before committing |
| 3. Inbox, Contacts, Home | Conflicts resolved and sample screens removed in the local branch local/p4-trial-merge (never pushed or merged); not fully tested |
| 4. Campaigns, Templates, Automation, Instagram | same |
| 5. Khaga Ads Manager | same |
| 6. Settings and Khaga AI | same |
| 7. Analytics | same; conflicts resolved, not tested |
| 8. Online store, 18 migrations | same |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Confirm web and worker run 765fdd20 on Railway. Finish part 2: fix type check and review findings, unit tests, lint, pull request. Texts for parts 3 to 8 are translated (../p4-i18n) and go in with ../p4-keys.cjs --write, then npm run i18n:fill -- prune.

## To put back in later parts

- Part 3: menu link /contacts/calls. Part 7: /analytics/custom. Part 8: orders/customers, orders/abandoned, store/discounts, store/posts, store/files, and the full-window store editor in dashboard-shell.tsx.
- The trial still has the faults fixed in part 2 (menu item colours, stripBidi on notification titles, focus on touch, box outlines): keep part 2's version of the shared files.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
