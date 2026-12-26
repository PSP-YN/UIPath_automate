# API and Integration Audit — Workline

## Routes inspected

- `POST /api/auth/login`: parses caller-supplied email, optional role and name; builds actor and signs cookie. No Auth provider or invite validation.
- `POST /api/auth/logout`: clears custom cookie.
- `GET /api/session`: returns claims from custom cookie.
- `POST /api/runs`: validates workflow input, computes deterministic analysis, stores run.
- `GET /api/runs`: lists in-process run array filtered by workspace/status.
- `POST /api/runs/[id]/review`: reviewer/owner/admin cookie role can approve/reject.
- `GET /api/runs/[id]/events`: reads in-process event array.
- `GET /api/health`: service health.
- `GET /auth/callback`: only redirects to `next`; no Supabase PKCE code exchange was observed.

## Current storage integration

The inspected `web/src/lib/store/cases.ts` imports types only and uses module-scoped in-memory runs/events. It does not invoke Supabase client or RPC. The SQL migration and README operational guide are not sufficient to prove the running API writes durable records.

## Local Python integrations

- Standard-library SQLite local store.
- Optional Ollama at loopback addresses only.
- The rules engine is deterministic and local.
- No email/ERP/payment/support-ticket integration is connected.

## Recommendations

Use Supabase Auth, tenant/role lookup and one data-access service; do not maintain parallel custom HMAC identity and Supabase membership state. Add request limits, CSRF/origin policy, rate limits, structured errors and durable idempotency. No external action connector exists today.