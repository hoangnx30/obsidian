# M6 APFS AEFS My Tasks Missing Reviewer Metadata

## Original observation — reclassified, not an open bug

During the remaining due-month QA, current Chrome ADB profile at localhost:4200/tasks?user=UBK showed E-043197-013 upload rows in All Tasks but no rows in My Tasks. Browser logs confirm the requested UBK impersonation. Search was restricted to E-043197-013.

Local workflow task snapshots already had populated to arrays and no taskReviewerId before due-month edits. The query in m6/src/app/features/task/project-task/project-task.component.ts around line 944 requires taskReviewerId for APFS/AEFS; isTaskAssignedToCurrentUser around line 1290 also requires it. All Tasks displays the current due dates but assignee labels are empty for these native tasks. Thus due-date persistence passed, while the My Tasks visibility/deadline case failed.

No task-list code was modified during this QA pass. A future fix should establish the canonical assignee mapping for native and legacy monitoring tasks and align both server query and client filtering, with regression coverage. Do not repair only one predicate or mutate existing task assignments blindly.

Evidence: /private/tmp/m6-due-months-my-tasks-failed.png and pre-test project snapshot /private/tmp/m6-due-months-E-043197-013-before.json.

Related: [[M6 APFS AEFS Due Date Reconfiguration Concerns]], [[M6 Configurable APFS AEFS Due Months]], [[M6 Project Workflows]].


## User-confirmed contract and correction — 2026-10-27

User reminded that APFS/AEFS My Tasks filters taskReviewerId, rather than routing to. Inspection found both reference definitions intentionally set documents-upload.taskReviewerId to null initially. Asked whether to assign initial FMS or preserve null; user explicitly chose: “Giữ receiver null; task chưa upload chỉ hiện ở All Tasks”. This supersedes the original F01 diagnosis and any proposal to infer ownership from to or populate the initial receiver.

Therefore the observed empty My Tasks list for this project's unassigned upload tasks is expected, not a filter defect. No runtime task-list code, original task records, participant definitions or FC/FMC behavior were changed. One frontend logic regression was added for null/missing receiver with current user in to.

Verified in current Chrome as UBK with six disposable local task fixtures (three per APFS/AEFS):
- Reviewer UBK with a different to recipient: shown in My Tasks.
- Another reviewer with UBK in to: excluded from My Tasks.
- Null receiver with UBK in to: shown only in All Tasks.

All six appeared in All Tasks; exactly the two UBK reviewer fixtures appeared in My Tasks. All six exact fixture IDs and their cache entries were removed and read-back checked. Reloaded UI again excluded original unassigned uploads from My Tasks and retained them in All Tasks. No additional Reset or core monitoring change occurred. 96 project-task/participant logic tests passed in ChromeHeadless. Same feature branch, no commit/push.

Evidence: /private/tmp/m6-my-tasks-reviewer-contract-pass.png (temporary QA data, removed after capture), /private/tmp/m6-my-tasks-contract-final-all-tasks.png (original data after cleanup), /private/tmp/m6-due-months-qa-report-20261027.md (corrected report).

Related: [[M6 APFS Task Actor Mapping]], [[M6 APFS AEFS Due Date Reconfiguration Concerns]].

## Live UBK read-back after clarification — 2026-10-27

Read-only local Cosmos verification resolves UBK to Bernard Kera (50286a9a-0617-458c-8f05-f7f47c7e0cdc). All seven current APFS/AEFS tasks for E-043197-013 are In Progress Documents Upload with to containing UBK but taskReviewerId explicitly null. None has UBK as receiver; the FA setup task is Completed. The empty project-filtered My Tasks view is therefore expected under the user-confirmed contract, not a case-normalization failure. No data or code was changed.

## Financial Accounting Setup visibility — 2026-10-27

Read-back of E-043197-013 FA setup task cc1da3dc-be02-46cf-9f17-62621f41b700: to contains UBK, status/displayStatus Completed, internal=true, taskPreparerId UBK. Ordinary FA setup membership follows to; its absence is independent of APFS/AEFS nullable receiver semantics. Project task queries always exclude internal=true, including Show Inactive; Completed is additionally excluded by default. Thus this internal migrated FA setup does not appear in All Tasks or My Tasks even if Show Inactive is enabled. No code/data changed. Source: project-task.component.ts buildProjectWorkflowTaskFilter around line954. Related: [[M6 FA Setup Edit Gating]].
