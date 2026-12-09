---
type: synthesis
status: active
created: 2026-08-13
updated: 2026-09-13
tags:
  - knowledge-base/projects
  - m6
  - apfs
  - workflow
---

# M6 APFS Task Actor Mapping

## Summary

Five APFS Dress Rehearsal bugs (`1462429`, `1462352`, `1462347`, `1462302`, and `1462219`) expose one frontend projection problem in `apfs-submission-review-monitoring`: mutable task-routing fields are being used for values that the product defines as a fixed stage-to-role display matrix.

The table uses `workflowMonitoringRows()` with component-local `getPreparer()` and `getReviewer()` methods. Stable FMS/PTL display roles must not swap when a task is Submitted or Returned.

## Stage-to-Role Matrix

| Stage | Preparer | Reviewer |
|---|---|---|
| Reminder Letter Review | FMS | PTL |
| Reminder Sent to EA/IA | PTL | FMS |
| Documents Upload before completion | `—` | FMS |
| Documents Upload after completion | completion actor | FMS |
| Audited Financial Statements Review | `—` | FMS |
| Audit Letter Review | FMS | PTL |
| Audit Letter Sent to EA/IA | PTL | FMS |
| Follow-up Letter Review | FMS | PTL |
| Follow-up Letter Sent to EA/IA | PTL | FMS |
| Deferment Request Approval | FMS | PFFM Director |
| Response Letter Review | FMS | PTL |
| Response Letter Sent to EA/IA | PTL | FMS |

The three deferment mappings were explicitly confirmed on 13 August 2026.

## Architectural Implication

The fix belongs at the APFS monitoring row-projection boundary, not in Project Tasks/My Tasks and not in Temporal transition logic.

Use a feature-local stage matrix and resolve current role occupants from project data:

- primary FMS from `projectDetailService.teamMembers()[0]`;
- PTL from `projectTeamLead()`;
- PFFM Director from the task input already used by the deferment stage.

Documents Upload is the only dynamic Preparer value. Before completion it is `—`; after completion it is the actor persisted to `task.from.user`. The worker already derives this from `initiatedBy`/reply user. A document uploader may be used only as a legacy fallback because uploading a file and completing setup are distinct actions.

Do not use mutable `qaId` or submit/return status to swap fixed stage roles.

If the current FMS, PTL, PFFM Director, completion actor, or display name cannot be resolved, the cell is empty. The literal `—` is reserved for the deliberately not-applicable Preparer values defined by the matrix. An unresolved internal user ID must not be displayed.

## Evidence

- Azure DevOps work items: `1462429`, `1462352`, `1462347`, `1462302`, `1462219`.
- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.ts` owns the reported table projection.
- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.spec.ts` is the focused regression-test location.
- `m6-reference/workflow/definition/apfs.json` defines FMS/PTL routing for the affected stages.
- `sovops-m6-default/src/workflows/apfs.ts` derives Documents Upload `fromUser` from `initiatedBy` or reply user.
- `sovops-m6-default/src/services/workflow-service.ts` persists Documents Upload `fromUser` to `task.from.user`.
- Workspace `SPEC.md` is the implementation-gating specification for this matrix.

## Implementation Result

Implemented on branch `fix/apfs-monitoring-actor-display` as three rollback-friendly slices:

- `cf141e10` adds the standard Review/Sent/AFS stage matrix;
- `d0a05c67` adds the deferment and response-letter matrix without a `qaId` fallback;
- `bd1f2dde` adds the status-sensitive Documents Upload completion actor and legacy uploader fallback.

The component now resolves mapped roles through a feature-local `APFS_MONITORING_ACTOR_MATRIX`.
Mapped identities use a strict display-name resolver that returns an empty string instead of leaking
an unresolved internal identifier. Documents Upload returns `—` before completion, then prefers
`task.from.user`; only a completed historical task without that actor consults the APFS document's
`uploadedBy` value.

Focused coverage reached 100 passing component tests. The final Angular regression run passed 1396
tests with 13 existing skips, and the production build completed with existing bundle/CommonJS
warnings. Browser smoke remains pending because the local Angular server was not running.

## Withdrawn Planning Note: Work Item 1458939

Azure work item `1458939` reports that the APFS Documents Upload task appears assigned to the FM
Team Member and that the upload reminder should happen only three months before Submission Due Date
when documents are not uploaded.

The implementation plan in `tasks/plan.md` separates two behaviors:

- workflow task creation and task-list assignee display, owned by
  `m6-reference/workflow/definition/apfs.json` and
  `sovops-m6-default/src/services/workflow-service.ts`;
- reminder notification timing, owned by
  `m6-functions/src/services/apfs/apfsNotificationService.js` and
  `m6-functions/src/services/apfs/notification.config.json`.

