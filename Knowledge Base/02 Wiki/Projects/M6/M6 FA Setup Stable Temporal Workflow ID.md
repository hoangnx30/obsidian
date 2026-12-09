# M6 FA Setup Stable Temporal Workflow ID

## Rule

FA setup Temporal executions started by the API or after FM Team Nomination use `<projectNumber>:fa-reporting-auditing-setup`, without a timestamp or item reference. `WorkflowIdReusePolicy.ALLOW_DUPLICATE` allows another execution after the prior execution has closed. Temporal rejects concurrent running executions with the same ID; this policy does not terminate an active execution.

## Implementation

- Functions: `src/utils/temporalWorkflowStart.js` supplies the shared start options to `startTemporalWorkflow` and the separate `startWorkflowV2` wait path. Other workflow types retain their current IDs.
- Worker: `src/workflows/fm-team-nomination.ts` uses patch `fa-setup-stable-workflow-id-v1` to preserve timestamp child IDs when replaying older histories. Its existing active-instance lookup also guards legacy FA setup IDs.
- The worker's common start service still checks for uncompleted instances by definition and subject. Existing timestamp executions are not renamed by this code change.

## Lifecycle boundary

This changes Temporal execution identity, not Cosmos lifecycle replacement. The existing FA setup reset endpoint terminates an unfinished run when resetting, removes its instance/tasks/notifications, and starts the replacement. Starting with a retained completed Cosmos instance ID still follows the common engine's reconciliation behavior; the change does not automatically delete historical lifecycle data.

## Verification (2026-10-23)

- Functions: 30 targeted start-service/API tests passed; 2 previously skipped tests remain skipped.
- Functions: 95 related reset, migration, and annual monitoring tests passed.
- Worker: 16 nomination/FA setup unit tests passed, including both patch branches and legacy active-instance skipping.
- Worker TypeScript build passed. Functions changed production files passed ESLint; worker has existing Temporal warnings and a replay-testing reminder.
- Actual deployed history replay and live Temporal concurrent-start testing were not run; patch behavior is covered by unit tests.

## Related

- [[M6 FA Setup Reset Monitoring Options]]
- [[M6 FA Setup Reset Alternate Resolution]]
- [[M6 FA Setup Duplicate Instance Audit Script]]
- [[M6 Migrated FA Setup Reset Concerns]]

## Restart collision diagnosis (2026-10-27)

Confirmed from `definition-driven.ts`: absent an explicit instanceId, the Cosmos instance ID is the Temporal workflowId. `WorkflowService.startWorkflow` looks up that instance ID, updates its runId when different, and returns the existing instance and tasks for FA setup. Consequently ALLOW_DUPLICATE alone permits a new Temporal execution but does not create a new business instance when the prior Cosmos record remains. It can attach the new runId to a completed historical instance. This is a lifecycle correctness gap in the earlier stable-ID change, rather than necessarily a Cosmos duplicate-key exception. Existing tests established start options, not independent business-instance recreation.

Proposed direction, not yet implemented: retain the stable Temporal workflowId for concurrency control; assign each new business lifecycle a separate instanceId, stable across activity retries, and persist the Temporal workflowId explicitly (e.g. activeTemporalId). Audit task responses, signals, cancellation/reset, expiry processing, wait-path Cosmos lookups and frontend consumers before separating identities. Distinguish a new lifecycle from a retry or continuation so historical instance/task data stays intact.

## Instance ID separation impact scan (2026-10-29)

Static source scan only; no implementation or runtime test was performed for identity separation. Scope is FA reporting/auditing setup, not every workflow.

Required production touchpoints:
- Worker FA setup input and forwarding: `src/workflows/fa-reporting-auditing-setup.ts`. Nomination child starts also need a business lifecycle ID policy, not only API starts.
- Worker shared wrapper/service: pass and persist the execution identity independently of `instanceId` in `definition-driven.ts` and `workflow-service.ts`. Preserve the existing instanceId fallback for legacy workflows; maintain retry reconciliation and avoid changing historical runId by accidentally reusing a business instance ID.
- API start: `startWorkflowV2.js` polls Cosmos by `handle.workflowId` on its generic fallback paths; use the business instance ID and distinguish both IDs in start/timeout responses. FA setup is currently absent from GENERIC_INSTANCE_CODES, so review fallback eligibility explicitly rather than assuming those paths already execute for FA. Normal service start response and migration callers need consistent IDs.
- Task reply: `updateTaskResponseV2.js` already reads `activeTemporalId`, but `getHandle(workflowId)` is not pinned to the stored runId. Prevent stale tasks or historical instances from targeting a newer run of the same stable Temporal ID. Consider retry/reset semantics before selecting the run binding policy.
- Timers: `overdueTaskSpawnService.js` calls signal/update with instance.id; retain the business ID inside the payload but resolve Temporal destination separately.
- Expiry: `faSetupExpiryService.js` calls getHandle(instance.id, runId) and executeWorkflowUpdate(instance.id).
- Reset: `timerProcessFmSetupDeadlines.js` terminates via instance.id; its getStartedWorkflowId helper returns Cosmos id under replacementWorkflowId, so response naming/contracts need an explicit decision.

Tooling: generic migration reset, local restart/replay, task reset and `scripts/delete-fm-reporting-wf.js` also assume Temporal IDs equal instance IDs. Direct Temporal tools receiving a genuine Temporal ID need no semantic change.

