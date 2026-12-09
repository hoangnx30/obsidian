# M6 APFS Deferment Memo Generation

## Summary

APFS deferment memo generation belongs to the submitted [[M6 APFS Deferment Approval Authorization]] review state, not the post-approval response-letter stage.

When an APFS monitoring record is a deferment, the frontend generates the deferment memo once the current APFS workflow task is:

- stage: `deferment-request-approval`
- status or display status: `Submitted`

This lets the PFFM Director review the generated memo during deferment request approval. The response letter remains generated at `response-letter-review` after approval.

## Resubmission Behavior

The Deferral Assessment fields are editable only while the `deferment-request-approval` task is open for FM team updates. Once the deferment approval request is submitted, the fields are disabled so the memo reviewed by the PFFM Director is tied to a stable assessment snapshot.

If the PFFM Director returns the deferment request, the task display status becomes `Returned` and the Deferral Assessment form opens again. When the FM team submits the returned task again, the frontend queues a one-time deferment memo regeneration for that task id, even if `defermentMemoUrl` still points to the previous memo.

## Source Anchors

- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.ts`
- `m6/src/app/features/project/project-detail/apfs/components/deferral-assessment/deferral-assessment.component.ts`
- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.spec.ts`
- `m6/src/app/features/project/project-detail/apfs/components/deferral-assessment/deferral-assessment.component.spec.ts`
- [[M6 Project Workflows]]
- [[M6 APFS Task Actor Mapping]]