The covenants-alignment comments are out of scope for this ticket. The implementation plan treats
APFS as the target behavior: the initial Documents Upload task should route to PTL.

This interpretation was withdrawn on 17 August 2026. The delayed APFS Documents Upload creation,
locked/hidden upload task, APFS scanner-resume behavior, and related notification timing changes
were reverted. Rollback PRs were opened for `m6-reference`, `m6-functions`, and
`sovops-m6-default` into `dev`, plus `m6-reference` and `m6-functions` into `prd` because those
branches had already received part of the mistaken implementation.

Do not use the withdrawn delayed-upload design as current behavior. Re-read Azure work item
`1458939` and confirm the intended APFS Documents Upload lifecycle before implementing another fix.

## Revised Implementation Note: Work Item 1458939

The corrected scope is frontend-only for the Project Task list. The workflow should still create
and maintain APFS/AEFS Documents Upload tasks normally. `m6/src/app/features/task/project-task/project-task.component.ts`
filters only APFS/AEFS `documents-upload` rows from the Project Task table when the related
monitoring record has not completed upload and the current date is still before the three-month
window leading up to `dueDate`.

This is deliberately a display rule, not a Temporal lifecycle rule. Missing monitoring records or
missing due dates fail open so a task is not hidden because of incomplete enrichment data.

## Current Ownership Projection: Work Item 1459922

Work item `1459922` exposed a different concern from the fixed Preparer/Reviewer display matrix:
the identity used to decide whether an active task belongs in **My Tasks**. APFS stages reuse one
persisted workflow task across preparation, submission, return, and approval. In that model,
`task.to` is resolved when the stage task is created and can remain the reviewer/recipient while
the currently responsible actor alternates between FMS and reviewer. `task.from.user` is also not a
stable ownership field; it carries actor/submission context and is deliberately preserved for
notification templates.

The current Angular task list compensates with a workflow/stage/status rule table. That is a useful
compatibility projection, but it should not be the durable ownership contract because a new stage,
status, or transition can silently disappear from My Tasks until the browser mapping is updated.

The preferred durable design is a persisted, queryable current-owner projection on the workflow
task, for example `currentAssigneeIds`, with these semantics:

- stage creation resolves the initial owner;
- every accepted workflow action atomically updates status, trail, and current owner;
- ownership targets are declared in the Cosmos workflow definition per transition (for example an
  explicit `assignTo`/`nextAssignee` expression), not hardcoded in Angular;
- `from.user` remains the actor/context field and the immutable trail remains the audit source;
- completed-task visibility for historical participants is a separate policy from active ownership.

Do not overload the existing action `assigneeId` without confirming its contract: today it denotes
who may perform an action, while the missing concept is who owns the task after the action. A
low-risk migration can dual-read `currentAssigneeIds` first and fall back to the existing APFS/AEFS
stage/status projection for legacy records, then backfill active tasks before removing the fallback.

Splitting every prepare/review handoff into a new immutable task record is semantically cleaner, but
it is a larger workflow-history and UI migration. The explicit current-owner projection is the
recommended incremental correction.

### Reusing the FMC/FC preparer-reviewer pattern

The existing FMC/FC `taskPreparerId` and `taskReviewerId` pattern can be reused as an incremental
APFS/AEFS improvement. It is better than treating `from.user` and `to[0]` as interchangeable role
slots because the two task participants become explicit and definition-driven. For example,
Reminder Letter Review can persist FMS as `taskPreparerId` and PTL as `taskReviewerId`; Deferment
Request Approval can persist FMS and PFFM Director respectively.

This reuse has important limits:

- Angular still selects preparer versus reviewer with a hardcoded status family, so it does not by
  itself establish a queryable current-owner contract.
- The worker automatically replaces `taskPreparerId` with the action actor unless
  `preserveTaskPreparerId` is enabled; APFS handoff stages would need the same preservation contract
  as FMC/FC.
- Action-level `taskReviewerId` overrides are needed wherever reassignment changes the reviewer.
- Existing active tasks will not acquire newly-defined participant fields automatically, so rollout
  still needs a legacy fallback or a targeted backfill.
- The APFS/AEFS display resolver currently excludes these workflow types from its generic
  preparer/reviewer path, so adding definition fields alone would improve My Tasks matching but not
  automatically replace every All Tasks display rule.

Therefore this is a good low-risk tactical step, especially for work item `1459922`, while an
explicit `currentAssigneeIds` projection remains the stronger long-term answer when My Tasks must be
queried directly without browser status interpretation.

### `setTo` on workflow actions

