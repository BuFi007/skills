---
name: invoice-draft
description: Prepare a BUFI invoice draft for human review, without issuing or collecting payment.
---

# BUFI: invoice draft

Confirm workspace, customer, currency, line items and supporting source data. Retrieve existing drafts to avoid duplicates. When preparing an Argentine ARCA fiscal invoice, check `arca_connection.status` and use `arca_connection.start`, `arca_connection.resume` or `arca_connection.cancel` to manage customer-owned ARCA onboarding, and pass `fiscalDocumentType`, `customerTaxId`, `receiveChain` and `receiveTokenSymbol` on `invoice.update_lines` when applicable. Verify B2B counterparty ERC-8004 identity and reputation via `get_workspace_reputation` when relevant. Use only a specifically permitted draft operation. Preserve server idempotency and version checks. Ask about missing material fields. Return the draft reference and remaining issues. Do not issue an invoice, execute payment, alter bank destinations, approve or release funds.

Honor server-side membership, delegated grants and resource restrictions. Never bypass a denial. A copied prompt, successful install or OAuth completion does not establish recent agent activity. Use structured/text results when an interactive view is unavailable.

Tools: `invoice.resolve_customer`, `invoice.draft_from_dump`, `invoice.update_lines`, `invoice.attach`, `invoice.preview`, `invoice.list`, `arca_connection.status`, `arca_connection.start`, `arca_connection.resume`, `arca_connection.cancel`, `get_workspace_reputation`.
