---
name: preparation-task
description: Check or start a specifically bounded BUFI preparation task and retrieve its result.
---

# BUFI: preparation task

Use only enumerated preparation task types exposed by the reviewed public profile. Do not use generic execution or hidden operations. Confirm workspace, objective and allowed output before starting; preserve task attribution and idempotency. Record the returned task ID, retrieve status and results with actual tools, and describe running, completed and failed states accurately. Never imply the host can receive events or be dispatched by BUFI without verified support. No payment, transfer, trade or fund-releasing approval may be queued indirectly.

Honor server-side membership, delegated grants and resource restrictions. Never bypass a denial. A copied prompt, successful install or OAuth completion does not establish recent agent activity. Use structured/text results when an interactive view is unavailable.

Tools: `document.ingest_dump` (starts extraction and returns its id), `document.get_dump_result`, `document.get_dump_candidate`.
