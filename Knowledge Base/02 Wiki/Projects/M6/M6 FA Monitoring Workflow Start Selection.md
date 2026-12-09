# M6 FA Monitoring Workflow Start Selection

## Status

Implemented on 2026-09-06. This selection runs after successful [[M6 Project Workflows|Financial Accounting Reporting and Auditing Setup]] completion. Monitoring-row creation/upsert and workflow-start selection are separate phases.

## Proposed decision matrix

For migrated projects, use the fixed migration boundary year 2026:

- Fiscal year greater than 2026: do not start APFS or AEFS from setup completion.
- Fiscal year equal to 2026: always start AEFS. Start APFS at `reminder-letter-review` when due after 2026-08-22, otherwise at `documents-upload`.
- Fiscal year below 2026: start only when the monitoring is not yet submitted, or is submitted and its review is not yet reviewed/under review. Eligible APFS starts at `documents-upload`; eligible AEFS starts at its definition default `documents-upload` stage.

For non-migrated projects, start APFS and AEFS only for the runtime current year.

The exact submitted status literal is `submission-status:submitted`; `submission-status:submutted` is a typo and does not occur in the inspected source.

## Confirmed decisions - 2026-09-06

- Migrated fiscal year 2026 starts regardless of submission/review status; the business invariant is that these records cannot already be complete when setup completion runs. Deleted-record and existing-workflow guards still apply.
- `apfsRequired === true` / `aefsRequired === true` remains the eligibility gate.
- Historical submitted-but-not-reviewed records intentionally restart at Documents Upload so the user repeats the upload step.
- The APFS definition will be updated so `from.inputs.startStage == 'documents-upload'` selects Documents Upload before the default Reminder Letter Review branch.
- Soft-deleted monitoring is excluded.
- Existing workflow instances are checked in addition to the deterministic Temporal workflow ID.
- The cutoff is inclusive through 2026-08-22 23:59:59 UTC.
- Future monitoring years are intentionally handled by the existing annual cron starter.
- The setup-completion APFS workflow ID already follows `${projectNumber}:apfs:${apfsMonitoringId}`; AEFS uses the equivalent pattern.

## Implementation considerations

- Historical selection cannot remain inside the effectivity-to-closing generation loop. Existing pre-2026 records outside that range are otherwise invisible; evaluate existing monitoring independently, then apply the strict Required gate.
- Query and selector should both protect against `deleted === true` so a future query change cannot re-enable deleted rows.
- Definition source and the deployed Cosmos definition must be updated together; the repository APFS definition currently has a fixed Reminder Letter Review start.
- Existing-instance detection should be batched by project and indexed by workflow code plus monitoring id, avoiding one Cosmos query per candidate.
- Normalize `fiscalYearEnded` to a validated integer and compare numeric Unix-second due dates against the UTC cutoff.
- The activity uses `getUTCFullYear()` for non-migrated current-year selection. The year was deliberately not added to the workflow activity command because changing activity arguments for already-deployed histories requires Temporal versioning; an activity retry spanning the UTC New Year boundary remains a very small edge case.

## Implementation update - 2026-09-06

The Temporal activity now reconciles APFS/AEFS monitoring records first, preserving existing required-agency records even when historical years lie outside the generated effectivity-to-closing range. It excludes deleted and non-required records, refreshes upserted values in the candidate snapshot, loads existing APFS/AEFS workflow instances once per project, and then applies separate APFS and AEFS selectors.

Migrated selectors implement the fixed 2026 boundary and historical status predicate. Non-migrated selectors return only the UTC current year. APFS historical starts at Documents Upload with the APFS follow-up overdue spawn suppressed; 2026 APFS uses the inclusive UTC cutoff. AEFS uses its default Documents Upload start. Existing workflow instances are indexed by definition code and monitoring id and skipped before the parent starts deterministic child workflow IDs.

`m6-reference/workflow/definition/apfs.json` now evaluates the Documents Upload `startStage` condition before falling back to Reminder Letter Review. This reference definition still needs to be deployed to Cosmos through the normal definition deployment process.

Validation: the full worker suite passed 929 tests with 6 skipped, the worker TypeScript build passed, focused ESLint had no errors (two pre-existing Axios cancellation warnings), and the APFS JSON conditional-start structure parsed successfully.

