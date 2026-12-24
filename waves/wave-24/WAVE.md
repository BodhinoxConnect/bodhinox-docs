# Wave 24

**Status:** Finished and merged
**Pull request:** [#234](https://github.com/BodhinoxConnect/bodhinox_chat/pull/234), merged 2026-12-18 as `5443f08a`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.5-j | Website AI agent, part 2: per-page agents, AI name, install tabs | M | Done | [#234](https://github.com/BodhinoxConnect/bodhinox_chat/pull/234) `5443f08a` |

## What was built

### v1.5-j: Website AI agent, part 2: per-page agents, AI name, install tabs
- **Closes:** per-page agents, branding of the AI, WordPress and Shopify install.
- **Built:** Table `widget_agent_rules` (page pattern → agent, greeting, starter questions), matched on the server with v1.2-w7's glob matcher and only for allowed domains. `ai_display_name` and `ai_avatar`. Install page gains WordPress and Shopify instruction tabs. The existing WordPress plugin (v1.4-c) gains a "chat widget" setting that prints the snippet.
- **Switch:** `WEBCHAT_AI_ENABLED`.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
