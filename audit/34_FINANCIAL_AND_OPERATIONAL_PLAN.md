# Financial and Operational Plan — Workline

## Revenue hypothesis

Annual per-workspace fee and workflow setup/onboarding. No price or forecast is grounded in customer willingness to pay.

## Cost drivers

- Customer discovery and process mapping.
- Workflow configuration and implementation.
- Hosting, Postgres, backups, logs and security monitoring.
- Support for workflow rule changes and approval exceptions.
- Optional local AI model hardware, support and inference time.
- Security/privacy/legal review and incident response.
- Integration maintenance and reconciliation once connectors are introduced.

## Operating model

- One named process owner at each customer.
- Customer approves workflow rules and reviewer authority.
- Clear runbook for failed analysis, retry, escalation, dispute and manual fallback.
- No external action executed by prototype; any future connector must have customer approval and an auditable execution boundary.
- Support role cannot silently alter workflow outcomes.
- Maintain separate dev, test and customer production data.

## Unit economics to measure

Implementation hours per workflow, reviewer minutes per case, false-positive/exception rate, support requests, cloud/storage per run, local AI compute cost and renewal value. Do not assume all workflows share one implementation or support cost.

No cloud bills, actual customer operating costs, price tests, gross margin, CAC or revenue were verified.