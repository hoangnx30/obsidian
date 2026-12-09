# M6 E-051337-001 APFS Failed Workflow Restart Diagnosis

## Verified production evidence — 2026-11-16

User reported `skipped: already-started` while trying to restart the same Workflow ID. After the user signed into the test Chrome session, inspected Temporal Cloud read-only.

- Namespace: `sovops-m6-prd.hbbat`.
- Workflow ID: `E-051337-001:apfs:a35adf42-8d52-4185-ad79-1fa4186e1c3d`.
- Run ID: `01a0eb36-f8e8-73b3-82ca-efb3a6e2be33`.
- Workflow type `apfs`, task queue `default`, TypeScript SDK1.15.0.
- Started 2026-09-29 10:30:43.56 GMT+7; ended 2026-10-28 17:50:32.50 GMT+7.
- The history contains51 events and ends in **Workflow Execution Failed**, not merely a failed workflow task.
- An exact WorkflowId equality query with no status restriction returned exactly one execution, that same Failed run. No other run or Running execution was returned for this exact ID at inspection time.

[Production history](https://cloud.temporal.io/namespaces/sovops-m6-prd.hbbat/workflows/E-051337-001%3Aapfs%3Aa35adf42-8d52-4185-ad79-1fa4186e1c3d/01a0eb36-f8e8-73b3-82ca-efb3a6e2be33/history).

## Why the old run failed

Event35 received `generateApfsLetter` on October28. Event40 scheduled `getProjectTeamLeaderId`; event42 completed it with `null`. Event51 failed the workflow with:

```text
No project team leader found for projectId=1050396
MissingDataException
nonRetryable: true
retryState: RETRY_STATE_RETRY_POLICY_NOT_SET
resolveApfsActorIds /src/workflows/apfs.ts:215:29
```

The workflow had previously initialized on September29. The terminal failure occurred while resolving actors for the later letter-generation signal. This proves historical team-leader resolution failed then; it does not establish whether the project's current team-leader data is still missing.

## What this says about already-started

This exact ID's observed latest run is eligible for reuse under `ALLOW_DUPLICATE_FAILED_ONLY` or `ALLOW_DUPLICATE`; an active-run conflict was not observed. The old failure reason and the subsequent start rejection are separate events.

The current PRD branch source defaults `allowFailedWorkflowIdReuse` to false/REJECT_DUPLICATE, selects FAILED_ONLY for true, and converts Temporal's already-started error into the reported skipped reason. The actual rejected request body, its exact target ID/namespace and deployed backend policy have not been captured. Missing/false restart flag, older deployed handling or a different effective start target remain unproven possibilities; history alone cannot identify which caused the rejected start.

Use **Utils → Start APFS/AEFS Workflow → Restart unsuccessful workflow using its existing ID** for the existing opt-in. Do not switch indiscriminately to ALLOW_DUPLICATE, delete the failed history or terminate anything as a workaround. Correct any still-missing team-leader data before recovery; otherwise the actor-resolution path may fail again.

## Boundaries and related notes

No Start, Reset, Terminate, Signal or production data mutation was performed. Browser history, equality-filtered list and screenshots are the runtime evidence; no production restart was attempted.

- [[M6 APFS AEFS Workflow Start Utility]] — restart flag, FAILED_ONLY policy, default rejection and API mapping.
- [[M6 Monitoring Cleanup Preserve Item Option]] — Keep monitoring item is a different cleanup option, not the restart opt-in.
- [[M6 Project Workflows]] — APFS orchestration context.
