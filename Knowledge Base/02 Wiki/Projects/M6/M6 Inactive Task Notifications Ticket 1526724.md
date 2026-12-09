# M6 Inactive Task Notifications Ticket 1526724

## Status and sources

Proposal only; no application changes or deployed-data diagnosis. Latest review: work item rev13 and all six comments on 2026-11-17. Earlier screenshot review and design proposals below are historical; the latest scope clarification supersedes the earlier FYI-retention recommendation.

- [Work item 1526724](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1526724): Ruth reports notifications for handled tasks and no approved tasks under inactive My Tasks.
- Renz, 2026-10-19: existing unread red dot remains until notification click; classified as UI enhancement.
- [Gladys comment, 2026-10-22](https://dev.azure.com/asiandevbank/itd-sovops/_apis/wit/workItems/1526724/comments/20137677): hide corresponding notifications for Completed/Cancelled or equivalent inactive task status, both read and unread.
- Maria, 2026-11-03: asks Hoang to check; inline image repeats the description.
- Original screenshot shows `FYA | APFS Deferment Submitted for Approval`, including E-057294-001 / Water Authority of Fiji / FY2026 (16-Oct and 30-Sep), E-057245-001 / FY2025, and E-054097-001 / FY2026. Other attachment is an AskIT logo.

Related: [[M6 Project Workflows]], [[M6 Frontend Layout Contract]], [[M6 APFS Deferment Approval Authorization]].

## Observed local source behavior

- `m6-functions/src/functions/notification/getUserNotifications.js:23-34` queries notification by recipient and non-deleted condition, without checking current task status.
- `m6/src/app/layout/notification/services/notification.service.ts:100-118` deserializes all returned records; line67 counts unseen records in the resulting list.
- Same service, lines550-584: SignalR removal only handles an already-present matching notification of `type === 'task'` with `meta.task.status === 'Completed'`. A matching alert is replaced rather than removed; an absent record is prepended without that completion guard. Cancelled is not covered there.
- `sovops-m6-default/src/activities/apfs-notification.ts:411-437` creates APFS alerts with `meta.taskId`, `meta.stage`, `meta.action`, `meta.apfsMonitoringId`, and workflow `correlationId`; this is different from generic `meta.task.id` and synthetic task-notification `id`.
- APFS template `deferment-request-approval` / `submit` sends the exact screenshot title to the PFFM director. A blanket `type === 'task'` fix misses this alert path. Verify whether the referenced task represents the recipient's pending action, rather than merely the event source, before defining the predicate.
- Generic legacy alerts in `m6-functions/src/utils/workflow.js:914-948` carry `meta.wfInstanceId` but no exact task ID. Generic worker alerts optionally include `meta.task.id/status/stage`.
- `project-task.component.html:17-24` exposes Show Inactive, not a separate inactive tab.
- `project-task.component.ts:763-780` prefers a currently assigned task and continues; otherwise Show Inactive selects only the latest assigned Completed/Cancelled task for a non-multi-current-task workflow. This is a potential mismatch with “all tasks I have approved,” not a confirmed production cause.

## Recommended approach

1. Treat notification visibility and read state as separate dimensions. Hide stale action notifications without marking them read or deleting stored history.
2. Resolve the exact actionable task from supported payload shapes and use live task state, not a notification's historical status snapshot or the overall workflow completion state. Workflow can remain active after the user's approval step ends.
3. Filter centrally in the notification retrieval backend, batch-loading distinct associated task IDs to avoid per-notification reads. Apply the same rule during realtime reconciliation so hidden notifications cannot reappear and the unread count follows the visible list.
4. Resolve historical linkage deterministically when enough workflow/stage/monitoring information exists. Never guess using only project number, delete unknown records, or assume an unresolved task is inactive. Assess narrowly scoped backfill only if read-time resolution cannot establish an exact association.
5. Keep unrelated informational notifications. Product clarification is required for FYI notifications linked to a completed task: Gladys's wording does not explicitly distinguish action requests from completion announcements. Do not silently suppress newly delivered completion FYIs.
6. Track the My Tasks complaint explicitly. Confirm whether Show Inactive means a full per-task history or the existing latest-task-per-workflow representation. If full history is required, notification filtering alone is insufficient; retrieve and render assigned inactive task rows even if that workflow has a newer active task.

## Acceptance and evidence boundary

Validate active action alerts remain visible; read and unread inactive alerts disappear; unread count excludes them; task completion while the workflow remains active; multiple recipients; cancellation; duplicate historical alerts for one task; late SignalR delivery and reload; legacy association; FYI retention according to agreed scope; My Tasks approval history according to agreed row granularity.

No production notification/task payloads were fetched. Initial analysis was source-only; the follow-up below includes an isolated runtime callback smoke, not a deployed reproduction.

## Follow-up: persisted hidden flag proposal

The user proposed updating notification visibility when task stage/actions change, persisting a hide/completed flag and pushing SignalR. Feasible for linked records, but not already implemented and not uniformly supported by legacy metadata.

- APFS, AEFS, FC and FMC worker activities persist `meta.taskId`, source `meta.stage/action`, and a response discriminator. These are task references and event metadata, not full task documents. Generic worker notifications optionally persist `meta.task.id/status/stage`.
- APFS task response caller `src/workflows/apfs.ts:582-599` passes `updatedTask.id`; however, the additional-document submission caller at lines768-784 passes the APFS document-request record ID as `taskId`. Thus this metadata key is not universally a reference into the workflow task container.
- Legacy APFS `m6-functions/src/services/apfs/apfsNotificationService.js:287-307` uses a generated notification UUID, `type: task`, workflowInstanceId and task status/stage, but no task ID. Notification `id` must not universally be treated as the workflow task ID even when type is task.
- The inspected task constructor (`workflow-service.ts:2086-2117`) does not store reverse notification IDs. Query notification records by their task reference; avoid an additional task.notificationIds array unless justified.
- PPRA/FMA/FA reuse the same task ID across stages (`workflow-service.ts:834-850`). Invalidate the old action/assignment occurrence, not all records for the task ID indiscriminately.
- Checked-in APFS deferment definition: submit sets Submitted without a next stage; complete/Approve sets Completed and transitions to response-letter-review. The exact ticket flow has a useful task linkage, subject to deployed payload verification.
- Current worker applyTaskResponse persists updated tasks, then creates new notifications and sends those notifications over SignalR (`workflow-service.ts:979-1042`). It does not invalidate old notification records there; synthetic task broadcasts are commented out.

### Suggested contract and ordering

Use `hidden` (or the project's selected equivalent) for visibility rather than overloading `completed` or `seen`. Persist task state, identify and mark only superseded action notifications hidden, persist the next action notifications, then publish visibility updates/new notifications. Invalidate only the pre-transition occurrence so a newly created alert for the same task/stage is not caught by broad task-ID matching. Comments and unrelated actions should not invalidate an outstanding request.

The retrieval API must exclude hidden=true, with missing flags treated as visible. The frontend notification callback must remove/ignore hidden messages even when the item is not already loaded; the current callback ignores hidden entirely. Persist first and push second; lost SignalR can then be corrected on reload, while a failed hidden-flag write still requires a recoverable/idempotent execution path. Old completed tasks need an explicit reconciliation/backfill decision because future transitions cannot repair historical notification visibility by themselves.

### Runtime evidence

Executed an in-memory Node harness using TypeScript transpilation of the actual Angular NotificationService callback, invoking its prototype with minimal dependency stand-ins (no source files changed). An existing `type: alert` notification receiving `hidden: true` and a Completed task snapshot remained in the list: `remainingNotifications: 1, storedHiddenValue: true`; exit code0. The same command read the actual checked-in APFS deferment submit/complete action definitions, confirming Submitted vs Completed/next-stage above. This is isolated callback/config evidence, not browser or production verification.

## 2026-11-17 scope confirmation and remaining concerns

[Francis, responding for Gladys](https://dev.azure.com/asiandevbank/itd-sovops/_apis/wit/workItems/1526724/comments/20298181), explicitly confirms hiding all notifications linked to inactive tasks, including FYIs, and limits the statuses to Completed and Cancelled for now. Combined with Gladys's earlier comment, this includes both read and unread notifications. Returned/Declined must not be independently added to the rule; follow the actual agreed task status rather than action names.

Consequently, retaining completion FYIs is no longer an unresolved requirement. A completion FYI associated with an already-completed task can disappear immediately by design. The Tasks-screen fallback is important, but the original complaint about missing approved tasks under inactive remains unresolved by this clarification.

Current local source rechecked:

- `project-task.component.ts:768-785` still returns an assigned current task before considering inactive tasks; otherwise it selects only the latest assigned Completed/Cancelled task for ordinary workflows. This does not establish a complete approval history. No current production reproduction was performed.
- `getUserNotifications.js:28-35` still filters by recipient and non-deleted status only. Filtering future transitions alone will leave historical stale notifications unless retrieval reconciliation or a scoped backfill addresses them.
- `notification.service.ts:660-694` still only removes an existing matching `type: task` Completed message. Cancelled, alert-type completions and late-arriving completed messages are not removed.
- `apfs-notification.ts:411-437` stores `type: alert` with `meta.taskId`; legacy `apfsNotificationService.js:287-307` stores a generated notification ID, workflowInstanceId and a task status/stage snapshot without the task ID. A universal notification-id-as-task-id join would be incorrect.
- Task state has both `status` and `displayStatus`; the workflow service can update them separately. The My Tasks inactive branch uses `displayStatus`, while the current notification callback uses `status`. Implementation must define which canonical state drives the agreed rule, without conflating overall workflow completion with task completion.

### Fresh isolated runtime evidence

Ran the actual current `NotificationService.notificationCallback` method extracted with the TypeScript AST and transpiled into an in-memory harness; dependencies were minimal stand-ins. Observed:

- Existing Completed alert: visible 1, unread 1.
- Existing Cancelled task notification: visible 1, unread 1.
- Late Completed task notification not already loaded: visible 1, unread 1.
- Existing Completed task notification: visible 0, unread 0.

This confirms the callback asymmetry, not deployed payload linkage, production task state, or end-to-end browser behavior. No application code, ticket comments or shared business data were changed.

## New-data-only scope decision

The user explicitly excludes old-data support for now and wants the implementation to support new data first. No migration, historical-link resolution or backfill is required in this scope. Historical stale notifications will therefore remain; this is an accepted scope limitation, not an implementation blocker.

Recommended boundary (not yet separately confirmed): manage newly created notifications carrying an explicit lifecycle/task association, including notifications created after rollout for already-running workflows. Do not equate “new notification” with “new workflow instance,” and do not retroactively process unmarked existing notifications.

Remaining design concerns:

- New writes still need correct ownership: the current APFS additional-document path (`apfs.ts:768-784`) supplies a document-request ID as taskId. New timestamps do not make every existing writer's metadata a real workflow-task reference.
- PPRA/FMA/FA explicitly reuse task IDs across stages (`workflow-service.ts:927-958`). A broad task-ID hide must not hide the next active stage's new notifications. Do not expand the approved Completed/Cancelled rule to every action/stage transition.
- If visibility is persisted, task persistence and notification visibility writes are separate operations (`workflow-service.ts:1088-1133`). A task may persist while a later visibility update fails. The implementation needs a repairable/idempotent path for managed new records; sending SignalR alone is not persistence.
- Handle all affected terminal tasks, not only the task directly acted on: the service can also cancel other current tasks in one response (`workflow-service.ts:1021-1035`).
- Retrieval, SignalR and unread-count visibility must agree. A delayed old visible event must not resurrect a hidden notification; reload must honor stored visibility. Completion FYIs created after the terminal transition must be hidden at creation or filtered, rather than relying solely on hiding preexisting records.

The original Inactive approval-history complaint remains a separate scope question; excluding old data does not imply that task-history behavior is fixed. This follow-up is source-based design review only; no implementation or new runtime verification was performed.

## Proposed explicit task association contract

Design proposal, not implemented or approved: put an optional `meta.taskLink` object on newly created task-bound notifications, containing `taskId` and `workflowInstanceId`. Both identify persisted Cosmos workflow/task ownership; workflowInstanceId is the Cosmos instance ID, not the Temporal workflowId/runId. Notification.id remains the independent notification identity.

Why a distinct association rather than interpreting existing metadata: current meta.taskId can be a document-request ID, and the user excludes old-data processing. Presence of taskLink explicitly opts a new record into the task-visibility rule without guessing legacy references or relying on a deployment timestamp. Existing descriptive metadata is not an alternative lifecycle association.

One task owns many notification records, including one per recipient. Do not add reverse notificationIds arrays to tasks or a join container. Query notification records by the taskLink pair when a task becomes Completed/Cancelled; persist hidden and publish per-notification visibility updates. Hide all linked recipients' notifications, not only the action actor's copy.

The producer must provide the actual task whose state governs visibility, not merely the event-source object. Request record IDs remain separate metadata. If one generic notify call covers several tasks, create task-specific notifications with explicit ownership rather than picking tasks[0]: current resolveNotify sets ctx.task only when tasks.length === 1 (`workflow-service.ts:2476-2481`), so this path needs deliberate handling during implementation.

For the currently approved terminal-status-only rule, taskLink does not need stage or occurrence identifiers. Task reuse across stages is not by itself grounds to hide notifications on every stage change; final task terminal state hides linked records. Per-stage expiry or “hide immediately after each approval even while the reused task remains active” would require a separately agreed lifecycle-occurrence rule. This refines the earlier broad warning about task-ID hiding rather than adding stage expiry to scope.

At creation, terminal-owner notifications (including completion FYIs) must be hidden according to the agreed rule, with authoritative reconciliation for a creation-versus-completion race. A notification without a taskLink is not assumed inactive and is not retroactively repaired. The contract must cover every new task-bound producer; missing links there are implementation defects, not an acceptable silent fallback.

## Stage-level extensibility refinement

The user asks whether the association can later support deletion by stage. It can, but taskId + workflowInstanceId alone cannot distinguish prior stage occurrences once task records are reused. Adding stage information only later would leave notifications created before that extension unclassifiable without historical reconstruction.

Revised recommendation (still a proposal, not implementation approval): capture `stage` and `stageOccurrenceId` inside taskLink from the start, alongside taskId and workflowInstanceId. Stage is the task's canonical stage code; stageOccurrenceId identifies one activation of that stage for that task. The task persists its current occurrence identity, and notification producers copy it rather than generating an identity per notification.

- New task/stage activation gets an occurrence identity; explicit exit-and-reentry gets a new one even if the stage code is unchanged.
- Retries of the same transition reuse the already-persisted/derived identity. Comments, read state and ordinary within-stage status changes do not create occurrences.
- A return loop such as review A -> update B -> review C retains the same stage code for A/C but distinct occurrence IDs. Expiring A must not affect C, including with delayed processing.
- Existing task sequence/batchId fields are not proven substitutes: the inspected PPRA/FMA/FA task-reuse branch changes stage/status without incrementing sequence, whereas new-task creation increments sequence.

Current release still hides by task terminal status only. A future stage-exit rule can target the pair taskId + previous stageOccurrenceId (also checking workflowInstanceId); a task-terminal rule targets all taskLinks for that task. This separates association from expiry policy without introducing a generic rule engine or enabling stage expiry now.

Distinguish visibility expiry from hard deletion: existing ticket requests hiding, so stage expiry should initially use the same persisted hidden mechanism. Physical deletion is a separate retention decision and cannot be reversed. No code, existing notifications or task data were changed for this design review.

## Selecting the occurrence to expire

The engine must capture the source task's persisted active occurrence before applying an accepted action. The accepted transition persists both the closed source occurrence and any opened target occurrence in durable transition/trail data, and passes that exact closure identity to notification invalidation. A retry reuses the accepted transition's identities, never rereads the latest active occurrence and assumes it is the one to expire. Conditional task-version/expected-occurrence checks prevent a stale action from closing a newer round.

Invalidate by workflowInstanceId + source taskId + closed occurrenceId. A newly created target task uses its own task identity; do not assume the source and destination task IDs are equal. A delayed cleanup for round A therefore cannot touch round C. New notification creation also needs to respect an already-closed occurrence so delayed producer retries cannot resurrect it.

APFS source evidence:

- `m6-reference/workflow/definition/apfs.json:558-567`: audited-financial-statements-review action return marks the source task Cancelled and transitions to documents-upload.
- `apfs.ts:1193-1225` invokes resubmitApfsMonitoringWorkflow; `activities/apfs.ts:1150-1171` marks the old monitoring for resubmission and creates a new monitoring ID.
- Deferment approval has submit -> Submitted and return -> Returned with no next-stage transition (`apfs.json:732-762`). Thus a stage-entry-only identifier is insufficient if future policy expires each review submission.

Terminology refinement: prefer `occurrenceId` meaning one configured actionable round, rather than promising that `stageOccurrenceId` only changes on stage entry. Future per-round policy must explicitly map actions that close/open rounds, including submit/return/resubmit within the same stage. An occurrence ID provides correlation, not the business decision about when expiry occurs. Current release remains Completed/Cancelled only; no implicit Returned expiry was approved.

Existing APFS notification responseDiscriminator (`response-${trail.length}` when the final trail action matches) distinguishes repeated response notifications for notification identity. It is not itself an authoritative close/open lifecycle contract.

At this design checkpoint there was no implementation/runtime proof yet. The implementation and final delivery evidence are recorded below.

## Approved design constraints

The user explicitly agreed to the three implementation constraints on 2026-11-17:

1. Engine-owned association must identify the correct workflow task/actionable occurrence for every new task-bound notification producer; document-request source IDs are not workflow-task IDs. Handle each affected task independently.
2. Accepted task transitions durably persist closed/opened occurrence identities with task state. Retry/late cleanup targets the recorded closed occurrence, not the latest active one; late notification creation cannot resurrect a closed occurrence.
3. Expiry policy is explicit. Current behavior is limited to Completed/Cancelled, including FYI/read/unread; Return/resubmit/reassignment/document-request occurrence-expiry behavior must not be enabled implicitly.

Working scope remains new notifications only, no backfill, persisted hiding rather than hard deletion, association capable of future round-scoped expiry, and no Inactive task-history correction in the notification change. Implementation verification must cover cancel/resubmit, retry and delayed cleanup/creation, multiple recipients, reload and unread badge consistency.

This section records the design-approval checkpoint. Subsequent application changes and runtime verification are recorded below.

## Implementation work and exercised evidence

The user authorized implementation across all workflows and merge into dev, retaining feature code and related fixes together for possible production backport. Created `fix/1526724-notification-lifecycle` from fresh origin/dev in each independent repository using isolated worktrees: frontend baseline e876ff66a, Functions baseline 63557bda, worker baseline 60282101. Do not merge dev ancestry wholesale into production; retain feature commit/PR identities for selective backport.

Exercised during implementation (not deployed production verification):

- Actual worker lifecycle helper with actual CosmosService against a unique disposable local-emulator database: eight scenarios passed, including same-stage rounds without premature expiry, all-recipient read/unread cancellation, reopen/late creation/old cleanup, stale-write rejection, terminal FYI, repair after task persistence followed by notification-write failure, monotonic hidden retry, and 120-recipient batching with eight Cosmos queries.
- Actual Functions notification handlers/helpers against uniquely prefixed local task/notification records: seven scenarios passed, including scoped opt-in tombstones, default filtering, seen/unhide/cross-user checks, delayed old-round creation, unchanged unlinked legacy records, stale legacy action409 and GET recovery without historical hidden-content rebroadcast. Local SignalR HTTP receiver captured minimal events; own records removed afterward.
- Real isolated Temporal server generated an origin/dev FYI history with 17 events and no patch marker, replayed successfully against the candidate; a new linked FYI history with 19 events/core_patch also replayed and preserved the exact captured taskLink.
- Native Angular NotificationService and actual NotificationComponent/renderers with isolated transport: hiding read/unread, delayed old-ID/new-ID events, reopened round, country hide, reload and badge behavior verified. Found and reproduced stale GET overwriting the new round B; touched-live-key reconciliation fixed it, and native rerun retained B/unread3. No browser errors observed.
- Frontend production build passed with budget/CommonJS warnings. Full final dots-reporter suite exited successfully: 3,066 passed, 17 existing skips. One earlier progress-reporter run completed the same passing tests but did not exit before the command deadline; no runner settings changed. Restored focused suite passed83 after a deliberate occurrence-predicate inversion caused35/43 behavioral failures, proving regression sensitivity.

Frontend reviewed and approved, including immutable expectedOccurrenceId capture before opening an action dialog. Server review surfaced historical full-content hidden-event rebroadcast, retry false-success on unrelated ETag changes and sequential per-recipient reads. Those findings were corrected before the corresponding merges; final server security review reported no remaining required findings.

## Final dev delivery — 2026-11-17

All three PRs were read back as Completed into dev, linked to ticket1526724. Source branches were retained; no policies/hooks were bypassed and work item state was not automatically transitioned.

| Repository | Dev PR | Feature commit | Dev merge commit | Final test evidence |
| --- | --- | --- | --- | --- |
| m6 | [111668](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111668) | 490e887d55b06fff58f81144f25e64373616fe9b | a770567c425647ab12fe27f933d41107c3035325 | 3066 passed;17 existing skips; production build passed |
| m6-functions | [111669](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111669) | 0b1f771fe3c3b609ef93b3dbdc608c0915b0e52e | f69c64d76b35636ee92bce3ece8ad02e92237c82 | 3539 passed;18 existing skips; no package build script |
| sovops-m6-default | [111674](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111674) | 0fac338c3344900ac4ebe939dfc6f81e21c38c9c | 78fa6f45c3c2a5ca758e8c516a31b73c19bda9dc | 1244 passed;12 existing skips; build passed |

Worker final focused engine/pre-closing suites passed81. Nonpersistent test mocks were replaced with JSON-backed authoritative Cosmos fixtures; accepted actions use distinct activity IDs and retries preserve their ID. Removed incidental wording/mock-wiring assertions instead of weakening production guards; no new skipped tests.

Additional exercised runtime proof:

- Actual WorkflowService with real local Cosmos passed four scenarios: task persisted/instance-write failure then retry, unrelated instance-field preservation, old A retry after B, stale expectation rejection and terminal FYI hiding.
- Real Temporal baseline and new AEFS cleanup histories each had58events and replayed successfully against the candidate; new history captured the original cleanup source under core_patch. Together with the FYI pair above, both workflow command changes have old/new replay proof.
- Scoped lint/format and normal commit hooks passed. Worker retains Temporal advisory warnings; frontend build retains budget/CommonJS warnings. These are not claims that every repository-wide warning was eliminated.

Final contract: new explicit taskLink only; task lifecycle stores stage/occurrence history; accepted transitions retain a recoverable pending plan then archive minimal completed receipts. API default filters hidden notifications; opt-in includeHidden=true and SignalR use minimal tombstones. Current policy hides all linked FYI/read/unread recipient copies only on terminal task status, never implicitly on Returned/Declined.

Operational limits: source-less first pre-patch delivery after reopen fails closed rather than guessing old linkage; stored managed batches can recover their captured source. Missing optional expectedOccurrenceId/version cannot distinguish separate stale HTTP submissions. Cosmos task/instance/notification writes are not a cross-document transaction; incompatible domain mutations surface conflict.

Historical backport guidance (superseded by the changed requirements below): retain focused feature commits rather than merging unrelated dev ancestry. The feature introduced task-notification-lifecycle-source-link-v1 and aefs-task-notification-cleanup-source-v1; their history implications still matter for rollback. Original contract notes were delivered in m6-functions/docs/notification-lifecycle.md.

This verifies local runtime behavior and dev source merges, not deployed dev/production behavior. No production merge/deployment, old-data backfill or Inactive task-history repair was performed. Verification scripts/exported baselines/browser bundle were removed; own Temporal/native services and browser tab were stopped/closed. Scoped JSON evidence remains under output/1526724-*-evidence.json.

## Changed requirements — revert PRs requested, 2026-11-19

The user requested PRs reverting all three delivered changes because requirements changed. Scope is PR creation only: no merge, auto-complete, deployment or data cleanup. The original implementation/backport recommendation is superseded; retain the feature branches for reference, not approval to ship those requirements to production.

| Repository | Original PR | Revert PR into dev | Revert commit | Final verification |
| --- | --- | --- | --- | --- |
| m6 | 111668 | [112007](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112007) | 494a7ab664294a4a220ae33262e57d98702f64dd | 3030 passed;17 existing skips; production build passed |
| m6-functions | 111669 | [112008](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112008) | dc893ad651bc1ccc1faecb1941bd142fb72fc7c0 | 3519 passed;18 existing skips |
| sovops-m6-default | 111674 | [112005](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112005) | ba2c50b75a86adc212bb1a33e974ca8a4932b599 | 1135 passed;12 existing skips; build passed |

All three were read back Active/non-draft, target refs/heads/dev, autoComplete null. Source branch is revert/1526724-notification-lifecycle in each repo, from fresh dev d2fa3e91b / 1aeef9af161f5b7c22f8c9adf8bfbf42f70c6e21 / 97920becdbbf986ac886deb1adbb88e276ea1f5a respectively. Mainline-1 merge reverts applied without conflicts and retained subsequent dev changes. Original checkouts/feature branches remain untouched.

Worker adjustment beyond the inverse patch: the later administrative Reset test depended on the original lifecycle Cosmos fake. A local stateful fixture preserves that newer regression after removing the fake; no extra production behavior was added. One restored trailing space was corrected. Normal commit hooks passed in all repos; no new skipped tests.

Runtime proof is isolated, not deployed-environment proof: actual restored NotificationService rendered in Chromium passed initial GET/unread, live task, Completed removal, reassignment removal and reload with zero browser errors. Actual GET handler with isolated storage passed gzip/sort and owner403, and confirmed persisted hidden=true records return unchanged with full content. Actual compiled persistFyiNotifications with isolated persistence produced distinct recipient records without lifecycle enrichment.

Before merging/deploying, coordinate client/Functions/worker rollback. Code revert does not remove persisted taskLink/occurrences/receipts/hidden flags or undo delivered notifications. Restored GET does not filter hidden flags, so previously hidden notifications can reappear. Worker revert removes both Temporal patch branches; compatibility with running histories that recorded them is not established. Require replay assessment plus suitable worker version routing/drain before deployment; build/Jest/helper smoke is not proof of safe live rollback.

Owned smoke server/browser and temporary scripts/bundle were cleaned up. Scoped observed evidence remains in output/1526724-revert-evidence.json. No production changes, live namespace operations, business-data rewrite or actual dev merge occurred.

## User-merged revert deployed to DEV and REG — 2026-11-19

User reported the revert PRs merged and explicitly requested deployment of dev from all three repositories to DEV and REG. Queued one normal run per repo with DEV/REG true, all other target parameters false, and exact self versions pinned. No production target was enabled; no source, pipeline, permission or quality-gate settings were changed.

| Repository | Run | Pinned dev source | DEV / REG deploy | Overall |
| --- | --- | --- | --- | --- |
| m6 | [452132](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=452132) | 35536f538986abfe81bd4f154c7327eece36d7ca | succeeded / succeeded | partiallySucceeded |
| m6-functions | [452134](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=452134) | 9835e57693c2771b79f2ea022eaba7fcac2bf200 | succeeded / succeeded | succeeded |
| sovops-m6-default | [452133](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=452133) | 3439cebccb1cc335bf3b11d5dead652955931571 | succeeded / succeeded | partiallySucceeded |

All six deployment stages reached terminal success; unselected environment stages were skipped. Frontend finished06:52:12UTC, Functions06:46:43UTC, worker06:50:49UTC.

Security/quality qualifications:

- Frontend Snyk OSS report:17 High,0 Critical. Worker OSS report:37 High,6 Critical, including repeated @grpc/grpc-js certificate-validation findings. These are scan finding counts, not a claim of distinct exploitable vulnerabilities. High/critical validators exited1; existing pipeline marked SAST succeededWithIssues and continued. Do not describe the security gates as passing.
- Frontend test stage succeeded. Functions test stage succeeded while actual tests and coverage were skipped by the existing NODE|22-versus-node template condition. No test configuration was changed in this deployment.
- Functions release annotation writes to DEV/REG Application Insights returned403 due to missing Annotations/write; AzureFunctionApp deployment itself succeeded. Frontend npm/token-replacement/deprecated-task and worker DOCKER_FILE_NAME/LANGUAGE replacement warnings remain; no configuration values/secrets were changed.

Runtime/readiness checks:

- DEV and REG Container Apps both use acrripsovopssea.azurecr.io/v1.0/sovops/workflow/m6/default:452133-20261119-01. DEV ready revision step-sovops-m6-dev-sea--0000421 and REG step-sovops-m6-reg-sea--0000498 match latest revisions; ARM reports provisioning Succeeded, running Running, minimum replicas1. Read-only revision checks also reported Healthy/Provisioned/Running.
- https://dev.m6.sovops.adb.org/ and https://reg.m6.sovops.adb.org/ return200 with new Last-Modified06:51:45/06:51:44UTC. Fresh browser loads reached ADB SSO with no browser errors observed; authenticated application/business flows were not exercised.
- Both Function App root probes returned401; endpoint response is not proof of authenticated application health.

Preview denied shared-template READ on frontend/worker, but normal authorized queues succeeded without fallback/overrides. See [[M6 Operations and Testing]] for the operational distinction.

No production deployment, live workflow replay/reset, business-data migration or rollback of already delivered notifications. Running-history compatibility remains outside the readiness proof. Closed own browser tabs and removed the temporary observer; observed evidence retained in output/1526724-dev-reg-deployment-evidence.json.

## New requirement review — 2026-11-20

Read incident rev37/all9comments and new task1558449 rev1/no comments. Latest direction is All/FYA/FYI tabs plus read filtering, following the Nov19 decision to retain outcome notifications long enough for recipients to see them. User excludes historical-data concerns and requests questions/concerns only.

Authenticated Figma MCP context/screenshot/metadata verified exact node34168:554767; no web-derived design findings. Actual frame has All selected, visually off Unread toggle and Mark all as read. Only one frame exists on its page; retention, read trigger, toggle-off semantics, bulk-read scope and category transition semantics are not specified. Full source evidence, proposed defaults and open decisions: [[M6 Notification Tabs and Read State Ticket 1558449]].

Do not silently carry over the withdrawn immediate terminal-hide/occurrence design. Current dev has new-data classification/read-persistence gaps (task/alert differs from FYA/FYI; task-shaped reminders skip seen writes); these do not imply historical migration or approval for a broad lifecycle rewrite. No application changes or tests in this review.
