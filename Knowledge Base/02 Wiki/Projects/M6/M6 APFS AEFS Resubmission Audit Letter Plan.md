# M6 APFS AEFS Resubmission Audit Letter Plan

## Context

On 2026-08-24, the planned APFS/AEFS resubmission behavior was clarified: after `audited-financial-statements-review` is returned for resubmission, the current workflow should not loop itself back to the first stage. Instead, it should create a new monitoring record and start a separate APFS/AEFS workflow instance for that new record. The new workflow starts from the workflow initial stage. The current workflow remains able to complete audited review and then continue to `audit-letter-review` and `send-audit-letter`.

Related pages: [[M6 Project Workflows]], [[M6 APFS Resubmission Monitoring Id]], [[M6 APFS AEFS Monitoring Due Dates]], [[M6 APFS AEFS Completed Upload Notification Guard]].

## Current Code Impact

APFS currently encodes the old path in two places:

- `m6-reference/workflow/definition/apfs.json` has `audited-financial-statements-review.actions.return.next = reminder-letter-review`.
- `sovops-m6-default/src/workflows/apfs.ts` returns processed resubmission inputs with `stage = ApfsStage.REMINDER_LETTER_REVIEW`.

AEFS currently encodes a similar old path:

- `m6-reference/workflow/definition/aefs.json` has `audited-financial-statements-review.actions.return.next = documents-upload`.
- `sovops-m6-default/src/workflows/aefs.ts` returns processed resubmission inputs with `stage = ApfsStage.DOCUMENTS_UPLOAD`.

Normal review completion already continues to `audit-letter-review`, and both workflow definitions already contain `audit-letter-review -> send-audit-letter -> complete`.

## Planning Decision

The architecture decision was revised again on 2026-08-24: APFS/AEFS resubmission should start a new workflow instance for the newly created monitoring record, but that new workflow should start from the workflow initial stage, not from `audit-letter-review`.

The current workflow should keep the returned Audited Financial Statements Review task historically tied to the original monitoring id, create the new monitoring record through the existing activity, and start a new APFS/AEFS workflow for the new monitoring id. The current workflow should not be cancelled or terminaled merely because resubmission was requested; it remains able to complete audited review and continue to `audit-letter-review`.

The resubmission-created workflow should be started with `ParentClosePolicy.ABANDON` so it continues independently from the original workflow. Already-created old-path resubmission tasks are out of scope.

For APFS, the current initial stage is `reminder-letter-review`. For AEFS, the resubmission-created workflow intentionally starts at the current AEFS initial stage, `documents-upload`.

Do not remove reminder-letter or documents-upload stages from the workflow definitions, because they remain valid for initial and follow-up paths.

## Implementation

Implemented on 2026-08-24 across [[M6 Project Workflows]] Temporal worker and workflow reference data.

- `sovops-m6-default/src/workflows/apfs.ts`: APFS audited-review `return` now copies the APFS monitoring row, then starts a new APFS child workflow for `newApfsMonitoringId` using workflow id `${projectNumber}:apfs:resubmission:${newApfsMonitoringId}` and `ParentClosePolicy.ABANDON`.
- `sovops-m6-default/src/workflows/aefs.ts`: AEFS audited-review `return` now copies the AEFS monitoring row, then starts a new AEFS child workflow for `newAefsMonitoringId` using workflow id `${projectNumber}:aefs:resubmission:${newAefsMonitoringId}` and `ParentClosePolicy.ABANDON`.
- `m6-reference/workflow/definition/apfs.json`: `audited-financial-statements-review.actions.return` no longer has `next = reminder-letter-review`; it keeps the current task `In Progress`.
- `m6-reference/workflow/definition/aefs.json`: `audited-financial-statements-review.actions.return` no longer has `next = documents-upload`; it keeps the current task `In Progress`.
- Worker tests assert APFS/AEFS resubmission starts one independent child workflow for the new monitoring id, while workflow-service tests assert the current review task does not create an initial-stage task and can still complete toward `audit-letter-review`.

Commits: `sovops-m6-default` `46cf003`, `0c9234f`, `b1865bd`; `m6-reference` `c03474e`.

On the APFS frontend, source monitoring rows returned from Audited Financial Statements Review are identified by `forResubmission` or the legacy misspelling `forResubmisson`. Management Letter Review and Disbursement Reconciliation must hide their `Verify & Complete` actions for those source monitoring rows, because the active resubmission work now belongs to the new workflow instance tied to the new monitoring id.

APFS audit-letter display text is driven by the completed APFS Review checklist row `E.1`: `Yes` displays `APFS Acceptance Letter`; resubmission source rows with `E.1 = No` display `APFS Rejection Letter`. Until `E.1` is available, the UI keeps the generic `APFS Acceptance/Rejection Letter` wording.

APFS review resubmission also generates the rejection letter at return time. The Angular APFS Review return payload includes the APFS letter request body, project number, and project name; the Temporal APFS return handler uses the source monitoring id and `letterType = audit-rejection-letter` before starting the separate resubmission workflow for the new monitoring id.

## Verification Focus

- APFS and AEFS workflow tests should assert that returned audited review starts one new workflow instance for the new monitoring id.
- Definition start tests should assert the new workflow uses the workflow initial stage: APFS `reminder-letter-review`, AEFS `documents-upload`.
- Tests should assert the current workflow is not cancelled/terminaled by resubmission and can still complete audited review to `audit-letter-review`.
- Notification tests should cover the new workflow initial-stage notifications and the existing audit-letter/send path when a workflow later reaches those stages.
- Angular monitoring grouping should display the resubmission-created workflow under the new monitoring record while keeping the old source record non-actionable where intended.
