# Implementation Status — Workline

| Area | Status | Evidence / limitation |
|---|---|---|
| Local Python demo | Implemented | Standard-library rules and SQLite store; tests present. |
| Optional local AI | Implemented prototype | Ollama URL restricted to loopback; no real model run. |
| Web workflow catalogue | Implemented | 12 defined workflows and Zod validation/deterministic analysis. |
| Web authentication | BROKEN / CRITICAL | Login route accepts any valid email and caller-supplied role; known demo persona email grants fixed elevated role. |
| Session signing | BROKEN / CRITICAL | Predictable hardcoded fallback SESSION_SECRET used if env absent; no fail-closed startup guard. |
| Supabase Auth invite | NOT FUNCTIONAL IN CURRENT FLOW | Login route does not verify invite or Supabase Auth; callback only redirects and discards the authentication code flow. |
| Web role authorization | UNTRUSTWORTHY | Role comes from unverified login request and signed custom cookie. |
| Workspace database | NOT WIRED TO CURRENT CASE STORE | Supabase schema/RPC migration exists; active cases.ts uses in-memory arrays. |
| Persistence | IN-MEMORY WEB STORE | Cases/events do not survive process restart or scale across serverless instances. |
| Idempotency | Partially implemented | Python store checks workflow+case input; web memory store checks key+workspace only within process. |
| Audit log | Partially implemented | Python SQLite event log and web append-in-memory; Supabase event table not used by active store. |
| Tests | Present, not executed | Python unittest suite and web Vitest config; no test run in audit. |
| Production deployment | NOT APPROVED | README's live URL claim conflicts with no real auth/session/database wiring in source; current deployment state not checked. |