An action-level `setTo`/`assignTo` option can make `task.to` a reliable current-owner field, but it
should not be limited to actions that have `next`:

- for ordinary APFS/AEFS actions with `next`, the engine completes the source task and already
  creates a different task from `nextStage.to`; changing the completed source task to the next-stage
  recipient would corrupt its historical assignee;
- for reused-task workflows, the engine already replaces `task.to` from `nextStage.to`;
- the APFS handoffs that need assignment updates are mainly same-stage actions without `next`, such
  as `submit` and `return`.

If introduced, the option should mean “assign this same task after this transition” and run only
when the action does not create a replacement task. APFS Reminder Letter Review would initialize
`to` to FMS, set it to PTL on submit, and restore it to FMS on return; Deferment Request Approval
would similarly alternate between FMS and PFFM Director.

The worker's `recipient` field is documented as equivalent to `to` but is also used for task
identity, worker completion, and workflow-trail replay. Any mutable-`to` design must explicitly
decide whether `recipient` remains the immutable original recipient or changes atomically with
`to`; leaving them accidentally divergent is unsafe. This is one reason a separate
`currentAssigneeIds` projection has clearer migration semantics.

### Recommended combined ownership contract

`assignTo` and `currentAssigneeIds` are complementary rather than competing designs:

- `assignTo` is declarative transition configuration in the workflow definition;
- `currentAssigneeIds` is the resolved, persisted task state used by queries and clients.

The preferred contract is therefore: stage assignment initializes `currentAssigneeIds`, and an
action's optional `assignTo` expression replaces it atomically when that same task changes owner.
Ordinary `next` transitions still create the replacement task from `nextStage.to`; they do not
rewrite the source task's ownership history.

This combined design is safer than making `assignTo` mutate legacy `task.to`. It is additive,
preserves unknown consumers of `to` and Temporal `recipient`, supports dual-read migration for old
records, and leaves Angular with one queryable current-owner field. `taskPreparerId` and
`taskReviewerId` remain participant identities for display/history; they are not the active-owner
projection.

### Current assignment envelope and the From column

Fixing only the current assignee leaves the Project Tasks `From` column ambiguous. `task.from.user`
must not be repurposed as the routing sender: the worker deliberately preserves it as submission
context for M3 notification templates, while the latest action actor is already captured in the
trail.

The current-owner projection should therefore be modeled as one assignment envelope, for example:

```json
{
  "currentAssignment": {
    "fromId": "ptl-user-id",
    "assigneeIds": ["fms-user-id"],
    "action": "return",
    "assignedAt": 1789092000
  }
}
```

For user actions, `fromId` defaults to the actual `userId` that performed the transition, while
`assigneeIds` is resolved from the definition's `assignTo`. System/timer-created assignments use an
explicit system actor, with an optional definition override only for exceptional routing. The
engine persists both sides atomically with status and trail.

This yields stable semantics: initial assignment is System to Preparer; submit is Preparer to
Reviewer; return is Reviewer to Preparer. Active My Tasks queries
`currentAssignment.assigneeIds`; the Assignee and From columns read the two sides of the same
projection. Completion clears active ownership, while completed-row participant visibility and
historical presentation use `taskPreparerId`, `taskReviewerId`, the last assignment, or the trail as
separate policies.

### Work item 1464756 and a scalable task-list read model

Azure work item `1464756` reports that a completed APFS Documents Upload task is absent from the
uploader's My Tasks even after Show Inactive is enabled. It shares the overloaded-actor problem from
`1459922`, but adds a separate concern: historical visibility is not necessarily the same as active
ownership or the displayed Assignee.

The immediate frontend defect is a path mismatch. The APFS display projection resolves the
Documents Upload completion actor from `task.from.inputs.initiatedBy`, while the My Tasks assignee
resolver reads `task.from.initiatedBy`. Correcting that path would fix one record shape but would
leave the workflow/stage/status matrix and future actor types coupled to Angular.

Using `taskPreparerId` and `taskReviewerId` as stable participant snapshots remains useful, but
using them as generic From/Assignee display fields is not scalable. From is not always the preparer,
Assignee is not always the reviewer, and Documents Upload has a dynamic uploader/completion actor
rather than a normal prepare/review pair.

The recommended frontend-only semantic boundary is a persisted task-list read model, for example:

```json
{
  "taskList": {
    "fromId": "system",
    "assigneeIds": ["uploader-id"],
    "visibleToIds": ["fm-team-member-id", "uploader-id"]
  }
}
```

- `fromId` drives the From column;
- `assigneeIds` drives the Assignee column and active ownership display;
- `visibleToIds` drives My Tasks membership, especially for inactive/completed history;
- `taskPreparerId` and `taskReviewerId` keep stable domain-role meaning;
- `task.from`, `to`, `recipient`, and trail keep their existing workflow/notification/audit
  contracts.

