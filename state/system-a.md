# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | Pull request 276 (feat/p4-shared-look, c1264da0). All checks passed on f2221707; then two missing sign-in pictures and a phone icon gap were fixed, checks running again. Screens being retaken fully loaded before merge. e2e/zz-tour.spec.ts is a local throwaway, never commit it |
| 3. Inbox, Contacts, Home | A helper is cutting it on feat/p4-part-3-inbox (local, worktree p4-3-inbox) |
| 4. Campaigns, Templates, Automation, Instagram | A helper is cutting it on feat/p4-part-4-campaigns (local, worktree p4-4-campaigns) |
| 5. Khaga Ads Manager | A helper is cutting it on feat/p4-part-5-ads (local, worktree p4-5-ads) |
| 6. Settings and Khaga AI | Conflicts resolved in local/p4-trial-merge; not cut yet, not fully tested |
| 7. Analytics | same; conflicts resolved, not tested |
| 8. Online store, 18 migrations | same |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Merge part 2 (pull request 276) once its checks and the look on screen are clean. Then review and release parts 3, 4 and 5 from the helpers; their brief is ../p4-brief.md in the worktrees folder. Run ../p4-img.cjs in each part: it lists pictures the code uses that are missing. Texts for parts 3 to 8 are translated (../p4-i18n) and go in with ../p4-keys.cjs --write, then npm run i18n:fill -- prune.

## To put back in later parts

- Part 3: menu link /contacts/calls. Part 7: /analytics/custom. Part 8: orders/customers, orders/abandoned, store/discounts, store/posts, store/files, and the full-window store editor in dashboard-shell.tsx.
- The trial still has the faults fixed in part 2 (menu item colours, stripBidi on notification titles, focus on touch, box outlines): keep part 2's version of the shared files.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
