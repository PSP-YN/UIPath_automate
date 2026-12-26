# Risk Register — Workline

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| WL-R01 | Unauthenticated caller creates owner/admin session | Critical | Supabase invite-only Auth, server-side membership check, remove custom role login. |
| WL-R02 | Known default HMAC key permits cookie forgery | Critical | Require high-entropy secret, rotate and invalidate sessions. |
| WL-R03 | Demo personas exposed in production | Critical | Compile-time/deployment separation; no production quick-login. |
| WL-R04 | In-memory state loses/differs across instances | High | Durable Supabase RPC/store with idempotency and backup. |
| WL-R05 | Supabase migration not connected to active web store | High | One data-access layer and end-to-end DB acceptance. |
| WL-R06 | False positive invoice/support analysis | High | Deterministic checks, human evidence review and no external action. |
| WL-R07 | Model prompt injection in invoice/ticket text | High | Untrusted-input isolation, structured parsing and no tool permissions. |
| WL-R08 | Sensitive invoice/employee/customer content retained locally | High | Data minimisation, encrypted storage/backup, retention/deletion. |
| WL-R09 | Single reviewer/owner can approve own request | High | Separate maker/checker and policy-based threshold. |
| WL-R10 | Workflow rules misrepresent customer's actual policy | High | Customer sign-off, versioning and tested boundary cases. |
| WL-R11 | Local AI unavailable or malformed response | Medium | Deterministic fallback or fail-closed pending_review, retry and audit. |
| WL-R12 | No repeatable buyer demand vs Power Automate/UiPath | High | One paid narrow workflow and time-saved proof. |

Severity is preliminary and must be reassessed after authentication and persistence are fixed.