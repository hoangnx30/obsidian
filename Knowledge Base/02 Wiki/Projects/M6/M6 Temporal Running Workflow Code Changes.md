---
type: guide
status: active
created: 2026-10-06
updated: 2026-10-06
tags:
  - knowledge-base/projects
  - m6
  - temporal
  - versioning
  - replay
---

# M6 Temporal Running Workflow Code Changes

## Core Model

M6 currently deploys the Temporal worker on the shared `default` task queue without Worker Deployment Versioning. A running Workflow Execution does not hold a permanently loaded copy of its original TypeScript function. On its next Workflow Task, an available worker replays the execution history from the beginning using the worker code currently deployed, then emits commands for new progress.

Deploying code is therefore sufficient to make running executions evaluate the new workflow definition, but only if the new definition is replay-compatible with every existing history that may reach it.

## Choosing the Migration Technique

### Replay-safe changes

Changes that do not add, remove, reorder, or rename command-producing operations may often be deployed directly. Examples include comments, replay-safe logging, or some pure calculations that do not change which command is emitted. Activity implementation changes also apply to future activity attempts because activity code is not replayed; already completed activity results remain in history.

### Command-sequence changes

Adding, removing, reordering, or renaming Activities, timers, child workflows, external signals, search-attribute upserts, or workflow completion behavior requires versioning. The default M6 technique is a narrowly-scoped `patched()` branch:

```ts
if (patched('domain-change-v1')) {
  await newActivity()
} else {
  await oldActivity()
}
```

Histories that already crossed the change point without the marker retain the old command sequence. New histories, and running histories that first reach the new point under the updated code, record the marker and use the new path. If one patch controls multiple code locations, memoize its result once because TypeScript does not memoize a `false` result.

### Applying a new business rule to an existing execution

Patching preserves history; it does not retroactively rerun a completed step. For a rule that must change future behavior of selected running executions, add a deterministic Signal or Update that records the new state, then have future workflow logic consult that state. For very long-running workflows, a controlled Continue-As-New boundary can carry explicit state into a fresh history and new version.

If previously completed business data or side effects are wrong, repair them separately with an idempotent activity, migration, or backfill. Do not force replay to pretend a historical activity occurred differently.

## Safe Delivery Checklist

1. Classify whether the change affects workflow command order or only activity implementation.
2. Export representative running histories, including the oldest and furthest-progressed executions.
3. For command changes, add both `patched()` branches at the exact decision point.
4. Test marker-present and marker-absent behavior, then run `Worker.runReplayHistory` against real histories.
5. Deploy the worker to the same namespace and task queue.
6. Trigger or wait for a legitimate Workflow Task: Signal, Update, activity/child completion, timer, or failed-task retry.
7. Monitor `WorkflowTaskFailed`, nondeterminism errors, and the expected business transition.
8. Keep the patch until all histories needing the old path are gone; then move through `deprecatePatch()` before removing the marker.

Reset, terminate, and duplicate workflow starts are recovery tools, not ordinary code-deployment mechanisms. Reset can re-drive commands after its selected event, and termination can desynchronize Temporal history from Cosmos workflow instance/task records.

## Related

- [[M6 AEFS Documents Upload Temporal Replay Patch]]
- [[M6 Project Workflows]]
- [[M6 Operations and Testing]]
