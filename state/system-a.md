# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | Pull request 276 (feat/p4-shared-look, c1264da0): database tests still running, rest passed. Fully loaded screenshots being taken by GitHub on throwaway branch qa/p4-tour (run 51609921864; never merge, delete at the end) |
| 3. Inbox, Contacts, Home | A helper is cutting it on feat/p4-part-3-inbox (local, worktree p4-3-inbox) |
| 4. Campaigns, Templates, Automation, Instagram | Cut locally as 16f2a1c7 on feat/p4-part-4-campaigns; a follow-up is removing a new form.submitted event for web forms (it would run existing automations) and merging main; then review |
| 5. Khaga Ads Manager | Cut locally as fc15d0e7 on feat/p4-part-5-ads; type check, lint and unit tests passed; guardian review running (open point: two new Meta fields for WhatsApp Status ads never tried live) |
| 6. Settings and Khaga AI | A helper is cutting it on feat/p4-part-6-settings (local, worktree p4-6-settings) |
| 7. Analytics | A helper is cutting it on feat/p4-part-7-analytics (local, worktree p4-7-analytics) |
| 8. Online store, 18 migrations | Conflicts resolved in local/p4-trial-merge; not cut, not tested; needs a fresh database backup first |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Merge part 2 (pull request 276) once its checks and the look on screen are clean. Then review and release parts 3, 4 and 5 from the helpers; their brief is ../p4-brief.md in the worktrees folder. Run ../p4-img.cjs in each part: it lists pictures the code uses that are missing. Texts for parts 3 to 8 are translated (../p4-i18n) and go in with ../p4-keys.cjs --write, then npm run i18n:fill -- prune.

## To put back in later parts

- Part 3: menu link /contacts/calls. Part 7: /analytics/custom. Part 8: orders/customers, orders/abandoned, store/discounts, store/posts, store/files, and the full-window store editor in dashboard-shell.tsx.
- The trial still has the faults fixed in part 2 (menu item colours, stripBidi on notification titles, focus on touch, box outlines): keep part 2's version of the shared files.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
