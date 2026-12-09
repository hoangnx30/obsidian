# M6 Legacy APFS AEFS Workflow Backfill Utility

## Purpose

The internal-dev Utils harness can discover and start Temporal workflows for historical `core:apfs-monitoring` and `core:aefs-monitoring` records where `fiscalYearEnded < 2026`. Candidate discovery is limited to `submissionStatus = submission-status:not-yet-submitted`, while an explicit start by monitoring id accepts any submission status.

This is a workflow-start backfill only. It does not create missing monitoring rows or change their submission status. See [[M6 APFS AEFS Monitoring Due Dates]] for the separate monitoring-row creation lifecycle and annual current-year workflow starter.

## Internal utility contract

`POST /utils/legacy-apfs-aefs-workflows` supports two actions:

- `fetch` returns compact APFS and AEFS candidate rows whose status is `submission-status:not-yet-submitted`, including type, project number, monitoring id, fiscal year, due date, and agency id.
- `start` requires one monitoring record id and its workflow type (`apfs` or `aefs`). The backend queries the selected monitoring container by `c.id` and legacy fiscal year without filtering `submissionStatus`, then derives `projectNumber` from that record before resolving project and workflow actors.

Starts use the deterministic workflow id `${projectNumber}:${workflowCode}:${monitoringId}`. A linked workflow instance or duplicate Temporal execution is skipped, making retries safe.

The utility reuses the shared APFS/AEFS workflow-start service to resolve the core/reference project, FM reviewer, and project team leader. The caller does not need to provide project number because the monitoring record is the authoritative workflow context record. Unlike the annual new-year job, this explicit internal backfill is scoped by the historical record query and does not impose the annual `Administration / Active` gate.

## Start stages

APFS callers must explicitly select one of the worker-supported stages:

- `documents-upload`
- `reminder-letter-review`

AEFS has no stage selector and starts at its workflow initial stage, `documents-upload`. These contracts remain aligned with [[M6 Project Workflows]] and [[M6 APFS AEFS Resubmission Audit Letter Plan]].

## E2E app

The `internal/e2e-app` Utils page exposes `Legacy APFS/AEFS Workflows`. Testers can fetch the complete candidate table or switch to start mode, enter the APFS/AEFS monitoring record id, select the record type, and select the APFS start stage when applicable.

## Batch migration — approved and implemented 2026-09-03

The user approved the full plan, including APFS documents-upload. Batch processing is implemented under `POST /api/migration/start-legacy-apfs-aefs-workflows`. Code and tests are committed as `ce38ef1` on `feat/backfill-legacy-monitoring-workflows`; the runbook is in the migration README. The full plan/checklist remain in workspace `tasks/plan.md` and `tasks/todo.md`. No live migration has been executed.

The batch targets existing `core/apfs-monitoring` and `core/aefs-monitoring` records with `submissionStatus = submission-status:not-yet-submitted` and `fiscalYearEnded < 2026`. The importer currently preserves fiscal-year values as strings, so the existing legacy query uses `@beforeYear = "2026"`; live data types have not been inspected. No migrated-project, Administration/Active, due-date, or AEFS-required gate is added to this historical backfill.

Dry-run defaults to true and should perform candidate, duplicate-instance, project, and actor checks while returning planned payloads without starting Temporal or changing application records. Execute requires explicit boolean `dryRun: false` and keeps the status/year eligibility checks even for requested monitoring IDs. Optional type, project number and monitoring ID filters permit smaller batches.

Reuse the existing `apfsAefsNewYearWorkflowService` query and record processor. Do not invoke the single-ID start utility unchanged, because it intentionally does not filter submission status. Preserve that utility and the annual starter's existing contracts. Duplicate protection remains the existing linked-instance lookup plus deterministic workflow ID and Temporal `REJECT_DUPLICATE` policy.

The approved APFS operational start stage is `documents-upload`. The batch API requires `apfsStartStage` explicitly for apfs/all and also accepts the worker-supported reminder-letter-review stage; AEFS starts at documents-upload. JSON options are validated strictly, including rejecting unknown keys and empty ID/project filters so a malformed target cannot silently widen the run. A returned started result means Temporal accepted the execution, not that the workflow/task has completed initialization.

