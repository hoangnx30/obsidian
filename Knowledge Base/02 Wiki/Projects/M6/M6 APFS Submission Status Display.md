# M6 APFS Submission Status Display

## Rule

APFS submission status is a display projection across [[M6 Project Workflows]] and APFS reference documents. When an APFS `ref-doc` exists for a monitoring record, the UI should display `Submitted` even if the related `documents-upload` workflow task is still stale or the `apfs-monitoring.isUploadCompleted` flag was not set.

For normal APFS records, this keeps the APFS Monitoring table and the APFS Submission Review Monitoring details aligned:

- `apfs-monitoring.component.ts` uses APFS ref-doc existence by `apfsMonitoringId` as positive evidence for `Submitted`.
- `apfs-submission-review-monitoring.component.ts` treats an APFS ref-doc as a positive override before falling back to workflow-derived status.

## Data Boundary

`ApfsMonitoringService.loadApfsActualSubmissionRefDocs()` now also maintains a lightweight `apfsSubmittedRefDocIds` map. The actual-submission-date maps still require `actualSubmissionDate`, but the submitted-status map only requires the APFS document to exist for the monitoring id.

## Migrated Record Exception

Migrated/eOps APFS records have a different source-of-truth rule. In `apfs-monitoring.component.ts`, the FM Setup APFS Monitoring table reads `apfs-monitoring.submissionStatus` through the `submission-status` lookup and intentionally ignores workflow/ref-doc-derived status. In `apfs-submission-review-monitoring.component.ts`, the detail page still derives the detail `Submission Status` row from the current APFS ref-doc/document-upload projection.

This means a migrated project can show `Submission Status = Submitted` on the APFS Submission Review Monitoring detail page while the FM Setup APFS Monitoring table shows the status blank or absent if the persisted `apfs-monitoring.submissionStatus` option id was never populated. The table is following the migrated-field projection, while the detail page is following document evidence.

Live trace on `E-058169-001`, APFS monitoring `97ce4f7d-9f94-448e-b643-92e6de626007`, confirmed the mismatch: the detail page showed `Submission Status = Submitted`, while `core:apfs-monitoring` had no `submissionStatus` field. The same trace showed a date-source split: the detail page used `core:apfs-monitoring.actualSubmissionDate` (`27-Aug-2026`), while the APFS Monitoring table used the APFS `ref-doc.actualSubmissionDate` (`26-Aug-2026`).

On 2026-08-27, the APFS and AEFS Submission Review Monitoring detail pages were aligned to use migrated direct fields only as a fallback for migrated records without workflow tasks. If a migrated APFS/AEFS monitoring record has a workflow instance/tasks, Submission Details follows the normal workflow/ref-doc projection for submission status, actual submission date, compliance/review dates, and auditor opinion fields. Inline editing of migrated direct fields is disabled in that workflow-backed mode.

## Regression Coverage

Focused Angular specs cover:

- APFS Monitoring table shows `Submitted` when an APFS ref-doc exists even without `isUploadCompleted`.
- APFS Submission Review Monitoring details show `Submitted` when an APFS ref-doc exists while `documents-upload` is still `In Progress`.

## Related

- [[M6 APFS Task Actor Mapping]]
- [[M6 APFS Resubmission Monitoring Id]]
- [[M6 APFS Complied Field Values]]


## 2026-09-14 DEV recheck — current resubmission incorrectly Submitted

User requested a browser recheck in the context of work item 1475723. The work item itself concerns a blank From name on the additional-document PTL task; this recheck identified a separate submission-status symptom.

Observed on the authenticated DEV browser for project `E-034418-025`:

- Latest FY2026 monitoring `ba5a8a92-03d0-4a01-a223-deb140918181` shows Submitted with no Date Uploaded or Actual Submission Date, including after reload.
- Its detail page displays `No record to show` in Documents and `Documents Upload — In Progress` in Task Monitoring.
- The expanded history includes previous FY2026 records `a6819942-1030-435f-a3f1-5351e6a4bdb5` and `963d710f-08a3-4905-bce2-b5fcb336ca12` marked For Resubmission.

Source diagnosis: `hasSubmittedApfsDocument()` in the FM Setup APFS monitoring component checks the submitted ref-doc map using `record.id`, `rootApfsMonitoringId`, and `copiedFromApfsMonitoringId`. A document on either ancestor is sufficient to return true, and `deriveSubmissionStatus()` then returns Submitted even if the current upload task is In Progress.

A read-only Node/TypeScript harness extracted and executed those exact source functions. Control cases (no documents / current record document) passed. Both ancestor-only document cases failed the expected Not Yet Submitted assertion, returning Submitted. This proves the source-level scope defect; live raw monitoring fields and ref-doc API payloads were not inspected, so the exact triggering ancestor on DEV remains unverified.

Recommended fix: count positive APFS document evidence only for the current monitoring id; retain root/copied-from ids for workflow correlation and history. This aligns with [[M6 APFS Resubmission Monitoring Id]]. Add regression coverage for ancestor-only documents and current-record documents. Investigation only: application code and deployed data were not modified.

### Implementation — 2026-09-14

At the user's request, fixed `hasSubmittedApfsDocument()` to check the ref-doc evidence map only at `record.id`. Current-record actual-submission ref-doc evidence and `isUploadCompleted` fallback are preserved. Removed unused/ancestor fields from the helper input type. Workflow correlation and historical For Resubmission display are unchanged.

The worker resubmission activity constructs a fresh monitoring row and does not copy `isUploadCompleted`; no worker change was needed. Git blame traces the ancestor-document fallback to commit `2401ef579` (`fix(apfs): align submission status display #1475884`). The detail page already queries reference documents by the current monitoring id.

Two permanent regression cases exercise `groupedData()` with an In Progress current upload and APFS evidence owned only by either the root or the preceding monitoring record. They assert Not Yet Submitted and an empty actual-submission date, then confirm adding the current record's own document produces Submitted.

Validation:

- Before fix: focused component suite reported 2 failed / 35 passed; both failures were Submitted versus expected Not Yet Submitted.
- After fix: APFS monitoring/component/service, status utility, and detail suites passed 206 tests in ChromeHeadless.
- Full frontend `npm test`: 1,889 passed; 17 skipped by the existing suite.
- Prettier check for both changed files and `git diff --check` passed.

The fix is local, not deployed. Browser verification of DEV after deployment remains outstanding. The unrelated existing environment.development.ts edits were preserved.
