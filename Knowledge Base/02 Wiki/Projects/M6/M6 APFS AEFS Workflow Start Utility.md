# M6 APFS AEFS Workflow Start Utility

## Purpose

The internal e2e-app exposes **Utils → Start APFS/AEFS Workflow** for starting normal APFS or AEFS Temporal workflows from pasted monitoring record IDs. This is separate from the historical [[M6 Legacy APFS AEFS Workflow Backfill Utility]].

## Contract

`POST /api/utils/apfs-aefs-workflows` requires:

- `type`: `apfs` or `aefs`
- `apfsMonitoringIds` for APFS, or `aefsMonitoringIds` for AEFS, as a non-empty array

The handler trims and deduplicates the selected type's monitoring IDs and delegates to the batch-by-ID workflow-start service. The legacy singular `apfsMonitoringId` and `aefsMonitoringId` fields remain supported. The service queries the type-specific monitoring container once with `ARRAY_CONTAINS`, resolves each record's project and actors, checks for an existing linked instance, and starts Temporal with the deterministic `${projectNumber}:${workflowCode}:${monitoringId}` ID. Manual starts no longer require an Administration/Active project; the annual starter retains that restriction. The monitoring record remains the source of its fiscal-year context. Requested IDs that are not found are returned as skipped with `monitoring-record-not-found`.

The e2e form uses a textarea and accepts commas, whitespace, or new lines. The request adapter deliberately sends `apfsMonitoringIds` rather than a generic monitoring field for APFS; AEFS uses the corresponding `aefsMonitoringIds`. Each started workflow still receives the singular workflow input `apfsMonitoringId` or `aefsMonitoringId`.

## Initial-stage behavior

The combined utility name does not mean APFS and AEFS share the same initial task. The normal monitoring-ID starter does not send an APFS `startStage` override. In the APFS worker, a missing `startStage` intentionally resolves to `reminder-letter-review`; the APFS definition likewise selects `documents-upload` only when `from.inputs.startStage == 'documents-upload'` and otherwise falls through to `reminder-letter-review`. The normal APFS sequence is therefore **Reminder Letter Review → Reminder Sent to EA/IA → Documents Upload**.

