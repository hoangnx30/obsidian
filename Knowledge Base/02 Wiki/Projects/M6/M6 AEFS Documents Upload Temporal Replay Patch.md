---
type: diagnosis
status: pr-active
created: 2026-10-01
updated: 2026-10-01
tags:
  - knowledge-base/projects
  - m6
  - aefs
  - temporal
  - nondeterminism
---

# M6 AEFS Documents Upload Temporal Replay Patch

## Summary

AEFS workflows started before commit `8fac8ca` could fail replay with Temporal error `TMPRL1100`: history expected `getFmTeamMemberIdByProjectNumber`, while the new workflow code scheduled `upsertAefsMonitoring`.

The commit added a new handler for the hidden Documents Upload action pair `stage=documents-upload` and `action=complete`. Previously that pair had no workflow-specific handler, so processing continued directly to the current-actor lookup. The new handler first persisted `actualSubmissionDate`, changing the deterministic activity command sequence for in-flight executions.

## Correction

The new action mapping is guarded by `patched('aefs-documents-upload-complete-handler-v1')` at the exact `documents-upload + complete` decision point:

- histories without the marker skip the new handler and retain the legacy next command, `getFmTeamMemberIdByProjectNumber`;
- new executions record the marker and run the new monitoring upsert and due-date calculation;
- `complete-aefs` retains its existing behavior and does not share the new marker;
- unrelated task replies do not emit this patch marker.

This is a code-level compatibility correction under [[M6 Project Workflows]] and complements the task-date behavior documented in [[M6 APFS AEFS Monitoring Due Dates]].

## Verification

A focused regression test drives the public `aefs` workflow callback with an absent-marker simulation. It failed before the guard because `upsertAefsMonitoring` was scheduled, then passed after the guard while confirming the legacy actor lookup still occurred.

- Focused AEFS workflow suite: 19 tests passed.
- TypeScript production build: passed.
- Actual production history replay was not run because the reported history artifact was not available locally.

## Lifecycle

Keep the patch until all AEFS workflow executions that could have started before this marker have completed. Only then follow Temporal's staged lifecycle: replace `patched()` with `deprecatePatch()`, wait for the compatibility population to drain, and finally remove the marker.

## Recovery of an Already-Stuck Execution

A `WorkflowTaskFailed` event does not by itself close a Workflow Execution. For nondeterminism, Temporal normally keeps the execution Open/Running and retries the Workflow Task with backoff. The failure event's old timestamp therefore does not prove that no retry is pending.

Use the execution-level status as the decision boundary:

1. If the execution is **Running/Open**, deploy the patched worker to the same namespace and `default` task queue. Do not reset, terminate, or start a duplicate workflow. Once the compatible worker processes a retry, the absent marker selects the legacy command sequence and the execution can continue on the same run and history.
2. Confirm recovery by finding a `WorkflowTaskCompleted` event after the failed task and by verifying that the expected business task/action advanced. The rejected nondeterministic Workflow Task did not commit its mismatched `upsertAefsMonitoring` command, so that activity was not scheduled by the failed attempt.
3. If it remains Running and continues to fail after deployment, verify the deployed worker revision, namespace, task queue, and latest failure. Export the exact history and run `Worker.runReplayHistory`; another incompatibility may exist elsewhere in the history.
4. If the execution-level status is actually **Failed/closed**, treat it as a separate case. The repository's internal `reset-workflow` utility deliberately accepts only Failed executions and supports dry-run target selection. Inspect the close failure and use dry-run before any reset because reset creates a new run and can re-drive commands after the selected event.

Terminate/restart is not the first recovery choice for a Running nondeterministic execution because it abandons the durable history and risks divergence from the Cosmos workflow instance/task records.

## Pull Request

- Branch: `fix/aefs-documents-upload-replay`
- Commit: `dfef6c35`
- Azure DevOps PR: `105647` into `dev`
- Merge status at creation: succeeded

The PR description records the root cause, validation commands, and post-deployment recovery behavior for Running/Open executions.

## Post-Deployment Behavior for Executions Already Stuck at the Mismatch

For an execution that already has the legacy `getFmTeamMemberIdByProjectNumber` event at the conflicting history position and remains Running/Open:

1. Temporal automatically retries the failed Workflow Task with backoff.
2. A worker running the patched deployment replays the same history.
3. Because that history contains no `aefs-documents-upload-complete-handler-v1` marker, `patched()` returns `false` at the already-crossed decision point.
4. The workflow skips the new monitoring-upsert handler, emits the legacy actor-lookup command sequence, and can complete the Workflow Task.
5. The execution continues on the same Run and history; it is not reset or restarted.

Commands generated by the nondeterministic Workflow Task were rejected atomically, so its mismatched `upsertAefsMonitoring` activity was not scheduled. Consequently the compatibility patch restores orchestration but does not retroactively persist `actualSubmissionDate` for that historical completion. If that field is required for affected records, use a separate idempotent repair/backfill.

M6 submits workflow actions through the synchronous `taskReplyUpdate` Update handler. After recovery, verify both Temporal history and Cosmos task state before retrying the user action. An accepted/completed Update should not be submitted again; if no Update acceptance/completion or corresponding Cosmos transition exists, the action may need a controlled retry.

During rollout, ensure every old worker pod with the unpatched workflow bundle has drained. Without Worker Versioning, old and new workers poll the same `default` task queue, so an old pod can continue picking retries and reproducing nondeterminism.

## 2026-10-12 general repair supersedes the five-run exception

See [[M6 AEFS Running Replay Population Audit]]. The local repair now branches on recorded patch markers and contains no Run ID allowlist. Snapshot coverage is 594/594 histories, with seventeen intermediate affected executions. Original legacy and newer-marker histories retain their respective command sequences. Nine decoded production intermediate histories fail replay under the original guard and pass the repaired guard.

## Full pre-deploy SDK replay evidence

[[M6 AEFS Running Replay Population Audit]] now records 24/24 decoded history replay PASS under the repaired guard: all seventeen intermediate histories, four modern-marker histories, and three original-legacy controls. The original guard fails the seventeen intermediate histories and passes all seven controls. The earlier nine-history coverage limit is superseded. No production mutation or deployment occurred.

## Replay explanation and version timeline

[[M6 Temporal Replay and AEFS Patch Timeline]] explains original, intermediate, handler-patched and repaired behavior, completed Activity replay versus execution, cache restoration triggers, and the E-059111-001 upload89/upsert93/verify138 failure timeline.
