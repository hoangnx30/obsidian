---
type: fix-note
status: active
created: 2026-08-17
updated: 2026-08-18
tags:
  - knowledge-base/project
  - m6/workflows
  - m6/aefs
---

# M6 AEFS Audit Genie Retry

AEFS submission-review monitoring uses the shared `m6-audit-genie-progress-bar` retry event for failed Audit Genie processing, similar to [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows|APFS/AEFS monitoring]] behavior.

## Implementation Note

`AefsSubmissionReviewMonitoringService.triggerAIReviewFlow` is still the submit/upload path and marks `aefs-monitoring.isUploadCompleted = true` after Audit Genie is triggered or skipped.

The retry path is separate: `AefsSubmissionReviewMonitoringService.retryAuditGenie` reuses the same SharePoint download, blob upload, and `triggerAuditGenieForAEFS` pipeline, but does not mark upload completed. This keeps the Retry button scoped to restarting failed document processing instead of mutating upload lifecycle state.

On 2026-08-18, AEFS failure handling was aligned with APFS by treating any Audit Genie job status containing `failed` as a terminal failed state. This covers exact callback failures (`failed`) and send/startup failures such as `failed_to_send_to_audit_genie`. The shared progress bar now falls back to a job-status error message and shows Retry even when no step-level Audit Genie status payload is available yet.

## Source Anchors

- `m6/src/app/features/project/project-detail/aefs/aefs-submission-review-monitoring/aefs-submission-review-monitoring.component.ts`
- `m6/src/app/features/project/project-detail/aefs/aefs-submission-review-monitoring/aefs-submission-review-monitoring.service.ts`
- `m6/src/app/features/project/project-detail/components/audit-genie-progress-bar/`

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 APFS Disbursement Reconciliation Header Agency]]
