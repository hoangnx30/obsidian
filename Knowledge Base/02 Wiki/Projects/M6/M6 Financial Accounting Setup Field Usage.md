# M6 Financial Accounting Setup Field Usage

## Scope

Source inspection on 2026-10-21 of current local dev checkouts: Angular, Functions, Temporal worker, document service references. This describes implemented consumers, not verified deployed behavior. No application code or live data was changed.

## Fields and use points

Financial-accounting records are scoped by projectNumber and agencyId. Agency Name and Country are read-only display/context from project agencies; country also provides fiscal-year and PFM defaults.

| Setup field | Implemented use |
| --- | --- |
| Fiscal Year End | Defines agency fiscal calendar; used with project effectivity/closing milestones to generate annual monitoring records and with due-month offsets to calculate submission deadlines. Monitoring headers and letter payloads also use fiscal-year context. Country fiscal year is a fallback. |
| Loan/Grant Number | Required by frontend completion when either APFS or AEFS is required. Used in APFS/AEFS letter payloads, financing-instrument derivation for several letters, covenant follow-up letters, APFS disbursement reconciliation, reports and validation. |
| APFS Required | Selects agencies for APFS monitoring creation; enables dependent setup fields and conditional completion validation; controls monitoring display and PPR requirement/scoring behavior. All rows false reveals Non-submission of APFS. Migrated projects may still display history. |
| APFS Months Due after Fiscal Year | Integer 6-12, default 6. Used at monitoring creation to calculate dueDate from fiscal-year end. Later timeliness, lateness and workflow scheduling consume the persisted monitoring/task dates. |
| APFS Auditor Type | Conditional completion requirement, setup/audit display, Financial Accounting report/search/export and data quality validation. No direct worker routing or automatic review checklist population found. |
| APFS Accounting Standard | Conditional completion requirement; defaults from Country FM Assessment Financial Reporting Framework when blank. Monitoring header chooses Financial Closing Date for IDs containing cash/hybrid, otherwise Loan Closing Date. APFS deferment letter payload receives its resolved label. Also reporting/audit. |
| APFS Auditing Standard | Conditional completion requirement; defaults from Country FM Assessment External Audit Standards when blank; setup/audit and invalid-record validation. No direct workflow routing, automatic checklist population or document payload consumer found. |
| AEFS Required | Selects agencies for AEFS monitoring creation; enables dependent fields and validation; controls monitoring display and PPR requirement/scoring behavior, with historical-record exceptions. |
| AEFS Months Due after Fiscal Year | Integer 6-12, default 12. Same deadline role as APFS on AEFS creation. |
| AEFS Auditor Type | Same declaration/validation/report/audit role as APFS Auditor Type. Review Type of Auditor is separate review-response data. |
| AEFS Accounting Standard | Conditional completion requirement and PFM default. Monitoring header closing milestone selection is the same as APFS. Financial Accounting report/search/export and audit. No current caller found using this AEFS setup field in letter generation. |
| AEFS Auditing Standard | Same declaration/default/completion/audit/data-quality role as APFS Auditing Standard. |
| Non-submission Remarks | Shown when all agency APFS Required values are false. Optional control; autosaved under core/project.nonApfs.remark. Submit-to-review sends remarks as workflow input. |
| Link to the Legal Agreement | Same Non-submission condition; required valid HTTP(S) URL; autosaved under core/project.nonApfs.legalAgreementLink. Used for View Document and submit-to-review linkToLegalAgreement input. Reviewer resolves from Project Team Leader. |

## Lifecycle and limitations

Edits autosave agency setup records. Complete Setup first saves the records, then completes the lifecycle task. Successful non-cancelled FA setup completion starts the child create-apfs-aefs-monitoring workflow, whose activity reads required flags, agency fiscal year and configured offsets. Creating annual monitoring records and selecting which annual workflows to start are separate operations.

Changing setup does not establish a universal reconciliation contract for existing monitoring/tasks. The Temporal activity skips existing agency/project/fiscal-year keys; backend APFS creation also skips them. The backend AEFS creation service can correct existing monitoring dueDate when explicitly run. Do not promise that editing offsets recalculates all existing deadlines or existing task dates.

Accounting Standard changes the monitoring header closing-date source, but the inspected Temporal monitoring creation activity uses loan-closed to bound monitoring years, irrespective of Accounting Standard. This is a UI/creation distinction, not evidence of standard-driven worker scheduling.

Turning APFS Required off clears APFS Auditor Type, Accounting Standard, Auditing Standard and the shared loanGrantNumbers array, even if AEFS remains required. Turning AEFS Required off clears its three declaration fields.

Frontend completion requires Loan/Grant Number for AEFS. Functions updateTaskResponseV2.validateFaSetupCompletionRecords checks Loan/Grant Number only in the APFS branch, leaving an AEFS backend validation gap.

supportingDocs is declared and preserved by the setup service, but no upload control or downstream business consumer was found in the setup screen. The nonSubmissionRemarks/nonSubmissionLegalAgreementLink properties declared on the agency interface are not the current autosave destination; the form uses core/project.nonApfs.

## Source anchors

Paths are relative to the M6 workspace.

- m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.ts — complete field list, completion guards, checkbox resets and project nonApfs autosave.
- Same directory financial-accounting-setup.service.ts — persistence, country defaults, rule lookup maps and due-month defaults.
- Sibling apfs-monitoring/apfs-monitoring.component.ts and aefs-monitoring/aefs-monitoring.component.ts — required-agency display, standard labels and closing milestone selection.
- sovops-m6-default/src/workflows/fa-reporting-auditing-setup.ts — completion child-workflow trigger.
- sovops-m6-default/src/activities/fa-monitoring-creation.ts — flag filtering, fiscal calendar, offsets, duplicate skipping and record creation.
- m6-functions/src/services/m3ProjectDataService.js and services/aefs/aefsService.js — backend creation and different existing-record handling.
- m6-functions/src/services/pprCalculationService.js — required flags and historical scoring exceptions.
- m6-functions/src/functions/workflow/updateTaskResponseV2.js — completion checks.
- m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.service.ts — deferment accounting standard and letter payloads.
- m6/src/app/features/report/report-detail/financial-accounting-report/financial-accounting-report.component.ts — report/search/export/invalid fields.

## Related

- [[M6 FA Setup Auditor Type Consumers]]
- [[M6 FA Setup Loan Grant Number Consumers]]
- [[M6 FA Setup Country FM Standard Defaults]]
- [[M6 Configurable APFS AEFS Due Months]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 Project Workflows]]
