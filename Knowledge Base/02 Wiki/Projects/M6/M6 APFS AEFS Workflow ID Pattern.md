---
type: technical-spec
status: active
created: 2026-10-01
updated: 2026-10-01
tags:
  - m6/workflows
  - m6/apfs
  - m6/aefs
  - temporal
---

# M6 APFS AEFS Workflow ID Pattern

New APFS and AEFS Temporal executions use this workflow ID shape:

`{projectNumber}:{apfs|aefs}:{monitoringId}:{timestamp}`

Examples:

- `65000-001:apfs:apfs-monitoring-1:1790812800000`
- `65000-001:aefs:aefs-monitoring-1:1790812800000`

## Start Paths

The same identity rule applies to:

- normal `startWorkflowV2` calls, including `wait=true`
- annual, legacy, migration, and completed-FA-setup monitoring starts in `m6-functions`
- APFS/AEFS child workflows started by `createApfsAefsMonitoring` in the Temporal worker

`m6-functions/src/utils/workflowId.js` is the shared Functions-side builder. It keeps existing non-APFS/AEFS behavior while always including the type-specific monitoring ID for APFS and AEFS.

## Temporal Replay Compatibility

The worker child-start path derives the timestamp from `workflowInfo().startTime`, which is deterministic for workflow replay. The change is guarded by `patched('apfs-aefs-monitoring-workflow-id-timestamp-v1')`:

- histories without the marker retain `{projectNumber}:{type}:{monitoringId}`
- new executions use `{projectNumber}:{type}:{monitoringId}:{startTimeEpochMs}`

This prevents an existing parent workflow history from replaying a different child-start command.

## Related

- [[M6 Project Workflows]]
- [[M6 AEFS Documents Upload Temporal Replay Patch]]
- [[M6 APFS AEFS Workflow Start Utility]]

## Evidence

- `m6-functions/src/utils/workflowId.js`
- `m6-functions/src/functions/workflow/startWorkflowV2.js`
- `m6-functions/src/services/workflow/apfsAefsNewYearWorkflowService.js`
- `sovops-m6-default/src/workflows/create-apfs-aefs-monitoring.ts`

## Delivery

- `m6-functions`: commit `60e89a4e`, Azure DevOps PR 105575 into `dev`
- `sovops-m6-default`: commit `2cd04f33`, Azure DevOps PR 105574 into `dev`
- Both PRs were active with merge status `succeeded` on 2026-10-05.

## DEV restart diagnosis - 2026-10-05

The Utils E2E page at `localhost:5173/utils` is only the local UI shell. When its Environment selector is `Dev`, the server action sends the request to the deployed DEV Functions endpoint. For project `E-049450-041` and APFS monitoring ID `19894d17-c8b2-4a94-809e-a27401e29071`, the selected normal **Start APFS/AEFS Workflow** tool returned:

`E-049450-041:apfs:19894d17-c8b2-4a94-809e-a27401e29071`

with `skipped: already-started`. Temporal Cloud independently showed the sole execution for that exact ID as `TERMINATED`.

This proves DEV was still running the pre-PR stable-ID implementation. The normal starter uses `REJECT_DUPLICATE`, so termination does not make that exact ID reusable through this path. PR 105575 was still active and therefore its timestamped ID builder was not yet deployed. After that Functions PR is merged and deployed, the same normal tool should generate `{projectNumber}:apfs:{monitoringId}:{timestamp}` and avoid the closed-ID collision. The worker PR 105574 coordinates child starts from FA setup but is not the component producing this direct Utils response.
