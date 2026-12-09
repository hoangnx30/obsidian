---
type: implementation-note
status: active
created: 2026-08-18
updated: 2026-09-10
tags:
  - knowledge-base/project
  - m6/workflows
  - m6/apfs
---

# M6 APFS Audit Genie Retry

APFS submission-review monitoring has two separate document-processing paths:

- The normal upload path runs `ApfsSubmissionReviewMonitoringService.triggerAIReviewFlow`, downloads eligible APFS reference documents from SharePoint, uploads them to blob storage, triggers Audit Genie via `ApfsService.triggerAuditGenieForAPFS`, also starts the separate disbursement workflow, then marks `apfs-monitoring.isUploadCompleted = true`.
- The retry path runs `ApfsSubmissionReviewMonitoringService.retryAuditGenie`, re-downloads the existing eligible reference documents, re-uploads them to blob storage, and triggers Audit Genie again without changing `isUploadCompleted` and without restarting the disbursement workflow.

The user-facing Retry button is rendered by `m6-audit-genie-progress-bar` only when the Audit Genie status API reports a failed processing step. The parent APFS component handles the retry event through `onAuditGenieRetry`.

On backend callbacks, failed Audit Genie processing is handled by `topic-fm-docs-processing`, which marks the `core/job` status failed, notifies SignalR on `core/job/update`, and signals the APFS `documents-upload` workflow task with hidden action `re-upload`. The APFS workflow definition maps that action to task status `In Progress`.

## Additional Document Re-run Access

Azure work item `1475932` reported that an FM Team Member could upload requested APFS additional documents, including management letter files, but did not see the `Submit Documents` button. The Audit Genie re-run was blocked before `triggerAIReviewFlow` could execute.

The component already allowed FM Team members in the submit-disabled check, but the template `canAccessAsync` directive only listed Project Team Lead and Project Analyst. The fix is to keep the template role gate aligned with `isSubmitDocumentsDisabled`: `FM_TEAM`, `PROJECT_TEAM_LEADER`, and `PROJECT_ANALYST` may submit requested additional APFS documents. After the button is available, the existing submit path runs `triggerAIReviewFlow`, then completes the additional-document request.

## Management Letter Submitted After an Additional-Document Request

Uploading a management letter into APFS reference documents does not itself call Audit Genie. The re-run starts when the user clicks `Submit Documents` for the pending additional-document request. `submitAdditionalDocuments` calls `triggerAIUpload`; in deployed mode (`environment.runFunc === false`), that calls `triggerAIReviewFlow` before signaling the APFS workflow to complete the request.

`triggerAIReviewFlow` rebuilds the Audit Genie request from all current eligible reference documents for the monitoring item. Its allowlist includes the APFS, management letter, auditor opinion, and additional opinion document types. Therefore, when Audit Genie is enabled (`environment.useAuditGenie === 'yes'`), a newly uploaded management letter is sent in a new `/api/audit-genie/apfs` request even if an earlier Audit Genie job for the same monitoring item already completed. The earlier eligible APFS/reference documents are also re-downloaded and resent; the implementation does not restrict the payload to documents uploaded after the request.

Exceptions: the local `runFunc` shortcut skips `triggerAIReviewFlow`, and an environment with Audit Genie disabled runs the legacy `apfsAIReview` path instead. A file lacking a link or file name is filtered out before the Audit Genie call.

The additional-document path does not require a separate progress-bar component: the APFS monitoring template already mounts the shared `m6-audit-genie-progress-bar` and supplies the latest Audit Genie job status for the current project and monitoring ID. However, the current visibility predicate prevents it from rendering in the normal additional-document state. `documentsProcessingStatusVisible` requires both a job status and `isDocumentsProcessing()`. After `request-additional-documents`, the active Audited Financial Statements Review task has status `Document Requested`, while `isDocumentsProcessing()` accepts that stage only when its status is `In Progress`; the Documents Upload task's `Reuploaded Additional Document` status is therefore insufficient. The generic action banner appears immediately after `Submit Documents`, but the additional-document completion SignalR callback clears it soon after the asynchronous Audit Genie job is accepted, before processing necessarily finishes. This explains QA's report that no persistent processing indicator is shown even though Audit Genie was called.

The frontend has no regression test covering the combination of an Audited Financial Statements Review task in `Document Requested`, a Documents Upload task in `Reuploaded Additional Document`, and a new Audit Genie job in `pending` or `in_progress`. Existing tests cover the generic banner lifecycle and upload enablement separately, allowing the visibility bug to pass.

## Additional-Document Progress Indicator Fix

On 2026-09-10, the Angular visibility logic was updated to treat both `In Progress` and `Document Requested` as active Audited Financial Statements Review states when the Documents Upload task is `Reuploaded Additional Document`. The shared predicate is used both by `isDocumentsProcessing` and by the stale-completed-job suppression in `apfsDocsProcessingJobStatus`. This makes the banner and Audit Genie progress bar visible when the new job reports `pending`, `sent_to_audit_genie`, or `in_progress`, while preventing the previous job's `completed` state from appearing before the new job starts.

Two focused regression tests now cover the active additional-document processing indicator and suppression of the previous completed job. The APFS submission-review monitoring component suite passes 114 tests, Angular lint and Prettier pass, and the production build succeeds with existing bundle-budget and CommonJS warnings only.

The fix was committed on `fix/apfs-additional-docs-progress` as `8e82cf952` and opened in active mergeable [m6 PR 102164](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102164) into `dev`. The same PR also contains commit `ddd5cd468`, which guards project-analyst authorization against incomplete analyst entries. Local `environment.development.ts` overrides were intentionally excluded.

## Source Anchors

- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.ts`
- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.html`
- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.service.ts`
- `m6/src/app/features/project/project-detail/components/audit-genie-progress-bar/`
- `m6/src/app/core/services/apfs.service.ts`
- `m6-functions/src/functions/apfs/auditGenie.js`
- `m6-functions/src/functions/pubsub/topic-fm-docs-processing.js`
- `sovops-m6-default/src/workflows/audit-genie.ts`
- `m6-reference/workflow/definition/apfs.json`

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 AEFS Audit Genie Retry]]