The implementation covers APFS/AEFS mixed batches, targeted reruns, eligibility rechecks after actor resolution, and a runbook. Results include counts per type; requested IDs missing from a selected container are skipped and excluded from candidateCount. With type=all, IDs are checked in each container. A started result is only Temporal acceptance. Worker/definition changes, monitoring creation/deletion, and production execution are outside this planning request. Related: [[M6 APFS AEFS Monitoring Due Dates]], [[M6 Project Workflows]], [[M6 Operations and Testing]].

## Verification — 2026-09-03

68 tests passed across the new batch service suite, existing annual/single-ID service suite, migration router suite and Temporal duplicate-policy suite. Scoped coverage for the workflow service and new handler is 96.72% lines, 79.62% branches and 100% functions; the handler has 100% coverage. ESLint, syntax checks, diff checks and pre-commit related tests passed.

Local/FIX live-data pilot, persisted instance/task validation and batch-time measurement have not been performed. Tests mock external services and do not verify real Cosmos or Temporal connectivity. See [[M6 Operations and Testing]].

## E2E app batch controls — 2026-09-03

The user extended the task to add the batch operation to the e2e-app. Migration → Start Legacy APFS/AEFS Monitoring Workflows now exposes Dry run (default), APFS/AEFS/both, APFS Documents Upload (default) or Reminder Letter Review, optional project number, and comma/space/newline-separated monitoring IDs. It uses the shared environment/token form and server-side migration function key. Execute requires the existing UI confirmation pattern; returning to the operation resets the mode to Dry run.

The result view shows candidate/planned/started/skipped/failed counts per type, individual record reasons and expandable proposed inputs/raw responses. AEFS does not send APFS stage. ID filters are trimmed/deduplicated; a separators-only nonblank filter is rejected rather than widened to all records.

Commit `b5b1ef7` was pushed to [PR 101022](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101022), targeting dev. Typecheck/build and four request-adapter logic tests passed. Browser validation against a local mock covered dry-run, AEFS execution payload/confirmation, partial failures, empty/error/loading states, keyboard navigation, and responsive widths 320–1440px without page overflow or console errors. Local Node 22.14 emits the installed React Router minimum-version warning despite successful commands. No live workflow was triggered. Related: [[M6 E2E App Shared Access Tokens]], [[M6 Operations and Testing]].

## Batch flow before preload optimization — 2026-09-03

The user reported a slow run and requested the flow. Source inspection and a throwaway mock-backed probe of the actual batch service and Temporal start service confirmed the following behavior; no production latency was measured and no implementation was changed.

The browser submits to the e2e-app server action, which awaits the migration HTTP API. Candidate queries for APFS/AEFS execute concurrently and fetch all results. The batch then processes APFS records followed by AEFS records, one record at a time. Each candidate checks its existing workflow instance, loads its project (core with reference fallback), and resolves the FM reviewer plus M3 project team leader concurrently within that record. Dry-run returns planned after these lookups. Execute additionally rechecks eligibility and calls startMonitoringWorkflow, which opens a new Temporal connection, starts the execution, and closes the connection for each record. It does not await workflow completion. Errors are collected per record. The HTTP response and UI results arrive only after the batch finishes; no progress stream or polling job is implemented.

With 2,000 valid candidates for one core project, no existing instances and successful actor lookups, the probe reported:

| Mode | Cosmos getRecords calls | PTL resolver calls | Temporal connections / starts / closes | Maximum simultaneous PTL resolutions |
| --- | --- | --- | --- | --- |
| Dry-run | 6,002 | 2,000 | 0 / 0 / 0 | 1 |
| Execute | 8,002 | 2,000 | 2,000 / 2,000 / 2,000 | 1 |

These are application-level query/lookup counts with mocked I/O, not wire-level request counts or live timing; Cosmos pagination, auth, retries and project fallback may add work. Repeated project/FM/PTL resolution is not cached by this batch. A cached Temporal client helper already exists in src/utils/temporal.js, but startMonitoringWorkflow currently uses getTemporalClient and closes the connection it owns.

