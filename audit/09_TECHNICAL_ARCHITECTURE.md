# Technical Architecture — Workline

## Intended architecture in documentation

```mermaid
flowchart TD
  Staff[Invited staff user] --> AUTH[Supabase Auth]
  AUTH --> SESSION[Verified server session]
  SESSION --> API[Next.js workflow API]
  API --> MEMBERSHIP[workspace_members role lookup]
  MEMBERSHIP --> ENGINE[Deterministic workflow engine]
  ENGINE --> REVIEW[Human reviewer]
  API --> RPC[Server-only submit/review RPC]
  RPC --> DB[(Supabase Postgres)]
  DB --> EVENTS[workflow_events audit trail]
  PY[Local Python demo] --> SQLITE[(Local SQLite)]
  PY --> OLLAMA[Optional loopback Ollama]
```

## Current implementation inspected

The actual web flow currently uses:
- POST `/api/auth/login` to sign an HMAC cookie from caller-provided email/role.
- `requireWorkspaceActor()` to trust the signed custom cookie, without a Supabase Auth membership lookup.
- `web/src/lib/store/cases.ts` module arrays for runs/events.
- Supabase migration/RPC files that are not invoked by these store functions.

## Recommended target

1. Supabase Auth invite callback must exchange the PKCE code and establish the official auth session.
2. Every API route derives user ID from verified Supabase session and queries `workspace_members` server-side; never accept role/email/user/workspace ID from request body.
3. Store all web cases/events in Postgres through the reviewed RPCs; delete in-memory fallback from production build.
4. Use database UUID workspace ID from membership, not a hardcoded string.
5. Keep service-role key server-side in a narrowly scoped service module; do not use it to bypass validation.
6. Bind approval records to exact case version/input hash and distinct reviewer identity.
7. Preserve strict no-external-action policy until each workflow has its own audited connector, idempotency and reversal/compensation design.

## Local Python demo architecture

Keep the default Python rules engine and SQLite local-only; optional Ollama call must remain loopback-only. Document that local SQLite is not a shared enterprise workflow service.