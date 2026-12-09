---
type: fix-note
status: active
created: 2026-08-18
updated: 2026-08-18
tags:
  - knowledge-base/projects
  - m6
  - apfs
  - aefs
  - notifications
---

# M6 APFS AEFS Completed Upload Notification Guard

## Summary

Production `/tasks/project-tasks` showed noisy APFS/AEFS task notifications even when related monitoring uploads should no longer be reminded.

The root cause is in the scheduled APFS/AEFS notification services, not the Angular task-table projection. The Project Tasks page already has a frontend display rule for APFS/AEFS `documents-upload` rows, but the timer services generated persisted M6/M3 notifications directly from workflow `task` records by stage, status, and due date.

## Fix

`m6-functions` now fetches the APFS/AEFS monitoring row together with `fiscalYearEnded` and suppresses all `documents-upload` notification generation when `isUploadCompleted === true`.

This covers the 3-month document upload reminder, overdue follow-up reminders, and document-upload escalations because they all pass through the shared notification data construction path.

## Related Task Creation Finding

`Reminder Letter Review` task creation is separate from notification generation. The APFS workflow definition starts with `reminder-letter-review`, so any new APFS workflow instance creates that task first.

The daily `timerStartApfsAefsWorkflowsForNewYear` job starts workflows for current-year APFS/AEFS monitoring rows. AEFS has a three-month-before-due-date start eligibility check, but APFS does not. Therefore current-year APFS monitoring rows can receive APFS workflow instances immediately, and those instances create `Reminder Letter Review` as the first task.

The automatic workflow-start paths are:

- `timerStartApfsAefsWorkflowsForNewYear`, scheduled daily in `m6-functions`, which calls `triggerApfsAefsNewYearWorkflows({ year: currentYear() })`.
- APFS/AEFS monitoring create APIs when called with `startAPFSWorkflowForYears` or `startAEFSWorkflowForYears`.
- Direct APFS/AEFS workflow start endpoints, which require an explicit HTTP call.

The FM setup completion handler starts FC/FMC/FMAP/FSMA monitoring workflows, not APFS/AEFS workflows.

## Future-Year Workflow Guard

The APFS/AEFS yearly workflow automation should not start current-year workflows. Current-year workflow creation belongs to the normal project/system path, while the scheduled job should only prepare future-year monitoring workflows.

The scoped production fix for PR 97740 only changes the manual/create-request arrays `startAPFSWorkflowForYears` and `startAEFSWorkflowForYears`. Before appending requested monitoring IDs for workflow startup, they query whether the project number already has any APFS/AEFS instance for that workflow type. If one exists, the requested years may start. If none exists, the requested explicit start is skipped and treated as a data issue.

The earlier timer and notification observations remain diagnostic notes, but they were removed from the scoped PR after review direction narrowed the fix to the project-number instance check.

## Source Anchors

- `m6-functions/src/services/apfs/apfsNotificationService.js`
- `m6-functions/src/services/aefs/aefsNotificationService.js`
- `m6-functions/src/services/workflow/apfsAefsNewYearWorkflowService.js`
- `m6-functions/src/functions/job/timerStartApfsAefsWorkflowsForNewYear.js`
- `m6-functions/src/services/m3ProjectDataService.js`
- `m6-functions/src/services/aefs/aefsService.js`
- `m6-reference/workflow/definition/apfs.json`
- `m6-functions/__test__/services/apfs/apfsNotificationService.test.js`
- `m6-functions/__test__/services/aefsNotificationService.test.js`
- `m6-functions/__test__/services/workflow/apfsAefsNewYearWorkflowService.test.js`
- [[Knowledge Base/02 Wiki/Projects/M6/M6 APFS Task Actor Mapping]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 APFS AEFS Follow-up Notification Dedupe]]
