# M6 FA Setup Auditor Type Consumers

## Scope

Local source inspection on 2026-10-07 in m6, m6-functions, sovops-m6-default, ops-fm-doc and m6-reference. No deployed data or master configuration was checked; no application changes were made.

## Storage and options

Setup has two columns: financial-accounting:apfs-auditor-type maps to apfsAuditorType; financial-accounting:aefs-auditor-type maps to aefsAuditorType. Both persist in core/financial-accounting per projectNumber and agencyId via createCore/updateCore. Both master fields use the auditor-type value list: auditor-type:private (Private), auditor-type:sai (SAI), auditor-type:sai-delegated (SAI-delegated). The agency-accounting:auditor-type master field also references that list, though no literal frontend usage for that agency field was found.

## Direct consumers

- Setup select editing, model saving and audit lookup maps: financial-accounting-setup.component.ts and financial-accounting-setup.service.ts.
- Setup field rules and Complete Setup validation require the respective auditor type when APFS/AEFS Required is true. Turning the respective Required flag off clears its auditor type in the UI.
- Backend workflow/updateTaskResponseV2.js validates both fields for completion, checking nonblank values rather than comparing specific auditor type IDs in that function.
- Financial Accounting report displays resolved master names, includes values in text search and CSV exports (loaded rows and all migrated records), and classifies missing conditional fields as invalid. Source: financial-accounting-report.component.ts.
- Backend paginatedQuery.js includes both fields in invalid-item summary SQL.
- Project Data Validation dialog displays both stored fields; internal-dev/projectDataValidator.js checks conditional presence.
- FinancialAccountingProcessor formats both fields in audit history using current lookup maps; unknown values fall back to raw IDs.

## Separate review fields

APFS/AEFS review B.1 Type of Auditor uses apfs-review-response:* and aefs-review-response:* values. These are separate from setup auditor-type:* IDs. APFS review also compares sai-delegated/private response IDs to require Auditor Name. No direct setup auditor-type references were found in worker or document-generation source; do not infer review checklist values automatically change when setup master values change.

## Patch implications

- Rename labels while preserving IDs: update master value names; setup/report/audit labels resolving those IDs change. Historical audit labels may resolve through current lookup names.
- Change/add IDs: update master values/list plus decide migration mapping for existing apfsAuditorType/aefsAuditorType data. Verify labels for old data and existing audit history.
- Patch selected stored values: update only the intended project/agency records and APFS/AEFS side; no list edit is implied.
- The auditor-type list is shared by both setup sides and agency-accounting metadata. Review values require separate scope if the request includes them.

## Related

[[M6 FA Setup Edit Gating]]
[[M6 FA Setup Complete Alternate Eligibility]]
[[M6 FA Setup Loan Grant Number Consumers]]
[[M6 Project Workflows]]
