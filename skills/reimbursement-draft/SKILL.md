---
name: reimbursement-draft
description: Prepare a BUFI reimbursement draft with evidence for human review.
---

# BUFI: reimbursement draft

Confirm member, workspace, expense details, currency and evidence. Check for an existing draft before writing. Do not invent receipt contents or categorize uncertainty as verified. Use only actual permitted draft tools, preserve idempotency/version checks, and return draft/evidence references plus missing information. Preparation does not authorize reimbursement payment or approval.

Honor server-side membership, delegated grants and resource restrictions. Never bypass a denial. A copied prompt, successful install or OAuth completion does not establish recent agent activity. Use structured/text results when an interactive view is unavailable.

Tools: `document.ingest_dump`, `document.get_dump_result`, `reimbursement.draft_from_dump`, `reimbursement.create_draft`, `reimbursement.add_line_items`, `reimbursement.attach_proofs`, `reimbursement.update_lines`, `reimbursement.set_payer`, `reimbursement.set_destination`, `reimbursement.preview`.
