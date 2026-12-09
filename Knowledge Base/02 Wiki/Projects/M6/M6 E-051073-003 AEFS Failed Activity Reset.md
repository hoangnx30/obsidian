# M6 E-051073-003 AEFS Failed Activity Reset

Related: [[M6 Project Workflows]], [[M6 Temporal Patching Mechanics]], [[M6 Operations and Testing]].

## Observed production evidence — 2026-11-19

- Namespace: `sovops-m6-prd.hbbat`.
- Workflow: `E-051073-003:aefs:a6e05d6e-48e5-43e0-a339-7aa2d610a5e0`.
- Inspected failed run: `1c2b4446-78a7-4912-bb87-76b02688b73c`.
- Authenticated Temporal Cloud UI: event119 schedules `applyTaskResponse`, Activity ID18, referencing completed workflow-task event118. Event120 shows attempt10; event121 records `RETRY_STATE_MAXIMUM_ATTEMPTS_REACHED`, HTTP502, stack `GraphService.mail → WorkflowService.notifyMailByUserIds → applyTaskResponse` on November13.
- Event124 has `WORKFLOW_TASK_FAILED_CAUSE_RESET_WORKFLOW`, reason `Issue fixed; manually retry failed workflow`, base run `01a0eb2c-4cd5-7141-8d00-c7a14bb666c7`, new run matching inspected run. It resets the task started at123, after activity failure121.
- New task125–127 fails workflow at128 on November19 09:29:52 GMT+7, total new-run duration227ms. No new activity execution appears after reset. This reset retained the failed activity result rather than retrying the activity.

## Targeted recovery procedure

In `http://localhost:5173/utils`, select **Reset Failed / Running Temporal Execution**, environment **Prd**, exact workflow/run IDs above, target **Explicit workflow-task event ID**, event **118**. Alternative: **Before an activity**, Activity ID **18**, Activity type `applyTaskResponse`, occurrence Last; the resolver should match scheduled event119 and reset event118.

Do not select Last workflow task: it is after the exhausted activity. Do not confuse this utility with Reset Workflow/Task, which mutates business records.

1. Supply a valid PRD Access Token in the utility's Access Tokens panel without posting credentials in chat.
2. Dry Run / Preview must resolve `resetToEventId: "118"`, expected previous run and `newRunId: null`.
3. Before real reset, confirm no newer execution is already active and reconcile current workflow task/instance data; an execution reset does not roll back Cosmos side effects.
4. Only then run reset. Capture the new run ID; verify a fresh `applyTaskResponse` execution succeeds and the expected business task/instance state is consistent. Running alone is not sufficient proof.

## Risk and verification boundary

At the initial inspection, local source `sovops-m6-default/src/services/workflow-service.ts` persisted instance/task/notifications before sending mail; whole-activity retry risks included repeated writes, trail entries, new task creation and notifications. See the post-reset findings below for subsequently observed repeated trail entries; deployed source and complete live Cosmos records remain unaudited.

Initially, prepared form fields were read back and visually inspected. PRD Dry Run returned HTTP401 with no saved PRD token. The assistant performed no reset. The user subsequently reported completing reset; the resulting execution was independently inspected below.

