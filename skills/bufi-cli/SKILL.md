---
name: bufi-cli
description: Run local bufi CLI workflows in terminal environments where @bufinance/cli is already installed, keeping money approvals human-only.
---

# BUFI CLI

Use `bufi` commands only in local terminal sessions where the user has already installed `@bufinance/cli`. In hosted chat environments without a local terminal, call the connected BUFI MCP tools directly instead of running shell commands. Never install global packages automatically or ask the user to paste tokens in chat.

- Teammates in one workspace collaborate via `bufi collaborate` or `collaboration_*` on `{ kind: "team", teamId }`.
- Peer workspaces coordinate via `bufi w2w` only after an accepted BUFI Connect link.
- Custom business-logic widgets compose via `workspace_widgets_*`.
- `bufi payments prepare` and `bufi cards request` stop at `awaiting_approval`. Human approval stays on the yellow Agentic Decisions tray inside BUFI. Do not call `confirm_action`.
