# M6 APFS Documents Upload My Task Visibility

## Current Behavior

As of 2026-08-27, the My Task page no longer hides APFS/AEFS `Documents Upload` tasks before the three-month due window. APFS/AEFS tasks loaded by `fetchApfsAefsTasks` continue through enrichment and display when returned by the task query and, on the My tab, when assigned to the current user.

## Previous Behavior

The My Task page has explicit UI-side visibility logic for APFS/AEFS `Documents Upload` tasks in `project-task.component.ts`.

APFS/AEFS monitoring tasks are excluded from the normal project workflow query and loaded through a separate APFS/AEFS task path. During enrichment, APFS/AEFS `documents-upload` tasks are filtered by `shouldShowApfsAefsTaskInProjectTask`.

## Removed Rule

For APFS/AEFS `documents-upload` tasks:

- Show immediately when the monitoring record has `isUploadCompleted === true`.
- Show when no due date can be resolved.
- Otherwise, hide until today reaches three months before the monitoring due date.

This affects both APFS and AEFS because the guard checks `TaskType.APFS` and `TaskType.AEFS`.

## Related

- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 APFS Submission Status Display]]
- [[M6 Project Workflows]]

## 2026-08-30 Work Item 1475917 Diagnosis

Azure work item `1475917` reported that APFS Deferment `Documents Upload` disappears from All Tasks/My Tasks after uploading a deferment request for project `10014862-001`. The APFS definition completes `documents-upload` with action `complete-deferment` and spawns `deferment-request-approval`, whose assignee is interpolated from `${from.user}`.

The important guard is in the Temporal worker: `sovops-m6-default/src/workflows/apfs.ts` enriches `complete-deferment` replies with `fromUser` resolved from `initiatedBy` or the reply user, and `sovops-m6-default/src/services/workflow-service.ts` persists that value to `task.from.user` before resolving the next stage. If an environment creates this transition without that worker behavior, the next task can have no effective assignee and vanish from My Tasks.

Local verification on 2026-08-30 passed `npm test -- --runInBand src/__tests__/workflows/apfs.unit.test.ts`, including the regression case `taskReplyUpdate enriches documents-upload complete-deferment fromUser and keeps due date`. The fix exists in commit `b28687c2` (`fix(apfs-aefs): refresh workflow actors and senders`) and is contained in `origin/dev` plus UAT tags from `uat.399947-20260823-01` onward. For a still-broken live record, inspect the `workflow:task` rows for the APFS instance and verify whether the spawned `deferment-request-approval` task has `from.user`, `to`, and `recipient` populated; old malformed rows may need data repair or workflow reset because deploying the code does not mutate already-created task records.
