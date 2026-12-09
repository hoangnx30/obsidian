# M6 Future APFS AEFS Workflow Cleanup Script

## Purpose

`scripts/clean-up-future-apfs-aefs-workflows.js` is a one-time cleanup utility for [[M6 Project Workflows|APFS and AEFS]] workflow data linked to monitoring records whose `fiscalYearEnded` is greater than `2026`. It does not delete the `core/apfs-monitoring` or `core/aefs-monitoring` records themselves.

## Selection contract

The script queries `core/apfs-monitoring` and `core/aefs-monitoring` with `fiscalYearEnded gt '2026'`, then validates the four-digit numeric year client-side. It selects only matching `apfs` and `aefs` workflow instances whose `context.inputs.apfsMonitoringId` or `context.inputs.aefsMonitoringId` points to one of those future monitoring records. Related tasks are linked by `workflowInstanceId` or legacy `instanceId`; notifications are linked by `meta.workflowInstanceId` or root `workflowInstanceId`.

## Safety and operation order

Dry-run is the default. `--execute` is required to make changes. Execution is deliberately sequential:

1. hard-delete notifications;
2. hard-delete tasks;
3. call `cancelTemporalWorkflow` with the instance `id` and optional `runId`;
4. hard-delete only instances whose Temporal endpoint call succeeded.

Every hard-delete response is checked record by record. An unconfirmed notification or task deletion aborts the cleanup before the next phase. A failed Temporal HTTP request leaves that workflow instance in Cosmos for investigation and retry. The existing endpoint force-terminates the Temporal execution, although an HTTP success only confirms that the endpoint accepted and completed its own call.

## Usage

From the M6 workspace root:

```bash
node scripts/clean-up-future-apfs-aefs-workflows.js
node scripts/clean-up-future-apfs-aefs-workflows.js --execute
```

Dry-run requires `API_BASE_URL`, `CORE_API_KEY`, `WORKFLOW_API_KEY`, and `ACCESS_TOKEN`. Execute additionally requires `HARD_DELETE_API_KEY` and `UTILS_API_KEY`. `API_BASE_URL` supports values with or without a trailing `/api`.

## Verification

The script has focused Node tests covering the cutoff, APFS/AEFS monitoring-to-instance mapping, destructive operation order, cancellation failure retention, and abort-on-unconfirmed-child-deletion behavior. No live cleanup was executed during implementation.

## Related

- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 APFS Monitoring Developer Actions]]
- [[M6 Legacy APFS AEFS Workflow Backfill Utility]]
