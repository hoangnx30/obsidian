# M6 AEFS Review Completion Project Id

On 2026-08-27, Azure work item `1480162` reported that migrated active-project AEFS Monitoring could leave the review checklist stuck on the processing banner after clicking Verify & Complete.

The completion path spans [[M6 Project Workflows]] and the Temporal worker:

- `m6/src/app/features/project/project-detail/aefs/aefs-review/aefs-review.component.ts` must include `projectId` in the AEFS review completion signal payload.
- `sovops-m6-default/src/workflows/aefs.ts` treats `projectId` as required in the `completeAefsReview` schema.

This keeps the Angular signal payload aligned with the [[M6 Project Workflows|Temporal AEFS workflow]] contract for migrated project submissions.

Related pages: [[M6 APFS AEFS Resubmission Audit Letter Plan]], [[M6 APFS Submission Status Display]], [[M6 Migrated Project Workflow Bootstrap Plan]].