Potential improvements, not yet implemented: preload/index workflow instances, cache project and actor resolution per project, reuse a batch-owned Temporal connection, introduce bounded concurrency after measuring service limits, and move long runs to an asynchronous job with progress. These align with [[M6 Migrated FM Workflow Batch Optimization]]. The e2e result component also renders every result and stringifies per-row/full JSON even inside closed details; lazy rendering is a separate post-response improvement.

## Proposed batch PTL preload — 2026-09-03

The user proposed loading M3 core/team once and mapping it for fast batch lookup. This is a sound direction for avoiding per-monitoring-record PTL calls; it has not yet been implemented. The existing getProjectTeamLeader function filters the team record's `project` field against the project's ID, not its project number. Prefer a `projectByNumber` map from core/reference project data plus `ptlByProjectId`; a direct project-number PTL map requires an explicit ID-to-number join. The existing populateFmTeamMember migration already demonstrates that join pattern.

Fetch the relevant primary PTL rows using `role = team-role:project-team-leader` and `alternate = false` rather than unrelated team roles. Preserve `isActiveTeamMember` behavior, including deleted exclusion, explicit status precedence and startDate/endDate fallback when status is absent. Include all these fields in any projection. Ensure all response pages are retrieved; a partial dataset must not silently become an authoritative complete map.

Keep the map scoped to one migration invocation so dry-run and execute each resolve current team data. Avoid repeating lookups for missing PTLs per monitoring record; retain the project-level missing result and report affected records as failed. FM reviewer still comes from M6 core/fm-team under its existing published/active/nominated/primary rules, so preloading M3 team does not replace that lookup. Connection reuse and the sequential record loop remain independent costs. Related: [[M6 Migrated FM Workflow Batch Optimization]], [[M6 APFS Task Actor Mapping]].

## Implemented project and actor preload — 2026-09-03

The user approved implementing the preload proposal. Commit `411ee40` on `perf/legacy-monitoring-batch-preload` is in [PR 101043](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101043) targeting dev; the earlier feature PR 101022 was already merged.

The legacy batch now normalizes distinct project numbers from valid candidates, bulk-loads core projects using getProjectsByNumbers, and queries reference only for missing numbers. Core data keeps precedence. Shared service helpers getFMReviewMap and getProjectTeamLeaderMap load published eligible FM reviewers and all primary PTLs respectively. The local M3 merged endpoint source confirms a getAll/array response; the PTL loader validates this shape and keeps fields required by isActiveTeamMember. PTLs are indexed by M3 project ID; FM reviewers and projects by project number. First-match actor selection and missing-user errors are preserved.

Maps are loaded in parallel and live only for one invocation. Missing project/FM/PTL values remain per-record errors; shared preload infrastructure or malformed-response failures stop the request before any workflow starts. No per-record fallback network requests are added. Existing workflow checks and monitoring eligibility rechecks remain in place; annual and single-ID callers retain their original resolver paths.

91 tests in 8 focused suites, coverage thresholds, ESLint, syntax/diff checks and pre-commit related tests passed. For 2,000 valid records sharing one core project, actual service tests with mocked I/O show one project query, one FM-team query and one M3 query per run. Total Cosmos query calls fall from 6,002 to 2,004 for dry-run and 8,002 to 4,004 for execute. These are call-count measurements, not live latency measurements. Per-record instance checks, execute rechecks, sequential iteration and per-start Temporal connections remain. No real migration was executed. See [[M6 Migrated FM Workflow Batch Optimization]].

## Timeout remains after preload — 2026-09-03

The user reported another timeout and asked for the current flow. The code at 411ee40 still keeps one HTTP request open from the e2e server action through the migration endpoint until the entire batch returns. Project/FM/PTL maps are preloaded, but workflow-instance existence checks still query Cosmos per record; execute also rechecks monitoring eligibility and opens/starts/closes a Temporal connection per record. The record loop is sequential. Dry-run avoids Temporal starts but still performs all per-record instance queries. No job ID, progress polling, or durable batch coordinator is implemented.

The repository host.json sets functionTimeout to 00:20:00. This is distinct from the deployed HTTP response window: [Microsoft Functions hosting documentation](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale) documents a maximum 230-second HTTP response time regardless of functionTimeout, due to the load-balancer timeout. A timeout near that boundary is consistent with the synchronous batch design, but the user's actual mode, environment, duration and error have not been supplied, so the failure layer has not been confirmed. The HTTP trigger docs also explain that a timed-out response can coexist with continued execution: https://learn.microsoft.com/en-gb/azure/azure-functions/functions-bindings-http-webhook-trigger . Timeout must not be interpreted as proof that no workflows were started.