Stage definitions provide the initial task-list projection and action definitions may override it.
The worker resolves concrete IDs and persists the three fields atomically with the transition.
Angular reads the projection directly and falls back to the existing APFS/AEFS matrix only for
legacy tasks. This covers both active handoffs from `1459922` and completed-uploader visibility from
`1464756` without teaching the browser every future status.

One product distinction must remain explicit: the user who uploads the APFS file and the user who
clicks Complete Upload can differ. The current worker records the Complete Upload actor from
`initiatedBy`/reply user, while the reference document has its own `uploadedBy`. Work item `1464756`
uses the word uploader; acceptance criteria should state which actor is authoritative before the
projection is implemented.


## Sidebar Alignment: Work Item 1475768

Azure work item `1475768` exposed a second projection boundary for the same APFS actor matrix: the APFS Task Monitoring table rendered Reminder Letter Review with the fixed FMS/PTL roles, but `project-workflow-sidebar` showed Preparer/Reviewer from generic task fields.

The APFS monitoring actor matrix now lives in `apfs/utils/apfs-monitoring-actors.util.ts`. Both `apfs-submission-review-monitoring.component.ts` and the shared `project-workflow-sidebar.component.ts` call it for APFS tasks, so the sidenav opened from [[M6 APFS Task Actor Mapping|APFS Task Monitoring]] uses the same stage role mapping as the table while other workflow sidebars keep their existing generic task-field fallback.

## Project Task Additional-Document Handoff: Work Item 1475723

When an FMS requests additional APFS documents during Audited Financial Statements Review, the worker keeps `displayStatus` as `In Progress` but sets the task's internal `status` to `Document Requested`. In this handoff, the Project Task row must show the PTL as Assignee and the FMS as From.

The APFS/AEFS task-list resolver previously selected its actor rule from `displayStatus` first, so it reused the normal AFS Review mapping and rendered From as `-`. The frontend now gives only the explicit `Document Requested` status precedence over `displayStatus`; APFS `Document Requested` maps `task.from.user` to Assignee and `task.to[0]` to From. Submitted, Returned, Completed, and all other task statuses keep the previous display-status lookup. This is a compatibility projection for the existing task payload and does not alter the Temporal transition or overload `task.from.user` with new semantics.

The implementation is committed as `7ddd6289` on `fix/1475723-apfs-task-from` and opened into `dev` as [m6 PR 102445](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102445). The PR is linked to work item `1475723`; the focused Project Task suite passed all 72 tests.

Focused validation passed for the APFS monitoring component spec, the new actor utility spec, and the Angular production build.

## Completed Documents Upload Ownership: Work Item 1464756

Work item `1464756` remained reproducible after PTL, Alternate PTL, Analyst, and Alternate Analyst
were authorized to upload APFS/AEFS documents. After upload processing completed, the inactive
Documents Upload task still appeared under the original FMS instead of the user who completed the
upload.

Two stale-actor paths caused the mismatch:

- the APFS and AEFS Temporal workflows preferred `reply.inputs.initiatedBy` over `reply.user` when
  persisting the completed upload actor to `task.from.user`;
- the Project Tasks completed-stage rule used the original initiator for the Assignee display and
  its My Tasks lookup then fell back to `task.to`, which still held the FMS.

The corrected contract uses the authenticated V2 task-reply actor (`reply.user`) as the upload
completion actor. The worker change is protected by the
`apfs-aefs-documents-upload-actual-actor-v1` Temporal patch marker so histories recorded before the
fix replay with their original command payload. The Angular APFS/AEFS completed-stage projection
uses `task.from.user` for both the Assignee label and inactive My Tasks membership.

This applies equally to APFS and AEFS and is role-neutral: whichever authorized user performs the
completion action owns the completed upload task. Focused Angular coverage passed 73 tests; the
worker passed 946 tests with 6 existing skips, and both production builds completed.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]

## 2026-09-14 FC/FMC Reference Review — Proposal Only

User requests a plan for persisted display fields for Project Tasks and project-workflow-sidebar, referencing work item 1459922. No application code changed. The work item is Closed; its latest comment says verified in REG and Reminder Letter currently removed until further notice.

Local FC/FMC definitions use taskPreparerId and taskReviewerId, not taskAssigneeId or taskAssingeeId. The worker interpolates stage fields at creation and action overrides on replies. Without preserveTaskPreparerId, replies overwrite preparer with the acting user.

