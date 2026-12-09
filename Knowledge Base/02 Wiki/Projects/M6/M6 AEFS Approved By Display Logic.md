# M6 AEFS Approved By Display Logic

## Findings (2026-10-26)

- Approved By is checklist subsection E.4. The Angular response template renders a read-only user label from the row response.
- Nonempty string response: trim it, show apiService.userMap[id].displayName when available, otherwise the raw ID. Empty/non-string response shows an em dash. The component requests missing user display names.
- The UI does not require completed, approved, or any workflow status to render a populated E.4 response. Missing conclusion rows are synthesized; E.4 starts empty.
- The Temporal handler for complete at audited-financial-statements-review writes approvedBy from inputs.userId, then inputs.initiatedBy, then reply.user. The activity markAefsReviewChecklistCompleted persists this actor into core/aefs-review E.4.response, scoped by projectNumber and aefsMonitoringId, creating E.4 if missing.
- The reference definition labels this action Complete AEFS Review and transitions to audit-letter-review.
- Verify AEFS Review calls completeAefsReview with reviewedBy and writes E.3, without approvedBy. Although it marks rows approved/completed, it does not populate an empty E.4.
- WORKFLOW_TASK_RESPONSE_APPLIED reloads workflow and checklist data for the current monitoring record.

## Sources

- m6/src/app/features/project/project-detail/aefs/aefs-review/aefs-review.component.ts (getUserResponseDisplayName; workflowTaskResponseAppliedCallback)
- m6/src/app/features/project/project-detail/aefs/aefs-review/aefs-review.component.html (responseTpl)
- m6/src/app/features/project/project-detail/aefs/aefs-review.service.ts (ensureRequiredConclusionRows; mapApiItemToRow)
- sovops-m6-default/src/workflows/aefs.ts (verify/complete handlers)
- sovops-m6-default/src/activities/aefs.ts (markAefsReviewChecklistCompleted)
- m6-reference/workflow/definition/aefs.json

## Related

[[M6 Project Workflows]] · [[M6 AEFS Review Completion Project Id]] · [[M6 Audit Genie Review Audit Trail]]

## APFS comparison (2026-10-26)

APFS matches AEFS for Approved By semantics: E.4 renders response as displayName or raw user ID, with an em dash when empty. Verify APFS Review passes reviewedBy to markApfsReviewChecklistCompleted and fills E.3 only. Complete APFS Review at audited-financial-statements-review passes approvedBy (inputs.userId ?? inputs.initiatedBy ?? reply.user), fills E.4, and transitions to audit-letter-review. Neither rendering path gates E.4 by workflow state or approved/completed flags. Thus AEFS is consistent with APFS; verification alone does not fill Approved By.

One robustness difference: AEFS completion creates a missing E.3/E.4 row when the respective actor is supplied, while APFS completion only updates existing queried rows. An APFS checklist missing E.4 will not acquire Approved By from this activity.

Comparison sources: m6/src/app/features/project/project-detail/apfs/apfs-review/apfs-review.component.ts:789; its HTML responseTpl; sovops-m6-default/src/workflows/apfs.ts:648,978,1160; sovops-m6-default/src/activities/apfs.ts:658; m6-reference/workflow/definition/apfs.json:474.