Further improvements remain proposals: preload existing workflow instances with exact monitoring-ID matching; reuse Temporal connection and bound concurrency; separate long batch processing from the HTTP request with a durable background job and progress/result polling. The preload PR 101043 is now completed, but merge status alone does not prove deployment to the user's selected environment. No code changes or live migration were made during this explanation. Related: [[M6 Migrated FM Workflow Batch Optimization]], [[M6 Operations and Testing]].

## Confirmed host timeout and instance preload fix — 2026-09-03

The user supplied a dry-run failure for invocation 2c36c060-3dde-49c0-96fc-0f18314a0ebb: Functions cancelled execution after 00:20:00, duration 1,200,007ms. This confirms host-level cancellation, superseding the earlier unconfirmed HTTP-230-second hypothesis for this incident. Dry-run returns planned before startMonitoringWorkflow and does not open a Temporal connection. The old log does not identify whether Cosmos, M3 or another awaited preload consumed the runtime.

A deterministic fake-clock regression demonstrated that the remaining 2,000 sequential workflow-instance queries could accumulate 2,000 seconds when each query was assigned one second of mock latency. Commit 59665dc, [PR 101079](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101079), replaces these calls with the existing shared bulk instance lookup using a lightweight ID/runId/definitionId/context projection. Matching remains by workflow code, project number and exact monitoring ID. Existing workflows are identified before actor preload, allowing all-existing batches to skip without M3. The shared helper now loads startWorkflowV2 lazily for read-only callers.

Current flow: query candidates → preload instance lookup → determine projects still needing workflows → preload those project/FM/PTL maps → evaluate dry-run rows entirely in memory → return report. Execute still rechecks monitoring and starts Temporal with the stable ID. Phase start/completion logs prefixed [legacy-monitoring] cover candidate queries, instance preload and project/FM/PTL readiness, with progress every 100 records. Use the missing completion/last progress line for a specific invocation to locate a remaining stall.

106 tests across 9 suites passed, including fake-clock, matching, all-existing/no-M3, dry-run/no-start, preload failure and logging tests. Scoped coverage: 98.41% lines, 79.49% branches, 100% functions. ESLint, syntax and diff checks passed. For 2,000 valid records sharing one core project, mocked Cosmos query calls are now 5 for dry-run and 2,005 for execute (previously 2,004 and 4,004). These are not live timing results. No live migration ran. Related: [[M6 Migrated FM Workflow Batch Optimization]], [[M6 Operations and Testing]].

## Proposed completed-FA-setup scoped backfill — 2026-09-06

The proposed script discovers projects from completed `fa-reporting-auditing-setup` workflow instances, loads their APFS/AEFS monitoring, and starts eligible migrated monitoring with `fiscalYearEnded < 2026`. The historical eligibility is the newer [[M6 FA Monitoring Workflow Start Selection]] policy: not yet submitted, or submitted with reviewed status not yet reviewed/under review.

This should extend the existing batch service rather than duplicate Temporal start logic. Reuse deterministic `${projectNumber}:${workflowCode}:${monitoringId}` IDs, exact linked-instance checks, project/FM/PTL preloads, per-record revalidation, dry-run reporting and result summaries. Add a distinct discovery mode or operation so the existing all-legacy-monitoring contract remains stable.

Open design safeguards:

- Completed FA discovery must support `context.definition.code` and legacy `definitionId`, exclude deleted/cancelled instances, require a valid `context.subject.code`, and deduplicate project numbers. Decide whether any historical completion qualifies or only the latest FA lifecycle per project; an older completed instance followed by a reset/running instance can otherwise start monitoring prematurely.
- Define migration identity explicitly. The worker uses project-level migrated classification (`core/project.properties.migrated` or `E-0` number); relying only on monitoring `properties.migrated` can miss valid imported rows, while requiring only a completed FA setup includes non-migrated projects.
- Preserve the strict APFS/AEFS Required gate by bulk-loading `core/financial-accounting` and matching project, agency and type. Exact partner-id matching can miss EA/IA aliases and must use the agreed agency identity semantics.
- Query large project-number sets in bounded chunks rather than one oversized Cosmos array/filter. Preload existing APFS/AEFS workflow instances once and index by workflow code plus exact monitoring id.
- Default to dry-run and require explicit execute. Revalidate monitoring eligibility immediately before each start, use bounded concurrency/checkpoints, and make reruns safe after partial failure.
- APFS historical starts at Documents Upload and must pass `skipOverdueTaskSpawns: ['apfs-follow-up']`; the existing Functions legacy starter currently passes `startStage` but not this suppression. AEFS historical overdue-follow-up behavior needs an explicit decision because old due dates can make the daily job spawn follow-up work immediately.
- Normal workflow starts may create task notifications/emails for a large historical population. Dry-run output should include recipient/actor readiness and execute should have an explicit notification policy.
- Existing duplicate monitoring rows should be reported and evaluated by record id, not silently collapsed by project/agency/year. The operation starts workflows only; it does not create, delete or reconcile monitoring records.

### Scope clarification

This is a one-time production backfill for migrated projects whose FA Reporting/Auditing Setup completed before the setup-completion worker fix was deployed. Future setup completions are handled automatically by the worker change in [[M6 FA Monitoring Workflow Start Selection]]. The backfill must not be registered as a timer, recurring job or daily automation.

Because the operation checks exact existing APFS/AEFS workflow instances and uses deterministic workflow IDs, it may safely discover all completed FA setup projects without requiring a precise deployment timestamp: projects already handled after the fix are skipped. Completed-instance duplicates are reduced to distinct project numbers. A latest-lifecycle guard remains a conservative option for projects currently undergoing a reset, but the primary qualification is at least one successful, non-cancelled completed FA setup before backfill execution.

Recommended execution contract: mandatory dry-run first, persist/export the candidate and exclusion report, then explicit execute against the same scoped candidate IDs. The script exits after the batch and retains no schedule. It should be resumable/idempotent after partial failure and should not create, delete or update monitoring data.

### Confirmed historical start behavior

Both APFS and AEFS one-time backfill workflows start directly at `documents-upload`. Neither workflow should spawn a historical follow-up letter from its already-overdue monitoring due date. APFS receives `skipOverdueTaskSpawns: ['apfs-follow-up']`; AEFS receives `skipOverdueTaskSpawns: ['aefs-follow-up']`.

The workflow service already honors the generic `instance.context.inputs.skipOverdueTaskSpawns` list, but the current AEFS workflow input and `runDefinitionDrivenWorkflow` input mapping do not forward this field. Implementation therefore requires a small worker contract change to accept and persist AEFS `skipOverdueTaskSpawns`, plus the one-time Functions starter must pass the correct per-type spawn code. This is specific to the backfill path and does not change normal annual monitoring behavior.

## Completed-FA one-time backfill implementation - 2026-09-06

The one-time operation is implemented at `POST /api/utils/completed-fa-setup-monitoring-backfill` and is exposed in the internal E2E Migration screen as `Backfill Completed FA Setup Monitoring Workflows`. Dry-run is the default; execute requires selecting Execute and confirming. Optional comma/space/newline-separated project numbers support production pilots, while blank scope discovers every distinct project with a completed FA setup.

The service queries completed, non-deleted, non-cancelled `fa-reporting-auditing-setup` instances using both context definition code and legacy definitionId, deduplicates project numbers, loads APFS/AEFS monitoring plus current Financial Accounting Required flags, and selects migrated records before 2026 using the agreed submission/review predicate. Existing workflow instances, project/FM/PTL actors and deterministic IDs reuse the established legacy batch pipeline. Execute revalidates status before starting. No monitoring data is created, updated or deleted.

Both types start at Documents Upload. Payloads carry `skipOverdueTaskSpawns: ['apfs-follow-up']` or `['aefs-follow-up']`. The worker AEFS input now forwards this generic suppression list into workflow context; normal callers that omit it are unchanged.