APFS/AEFS Project Tasks still uses a stage/status matrix; My Tasks consumes the same assignee resolver. Sidebar gives the APFS fixed role matrix priority over persisted fields. Adding fields alone therefore cannot remove the frontend workaround. Sidebar stable Preparer/Reviewer and Project Tasks changing From/Assignee have distinct meanings.

Proposed direction pending naming/semantic agreement: reuse FC/FMC participant fields in APFS/AEFS definitions; preserve or explicitly update them per action; make the two requested UI consumers prefer persisted participants with explicit handling for upload completion, document requests, System/empty values, reassignment, and completed visibility. Keep legacy fallback until a separately reviewed backfill can cover existing tasks. Review existing non-display consumers before populating fields, because shared action gating already reads them. Avoid routing, authorization, notification, and audit contract changes. A dynamic taskAssigneeId would be a different contract from FC/FMC taskReviewerId and must not silently replace it.

See [[M6 Project Workflows]]. Current source inspection is authoritative where older implementation notes differ from the checked-out branch.

## Confirmed Participant Naming and Full-Stage Plan — 2026-09-14

User confirmed taskPreparerId + taskReviewerId following FC/FMC and requested a plan covering every APFS/AEFS stage. Plan and checklist are saved in workspace tasks/plan.md and tasks/todo.md; prior active migration plan/checklist archived. No application code changed.

Inventory includes 13 APFS stages (11 operational plus complete/return) and 7 AEFS stages (6 operational plus complete). Plan orders contract/consumer audit, APFS deferment reference slice, standard letters, AEFS follow-up lifecycle, upload completion actors, additional-document requests, timer/reassign/terminal coverage, legacy dry-run backfill and browser/release verification.

AEFS follow-up uses Pending Review and accepted In Progress despite displayStatus In Progress, so copying FC/FMC displayStatus-only ownership is incorrect. Participant IDs retain role semantics; dynamic task ownership still requires lifecycle/request-context projection. Explicit null preparer must be distinguished from missing legacy fields. Existing action gating consumers require parity checks before populating fields. Running workflow definition caching and sidebar snapshot versus current-team monitoring display are release checks. See [[M6 Project Workflows]].

## Local Implementation — 2026-09-14

User authorized application changes without commits. Local edits cover all 13 APFS and 7 AEFS definition stages with taskPreparerId/taskReviewerId and preserveTaskPreparerId. Explicit null distinguishes no-preparer stages from legacy missing metadata. Worker supports creation, action preservation, source-context hydration, timer/unlock updates, and FM participant reassignment. The legacy Functions creation/reply path supports the same monitoring display fields. Upload metadata captures authenticated action user independently of the existing from.user routing contract and preserves that actor through automated completion.

Angular uses a shared monitoring-task-participants lifecycle resolver for Project Tasks display/My Tasks and participant snapshots for sidebar. APFS/AEFS monitoring tables also prefer those snapshots to align with sidebar. Shared action/report gating excludes the new monitoring fields so the metadata remains display-only. Additional-doc handoffs use persisted PTL context; AEFS Pending Review and accepted follow-up review correctly belong to PTL even when displayStatus is In Progress. Upload preparer remains visually empty until completion. Legacy fallback remains for missing fields.

An offline dry-run planner at m6-functions/scripts/local/plan-monitoring-task-participants.js produces before/after IDs and ETags from local task exports and definitions. It skips ambiguous history; it does not connect to or write Cosmos. Guarded live backfill application/cache consistency is a separate future migration step. No live data changed and no commits made.

Validation: reference stage contract 22 checks passed; worker coverage suite 966 tests passed (6 skipped); Angular ChromeHeadless regression 254 passed; Functions full suite 2,548 passed (18 skipped). Functions global coverage gate remains below required thresholds (lines 72.57% versus 80%, statements 71.40%, branches 60.57%, functions 73.67%); no failing test assertions in final run. Angular/worker builds passed. Browser localhost redirects to ADB authentication, so authenticated UI/data verification remains with local review. Definition files must be loaded into local workflow/definition before new tasks expose the contract. Worker reloads the current definition for each task response; no workflow command/history changes were made.

Implementation/test instructions: workspace tasks/apfs-aefs-participants.local-review.md. See [[M6 Project Workflows]] and [[M6 Operations and Testing]].

## Scope Correction — Temporal-only APFS/AEFS

User clarified that APFS/AEFS now run only through sovops-m6-default. The Angular strategies select V2 when useTemporal is yes; the Functions V2 handler forwards taskReplyUpdate to Temporal. The shared legacy Functions workflow engine does not need participant changes for this scope. Removed all edits introduced by this task in m6-functions: legacy workflow integration, constants mock change, participant utilities/tests, and offline backfill planner/tests. Pre-existing local Functions changes for FA setup/getWorkflow were preserved.

