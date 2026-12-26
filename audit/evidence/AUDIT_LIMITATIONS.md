# Audit Limitations — Workline

1. Remote GitHub API cannot view local uncommitted/ignored files or unpushed/local-only branches.
2. No Python tests, Vitest, lint, typecheck or build were executed.
3. No live Supabase Auth invite, callback, session, RLS or service-role RPC was executed.
4. No hosted deployment or live URL behavior was checked.
5. No session forgery was attempted; auth defect is established by source flow and a known fallback literal.
6. No production logs, secrets, session cookies or user data were accessed.
7. No full accessibility, load, concurrency, backup/restore or penetration test was performed.
8. No real business SOPs, invoice corpus, employee/support records or customer interviews were obtained.
9. No paid pilot, revenue, retention, customer savings or unit economics was verified.
10. No app code, database, deployment, secrets or Actions settings were modified by this audit.