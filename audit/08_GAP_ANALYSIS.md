# Gap Analysis — Workline

## P0 — Identity and privilege

- **WL-P0-01 — Unauthenticated role assignment.** `web/src/app/api/auth/login/route.ts` accepts an arbitrary valid email and one of owner/admin/reviewer/member, then calls `buildActorFromEmail` and signs a session. No Supabase Auth identity or invite verification occurs. Any unauthenticated caller can request admin/owner role.
- **WL-P0-02 — Predictable session-signing secret.** `web/src/lib/auth/session.ts` falls back to a literal known SESSION_SECRET if the environment variable is absent. Anyone who knows the source can mint a valid signed cookie with arbitrary role/user/workspace claims.
- **WL-P0-03 — Demo persona impersonation.** Public persona buttons use fixed internal addresses; anyone can enter as admin/owner/reviewer. That is suitable only for an explicitly isolated demo, never an operational workspace.
- **WL-P0-04 — Supabase invite flow mismatch.** README describes Supabase Auth invites and RLS. Current login endpoint does not use Supabase Auth; callback only redirects and does not exchange the invite code or establish a Supabase session.
- **WL-P0-05 — No durable trusted user/role lookup.** Role is embedded in an HMAC cookie built from caller input; there is no server-side membership lookup on each privileged request.

## P1 — Persistence and operational integrity

- **WL-P1-01 — Current web case store is in-memory.** `web/src/lib/store/cases.ts` mutates module-level arrays. The app does not call `submit_workflow` or `review_workflow` RPCs in the inspected path. Case/event data may vanish on restart, redeploy, cold start or instance change.
- **WL-P1-02 — Wrong workspace ID in custom session.** `DEFAULT_WORKSPACE_ID = "ws_workline_main"` is not the UUID workspace ID inserted by the Supabase migration (`7d380700-0f5a-4f3d-b48a-f942013f8172`). If the DB layer is connected without replacing the session builder, workspace member checks will not match.
- **WL-P1-03 — Seeded demo queue appears alongside operational UI.** Ensure demo records are not presented as real operational cases in a production workspace.
- **WL-P1-04 — No transaction outbox/worker or external action.** This is acceptable for v1 if approvals remain manual, but UI wording must not imply a payment/message/order was performed.
- **WL-P1-05 — Python local CLI review is single-user.** Local SQLite events have no actor identity, shared reviewer roles, encryption-at-rest or multi-user concurrency contract.

## P2 — Business and product depth

- Validate workflow templates against real customer SOPs and finance/legal controls.
- Add configurable rule versions, evidence attachments and workflow-specific approvals.
- Measure handling time, exception detection, reviewer agreement and false escalations.
- Define retention/export/deletion and data residency for business-sensitive inputs.