Remaining local implementation is limited to the worker, m6-reference APFS/AEFS definitions, and Angular display consumers. No commits or live data mutation. Earlier Functions implementation/coverage and offline backfill notes describe a superseded approach; no Functions coverage gate applies to the corrected change. Local review instructions and plan/checklist updated. See [[M6 Project Workflows]].

## Legacy Frontend Hardcode Removed — 2026-09-14

User requested deletion of obsolete hardcode after switching to the new participant logic. Removed APFS_TASK_ASSIGNMENT_RULES/AEFS_TASK_ASSIGNMENT_RULES, the old Project Tasks assignee resolver, APFS_MONITORING_ACTOR_MATRIX utility and its retired tests, and sidebar/monitoring participant inference from current project roles, routing fields or document uploadedBy. FC/FMC handling remains.

Monitoring task display now uses the persisted participant pair exclusively. If either field is absent, participant/actor cells remain empty and Project Tasks does not infer My Tasks membership from to/from/project-team values. This supersedes prior instructions to retain legacy fallback. The worker can still hydrate resolvable metadata during updates; no backfill or Functions code is included. The new lifecycle resolver retains upload, additional-document, AEFS accepted/Pending Review and System handling because they describe current ownership rather than old role-mapping fallback.

Existing fixtures now explicitly carry participant IDs. Cleanup regression passed 208 Angular tests and TypeScript spec compilation; new shared logic lint passed. Application build result is recorded in workspace tasks/apfs-aefs-participants.local-review.md. Changes remain local without agent commits. See [[M6 Project Workflows]].

## Blank Project Tasks After Fallback Removal — Local Runtime Diagnosis

The user's active Chrome at localhost:4200/tasks/project-tasks showed four APFS rows with blank Assignee/From. Native DevTools read-only inspection found taskPreparerId on all four but taskReviewerId absent. Local Cosmos contained APFS/AEFS definitions without the new participant mappings. Existing taskPreparerId was the old engine's last action actor, not necessarily the semantic preparer. The UI had preserved the record fields; removing fallback before local metadata migration exposed the missing contract.

During diagnosis both definitions became aligned with the reference mappings, so the repair skipped definition writes. Four exact tasks of instance E-054224-001:apfs:90984eca-fa5b-425f-ba01-4ef8e5733d52 were patched locally with only taskPreparerId/taskReviewerId, using the existing worker resolver and upload completion trail evidence. Before/after backup is /tmp/m6-local-participants-SVAK2V/repair.json; application and read-back verification is in applied.json alongside it. Connection guard required localhost and LOCAL=true; source/ETag checks protected concurrent changes. No remote DB or source-code changes were made in this diagnosis.

Verified on the user's Chrome: Audit Letter Sent showed the expected FMS Assignee/PTL From. A new Reminder Letter Review subsequently showed FMS/System with the synced definition. No frontend hardcode was restored. This runtime verification supersedes the earlier separate-browser login limitation and the earlier statement of no local database repair. See [[M6 Project Workflows]].

## Proposal: Stage/Action Handlers Supply Participant Updates

User proposes calculating taskPreparerId/taskReviewerId in the existing APFS/AEFS backend stage/action handlers, passing them into persistence, and updating the root task record. Assessment: a good boundary for dynamic participant changes, provided these remain semantic Preparer/Reviewer rather than silently becoming From/current Assignee. Those two display pairs differ during returns and document-request handoffs; backend ownership alone does not remove that semantic distinction.

Current code: onTaskReply runs before applyTaskResponse; definition-driven.ts forwards processedReply user/action/comments/inputs, not arbitrary new top-level properties. WorkflowService already supports stage initialization and actionSpec taskPreparerId/taskReviewerId expression overrides. Prefer reusing those overrides, ensuring backend-derived handler output survives sanitization and is deliberately mapped to root task fields. Do not simply add IDs to ActorReply and assume they are forwarded, and do not rely on client-provided IDs. Apply the participant patch in the same task persistence as status/trail, not afterTaskReply with another write. Undefined preserves the existing value; null clears an intentionally absent participant. Keep completed source-task metadata distinct from next-stage participants and cover timer/spawn/reset paths too. Proposal only; no source changes in this turn. See [[M6 Project Workflows]].

## Confirmed and Implemented: Backend-Owned From/Assignee Contract

User explicitly confirmed taskPreparerId is the sender/From after each handoff and taskReviewerId is the current receiver/Assignee. This supersedes the earlier stable Preparer/Reviewer-role proposal. APFS/AEFS My Tasks must query taskReviewerId instead of routing to; FC/FMC keep their previous semantics.

