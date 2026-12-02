---
name: collaborate
description: Collaborate with teammates and peer workspaces via BUFI W2W channels, presence, proposals, and Yjs Document Duet notes.
---

# BUFI: collaborate

Use BUFI's collaborative work tools and CLI (`bufi collaborate` / `bufi w2w`) to coordinate across Personal, Team, and Workspace-to-Workspace (W2W) rooms without moving funds or approving payouts.

## When to use

- Inspect active collaboration identity and canonical room (`collaboration_identity`, `bufi collaborate identity`).
- Co-read and co-edit shared draft notes on invoices and reimbursements using optimistic CAS (`collaboration_document_duet_read`, `collaboration_document_duet_update`, `bufi collaborate duet-read`, `bufi collaborate duet-update`).
- Broadcast agent activity or coordinate with a counterparty workspace (`collaboration_presence`, `collaboration_message`, `collaboration_propose_document`, `bufi w2w message`).

## Rules

1. Always bind explicit `scope` (`personal`, `team`, or `w2w`). Never guess a workspace ID.
2. Read the current version with `collaboration_document_duet_read` before writing with `collaboration_document_duet_update`. On HTTP 409 conflict, re-read and merge instead of overwriting.
3. Respect `read_only` OAuth grants. Do not attempt mutating calls when connected read-only.
4. Messages and document proposals never execute payments or approve fund releases. Human sign-off stays inside BUFI.

Tools: `collaboration_identity`, `collaboration_connect`, `collaboration_disconnect`, `collaboration_message`, `collaboration_presence`, `collaboration_propose_document`, `collaboration_document_duet_read`, `collaboration_document_duet_update`.
