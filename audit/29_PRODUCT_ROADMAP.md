# Product Roadmap — Workline

## Phase 0 — Contain security defects (P0)

- Disable custom login route that accepts arbitrary identity/role.
- Remove public demo personas from production.
- Remove the fallback HMAC secret; fail startup if SESSION_SECRET is absent, rotate any deployed key and invalidate all existing sessions.
- Complete Supabase Auth invite callback with PKCE exchange, secure session cookie and verified user.
- Enforce membership role from the database; ignore caller-provided role and workspace IDs.
- Do not accept real workflow data until the identity gate is independently verified.

## Phase 1 — Wire durable workspace (P1)

- Replace in-memory `cases.ts` store with Supabase service-role RPC calls on the server.
- Use Auth UUID and migration's real workspace UUID.
- Add tenant-scoped run/event queries and reliable audit history.
- Verify database idempotency and concurrent review behavior.
- Remove seed records from operational environment.

## Phase 2 — Finish vertical workflow product (P1)

Pick one buyer/use case first, such as invoice exception review for a small finance/procurement team or IT access request intake. Validate actual SOPs, approval matrices, evidence and exception rates with a partner.

## Phase 3 — Enterprise controls (P1/P2)

- Document retention, export, deletion, backups/restore and incident process.
- Add named users, SSO/MFA, granular role/permission matrix and independent maker-checker.
- Add versioned workflow templates/rules and auditable policy changes.
- Add document evidence and storage only after malware scanning and access control.

## Phase 4 — Measured integrations (P2)

Only after customer requests and approval governance:
- Add connectors using least-scope credentials.
- Require idempotency, retries, outbox and reconciliation.
- Keep execution disabled by default; a future integration must be individually risk-assessed and approved.
- Add monitoring and operational SLOs.

## Non-goals

Do not build generic RPA, payment automation, autonomous employee onboarding, automatic customer replies or broad agent orchestration before one repeat paid workflow is proven.