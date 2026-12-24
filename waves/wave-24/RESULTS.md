# Wave 24 results (2026-12-18)

PR: https://github.com/BodhinoxConnect/bodhinox_chat/pull/234 (branch feat/wave-24). PR #233 (wave 23) must be merged first.

## v1.5-j: website chat page agents

**Switch:** `WEBCHAT_AI_ENABLED` (web and worker, default off). It also needs `WEBCHAT_ENABLED`, the workspace setting AI > Channels > Website chat, and the widget's AI replies.

**Migration:** `20270302100000_widget_agent_rules` and `20270302100100_widget_agent_rules_validate` (no renames).

**Owner actions:**
- Install tabs: the master plan says they are "not behind the AI switch", but the rule is that nothing may change while a switch is off. The install tabs were put behind `WEBCHAT_AI_ENABLED`. To show them to everyone, record the exception in section 4 "Contradictions" of the master plan and revert the gate in `general-tab.tsx`.
- WordPress plugin 1.2.0 "Website chat" setting: left ungated. Each store opts in, and the setting changes nothing in the app. Say if you want it gated too.
- The new PHP file was not checked with `php -l` locally. Only CI checks it.

**Limits:**
- LiveFrame's live wiring (it passes the page agent to the greeting and starters) has no mounted test.
- The page agent is picked from the visitor's newest page when the AI replies, not from the page the message was sent on.
- A rule left empty by a deleted agent stays on the server and does nothing until an admin gives it an agent or removes it. The AI tab flags the rule and blocks Save until then.
