# M6 APFS AEFS Workflow Cleanup by Monitoring ID

## Purpose

`scripts/delete-apfs-aefs-workflow-by-monitoring-id.js` is a dry-run-first maintenance utility that hard-deletes APFS or AEFS workflow artifacts linked to one exact monitoring ID. It deletes workflow instances, tasks, and notifications; it does not delete the source `core/apfs-monitoring` or `core/aefs-monitoring` record.

## Selection contract

The operator must provide exactly one type (`apfs` or `aefs`) and one monitoring ID. The ID is restricted to the repository's safe identifier characters: letters, digits, `.`, `_`, `:`, and `-`, with a maximum length of 256 characters.

The script queries both current `context.definition.code` and legacy root `definitionId`, then requires an exact untrimmed match on `context.inputs.apfsMonitoringId` or `context.inputs.aefsMonitoringId`. Every matching instance is selected, including soft-deleted records. Conflicting definition metadata or duplicate/missing instance IDs abort the operation.

Tasks are linked through `workflowInstanceId` or legacy `instanceId`. Notifications support root `workflowInstanceId`, `meta.workflowInstanceId`, and `meta.wfInstanceId`. Conflicting child links abort rather than guessing ownership.

## Dry-run and execute behavior

Dry-run prints every selected instance, task, and notification ID. Instances are labelled as direct delete, cancel-and-delete, or retain because an incomplete instance lacks an exact `runId`.

Execute mode rebuilds and compares the complete instance/task/notification plan before taking action. An incomplete or lifecycle-inconsistent instance requires an exact-run Temporal termination acknowledgement before deletion. If Temporal returns the structured `WorkflowNotFoundError`/gRPC `NOT_FOUND` result for that exact workflow ID and run ID, the endpoint reports `alreadyAbsent: true` and cleanup continues because there is no Temporal execution left to terminate. A missing run ID or any other failed/unconfirmed termination retains that instance and its children. After termination, child records are reloaded and must still match the displayed plan before deletion proceeds.

Eligible artifacts are hard-deleted in notification, task, instance order. Responses are checked record-by-record and a final include-deleted query verifies that no selected instance or linked child remains.

## Usage

```bash
node scripts/delete-apfs-aefs-workflow-by-monitoring-id.js --type apfs --monitoring-id <id>
node scripts/delete-apfs-aefs-workflow-by-monitoring-id.js --type aefs --monitoring-id <id> --dry-run
node scripts/delete-apfs-aefs-workflow-by-monitoring-id.js --type apfs --monitoring-id <id> --execute
```

Dry-run requires `API_BASE_URL`, `WORKFLOW_API_KEY`, and `ACCESS_TOKEN`. Execute additionally requires `HARD_DELETE_API_KEY` and `UTILS_API_KEY`. Execute depends on the Functions include-deleted workflow query and identity-bound Temporal termination response documented in [[M6 FA Setup Duplicate Instance Audit Script]].

## Operational limitation

Temporal and the workflow Cosmos containers do not share an atomic transaction. A partial external failure can occur after termination or between container deletions. Execute only in a maintenance window with workflow activity paused; inspect the final verification error and retained records before retrying.

## Verification

The scripts suite passes 29 Node tests. Nine focused tests cover CLI validation, exact current/legacy instance selection, unsafe ID rejection, conflicting metadata, complete plan construction and display, instance/child plan drift, and execute-mode cancellation/deletion/verification wiring. A fresh-context adversarial re-review found no remaining contract violations after fixes.

## Related

- [[M6 FA Setup Duplicate Instance Audit Script]]
- [[M6 APFS Monitoring Developer Actions]]
- [[M6 Cleanup Data E2E Temporal Controls]]
- [[M6 APFS AEFS Missing Workflow Audit Script]]
