# Testing and Quality Assurance — Workline

## Test assets observed

- `tests/test_workflows.py`: 11 Python unittest methods are present.
- `web/src/lib/workflow-engine.test.ts`: TypeScript workflow-engine tests are present.
- `web/package.json` defines Vitest, lint, typecheck, build scripts.
- Supabase migration defines SQL invariants and service-role RPCs.
- A test file inventory and current CI run were not exhaustively inspected.

## Python test coverage observed

- Invoice total equals subtotal + tax.
- Input validation and due-date ordering.
- Idempotent duplicate and changed-input handling.
- Human approval required and only once.
- Rejection does not create approved artifact.
- Support triage category/priority and draft does not send.
- Local model JSON validation and loopback Ollama URL.
- Model category allowlist and unknown engine handling.
- Failed model run/retry.

## Audit session result

- Python tests executed: 0.
- Vitest: NOT RUN.
- ESLint: NOT RUN.
- Typecheck: NOT RUN.
- Next production build: NOT RUN.
- Supabase migration replay: NOT RUN.
- Live invite/Auth/RLS/DB RPC: NOT RUN.
- Deployed Vercel acceptance: NOT RUN.

## Required P0 tests

1. Anonymous request cannot mint any session, any role or any email identity.
2. Missing `SESSION_SECRET` aborts production startup.
3. Forged cookie with former fallback key is rejected after key rotation.
4. Supabase invite PKCE callback establishes session only for invited Auth user.
5. Requested role in client JSON is ignored; role must come from workspace_members.
6. Inactive/removed workspace member loses access immediately.
7. Workspace UUID and actor ID always match Supabase UUIDs.
8. Cross-workspace reads/reviews are denied by RLS and API scope.
9. Data survives server restart/redeploy and is consistent across two instances.
10. Reviewer decisions are durable and audit events append-only.
11. Concurrent duplicate submission/review remains idempotent in database.
12. Approval is only a manual artifact; no external payment, message, order or account action is invoked.

## Additional quality tests

- Decimal money and currency boundary tests.
- PDF/document upload limits and untrusted text/prompt-injection handling if ingestion is added.
- Keyboard/screen-reader/responsive tests.
- Local Ollama unavailable/slow/malformed-response handling.
- SQLite locking/concurrent writes and recovery.
- Sensitive data redaction from logs and audit data.