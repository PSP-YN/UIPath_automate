# Original Idea and History — Workline

## Reconstructed intent

Provide a reusable workflow review layer for recurring operational work: validate structured inputs, run deterministic checks or optional local AI analysis, create a pending case, record human approval/rejection and preserve an event trail. The product is designed not to autonomously execute payments, send customer messages, provision accounts or alter external systems.

## Origins and evolution evidence

The repository README describes two Python local-first workflow demos and a Next.js workbench prototype inspired by a UiPath challenge. The catalog later expands to 12 workflows and the repository adds a Supabase workspace schema, role model, server-side RPCs and deployment steps.

## Current divergence

- README says signed-in operational workspace is self-contained and the Supabase project should be configured for invitation-based access.
- The inspected web login route creates custom HMAC sessions directly from caller-supplied email and role.
- The inspected callback only redirects and does not exchange an Auth invite code for a session.
- The inspected `web/src/lib/store/cases.ts` keeps case/event arrays in process memory and does not call the Supabase RPCs in the migration.

These are material differences between intended architecture and current source.

## Unknowns

No original customer interviews, pilot contract, revenue, user-retention or verified UiPath Maestro integration were found. README explicitly says this is not a deployed UiPath Maestro project.