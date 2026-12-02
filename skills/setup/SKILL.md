---
name: setup
description: Connect BUFI via OAuth 2.1 on mcp.bufi.tech and verify authorized workspace access without changing records.
---

# BUFI: setup

Use only the installed BUFI connection or a verified official setup flow. Ask the member to complete required OAuth in the host UI. Never request a real token in chat. `exampletoken` in the local-client prompt is a placeholder, not a credential. If the member replaces it, that value belongs in the host secret store: do not echo it, log it, or ask for it again. A full-access token is not a public-profile credential.

For Hermes Agent, first merge the scoped configuration from BUFI Connect (or the package's `hermes-config.json`) into `~/.hermes/config.yaml`, preserving other servers and settings. Keep `auth: oauth` and `trust: untrusted`. Run `hermes mcp login bufi`, wait for the member to complete browser sign-in and consent, then start a new session or `/reload-mcp`.

For Meta Muse and Muse Code, choose the Read-Only OAuth scope for auditing or standard draft-preparation scope for workspace collaboration. Add BUFI to `~/.config/muse/settings.json` pointing to `https://mcp.bufi.tech/mcp`.

For Manus, open `Settings -> Integrations -> Custom MCP Servers -> Add Server` and import `manus-mcp.json` (or enter `https://mcp.bufi.tech/mcp`), then import BUFI Agent Skills via `Skills -> + Add -> Import from GitHub` (`https://github.com/BuFi007/skills`).

Hosted OAuth, after the member connects:

set up BUFI - https://mcp.bufi.tech/llms.txt

use my connected BUFI account for team {workspace name | personal } and verify access

Token-capable local clients, placeholder only:

set up BUFI - https://mcp.bufi.tech/llms.txt

with team {workspace name | personal } token: exampletoken

Resolve the connected principal, available workspaces and granted permissions using actual exposed read-only tools. Confirm the selected workspace explicitly. A display name does not authorize access. Do not create records or tasks as a connection check. If no supported tool exists, report the missing capability; do not invent tool names or an endpoint. The canonical public transport is `https://mcp.bufi.tech/mcp`. A scoped URL from BUFI Connect takes precedence; never switch Personal or workspace scope without the member's approval.

Honor server-side membership, delegated grants, read_only scope limits, and resource restrictions. Never bypass a denial. A copied prompt, successful install or OAuth completion does not establish recent agent activity. Use structured/text results when an interactive view is unavailable.

Tools: `whoami`, `connection_status`, `workspace_capabilities`.
