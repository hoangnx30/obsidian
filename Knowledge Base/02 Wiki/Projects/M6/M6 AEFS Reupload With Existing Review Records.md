# M6 AEFS Reupload With Existing Review Records

Related: [[M6 AEFS Audited Workflow Cleanup and Fresh Reset]], [[M6 AEFS Audit Genie Retry]], [[M6 APFS AEFS Upload Completion Actions]].

## Current code behavior — 2026-10-13

Keeping aefs-review while resetting monitoring does not produce an entirely fresh review on reupload. Upload itself does not clear reviews. Once the successful aefs:processing-completed callback finds an active Documents Upload task, it calls importReviewChecklistFromAuditGenie. The service builds incoming rows, reads existing rows by aefsMonitoringId, merges by exact ID and upserts returned records; Redis is refreshed for persisted IDs.

Incoming IDs are monitoringId:subSection:checklistVersion (UUID fallback only when components are missing). Matching existing rows preserve response, textResponse, additionalResponse, comment and evidence only when the corresponding existing aiGenerated[field] is exactly false. The old value may be null/empty; it is still preserved. True or missing flags allow the new AI value to replace that field. Existing actionPlans, actionItems and completed are preserved when those properties exist.

Rows whose IDs are absent from the newly built checklist are not deleted. A changed checklistVersion or older project-based IDs can leave old rows alongside new rows for the same monitoring/subsection. Matching is not by subsection alone.

## Lifecycle consequences

Existing completed:true persists through matching imports. The worker markAefsReviewChecklistCompleted activity sets all existing aiGenerated keys false at completion; subsequent import can therefore retain prior completed checklist content/evidence even when the new upload differs. This may be intentional when preserving user review decisions, but it does not satisfy a clean new review cycle.

Before a successful callback, all retained reviews remain visible under the same monitoring ID. UI fetches reviews by monitoring ID (and project for monitoring view), and monitoring completion display uses every row's approved flag. The merge does not explicitly preserve approved/completedAt; full upsert of matching new rows can remove those absent fields, so completed and approved need not remain consistent. Unmatched old rows retain their old state.

If a new clean review cycle is desired while preserving record IDs, define explicit reset/reimport rules for review state and retained manual content/evidence/action metadata. Merely resetting monitoring or setting completed=false does not refresh fields protected by aiGenerated=false. The current maintenance script deliberately does not read, modify or delete aefs-review, following the user's instruction. No script change was requested by this analysis.

## Evidence

m6-functions/src/services/aefs/aefsService.js: buildMonitoringScopedAefsReviewId, preserveExistingAefsReviewRecordContent, mergeAefsReviewRecordsWithExisting, importReviewChecklistFromAuditGenie. Callback: src/functions/pubsub/topic-fm-docs-processing.js. Worker completion: sovops-m6-default/src/activities/aefs.ts. UI: m6/src/app/features/project/project-detail/aefs/aefs-review.service.ts and aefs-submission-review-monitoring.service.ts.

Existing mocked service suite: npm test -- --runInBand __test__/services/aefsService.test.js — 18/18 pass. Tests verify manual-value preservation, AI refresh, missing-flag replacement and completed/action metadata retention. No production read/write or deployed-version verification was performed; findings describe current workspace code.
