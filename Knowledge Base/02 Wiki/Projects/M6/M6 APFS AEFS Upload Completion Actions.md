# M6 APFS AEFS Upload Completion Actions

Related: [[M6 AEFS Legacy Replay Versus Business Data Correctness]], [[M6 AEFS Instance and Task Due Dates]], [[M6 Temporal Replay and AEFS Patch Timeline]].

## Business milestones

In Documents Upload, APFS complete-apfs (AEFS complete-aefs) is the visible Complete Upload action. It sets the task to Documents Uploaded and has no next stage. Hidden complete is labelled Complete Documents Processing, sets the upload task Completed and has next=audited-financial-statements-review. It completes the task, not the whole workflow. The definition permits hidden complete from Not Started, In Progress or Documents Uploaded; do not assume visible completion is a strict prerequisite just from the usual two-step sequence.

The upload deadline should remain the submission deadline. The review deadline should be transported when creating the next review task, not used to replace the upload task's metadata on a non-transition action.

## Current implementation differs across families

APFS maps complete-apfs to onTaskReplyForCompleteApfsDocumentsUpload: preserve fromUser and strip client dueDate under due-date-v2; this handler does not upsert monitoring or calculate the next deadline. Hidden complete maps to onTaskReplyForCompleteDocumentsUpload: read monitoring, persist actualSubmissionDate, calculate review/deferment deadline as applicable and return it for transition. Both pass through actor resolution/applyTaskResponse.

AEFS currently uses one upload handler for complete-aefs and compatible hidden complete. The due-date patch prevents review dueDate transport on complete-aefs while supplying it on hidden transition. This shared-handler implementation can repeat the monitoring upsert/calculation; the separately audited original AEFS legacy flow had already performed them on complete-aefs before actor-only hidden completion. Do not transfer APFS's current handler behavior to AEFS legacy by name alone.

The UI starts/accepts the Audit Genie submission flow before sending the visible task reply; that does not imply the asynchronous processing milestone has already completed. Exact signal ordering must be read from execution history.

Sources: m6-reference/workflow/definition/apfs.json:246, aefs.json:305; sovops-m6-default/src/workflows/apfs.ts:465,1082,1141 and aefs.ts completion handlers; Angular APFS/AEFS strategy submit paths. No code or production data changed for this explanation.