AEFS has no equivalent stage override and its definition always starts at `documents-upload`. APFS migration/backfill paths are different: they can explicitly send `startStage: documents-upload` to bypass the reminder-letter stages for historical monitoring data. See [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and [[M6 Project Workflows]].

The normal utility now exposes this APFS choice as a **Start at Documents Upload** checkbox. Checked sends `startStage: documents-upload`; cleared sends `startStage: reminder-letter-review` explicitly. The checkbox is hidden for AEFS because its start stage is fixed. The Functions handler and shared starter validate the APFS value before passing it to Temporal, while callers that omit `startStage` retain the worker's historical Reminder Letter Review default.

The selector implementation is commit `fa71810a` in [m6-functions PR 105570](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/105570), targeting `dev`.

## Verification

The initial implementation was merged through [m6-functions PR 101799](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101799), and the monitoring-ID-only follow-up through PR 101801. Multi-ID support is commit `824356e3` in active, mergeable [PR 101809](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101809), targeting `dev`. Focused handler, annual-service, timer and e2e adapter tests passed. The final full `m6-functions` suite passed 216 suites and 2,432 tests, with 18 skipped. The e2e-app typecheck and production build passed; local React Router commands retained the pre-existing Node 22.14 versus required-above-22.22 warning. Browser inspection confirmed the multi-ID textarea and type-specific plural label. No real workflow was started.

Related: [[M6 APFS AEFS Scheduled Jobs]], [[M6 Project Workflows]], [[M6 Operations and Testing]].

## Monitoring-ID-only contract

Monitoring IDs are sufficient when combined with the selected workflow type/container. The Functions service queries by ID list without `c.fiscalYearEnded = @year`, then reuses actor resolution, exact-instance dedupe, and Temporal start logic without checking project stage or status. The annual timer continues to call the annual starter with an explicit year and Administration/Active eligibility, so its year-filtered batch behavior is unchanged.

## Local checkout verification — 2026-10-16

On local `m6-functions` branch `fix/fm-alternate-complete-setup`, the normal Utils starter builds `{projectNumber}:{type}:{monitoringId}` in `processMonitoringRecord` (no timestamp). It skips a linked Cosmos instance with `existing-workflow-instance`. If no instance blocks it, `startMonitoringWorkflow` defaults to `REJECT_DUPLICATE`, returning `already-started` on a Temporal ID collision. Thus it reconstructs the stable ID but does not permit a new execution to reuse it. The separate single-record legacy starter passes `allowFailedWorkflowIdReuse: true`, selecting `ALLOW_DUPLICATE_FAILED_ONLY` and bypassing the initial instance guard. This is checkout-specific evidence; it does not establish deployed behavior. The timestamp design recorded in [[M6 APFS AEFS Workflow ID Pattern]] is absent from this checkout (`src/utils/workflowId.js` does not exist).

## Production record check — 2026-10-16

Monitoring `850685f5-814e-4cdb-a1cf-1ce3b74df424` belongs to APFS FY2026 for project `E-056073-001`. Production M6 displays Not Yet Submitted, due 15-Apr-2027, and no task rows. Temporal namespace `sovops-m6-prd.hbbat` shows workflow `E-056073-001:apfs:850685f5-814e-4cdb-a1cf-1ce3b74df424`, run `01a0e724-143d-70a8-9cf0-1a0adc662c52`, terminated 16-Oct-2026 13:20:18 GMT+7, reason `cancelTemporalWorkflow: force-terminated`. Its decoded start input specifies `documents-upload`. The existing Utils result is `skipped: already-started`; a prior terminated-reset result shows Unknown error. No recovery mutation was performed during this check. The local V2 non-wait start implementation accepts APFS inputs through `POST /workflowV2/start?code=apfs&subject=E-056073-001`, allocating a fresh timestamp ID; this is a separate recovery route from stable-ID reuse and has not been verified against the deployed endpoint.

## Failed-run restart option — local implementation 2026-10-16

The normal monitoring-ID utility now exposes an unchecked **Restart unsuccessful workflow using its existing ID** checkbox. The adapter and handler pass `allowFailedWorkflowIdReuse: true` to the shared monitoring starter; omission or false preserves duplicate-instance skipping. Both API and service reject non-boolean values. This works for FY2026 records without using the historical starter.

When enabled, the shared starter bypasses its Cosmos-instance dedupe and uses the existing linked instance ID (including timestamped IDs), or `{projectNumber}:{type}:{monitoringId}` when no instance exists. It reuses the existing Temporal client's `ALLOW_DUPLICATE_FAILED_ONLY` policy. Running and successfully completed executions remain blocked by Temporal; unsuccessful terminal executions can start a new run. Existing worker behavior rebinds `runId` and preserves the current stage/tasks. The selected start stage applies only when a new Cosmos instance is created. The same shared ID-selection improvement applies to the legacy single-record reuse path. See [[M6 APFS AEFS Workflow ID Pattern]] and [[M6 Legacy APFS AEFS Workflow Backfill Utility]].

Verification: regression tests first failed for missing forwarding and existing-instance skipping; 38 focused backend tests and five adapter tests then passed. Full Functions CI ran 2,734 passing tests (18 skipped; 235 suites passed, one skipped), but exited nonzero on global coverage thresholds (branches 59.07%, lines 72.17%, functions 73.16%). E2E typecheck/build passed. Browser inspection confirmed the checkbox is unchecked by default and visible for both types. Functions deployment is still required; no production workflow was started and no commit was created for this change.

## Delivery — 2026-10-16

Created active [m6-functions PR 107453](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/107453) from `fix/apfs-aefs-utils-restart` into `dev`, commit `522824cb`. Eight scoped files were extracted into a clean worktree from the latest `origin/dev`; unrelated original-checkout edits were preserved. On the isolated PR branch, 38 focused backend tests, five adapter tests, E2E typecheck/build, ESLint and formatting checks passed. Full coverage run: 233 suites and 2,728 tests passed, 18 tests skipped; exit code remains nonzero due to global coverage thresholds (statements 70.73%, branches 59.83%, lines 71.97%, functions 73.28%). No merge, deployment, or production restart was performed.

## Production PR — ticket 1526068 — 2026-10-16

Created active [m6-functions PR 107464](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/107464) into `prd`, linked to ticket `1526068` (E-056073-001 APFS due-date handling). Commit `aa941ce3d07a3b915dbf5acf104da757ede4e6fa` on `fix/apfs-aefs-utils-restart-prd` ports only the eight restart-fix files from dev PR 107453 onto `origin/prd` at `ad910f72`. Related tests, ESLint and formatting ran through the pre-commit hook; all passed. E2E adapter tests (five), typecheck and build passed. Full production-branch CI: 231 suites and 2,719 tests passed, 18 tests skipped; global coverage thresholds remain unmet (statements 70.62%, branches 59.73%, lines 71.87%, functions 73.14%). PR scope supports workflow recovery while handling the ticket; it does not itself update APFS due-date data. No merge, deployment or production workflow start was performed.

## Project-lifecycle restriction removal — 2026-11-05

`triggerApfsAefsWorkflowsByMonitoringIds` now passes `requireAdministrationActive: false` to the existing shared processor. This removes only the manual utility's project-stage/status gate for APFS and AEFS. Project lookup, FM review and team-leader requirements, AEFS-required filtering, exact-instance deduplication, selected start stage, and failed-ID reuse policy remain unchanged. The annual starter still uses the shared default `true`.

Eight regression cases cover both workflow types with Processing/Active, Administration/Closed, Closed/Closed, and absent stage/status values. All eight failed before the change and pass afterward. On the isolated current-dev branch, 43 focused tests and 3,023 full-suite tests passed (18 existing skips). A localhost HTTP smoke invoked the registered Utils handler and real workflow service with in-memory Cosmos/actor/Temporal boundaries: both types started for Processing/Closed, duplicate instances were skipped, missing actors failed, and annual eligibility remained enforced. An in-memory reversal restored the rejection. No external workflow was started.

Production-source ESLint, syntax and formatting checks passed. Test-file ESLint reports 12 pre-existing conditional-assertion errors outside the new cases. Delivery uses separate branches based on `origin/dev` and `origin/prd`; no `prod` branch exists. Original feature-checkout changes remain untouched.

Delivery: active non-draft [PR109989 to dev](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109989), commit `1e8c20a2`, and [PR109991 to prd](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109991), commit `16e4abfc`. Both contain only the workflow service and regression test. The prd branch also passed all 43 focused tests, the HTTP smoke, source lint, syntax and formatting checks. No merge or deployment.

Final verification: Azure DevOps confirms both PRs are active/non-draft, successfully mergeable, and contain exactly the two intended files with identical implementation/test content. Full prd run: 2,829 tests passed, 18 skipped, one failure in unchanged `src/utils/internal/resetWorkflowTask.test.js` (`keeps completed history if the replacement task does not initialize`, 5-second fake-timer timeout). The same baseline failure is already recorded in [[M6 E-049450-015 FA Setup Stale Assignment]]; it was not suppressed or altered. PR109991 explicitly discloses the failure. Temporary smoke harness removed.

## Workflow reuse semantics clarification — 2026-11-16

Official Temporal semantics: `ALLOW_DUPLICATE` permits a new execution with the same Workflow ID after a closed execution, including Failed and Completed. `ALLOW_DUPLICATE_FAILED_ONLY` limits reuse to previous terminal states Failed, Terminated, Canceled or Timed Out. Reuse policies do not authorize two simultaneously running executions; running-ID collisions use `WorkflowIdConflictPolicy`. A new start produces a new Run ID, not a resume of the failed run, and changing the code's policy does not automatically restart anything. See [reuse policy](https://typescript.temporal.io/api/enums/proto.temporal.api.enums.v1.WorkflowIdReusePolicy) and [workflow options](https://typescript.temporal.io/api/interfaces/client.WorkflowOptions).

The current local M6 monitoring starter does not use unrestricted ALLOW_DUPLICATE: `m6-functions/src/services/temporalService.js:164-201` selects FAILED_ONLY when `allowFailedWorkflowIdReuse` is true, otherwise REJECT_DUPLICATE. Before Temporal is called, `apfsAefsNewYearWorkflowService.js:257-269` also skips existing Cosmos instances unless this option is enabled. A failed workflow task/activity is not itself proof that the whole execution has terminal Failed status; a still-Running execution is not eligible for ID reuse. No specific execution or deployed policy was inspected for this conceptual clarification; no code changes or runtime starts.

## Reported already-started on failed-run restart — 2026-11-16

User reports `skipped: already-started` while restarting a failed workflow with the same ID. Repository search finds this reason emitted by `startMonitoringWorkflow` only when catching Temporal's `WorkflowExecutionAlreadyStartedError`, rather than the earlier Cosmos `existing-workflow-instance` guard. Current remote `prd` source contains the restart flag in both the `apfs-aefs-workflows` handler and Temporal starter: omitted/false selects REJECT_DUPLICATE, true selects FAILED_ONLY. This is branch-source evidence, not deployed-package confirmation. The UI checkbox is **Restart unsuccessful workflow using its existing ID** and sends `allowFailedWorkflowIdReuse: true`; the **Keep monitoring item** checkbox is a separate cleanup option.

Exact workflow ID, latest execution status and actual request flag were not supplied; no specific-runtime root cause or recovery was asserted. Inspect these read-only before changing policy or terminating anything; an older Failed run does not establish the latest execution's status.

Authenticated follow-up: [[M6 E-051337-001 APFS Failed Workflow Restart Diagnosis]] confirms the supplied PRD ID has exactly one terminal Failed execution and no other same-ID run in the equality-filtered list. Its October28 failure followed `getProjectTeamLeaderId` returning null during `generateApfsLetter`. The actual rejected start flag/effective target/deployed policy remains uncaptured; the historical failure is distinct from the already-started rejection.

## Normal starter migration scope, 2026-12-01

`POST /api/utils/apfs-aefs-workflows` is not restricted to migrated monitoring. The handler delegates selected IDs to `triggerApfsAefsWorkflowsByMonitoringIds`, which calls `loadMonitoringRecords` without a year and the shared processor without legacy eligibility. Neither path filters monitoring by `properties.migrated`. Both migrated and non-migrated records can start, subject to live-record lookup, project and actor resolution, AEFS-required settings, and duplicate-instance/Temporal ID guards. The manual starter also disables the Administration/Active project gate.

A throwaway smoke invoked the actual local service for APFS and AEFS with `properties.migrated` false and true. All four returned started through in-memory Cosmos, actor and Temporal boundaries. No deployed endpoint or real Temporal execution was used. The standalone script's non-migrated FY2025/FY2026 restriction is additional client-side selection, not a limitation of this existing API.

## Standalone non-migrated monitoring scan, 2026-12-01

The user replaced the proposed Utils endpoint and e2e-app screen with a manually run script. `scripts/start-missing-apfs-aefs-workflows.js` calls existing read APIs and the existing monitoring-ID starter. No new backend endpoint or UI was added. Existing utilities remain unchanged.

The scan covers both APFS and AEFS monitoring containers, restricted by `monitoring.fiscalYearEnded` to 2025 and 2026. Both string and numeric year values are accepted; other years, missing years and full date strings are excluded. Submission statuses are unrestricted. A candidate must have an ID and project number, must not be soft-deleted, must have `properties.migrated !== true`, and must have no nondeleted workflow instance for its type, project and monitoring ID. Both legacy `definitionId` and current `context.definition.code` are recognized. Completed instances still block a new start. Migration is checked on the monitoring record, not the project's migration flag or number prefix. The same year restriction applies to execute's eligibility reread.

Run from the workspace root:

```bash
node scripts/start-missing-apfs-aefs-workflows.js --dry-run
node scripts/start-missing-apfs-aefs-workflows.js --execute
node scripts/start-missing-apfs-aefs-workflows.js --env-file scripts/.env.dev --dry-run
```

The default configuration is `scripts/.env`. Set `API_BASE_URL`, `CORE_API_KEY`, `WORKFLOW_API_KEY`, and `ACCESS_TOKEN`. Execute additionally needs `UTILS_API_KEY` and authorization for the existing internal Utils API. The target API URL and execution mode are printed before scanning.

Dry-run lists candidates without writes. It does not resolve actors or validate AEFS-required settings. Execute rereads each candidate and its linked workflows, then sends one type-specific monitoring ID per request to `/api/utils/apfs-aefs-workflows`. The shared service keeps its actor resolution, AEFS-required filtering, deterministic IDs and duplicate rejection. No failed-ID reuse or start-stage override is sent. Normal APFS starts at Reminder Letter Review; AEFS starts at Documents Upload. Historical follow-up suppression remains owned by the existing service.

Execute catches each record's reread, HTTP, service-result and unconfirmed-start failures, records a sanitized error, and continues with the remaining candidates. At the end it prints started, skipped and failed counts, followed by a failed-record table containing type, projectNumber, monitoringId and error. HTTP errors include status and response details through the existing maintenance-error redactor. The CLI exits with code 1 after the full batch if any record failed; dry-run and successful execute exit 0. Configuration and initial collection scan failures still stop immediately. There are no automatic retries. HTTP errors and unconfirmed responses can occur after backend acceptance, so inspect server state before rerunning those records. Earlier successful starts are not rolled back. A reported start confirms Temporal acceptance through the service, not completed worker initialization. The final eligibility read and start are not transactional. A concurrent migration or a differently named workflow start can still race with this script.

Verification passed 16 focused Node tests, including the existing listing script tests. Four continuation regressions first failed on service errors, HTTP 503, reread HTTP 500 and unconfirmed responses; all pass after per-record handling. An actual CLI subprocess against a fixture API processed four failures, one later successful start and one skip, printed every failed record with sanitized details, and exited 1 after the summary. Dry-run exited 0 without additional writes. Earlier year-boundary tests and CLI smoke exclude FY2024/FY2027 and accept only FY2025/FY2026. No live environment scan or Temporal start was performed. No commit, PR or deployment was requested.

Related: [[M6 Operations and Testing]], [[M6 Legacy APFS AEFS Workflow Backfill Utility]].
