# M6 FA Setup Loan Grant Number Consumers

## Scope

Source inspection on 2026-10-06: frontend worktree `m6-worktrees/apfs-aefs-required-agencies`, backend `m6-functions`, and worker `sovops-m6-default`. Findings describe these local checkouts, not verified deployed behavior.

## Data source

Financial Accounting Setup stores `loanGrantNumbers: string[]` in `core/financial-accounting` per project number and agency ID. Options come from M3 `core/financing`, using loan/grant product types and approval numbers prefixed with L/G. Non-migrated projects filter effective products; migrated projects omit that status filter.

## Consumers

- APFS document payloads: reminder, follow-up, acceptance/rejection, deferment response and memo. Agency numbers are joined with ` / `.
- APFS and AEFS review completion: `generateApfsLetterRequestBody` / `generateAefsLetterRequestBody` use the agency setup numbers. Their prefixes also derive `Loan`, `Grant`, or `Loan and Grant` in document financing-instrument fields, falling back to the project value.
- AEFS follow-up letter uses the same agency setup numbers.
- Financial Covenants and Financial Management Covenants follow-up letters use the responsible agency's financial-accounting record. The FC response-letter caller is commented out.
- APFS Disbursement Reconciliation loads setup numbers by project and monitoring agency. It compares normalized numeric identifiers against extracted `loanGrantList` for the mismatch banner and the read-only `Reported?` checkbox. An empty setup list skips mismatch detection.
- Financial Accounting report displays, searches and exports the numbers; missing numbers contribute to invalid-record classification. Project Data Validation also exposes the field; audit-trail rendering names/formats it.
- Frontend Complete Setup requires numbers if APFS or AEFS is required. The inspected backend `updateTaskResponseV2.js` checks them for APFS only, exposing an AEFS frontend/backend validation difference.

## Additional behavior

Turning APFS Required off currently clears `loanGrantNumbers`, even if AEFS remains required. This can trigger the frontend AEFS completion guard and affect consumers above.

No exact `loanGrantNumbers` field references were found in the inspected worker source. The field is not directly used there as a workflow identity or due-date input; loan-closing/effectivity milestone references are separate data.

## Source anchors

All frontend paths below are relative to `m6-worktrees/apfs-aefs-required-agencies/src/app/`:

- `features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.service.ts`
- `features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.service.ts`
- `features/project/project-detail/apfs/apfs-review/apfs-review.component.ts`
- `features/project/project-detail/aefs/aefs-review/aefs-review.component.ts`
- `features/project/project-detail/aefs/aefs-submission-review-monitoring/aefs-submission-review-monitoring.service.ts`
- `features/project/project-detail/apfs/disbursement-recon/disbursement-recon.component.ts`
- `features/report/report-detail/financial-accounting-report/financial-accounting-report.component.ts`

## Related

- [[M6 FA Setup AEFS Loan Grant Completion Guard]]
- [[M6 APFS Disbursement Reconciliation Header Agency]]
- [[M6 Project Workflows]]
