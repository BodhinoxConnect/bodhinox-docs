# Wave 23 results (2026-12-18)

Branch `feat/wave-23` (BodhinoxConnect/bodhinox_chat). Built on wave 22: PR 232 must be merged first.

## v1.5-h PayU payment links (`feat/v1-5-h`)

- **Switch:** `PAYU_ENABLED` (default off; set exactly `true` on web and worker). With it off nothing changes for users; the default-provider route answers 404 for every provider.
- **Migrations:** 4 additive, `20270301100000_payu_provider` .. `20270301100100_payu_provider_validate` (no renames needed).
- **Owner actions:**
  - Keep `PAYU_ENABLED` off until the PayU sandbox checks in `docs/runbooks/delayed-payments.md` are done (fetch and transactions paths and shapes, deactivate method, duplicate-invoice wording, not-found envelope, whether active flips to false at expiry, IST expiryDate). Then replace the docs-derived fixtures with scrubbed sandbox captures.
  - Before switching `PAYU_ENABLED` off after a workspace has sent PayU links, cancel or reconcile its open PayU links first: while off they block a new Razorpay link for the same order or appointment (Rollback line in `docs/deployment/railway.md`).
- **Limits:**
  - Every PayU API shape comes from PayU's public docs; nothing checked against a sandbox (switch-on precondition).
  - Integration health (`src/lib/platform/health.ts`) lists only Razorpay.
  - Translations in en, es, ko, pt, hi only; de, fr, zh, ar fall back.
  - Customer-payments table has no "PayU" source label; it shows the payu_ id.
  - `customer_payments_check1` is dropped by its auto-generated name, confirmed only on the local test database, not production.
  - A late PayU success PayU's own read cannot confirm opens `payment_unmatched` (`late_payment_unverified`); never cleared automatically.
  - `assertNoLiveLink` still counts PayU links while the switch is off (documented).

## v1.5-i AI in the website chat (`feat/v1-5-i`)

- **Switch:** `WEBCHAT_AI_ENABLED` (default off; needs `WEBCHAT_ENABLED`) + AI > Channels > Website chat + each widget's AI replies.
- **Migrations:** 3 additive, `20270301200000_webchat_ai`, `20270301200010_webchat_ai_agent_channels`, `20270301200100_webchat_ai_validate` (no renames needed).
- **Owner actions:** after deploy, set `WEBCHAT_AI_ENABLED=true` on Bodhinox-Worker, then Bodhinox-Web (`WEBCHAT_ENABLED` already on). In an internal workspace turn on AI > Channels > Website chat and one widget's AI replies with a small daily cap (railway.md switch-on order).
- **Limits:**
  - No Playwright spec `e2e/webchat-ai.spec.ts` (would need the switch on for the whole e2e server); integration tests cover the pipeline incl. chips.
  - No de/fr/zh/ar translations (those locales fall back to English).
  - `ai_configs.webchat_auto_reply_enabled` is always selected in readConfig (no output change).
  - Load test store-idempotency p95 limit stays 8 s.
  - `DAILY_SKIP_REASONS` now includes `webchat_limit` (web chat only).

## Integration notes

- Conflicts: docs only (functionality inventory, railway runbook, feature-flags); kept wave-22's newer order-taking lines and added v1.5-i's lines. `prisma/migration-checksums.json` taken from main and regenerated (12 added).
- Added a cross-tenant.routes case for `payments/payu/settings` and `payments/providers/default`; `replace('T', ' ')` in `payu.test.ts` changed to `replaceAll`.
