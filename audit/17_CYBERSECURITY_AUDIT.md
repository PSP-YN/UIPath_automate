# Cybersecurity Audit — Workline

**Assessment:** targeted source-level review; not a penetration test.

## Findings

| ID | Severity | Finding | Remediation |
|---|---|---|---|
| WL-SEC-01 | Critical | Public login endpoint lets unauthenticated caller mint session with arbitrary email and owner/admin/reviewer role. | Supabase Auth invite verification; server-side role lookup; disable route until repaired. |
| WL-SEC-02 | Critical | Known default SESSION_SECRET allows anyone with source to forge accepted HMAC cookie when env missing. | Fail closed if SESSION_SECRET absent; high-entropy secret manager; rotation and invalidate all old sessions. |
| WL-SEC-03 | High | Supabase Auth callback only redirects and does not exchange invite PKCE code. | Implement official Supabase SSR callback, state/PKCE verification and secure cookie. |
| WL-SEC-04 | High | Web workflow store is in-memory, while README/migration imply database-backed operations/audit. | Wire all writes/reads/reviews to DB RPC; no memory store in production. |
| WL-SEC-05 | High | Custom workspace ID/user ID formats do not match UUIDs in Supabase schema. | Derive IDs exclusively from Supabase Auth and workspace membership. |
| WL-SEC-06 | High | Public persona quick-login exposes preconfigured admin/owner/reviewer personas. | Local demo only, absent from production bundle/route. |
| WL-SEC-07 | High | Operational audit trail is a mutable process-memory array in active web store. | Durable DB events, DB-level append-only grants/triggers and tamper-evident export. |
| WL-SEC-08 | Medium | Public web demo and custom session/workspace may share origin with operational route. | Isolate demo and operational workspace, explicit deployment separation and cookie scope. |
| WL-SEC-09 | Medium | No CSRF/origin or rate-limit test for login/review routes was executed. | Add origin validation, rate limiting, brute-force protection and tests. |
| WL-SEC-10 | Medium | Local Python SQLite DB and web case inputs may include sensitive invoice/customer data. | File permissions, encryption-at-rest options, retention/delete and backups. |

## Threat scenarios

- Attacker posts `{"email":"attacker@example.com","role":"admin"}` to login endpoint and receives admin cookie.
- Attacker forges any cookie using the known fallback HMAC key if production forgot SESSION_SECRET.
- Attacker uses seeded admin persona email to impersonate operations admin.
- An operator sees approval in one server process, then case disappears or differs on another instance because state is in memory.
- A user believes Supabase invite protects workspace but custom login route does not consult Supabase Auth.

## Release position

Do not place real operational, employee, financial, customer, contract or support data into the deployed web workspace until WL-SEC-01 and WL-SEC-02 are fixed and independently verified. No exploit was run in this audit; the weakness follows directly from source control flow.