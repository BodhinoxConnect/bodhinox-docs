# Wave 19

**Status:** Finished and merged
**Pull request:** [#229](https://github.com/BodhinoxConnect/bodhinox_chat/pull/229), merged 2026-12-17 as `83edae3e`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.5-d | AI replies with buttons, lists, saved messages and approved templates | L | Done | [#229](https://github.com/BodhinoxConnect/bodhinox_chat/pull/229) `83edae3e` |
| v2.1-d | CRM connections framework and HubSpot | L | Done | [#229](https://github.com/BodhinoxConnect/bodhinox_chat/pull/229) `83edae3e` |

## What was built

### v1.5-d: AI replies with buttons, lists, saved messages and approved templates
- **Closes:** AI replies with buttons, lists and approved templates.
- **Built:** The foundation for e, f and g. The model may append one control block `[[ACTION {json}]]` (buttons, list, or an asset by short id); it is always stripped before sending and dropped if malformed. Table `ai_agent_assets` is the owner's allowed list per agent.
- **Switch:** `AI_RICH_REPLIES_ENABLED` plus the per-agent switch.

### v2.1-d: CRM connections framework and HubSpot
- **Closes:** CRM connections (framework and HubSpot).
- **Built:** Tables `crm_connections` (credentials in a worker-only encrypted column), `crm_record_links`, `crm_sync_log` (ids and codes only, 90 days). A `CrmAdapter` interface, registry, OAuth connect and callback (PKCE, signed state bound to session and workspace), worker-side token refresh under a lock, HTTP through the safe fetch with a fixed host allow-list, and `queueCrmSync` → job `crm.sync` with `dispatchOnce`.
- **Switch:** `CRM_HUBSPOT_ENABLED` (+ client id and secret).

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
