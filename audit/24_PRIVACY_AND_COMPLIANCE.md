# Privacy and Compliance — Workline

## Data classes

The workflows may handle supplier invoices, vendor identity, employee leave/onboarding, expense reimbursements, customer names/emails/messages, contracts, sales quotes, IT access requests and policy exceptions. Those can include financial, employment, contractual and personal information.

## Current data boundaries

- Python CLI default stores records locally in SQLite under the user's home data directory.
- Default rules engine performs local processing and sends no data externally.
- Optional Ollama engine only calls loopback addresses according to code.
- Public browser demo keeps sample input in page state only.
- Web operational workspace currently uses in-memory arrays in the inspected implementation, not the intended Supabase backend.
- The intended Supabase project would hold operational cases and reviewer events; the migration's actual connection to web routes is not established.

## Privacy risks

- Local SQLite data may be stored unencrypted depending on filesystem/disk configuration.
- Invoice/contract/customer content in memory, logs, browser state and exported JSON needs minimisation and retention controls.
- A future Supabase-backed app requires tenant access control, region/data residency decisions, backups, processor contracts, deletion/export and breach response.
- Audit trails should contain decision metadata and evidence references, not unnecessarily duplicate full sensitive documents.
- Do not use real payroll, bank, payment credentials, Aadhaar or unrelated identity data in the current prototype.
- Model prompts should receive only the minimal required fields; local inference reduces external disclosure but does not remove local endpoint/process privacy risks.

## Required controls

1. Data classification and approved workflow-specific field catalogue.
2. Retention and secure deletion policy per case type.
3. Export and data-subject request process where applicable.
4. Filesystem permissions and encrypted disk/backup for local CLI.
5. Supabase least privilege, project region, backup and processor review before real data.
6. Redacted structured logs and no full message/invoice dumps.
7. Clear staff notice and legitimate operational purpose before employee/customer information is processed.

No legal or DPDP compliance certification is made by this audit.