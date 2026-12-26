# DevOps and Deployment — Workline

## Repository deployment guidance

The README describes a Next.js app under `web/` and a separate Supabase project. It lists:
- Web root directory: `web`.
- Environment variables: Supabase URL, publishable/anon key and server-only service-role key.
- Supabase Auth public signups disabled; staff invited individually.
- Workspace owner membership seeded from the invited user's Auth UUID.
- Supabase migration applied through CLI.
- Vercel deployment after configuring callback URL.

The README also shows a live URL, while another section says the app is not connected to a hosted DB or deployed by default. Current live deployment was not checked; deployment claims conflict and must be revalidated.

## CI evidence

- A GitHub Actions workflow path exists in the repo.
- This audit did not execute or inspect a current successful Actions run.
- The user's account preference is to keep Actions disabled; this audit has not enabled workflows or triggered billing.

## Deployment blockers

1. Remove public unauthenticated role-minting login before any operational deployment.
2. Require `SESSION_SECRET` at startup; no hard-coded fallback.
3. Wire Supabase Auth invite callback, session and role membership; ensure no custom role override.
4. Wire web case data store to the versioned Supabase RPCs. In-memory store cannot support a shared production workspace.
5. Ensure the workspace id and actor ids are authentic UUIDs from Supabase.
6. Validate Vercel root, env config, production callback, Supabase migration history and live app behavior.
7. Establish backup/restore, incident response, retention and data deletion.
8. Keep local Python SQLite data clearly separated from web/production records.

## Change control

No deploy, migration, secret change, Actions activation, release or app source mutation was performed during this audit.