The normal FA setup-completion path now mirrors the one-time backfill for historical AEFS: the activity annotates migrated AEFS plans before 2026, `startAefsChildWorkflow` forwards the suppression list, and AEFS persists it. This prevents the same old-due-date follow-up race regardless of whether a historical workflow is started automatically after a future setup completion or by the one-time Utils operation.

Functions/E2E commit `a3ee12e` is pushed on `feat/fa-monitoring-one-time-backfill`. Worker commit `de02c77` is pushed on the recreated `fix/fa-monitoring-workflow-start` branch; the earlier worker PR 101401 had already completed at commit `6f055ed`, so the AEFS follow-up suppression still needs a new PR. No production dry-run or execute was performed.

Functions/E2E commit `a3ee12e` is now in active, mergeable [m6-functions PR 101404](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101404) targeting `dev`. Its worker dependency is [sovops-m6-default PR 101403](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101403); deploy the worker before executing the backfill.

Verification: 58 focused Functions tests passed; the full Functions run passed 209 suites and had one worktree-layout-only missing sibling reference failure, whose 54-test suite passed after adding the expected local m6-reference link. E2E request tests, typecheck and production build passed, with the pre-existing Node 22.14 versus React Router 22.22 warning. Browser verification of the production build confirmed the operation, default dry-run, optional project scope, fixed start/no-follow-up copy and a clean console. The full worker suite passed 930 tests with 6 skipped and its build passed.

## Single-ID follow-up suppression option - 2026-09-08

The internal **Utils → Legacy APFS/AEFS Workflows** single-ID starter now exposes **Skip overdue follow-up letter task**, enabled by default in the e2e-app. The UI sends `skipFollowUpLetter` for start actions and includes the selected policy in the Execute confirmation. Fetch-only behavior is unchanged.

The Functions handler validates the option as a boolean and defaults it to `false` for older callers. `startLegacyMonitoringWorkflow` translates a selected option into the existing workflow contract: `skipOverdueTaskSpawns: ['apfs-follow-up']` for APFS or `['aefs-follow-up']` for AEFS. It does not alter the APFS start-stage choice or AEFS Documents Upload default.

Verification passed 18 focused Functions tests, five e2e adapter tests, e2e typecheck and production build, production-file/new-test ESLint, and the full Functions suite with 212 suites and 2,408 tests passed (one suite and 18 tests skipped). Browser verification confirmed the accessible checked option for APFS and AEFS with a clean console. No real workflow was started. The local Node 22.14 versus React Router 22.22 minimum-version warning remains pre-existing.

## Safe same-ID restart after Temporal termination - 2026-09-08

The single-ID **Utils → Legacy APFS/AEFS Workflows** starter keeps its deterministic `${projectNumber}:${workflowCode}:${monitoringId}` workflow ID. It does not append a timestamp. For this operation only, the Functions-side Cosmos instance precheck no longer blocks the start attempt and `startMonitoringWorkflow` uses Temporal `ALLOW_DUPLICATE_FAILED_ONLY` instead of the default `REJECT_DUPLICATE`.

This allows the same workflow ID to restart after the previous execution was terminated, cancelled, timed out, or failed. A running execution or a successfully completed execution remains protected from duplicate start. Batch and annual monitoring starters retain their existing stable-ID rejection behavior.

When Temporal creates the replacement run, the worker detects the existing Cosmos workflow instance and updates only its persisted/cache `runId` to the new execution. Current stage, tasks, inputs, and workflow instance ID are preserved so later task updates target the new Temporal run.

Regression tests cover the failed-only Temporal policy, bypassing the stale Cosmos precheck, and worker `runId` rebinding. Focused Functions tests (22), worker workflow-service tests (54), worker build, e2e adapter tests/typecheck/build, lint, and formatting checks passed. The final full suites passed 2,410 Functions tests with 18 skipped and 932 worker tests with 6 skipped. No live workflow was started.

The final implementation was rebased onto the latest `dev` branches and published as two active, mergeable PRs: [m6-functions PR 101652](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101652) at commit `93d13f80`, and [worker PR 101651](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101651) at commit `7fe9c2f`. The worker PR should deploy before or together with the Functions PR. Post-rebase validation passed 2,413 Functions tests with 18 skipped, 932 worker tests with 6 skipped, both builds, and e2e tests/typecheck/build.
