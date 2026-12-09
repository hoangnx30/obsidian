# M6 FM Setup Deadline Timer Performance Diagnosis

Date: 2026-09-14. Initial diagnosis followed by user-authorized M3 batch optimization. The original diagnosis below records the pre-change behavior.

Related: [[M6 Project Workflows]], [[M6 Operations and Testing]], [[M6 FA Setup Edit Gating]].

## Confirmed source-level bottleneck

`m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js:56` runs overdue spawns (three workflow codes), task reminders (three codes), annual reminders, cancellation (three parallel calls), annual rollover, annual creation, and project-covenant escalation. Most phases are sequential; total duration accumulates.

`ucsrMonitoringWorkflowService.js:647` lists all Administration/Active projects with no milestone field in its projection. For each project it resolves Loan Closed through M3 before querying existing annual monitoring. Even existing-instance skips incur a milestone API request and a Cosmos query, sequentially.

`ucsrMonitoringWorkflowService.js:464` resolves next-year Loan Closed before checking calendar eligibility. `getAnnualInstanceProject` retains only id, number, and name; the milestone cache shortcut cannot apply. Rollover therefore fetches one milestone per candidate even if every candidate is not yet eligible.

`projectMilestones.js` falls back to one M3 request per project when no cached Loan Closed date exists. Git commit `e057ed06` (2026-08-24, fix(ucsr): use closing date for final monitoring year) introduced the lookup before both skip gates; this is a source-history finding, not proof of when deployed runtime regressed.

## Reproduction

Throwaway harness: `/tmp/m6-fm-deadline-perf.cjs`. Loads actual UCSR service and milestone helper through an isolated VM, mocks external I/O, fixes asOf to 2026-09-14, and asserts all candidates skip with no writes or workflow starts. Each mocked network query waits 10 ms. Counts and reasons are deterministic; elapsed timings are approximate.

Command: `node /tmp/m6-fm-deadline-perf.cjs --assert-efficient` exits 1 on avoidable milestone fetches.

For 100 projects:

- Existing annual creation: 1 project-list request + 100 milestone requests + 100 Cosmos queries; 2,220 ms.
- Not-yet-eligible rollover: 1 candidate query + 100 milestone requests; 1,111 ms.
- Maximum simultaneous mocked I/O: 1 in each phase.

Control: `M6_PERF_CONTROL=1 node /tmp/m6-fm-deadline-perf.cjs --assert-efficient` exits 0. It replaces only the milestone lookup with null in memory, leaving the repo unchanged; same skipped results, 1,119 ms creation and 12 ms rollover. This is a diagnostic control for no-op fixtures, NOT a proposed production fix: actual closing-date rules must be preserved for eligible creations.

## Additional costs identified in source

- `overdueTaskSpawnService.js:494`: sequential signal per active Temporal instance per spawn rule, before worker-side due eligibility. Timer defaults to signal, not synchronous Temporal update, and reuses a connection per service call. Do not attribute all duration to waiting for workflow completion.
- `faSetupExpiryService.js:137`: sequential task queries per active instance before expiry checks; top-level cancellation across codes is parallel.
- `projectCovenantsEscalationService.js:380`: sequential reference lookup per project, optional live milestone fallback, and extra unlock queries when applicable.
- Reminders deduplicate via queries per recipient; annual reminder service initially reads all nondeleted monitoring tasks.
- `m3core.js:60` callM3APIM has no explicit timeout in its Axios request; a slow call can hold a serial phase. No production stall or throttling was observed in this session.
- Final timer summary has no phase duration measurements. Cosmos getRecords uses fetchAll and returns records without request-charge or query diagnostics.

## Recommended next step

Measure elapsed time and candidate/request counts per handler phase in the affected environment, plus M3 dependency latency and Cosmos diagnostics. Prioritize moving calendar eligibility and existing-instance skips ahead of milestone lookup, batching annual instance reads and milestone reads for eligible projects, then bounded concurrency preserving reminder/expiry/rollover ordering.

No production invocation, cloud telemetry inspection, or real latency measurement was performed. Real candidate counts and bottleneck proportions remain unknown.

## Validation

`npm test -- --runInBand __test__/functions/timerProcessFmSetupDeadlines.test.js __test__/services/workflow/ucsrMonitoringWorkflowService.test.js`: 2 suites, 99 tests passed. Existing tests verify behavior, not network scaling.

The older [[M6 FA Setup Edit Gating]] note describes a due-date refresh loop that is absent from the inspected current handler; use current source for this diagnosis rather than treating that historical note as current implementation.

## Implemented M3 batch optimization

The user reported 12m50s (770 seconds) runtime without available logs and requested removal of the M3 N+1 pattern. This duration is user-reported, not independently measured.

- Shared `getProjectMilestonesByIds` in `src/utils/projectMilestones.js` uses the existing dataSource multi-project OR-filter pattern. Requests contain at most 100 unique project IDs and select project/template/date fields; results are grouped by project ID, never response position. `M3_BATCH_SIZE` was moved from dataSource into shared constants.
- `getLoanClosedPlannedCompletionDates` reuses cached values and loads missing dates through the batch helper. Missing and failed batches retain explicit null/empty values; consumers never fall back to single-project requests during that timer pass. Later batches still run after one batch fails.
- Annual creation first checks existing instances, setup completion and FM team assignment. It then batches milestones for pending starts and preserves result order. Loan Closed only changes editableUntil in the matching year; the April 30 due date remains unchanged.
- Annual rollover batches dates for candidates with a prior year before the current UTC year. Per-project calendar/existing-instance/actor checks happen before applying the closing date; direct single-project entrypoints continue to support live lookup.
- Project Covenants loads its reference/task anchors first, then batches only missing effectivity project IDs. Reference -> persisted task due date -> live M3 precedence and first matching milestone semantics remain unchanged.
- Timer phase ordering, workflow identities, escalation/expiry rules, and non-timer single-project lookup behavior are preserved. Cosmos per-project reads and Temporal operations are not optimized by this change.

Validation: six relevant suites, 136 tests passed. Targeted coverage for both services and the milestone helper: 93.33% lines / 73.56% branches. ESLint and git diff --check passed. Request-budget tests verify 205 project creation, rollover and covenant batches use three milestone requests; existing/not-yet-eligible annual projects use zero; batch failures do not trigger per-project retries. Tests verify per-project closing/effectivity dates and no cross-project mapping.

The original no-op harness now passes without its experimental control: 100 projects take about 1,120 ms creation and 11 ms rollover with simulated 10 ms I/O, versus the initial 2,220 ms and 1,111 ms. These measurements are local mocked timings; deployed runtime remains unmeasured.

## Pull request

[Azure DevOps PR #102617](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102617): `perf/fm-setup-m3-batching` → `dev`, active, commit `3e8acdc4`. Contains only the eight-file M3 batching change.
