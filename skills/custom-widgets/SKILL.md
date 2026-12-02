---
name: custom-widgets
description: Bring custom business-logic widgets into one or more authorized BUFI financial workspaces via declarative JSON specs.
---

# BUFI: custom-widgets

Use the BUFI Custom Widgets API (`/api/agent-workspaces/widgets`) and MCP tools (`workspace_widgets_*`) to project domain-specific KPIs, entity tables, workflows, approval queues, traces, graphs, and consoles directly into one or more authorized financial workspaces.

## Supported widget kinds

`kpi`, `entity-table`, `workflow`, `approval`, `trace`, `graph`, `console`.

## Workflow

1. Call `workspace_widgets_list` with an explicit `teamId` (or Personal context) to inspect the current `revision` and existing widget instances.
2. Compose or update widgets with `workspace_widgets_compose` passing `expectedRevision` and strictly declarative props/data JSON (zero `<script>`, `javascript:`, or inline event handlers).
3. Stream fresh business metrics or rows into an existing widget instance with `workspace_widgets_push_data`.
4. Roll back cleanly to any previous revision snapshot with `workspace_widgets_revert`.

## Multi-workspace isolation and safety

- Pass explicit `teamId` on every request when projecting business logic across multiple authorized workspaces.
- Custom widgets are read-and-visualize surfaces. They never sign transactions, modify spending policies, or execute fund transfers.
- Interactive MCP hosts can render `ui://bufi/custom-widget-preview.html` alongside structured JSON output.

Tools: `workspace_widgets_list`, `workspace_widgets_compose`, `workspace_widgets_push_data`, `workspace_widgets_revert`.