Implemented locally: definition v3 declares sender/receiver values at all 20 stages and 67 actions. Existing workflow handlers pass current role inputs; the worker evaluates action overrides with authenticated actorId and one pre-action snapshot, then persists both fields with status/trail. Upload/re-upload completion uses the recorded authenticated actor instead of System. Explicit unlock resets assignment from the stage; preserve-unlock retains it. FM reassignment changes only current FMS receivers, preserving completed history and PTL-owned handoffs. No deterministic workflow-command payload changes or Functions changes.

Angular reads both stored fields directly, with no monitoring lifecycle ownership switching. My Tasks adds a taskReviewerId/currentUserId query predicate specifically for APFS/AEFS; other monitoring types retain existing behavior. ApiService accepts a deferred filter factory evaluated after impersonation/key readiness, preventing empty/previous-user query identities. User-name loading includes both backend IDs. Existing role-based action/report gating remains separate.

Validation: worker coverage suite 967 passed (6 skipped), Angular regression 286 passed, real-definition verification all 20 stages/67 actions passed, both builds passed. Definitions were compared to preserve original transitions/roles/conditions/notification routing. Local definition v3 synchronized; seven local project tasks checked, two pairs changed and five already matched. Backup/verification: /tmp/m6-owner-contract-YiyqIt/plan.json and applied.json. Verified M02 My Tasks history in the user's Chrome; initial view restored. No commits or remote deployment. Other environments need v3 definitions and existing-record conversion before this direct-query UI, since old role-pair data is not the new receiver-pair contract. Current instructions: workspace tasks/apfs-aefs-backend-handoffs.local-review.md. See [[M6 Project Workflows]].

## Scope Correction: Submission-Review Task Monitoring Stays Original

User clarified that Task Monitoring inside apfs-submission-review-monitoring and aefs-submission-review-monitoring must not change. Restored both component files to their pre-task contents, along with the original APFS component tests and apfs-monitoring-actors utility/tests. There is no remaining diff in either monitoring directory or those utility files. These tables retain their original participant/role mapping.

The backend From/current receiver contract, Project Tasks/My Tasks taskReviewerId query and project-workflow-sidebar remain as implemented. Restoring the APFS actor matrix is limited to the original Task Monitoring consumer; it is not reintroduced into Project Tasks or the sidebar. This explicitly supersedes the earlier attempt to align these monitoring tables with the handoff pair. No commits or data mutations in this scope correction. See [[M6 Project Workflows]].

## Review of User-Updated Definitions

User revised definitions to role-primary sender/receiver overrides, omitted unchanged action fields, set Documents Upload receiver to "-", and restored version 2. Read-only review confirmed engine compatibility: omitted action fields preserve values; uploadCompletionActorId remains required and works. Ten real-definition smoke cases showed APFS AFS request-additional-documents reverses the agreed handoff (PTL -> FMS instead of FMS -> PTL); APFS deferment request has no handoff override; decline/verify actions preserve a PTL receiver when a requested-document task returns to In Progress. Those branches need explicit restoration to FMS.

Intentional changes to confirm: "-" prevents any My Tasks user match before upload completion (prefer null for deliberately unassigned); Deferment complete transfers completed history to FMS; role-primary From differs from actual actor when alternates act. Source versions need deliberate synchronization because prior local definitions were v3. No application/database changes in this review. Full report: workspace tasks/apfs-aefs-definition-review.md. Original Task Monitoring tables remain out of scope. See [[M6 Project Workflows]].

## Purpose of reassignMonitoringFmParticipant

The helper synchronizes backend From/Assignee fields when the assigned FMS changes outside ordinary submit/return stage actions. It is called before updating from.inputs.fmTeamMemberId by team-nomination activity (sender defaults to System) and WorkflowService update-fm-team-member (sender is userId). It only changes unfinished APFS/AEFS tasks whose taskReviewerId still equals the previous fmTeamMemberId; PTL/Director receivers, completed history, identical/new-empty IDs are left unchanged. It mutates the passed task object only; each caller persists it afterward. Without this synchronization, changing legacy to would leave My Tasks querying the old receiver. No source changes in this explanation.

## Reassignment Limitation: ID Equality Is Not Role Provenance

Clarification after the user's challenge: normal WorkflowService replies resolve the stored task.stage and requested action through definition.stages[task.stage].actions[action], which supplies the two field overrides. reassignMonitoringFmParticipant does not inspect stage/action at all; it assumes current taskReviewerId equal to prior from.inputs.fmTeamMemberId means the task is currently owned in the FMS role. This is not guaranteed when one person holds both FMS and PTL/Director roles or legacy inputs are stale. Earlier statements that it preserves PTL/Director receivers implicitly assumed distinct IDs. A stronger design derives the reassignment patch from stage/action or explicit role context, leaving the helper to apply an already determined patch instead of guessing role ownership from ID equality. No code change or new implementation decision was made in this explanation.