Evidence: [Temporal history event124](https://cloud.temporal.io/namespaces/sovops-m6-prd.hbbat/workflows/E-051073-003%3Aaefs%3Aa6e05d6e-48e5-43e0-a339-7aa2d610a5e0/1c2b4446-78a7-4912-bb87-76b02688b73c/history/events/124). Reset resolver: `m6-functions/src/utils/internal/workflowUtil.js`, `resolveWorkflowResetTarget` / `resetWorkflow`.

## Post-reset verification — 2026-11-19

User reported resetting. Authenticated Temporal search showed one Running execution for the exact workflow ID: `b599b947-00d0-40db-99f5-a404aea96f66`, started09:43:26 GMT+7. Old Failed/Terminated executions remain historical runs, not concurrent active runs.

- Reset marker118 is followed by newly scheduled `applyTaskResponse` at122, Activity ID18, attempt1 at123, Completed at124 (09:43:28 GMT+7).
- SignalR completes at130; in-app notification completes at136 with status `sent`; M3 notification completes at142 with status `sent`. Last task completes at145, with no pending activity or subsequent failure observed. This proves the failed activity path recovered, not full business-process completion or mailbox delivery.
- Decoded activity result124 was read from the page's existing successful codec response, not by querying live Cosmos. It reports instance stage `audited-financial-statements-review`, status/displayStatus `In Progress`, `completed:false`.
- Instance `currentTasks` contains exactly `1b9c7ec1-2db6-4965-babf-fd8425c06173`, matching the returned newly persisted Audited Financial Statements Review task, In Progress, recipient `15baba67-8738-4403-aa05-6674b8bc3cde`, created09:43:27 GMT+7.
- Updated Documents Upload task `01a719d1-566a-41c4-88f8-0545a57a38e3` is Completed. Its trail has13 entries: one `complete-aefs`, ten `complete` entries during November13 retry attempts, one `complete` at09:10:54 November19, and one `complete` at09:43:27 November19. Repeated complete actions are **observed**, not merely hypothetical. They do not establish the count or current status of older review task records.
- The returned instance's stored `runId` remains original `01a0eb2c-4cd5-7141-8d00-c7a14bb666c7`; actual Temporal execution is the new run above. No claim about routing correctness was made without caller verification.

### Initial live-data access gate — subsequently cleared

Scoped production GETs for monitoring ID/project and AEFS instances returned401: local scripts token expired November10. Azure CLI token acquisition for the API audience failed AADSTS65001 (missing consent). Read-only Cosmos key access failed RBAC; AzureCliCredential direct scoped query was denied403 by the account firewall. No auth configuration, firewall or production data was changed.

Initially requested a valid PRD token through the utils Access Tokens panel, never in chat. The user subsequently saved one; current instance/task/monitoring reads succeeded as recorded below. Do not reset again merely because old runs remain Failed.

Evidence: [recovered activity result124](https://cloud.temporal.io/namespaces/sovops-m6-prd.hbbat/workflows/E-051073-003%3Aaefs%3Aa6e05d6e-48e5-43e0-a339-7aa2d610a5e0/b599b947-00d0-40db-99f5-a404aea96f66/history/events/124).

## Live production data audit after token supplied

Used the existing utils UI with saved PRD token; credentials were not extracted or copied. **Copy Workflow Data to Local** ran only **Fetch / Preview from Source**, project `E-051073-003`, definition `aefs`, copy mode off, live restart off and Redis resync off. HTTP200 preview returned one instance, three non-deleted tasks and one definition, no truncation. Separate **Load Monitoring Item** read the exact monitoring ID/project successfully. No Save, Delete, Copy, restart, signal or reset was executed.

### Task records

| Task ID | Stage/status | Created, GMT+7 | In currentTasks |
| --- | --- | --- | --- |
| `01a719d1-566a-41c4-88f8-0545a57a38e3` | Documents Upload / Completed | 2026-09-29 10:19:05 | No |
| `f7c9a7cb-e64a-412d-9ed1-a7952d70bb98` | Audited Financial Statements Review / In Progress | 2026-11-19 09:10:54 | **No — stale/unreferenced task** |
| `1b9c7ec1-2db6-4965-babf-fd8425c06173` | Audited Financial Statements Review / In Progress | 2026-11-19 09:43:27 | **Yes — current task** |

Both review tasks belong to the same instance/batch, sequence1, same recipient `15baba67-8738-4403-aa05-6674b8bc3cde`, with empty trails. Thus one extra non-deleted In Progress review task is confirmed, not twelve extra review tasks. Upload task's12 `complete` trail entries are confirmed by the independent export as well.

The instance has `completed:false`, stage `audited-financial-statements-review`, status `In Progress`; every currentTasks ID resolves, and the current task stage/status matches the instance.

### Monitoring record

- ID `a6e05d6e-48e5-43e0-a339-7aa2d610a5e0`, project `E-051073-003`, FY2026, agency `14654_1141374`; ID/project match instance inputs/subject.
- `isUploadCompleted:true`.
- `actualSubmissionDate` and `dateUploaded`: `1794541085` = November13 10:38:05 GMT+7; reset did not replace these with today's time.
- Due date `1806451200` = March31,2027 UTC.
- Raw fields remain `submissionStatus:submission-status:not-yet-submitted`, `reviewedStatus:reviewed-status:not-yet-reviewed`, `auditorOpinion:aefs-review-response:not-submitted`.
- Do not automatically patch raw submissionStatus from those values alone: local frontend AEFS `submissionLeftRows` derives displayed status through `deriveSubmissionStatus(documentsUploadTask, migratedDocumentPresence)` rather than this raw field; `upsertAefsMonitoring` writes dates/links but not submissionStatus. Live frontend rendering was not exercised.

### Recommended handling and limits

Keep the09:43 current task and running execution. Proposed minimal repair, **not performed**: retire/cancel the09:10 stale task without changing instance.currentTasks; inspect and retire notifications targeting that stale task and invalidate corresponding caches through supported maintenance APIs. Preserve the historical trail unless a separate approved audit policy requires repair. Broad Reset Monitoring Item/Delete Item and Related Workflow Data is inappropriate: it removes the valid lifecycle too.

No claim of zero duplicate notifications: `exportWorkflowData` filters notifications only by `meta.workflowInstanceId`, while this execution's returned notifications use `meta.wfInstanceId`; absence of a notification export item is not proof of absence.

Local V2 task handler calls `getWorkflowHandleForInstance(client, instance)` with default `legacyPinRun:false`; non-split legacy instances resolve the current workflow ID without pinning saved runId. The old stored runId alone is therefore not sufficient evidence of broken task routing. Actual next-action mutation was intentionally not attempted.
