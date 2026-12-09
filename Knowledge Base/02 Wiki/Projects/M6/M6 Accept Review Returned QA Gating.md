---
type: note
status: active
created: 2026-08-22
updated: 2026-08-22
tags:
  - m6
  - workflows
  - angular
---

# M6 Accept Review Returned QA Gating

## Context

For PPRA, FMA, and FA workflows, QA reviewer decline returns the task to `For QA Review` and assigns it back to the [[M6 Project Workflows|FM Review Manager]]. The workflow definition must expose the `accept` action in that returned state so the manager can accept the returned review.

## UI Ownership Rule

Once a task is in `For QA Review`, the `Accept Review` button must be gated to the FM Review Manager only. It should not fall back to the workflow reviewer/QA reviewer, even if the action is present in the task actions list.

Normal QA reviewer-owned states, such as `QA Review In-Progress`, can continue to resolve accept ownership from the workflow reviewer.

## Definition Flow

The PPRA, FMA, and FA workflow definitions follow this reassignment flow:

- The QA reviewer submits to the FM Review Manager.
- The FM Review Manager can `accept` or `reassign`.
- `reassign` sets task status to `Reassigned` and sends the task to the selected reviewer.
- A reassigned reviewer can only `accept` or `decline`.
- `decline` changes the task back to `For QA Review` and assigns it to the FM Review Manager.
- `accept` moves the task to `QA Review In-Progress`, where `Approve` or `Return` ends the review path.

## Primary Reviewer Drift

Reassignment must not overwrite `from.inputs.qaId` on the workflow instance. `qaId` is the primary reviewer used by future submissions, while a reassigned reviewer is task-local state represented by the task `to` field and `taskReviewerId`.

If `reassign` persists `inputs.to` into `/from/inputs/qaId`, the next submission can route directly to the previous reassigned reviewer instead of the FM Review Manager. The worker and legacy function paths should only persist `/from/inputs/qaId` from explicit `inputs.qaId` responses, never from `reassign`.

The frontend draft-submission reviewer should also prefer `fmReviewManagerId` over stale `qaId` when both are present, so existing polluted instances submit back to the FM Review Manager.

## Implementation Notes

- Workflow definitions in `m6-reference/workflow/definition/` decide whether `accept` exists for the current task status.
- Angular decides who can see the rendered button through `acceptAssigneeId()` and `*canAccess`.
- Shared FMA/FA/panel gating lives in `m6/src/app/shared/utils/review-progress-gating.ts`.
- PPRA header gating has a parallel implementation in `m6/src/app/features/project/project-detail/project-detail.component.ts`.
- The Temporal worker persistence path lives in `sovops-m6-default/src/services/workflow-service.ts`.
- The legacy Functions persistence path lives in `m6-functions/src/functions/workflow/updateTaskResponse.js`.

## Related

- [[M6 Project Workflows]]