## Draft PRs Created Into dev

User requested PRs for all changes, superseding the prior no-commit constraint. Created and pushed isolated branches fix/1459922-backend-task-assignment from each repository's latest origin/dev, preserving the original dirty workspace. Draft PRs, all linked to work item 1459922 and cross-linked:

- [m6 PR 102742](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102742), commit 65b486dd49f56c8789d8f81b1953b3557def0cf5, 13 files.
- [worker PR 102741](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/102741), commit d7341b58590c0935db2c43a5be2a7affd49aca32, 7 files.
- [definitions PR 102740](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/102740), commit 05b6f482f3890e0788267c5e3f133b52a86ef2e9, 2 files.

Actual PR-checkout validation: Angular 288 tests passed; worker 976 passed with 6 skips and coverage gate passed; both builds passed. Definition JSON and 20-stage field presence checks passed. Normal hooks ran; resulting extra changes were formatting-only. Remote metadata confirmed dev targets, draft flags, commit/file scope and work-item links. No merge or auto-complete. Draft descriptions identify the unresolved definition handoff and owner/history decisions from the review. Localhost environment toggles were excluded under the local-settings rule; no m6-functions changes. Temporary worktrees were removed after verification, with original workspace hashes confirmed unchanged. Full manifest is in workspace tasks/apfs-aefs-pull-requests.md.


## Uploaded Additional Documents Review Action

APFS/AEFS additional-document upload has two related paths. The workflow-specific SignalR path records and broadcasts the additional-document request completion, while the definition-driven task reply path updates the root workflow task through `WorkflowService.applyTaskResponse`.

For the Audited Financial Statements Review additional-documents case, do not introduce a technical stage solely for display. Keep the root task at `audited-financial-statements-review` and put the hidden `complete-request-additional-docs-*-review` action on that same stage. When PTL completes the requested upload, the hidden action sets `taskPreparerId = "-"`, `taskReviewerId = from.inputs.fmTeamMemberId`, and status back to `In Progress`, so Project Tasks and the sidebar show From as blank/systemless and Assignee as FMS without cross-stage action semantics.

The regular APFS/AEFS Task Monitoring screens remain outside this contract and should keep their previous display behavior. Related: [[M6 Project Workflows]].


## Audit Genie Callback and Uploaded Additional Documents

The Audit Genie/docs-processing callback currently enters through `m6-functions/src/functions/pubsub/topic-fm-docs-processing.js`. It queries the latest active `documents-upload` task for the monitoring id and signals actions such as `complete-request-additional-docs-apfs-review`, `complete-request-additional-docs-aefs-review`, and `complete-request-additional-docs-ml-review` back to the workflow.

Because that callback still uses `documents-upload`, the APFS/AEFS definitions must keep the existing hidden complete-request-additional-docs review actions under `documents-upload`. The newer review-task display requirement is handled by adding the same action code under `audited-financial-statements-review` as well. The engine resolves actions by `task.stage`, so the duplicate action code is stage-scoped: documents-upload callbacks keep their old reprocessed status behavior, while review-stage completion sets `taskPreparerId = "-"`, `taskReviewerId = from.inputs.fmTeamMemberId`, and status back to `In Progress`.

Do not describe the docs-processing topic path as legacy unless it has actually been retired. Related: [[M6 Project Workflows]].

## Additional Documents Upload Completion

APFS/AEFS additional-document uploads should update task actor fields inside the doc-request completion activities, not in workflow code and not in the Audit Genie pub/sub callback. The workflow signal already schedules `completeApfsDocRequest()` / `completeAefsDocRequest()`; extending those existing activities avoids adding new workflow commands and therefore avoids missing a Temporal `patched(...)` gate for already-deployed workflows.

The activity should complete the core doc request, then query the active workflow task in `Document Requested` status for the doc request monitoring id. If found, it should call `WorkflowService.applyTaskResponse` with the hidden definition action so the definition-owned `taskPreparerId` and `taskReviewerId` rules update the task record. If no task is still `Document Requested`, the activity logs and skips the actor update; this covers decline flows where the review task has already been returned to `In Progress`.

APFS review additional-doc uploads use `complete-request-additional-docs-apfs-review` on `audited-financial-statements-review`, regardless of whether the uploaded reference document is APFS, ML, or others. APFS deferment uploads use `complete-request-additional-docs-deferment-review` on `deferment-request-approval`. AEFS uploads use `complete-request-additional-docs-aefs-review` on `audited-financial-statements-review`. Audit Genie callback remains scoped to document processing/job status behavior.
