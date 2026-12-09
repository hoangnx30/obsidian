# M6 FA Setup Duplicate Instance Audit Script

## Purpose

`scripts/list-duplicate-fa-reporting-instances.js` is a dry-run-first audit and cleanup utility for [[Financial Accounting, Reporting and Auditing Setup]] workflow instances. It identifies project numbers that have more than one `fa-reporting-auditing-setup` instance while having no cancelled instance in the group, then marks the uniquely latest instance in each group as the deletion candidate.

## Selection contract

The script queries `workflow/instance` for both the current `context.definition.code` representation and the legacy root `definitionId` representation. Its `$includeDeleted=true` query mode is backed by the Functions `getWorkflow` endpoint so cancelled soft-deleted instances cannot be hidden from eligibility checks and soft-deleted child records can still be hard-deleted.

It groups records by project number only after validating that all populated project-number aliases agree and that every instance has one unambiguous durable project identity from `context.subject.id`, `subject.id`, or `subjectId`. Conflicting definition codes, project identities, missing IDs, malformed Unix-second `createdDate`, and unresolved `createdDate`/`_ts` ties abort the cleanup.

A project is listed only when its group contains more than one instance and none of those instances is cancelled. Cancellation detection checks `status`, `displayStatus`, and `stage`, case-insensitively, and accepts both `Canceled` and the M6-standard `Cancelled` spelling, including `status:*` values.

## Output and safety

For each matching project, the console output includes the project number, instance count, and a table of instance ID, status, display status, stage, completion flag, creation date, and Temporal run ID. The latest row carries `<<< DELETE >>>` and a separate `LATEST / DELETE CANDIDATE` line.

Dry-run is the default. `--execute` re-queries and fingerprints candidates before making changes. A clearly completed instance is deleted without Temporal termination; every incomplete or lifecycle-inconsistent instance requires an exact `runId` and a termination response whose `ok`, `workflowId`, and `runId` confirm the requested execution. A structured Temporal not-found result for that exact workflow/run is treated as `alreadyAbsent` and permits Cosmos cleanup to continue; all other unconfirmed termination results retain the instance and its children.

For eligible candidates, execution refreshes linked records after termination, recognizes task links through `workflowInstanceId`/`instanceId` and notification links through `meta.workflowInstanceId`, `meta.wfInstanceId`, or root `workflowInstanceId`, rejects conflicting links, then hard-deletes notification, task, and instance records in that order. Every hard-delete acknowledgement is checked and a final include-deleted read verifies absence of the instances and linked children.

## Usage

From the M6 workspace root:

```bash
node scripts/list-duplicate-fa-reporting-instances.js
node scripts/list-duplicate-fa-reporting-instances.js --dry-run
node scripts/list-duplicate-fa-reporting-instances.js --execute
```

The script loads `scripts/.env`. Dry-run requires `API_BASE_URL`, `WORKFLOW_API_KEY`, and `ACCESS_TOKEN`; execute additionally requires `HARD_DELETE_API_KEY` and `UTILS_API_KEY`. `API_BASE_URL` can be configured with or without a trailing `/api`.

Execute mode depends on the accompanying Functions contract update: `cancelTemporalWorkflow` now propagates the Temporal terminate result and returns an identity-bound `{ ok, workflowId, runId }` response. An older deployed endpoint that returns only a success string is rejected by the script and no incomplete-instance records are deleted.

Because Temporal and the workflow Cosmos containers do not share one atomic transaction, a residual race remains after the final pre-delete snapshot. Run execute mode in a maintenance window with workflow starts/updates paused; the post-delete scan detects remaining records but cannot provide cross-system atomicity.

## Verification

The scripts suite passes 20 Node tests. The enhanced FA cleanup coverage includes latest selection/tie rejection, highlighting, dry-run parsing, exact Temporal acknowledgement, missing run IDs, inconsistent lifecycle state, current and legacy child links, `meta.wfInstanceId`, malformed identity/timestamp rejection, plan drift, and post-delete verification. Focused Functions suites pass 29 Jest tests for filtered and unfiltered include-deleted reads and Temporal termination success/failure propagation.

## Related

- [[M6 Project Workflows]]
- [[M6 Migrated FA Setup Reset Concerns]]
- [[M6 FA Setup Actual Start Date]]
