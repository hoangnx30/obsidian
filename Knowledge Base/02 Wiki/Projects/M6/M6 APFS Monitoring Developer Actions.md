# M6 APFS Monitoring Developer Actions

## Status

Design review only. No application code or live APFS data has been changed.

## Proposed UI

Add a developer-only Action column to the FM Setup APFS Monitoring table. Each monitoring row exposes:

- Reset APFS workflow: remove the workflow artifacts linked to that APFS monitoring record, then start a new APFS workflow at an explicitly selected supported start stage.
- Delete Record: remove the APFS monitoring record and its linked workflow artifacts without starting a replacement workflow.

The action must be scoped by `projectNumber + apfsMonitoringId`, not by project alone. The existing `cleanApfsMonitoringDataForProject` utility is intentionally project-wide and would delete every APFS monitoring/review record, APFS workflow task and instance, audit row, and job for the project, so it is not safe for a row-level menu.

## Main Concerns

### Authorization has two sources

The Angular `AuthService.isM6DevelopmentTeam()` currently reads `environment.m6Testers`, despite its name; it does not read `environment.m6Devs`. The backend `/api/utils/*` dispatcher separately enforces `INTERNAL_DEV_ALLOWED_USER_IDS` against the real bearer-token `oid` and ignores impersonation. A row action must use server-side authorization as the security boundary. UI visibility and backend authorization need an explicit mapping or a shared source to avoid a visible action returning 403, or an API remaining callable by users who cannot see the menu. Related: [[M6 Internal Dev Caller Authorization Helpers]].

### Reset must be server-orchestrated

The frontend should make one domain-level request. It must not independently cancel Temporal, delete notifications/tasks/instances, and start a replacement because any intermediate failure leaves partial state.

The backend should resolve the exact APFS instance from `context.definition.code = apfs`, `context.subject.code = projectNumber`, and `context.inputs.apfsMonitoringId = apfsMonitoringId`; force-terminate the exact `workflowId + runId`; verify/report the stop result; delete notifications by `meta.workflowInstanceId`, tasks by `workflowInstanceId` or legacy `instanceId`, and then the instance. Only after cleanup succeeds should reset start the replacement workflow.

The existing `cancelTemporalWorkflow` helper actually force-terminates the execution. That is appropriate for destructive developer repair because a graceful Temporal cancel only acknowledges the request and can leave an incompatible historical workflow running, but the endpoint should name and report this behavior clearly.

### Supported start stages are currently limited

Current APFS workflow input and definition support only `documents-upload` and `reminder-letter-review` as initial stages. The internal legacy-start service validates the same two values. Starting directly at later stages is not currently a generic capability: later tasks may depend on prior task inputs, generated documents, review data, due-date calculations, or side effects. Any broader stage picker requires a per-stage prerequisite and input contract, not merely accepting an arbitrary definition stage string. Related: [[M6 APFS AEFS Monitoring Due Dates]].

### Delete scope is ambiguous

Deleting the monitoring record raises a separate retention decision for artifacts keyed by `apfsMonitoringId`, including APFS review and management-letter review rows, ref-doc/document records, additional-document requests, Audit Genie and disbursement jobs/results, generated files, audit trails, and promoted FM action plans. Workflow cleanup alone does not define whether these domain artifacts should be retained, soft-deleted, or hard-deleted. The destructive action should use an explicit cleanup matrix and must not delete promoted downstream FM setup/action-plan data by accident.

### Race, idempotency, and recovery

Disable the row menu while the request is in flight and make the backend operation idempotent. Repeated reset/delete requests, SignalR refreshes, and concurrent task responses must not create duplicate workflow instances. Reset should use the deterministic workflow id `${projectNumber}:apfs:${apfsMonitoringId}` and the existing instance-deduplication guard. A cleanup report should include the old workflow id/run id, deleted artifact counts, replacement workflow id/run id, selected stage, and any partial failure.

### UX safeguards

Both operations need confirmation. Delete Record should be styled as destructive and name the fiscal year/agency being deleted. Reset should require the user to select one of the supported start stages and summarize what workflow history will be removed. Hide or disable Reset when no monitoring record exists, and define behavior when no current workflow instance exists: delete may continue, while reset may simply start a workflow after confirming no duplicate exists.

## Recommended Boundary

- Angular component: row menu, confirmation dialog, in-flight state, refresh.
- `ApfsMonitoringService`: call one backend action endpoint and update/reload server-backed state.
- `m6-functions`: authorize, resolve exact row/instance, terminate, clean linked artifacts, optionally restart, and return a structured result.
- Temporal worker: keep the existing APFS start-stage contract unless additional stages receive explicit initialization support.

Related pages: [[M6 Project Workflows]], [[M6 APFS Task Actor Mapping]], [[M6 APFS AEFS Monitoring Due Dates]], [[M6 Internal Dev Caller Authorization Helpers]].