## Local diagnosis: E-051264-001 - 2026-09-06

Chrome showed Administration / Active, Closing Date 30-Jun-2029, both APFS and AEFS Required flags checked, but a blank Effectivity Date. The local Temporal history contained completed FA setup runs at 09:12 and 09:17 UTC and a completed `createApfsAefsMonitoring` child for each. The 09:17 child ran on the worker process reloaded at 09:15 and its `createFaMonitoringRecords` activity returned empty APFS/AEFS ID and start-plan arrays; no APFS Temporal workflow existed for the project.

The cause is the activity's early guard: it returns empty when either effectivity or closing date is missing, before loading Required monitoring rows or applying historical migrated selection. Existing pre-2026 migrated monitoring does not need those dates for record creation or due-date calculation, but the current orchestration still makes the dates a prerequisite for all workflow-start selection. This means the implementation has not completely separated monitoring reconciliation from existing-record workflow selection.

The local Core API also showed multiple 2025 APFS records. At least the not-yet-submitted/not-yet-reviewed records satisfy the historical status rule, but they never reach that selector because of the missing Effectivity Date. Duplicate 2025 rows predate the inspected setup-completion activity runs and are a separate data-quality issue.

## Missing-effectivity and no-recreation fix - 2026-09-06

The activity now determines whether the project is migrated before applying the missing-date guard. A non-migrated project still returns an empty result when effectivity or closing date is unavailable. A migrated project continues by loading required Financial Accounting rows, existing monitoring and existing workflow instances; if date boundaries are unavailable it skips record generation but still applies historical workflow-start selection to existing monitoring.

Monitoring creation now treats `projectNumber:agencyId:fiscalYearEnded` as the existence key. This preserves valid multi-agency monitoring: live `E-051264-001` Financial Accounting has two distinct required agencies, so project-plus-year alone would incorrectly suppress one agency. If a key already exists, the activity does not create or upsert that monitoring and no longer rewrites its due date. A separate pending-key set also prevents duplicate Financial Accounting inputs from creating the same monitoring twice in one activity run.

Existing records are retained as a list for workflow selection rather than collapsed into the creation-key map. Therefore duplicate legacy rows with the same project, agency and year are each assessed by their own record id and status; a Reviewed duplicate cannot hide a Not Yet Submitted duplicate. Creation still sees the shared key and creates no additional row.

Regression tests cover migrated existing APFS/AEFS 2025 workflow starts without Effectivity Date, no writes in that path, no upsert for an existing key, and an eligible historical duplicate behind a reviewed duplicate. The full worker suite passed 930 tests with 6 skipped and the TypeScript build passed. Nodemon reloaded the local worker. No setup completion was triggered after the fix, so live workflow/data mutation remains for the user-controlled verification step.

Worker commit `6f055ed` was pushed on `fix/fa-monitoring-workflow-start` and opened as [sovops-m6-default PR 101401](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101401) into `dev`. Azure reported active status and successful mergeability. No separate `m6-reference` PR was required because `origin/dev` already contains the conditional APFS Documents Upload start definition.

Follow-up implementation on 2026-09-06: historical migrated AEFS setup-completion plans now carry `skipOverdueTaskSpawns: ['aefs-follow-up']` only when `fiscalYearEnded < 2026`. `createApfsAefsMonitoring` forwards the plan metadata through `startAefsChildWorkflow`, and the AEFS workflow stores it in instance context so the generic overdue processor suppresses the follow-up letter. AEFS 2026 and normal new-project starts do not receive suppression. Worker commit `bc1899c` was pushed on `fix/fa-monitoring-workflow-start`; PR 101401 had already merged, so this commit still requires a new PR.

The follow-up worker commits `de02c77` and `bc1899c` are now in active, mergeable [PR 101403](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101403) targeting `dev`.

## Workflow identity

The setup-completion worker already uses `${projectNumber}:apfs:${apfsMonitoringId}` for APFS and `${projectNumber}:aefs:${aefsMonitoringId}` for AEFS, with `REJECT_DUPLICATE` behind the Temporal patch. No APFS workflow-id code change is required in this path unless another legacy start path is in scope.

