# M6 E-048186-008 FA Setup Reset Diagnosis

## Scope — 2026-11-16

Read-only investigation of DEV project E-048186-008, FM Setup → Financial Accounting, Reporting and Auditing, with user=FRL. This is `fa-reporting-auditing-setup`, not the Financial Analysis workflow. No reset, termination, start, business-data write, code edit, permanent test or deployment was performed. An in-memory smoke exercised the existing response-parser functions.

## Observed deployed evidence

Azure Application Insights `ain-sovops-m6-dev-sea`, application ID `30f6ac0d-50f6-4aa0-9744-003d3be260df`:

- At 09:17:35–09:18:11 UTC, `testFaSetupReset` returned HTTP200 after about36s. Its log records old instance `E-048186-008:fa-reporting-auditing-setup:1788167850932`, replacement `E-048186-008:fa-reporting-auditing-setup:68b0118b-ccc3-4a02-8b6b-916f65802754`, one deleted task and zero deleted notifications. Correlation `12afc255b86bff3cafe1eb279fba6cf2`.
- That operation also logged `Unable to terminate workflow ...1788167850932 ... workflow execution already completed`. This concerns the old timestamp execution; it does not establish the replacement execution's state.
- Subsequent reset calls returned HTTP400 with `Workflow execution already started`, including09:19:03 (`cd5e6a7794c87bb01f44ee6a8bc12f4f`) and09:28:35 (`c3c90e62df8333ea3f75bb17bc502ebc`). Those generic messages do not themselves contain a project identity; attribution uses surrounding project traffic and the earlier/later project-specific logs, not a captured request body.
- At09:29:03, HTTP400 reported `workflowInstanceId must identify a fa-reporting-auditing-setup workflow`.
- At09:29:10, HTTP400 explicitly reported `Project E-048186-008 already has an active FA setup workflow`, correlation `09e8a8ca24a96be422e779be9bc6f11a`.

These prove a backend lifecycle/start conflict, not a reset-button-only or role-denial failure. They do not prove the exact current Cosmos/Temporal binding or the underlying reason lifecycle replacement became inconsistent.

## User correction and confirmed response-parser defect

The user reports that the current Get Instance API returns no active workflow. Treat this as current ground truth; the09:29 active-instance log is historical and must not be used to contradict it. HTTP200 from the09:17 Reset is not proof that the replacement was persisted.

`startWorkflowV2.js:374-521` accepts the Temporal start first, then waits up to35s for getInstance/Cosmos. If readiness is not established, it returns HTTP202 with `accepted: true`, `temporalTimeout: true` and the server-chosen `instanceId`. A Temporal acceptance is separate from Cosmos persistence.

`timerProcessFmSetupDeadlines.js:667-705` extracts that response's instanceId and `requireStartedWorkflowId` returns it without rejecting or preserving the readiness-timeout state. The Reset handler subsequently logs replacement success and returns an ordinary success response. Its deletion of the old instance occurs before starting the replacement.

Confirmed with an in-memory Node VM smoke using the actual source declarations of `waitTimeoutResponse`, `getStartedWorkflowId`, `getWorkflowStartFailure` and `requireStartedWorkflowId`: a generated HTTP202 readiness-timeout response was accepted as a started replacement and its instanceId returned. Assertions on status202, temporalTimeout and accepted ID passed. No production requests, copied function implementations, saved scripts or business writes were used.

The deployed09:17 operation's36s duration is consistent with the35s readiness-timeout path, but its internal202 response was not captured; this incident attribution remains an inference. No initialization failure/Temporal run details were found in the available Functions traces. Current Temporal execution status and the specific reason persistence is missing remain unverified.

Correct diagnosis boundary: current API has no active instance (user observation); earlier starts were rejected as already started (runtime logs); local Reset code can hide incomplete initialization (executed source evidence). An open Temporal execution without a matching visible Cosmos instance is a plausible mechanism, not a directly observed current binding.

## Local source mapping

- `m6/.../financial-accounting-setup.component.ts:546-582`: Reset confirmation calls `lifecycle.resetForRetest(projectNumber)`; errors are logged to console, successful calls reload lifecycle data.
- `m6/.../fm-setup-lifecycle.service.ts:298-299`: sends the selected instance ID, if present.
- `m6/src/app/core/services/api.service.ts:2259-2269`: POST `/api/fa-setup/reset/test` with projectNumber and optional workflowInstanceId.
- `m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js:472-495`: a request without instance ID uses fresh-start mode and rejects if Cosmos has an active FA instance.
- Same file:753-829: replacement mode reads the selected instance, builds current assignment input, checks/terminates the execution, deletes lifecycle records and starts a replacement. Errors become HTTP400.
- `m6-functions/src/utils/workflowIdentity.js:43-71`: FA starts use stable Temporal ID `E-048186-008:fa-reporting-auditing-setup`, unique business ID, ALLOW_DUPLICATE for closed executions and FAIL for an open-execution conflict.
- `workflowIdentity.js:118-173`: supported split routing verifies immutable execution-chain ownership before exact-run targeting. Do not terminate by an unverified reusable ID.

## Unresolved hypotheses

1. Selected/stale/missing Cosmos instance and an open replacement execution are inconsistent. Prediction: exact current records and Temporal start input/chain identify different or missing business lifecycles.
2. Deployed worker/Functions identity support differs. Prediction: replacement input has split metadata but worker-persisted instance lacks it, or deployed history/code evidence proves the unsupported branch.
3. Another concurrent FA writer started a replacement during Reset. Prediction: Temporal history/start metadata and timestamps show a separate starter winning the stable-ID slot.

None was confirmed; do not describe worker deployment mismatch or an orphan as established fact.

## Access boundary

- Fresh browser redirected to ADB federation; relay extension not connected; DevTools browser had only about:blank. No authenticated app DOM or network payload was available.
- Dev function API reads and `/api/keys` returned401. Azure CLI function listkeys and Key Vault secret reads were forbidden. Stored scripts token is expired and points to PRD; it was not used against DEV.
- Azure CLI token request for DEV app audience failed with AADSTS65001 consent requirement.
- Direct Cosmos AAD query reached the DEV endpoint but returned403 due to its IP firewall. No network/security settings were changed.
- Application Insights read access worked and supplied the runtime evidence above. Existing failed calls were inspected rather than re-running destructive Reset to reproduce.

## Safe next action

Obtain an authenticated DEV application/Temporal read session or equivalent authorized read-only records. Compare all active FA instances, selected instance, task links, stable Temporal ID, actual run, first-execution chain and recorded business instance ID. Reconcile the verified lifecycle before any cleanup/replacement. Repeated Reset/fresh-start requests alone do not repair a stale binding and may delete records before a rejected start.

Related: [[M6 FA Split Identity Plan from Dev]], [[M6 FA Setup Reset Assignment]], [[M6 Project Workflows]].
