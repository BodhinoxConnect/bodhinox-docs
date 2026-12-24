# Wave 27 results (2026-12-19)

Bundle branch: `feat/wave-27` (head 0862d80b), built on `feat/wave-26` (PR #236, not merged yet) and origin/main 9c4ecaf7.
The PR is NOT open yet: open it only after wave 26 (PR #236) is merged. All switches below are off by default.

## v2.4-b: flow trigger when someone shares a post or reel in an Instagram DM (`feat/v2-4-b`)
- Switch: `IG_SHARE_TRIGGER_ENABLED` (web and worker, with `INSTAGRAM_ENABLED`). Off: behaviour unchanged except a stored `shared_post` marker, and a share with only a media id is stored as a share item.
- Migrations: 20270305100000_flow_ig_shared_post_trigger (flows_trigger_type_check superset + ig_shared_post, NOT VALID), 20270305100100 validate.
- Owner actions: capture the four share types once (see docs/deployment/railway.md), then set `IG_SHARE_TRIGGER_ENABLED=true` on Bodhinox-Web and Bodhinox-Worker and restart both.

## v2.4-i: several wordings of one DM (`feat/v2-4-i`)
- Switches: `DM_VARIATIONS_ENABLED` (web and worker) and build variable `NEXT_PUBLIC_DM_VARIATIONS_ENABLED`. Off: every step sends its first text, variant_index stays NULL.
- Migrations: 20270305200000 outbound_intents.variant_index (NOT VALID check), 20270305200010 validate, 20270305200020 flow_wording_cursors (forced RLS, worker writes only).

## v2.4-g: send leads to Mailchimp (`feat/v2-4-g`)
- Switches: `EMAIL_TOOLS_ENABLED` (web and worker) and build variable `NEXT_PUBLIC_EMAIL_TOOLS_ENABLED`. Off: nothing changes; DELETE of the key still works.
- Migrations: 20270305300000_email_tools (email_tool_connections, email_tool_pushes, web_forms check NOT VALID), 20270305300100 validate. No contact keys, so crm_merge_contacts needs no change.
- Owner actions: set `EMAIL_TOOLS_ENABLED=true` on Bodhinox-Worker and restart, then on Bodhinox-Web; set `NEXT_PUBLIC_EMAIL_TOOLS_ENABLED=true` as a web build variable and redeploy. Test once with a real Mailchimp test audience: new address shows pending; re-submitting reports done without changing the member.
- Limits: Mailchimp error titles ('Member Exists' etc.) not confirmed against live docs or a live account; an archived contact may be re-added as pending (new confirmation email); no Instagram support (step hidden/skipped); any button tap counts as consent (placement is the owner's job); leads while the key is refused or no audience is chosen are skipped with no retry; only the first 100 audiences are listed.

## Integration notes
- Conflicts: docs/deployment/railway.md (twice), .env.example, Dockerfile, docs/architecture/bodhinox-functionality.md, docs/release/feature-flags.md, prisma/schema.prisma; all pure additions, both sides kept.
- Added cross-tenant list cases for GET /api/integrations/email-tools and /pushes, and snapshots of both new tables.
- graphify update run in the bundle worktree (graph not tracked there).
