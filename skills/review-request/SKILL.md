---
name: review-request
description: Prepare or submit a bounded request for human review without financial execution.
---

# BUFI: review request

Confirm the record version, evidence and intended authorized reviewer using actual BUFI context. Check that the exposed review-request operation cannot approve, pay, trade, transfer or enqueue those actions. If that guarantee is unavailable, prepare review text only and explain the limitation. Preserve attribution and idempotency, and return the request reference and pending human decision.

Honor server-side membership, delegated grants and resource restrictions. Never bypass a denial. A copied prompt, successful install or OAuth completion does not establish recent agent activity. Use structured/text results when an interactive view is unavailable.

Tools: `reimbursement.prepare_review`, `reimbursement.prepare_send`, `invoice.prepare_send`. Each tool returns a link for a person to review and confirm in BUFI, and none sends, approves, or pays.
