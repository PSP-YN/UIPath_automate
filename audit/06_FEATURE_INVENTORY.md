# Feature Inventory — Workline

| Capability | Evidence | Status | Verification boundary |
|---|---|---|---|
| Python invoice review | `workflow_demo/service.py`, `agents.py`, SQLite store | Implemented local demo | Deterministic rules; no accounting-system integration. |
| Python support triage | Same local pipeline | Implemented local demo | Draft only; no message sent. |
| Idempotent local case creation/retry | SQLite `workflow_demo/store.py` | Implemented in code | Concurrency and crash-recovery tests needed. |
| Optional local Ollama | Loopback-only HTTP call and response validation | Implemented optional demo | No remote host allowed by code; real local model not tested. |
| 12-workflow browser catalogue | Catalog JSON + deterministic TypeScript engine | Implemented in repo | Coverage/accuracy needs workflow-specific benchmark. |
| Public interactive demo | Page-local state | Implemented prototype | Not durable/operational. |
| Custom signed web session | `session.ts`, login route | CRITICAL AUTH DEFECT | Login endpoint trusts caller-supplied email/role; default HMAC secret is predictable. |
| Supabase invite/auth | Migration/docs; callback and login routes | NOT CONNECTED / CONTRADICTED BY SOURCE | Callback only redirects; login does not verify Supabase Auth. |
| Supabase workspace schema | Versioned migration with RLS and server RPCs | CONFIGURED IN SQL | Current app store does not call these RPCs in inspected code. |
| Web case persistence | `web/src/lib/store/cases.ts` | IN-MEMORY ONLY IN INSPECTED IMPLEMENTATION | State resets on process restart and is not shared across instances. |
| Human review gate | Python store and web review route | Implemented as prototype | Web auth flaw makes role gate untrustworthy. |
| Audit/event history | Local SQLite events / web memory array / DB schema | Partially implemented | Web history is neither durable nor tamper-evident in current code. |
| External workflow action | Explicitly no action executed | Not implemented by design | No payment, message, account or order mutation. |

## Important safety boundary

Approving a Workline case generates an approval artifact or manual instruction only. It does not execute the represented external action.