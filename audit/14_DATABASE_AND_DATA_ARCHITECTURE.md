# Database and Data Architecture — Workline

## Supabase schema present

Migration creates:
- `workspaces`
- `workspace_members`
- `workflow_runs`
- `workflow_events`

It enables and FORCEs RLS on the tables, grants authenticated users select rights, and grants service_role select access. Writes are intended through service_role-only SECURITY DEFINER RPCs `submit_workflow` and `review_workflow`.

## Positive controls in migration

- Workspace membership table has composite primary key.
- Run rows have unique (workspace_id, idempotency_key).
- Status and workflow template allowlists are DB constraints.
- Input/analysis are JSON objects with size bounds.
- Submit RPC verifies actor is a workspace member, validates template/JSON and uses conflict-safe idempotency.
- Review RPC locks the run row, checks that actor is owner/admin/reviewer and that run is pending, then updates status and writes event.
- Direct public/anon/authenticated table mutation is revoked; RPC execution is restricted to service_role.

## Current code mismatch

- The active web store uses in-memory arrays and does not call the SQL RPCs.
- Custom session workspace ID is a string alias, not the UUID workspace ID created by migration.
- Login actor ID is generated or one of seeded `usr_...` personas; not a Supabase Auth UUID.
- Supabase `submit_workflow` expects an actual auth.users UUID in workspace_members. Current cookie actor does not establish one.
- Migration workspace membership needs a real Auth invite/UUID created out-of-band, but current custom login bypasses that model.

## Additional DB requirements

- Add workflow template version and input/analysis hash to support reproducibility.
- Protect approved artifacts and event rows from mutation/deletion at DB privilege/trigger level.
- Add retention/deletion workflow and evidence attachment metadata.
- Define data partitioning and backup/restore if many workspaces/tenants are introduced.

No database or migration was executed in this audit.