## FA setup APFS start-stage override - 2026-09-08

APFS workflows launched from successful [[M6 Project Workflows|Financial Accounting Reporting and Auditing Setup]] completion now always start at `documents-upload`. The FA setup workflow passes an explicit APFS start-stage override to `createApfsAefsMonitoring`; the child-creation workflow gives that caller override precedence over the activity's per-monitoring start plan. AEFS behavior and any future caller that omits the override remain unchanged.

The FA setup payload change is guarded by Temporal patch `fa-setup-apfs-start-documents-upload-v1`. Histories without the patch marker retain the previous child-workflow input during replay, while new executions record the marker and use Documents Upload. Focused regression coverage verifies both the new path and the pre-patch payload path.

Validation on the `origin/dev` base: 13 focused workflow tests passed, the full worker suite passed 933 tests with 6 skipped, and the TypeScript build passed. Focused ESLint completed with only the existing non-idempotent activity and public `any` warnings.

Worker commit `2757607` was pushed on `fix/fa-setup-apfs-documents-upload` and opened as active [sovops-m6-default PR 101770](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101770) targeting `dev`. Auto-complete and reviewers were not configured.

## AEFS migrated submission-status precedence diagnosis - 2026-09-09

Browser reproduction for migrated project `E-059127-001` showed fiscal year 2026 as `In Progress`, while the `core/aefs-monitoring` response for record `178c20a0-8cc2-4a63-866a-43a5184f307d` stored `submission-status:not-yet-submitted`, `reviewed-status:not-yet-reviewed`, and no `actualSubmissionDate`. Therefore the displayed status does not come from the migrated monitoring record.

The behavior is the composition of two intentional rules whose precedence is wrong for this display case:

- After FA Setup completes, `createFaMonitoringRecords` always selects migrated fiscal year 2026 for AEFS workflow start. The resulting AEFS workflow is keyed to the same monitoring record and begins at Documents Upload.
- `AefsMonitoringComponent` uses migrated direct fields only when `hasWorkflowTask(workflowTask)` is false. As soon as the new workflow task exists, it switches the whole row to workflow-derived mode and passes the Documents Upload task to `deriveSubmissionStatus`, which returns the task's `displayStatus` (`In Progress`) until completion.

This is not a wrong persisted monitoring status and is not a cross-record task mapping issue. It is a frontend source-precedence bug: workflow existence is being treated as submission evidence. For migrated records, the Submission Status should remain driven by persisted submission evidence (the stored status and/or actual submission document/date); merely creating or starting Documents Upload must not change it to `In Progress`. This diagnosis relates to [[M6 APFS Submission Status Display]] and [[M6 APFS AEFS Monitoring Display Source]].

## Newly created previous-year monitoring review - 2026-09-10

Read-only review confirmed that a missing APFS/AEFS monitoring row with `fiscalYearEnded < 2026` is created during FA Setup reconciliation but is not selected for a child workflow in the current implementation. Creation returns the persisted row without adding `submissionStatus`; migrated historical selection only accepts the exact status `submission-status:not-yet-submitted`, or `submission-status:submitted` together with an unfinished review status. The workflow starts children only from the resulting start-plan arrays.

This differs from a historical row that already existed before reconciliation. An existing pre-2026 migrated row can still start when its persisted submission/review status satisfies the historical eligibility predicate and no linked workflow already exists. Focused tests confirmed both behaviors: newly generated migrated APFS/AEFS ranges returned only 2026 start plans, while eligible existing historical rows were selected.

The requested invariant is therefore satisfied today, but indirectly. The selector does not carry record provenance and does not explicitly say “newly created previous year must not start”; it relies on newly created rows having no submission status. If creation later assigns `submission-status:not-yet-submitted`, the same rows would become start candidates. A future change should make creation provenance or an explicit previous-year exclusion part of the selection contract rather than relying on absent status.

## Missing-effectivity recreation gap: E-055307-001 - 2026-09-10

Chrome reproduced the setup-completion symptom for migrated project `E-055307-001`: the project is Administration / Active, Closing Date is 09-Sep-2029, Effectivity Date is blank, both displayed agency setup rows have APFS Required checked, and the APFS Monitoring tab reports no records.

