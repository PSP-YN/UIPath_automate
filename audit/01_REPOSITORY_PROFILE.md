# Repository Profile — UIPath_automate / Workline

**Audit snapshot:** 26 December 2026 (Asia/Kolkata)  
**Repository:** PSP-YN/UIPath_automate (public, main, MIT).  
**Pre-audit source baseline:** current main contains audit summary; detailed app source inspected at that baseline.  
**Recursive tree:** 102 paths, not truncated.  
**Portfolio score:** 69/100 (relative prioritisation).

## Product identity

Workline is a human-in-the-loop workflow review workbench for small organisations. It includes 12 catalogue workflows (invoice review, support triage, purchase request, expense reimbursement, onboarding, leave, contract intake, lead qualification, sales quote, IT access, inventory reorder and policy exception), plus two Python local workflow demos.

## Technology

- Local Python CLI demos: Python standard library, SQLite, optional local Ollama model.
- Web workbench: Next.js 16.4.3, React 19.3, TypeScript, Zod, Vitest.
- Proposed operational storage/auth: Supabase Auth, PostgreSQL, RLS, server-side service-role RPC.
- Supabase migration defines workspace membership, runs, events and restricted submit/review RPCs.
- Web route tree includes auth/session, account setup, run submission, review, events and workspace pages.

## Critical architecture distinction

The repo currently contains three different implementations:
1. Local Python CLI demo with durable SQLite and local Ollama option.
2. Browser-only public demo with page-local sample input.
3. Invite-only web workspace with a custom signed cookie and an in-memory `cases.ts` store in inspected source.

The Supabase migration and README deployment instructions describe a database-backed invite workflow, but the current login/session and case-store code inspected here does not establish that the production web workspace actually uses those Supabase tables/RPCs.

## Audit limitation

Targeted source review of Python workflow engine/store, web auth/session/login, API run/review/events routes, in-memory store, Supabase migration and tests. No tests/build, hosted database, actual invite, or production site was exercised.