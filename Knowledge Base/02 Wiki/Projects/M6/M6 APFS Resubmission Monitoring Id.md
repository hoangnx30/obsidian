---
type: note
status: fixed
created: 2026-08-17
updated: 2026-09-10
tags:
  - m6
  - apfs
  - workflow
---

# M6 APFS Resubmission Monitoring Id

## Summary

When APFS **Audited Financial Statements Review** is returned for resubmission, the Angular UI sends the current route monitoring id as `apfsMonitoringId`. The correct behavior is split: the returned Audited Financial Statements Review task keeps the original id, while the newly created Reminder Letter Review task uses the new resubmission monitoring id.

## Flow

- [[M6 Project Workflows]] routes the APFS review return through `APFS_WORKFLOW_ACTIONS.RETURN` with `stage = audited-financial-statements-review` and the current `apfsMonitoringId`.
- `sovops-m6-default/src/workflows/apfs.ts` maps `audited-financial-statements-review_return` to `onTaskReplyForResubmitApfs`.
- `onTaskReplyForResubmitApfs` calls `resubmitApfsMonitoringWorkflow(...)`, then returns modified reply inputs with `apfsMonitoringId = resubmission.newApfsMonitoringId`, `resubmissionApfs = true`, and `stage = reminder-letter-review`; this scopes the newly created Reminder Letter Review task to the new monitoring row.
- `resubmitApfsMonitoringWorkflow(...)` in `sovops-m6-default/src/activities/apfs.ts` creates a new `apfs-monitoring` row with a generated id, copies key fields from the old row, stores `copiedFromApfsMonitoringId`, stores `rootApfsMonitoringId`, and flags the old row as `forResubmission`.
- `WorkflowService.applyTaskResponse(...)` merges processed reply inputs into `ctx.from.inputs`, and `resolveStageTasks(...)` copies `ctx.from.inputs` into the new task `from.inputs`.

## Implication

After APFS resubmission, the returned source Audited Financial Statements Review task should keep the original/root monitoring id in `from.inputs.apfsMonitoringId`. The newly created Reminder Letter Review task should use the new child monitoring id. The resubmission child record remains linked through `rootApfsMonitoringId` / `copiedFromApfsMonitoringId`, and the old monitoring row is marked `forResubmission`.

The root id is a workflow-correlation key, not a general data-scope replacement. Reference documents remain owned by the specific monitoring row through `ref-doc.apfsMonitoringId`; a new resubmission must therefore query documents with the child/current monitoring id and initially return an empty list.


## Fix

On 2026-08-17, `sovops-m6-default/src/services/workflow-service.ts` was changed to mirror the existing AEFS resubmission guard for APFS: when updating the returned source task, preserve its original `apfsMonitoringId`, `stage`, and `dueDate`. `sovops-m6-default/src/workflows/apfs.ts` still assigns `resubmission.newApfsMonitoringId` into processed reply inputs so the next Reminder Letter Review task uses the new monitoring id. Focused tests assert both sides of this split behavior.

## Work Item 1490909 — Previous Documents Leak Into Resubmission

On 2026-09-10, DEV project `E-055063-001` reproduced the bug: the new APFS resubmission view displayed the original APFS statement, management letter, and supporting document even though the resubmission activity does not copy `ref-doc` rows.

The frontend root cause is `refreshApfsRefDocs()` in `apfs-submission-review-monitoring.component.ts`. It computes the document scope as `monitorData.rootApfsMonitoringId ?? routeMonitoringId`, then calls `loadRefDocs` with that root id. A focused temporary Jasmine assertion modeled a child id plus a different root id and failed because the actual call used the root/original id; the remaining 114 component tests passed. The temporary assertion was removed after diagnosis.

The intended identity split is:

- workflow lookup: use `rootApfsMonitoringId` where the shared workflow instance is intentionally correlated to the original chain;
- monitoring data and `ref-doc` lookup: use the current route/record monitoring id;
- lineage/audit navigation: use `copiedFromApfsMonitoringId` and `rootApfsMonitoringId` explicitly, without broadening the document query.

AEFS already demonstrates this separation: workflow loading may resolve `rootAefsMonitoringId`, while reference-document refresh uses `currentMonitoringId`.

An explicit AEFS cross-check on 2026-09-10 found no equivalent document leak in current source. The AEFS submission-monitoring template passes the route `monitoringId` to the shared reference-document component; that component loads `ref-doc` rows using the supplied id. The AEFS additional-document refresh and AEFS review page also call `loadRefDocs` with the current monitoring id. `rootAefsMonitoringId` appears only in workflow/task correlation paths, and the AEFS resubmission activity does not copy reference-document rows.

The smallest fix boundary is Angular only: make `refreshApfsRefDocs()` load by `this.monitoringId()` and retain the existing root-id behavior for `workflowService.getWorkflowData(...)`. Add a regression test that expects a child resubmission with an original root to call `loadRefDocs(projectNumber, 'apfs', childId)`.

### Implementation

The Angular component now passes the current route monitoring id directly to `RefDocMonitoringService.loadRefDocs`. Workflow loading still resolves `rootApfsMonitoringId`, preserving the shared workflow-chain correlation. A permanent regression test models different child and root ids and verifies that document loading uses the child id.

Validation passed:

- focused APFS monitoring component suite: 115 tests;
- full Angular suite: 1,880 tests passed and 17 skipped;
- Angular production build, with only existing bundle-size and CommonJS warnings.

The fix was committed as `017870cec` on `fix/1490909-apfs-resubmission-documents` and opened as active, mergeable [m6 PR 102297](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102297) targeting `dev`. The PR links Azure Boards bug 1490909.

## QA Reviewer Id on Resubmission

On 2026-09-17, code inspection found that `resubmitApfsMonitoringWorkflow(...)` requires `qaId` and rejects an empty value, but the activity does not persist `qaId` into the newly created `apfs-monitoring` row. The value is currently supplied by the Angular APFS return path from `projectTeamLead()?.id` and passed through `onTaskReplyForResubmitApfs(...)`.

The practical role of `qaId` is workflow routing/state continuity: APFS workflow inputs store it in `from.inputs.qaId`, workflow definitions reference it for later assignee routing, and `WorkflowService.applyTaskResponse(...)` persists reviewer ids on the instance for long-lived access. The strict activity-level requirement can fail if the frontend cannot resolve the Project Team Lead, even though the row-copy operation itself only needs the old monitoring id, due date, project number, remarks, user id, and rejection date.

Related pages: [[M6 APFS Task Actor Mapping]], [[M6 APFS AEFS Resubmission Audit Letter Plan]], [[M6 Project Workflows]].

## Source Anchors

- `m6/src/app/features/project/project-detail/apfs/apfs-review/apfs-review.component.ts`
- `m6/src/app/features/project/project-detail/services/apfs.strategy.ts`
- `sovops-m6-default/src/workflows/apfs.ts`
- `sovops-m6-default/src/activities/apfs.ts`
- `sovops-m6-default/src/services/workflow-service.ts`
- `m6-reference/workflow/definition/apfs.json`

## Related

- [[M6 APFS Task Actor Mapping]]
- [[M6 Project Workflows]]
