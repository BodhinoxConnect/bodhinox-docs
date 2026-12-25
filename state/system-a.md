# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

DONE 25 December 2026: System B's redesign (branch `V1_UI_Change_P4`) is live in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | LIVE 24 December 2026: 2767b133 (pull request 276), web and worker SUCCESS on Railway; tag live-before-redesign-part-2-2026-12-24 at 765fdd20 |
| 3. Inbox, Contacts, Home | LIVE 24 December 2026: f91b7709 (pull request 278), web and worker SUCCESS on Railway; tag live-before-redesign-part-3-2026-12-24 at 2767b133 |
| 4. Campaigns, Templates, Automation, Instagram | LIVE 24 December 2026: 3c4e9c1e (pull request 277), web and worker SUCCESS on Railway; tag live-before-redesign-part-4-2026-12-24 at f91b7709 |
| 5. Khaga Ads Manager | LIVE: 3b0e0d21 (pull request 279), web and worker both SUCCESS on Railway 25 December 2026; tag live-before-redesign-part-5-2026-12-24 |
| 6. Settings and Khaga AI | LIVE 0b1c5acf (pull request 281) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-part-6-2026-12-25 |
| 7. Analytics | LIVE fc3f4ee8 (pull request 280) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-part-7-2026-12-25 |
| 8. Online store, 18 migrations | LIVE b7e5b087 (pull request 282) 25 December 2026, migrate job, web and worker SUCCESS; released without a new database backup by the owner's decision; tag live-before-redesign-part-8-2026-12-25 |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

IN PROGRESS 25 December 2026: the remaining redesign items, approved by the owner that day ("Go ahead with all five"). Branch `feat/redesign-missed-items`, from main b7e5b087. In it: Settings > Shop (old links still work), date buttons that save the real date in five ready-made booking flows, chat link and QR code in Campaigns > Add campaign (the workspace's own number), a size that does not go with the chosen colour can be tapped and the colour changes, translations and clearer wording. Sample screens stay hidden. Checked on this computer: all unit tests, type check, 21 related browser tests, screens looked at on desktop and phone. Production build passes. Pull request 284 is MERGED as 253c2e52, all checks green, tag live-before-redesign-missed-items-2026-12-25 at b7e5b087. Database tests passed on this computer (5,462 passed, 11 skipped). Left: confirm web and worker SUCCESS on Railway, look at it live.

The store builder is complete in main; it opens only after a shop address is saved. Not checked live: a published shop and checkout, online payment, buyer sign-in. Release freeze 29 December 2026 to 1 January 2027.

## Waiting for the owner

A native speaker should read the new translations. (25 December 2026: the owner keeps all 10 manual Railway backups and does not want the daily backup now.)