Frontend baseline: `fm-setup-lifecycle.service.ts` loads instances by definition+project, tasks by workflowInstanceId, and actions by task ID. These relationships remain business-instance relationships; broad UI changes appear unnecessary. Reset response tests and async start consumers need verification.

Scope exclusions: `financialAccountingSetupEscalationService.js` targets the separate `financial-accounting-setup` definition; core.js FMAP/FSMA cancellation and APFS/AEFS-specific handles are not mandatory changes for an FA-only opt-in. Do not count every getHandle occurrence as affected.

Assessment: medium-sized backend/worker change, roughly 8–12 core production files depending on helper placement, plus affected operational tools and focused tests. Broad rollout via shared default behavior would materially increase impact. Suggested validation covers two consecutive lifecycles preserving history, active conflict, activity retry using the same instanceId, task completion/unlock, timer spawn, expiry/reset, old-instance action isolation, and legacy records without activeTemporalId.

## Implemented FA-only identity separation (2026-10-29)

This section supersedes the earlier proposal and static scan. New API FA starts accept a unique business instanceId or generate a UUID; Temporal uses project-number:fa-reporting-auditing-setup. New records persist activeTemporalId and runId. Retained business IDs and active legacy/new FA instances reject a new start. The worker reconciles activity retries in the same run and rejects rebinding another execution to an existing instance.

### Replay / nondeterminism

The new instanceId input behavior is gated by patched('fa-setup-instance-input-v1'). Old histories retain the previous activity command payloads even if their recorded input contained an instanceId field ignored by the old implementation. Nomination child changes use fa-setup-stable-workflow-id-v1 and fa-setup-child-instance-v1. A real local Temporal test generated histories from the pre-change FA and nomination implementations, then successfully replayed those histories with the new code using Worker.runReplayHistory. It also replayed the new FA history. These are generated legacy histories, not exported production histories; no claim is made that every production execution has been replayed.

### Task isolation and operations

FA task reply, timer, expiry, reset and migration cancellation route by the persisted Temporal ID and pin the saved runId. Legacy FA falls back to its instance ID. A missing separated run binding fails closed. Closed FA tasks return HTTP 409. The worker checks task ownership before mutation; stale signals are ignored without failing the current execution, and mismatched updates are rejected. Local replay distinguishes new business IDs from execution IDs; local restart explicitly skips FA rather than rebinding imported history. The workspace script scripts/delete-fm-reporting-wf.js was also updated locally to resolve activeTemporalId.

### Delivery and verification

- Backend dev PR: [108363](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/108363).
- Worker dev PR: [108362](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/108362).
- Backend: 243 suites, 2,930 tests passed; 18 existing skipped tests.
- Worker: 110 suites, 1,018 tests passed; 7 existing/opt-in skipped tests. Build passed.
- Opt-in real Temporal integration passed separately, including concurrency, retained lifecycles, caller IDs, unlock/complete, monitoring child, pinned old-run isolation, stale task/timer handling and legacy replay. External activities are mocked.
- Changed-file ESLint and commit hooks passed with warnings. A pre-existing fake-timer assertion deadlock in the related reset test was corrected.

Deploy matching Functions and worker builds together, pausing FA creation/reset/deadline processing during the rollout window. This mixed-version API-routing constraint is distinct from Temporal nondeterminism. No historical-record rename or destructive migration is required. Repository rollout/contract documentation lives at m6-functions/docs/fa-setup-instance-identity.md.

## PR consolidation (2026-10-29)

At the user's request, the tested identity/replay implementation was merged into the original fix/fa-setup-stable-workflow-id branches. Review backend PR 108363 and worker PR 108362 together; PRs 109100 and 109099 are superseded. Both consolidated trees were verified identical to the tested implementation branches, and merge commit hooks passed.

## Backward compatibility review — merge blockers (2026-10-29)

Reviewed worker PR 108362 at 215d8e673b0c56243be1c2caae128c3ce94df9da and backend implementation from c90862b9d789cf91491535cbe1eeab052b66fa66. Backend docs removal is pushed in 249cc8dc; docs/fa-setup-instance-identity.md is no longer part of the PR. Findings are not fixed in this review.

A temporary three-case real Temporal test passed its assertions (external persistence mocked), proving:
1. A genuinely open pre-change FA execution can replay and continue on the new worker.
2. Temporal Reset after the initial persistence activity completes creates a new run but leaves the saved instance.runId pointing at the old run. The new pinned task route fails against that closed run, while the reset run accepts the same task update. The repository resetWorkflow/resetTerminatedWorkflows helpers return the new runId but do not update Cosmos binding. If start persistence is rerun, the new strict run-binding guard also rejects a different run for an existing business ID. This needs lineage-aware reset handling, without allowing a fresh lifecycle to hijack historical tasks.
3. A pre-change nomination worker cannot replay a new nomination history: reproduced DeterminismViolationError / TMPRL1100, non-deprecated patch marker fa-setup-stable-workflow-id-v1 without a corresponding change command. This is a mixed-worker/rollback deployment risk, not a failure of the tested new-worker/old-history upgrade direction. The checked-in bootstrap polls queue default without worker deployment/version routing. Require confirmed old-worker drain/isolation or platform-supported version routing before enabling patched histories; pausing only API starts does not isolate existing mixed worker pollers.

Recommendation: request changes / do not merge without resolving the reset lifecycle issue and confirming a safe mixed-worker rollout. Repro source and output retained at /private/tmp/fa-compat-review.test.ts and /private/tmp/fa-compat-review.log; the temporary test was removed from the repo. No production histories or production data were accessed.
