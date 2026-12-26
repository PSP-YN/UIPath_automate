# Authentication and Authorization — Workline

## Critical source findings

### Unauthenticated login creates privileged session

`web/src/app/api/auth/login/route.ts`:
- Accepts `email`, `role` and `name` from unauthenticated JSON.
- Allows requested role: owner, admin, reviewer or member.
- Calls `buildActorFromEmail` then `signSessionToken`.
- Does not authenticate with Supabase Auth, verify invitation, check `workspace_members` or require proof of email ownership.

`web/src/components/login-form.tsx` calls this endpoint directly and exposes role selection in the custom-account form.

### Predictable HMAC secret

`web/src/lib/auth/session.ts`:
`SESSION_SECRET = process.env.SESSION_SECRET || "workline-secure-default-key-production-ready-2026-ops-platform"`.

There is no observed production fail-closed check requiring a unique secret. If unset, session claims can be forged by anyone who knows the repository source.

### Supabase auth callback mismatch

`web/src/app/auth/callback/route.ts` only reads `next` and redirects. It does not exchange PKCE `code`, validate state or set a Supabase session. The README's invitation/password-setup process is therefore not implemented by this callback source.

## Role enforcement

Once the custom cookie is accepted, API routes check the role in that signed claim. This role gate is not meaningful because the unauthenticated login endpoint supplies the claim.

## Required fix

- Remove custom email/role login route from production.
- Enforce Supabase Auth invite-only session creation and callback code exchange.
- Query current workspace membership and role on the server for each sensitive action.
- Require SESSION_SECRET at startup even for local web workspace mode; never provide a known fallback.
- Use unique UUID actor from Auth and workspace ID from database.
- Separate demo personas into a local-only build/route protected by explicit demo mode.
- Add tests: anonymous login role injection, admin persona impersonation, forged cookie, missing secret, expired session, revoked membership, cross-workspace and self-approval.