The current activity bypasses the top-level missing-date return for migrated projects, but still builds `yearRange` only when both effectivity and closing dates exist. `createMonitoringRecordsForType()` then returns `existingMonitoringRecords` immediately when `effectivityDate`, `effectivityYear`, or `closingYear` is absent. Therefore the migrated-project exception supports selecting already-persisted historical monitoring, but it cannot create a missing APFS/AEFS monitoring row. When this project has no existing APFS row, the selector receives an empty array and the child workflow returns empty monitoring IDs/start plans.

A focused throwaway Jest repro using `E-055307-001`, an APFS-required Financial Accounting row, Closing Date 09-Sep-2029, blank Effectivity Date, and no existing monitoring failed exactly: expected APFS 2026 creation but received `[]`. The temporary test was removed and the original 16-test activity suite passed. The existing test named `starts eligible existing migrated monitoring without creating records when effectivity is missing` codifies the current partial behavior; it does not cover recreation from zero records.

The frontend is not hiding rows by year: `ApfsMonitoringService.loadApfsMonitoringRecords()` queries only by project number, and the Chrome page loaded successfully with no core API error. A stale standalone `apfs-monitoring.json` dump contains three old rows for the project, but it does not match the currently connected local data source shown by the page and is not evidence that live/local rows exist now.

The unresolved product decision is the lower bound for reconstruction when Effectivity Date is absent. The activity cannot derive the full effectivity-to-closing range without inventing a start year. A safe fix needs an explicit migrated fallback policy, for example create only the current migration boundary/current year, or derive a trustworthy fallback from imported monitoring/setup data. It should fail or log explicitly instead of silently returning an empty creation result.

### Corroborating project: E-055261-001

Chrome confirmed the same missing-effectivity condition for `E-055261-001`: Administration / Active, Closing Date 31-Dec-2030, blank Effectivity Date, and three completed/locked Financial Accounting agency rows with both APFS Required and AEFS Required checked. The APFS Monitoring tab is empty. In contrast, AEFS Monitoring successfully displays existing migrated 2024/2025 rows for one agency, including legacy duplicates.

This APFS-empty/AEFS-existing split isolates the behavior: monitoring API/UI loading works, but setup completion does not reconcile missing records without an effectivity-derived year range. Existing AEFS rows survive the early return and remain visible; missing APFS rows cannot reach the creation loop. A stale standalone export contains old APFS rows for this project, but the currently connected local page does not, so it must not be treated as the active data source.

### Correction: duplicate milestone selection is the upstream cause

Direct inspection of local `/api/merged` corrected the earlier conclusion that M3 had no Effectivity Date for `E-055261-001`. With `projectId=1594525`, the exact worker milestone query returns four rows, including two `loan-grant-declared-effective` records in this order:

1. migrated stub `1594525_4d178ef6-b8fc-3ef5-154a-2b06853f775c`, with neither planned nor actual date;
2. authoritative keyed record `eeb28a8c-095d-483b-b884-ae8cc09c47a2`, with planned 2024-01-29 and actual 2024-04-05.

The workflow history confirms that `createApfsAefsMonitoring` received the correct project id `1594525`. Instrumenting the worker's own `getProjectEffectivityDate()` showed both correct merged responses but a final `null`. The cause is `selectProjectEffectivityDate()` using `milestones.find(...)`, which selects the first date-less duplicate. The Angular project utility and its separate planned/actual computed properties use the same first-match pattern, explaining the blank header. The legacy Functions `resolveMilestoneDates()` also uses first-match selection and is exposed to the same duplicate-order defect.

Therefore the missing-date guard in FA monitoring creation is downstream behavior, not the source-data defect. The durable fix is a shared deterministic milestone-selection rule that prefers a candidate with the date required by project state, then the keyed/authoritative or newest candidate. It needs regression coverage with a date-less migration stub preceding a dated authoritative duplicate; merely changing the merged filter will not fix this dataset because both records legitimately match it.

## Related

- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 Legacy APFS AEFS Workflow Backfill Utility]]
- [[M6 Migrated Project Workflow Bootstrap Plan]]
