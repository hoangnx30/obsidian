## [2026-08-27] Query & Update | Local M3 Redis import and FA loan/grant option diagnosis

Captured local M3 Redis import behavior for FA setup Loan/Grant Number options, including `core:financing`, partition set key format, 6380 vs 6379 local Redis port split, and project/filter checks.

## [2026-08-27] Query & Update | APFS/AEFS monitoring display source alignment

Captured the rule that APFS/AEFS monitoring list and submission-review detail pages should choose workflow-derived versus direct monitoring-record display values based on workflow task presence rather than the project-level migrated flag.

## [2026-08-27] Query & Update | APFS monitoring actual submission metrics alignment

Recorded that APFS monitoring list rows must use the same effective actual submission date for display, months delayed, and timeliness calculations to avoid ref-doc display values diverging from stale monitoring-record metrics.

## [2026-08-28] Query & Update | APFS/AEFS migrated direct fields require no workflow

Clarified that APFS/AEFS migrated eOps direct-field behavior applies only when the project is migrated and the monitoring item has no workflow tasks; migrated records with workflow tasks continue using workflow/review/ref-doc-derived values.

## [2026-08-28] Query & Update | APFS migrated submission status source

Recorded Playwright-backed finding that APFS monitoring migrated rows can have `actualSubmissionDate` without `submissionStatus`; the FM setup list must derive Submission Status from actual submission evidence to match the APFS submission-review detail page.

## [2026-08-28] Query & Update | APFS empty monitoring field fallback

Recorded that APFS monitoring and submission-review display fields should render `—` for missing FM Review Completed, For Public Disclosure, Date Uploaded, and Reviewed Status values.

## [2026-08-28] Query & Update | AEFS monitoring submission field alignment

Recorded that AEFS Monitoring should mirror AEFS submission-review-monitoring for Submission Status, Actual Submission Date, and Complied source selection.

## [2026-08-28] Query & Update | APFS monitoring 2026 diagnosis

Updated `02 Wiki/Projects/M6/M6 APFS AEFS Monitoring Due Dates.md` with diagnosis notes for project `E-056140-001`: the APFS Monitoring tab loads all project monitoring rows, so a missing 2026 row indicates data creation/setup eligibility rather than frontend year filtering; the new-year timer only starts workflows for existing rows.

## [2026-08-28] Query & Update | APFS monitoring live production confirmation

Extended `02 Wiki/Projects/M6/M6 APFS AEFS Monitoring Due Dates.md` with live browser/API confirmation that project `E-056140-001` now has APFS monitoring rows for fiscal years `2026` through `2031` across two agencies and two in-progress APFS workflow instances linked to fiscal-year `2026` rows.

## [2026-08-28] Query & Update | APFS AEFS new-year workflow guard fix

Updated `02 Wiki/Projects/M6/M6 APFS AEFS Monitoring Due Dates.md` with the corrected interpretation after project reset: the setup completion path can create APFS rows, while the annual APFS/AEFS new-year job had an inverted existing-instance guard and still does not create missing monitoring rows.

## [2026-08-28] Query & Update | APFS AEFS current and future workflow starts

Updated `02 Wiki/Projects/M6/M6 APFS AEFS Monitoring Due Dates.md` with the Temporal creation rule that missing current-year APFS/AEFS monitoring rows should be created and all current/future monitoring rows should be returned for child workflow starts.

## [2026-08-28] Query & Update | FA/UCSR setup lapse missing due-date audit

Confirmed that migrated FA/UCSR setup workflows without `dueDate` keep `initialDueDate` empty and definition-driven 30-day/35-day lapse spawns skip as `not-due`; noted that only manual test/retest helpers derive fallback dates from milestones.
## [2026-08-28] Query & Update | FA setup migration closing-stage guard

Updated `[[Migrated-FA-Setup-Workflow]]` with the decision that migration backfill must not start `fa-reporting-auditing-setup` when a project is in `stage:closing`, and recorded the related Functions matrix plus Temporal `fm-workflow-migration` paths.
## [2026-08-28] Query & Update | APFS worker unit test isolation

Updated `02 Wiki/Projects/M6/M6 APFS Resubmission M3 Notification.md` to note that the `sovops-m6-default` APFS notification config unit test must not read sibling repo `m6-reference` in CI. The worker test now only covers worker-owned notification template behavior.

## [2026-08-28] Query & Update | APFS resubmission M3 notification fix

Updated `02 Wiki/Projects/M6/M6 APFS Resubmission M3 Notification.md` with the implemented fix: APFS workflow definition now declares M3 notification metadata for audited-financial-statements-review return/resubmission, the APFS M3 template now uses the resubmission-requested notification type, and worker config tests cover the regression.

## [2026-08-28] Query & Update | APFS resubmission M3 notification diagnosis

Added `02 Wiki/Projects/M6/M6 APFS Resubmission M3 Notification.md` and indexed it. The note records Azure work item `1479833`, the APFS requirement for PTL M3 notification on audited-financial-statements-review return/resubmission, and the configuration mismatch between APFS and AEFS notification definition/type handling.

## [2026-08-28] Query & Update | FA setup UCSR APFS standards flow

Updated 02 Wiki/Projects/M6/M6 FA Setup Country FM Standard Defaults.md with the rule from Azure work item 1458376: FA setup loads project UCSR country-system rows and uses agency-level Financial Reporting and External Audit country-system-used values to gate APFS accounting/auditing standard defaults.

## [2026-08-28] Query & Update | Corrected FA setup UCSR default interpretation

Corrected 02 Wiki/Projects/M6/M6 FA Setup Country FM Standard Defaults.md after reading Azure work item 1458376 comments: UCSR No for Financial Reporting or External Audit must not block APFS/AEFS standard defaults; FA setup still defaults blank standard fields from Country FM Assessment when APFS/AEFS Required is Yes.

## [2026-08-28] Query & Update | APFS additional document Audit Genie re-run access

Updated `02 Wiki/Projects/M6/M6 APFS Audit Genie Retry.md` with the diagnosis for Azure work item `1475932`: FM Team Member additional-document uploads did not re-run Audit Genie because the `Submit Documents` template role gate excluded `FM_TEAM`, even though the component disabled-state logic allowed it.
## [2026-08-29] Query & Update | Documented FA setup async project detail load race

- Added [[M6 FA Setup Async Project Detail Load]] to capture why Financial Accounting setup can render blank when `ngOnInit` runs before `ProjectDetailService.project().id` is populated.
- Updated the M6 index under FM Setup and Reassessment.

## [2026-08-29] Query & Update | Corrected FA setup blank-table diagnosis

- Replaced the async project-detail hypothesis with [[M6 FA Setup Migrated Agency Source Mismatch]] after Playwright runtime debugging showed `financial-accounting` had three records while the M3 `agency-partner` source returned no agencies.
- Updated the M6 index entry under FM Setup and Reassessment.

## [2026-08-29] Query & Update | APFS monitoring tab scroll contract

- Updated [[M6 Frontend Layout Contract]] with the Financial Accounting APFS/AEFS monitoring tab scroll rule: keep the nested monitoring `.content-body-container` scrollable and avoid clipping it with `overflow: hidden`.

## [2026-08-30] Query & Update | Documented outbound FM PPR URL fix
- Added [[M6 Outbound FM PPR URL]] covering work item 1475930 and the outbound `url` contract for FM PPR links.

## [2026-08-30] Query & Update | AEFS audit rejection letter ticket 1481127

Added [[M6 AEFS Audit Rejection Letter Ticket 1481127]] documenting the corrected AEFS audit rejection letter data contract across Angular payload construction, Temporal activity covenant fallback, and `ops-fm-doc` DOCX rendering.

## [2026-08-30] Query & Update | Narrowed AEFS rejection letter fix scope
- Refined ticket #1481127 implementation scope to AEFS audit rejection letter only. Acceptance letter generation was intentionally left unchanged unless a separate bug is raised. Related: [[M6 AEFS Audit Rejection Letter Ticket 1481127]]
## [2026-08-30] Query & Update | REG UCSR PFM mapping mismatch
Added [[M6 REG UCSR PFM Config Mapping Mismatch]] documenting the Playwright evidence that REG has `External Audit Standard` while Angular expects `External Audit Standards`, causing APFS/AEFS auditing standard defaults to stay blank.
## [2026-08-30] Query & Update | REG PFM subsection setting fixed
Updated [[M6 REG UCSR PFM Config Mapping Mismatch]] after applying the REG settings fix from `External Audit Standard` to `External Audit Standards` and verifying APFS Auditing Standard defaulting in FA setup.

## [2026-08-30] Query & Update | APFS AEFS new-year Administration Active gate
Updated [[M6 APFS AEFS Monitoring Due Dates]] with the new annual APFS/AEFS workflow-start guard: existing monitoring rows only start Temporal workflows when the project is `Administration / Active`; other project states skip with `project-not-administration-active`.

## [2026-08-30] Query & Update | FMAP FSMA setup notification null URL
Added [[M6 FMAP FSMA Setup Notification Links]] documenting Azure work item `1476193`, the missing `fmap-setup` notification URL mapping, and the frontend/worker fix surfaces for overdue setup notifications that previously opened `null.htm`.

## [2026-08-30] Query & Update | APFS deferment upload task visibility diagnosis
Updated [[M6 APFS Documents Upload My Task Visibility]] with Azure work item `1475917`: APFS `complete-deferment` depends on worker-enriched `fromUser` so `deferment-request-approval` can resolve `${from.user}`; local regression coverage passes and already-created malformed task records may need data repair/reset.

## [2026-08-30] Query & Update | FMAP FSMA auto not-complied task status
Added [[M6 FMAP FSMA Monitoring Auto Not Complied Task Status]] documenting Azure work item `1476612`: auto-tagged FMAP/FSMA PAP records must either skip creating `fmap-monitoring` tasks or complete existing linked workflow tasks so My Tasks/All Tasks do not show stale `Not Started` rows.

## [2026-08-30] Query & Update | FMAP FSMA auto completion uses V2
Updated [[M6 FMAP FSMA Monitoring Auto Not Complied Task Status]] with the corrected implementation direction: overdue auto-completion of existing `fmap-monitoring` tasks should call `updateTaskResponseV2` so Temporal applies the definition transition, instead of directly patching workflow rows or cancelling the execution.

## [2026-08-30] Query & Update | FM Reassessment control-risk migration batching
Updated [[M6 FM Reassessment Confirm Button State]] with the Cosmos batching guidance for `recreate-fm-reassessment-control-risk`: batched existing-record lookups and `deleteManyRecords` for large migrated data sets.

## [2026-08-30] Query & Update | FM Reassessment control-risk migration dry run
Updated [[M6 FM Reassessment Confirm Button State]] with the new `dryRun` behavior and internal e2e app control for `recreate-fm-reassessment-control-risk`.

## [2026-08-31] Query & Update | FA setup administration-active internal migration
Updated [[Migrated-FA-Setup-Workflow]] with the root `internal: true` workflow-instance decision for migrated `fa-reporting-auditing-setup` on Administration/Active projects, including notification/mail suppression and Project Task visibility behavior.

## [2026-08-31] Query & Update | Migrated FA setup monitoring tabs

Updated [[M6 APFS AEFS Monitoring Display Source]] with the rule that migrated projects always show both APFS Monitoring and AEFS Monitoring tabs from Financial Accounting setup, regardless of setup completion or required flags.

## [2026-08-31] Query & Update | FA setup migration activity timeout tuning

Updated [[M6 Migrated FM Workflow Batch Optimization]] with the Temporal tuning decision for `fa-reporting-auditing-setup` migration: 25-project chunks, 5-second sleeps between chunks, unlimited retryable activity attempts, and a dedicated 90-second `startToCloseTimeout` for the FA setup batch activity while keeping general migration activities at 5 minutes.

## [2026-08-31] Query & Update | Restored FM migration project listing

Recorded that the attempted dedicated `fa-reporting-auditing-setup` administration-active listing was reverted at the user's request. The migration keeps the existing `listMigratedProjectsPage` listing path; current tuning remains focused on FA setup batch size, pacing, retry policy, and activity timeout.

## [2026-08-31] Query & Update | Paced existing FM migration listing

Updated [[M6 Migrated FM Workflow Batch Optimization]] with the follow-up fix for `listMigratedProjectsPage` Cosmos timeouts: keep the existing listing path, reduce all-project listing pages to 100 projects, add a 5-second sleep between listing pages, and raise the page query operation timeout to 30 seconds.

## [2026-08-31] Query & Update | Aligned FM migration Temporal entry input

Updated [[M6 Migrated FM Workflow Batch Optimization]] with the shared input contract between `m6-functions` internal-dev `start-fm-workflows` and Temporal `runFmWorkflowMigration`: `source`, `projectNumbers`, `workflows`, `dryRun`, `milestoneSource`, and `initiatedBy`, with `projectNumber` retained as a legacy alias.

## [2026-08-31] Query & Update | Mirrored FA setup internal flag in sync migration

Updated [[M6 Migrated FM Workflow Batch Optimization]] with the follow-up that the synchronous `m6-functions` migration path must mirror Temporal activity behavior by setting root `internal: true` for migrated `fa-reporting-auditing-setup` starts on `administration-active` projects.

## [2026-08-31] Query & Update | FM setup migration Regional Focal actor

Updated [[M6 Migrated FM Workflow Batch Optimization]] with the notification actor contract for migrated UCSR and FA setup starts: resolve the project Regional Focal, use that user as initiatedBy, pass regionalFocalId, and fall back to system only when lookup fails.

## [2026-08-31] Query & Update | Batched Regional Focal migration actor lookup

Updated [[M6 Migrated FM Workflow Batch Optimization]] with the follow-up optimization for migrated UCSR and FA setup actor resolution: batch preload persisted reference:project regionalFocal values and use live Regional Focal resolution only for projects missing cached focal data.

## [2026-08-31] Query & Update | Single Regional Focal map for FM migration

Updated [[M6 Migrated FM Workflow Batch Optimization]] with the final Regional Focal actor lookup approach: query reference:project once for number/regionalFocal, keep a projectNumber map in memory for the migration run, and use live resolution only for project numbers missing from that map.

## [2026-08-31] Query & Update | Full reference project Regional Focal map

Clarified [[M6 Migrated FM Workflow Batch Optimization]] so the migration reads all reference:project rows once and builds the projectNumber-to-Regional-Focal map in code, instead of filtering/projecting by project number fields in the Cosmos query.

## [2026-09-02] Query & Update | Legacy APFS AEFS workflow backfill utility

Added [[M6 Legacy APFS AEFS Workflow Backfill Utility]] documenting the internal-dev fetch/start contract for pre-2026 APFS/AEFS monitoring rows with `submission-status:not-yet-submitted`, deterministic duplicate-safe workflow ids, and the two selectable APFS start stages.

## [2026-08-31] Query & Update | Proposed m6-functions NestJS migration architecture

Added [[M6 Functions NestJS Migration Architecture]] with the NestJS 12 target structure, separate API/worker/ops applications, capability-first libraries, Azure Functions coexistence layout, Temporal ownership constraints, dependency rules, testing strategy, and incremental cutover order.

## [2026-09-02] Query & Update | Internal dev caller authorization helpers

Added [[M6 Internal Dev Caller Authorization Helpers]] documenting the distinct contracts of `assertInternalDevUser` and `isAllowedInternalDevCaller`, including their shared real-JWT allowlist lookup, error semantics, local behavior, and authorization roles.

## [2026-09-02] Query & Update | Shared e2e app access tokens

Added [[M6 E2E App Shared Access Tokens]] documenting the root access-token provider, per-environment browser persistence, centralized navigation panel, hidden form token contract, and shared-browser cleanup guidance.

## [2026-09-02] Query & Update | Verified e2e token forwarding

Updated [[M6 E2E App Shared Access Tokens]] with browser and mock-API evidence that saved tokens reach React Router form bodies and downstream Authorization headers, plus a 401 troubleshooting order for environment mismatch, token validity, and endpoint function keys.

## [2026-09-02] Query & Update | Internal utils authorization unit tests

Updated [[M6 Internal Dev Caller Authorization Helpers]] with the `/utils/{name}` dispatcher authorization boundary and the shared-test-mock contract that keeps utility behavior tests independent from focused 401/403 coverage.

## [2026-09-02] Query & Update | APFS AEFS backfill starts by monitoring id

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] so manual starts identify one APFS/AEFS monitoring record by id; project number is derived from the record before actor resolution and Temporal start.

## [2026-09-02] Query & Update | Upsert Data E2E JSON textarea

Added [[M6 Upsert Data E2E]] documenting single-record and array payload support, textarea parsing, unchanged JSON file upload behavior, file precedence, and validation coverage.

## [2026-09-02] Query & Update | Upsert replacement semantics

Updated [[M6 Upsert Data E2E]] to clarify that Cosmos Upsert replaces rather than field-merges an existing item matching both id and partition key, then refreshes its Redis cache entry.

## [2026-09-02] Query & Update | Legacy workflow trigger ignores submission status

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] so candidate fetch retains the not-yet-submitted filter while explicit APFS/AEFS start-by-monitoring-id accepts any submission status.
## [2026-09-02] Query & Update | APFS/AEFS duplicate fiscal-year CSV utility

Documented the read-only internal utility that exports all active duplicate monitoring records,
grouped by agency and project and restricted to migrated projects. Added the utility page to the
M6 knowledge index.

## [2026-09-02] Query & Update | APFS/AEFS duplicate export in E2E app

Updated [[M6 APFS AEFS Duplicate Fiscal Year Export Utility]] with the Utils E2E selector,
server-side Functions-key proxy, automatic CSV download, and manual download fallback.

## [2026-09-02] Query & Update | Pending-status filter for duplicate monitoring export

Updated [[M6 APFS AEFS Duplicate Fiscal Year Export Utility]] with the optional group-level filter
requiring at least one `submission-status:not-yet-submitted` record while retaining every record
from each qualifying duplicate group.

## [2026-09-03] Query & Update | APFS/AEFS legacy workflow batch migration plan

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and the M6 index with the proposed migration batch: fixed pre-2026/not-yet-submitted scope, default dry-run, reuse of existing workflow processing, deterministic duplicate protection, and APFS stage pending selection. Saved implementation plan/checklist in workspace tasks/plan.md and tasks/todo.md; archived the previous completed Financial Accounting plan. No code or live data was changed.

## [2026-09-03] Query & Update | Implemented APFS/AEFS legacy workflow batch migration

User approved all proposals and APFS documents-upload. Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and M6 index with the implemented migration endpoint, strict dry-run/filter behavior, eligibility recheck, deterministic dedupe and per-type report semantics. Backend commit ce38ef1; 68 tests passed, scoped line coverage 96.72%, lint/syntax/diff/pre-commit checks passed. Live migration and local/FIX pilot remain unexecuted.

## [2026-09-03] Query & Update | Migrated FA setup reset concerns

Recorded source-backed reset gaps and proposed safeguards in [[M6 Migrated FA Setup Reset Concerns]]; updated the M6 index. No implementation changes.

## [2026-09-03] Query & Update | Legacy monitoring migration e2e-app controls

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and M6 index for the user-requested e2e-app extension. Commit b5b1ef7 pushed to PR 101022 into dev. Typecheck/build, four logic tests, and browser checks against a local mock passed. Real migration remains unexecuted.

## [2026-09-03] Query & Update | Implemented migrated FA setup reset

Updated [[M6 Migrated FA Setup Reset Concerns]], [[Migrated-FA-Setup-Workflow]], and the M6 index with approved behavior, 65 passing tests, and the pre-existing function coverage threshold failure.

## [2026-09-03] Query & Update | Legacy monitoring batch flow and repeated lookup costs

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and M6 index after the user reported a slow run. Mock-backed execution of current code with 2,000 candidates confirmed 6,002 Cosmos queries in dry-run, 8,002 in execute, 2,000 PTL lookups, sequential processing, and 2,000 Temporal connect/start/close cycles for execute. No live latency conclusion or code optimization was made. Linked [[M6 Migrated FM Workflow Batch Optimization]] as related guidance.

## [2026-09-03] Query & Update | Proposed M3 PTL preload map for monitoring batch

Recorded the user's preload proposal in [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and updated the M6 index. Confirmed M3 core/team joins by project ID, recommended primary-PTL filtering with existing active/date rules, invocation-scoped maps and complete pagination. FM reviewer remains a separate M6 core/fm-team source. No implementation change made.

## [2026-09-03] Query & Update | Created FA reset PR into dev

Created [PR #101042](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101042) for [[M6 Migrated FA Setup Reset Concerns]]. Verified target dev, Markdown description, active status, and merge compatibility; no auto-complete configured.

## [2026-09-03] Query & Update | Implemented legacy monitoring project and actor preloads

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and index after implementing the approved maps in commit 411ee40, PR 101043 into dev. 91 tests pass. Mocked 2,000-record batch: project and FM queries each drop to one, M3 PTL calls drop from 2,000 to one; Cosmos totals become 2,004 dry-run / 4,004 execute. Preserved missing-record failures, actor rules, dedupe and rechecks. Shared preload failures stop before starts. No live migration run.

## [2026-09-03] Query & Update | Remaining HTTP timeout after monitoring preloads

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and index with the current synchronous flow, remaining per-record Cosmos/Temporal costs, and Microsoft documentation distinguishing the 230-second HTTP response limit from host.json's 20-minute function timeout. Actual failure mode/environment/duration are still unknown. No live run or implementation change made.

## [2026-09-03] Query & Update | FA setup monitoring reconciliation proposal

Recorded [[M6 FA Setup Monitoring Reconciliation Proposal]] with source findings, proposed cleanup safeguards, and the pending decision on submitted/completed monitoring. Updated the M6 index. No implementation or live cleanup performed.

## [2026-09-03] Query & Update | Monitoring soft deletion selected

Updated [[M6 FA Setup Monitoring Reconciliation Proposal]] and the M6 index: soft deletion approved; scope for submitted/completed monitoring remains pending.

## [2026-09-03] Query & Update | Monitoring soft-delete scope approved

Updated [[M6 FA Setup Monitoring Reconciliation Proposal]] and the M6 index: user approved soft deletion for all obsolete monitoring, including submitted/completed records. Recorded remaining technical considerations.

## [2026-09-03] Query & Update | Reverted monitoring reconciliation implementation

User requested rollback. Removed implementation changes from both repositories; clean working trees and restored worker build verified. Updated [[M6 FA Setup Monitoring Reconciliation Proposal]] status; earlier FA reset PR retained.

## [2026-09-03] Query & Update | Dry-run host timeout and bulk workflow-instance fix

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and index with the user's confirmed 20-minute host cancellation, no Temporal connection on dry-run, fake-clock serial-query reproduction, and instance preload/logging fix in commit 59665dc / PR 101079. 106 tests pass; mocked dry-run Cosmos queries fall to 5 for 2,000 records. Exact live blocking phase remains unconfirmed; no real migration run.

## [2026-09-04] Query & Update | FA monitoring duplicate year diagnosis

Recorded two-agency fixture analysis, mocked actual-function reproduction, and same-key duplicate risks in [[M6 FA Monitoring Duplicate Year Diagnosis]]. No application or live data changes.

## [2026-09-04] Query & Update | Confirmed FA role-based agency duplication

Updated [[M6 FA Monitoring Duplicate Year Diagnosis]] with supplied setup records and user confirmation that both IDs represent one agency in executing/implementing roles.

## [2026-09-04] Query & Update | APFS AEFS timer inventory

Added [[M6 APFS AEFS Scheduled Jobs]] from local source; deployment execution and timezone remain unverified.

## [2026-09-06] Query & Update | Confirmed FA monitoring workflow-start rules

Updated [[M6 FA Monitoring Workflow Start Selection]] with confirmed migrated/new-project branching, strict Required eligibility, intentional historical upload replay, soft-delete and existing-instance guards, UTC cutoff, APFS definition change, annual future-year ownership, and the already-correct deterministic workflow ID pattern. No application code was changed.

## [2026-09-06] Query & Update | E-051264-001 historical APFS start diagnosis

Updated [[M6 FA Monitoring Workflow Start Selection]] with Chrome, local Core API, process and Temporal-history evidence. Confirmed the 09:17 setup-completion child ran after the worker reload but returned empty arrays because the project has no Effectivity Date and `createFaMonitoringRecords` exits before historical migrated selection. Recorded duplicate 2025 monitoring as a separate pre-existing data issue. No application or live data was changed.

## [2026-09-06] Query & Update | Fixed migrated monitoring selection without effectivity

Updated [[M6 FA Monitoring Workflow Start Selection]] after implementing the missing-effectivity bypass for migrated existing records, strict per-project/agency/year no-recreation, no existing-record due-date upsert, pending-key dedupe, and independent selection of duplicate existing record IDs. Full worker suite: 930 passed, 6 skipped; TypeScript build passed and local worker reloaded. No live setup completion or data mutation was triggered after the fix.

## [2026-09-06] Query & Update | Created FA monitoring workflow-start PR

Updated [[M6 FA Monitoring Workflow Start Selection]] with worker commit `6f055ed` and active, mergeable [PR 101401](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101401) into `dev`. Confirmed `m6-reference/dev` already contains the conditional APFS start definition, so no second PR was created.

## [2026-09-06] Query & Update | Proposed completed-FA legacy monitoring backfill

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] with the proposed completed `fa-reporting-auditing-setup` project discovery mode and source-backed safeguards: latest-lifecycle ambiguity, migration and Required identity, chunked/preloaded queries, dry-run/revalidation/idempotency, APFS overdue-spawn suppression, AEFS overdue behavior, notification volume and duplicate-row reporting. No code or live workflow was changed.

## [2026-09-06] Query & Update | Clarified one-time production FA monitoring backfill

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]]: the completed-FA discovery script is a one-time production backfill for setups completed before the worker fix, never a timer. Existing-instance and deterministic-ID guards allow broad completed-project discovery while skipping already handled projects; dry-run-first, fixed candidate reporting and resumable execution remain required. No code or live workflow was changed.

## [2026-09-06] Query & Update | Confirmed no-follow-up historical workflow starts

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]]: both APFS and AEFS one-time backfill starts use Documents Upload and suppress their respective overdue follow-up spawn. Recorded the required AEFS worker input-forwarding change. No code or live workflow was changed.

## [2026-09-06] Query & Update | Implemented completed-FA monitoring backfill Utils tool

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] with the implemented internal Utils operation, E2E Migration form/result experience, dry-run/execute contract, completed-FA discovery, Required/migrated/status/existing-instance guards, APFS/AEFS Documents Upload payloads and follow-up suppression. Functions commit `a3ee12e` and worker commit `de02c77` were pushed; no production execution occurred. Recorded test, typecheck, build and browser verification results and the need for new PRs because worker PR 101401 had already completed.

## [2026-09-06] Query & Update | Created historical AEFS suppression PR

Updated [[M6 FA Monitoring Workflow Start Selection]] with active, mergeable [worker PR 101403](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101403) into `dev`, containing commits `de02c77` and `bc1899c` for AEFS follow-up suppression and `startAefsChildWorkflow` metadata forwarding.

## [2026-09-06] Query & Update | Created one-time completed-FA backfill PR

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] with active, mergeable [m6-functions PR 101404](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101404) into `dev`, source commit `a3ee12e`, and its dependency on worker PR 101403. No production execution occurred.

## [2026-09-06] Query & Update | Suppressed historical AEFS follow-up on setup completion

Updated [[M6 FA Monitoring Workflow Start Selection]] and [[M6 Legacy APFS AEFS Workflow Backfill Utility]] after implementing AEFS plan metadata and `startAefsChildWorkflow` forwarding for migrated years before 2026. Worker commit `bc1899c` pushed; full worker suite passed 931 tests with 6 skipped and build passed. No live workflow was started.

## [2026-09-06] Query & Update | Implemented FA monitoring workflow-start selection

Updated [[M6 FA Monitoring Workflow Start Selection]] and the M6 index after implementing separate APFS/AEFS selectors, migrated 2026 and historical rules, strict Required and soft-delete gates, batched existing-instance dedupe, UTC current-year behavior, and the APFS conditional Documents Upload definition. Full worker suite: 929 passed, 6 skipped; TypeScript build and JSON validation passed. The reference definition still requires normal Cosmos deployment; no commit or deployment was performed.

## [2026-09-06] Query & Update | FA monitoring workflow-start selection proposal

Added [[M6 FA Monitoring Workflow Start Selection]] and updated the M6 index with the proposed migrated/non-migrated start matrix. Recorded status-literal, historical-range, deleted-record, workflow-definition start-stage, duplicate-instance, cutoff-timezone, and annual future-year concerns. No application code was changed.

## [2026-09-06] Query & Update | FA monitoring creation walkthrough

Updated [[M6 APFS AEFS Monitoring Due Dates]] and the M6 index with the step-by-step `createFaMonitoringRecords` lifecycle, fiscal-year fallback and due-date rules, workflow-start selection, migrated APFS start-stage cutoff, and the focused-test evidence for a divergent uncommitted checkout state. No application code was changed.

## [2026-09-06] Query & Update | Added DEV M3 fixture refresh script

Updated [[M6 Local M3 Redis Import]] and the M6 index with the DEV API-to-local-fixture refresh flow. The script keeps Function keys in environment variables, validates all eleven responses before replacing JSON files, and has focused Jest coverage.

## [2026-09-06] Query & Update | Added DEV M6 monitoring fixture refresh script

Added [[M6 Local Fixture Refresh]] and updated the M6 index with the DEV M6 `core/apfs-monitoring` and `core/aefs-monitoring` refresh flow. Function keys and bearer tokens remain environment-only; both responses must validate before either local JSON fixture is replaced.

## [2026-09-07] Query & Update | Restored DEV M6 monitoring fixture refresh script

Updated [[M6 Local Fixture Refresh]] after restoring `fetch-m6-data.js` and its focused tests on the `m6-functions` `feat/tool` branch. Four focused tests, targeted lint, syntax validation, and the full Jest suite passed.
## [2026-09-07] Query & Update | Reviewed APFS monitoring developer actions

Added [[M6 APFS Monitoring Developer Actions]] and updated the M6 index with the authorization mismatch, row-scoped cleanup boundary, Temporal terminate/delete/start ordering, supported start-stage limit, domain-artifact retention ambiguity, idempotency requirements, and destructive-action UX safeguards. No application code or live workflow data was changed.

## [2026-09-07] Query & Update | Diagnosed stale APFS row on AEFS Review

Added [[M6 AEFS Stale APFS Checklist Row]] and updated the M6 index with the live-browser and local-API diagnosis: source removal does not remove a previously persisted `core:aefs-review` row, and Angular falls back to that row's stored question when its subsection no longer exists in the AEFS checklist. No application code or live data was changed.

## [2026-09-07] Query & Update | Hid obsolete APFS row on AEFS Review

Updated [[M6 AEFS Stale APFS Checklist Row]] and the M6 index after adding a component-level display filter for subsection `E.1.i`. The Angular production build passed, and the refreshed local AEFS Review page showed E.1 through E.5 without the stale APFS question. Persisted review data was not deleted.

## [2026-09-07] Query & Update | Replaced AEFS subsection hardcode with checklist reconciliation

Updated [[M6 AEFS Stale APFS Checklist Row]] and the M6 index after replacing the component-level `E.1.i` exclusion with service-level filtering against the fetched backend checklist. Added a focused regression test, passed all seven service specs and the Angular production build, and verified the local AEFS Review page still omits the stale row. Persisted review data was not deleted.

## [2026-09-07] Query & Update | Created AEFS checklist filtering PR

Updated [[M6 AEFS Stale APFS Checklist Row]] after committing the checklist-driven filter as `a110234d`, pushing `fix/aefs-checklist-filter`, and creating active, mergeable [m6 PR 101543](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/101543) into `dev`. No reviewers or auto-complete settings were changed.

## [2026-09-08] Query & Update | Aligned project notification interaction styling

Updated [[M6 Frontend Layout Contract]] with the notification-row interaction contract after aligning the custom project notification wrapper with APFS/AEFS typography, spacing, primary-muted hover background, and primary-bold left accent. No notification logic or data behavior changed.

## [2026-09-08] Query & Update | Hardened project notification hover selector

Updated [[M6 Frontend Layout Contract]] after live DEV and localhost browser inspection showed that the custom project notification host owns the full row and that the current theme defines `--color-bg-primary-muted-idle`, not the legacy background alias. The component now targets host and child hover, keeps a transparent idle border, and applies the primary accent with explicit precedence. Angular production build passed; no notification data was changed.

## [2026-09-08] Query & Update | Created project notification hover PR

Updated [[M6 Frontend Layout Contract]] with commit `7aff14015` and active [m6 PR 101637](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/101637) targeting `dev`. The PR contains only the notification CSS; the user's local `environment.development.ts` changes remain unstaged and were excluded.

## [2026-09-08] Query & Update | Added Legacy APFS/AEFS follow-up suppression option

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] and the M6 index after adding the checked-by-default **Skip overdue follow-up letter task** option to the Utils single-ID starter. Functions validates and maps it to the type-specific `skipOverdueTaskSpawns` code while older callers default to unchanged behavior. Focused tests, the full Functions suite, e2e typecheck/build, lint, and clean-console browser verification passed. No real workflow was started.

## [2026-09-08] Query & Update | Enabled safe Legacy APFS/AEFS same-ID restart

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] after retaining the deterministic workflow ID and enabling Temporal failed-only ID reuse for the Utils single-ID starter. The operation bypasses the stale Cosmos precheck, while the worker rebinds the existing instance to the new run ID without resetting stage/tasks. Running and completed workflow IDs remain protected; the timestamp workaround was explicitly not used. Focused Functions/worker/e2e tests and builds passed. No live workflow was started.

## [2026-09-08] Query & Update | Created Legacy APFS/AEFS restart PRs

Updated [[M6 Legacy APFS AEFS Workflow Backfill Utility]] after rebasing onto current `dev`, committing and pushing the complete related changes, and creating active, mergeable [m6-functions PR 101652](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101652) plus [worker PR 101651](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101651). Post-rebase full suites passed 2,413 Functions tests and 932 worker tests. The unrelated local `fetch-m6-data.js` modification was restored and excluded.

## [2026-09-08] Query & Update | Added targeted Temporal workflow termination control

Added [[M6 Cleanup Data E2E Temporal Controls]] and updated the M6 index after adding a Workflow ID input to Cleanup Data E2E. A supplied ID calls `cancelTemporalWorkflow` and disables the bulk filters; a blank ID preserves the existing bulk operation. E2E typecheck, production build, and local browser rendering passed. No workflow was submitted or terminated.

## [2026-09-08] Query & Update | Inventoried the complete M6 Figma file

Added [[M6 Figma Design Inventory]] and updated the M6 index after a read-only Figma MCP scan of all 42 pages. Recorded 592,056 nodes, 936 top-level items, 204,807 instances, 406 components, 108 component sets, major workflow and prototype groups, design-library hotspots, and the recommended order for semantic deep scans. No Figma content was modified.

## [2026-09-08] Query & Update | Forced setup-completion APFS to Documents Upload

Updated [[M6 FA Monitoring Workflow Start Selection]] and the M6 index after making FA Reporting/Auditing Setup pass an APFS `documents-upload` start-stage override through the monitoring-creation child workflow. Added Temporal patch compatibility and regression coverage for both new and pre-patch histories. The worker build and tests passed; no live workflow was started.

## [2026-09-08] Query & Update | Created setup-completion APFS start-stage PR

Updated [[M6 FA Monitoring Workflow Start Selection]] after separating the change from the earlier restart branch, committing it as `2757607`, pushing `fix/fa-setup-apfs-documents-upload`, and creating active [sovops-m6-default PR 101770](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/101770) into `dev`. The worker build passed and the full suite passed 933 tests with 6 skipped. No live workflow was started.

## [2026-09-08] Query & Update | Added future APFS/AEFS workflow cleanup script

Added [[M6 Future APFS AEFS Workflow Cleanup Script]] and updated the M6 index after creating a dry-run-first utility for workflow records linked to APFS/AEFS monitoring years after 2026. The guarded execute order is notification deletion, task deletion, Temporal termination request, then instance deletion; failed cancellation requests retain their instances. Five focused Node tests and syntax validation passed. No live cleanup was executed.

## [2026-09-08] Query & Update | Added APFS reminder-review reset script

Added [[M6 APFS Reminder Letter Review Reset Script]] and updated the M6 index after creating a dry-run-first utility that selects APFS instances with unfinished Reminder Letter Review tasks, stops Temporal, deletes linked notifications/tasks/instances, and restarts each monitoring workflow at Documents Upload. Syntax validation and a production read-only dry-run passed with 28 selected instances and 28 restart targets; no production data was changed and no unit test was added by request.
## [2026-09-08] Query & Update | Added APFS/AEFS workflow start utility contract and verification
## [2026-09-08] Query & Update | Created APFS/AEFS workflow start utility PR

Updated [[M6 APFS AEFS Workflow Start Utility]] after rebasing the feature onto current `dev`, retaining the recent Legacy APFS/AEFS restart changes, pushing commit `99ad4e0a`, and creating active mergeable [m6-functions PR 101799](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101799). Focused Functions and e2e tests, legacy adapter regression tests, typecheck, and production build passed after rebase. No live workflow was started.
## [2026-09-08] Query & Update | Reviewed APFS/AEFS utility fiscal-year input

Updated [[M6 APFS AEFS Workflow Start Utility]] to record that the type-specific monitoring ID is sufficient for the single-record start utility. The initial fiscal-year input is required only by the reused annual query, not by the workflow identity; recommended simplification is to resolve the monitoring row by ID while retaining year filtering for the annual timer path. No code or PR change was made during this review.
## [2026-09-08] Query & Update | Replaced APFS/AEFS fiscal-year utility PR

Updated [[M6 APFS AEFS Workflow Start Utility]] after PR 101799 completed and the follow-up removed Fiscal Year from the API and e2e form. Commit `939370c6` adds a dedicated monitoring-ID-only service path while preserving annual timer year filtering. Active mergeable [m6-functions PR 101801](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101801) targets `dev`. Full Functions tests, focused e2e/legacy tests, typecheck, build, and browser verification passed; no live workflow was started.
## [2026-09-08] Query & Update | Added multi-ID APFS/AEFS workflow starts

Updated [[M6 APFS AEFS Workflow Start Utility]] after adding comma/whitespace/newline-separated ID paste, trim/dedupe, plural API arrays with singular backward compatibility, one batch monitoring query, and explicit skipped results for missing IDs. Commit `824356e3` is in active mergeable [m6-functions PR 101809](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101809) targeting `dev`. Full Functions tests, focused e2e/legacy tests, typecheck, build, and browser verification passed; no live workflow was started.

## [2026-09-08] Query & Update | Diagnosed AEFS Documents Upload permission mismatch

Added [[M6 AEFS Documents Upload Permission Diagnosis]] after a read-only DEV/production browser comparison for project `E-050222-002`. Recorded that the deployed AEFS and AuthService permission logic is equivalent across environments, the UI gate authorizes project assignment roles rather than the displayed task reviewer, and the remaining confirmation requires identity/team hydration values from the real `JW5` production session. No production data or source code was changed.

## [2026-09-09] Query & Update | Fixed UCSR Monitoring display after Setup completion

Added [[M6 UCSR Monitoring Display After Setup Completion]] and updated the M6 index after fixing work item `1490449`. Angular now waits for the asynchronous Temporal child-workflow initialization and refreshes Setup, Monitoring, and country-system state together, so Monitoring fields appear without a manual page refresh. Focused UCSR service and component tests passed (25 and 55 tests), and the production build passed with existing warnings only.

## [2026-09-09] Query & Update | Clarified UCSR `wait=true` semantics

Updated [[M6 UCSR Monitoring Display After Setup Completion]] to record that Angular already sends Setup completion through `responseV2?wait=true`. The synchronous Temporal update waits for `applyTaskResponse`, while `afterTaskReply` is queued separately; therefore the response confirms the persisted Setup transition but not creation of the Monitoring child workflow.

## [2026-09-09] Query & Update | Clarified UCSR child-start persistence gap

Updated [[M6 UCSR Monitoring Display After Setup Completion]] with the exact initialization gap: the Setup hook runs prerequisite activities before `startChild`, and the Monitoring child runs timing plus snapshot activities before its definition-driven start activity persists the Cosmos instance queried by Angular.

## [2026-09-09] Query & Update | Replaced UCSR fixed delay with bounded polling

Updated [[M6 UCSR Monitoring Display After Setup Completion]] after replacing the one-second delay with immediate 500-millisecond Monitoring lifecycle polling bounded by a five-second wall-clock timeout. Polling stops early when the instance appears, does not overlap requests, exits even when a request hangs, and is skipped outside Administration/Active. The 27 service tests, 55 component tests, lint, formatting, and production build passed.

## [2026-09-09] Query & Update | Documented UCSR polling UI feedback

Updated [[M6 UCSR Monitoring Display After Setup Completion]] to record that polling stops on the first populated Monitoring instance and that the Project Detail header displays its existing `Saving` indicator while `ApiService.saving` remains true. The Complete Setup button currently has no polling-specific spinner or `api.saving` disable binding.

## [2026-09-09] Query & Update | Added centered UCSR Monitoring loading overlay

Updated [[M6 UCSR Monitoring Display After Setup Completion]] after adding a centered, interaction-blocking Material spinner overlay for the bounded Monitoring initialization poll. Service loading state is finalized on success, timeout, error, or unsubscribe; focused service/component tests, lint, formatting, and the production build passed.

## [2026-09-09] Query & Update | Reused shared UCSR loading dialog

Updated [[M6 UCSR Monitoring Display After Setup Completion]] after replacing the feature-specific polling overlay and loading signal with `ApiService.showLoadingDialog('Loading Monitoring...')`. The shared dialog closes through `finalize` on success, timeout, error, or unsubscribe; all custom spinner HTML and CSS were removed. Focused service/component tests, lint, formatting, and production build passed.

## [2026-09-09] Query & Update | Committed UCSR Monitoring refresh fix

Updated [[M6 UCSR Monitoring Display After Setup Completion]] after committing the bounded Monitoring polling, shared loading dialog, and regression tests directly to the `m6` `dev` branch as `e9473ae7` (`fix(ucsr): show monitoring after setup completion`). The unrelated local `auth.service.ts` modification remains unstaged and was excluded.

## [2026-09-09] Query & Update | Moved UCSR fix to PR branch

Corrected [[M6 UCSR Monitoring Display After Setup Completion]] by moving the accidental local `dev` commit onto `fix/ucsr-monitoring-after-setup`, restoring local `dev` to current `origin/dev`, rebasing the feature commit to `0742b253b`, and creating active mergeable [m6 PR 101864](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/101864) into `dev`. Work item `1490449` is linked; the unrelated `auth.service.ts` change remains unstaged.
## [2026-09-09] Query & Update | Documented project analyst workflow authorization without an M6 group

## [2026-09-09] Query & Update | Reviewed APFS/AEFS monitoring lifecycle visibility

Updated [[M6 APFS AEFS Monitoring Display Source]] after reviewing the Administration/Active agency gate in both monitoring components. Recommended record-driven historical visibility, separate mutation eligibility, and an explicit named lifecycle predicate instead of ranking every stage/status pair numerically; Closing must retain reference access, including through additional-financing parent inheritance.

## [2026-09-09] Query & Update | Diagnosed migrated AEFS Submission Status precedence

Updated [[M6 FA Monitoring Workflow Start Selection]] and the M6 index after reproducing project `E-059127-001` in Chrome. The migrated 2026 monitoring record stores `submission-status:not-yet-submitted` with no actual submission date, but FA Setup intentionally starts its AEFS Documents Upload workflow; Angular then stops using migrated direct fields merely because that task exists and renders the task display status `In Progress`. Recorded this as a frontend source-precedence issue, not a persisted-data or cross-record mapping issue. No code or live data was changed.

## [2026-09-09] Query & Update | Prevented APFS/AEFS migrated display flicker

Updated [[M6 APFS AEFS Monitoring Display Source]] after adding workflow-request lifecycle state to the shared Angular workflow strategy. APFS and AEFS submission-review-monitoring now defer the migrated direct-field fallback and inline editing until workflow discovery completes, preventing migrated values from flashing before workflow-backed values load. Focused tests passed (155 tests) and the production build passed with existing warnings only.

Live Chrome verification passed for APFS project `E-034418-025`, monitoring `963d710f-08a3-4905-bce2-b5fcb336ca12`. DOM sampling across reload never observed the migrated-only Submission Details section; the page transitioned from its loading state directly to Documents and Task Monitoring with Documents Upload In Progress. The final page had no console errors.

## [2026-09-09] Query & Update | Required explicit migrated FM workflow selection

Updated [[M6 Migrated FM Workflow Batch Optimization]] after changing `start-fm-workflows` to reject missing or empty workflow selections instead of treating them as all workflows. The internal e2e harness now starts with no workflows checked, disables Start until at least one is selected, and sends exactly the checked codes for synchronous and Temporal runs. Focused and full Functions tests, harness typecheck/build, and local Chrome interaction verification passed.

## [2026-09-09] Query & Update | Created explicit FM workflow selection PR

Updated [[M6 Migrated FM Workflow Batch Optimization]] after branching from current `origin/dev`, committing the selection guard as `5a2f7070`, pushing `fix/fm-workflow-explicit-selection`, and creating active mergeable [m6-functions PR 102028](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102028) into `dev`. The full suite passed 2,484 tests with 18 skipped; harness typecheck/build and local browser verification passed. No live workflow was started.

## [2026-09-09] Query & Update | Preloaded FM migration actor snapshots

Updated [[M6 Migrated FM Workflow Batch Optimization]] after replacing per-project FM team queries and live Regional Focal fallbacks with one-pass actor snapshots for both synchronous Functions and Temporal migration paths. Functions commit `5589b659` is in active mergeable [PR 102031](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102031); worker commit `84d1e4f` is in active mergeable [PR 102030](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/102030). Full suites passed 2,485 Functions tests and 939 worker tests; the worker build passed. No live workflow was started.

## [2026-09-10] Query & Update | Preloaded raw financing and project-team data

Updated [[M6 Migrated FM Workflow Batch Optimization]] after combining raw `core/team` and `core/financing` into one M3 merged Functions request, deriving PTL and FM Review Manager maps locally, and adding one raw worker `core/team` preload. Functions commit `e63326cc` updates active mergeable [PR 102031](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102031); worker commit `1e8cf45` updates active mergeable [PR 102030](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/102030). Full suites passed 2,489 Functions tests and 940 worker tests; the worker build passed. No live workflow was started.

## [2026-09-10] Query & Update | Reviewed newly created previous-year APFS/AEFS monitoring

Updated [[M6 FA Monitoring Workflow Start Selection]] after a read-only code and focused-test review. Missing monitoring rows below 2026 are created but currently do not produce APFS/AEFS child-workflow start plans; eligible pre-existing historical rows remain governed by their persisted submission/review status. Recorded that the desired outcome currently relies indirectly on newly created rows having no `submissionStatus`, rather than an explicit creation-provenance rule. No source code or live data was changed.

## [2026-09-10] Query & Update | Diagnosed historical APFS follow-up spawning

Added [[M6 APFS Historical Follow-up Spawn Diagnosis]] after read-only browser, source, and DEV telemetry inspection for `E-048409-003`. FY2020-FY2025 Documents Upload tasks were received on 7 September, while System-created Follow-up Letter Review tasks appeared at 07:01 on 10 September, exactly matching the daily APFS timer's 00:01 UTC schedule. Recorded the two remaining cause branches: the workflow start path omitted `apfs-follow-up` suppression, or a missing `runId`/failed Temporal signal fell through to the Functions legacy processor, which does not enforce the suppression input. Direct instance inspection was blocked by Cosmos firewall and insufficient Function key permission. No code or live data was changed.

## [2026-09-10] Query & Update | Enforced APFS/AEFS historical follow-up suppression

Updated [[M6 APFS Historical Follow-up Spawn Diagnosis]] after implementing suppression at both Functions boundaries. Normal monitoring-ID and legacy batch starts now add the type-specific follow-up skip for valid years below 2026; the direct/fallback overdue processor now honors instance skip inputs before any task read or mutation, including after Temporal signal failure. TDD focused suites passed 67 tests; the full Functions suite passed 2,492 tests in 218 suites with existing skips. Production lint, focused lint, Prettier, and diff checks passed. No live data was changed and no commit was created.

## [2026-09-10] Query & Update | Opened historical follow-up suppression PR

Updated [[M6 APFS Historical Follow-up Spawn Diagnosis]] after moving the five-file fix off the existing FM migration branch onto `fix/apfs-aefs-historical-follow-up-suppression` from current `origin/dev`. Commit `5d390413` was pushed and active non-draft [m6-functions PR 102060](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102060) was opened into `dev`; Azure reports merge status succeeded.

## [2026-09-10] Query & Update | Documented APFS/AEFS Director escalation timing

Updated [[M6 APFS AEFS Scheduled Jobs]] with the PFFM Director escalation matrix: five APFS events and three AEFS events, all executed by the daily 00:01 timers at exactly one calendar month from either Documents Upload due date or the relevant review completion date. Recorded target-task status and identity matching, three-week Regional Focal precursor, exact-day non-catch-up behavior, M3/M6/email delivery, dedupe ordering, Director resolution fallback, and the stale AEFS Document Upload timing text. No code or live data was changed.

## [2026-09-10] Query & Update | Assessed historical APFS/AEFS bulk-mail risk

Updated [[M6 APFS AEFS Scheduled Jobs]] after reviewing mail behavior for large historical workflow starts. Starting old monitoring workflows does not directly fan out all past-due emails because current start stages have no effective stage-level mail and scheduled notification queries use exact-day windows rather than catch-up semantics. Recorded the remaining bulk-mail cases: aligned due dates, review tasks completed together, manual same-day reruns before M6 dedupe, and historical workflows without overdue-spawn suppression. No code or live data was changed.

## [2026-09-10] Query & Update | Proposed historical monitoring automation policy

Added [[M6 Historical Monitoring Automation Policy]] for APFS/AEFS workflows started only for adhoc historical data entry. Recommended an explicit `scheduledAutomation` workflow/task input, one shared guard across scheduled notifications and overdue spawns, and a fixed `fiscalYearEnded < 2026` fallback for existing unmarked workflows. The proposed scope suppresses reminders and RF/PFFM escalations while preserving user-action notifications unless a separate fully silent policy is approved. No code or live data was changed.

## [2026-09-10] Query & Update | Refined to a job-only historical notification guard

Updated [[M6 Historical Monitoring Automation Policy]] after confirming workflow input changes are currently difficult. A job-only solution is viable: both APFS and AEFS dedicated scheduled notification paths already resolve the linked monitoring fiscal year inside `getNotificationDataForTask`, so one shared fixed-boundary guard immediately after lookup can suppress every pre-2026 reminder and RF/PFFM escalation before mail, M3, or M6 delivery. Recorded that overdue follow-up spawning is a separate path already partly covered by PR 102060. No code or live data was changed.

## [2026-09-10] Query & Update | Paginated migrated FM workflow results

Updated [[M6 Migrated FM Workflow Batch Optimization]] after replacing the e2e harness's capped 250-row result slice with 25-row client-side pagination. Project search and result rows now include only projects with a selected workflow that started or would start, including nested per-item results, and the table renders only columns corresponding to the submitted workflow selection. Harness typecheck and production build passed with the existing Node-version warning.
## [2026-09-10] Query & Update | Diagnosed APFS task-monitoring due-date contamination for work item 1475856

- Reproduced the REG mismatch and distinguished the authoritative APFS submission due date from the completed Documents Upload task snapshot.
- Documented the overloaded `from.inputs.dueDate` data flow, current guard/test coverage, REG deployment evidence, remaining end-to-end coverage gap, and data-repair implication in [[M6 APFS AEFS Monitoring Due Dates]].
## [2026-09-10] Query & Update | Implemented durable APFS next-task due-date contract

- Added `nextTaskDueDate` transition semantics to the definition-driven workflow engine while preserving legacy `dueDate` payload compatibility.
- Migrated APFS completion handlers to the separated contract behind Temporal patch marker `apfs-next-task-due-date-v1`.
- Added source-snapshot, next-task routing, Documents Upload, and replay-fallback regression coverage; the full worker suite and build pass.
## [2026-09-10] Query & Update | Opened APFS due-date fix PR 102102 into dev

- Created `fix/1475856-apfs-task-due-date` from `origin/dev`, committed the durable transition contract as `d7b195a6`, and opened Azure DevOps PR `102102` into `dev`.
- Linked work item `1475856`; the PR contains only the four worker implementation/test files and excludes the unrelated migration commits from the prior local branch.
## [2026-09-10] Query & Update | Reviewed PR 102102 cross-workflow impact

- Confirmed `nextTaskDueDate` is opt-in and currently produced only by APFS, leaving other definition-driven workflows on the unchanged legacy contract.
- Recorded the seven affected APFS completion transitions, unchanged resubmission/follow-up/notification paths, Temporal replay protection, and the separate need to repair existing contaminated records.
## [2026-09-10] Query & Update | Documented DEV APFS/AEFS follow-up letter trigger APIs and the distinction between document generation and overdue task spawning

## [2026-09-10] Query & Update | Confirmed APFS additional management letter Audit Genie re-run

Updated [[M6 APFS Audit Genie Retry]] after tracing the APFS additional-document submission path. Uploading a management letter only updates reference documents; clicking Submit Documents starts a new AI review in deployed mode. With Audit Genie enabled, the new management letter and all other current eligible APFS reference documents are re-downloaded, uploaded to blob storage, and sent in a new Audit Genie request before the pending document request is completed. Recorded the local `runFunc`, disabled-Audit-Genie, and missing-metadata exceptions. No source code or live data was changed.

## [2026-09-10] Query & Update | Confirmed APFS additional-document progress UI wiring

Updated [[M6 APFS Audit Genie Retry]] after verifying that the APFS monitoring page already mounts the shared Audit Genie progress bar for both initial and additional-document runs. The additional submission immediately exposes a generic processing banner; the detailed banner and progress bar require a matching current job status plus the document-processing state. Absence at runtime is therefore a status/rendering defect to diagnose, not a missing progress-bar implementation. No source code or live data was changed.

## [2026-09-10] Query & Update | Diagnosed hidden APFS additional-document progress bar

Updated [[M6 APFS Audit Genie Retry]] with the concrete frontend root cause behind QA's missing-indicator report. The progress component is mounted, but `documentsProcessingStatusVisible` calls `isDocumentsProcessing`, which rejects the normal additional-request review status `Document Requested` because it requires `In Progress`. The short-lived generic banner is cleared when the additional-document request completes, while Audit Genie can continue asynchronously. Recorded the missing combined-state regression test. No source code or live data was changed.

## [2026-09-10] Query & Update | Opened APFS additional-document progress PR

Updated [[M6 APFS Audit Genie Retry]] after creating branch `fix/apfs-additional-docs-progress` from current `origin/dev`, committing the auth null-guard as `ddd5cd468` and the APFS progress fix as `8e82cf952`, and opening active mergeable [m6 PR 102164](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102164) into `dev`. APFS tests passed 114 cases, AuthService tests passed 19 cases, lint passed, and the production build passed with existing warnings. Local environment overrides remain uncommitted.

## [2026-09-10] Query & Update | Fixed APFS additional-document progress indicator

Updated [[M6 APFS Audit Genie Retry]] after changing the Angular processing-state predicate to accept the normal additional-request status `Document Requested` alongside `In Progress`. The same predicate suppresses the previous completed Audit Genie job until the new job status arrives. Added two regression tests; the focused component suite passed 114 tests, lint and Prettier passed, and the production build completed with existing warnings only. No backend, Temporal worker, workflow definition, or live data was changed.
## [2026-09-10] Query & Update | Corrected APFS due-date diagnosis and opened follow-up PRs

- Reproduced a new REG Documents Upload contamination after worker PR 102102 was deployed, proving the first fix was incomplete rather than merely awaiting deployment or data repair.
- Identified Angular `buildDocumentsUploadResponse()` as the exact source of `now + 2 weeks` on the `complete-apfs` payload.
- Opened worker PR 102175 and Angular PR 102176 with a second replay-safe Temporal marker, server-side compatibility guard, correct deferment stage calculation, focused regression tests, full worker tests, and builds.

## [2026-09-10] Query & Update | Diagnosed missing APFS recreation for E-055307-001

- Reproduced the empty APFS Monitoring tab in Chrome with completed APFS-required setup, Administration / Active state, a Closing Date, and a blank Effectivity Date.
- Confirmed with a focused throwaway Jest repro that migrated projects bypass the top-level missing-date guard but still cannot generate records because the inner reconciliation returns only existing monitoring when the year range is unavailable.
- Updated [[M6 FA Monitoring Workflow Start Selection]] with the exact control flow, evidence, current test gap, stale-dump caveat, and the required fallback-policy decision. No production code or live data was changed.

## [2026-09-10] Query & Update | Confirmed missing-effectivity APFS gap on E-055261-001

- Chrome showed three completed APFS/AEFS-required setup rows, Administration / Active state, Closing Date 31-Dec-2030, and a blank Effectivity Date.
- APFS Monitoring was empty while AEFS Monitoring displayed existing migrated 2024/2025 rows, confirming that the missing-date path preserves existing monitoring but cannot create missing records.
- Added the corroborating case to [[M6 FA Monitoring Workflow Start Selection]]. No production code or live data was changed.

## [2026-09-10] Query & Update | Corrected E-055261-001 effectivity diagnosis

- Called local `/api/merged` with the exact worker query and confirmed that M3 returns two `loan-grant-declared-effective` milestones: a date-less migration stub first and a dated authoritative record second.
- Temporal history confirmed the correct project id `1594525`; instrumenting the worker function reproduced a final null despite the correct response.
- Identified first-match `.find()` milestone selection in the worker, Angular header utilities, and legacy Functions helper as the upstream defect. Updated [[M6 FA Monitoring Workflow Start Selection]] to supersede the earlier missing-source conclusion. No production code or live data was changed.

## [2026-09-10] Query & Update | Documented browser-authenticated API debugging

- Added [[M6 Browser Authenticated API Debugging]] with the Chrome Network and Console workflow for reusing a current access token and the matching `/api/keys` Function key without persisting credentials.
- Documented impersonation headers, safe read-only fetch patterns, collection-versus-by-ID cache diagnosis, Temporal Cloud correlation, and evidence-redaction rules.
## [2026-09-10] Query & Update | Reverified APFS Documents Upload overwrite after revert

- Confirmed the Documents Upload calculator and workflow-start value are correct after worker PR 102102 was reverted.
- Documented the exact overwrite chain from Angular `now + 2 weeks`, through `complete-apfs`, into `WorkflowService.responseToTask()` where the `complete`-only preservation guard does not apply.
## [2026-09-10] Query & Update | Traced intent behind APFS due-date overwrite

- Git history showed the generic response-over-task input merge was intentionally added to retain workflow context for later stages and notifications.
- The two-week client due date originated in response-letter/deferment work and later remained in a shared normal/deferment upload payload, creating an unintended semantic collision rather than an intentional Documents Upload deadline change.
## [2026-09-10] Query & Update | Refined post-revert APFS due-date fix boundary

- Recommended retaining the generic workflow input merge while preserving source-task due dates for stage-changing actions.
- Identified the additional `documents-upload.complete-deferment.setDueDateTo` root-task overwrite and documented the need to compute Deferment Approval due date in `apfs.ts`, strip normal upload client dates, and version the workflow change for replay.
## [2026-09-10] Query & Update | Implemented local post-revert APFS due-date fix

- Removed Angular's two-week upload due date, added replay-safe APFS client-date sanitization and correct normal/deferment next-stage calculation, and preserved source-task due dates for every stage-changing workflow action.
- Verified Angular tests/build and the full worker suite/build; left changes uncommitted for user review and preserved the existing local environment change.
## [2026-09-10] Query & Update | Clarified workflow setDueDateTo semantics

- Documented that `setDueDateTo` mutates root `task.dueDate` on the current task after context interpolation; it does not assign the next task directly.
- Recorded why it is valid for non-transition actions but hazardous when a stage-changing response already carries the downstream due date.
## [2026-09-10] Query & Update | Assessed removal of APFS setDueDateTo

- Found that APFS reminder/overdue jobs primarily use `from.inputs.dueDate`, while Task Monitoring prefers root `task.dueDate`.
- Recommended removing/neutralizing transition-action `setDueDateTo` rules but retaining the non-transition deferment submit update unless stage-level due-date initialization and existing-task repair are introduced.
## [2026-09-10] Query & Update | Unified all deferment due dates in APFS worker

- Removed all APFS client-side week calculations, all four definition `setDueDateTo` rules, the unused Angular helper, and the engine's special `setDueDateTo` hook.
- Added server-side calculation for Deferment Approval submit and generic current-versus-next task due-date persistence, with Temporal replay branches and expanded regression coverage.
- Angular tests/build, worker focused/full tests and build, JSON validation, and targeted lint passed; changes remain local and uncommitted.
## [2026-09-10] Query & Update | Opened unified APFS due-date PR set into dev

- Opened worker PR 102239, Angular PR 102240, and reference-definition PR 102241, all linked to work item 1475856 with clean merge status.
- Recorded rollout ordering: deploy worker first, then definition/frontend; preserved the unrelated local Angular environment change outside commits.

## [2026-09-10] Query & Update | Diagnosed APFS resubmission document leakage

- Reproduced work item 1490909 on DEV project `E-055063-001`: the resubmission displayed the prior APFS, management-letter, and supporting documents.
- Confirmed with a focused temporary Angular regression assertion that `refreshApfsRefDocs()` replaces the current child monitoring id with `rootApfsMonitoringId`; the assertion failed with the original id while the other 114 component tests passed.
- Updated [[M6 APFS Resubmission Monitoring Id]] with the workflow-versus-document identity split, AEFS comparison, and Angular-only fix boundary. The temporary assertion was removed and no production or live data was changed.

## [2026-09-10] Query & Update | Fixed APFS resubmission document leakage

- Changed APFS reference-document refresh to use the current route monitoring id while preserving root-id lookup for the shared workflow chain.
- Added a permanent regression test for different child/root monitoring ids.
- Focused APFS tests passed 115 cases; the full Angular suite passed 1,880 tests with 17 skipped; the production build passed with existing warnings only.

## [2026-09-10] Query & Update | Ruled out equivalent AEFS resubmission document leak

- Confirmed all current AEFS reference-document load paths use the route/current monitoring id, while `rootAefsMonitoringId` is confined to workflow/task correlation.
- Confirmed the AEFS resubmission activity creates lineage fields but does not copy `ref-doc` rows. No AEFS code change is required for work item 1490909's APFS defect.

## [2026-09-10] Query & Update | Opened APFS resubmission documents PR

- Created `fix/1490909-apfs-resubmission-documents` from current `origin/dev`, committed the Angular fix and regression test as `017870cec`, and pushed the branch.
- Opened active, mergeable [m6 PR 102297](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102297) into `dev`, linked to bug 1490909.
- Preserved the unrelated local `environment.development.ts` override outside the commit.

## [2026-09-11] Query & Update | Added Audit Genie review audit trails

- Confirmed that APFS Review, Management Letter Review/output, and AEFS Review imports wrote directly to Cosmos/Redis and bypassed the generic core audit handlers.
- Added system-authored Create/Update audit records for all four result containers and focused regression coverage.
- Connected the AEFS Review header history action to its row-scoped audit dialog and registered display processors for the Audit Genie review containers.
- Added [[M6 Audit Genie Review Audit Trail]] and linked it from the M6 index.

## [2026-09-11] Query & Update | Extended review audit dialogs to APFS and Management Letter

- Connected the APFS Review header history action to an audit dialog scoped to the loaded `apfs-review` row IDs.
- Connected Management Letter Review to a combined, per-container-scoped dialog for `apfs-ml-review` checklist rows and `apfs-ai-review-output` rows.
- Added focused configuration tests, passed TypeScript/Angular template compilation and lint, and verified both dialogs open in the local browser.
- Updated [[M6 Audit Genie Review Audit Trail]] with the completed UI coverage.

## [2026-09-11] Query & Update | Simplified review audit trail fields

- Limited APFS, AEFS, and Management Letter review audit displays to Response, Comment, and Evidence.
- Evidence now renders unique file names only; question, sort order, AI metadata, page/highlight details, and other fields are omitted.
- Added focused processor coverage and updated [[M6 Audit Genie Review Audit Trail]].

## [2026-09-11] Query & Update | Browser-verified review evidence audit formatting

- Attached to the user's authenticated local APFS Review tab and reproduced serialized Evidence JSON plus excluded Question/Sort Order/Alias rows.
- Confirmed the tab retained the old generic processor registry across HMR; a full reload initialized the new review processor.
- Verified Evidence then showed only `49240-002_2024 APFS.pdf`, excluded fields disappeared, and pagination count fell from 190 to 97 rows.
- Updated [[M6 Audit Genie Review Audit Trail]] with the local HMR caveat and runtime evidence.

## [2026-09-11] Query & Update | Mapped review response audit values

- Included both `response` and `textResponse` audit paths under the shared Response field label.
- Added batch master-value lookup for coded APFS, AEFS, and Management Letter responses with a readable fallback.
- Browser-verified that `apfs-review-response:unqualified` renders as `Unqualified`, plain auditor text remains intact, and Evidence remains filename-only.
- Updated [[M6 Audit Genie Review Audit Trail]].

## [2026-09-11] Query & Update | Opened review Audit Trail PRs into dev

- Created Functions commit `30d4ef26` and active, mergeable PR [102348](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102348).
- Created frontend commit `f7821696` and active, mergeable PR [102349](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102349).
- Preserved the unrelated local frontend `environment.development.ts` change outside the commit.
- Updated [[M6 Audit Genie Review Audit Trail]] with the PR references.
## [2026-09-11] Query & Update | APFS My Tasks current-owner projection

Analyzed Azure work item 1459922 and recorded why static `task.to` plus mutable actor context cannot
reliably drive My Tasks. Added the recommended definition-driven `currentAssigneeIds` projection,
legacy dual-read/backfill migration, and the distinction from fixed APFS Preparer/Reviewer display
roles in [[M6 APFS Task Actor Mapping]].

## [2026-09-11] Query & Update | FMC/FC participant pattern applicability to APFS

Recorded that APFS/AEFS can reuse definition-driven `taskPreparerId` and `taskReviewerId` as a
low-risk participant model, together with the required `preserveTaskPreparerId`, reviewer override,
legacy-data, and frontend-display caveats. Clarified that this improves work item 1459922 but does
not eliminate Angular's status-based current-owner selection.

## [2026-09-11] Query & Update | Action-level setTo assessment

Recorded why `setTo` is redundant or historically unsafe on ordinary actions with `next`, while it
can be useful for same-task submit/return handoffs. Added the `recipient` identity/replay constraint
and the recommended distinction between next-stage task creation and current-task reassignment.

## [2026-09-11] Query & Update | Combined APFS ownership contract decision

Clarified that action-level `assignTo` and persisted `currentAssigneeIds` are complementary:
definitions declare the transition target and the engine persists the queryable owner projection.
Recorded why this additive contract is safer than redefining legacy `task.to` and `recipient`.

## [2026-09-11] Query & Update | APFS current-assignment From semantics

Expanded the ownership design from an assignee-only projection to an atomic current-assignment
envelope containing routing `fromId` and `assigneeIds`. Recorded why legacy `task.from.user` must
remain submission/notification context and how initial, submit, return, and completion transitions
should populate the routing pair.

## [2026-09-13] Query & Update | Work item 1464756 scalable task-list actor projection

Linked the completed APFS Documents Upload uploader-visibility defect to the actor-overloading issue
from work item 1459922. Recorded the immediate `from.inputs.initiatedBy` versus
`from.initiatedBy` mismatch, the distinction between active ownership and inactive visibility, and
the recommended `taskList.fromId`, `assigneeIds`, and `visibleToIds` read model with legacy fallback.

## [2026-09-11] Query & Update | APFS additional-document From display

Diagnosed work item 1475723: the Project Task resolver preferred `displayStatus: In Progress` over
the more specific `status: Document Requested`, leaving From blank. Recorded the frontend
compatibility mapping that shows PTL as Assignee and FMS as From without changing Temporal routing.

## [2026-09-11] Query & Update | Narrowed APFS document-request actor override

Reviewed cross-task impact and narrowed status precedence to `Document Requested` only. Other APFS
and AEFS Submitted, Returned, Completed, and In Progress actor mappings retain their prior lookup.

## [2026-09-11] Query & Update | Opened APFS document-request From PR

Created commit `7ddd6289`, pushed `fix/1475723-apfs-task-from`, and opened active, mergeable
[m6 PR 102445](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102445) into `dev`.
Linked work item 1475723 and preserved the unrelated local environment override outside the commit.

## [2026-09-11] Query & Update | APFS/AEFS completed upload ownership

Fixed work item 1464756's stale actor path: Temporal now persists the authenticated APFS/AEFS
Documents Upload completion actor with a replay-safe patch marker, and Project Tasks uses that actor
for the completed Assignee and inactive My Tasks membership. Updated [[M6 APFS Task Actor Mapping]]
with the root cause, ownership contract, and validation results.
## [2026-09-11] Query & Update | Recorded the migrated FA setup workflow exception for Closing / Closed in ADB Books projects from work item 1491661

## [2026-09-13] Query & Update | Added FA setup duplicate-instance audit script

- Added a read-only script that queries all `fa-reporting-auditing-setup` instances, groups them by project number, and lists groups with more than one instance only when none is cancelled.
- Recorded cancellation compatibility across `status`, `displayStatus`, and `stage`, including both `Canceled` and `Cancelled` spellings.
- Added [[M6 FA Setup Duplicate Instance Audit Script]] and linked it from the M6 index.

## [2026-09-24] Query & Update | APFS/AEFS reminder cross-workflow notification diagnosis

- Added [[M6 APFS AEFS Reminder Cross Workflow Notification Diagnosis]] documenting how APFS/AEFS reminder jobs can pick up FMC/FC `documents-upload` tasks because scheduled queries are not constrained by workflow code or required monitoring-id fields.
- Linked the note from the M6 index and recorded recommended workflow-code plus monitoring-id query guards and regression tests.
- Updated the note after implementing local `m6-functions` guards and focused APFS/AEFS notification service tests.

## [2026-09-13] Query & Update | Added APFS/AEFS missing-workflow audit script

- Added a read-only audit for APFS/AEFS monitoring that satisfies the FA Setup completion workflow-start selection but has no exact monitoring-linked workflow instance.
- Mirrored Required-agency, migrated-year, historical submission/review, soft-delete, completed FA Setup, and current/legacy workflow identity rules.
- Added [[M6 APFS AEFS Missing Workflow Audit Script]] and linked it from the M6 index.

## [2026-09-13] Query & Update | Enhanced FA duplicate-instance audit with guarded cleanup

- Changed the FA duplicate-instance script from read-only reporting to dry-run-first cleanup of the uniquely latest instance per eligible project.
- Added exact Temporal run termination acknowledgement, include-deleted instance/child discovery, notification `meta.wfInstanceId` support, lifecycle/identity/timestamp validation, plan revalidation, hard-delete confirmation, and post-delete absence checks.
- Updated the Functions workflow GET and cancel utility contracts required by the guarded script, and expanded focused script/Functions test coverage.
- Recorded the residual cross-system TOCTOU limitation and maintenance-window requirement in [[M6 FA Setup Duplicate Instance Audit Script]].

## [2026-09-14] Query & Update | Added APFS/AEFS workflow cleanup by monitoring ID

- Added a dry-run-first script that selects every APFS or AEFS workflow instance linked to one exact monitoring ID and removes its notification, task, and instance records without deleting the monitoring row.
- Reused the guarded include-deleted query, exact-run Temporal termination, child-link validation, hard-delete confirmation, and post-delete verification contract.
- Added full dry-run artifact tables, complete plan drift checks before and after termination, safe monitoring-ID validation, and execute-mode coverage.
- Added [[M6 APFS AEFS Workflow Cleanup by Monitoring ID]] and linked it from the M6 index.

## [2026-09-14] Query & Update | Allowed cleanup when exact Temporal workflow is absent

- Changed exact-run termination handling so a structured `WorkflowNotFoundError`/gRPC `NOT_FOUND` result becomes `ok: true, alreadyAbsent: true`.
- APFS/AEFS monitoring-ID cleanup and duplicate FA cleanup now continue deleting Cosmos instance/task/notification artifacts when the exact Temporal execution is already absent.
- Timeout, authorization, connectivity, ambiguous responses, missing run IDs, and other termination failures remain fail-closed and retain all records.

## [2026-09-14] Query & Update | FM setup deadline timer performance diagnosis

Recorded [[M6 FM Setup Deadline Timer Performance Diagnosis]]: isolated no-op UCSR I/O reproduction, source-history finding, 99 passing tests, and production measurement limits. Application code unchanged.

## [2026-09-14] Query & Update | Implement FM deadline M3 batching

Updated [[M6 FM Setup Deadline Timer Performance Diagnosis]] with user-reported 770s runtime, 100-project batch implementation, preserved workflow semantics, 136 passing tests, and remaining Cosmos/Temporal costs.

## [2026-09-14] Query & Update | FM deadline batching PR

Recorded active PR #102617 into dev in [[M6 FM Setup Deadline Timer Performance Diagnosis]].

## [2026-09-15] Query & Update | Clarified ML additional-document callback

Updated [[M6 APFS Task Actor Mapping]] to record that `ml:processing-completed` must also signal the active `audited-financial-statements-review` task, because APFS Management Letter review is represented by actions inside that stage rather than a separate stage.

## [2026-09-15] Query & Update | Corrected additional-document upload actor owner

Corrected [[M6 APFS Task Actor Mapping]] to state that upload additional documents actor updates belong in the APFS/AEFS Temporal workflow upload-completion signal, not in the Audit Genie pub/sub callback, because uploads may include non-Audit-Genie document types such as others.

## [2026-09-15] Query & Update | Moved additional-doc actor update into doc-request activities

Updated [[M6 APFS Task Actor Mapping]] to record that `completeApfsDocRequest()` and `completeAefsDocRequest()` own additional-document task actor updates, avoiding new unpatched workflow commands for deployed Temporal executions.
## [2026-09-15] Query & Update | M6 techtalk idea synthesis

Created `[[M6 Techtalk Ideas]]` under Projects/M6 and linked it from the M6 index. The note captures company-wide techtalk angles around durable workflow orchestration, workflow-aware Angular architecture, rule-heavy domain safety, AI/document intelligence, and migration/backfill engineering.

## [2026-09-16] Query & Update | AEFS Review risk item audit trail

Fixed work item 1495593 by recording that AEFS Review risk items are saved as nested `actionPlans` on the E.5 checklist row and that the backend already emits `/actionPlans` audit updates through the generic core patch route. Added [[M6 AEFS Review Risk Item Audit Trail]] and linked it from the M6 index to capture the display-layer processor fix.

## [2026-09-16] Query & Update | Expanded AEFS risk item audit display

Updated [[M6 AEFS Review Risk Item Audit Trail]] to record the expanded `Risk Items` display contract: the audit row now renders every present field on each nested risk item object instead of only the count and description summary.

## [2026-09-16] Query & Update | Refined AEFS risk item audit field labels

Updated [[M6 AEFS Review Risk Item Audit Trail]] to record that risk item audit display hides technical fields (`id`, `createdAt`, `type`, `createdFrom`) and resolves `responsible`/`agencyIds` through the project agency lookup so reviewers see agency names instead of raw IDs.

## [2026-09-17] Query & Update | APFS resubmission qaId requirement

- Updated [[M6 APFS Resubmission Monitoring Id]] with the current `qaId` validation/routing behavior in `resubmitApfsMonitoringWorkflow`.

## [2026-09-18] Query & Update | FA setup overdue spawn timeline diagnosis

- Added [[M6 FA Setup Overdue Spawn Timeline Diagnosis]] after inspecting REG Temporal workflow `1005248-000:fa-reporting-auditing-setup:1784613484130`.
- Recorded that repeated `processOverdueTaskSpawn` timeline entries are expected daily signals, while the current worker and Functions tests verify idempotency and no duplicate unlock task creation.
- Added exact fix evidence: worker commit `7a682916`, REG tag `reg.369166-20260626-01`, and cross-workflow test coverage for AEFS, UCSR, Project Covenants, and FA.
- Clarified that Sep 17 or later `processOverdueTaskSpawn` signals can still appear because the timer signals Temporal first; duplicate-spawn evidence requires persisted duplicate task/notification/mail, not signal presence alone.
- Recorded the September 18 cost-reduction change: Functions now preflights the configured trigger/reset date against a one-day UTC window and skips missing due dates before signaling Temporal; focused m6-functions suites passed with 78 tests.

## [2026-09-28] ingest | Receiptify | Bootstrap project wiki

- Summary: Compiled the Receiptify design conversation and repository Draft spec into nine interlinked project pages; no transaction data or secrets ingested.
- Pages: [[02 Wiki/Projects/Receiptify/index|Receiptify index]], [[02 Wiki/Projects/Receiptify/product-scope|Scope]], [[02 Wiki/Projects/Receiptify/architecture|Architecture]], [[02 Wiki/Projects/Receiptify/security-and-access|Security]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/data-and-reporting|Data/reporting]], [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]].
- Evidence: Receiptify conversation 2026-09-27–28; repository docs/spec.md sections 1–16 and AGENTS.md.
- Status: Confirmed conversation decisions with explicit proposed defaults/open questions; overall specification remains Draft; no application implementation claimed.

## [2026-09-28] update | Receiptify | Confirm frontend technology stack

- Summary: User confirmed ReactJS SPA/Vite, Tailwind CSS/shadcn, Biome, React Hook Form/Zod, Zustand and TanStack React Query. Recorded client/server/form state boundaries and updated repository spec/AGENTS.
- Pages: [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]], [[02 Wiki/Projects/Receiptify/architecture|Architecture]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User frontend-stack decision 2026-09-28; docs/spec.md sections 2, 4, 12; AGENTS.md Engineering conventions.
- Status: Frontend stack confirmed; overall spec remains Draft; no dependencies installed or code implemented.

## [2026-09-28] update | Receiptify | Translate project wiki to English

- Summary: Translated all nine Receiptify wiki pages, headings and link aliases into English while retaining filenames, links, decision status and existing log history.
- Pages: [[02 Wiki/Projects/Receiptify/index|Receiptify index]] and its eight indexed topic pages.
- Evidence: User requested English Obsidian content on 2026-09-28; repository AGENTS.md now requires English wiki documentation.
- Status: Documentation translation only; application UI remains Vietnamese; overall specification remains Draft.

## [2026-09-28] update | Receiptify | Confirm tags-only classification and money/date conventions

- Summary: Confirmed VND-only transactions, calendar months in Asia/Ho_Chi_Minh and multiple tags per item. Removed the proposed primary-category model; tag reports overlap and overall totals come from transactions.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]], [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/product-scope|Scope]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User money/date and tags-only decisions 2026-09-28; docs/spec.md sections 2, 3, 5, 6, 9, 16 and AGENTS.md.
- Status: Decisions confirmed; manual non-itemized tagging semantics remain open; overall spec remains Draft.

## [2026-09-28] update | Receiptify | Confirm receipt-total mismatch behavior

- Summary: User accepted confirmation after explicit acknowledgment of unresolved total mismatches. Spending uses the user-confirmed receipt total; item/tag reports remain flagged until reconciled, with no fabricated adjustments. Documented revision-bound backend enforcement and audit evidence.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]], [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]].
- Evidence: User acceptance 2026-09-28; docs/spec.md sections 2, 6, 15, 16 and AGENTS.md.
- Status: Mismatch behavior confirmed; exact rounding tolerance remains open; overall spec remains Draft.

## [2026-09-28] update | Receiptify | Confirm manual-entry save behavior

- Summary: User accepted confirming manual transactions immediately on explicit valid save, without an AI review step. Retention periods, budgets and refunds remain unresolved pending explanation and decisions.
- Pages: [[02 Wiki/Projects/Receiptify/product-scope|Scope]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]].
- Evidence: User manual-entry acceptance 2026-09-28; docs/spec.md sections 2 and 15; AGENTS.md.
- Status: Manual-entry behavior confirmed; overall spec remains Draft.

## [2026-09-28] update | Receiptify | Confirm retention and defer budgets/refunds

- Summary: User chose to keep unconfirmed originals and soft-deleted transactions without automatic expiry and expects daily review. Preserve restorable images; successful-confirmation replacement/cleanup stays unchanged. Budgets and refunds are deferred beyond v1 to focus on reports.
- Pages: [[02 Wiki/Projects/Receiptify/product-scope|Scope]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]], [[02 Wiki/Projects/Receiptify/data-and-reporting|Data]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]].
- Evidence: User retention/scope decisions 2026-09-28; repository docs/spec.md and AGENTS.md.
- Status: Product decisions confirmed; orphan cleanup, audit retention and backup details remain open; overall spec remains Draft.

## [2026-09-28] update | Receiptify | Confirm transaction tags and tag-report presentation

- Summary: User accepted transaction-level tags and overall spending only in monthly summaries, with individual tag amounts and no combined all-tags total. Previously confirmed item tags remain supported; exact cross-level precedence remains open, with double-counting prohibited.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]].
- Evidence: User reporting/tag decision 2026-09-28; docs/spec.md and AGENTS.md.
- Status: Presentation and transaction tagging confirmed; overall spec remains Draft.

## [2026-09-28] update | Receiptify | Confirm item and transaction discount reporting

- Summary: Store printed line discounts and additional transaction vouchers separately; show before-discount, total-discount and after-discount amounts. Do not allocate vouchers to items or subtract aggregate discount summaries twice. Preserve fees/taxes and mismatch evidence separately.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]], [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User discount-model acceptance 2026-09-28; docs/spec.md sections 2, 5, 6, 13, 15, 16 and AGENTS.md.
- Status: Discount model confirmed; same-tag cross-level aggregation and rounding remain open; overall spec remains Draft.

## [2026-09-28] update | Receiptify | Defer storage growth and backup as technical debt

- Summary: User deferred concern 3 (storage growth management) and concern 6 (database/image backup and restore), with solutions to be chosen later. Recorded risks and revisit criteria; existing retention, safe image replacement, basic quota errors and authorization remain required.
- Pages: [[02 Wiki/Projects/Receiptify/technical-debt|Technical debt]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User deferral 2026-09-28; repository docs/tech-debt.md, docs/spec.md and AGENTS.md.
- Status: TD-001/TD-002 explicitly deferred; no solution or verified backup claimed; overall spec remains Draft.

## [2026-09-28] update | Receiptify | Confirm Discord retention and mandatory security verification

- Summary: Family receipt messages remain in Discord and the app must not delete them. User confirmed direct API/RLS/Storage authorization tests, including group Admin denial on the other person's private data, are required in v1. Real slash-command message/image archival remains an integration check.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]], [[02 Wiki/Projects/Receiptify/security-and-access|Security]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]].
- Evidence: User decisions on concerns 4 and 5, 2026-09-28; docs/spec.md and AGENTS.md.
- Status: Retention/security requirements confirmed; no executed security tests or validated Discord integration claimed; overall spec remains Draft.

## [2026-09-28] update | Receiptify | Draft implementation plan and task breakdown

- Summary: Applied the requested planning-and-task-breakdown skill to produce tasks/plan.md and tasks/todo.md with 39 small dependency-ordered tasks and 13 checkpoints. Prioritized authorization, accounting, manual flows, then receipts/Discord; documented live prerequisites and deferred operational debt.
- Pages: [[02 Wiki/Projects/Receiptify/implementation-plan|Implementation plan]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User planning request 2026-09-28; repository tasks/plan.md, tasks/todo.md, docs/spec.md and AGENTS.md.
- Status: Draft plan/task review artifacts only; no application code, dependencies, migrations or live configuration changed.

## [2026-09-28] update | Receiptify | Autonomous local implementation and verification

- Summary: Implemented the React/Supabase app, protected manual/report flows, private image review/compression, durable receipt jobs and Discord/Gemini handler code. User clarified market transaction tags plus receipt item tags; updated contracts and regression tests. Recorded actual local evidence and live provider gates without claiming deployment or Gemini accuracy.
- Pages: [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]], [[02 Wiki/Projects/Receiptify/implementation-plan|Plan]], [[02 Wiki/Projects/Receiptify/architecture|Architecture]], [[02 Wiki/Projects/Receiptify/data-and-reporting|Data]], [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]], [[02 Wiki/Projects/Receiptify/security-and-access|Security]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]], [[02 Wiki/Projects/Receiptify/open-questions|Remaining gates]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User auto/clarification 2026-09-28; repository source/migrations, test outputs, docs/verification/release.md, tasks/todo.md and docs/setup.md.
- Status: Local implementation verified with unit/PostgreSQL/Deno/API/Storage/Chrome checks. Live Google/Gemini/Discord/scheduler/deployment remain pending; Git init rejected by automatic approval review, no commits created. Deferred operational debt remains deferred.

## [2026-09-28] lint | Receiptify | Final status and link consistency

- Summary: Verified all twelve project wiki pages are indexed with no broken internal links; clarified previously Draft decision/scope status after user-authorized implementation. Recorded clean install and registry signature/attestation audit without asserting blanket security.
- Pages: [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/product-scope|Scope]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Current repository docs/verification/release.md, automated wiki link check, npm ci and npm audit signatures outputs, 2026-09-28.
- Status: Documentation consistency verified; external live gates and Git approval remain pending.

## [2026-09-28] update | Receiptify | Original-image durability and local Docker limitation

- Summary: Added migration 0012 and worker integration to persist original metadata before Discord archive creation, avoiding CDN dependency after archive failure. PostgreSQL regression and Deno checks passed; local migration application timed out and bounded Docker checks confirmed connection unavailability.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]].
- Evidence: Repository migration 0012, worker source, tests/database/access.test.ts and docs/verification/release.md; local command outputs 2026-09-28.
- Status: Source verified locally in PostgreSQL harness; actual Docker application of 0012 pending. Prior API/Storage/Chrome results remain recorded through 0011; no live provider or deployment success claimed.

## [2026-09-28] update | Receiptify | English application and ready local development

- Summary: Changed application/system/Discord copy to English while preserving printed/user facts, VND and Vietnam dates. Added repeatable local startup with real guarded Auth/RLS, two synthetic accounts and household/private sample data; no hosted seeding or auth bypass. Local migrations 0012/0013 applied after Docker recovered.
- Pages: [[02 Wiki/Projects/Receiptify/local-development|Local development]], [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]], [[02 Wiki/Projects/Receiptify/security-and-access|Security]], [[02 Wiki/Projects/Receiptify/implementation-status|Status]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User request 2026-09-28; repository local startup/guard, migration 0013, docs/spec.md, README/setup and unit/PostgreSQL/browser/build outputs.
- Status: English app running locally at 127.0.0.1:5173; 22 unit and 21 PostgreSQL tests passed, local sign-in/privacy and English browser flows verified, mobile header overflow fixed. AI/Discord live configuration remains pending and receipt upload disabled.

## [2026-09-28] ingest | Receiptify | Database reference, main flows and sample persistence

- Summary: Created repository table/column/permission reference for all 13 app-owned tables, flow-to-table/RPC diagrams and sample-data persistence guide; added retrospective JSONB design record. Verified schema metadata, Docker DB/Storage volumes and synthetic fixture counts through read-only checks; no schema or records changed.
- Pages: [[02 Wiki/Projects/Receiptify/database-schema|Database schema]], [[02 Wiki/Projects/Receiptify/database-flows|Database flows]], [[02 Wiki/Projects/Receiptify/local-development|Sample persistence]], [[02 Wiki/Projects/Receiptify/data-and-reporting|Accounting]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User documentation request 2026-09-28; docs/database.md, docs/main-flows.md, docs/local-data.md, docs/decisions/002-transaction-jsonb.md; migrations 0001–0013 and read-only local inspections.
- Status: Documentation grounded in implemented schema; source/sample distinctions and JSON item/tag storage explicit. Internal document links/table coverage checked; live provider gates unchanged.

## [2026-09-28] update | Receiptify | Real local integrations and key setup

- Summary: Added separate dev:real mode for production Google/upload flows without sample seeding; documented key acquisition, OAuth callbacks, trusted provisioning, Edge secrets, hosted Vault/Cron and Docker/manual dispatch. Retained handler authentication with modern-token-compatible gateway configuration.
- Pages: [[02 Wiki/Projects/Receiptify/real-integration-setup|Real setup]], [[02 Wiki/Projects/Receiptify/local-development|Local development]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User request 2026-09-28; repository docs/real-development.md, docs/spec.md, startup/config scripts and tests, supabase/config.toml; official provider docs.
- Status: Three config tests, 22 unit/component tests, three Deno runtime tests and build/types/Biome passed. Credentials and live Google/Gemini/Discord/Cron remain pending; no deployment or real-account provisioning performed.

## [2026-09-28] update | Receiptify | Clean full local real-flow configuration

- Summary: User selected all app-owned services local, explicitly authorized old local data deletion and supplied two Google identities/roles. Configured server-only Google credentials, local public env, no SQL/sample seeding and one-command functions/frontend/serial queue dispatch. Trusted provisioning checks only operator allowlisted confirmed/verified Google identities; real identity values excluded from wiki.
- Pages: [[02 Wiki/Projects/Receiptify/local-development|Local development]], [[02 Wiki/Projects/Receiptify/real-integration-setup|Main flow]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User local-main-flow/role replies 2026-09-28; repository spec, config, real-local/local-runtime scripts and provision-real.sql; actual local Auth/authorize/served-env checks and zero counts; isolated PostgreSQL/unit/config/build outputs.
- Status: Running locally at 127.0.0.1:5173. Six config/runtime, 22 unit/component and 22 isolated PostgreSQL tests plus build/types/Biome passed. Google Console callback/login and actual Gemini/Discord receipt checks remain pending; no hosted data or external deployment touched.

## [2026-09-28] query | Receiptify | Gemini unavailable diagnosis

- Summary: User web upload reached a queued extraction failure. Metadata check passed; same-schema synthetic request reproduced provider HTTP 503 high demand. Existing bounded queue retry/backoff explained; no model/config changes or personal-receipt resend.
- Pages: [[02 Wiki/Projects/Receiptify/real-integration-setup|Real setup]].
- Evidence: User report; sanitized model metadata/schema diagnostic and read-only job status; Gemini adapter, migration 0004 and official troubleshooting docs.
- Status: Provider overload reproduced; extraction completion still pending. Generic adapter error can hide other causes; no automatic paid fallback introduced.

## [2026-09-28] update | Receiptify | Safe local logs and detailed private errors

- Summary: Added classified Gemini diagnostics, correlated worker/stage events, allowlisted local log viewer/forwarding and additive private failure history/latest snapshot. Never persist raw provider text, receipt details or secrets in diagnostics; existing bounded retry policy unchanged.
- Pages: [[02 Wiki/Projects/Receiptify/real-integration-setup|Logs and diagnostics]], [[02 Wiki/Projects/Receiptify/database-schema|Database schema]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User log/error persistence request; migration 0014, diagnostic adapter/worker, local log filter, docs/local-logs.md; tests and read-only local migration/privilege checks.
- Status: Local migration applied with data retained. 24 unit, 23 isolated PostgreSQL, seven Node and four Deno tests plus build/types/Biome passed. New diagnostics appear on future failures; old errors cannot be reconstructed. No receipt resend, provider/billing change or external deployment performed.

## [2026-09-28] query | Receiptify | HTTP 400 investigation and Prepay blocker

- Summary: Investigated reported INVALID_ARGUMENT without resending personal receipt. Text-only minimal/full schema probes remained 503; synthetic blank-image probe returned 402 depleted Prepay credits. Original 400 cause remains unconfirmed; owner must verify a Free-tier key/project before further requests.
- Pages: [[02 Wiki/Projects/Receiptify/real-integration-setup|Provider diagnostics]].
- Evidence: User sanitized log, image metadata-only query, bounded synthetic probes and official Gemini billing docs, 2026-09-28.
- Status: No source/model/key/billing changes, personal-image resend or paid fallback. Further probes stopped to preserve free-only intent.

## [2026-09-28] update | Receiptify | Persistent sessions and explicit retry UX

- Summary: User approved both fixes. Added same-origin server PKCE/sealed HttpOnly remembered sessions, RAM-only access callback, CSRF/cache/logout guards and visible queued/running/backoff/failed controls with next-time/attempts. Local migration/callback restart retained existing data; no billing/model changes.
- Pages: [[02 Wiki/Projects/Receiptify/sessions-and-retry|Sessions and retry]], [[02 Wiki/Projects/Receiptify/security-and-access|Security]], [[02 Wiki/Projects/Receiptify/local-development|Local setup]], [[02 Wiki/Projects/Receiptify/architecture|Architecture]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User both-features approval; repository spec/ADR-003/session guide, code/migration 0015; 35 unit/server, 24 isolated PostgreSQL, seven Node and isolated Chrome checks; actual local endpoint/config/count and production secret-absence checks.
- Status: Local verified; verification runner stopped for user-owned restart/sign-in. Hosted session setup/deploy and interactive new Google flow remain pending. No credentials/financial records in wiki, no sample DB rows or personal-receipt resend.

## [2026-09-29] update | Receiptify | Managed merchant, branch and tag specification

- Summary: Drafted the user-selected managed catalog model: existing-only tag and merchant autocomplete, optional merchant-scoped branches, canonical AEON grouping with separate branch identity, preserved printed merchant evidence, catalog-constrained Gemini suggestions and a packaged Markdown extraction prompt. Current local transaction test data may be discarded during a later approved implementation; no reset or code change occurred.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Conversation 2026-09-29; `docs/spec.md` sections 3, 5–6, 9 and 13–16.
- Status: Draft specification awaiting human review. Planning, tasks, schema/application implementation and local data reset are not yet authorized by this phase.

## [2026-09-29] update | Receiptify | AI catalog candidates and learned aliases

- Summary: Refined the draft catalog specification after user clarification. Gemini may propose new merchants, full printed branches and tags as pending values with visible AI provenance; user confirmation activates selected candidates. Explicit corrections learn workspace aliases so future extraction reuses canonical values without editing the Markdown prompt. Inline user creation uses Save validation, while rename/merge/deactivate preserves receipt evidence and report consistency.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]].
- Evidence: Conversation 2026-09-29; `docs/spec.md` sections 3, 5–6 and 13–16.
- Status: Product questions resolved in the draft; written specification still awaits final human approval before planning or implementation.

## [2026-09-29] update | Receiptify | Managed catalog plan and system design

- Summary: Recorded approval of the managed merchant/branch/tag specification and produced proposed T40–T55 across safe foundation, human catalog flows, AI catalog flows, lifecycle/reporting and verification/documentation. Added the hybrid system design: financial/item facts remain JSONB while canonical catalogs, branches, aliases and tag assignments become relational; stable Gemini instructions move to packaged Markdown with bounded workspace context.
- Pages: [[02 Wiki/Projects/Receiptify/catalog-system-design|Managed catalog system design]], [[02 Wiki/Projects/Receiptify/implementation-plan|Implementation plan]], [[02 Wiki/Projects/Receiptify/decisions|Decisions]], [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/open-questions|Open questions]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: User specification approval and planning request 2026-09-29; repository `docs/catalog-system-design.md`, ADR-004, `tasks/plan.md` and `tasks/todo.md`.
- Status: Product specification approved; implementation plan and ADR-004 remain proposed pending human review. No schema/application/prompt implementation or local-data reset performed.

## [2026-09-29] update | Receiptify | Managed catalog core implementation

- Summary: Implemented workspace-scoped merchant/branch/tag catalogs, relational assignments, dependent and multi-value autocomplete, packaged Markdown Gemini instructions, receipt-scoped AI pending values, confirmation activation, user-confirmed aliases and branch-aware reporting. Applied migrations 0016–0019 to loopback and executed the approved guarded local test-data reset while retaining workspace/access records.
- Pages: [[02 Wiki/Projects/Receiptify/catalog-system-design|Managed catalog system design]], [[02 Wiki/Projects/Receiptify/implementation-plan|Implementation plan]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Repository migrations 0016–0019, source/tests and docs; 41 unit/component, 29 isolated PostgreSQL, 10 local config/reset and four Deno tests plus type/lint/format/build/worker checks. Browser compression passed; four authenticated journeys were blocked by disabled local email login.
- Status: Core locally verified. Catalog management/merge UI and authenticated E2E remain incomplete; no hosted reset/deployment, live provider call, paid usage or Git commit occurred.

## [2026-09-29] update | Receiptify | Extraction-worker boot repair

- Summary: Reproduced dispatcher failure as extraction-worker 503 with cleanup 200. Filtered runtime evidence identified unsupported Markdown text import attributes. Switched to Supabase static_files plus Deno filesystem loading, added a bundling regression test and made dispatcher warnings name the failing handler.
- Pages: [[02 Wiki/Projects/Receiptify/catalog-system-design|Managed catalog system design]], [[02 Wiki/Projects/Receiptify/real-integration-setup|Real integration setup]].
- Evidence: Loopback handler probe before 503/200 and after 200/200; filtered Edge runtime boot log; repository prompt/config/local-runtime tests, 2026-09-29.
- Status: Root cause fixed and original reproduction green. No receipt/Gemini request, hosted deployment, secret output or user-data mutation occurred.

## [2026-09-29] update | Receiptify | Detailed item tags and promotion extraction

- Summary: Strengthened the packaged Gemini instruction to suggest evidenced broad and specific item tags and to interpret attached original-price/reduction promotion rows without double-discounting an already-net item amount.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]].
- Evidence: User receipt-extraction correction 2026-09-29; `docs/spec.md` section 6; `supabase/functions/extraction-worker/receipt-extraction.md`; prompt, adapter, extraction and accounting regression tests.
- Status: Confirmed behavior and locally verified prompt contract. Live Gemini accuracy on representative receipts remains pending; no receipt facts or images were stored in the wiki.

## [2026-09-30] Query & Update | M6 migrated FMA reassessment snapshot gap

- Summary: Confirmed that `fm-reassessment` is the canonical `createdFrom` marker and that the current migration tooling cannot safely bulk-create missing annual `core/fma` reassessment snapshots. Documented the distinction between workflow start, existing-record publish repair, frontend lazy creation, and the unsafe breadth of the older per-project initiation service.
- Pages: [[02 Wiki/Projects/M6/M6 FM Reassessment Migrated Publish Backfill Plan|FM Reassessment migrated publish backfill]], [[02 Wiki/Projects/M6/index|M6 index]].
- Evidence: `initiateFmReassessment.js`, migrated `startFmReassessmentWorkflow`, Temporal `fm-reassessment.ts`, migrated publish backfill query, and Angular `FmReassessmentService`, reviewed 2026-09-30.
- Status: Analysis only. No Cosmos records, workflows, or repository source files were changed; a dry-run-first idempotent migration creator remains to be implemented if requested.

## [2026-09-30] Query & Update | Remove FM Reassessment cross-rating backfill

- Summary: Changed lazy `core/fma` reassessment creation so a user edit creates only the edited Overall Entity or Project FM Risk Rating field. The sibling rating is no longer copied from the non-reassessment source into the root record, `publish`, or `confirmedReassessment`; the previous source value is retained only for the edited field when present.
- Pages: [[02 Wiki/Projects/M6/M6 FM Reassessment Confirm Button State|FM Reassessment Confirm Button State]], [[02 Wiki/Projects/M6/index|M6 index]].
- Evidence: `FmReassessmentService.buildFmaReassessmentRecord` and focused regression spec, 2026-09-30.
- Status: Implemented locally in `m6`. Focused 11/11 tests, full Angular 2015 passed with 17 skipped, targeted ESLint, and diff check passed. Existing user change in `environment.development.ts` was preserved; no commit or data mutation was performed.

## [2026-09-30] Query & Update | FM Reassessment cross-rating PR

- Summary: Committed and pushed the FM Reassessment cross-rating backfill fix, then opened Azure DevOps PR 105125 into `dev` with a Markdown description and validation evidence.
- Pages: [[02 Wiki/Projects/M6/M6 FM Reassessment Confirm Button State|FM Reassessment Confirm Button State]].
- Evidence: `m6` commit `ab66decc`, branch `fix/fm-reassessment-rating-backfill`, PR 105125.
- Status: PR active. The user-owned local `environment.development.ts` change remains uncommitted and is excluded from the PR.

## [2026-10-01] Query & Update | Entity FM Risk Rating fallback audit

- Summary: Confirmed the Entity FM Risk Rating create path falls back to the newest non-reassessment `core/agency type=fma` row for the same project and agency. Identified that the prior existing-reassessment check can select a row from another reporting year when Show All is enabled because rows are queried without year and collapsed by `agencyId` only.
- Pages: [[02 Wiki/Projects/M6/M6 FM Reassessment Confirm Button State|FM Reassessment Confirm Button State]].
- Evidence: `FmReassessmentService.upsertFMAAgencyReassessment`, `createAgencyReassessmentRecord`, `buildFmReassessmentFilter`, and shared `arrayToObject`, reviewed 2026-10-01.
- Status: Analysis only; no repository code, Cosmos data, workflow, commit, or PR was changed.

## [2026-10-01] Query & Update | Remove Entity FM Risk Rating fallback

- Summary: Removed the non-reassessment agency lookup and data copy from missing Entity FM Risk Rating creation. New rows now contain only current project/agency/year identity, the user-entered draft rating, empty `publish`, and an unconfirmed flag; existing reassessment rows still use PATCH.
- Pages: [[02 Wiki/Projects/M6/M6 FM Reassessment Confirm Button State|FM Reassessment Confirm Button State]].
- Evidence: `m6` commit `a368b91d`; Azure DevOps PR 105223 into `dev`; focused 11/11 and full Angular 2015 passed with 17 skipped, plus targeted ESLint and diff check.
- Status: Implemented and pushed. The distinct cross-year existing-record selection risk remains documented and out of scope. The user-owned local `environment.development.ts` change remains uncommitted and excluded.

## [2026-10-01] update | Receiptify | Transaction journal month filter

- Summary: Fixed Transactions/Trash, Purchased items and By tag so the selected report month filters `occurred_on` before deriving visible rows; October 2026 no longer includes September 2026 data.
- Pages: [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Conversation 2026-10-01; `src/features/transactions/list.tsx`, `src/app/app.tsx`, component regression and `docs/verification/release.md`.
- Status: Locally verified by three failing-before-fixed component regressions, TypeScript, Biome, 46 unit/component tests and production build. Authenticated browser replay remains unperformed to protect the clean real-local stack from fixture-generating E2E commands.

## [2026-10-01] Query & Update | APFS/AEFS setup-required agency visibility diagnosis

- Summary: Confirmed that migrated projects intentionally bypass APFS/AEFS setup required flags when an agency has monitoring records. Also recorded APFS's separate fail-open `apfsRequired !== false` behavior for missing or unset flags.
- Pages: [[02 Wiki/Projects/M6/M6 APFS AEFS Monitoring Display Source|APFS/AEFS Monitoring Display Source]], [[02 Wiki/Projects/M6/index|M6 index]].
- Evidence: Focused failing Angular probes for APFS and AEFS, source inspection, agency matching/load path, and Git history for task `#1505737`, 2026-10-01.
- Status: Diagnosis only. Temporary probes were removed; original APFS 37/37 and AEFS 30/30 focused suites pass. No source fix or data mutation was performed.

## [2026-10-01] Query & Update | Enforce APFS/AEFS setup-required agency visibility

- Summary: Temporarily disabled the migrated-project agency visibility override in both monitoring lists. APFS and AEFS now require the corresponding Financial Accounting Setup flag to be explicitly `true`, in addition to a matching monitoring record.
- Pages: [[02 Wiki/Projects/M6/M6 APFS AEFS Monitoring Display Source|APFS/AEFS Monitoring Display Source]], [[02 Wiki/Projects/M6/index|M6 index]].
- Evidence: Regression tests failed first under the migrated override, then passed after the strict filters; APFS 38/38, AEFS 31/31, targeted ESLint, Prettier check, Angular production build, and diff check passed on 2026-10-01.
- Status: Implemented locally in `m6`; other migrated-record display-source behavior was preserved. Existing user change in `environment.development.ts` was untouched. No commit or data mutation was performed.

## [2026-10-01] Query & Update | APFS/AEFS setup-required visibility PR

- Summary: Isolated the strict APFS/AEFS setup-required agency filtering change onto a clean branch from `origin/dev`, committed it, pushed it, and opened Azure DevOps PR 105194 into `dev` with a Markdown description.
- Pages: [[02 Wiki/Projects/M6/M6 APFS AEFS Monitoring Display Source|APFS/AEFS Monitoring Display Source]].
- Evidence: Branch `fix/apfs-aefs-required-agencies`, commit `119c9fa1`, PR 105194; APFS 38/38, AEFS 31/31, targeted ESLint, Prettier and Angular production build passed.
- Status: PR active with merge status succeeded. The original FM Reassessment checkout retains only its pre-existing `environment.development.ts` modification; the PR worktree remains available for review follow-ups.

## [2026-10-01] Query & Update | AEFS Documents Upload Temporal replay patch

- Summary: Diagnosed TMPRL1100 as an unversioned `documents-upload + complete` AEFS handler added by commit `8fac8ca`. Added a narrowly-scoped `patched('aefs-documents-upload-complete-handler-v1')` guard so histories without the marker retain the legacy `getFmTeamMemberIdByProjectNumber` command sequence while new executions keep the monitoring upsert and due-date behavior.
- Pages: [[02 Wiki/Projects/M6/M6 AEFS Documents Upload Temporal Replay Patch|AEFS Documents Upload Temporal Replay Patch]], [[02 Wiki/Projects/M6/index|M6 index]].
- Evidence: Git history and focused red-green regression on `aefs` workflow callback, 2026-10-01.
- Status: Implemented locally in `sovops-m6-default`; focused 19/19 tests and TypeScript production build passed. Actual production history replay remains pending because the reported history artifact was not available locally. No commit or deployment was performed.

## [2026-10-01] Query & Update | Recovery path for stuck AEFS Workflow Task failure

- Summary: Clarified that a 22 September `WorkflowTaskFailed` nondeterminism event normally leaves the execution Open/Running and automatically retrying. The safe first recovery is to deploy the compatible patched worker on the same namespace/task queue and verify a later `WorkflowTaskCompleted`, not to reset or terminate. Documented separate escalation for execution-level Failed status and dry-run reset.
- Pages: [[02 Wiki/Projects/M6/M6 AEFS Documents Upload Temporal Replay Patch|AEFS Documents Upload Temporal Replay Patch]].
- Evidence: Temporal task-failure semantics; `sovops-m6-default/platform/entrypoint.ts` default queue; `m6-functions/src/utils/internal/workflowUtil.js` reset status guard and nondeterminism cancellation note, reviewed 2026-10-01.
- Status: Operational guidance only. No Temporal execution, Cosmos record, deployment, or repository source file was changed.

## [2026-10-05] Query & Update | AEFS Temporal replay compatibility PR

- Summary: Isolated the AEFS Documents Upload replay compatibility fix onto `fix/aefs-documents-upload-replay`, committed and pushed it, and opened Azure DevOps PR 105647 into `dev` with a Markdown root-cause, validation, and recovery description.
- Pages: [[02 Wiki/Projects/M6/M6 AEFS Documents Upload Temporal Replay Patch|AEFS Documents Upload Temporal Replay Patch]].
- Evidence: Commit `dfef6c35`; PR 105647; focused 19/19 AEFS workflow tests; TypeScript production build; previous workflow suite 160 passed with 6 skipped.
- Status: PR active with merge status succeeded. Existing unstaged changes in `create-apfs-aefs-monitoring.ts` and its unit test were preserved and excluded from the commit and PR.

## [2026-10-06] Query & Update | Applying workflow code changes to running Temporal executions

- Summary: Documented that M6 running executions replay on the currently deployed worker at their next Workflow Task, so ordinary rollout requires deterministic compatibility rather than a separate hot-update operation. Distinguished replay-safe changes, `patched()` command-sequence migrations, Signal/Update or Continue-As-New for future rule changes, and separate idempotent repair for already-completed business effects.
- Pages: [[02 Wiki/Projects/M6/M6 Temporal Running Workflow Code Changes|Temporal Running Workflow Code Changes]], [[02 Wiki/Projects/M6/index|M6 index]].
- Evidence: M6 Temporal skill and worker layout; current source patch usage; official Temporal workflow-definition, task replay, TypeScript patching, and message-passing documentation reviewed 2026-10-06.
- Status: Guidance only. No repository source, Temporal execution, Cosmos record, or deployment was changed.

## [2026-10-06] Query & Update | Post-deployment recovery of already-stuck AEFS executions

- Summary: Recorded the exact recovery path after deploying the AEFS patch: Running/Open executions retry their failed Workflow Task, replay without the absent marker, emit the legacy actor lookup and continue on the same Run. Clarified that rejected commands did not schedule the new upsert, that historical `actualSubmissionDate` may require separate repair, and that `taskReplyUpdate` acceptance/Cosmos state must be checked before resubmission.
- Pages: [[02 Wiki/Projects/M6/M6 AEFS Documents Upload Temporal Replay Patch|AEFS Documents Upload Temporal Replay Patch]].
- Evidence: Current `aefs` patch placement, definition-driven `taskReplyUpdate`, V2 update caller, and official Temporal Task/Event History/Update semantics reviewed 2026-10-06.
- Status: Guidance only. No Temporal execution, Cosmos record, repository source, or deployment was changed.

## [2026-10-01] Query & Update | APFS/AEFS timestamped workflow identity

- Summary: Standardized new APFS and AEFS workflow IDs as `{projectNumber}:{type}:{monitoringId}:{timestamp}` across V2 starts, annual/legacy/backfill monitoring starts, and FA-setup child workflows. Added a deterministic Temporal patch branch so old parent histories replay their original child IDs.
- Pages: [[02 Wiki/Projects/M6/M6 APFS AEFS Workflow ID Pattern|APFS/AEFS Workflow ID Pattern]], [[02 Wiki/Projects/M6/index|M6 index]].
- Evidence: Shared Functions workflow-ID builder, V2 wait and non-wait paths, monitoring service, child workflow patch marker, and focused red-green tests on 2026-10-01.
- Status: Implemented locally in `m6-functions` and `sovops-m6-default`; no commit, deployment, Cosmos mutation, or Temporal execution was performed.

## [2026-10-05] Query & Update | APFS/AEFS workflow ID pull requests

- Summary: Isolated the timestamped APFS/AEFS workflow ID change onto clean branches from each repository's latest `origin/dev`, committed and pushed both branches, and opened coordinated Azure DevOps pull requests into `dev`.
- Pages: [[02 Wiki/Projects/M6/M6 APFS AEFS Workflow ID Pattern|APFS/AEFS Workflow ID Pattern]], [[02 Wiki/Projects/M6/index|M6 index]].
- Evidence: `m6-functions` commit `60e89a4e` and PR 105575; `sovops-m6-default` commit `2cd04f33` and PR 105574. Both PR merge statuses were `succeeded` when verified.
- Status: PRs active. Original checkout changes, including unrelated AEFS replay work, were preserved and excluded from these PRs.

## [2026-10-05] Query & Update | DEV APFS restart skipped after termination

- Summary: Confirmed the local Utils E2E shell was targeting deployed DEV with the normal Start APFS/AEFS Workflow tool. Its raw response reused the pre-timestamp workflow ID and returned `skipped: already-started`, while Temporal Cloud showed that exact execution as terminated.
- Pages: [[02 Wiki/Projects/M6/M6 APFS AEFS Workflow ID Pattern|APFS/AEFS Workflow ID Pattern]].
- Evidence: Visible Utils environment/tool selection and raw response; Temporal Cloud exact-ID query; Azure DevOps PR 105575 still active; `origin/dev` still constructs the stable ID and the normal starter uses `REJECT_DUPLICATE`.
- Status: Root cause confirmed. Merge and deploy Functions PR 105575 before retesting the normal DEV utility; no workflow, data, code, or PR state was changed during diagnosis.

## [2026-10-01] update | Receiptify | Static SPA browser sessions

- Summary: Superseded the HttpOnly cookie/session backend with Supabase browser PKCE persistence so Receiptify can deploy as a static Vercel SPA; documented the accepted XSS/shared-device tradeoff and preserved backend authorization boundaries.
- Pages: [[02 Wiki/Projects/Receiptify/sessions-and-retry|Sessions and retry UX]], [[02 Wiki/Projects/Receiptify/architecture|Architecture]], [[02 Wiki/Projects/Receiptify/security-and-access|Security and access]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Conversation 2026-10-01; repository ADR-005, Supabase client/auth migration, `vercel.json`, failing-before-fixed regressions, 41 tests, 12 local config tests, production build and isolated Chrome PKCE/reload/global-logout flow.
- Status: Confirmed decision and locally verified implementation; Vercel deployment, delivered headers/deep links and real hosted Google OAuth remain pending.

## [2026-10-01] lint | Receiptify | Static session consistency

- Summary: Removed stale local-development claims about HttpOnly cookies, memory-only sample sessions and an app callback; verified every Receiptify page is indexed and all project wikilinks resolve.
- Pages: [[02 Wiki/Projects/Receiptify/local-development|Local development]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Repository ADR-005 and session implementation; Receiptify wiki index/link lint on 2026-10-01.
- Status: Confirmed documentation correction; live Vercel and Google verification remain pending.

## [2026-10-01] update | Receiptify | Discord ingress diagnostics

- Summary: Added privacy-safe structured failure stages and correlation references after live `/receipt` remained opaque despite successful `/link` and valid route/actor queries.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]].
- Evidence: Conversation 2026-10-01; `discord-receipt`, shared diagnostic regression, Deno check/lint, 43 tests and production build.
- Status: Locally verified instrumentation and source published on `main`; live reference lookup and root-cause diagnosis remain pending.

## [2026-10-01] update | Receiptify | Discord ephemeral attachment path

- Summary: Used the first safe ingress reference to isolate Discord slash-command `/ephemeral-attachments/`; extended the SSRF allowlist to that exact Discord CDN path family while retaining protocol/host/credential/port and lookalike-path rejection.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]].
- Evidence: Live `validate_attachment` / `attachment_url_invalid` event; failing-before-fixed URL regression; Deno check/lint; 43 tests and production build.
- Status: Locally verified fix; Edge Function deployment and live `/receipt` retry remain pending.

## [2026-10-03] query | Receiptify | Hosted receipt confirmation branch alias conflict

- Summary: Diagnosed repeated hosted `receipt-confirm` HTTP 400 responses as `branch_alias_conflict`: the confirmation trigger learns a merchant-level printed label as a branch alias and conflicts when another branch uses the same printed merchant.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Conversation 2026-10-03; three hosted Edge invocations; read-only production conflict query; `supabase/migrations/0018_catalog_alias_learning.sql`.
- Status: Diagnosis only. No receipt/catalog mutation, source fix or deployment was performed.

## [2026-10-03] update | Receiptify | Receipt confirmation alias scope fix

- Summary: Added migration 0021 so merchant-level printed labels remain merchant-scoped across branches, removed redundant legacy branch mappings, and added a failing-before-fixed two-branch publication regression.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Conversation 2026-10-03; `0021_catalog_alias_scope.sql`; regression through import/extraction/publication RPCs; access tests 24/24, full database tests 31/31, project tests 43/43, TypeScript, Biome and production build.
- Status: Locally verified implementation; hosted migration/deployment and live receipt confirmation remain pending.

## [2026-10-04] query | Receiptify | Cross-draft pending catalog persistence failure

- Summary: Diagnosed a hosted extraction job that exhausted five attempts as deterministic `catalog_value_unavailable`: concurrent receipt drafts cannot reuse the same pending merchant, branch or tag because catalog provenance currently has a single source transaction.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Conversation 2026-10-04; private extraction error history; five structured `DEBUG-persist-reason-a83d` events with Postgres `P0001`; read-only pending-catalog counts.
- Status: Diagnosis only. No retry reset, catalog/data mutation, schema fix or receipt-content inspection was performed.

## [2026-10-04] update | Receiptify | Shared pending catalog persistence fix

- Summary: Added migration 0022 so concurrent drafts reuse one normalized pending merchant, branch or tag while the first source remains provenance; authorized human writes can activate the shared candidate.
- Pages: [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]], [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]], [[02 Wiki/Projects/Receiptify/index|Index]].
- Evidence: Conversation 2026-10-04; failing-before-fixed `catalog_value_unavailable` regression through import/extraction/publication RPCs; access tests 25/25, database tests 32/32, project tests 43/43, TypeScript, Biome and production build.
- Status: Locally verified implementation. Hosted migration deployment and resetting the exhausted live job remain pending.

## [2026-10-03] update | Receiptify | AEON weighted-item promotion extraction

- Summary: Clarified that AEON promotion rows such as `@110,000 -32,000` are per-unit facts for weighted items, while persisted gross and discount remain whole-line amounts; the already-discounted printed line total must not be discounted again.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]].
- Evidence: Conversation 2026-10-03; `supabase/functions/extraction-worker/receipt-extraction.md`; failing-before-fixed packaged-prompt regression for quantity 0.624 and net 48,672.
- Status: Confirmed accounting interpretation and locally verified prompt update; representative live Gemini re-extraction remains pending.

## [2026-10-04] update | Receiptify | AEON net-line promotion interpretation

- Summary: Generalized AEON extraction so a main item-row total with an attached promotion is treated as already-discounted net; promotion annotations reconstruct whole-line gross and discount without a second deduction.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]].
- Evidence: Conversation 2026-10-04; packaged extraction instruction and failing-before-fixed prompt regression.
- Status: Confirmed accounting interpretation and locally verified prompt update; live Gemini re-extraction remains pending.

## [2026-10-04] update | Receiptify | Grocery tag hierarchy

- Summary: Clarified receipt tagging as a supported broad-to-specific hierarchy, including meat subtype/product levels and correct fruit classification; apple and jackfruit must not be mislabeled as vegetables.
- Pages: [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]].
- Evidence: Conversation 2026-10-04; packaged extraction instruction and failing-before-fixed prompt regression.
- Status: Confirmed extraction behavior and locally verified prompt update; live Gemini accuracy remains pending.
## [2026-10-05] Query & Update | Clarified APFS/AEFS utility initial stages

- Documented that the normal monitoring-ID utility starts APFS at Reminder Letter Review when no `startStage` override is supplied, while AEFS starts at Documents Upload.
- Distinguished the normal APFS path from migration/backfill paths that explicitly use `startStage: documents-upload`.
- Updated [[02 Wiki/Projects/M6/M6 APFS AEFS Workflow Start Utility]] and the [[02 Wiki/Projects/M6/index|M6 index]].

## [2026-10-05] Query & Update | Added APFS start-stage checkbox

- Added an APFS-only **Start at Documents Upload** checkbox to the normal monitoring workflow utility; cleared selects Reminder Letter Review, while AEFS remains fixed at Documents Upload.
- Documented request validation and propagation through the Functions handler and shared monitoring starter into the Temporal workflow input.
- Updated [[02 Wiki/Projects/M6/M6 APFS AEFS Workflow Start Utility]].
- Published commit `fa71810a` in m6-functions PR 105570 targeting `dev`.

## [2026-10-05] Query & Update | Diagnosed AEFS FY2025 timeliness

- Confirmed on DEV that project `E-054364-001` FY2025 is due `31-Mar-2026` and was actually submitted `21-May-2026`, producing `1.7` months delayed and `Late (<=6 months)`.
- Traced the display to the shared APFS/AEFS timeliness and calendar-month-delay helpers and confirmed the AEFS twelve-month due-date rule.
- Updated [[02 Wiki/Projects/M6/M6 APFS AEFS Monitoring Due Dates]].

## [2026-10-05] Query & Update | Ticket 1509799 production diagnosis

Recorded verified DEV/production data differences and Temporal history evidence; documented unresolved root cause and required Alice-session API trace. Linked note in the M6 index.

## [2026-10-05] Query & Update | Confirmed ticket 1509799 autosave 403

Added historical Application Insights evidence (92 PATCH 403s), Entra readers/viewers role mapping, frontend/backend authorization mismatch, DEV impersonation caveat, and save-error UI behavior. Corrected the initial log-window assumption. No production changes.

## [2026-10-06] Query & Update | FA Setup Loan/Grant Number consumers

Created [[M6 FA Setup Loan Grant Number Consumers]] and linked it from the M6 index; traced local frontend/backend consumers and validation differences.

## [2026-10-06] Query & Update | E-052298-003 duplicate APFS/AEFS monitoring investigation

Recorded browser evidence, distinct 2026 IDs, actual activity concurrency reproduction, and unresolved DEV metadata access in [[M6 E-052298-003 Duplicate Monitoring Investigation]].

## [2026-10-06] Query & Update | Temporal follow-up on suspected double-click Complete Setup

Updated [[M6 E-052298-003 Duplicate Monitoring Investigation]] with project-scoped DEV Temporal history, one complete request per inspected run, non-overlapping creation times, and limits of empty workflow-start selections.

## [2026-10-06] Query & Update | Confirmed E-052298-003 monitoring identity mismatch

Updated [[M6 E-052298-003 Duplicate Monitoring Investigation]] with raw DEV responses proving distinct partner IDs, zero duplicate raw keys, conflicting Required flags and an actual UI-helper reproduction. Corrected the initial same-raw-agency characterization.

## [2026-10-06] Query & Update | Ticket 1509799 current branch comparison

Compared fix/1509927 and feat/apfs-start-stage-selector with 05-Oct production evidence. Verified PATCH field generation and token-role denial locally. Documented why the existing analyst/PTL fallback alone cannot fix FM team/PFFM authorization. No production API calls or source changes.

## [2026-10-06] Query & Update | QMF and MKL production role comparison

Fresh Entra reads show QMF readers/viewers and MKL readers/viewers/reviewers on both M6 production apps. Identified SovOps M6 Reviewer as the extra inherited group assignment for MKL; preserved runtime-token verification limitation.

## [2026-10-07] Query & Update | LJA M6 production roles

Verified Lilly Klara S. Garcia / LJA has readers, viewers, reviewers on both M6 production apps; appended to existing diagnosis. Read-only Entra queries.

## [2026-10-07] Query & Update | FA Setup Complete Setup alternate eligibility

Recorded direct task assignment gating, explicit alternate exclusion test, and live dev authentication limitation in [[M6 FA Setup Complete Alternate Eligibility]].

## [2026-10-07] Query & Update | FA Setup Auditor Type consumers

Recorded [[M6 FA Setup Auditor Type Consumers]], shared master IDs, direct consumers and separation from review B.1 response values.

## [2026-10-07] Query & Update | Allow FM alternate FA Setup completion

Updated [[M6 FA Setup Complete Alternate Eligibility]] and [[M6 FA Setup Edit Gating]] with implemented frontend/backend authorization and 48 Angular / 29 backend passing tests.

## [2026-10-07] Query & Update | FM alternate Complete Setup PRs

Created m6 #106015 and m6-functions #106014 into dev; recorded links and validation in [[M6 FA Setup Complete Alternate Eligibility]].

## [2026-10-07] Query & Update | FA reset alternate resolution

Recorded diagnosis and fix in [[M6 FA Setup Reset Alternate Resolution]], linked existing migrated reset/completion notes and documented tests/coverage limitation.

## [2026-10-07] Query & Update | FA reset fix added to PR

Pushed commit 7a7e9a86 to backend PR #106014 and recorded it in [[M6 FA Setup Reset Alternate Resolution]].

## [2026-10-07] Query & Update | Confirm FM nomination alternate ID string format

Verified frontend join, Temporal child-input string and reset consistency; recorded in [[M6 FA Setup Reset Alternate Resolution]].

## [2026-10-07] Query & Update | APFS Monitoring eOps redirect

Recorded the current worktree redirect predicate, missing-status behavior, link visibility, and unused due-date cutoff; linked the M6 index.

## [2026-10-07] Query & Update | FA workflow Alternate backfill script

Added [[M6 FA Workflow Alternate Backfill Script]] with field selection, API/patch scopes, dry-run/execution instructions and 14 passing focused tests.

## [2026-10-08] Query & Update | FA setup intermittent auditing standards

Added [[M6 FA Setup Intermittent Auditing Standard Display Diagnosis]] and linked the M6 index; documented three successful production loads, two source-extracted fixture mechanisms, and the unconfirmed production cause.

## [2026-10-08] Query & Update | Production auditing master data verified

Updated [[M6 FA Setup Intermittent Auditing Standard Display Diagnosis]] with HTTP 200 master/value-list and master/value evidence: 46 lists, 283 values, all five auditing ids present and active; revised earlier hypothesis confidence.

## [2026-10-08] Query & Update | Slow master responses versus persistent blank fields

Updated [[M6 FA Setup Intermittent Auditing Standard Display Diagnosis]] with source readiness barriers and a deferred-response harness; delay alone resolves to correct options, while UI lifecycle races remain unconfirmed.

## [2026-10-08] Query & Update | FA alternate backfill file output

Updated [[M6 FA Workflow Alternate Backfill Script]] with default JSON reports, --output option and 17 passing tests.

## [2026-10-08] Query & Update | Temporal techtalk deep-dive outline

Read the 45-page prior Temporal slide deck and relevant M6 code/wiki evidence. Added [[M6 Temporal Techtalk Deep Dive Outline]] with a 14-slide review draft, UCSR partial-write reconciliation, Submit Update behavior, AEFS patching, optional timer case, proposed replay demo and explicit gaps in incident/outcome evidence. Linked the M6 index. No application code, source PDF or live workflow was changed.

## [2026-10-08] Query & Update | Temporal talk depth and scope feedback

Updated [[M6 Temporal Techtalk Deep Dive Outline]] to acknowledge that patched plus retry alone is a short walkthrough. Proposed a focused 15-20-minute deployment case or the existing 30-minute multi-case scope; emphasized confirmed diagnosis, recovery choices and business-state verification over adding SDK features.

## [2026-10-08] Query & Update | Advanced Temporal topics beyond the prior talk

Added [[M6 Temporal Advanced Knowledge Catalog]] and linked the workflow index. Compared the 45-page introductory deck with official Temporal docs: 23 groups spanning messaging, concurrent handlers, versioning, history management, failure semantics, cancellation/Saga, child workflows, scaling, scheduling, data security, testing, recovery, Nexus, HA, cost and newer capabilities. Marked preview features and distinguished M6 evidence from potential applications.

## [2026-10-09] Query & Update | AEFS instance and task due dates

Created [[M6 AEFS Instance and Task Due Dates]] and linked it from the M6 index; verified initial submission inputs, stage formulas and task deadline preservation against local code.

## [2026-10-09] Query & Update | AEFS due-date patch payload generator

Updated [[M6 AEFS Instance and Task Due Dates]] and the M6 index with the workspace-root generator, monitoring ID mapping, mirrored deadline fields, partition keys, and four passing logic checks.

## [2026-10-09] Query & Update | APFS MeECL FY2026 production display diagnosis

Created [[M6 APFS MeECL FY2026 Production Display Diagnosis]] and linked the M6 index. Verified correct migrated submission/review fields against the incorrect production row and exact unfinished workflow/task. Read-only investigation; no production repair.

## [2026-10-09] Query & Update | APFS DEV versus production source-selection comparison

Updated [[M6 APFS MeECL FY2026 Production Display Diagnosis]] with same-project DEV UI evidence and the empty DEV APFS workflow collection versus the production unfinished workflow. Recorded the separately supplied AEFS URL as a distinct project comparison.

## [2026-10-09] update | Receiptify | Form controls and monthly tag overview
- Summary: Styled Add transaction dropdown/autocomplete/calendar controls and added selected-month tag reporting with accounting and discrepancy disclosures.
- Pages: [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend and design system]], [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]], [[02 Wiki/Projects/Receiptify/index|Index]]
- Evidence: Conversation 2026-10-09; docs/spec.md section 9; npm run check (47 tests); isolated synthetic Chrome UI verification.
- Status: Verified implementation locally; live deployment remains separate.

## [2026-10-11] update | Receiptify | Modal scroll isolation
- Summary: Shared modal dialogs freeze background scrolling, contain boundary scrolling and restore trigger focus without page jumps; isolated Chrome and static/component checks passed.
- Pages: [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend and design system]], [[02 Wiki/Projects/Receiptify/index|Index]]
- Evidence: Conversation 2026-10-11; docs/spec.md section 9; npm run check; npm run test:browser:session.
- Status: Verified implementation (local Chrome; physical-device touch unverified).

## [2026-10-12] Query & Update | E-049450-015 Complete Setup visibility

Recorded confirmed DOM absence, source gating, and unverified task-state limits in [[M6 E-049450-015 Complete Setup Visibility Diagnosis]].

## [2026-10-12] Query & Update | Confirmed FA Setup assignee mismatch

Updated [[M6 E-049450-015 Complete Setup Visibility Diagnosis]] with live Network instance/task/user evidence: SZM is absent from task assignees and alternates.

## [2026-10-12] Query & Update | AEFS reverse replay mismatch

Recorded production event evidence and intermediate-history compatibility gap in [[M6 E-059111-001 AEFS Reverse Replay Mismatch]]. No production mutation or code change.

## [2026-10-12] Query & Update | AEFS scoped recovery proposal

Added a proposed deterministic Run ID compatibility branch and three-population replay requirements to [[M6 E-059111-001 AEFS Reverse Replay Mismatch]]. Proposal only; no code or production changes.

## [2026-10-12] Query & Update | Five production AEFS replay failures

Confirmed common failure and upload history pattern across all five supplied runs in [[M6 Five Production AEFS Replay Failures]]. Read-only diagnosis; no production or code changes.

## [2026-10-12] Query & Update | AEFS exact-run compatibility code repair

Updated [[M6 Five Production AEFS Replay Failures]] with local code repair, red/green regression evidence, 975 passing worker tests, build/coverage results and outstanding full-history replay limitation.

## [2026-10-12] Query & Update | AEFS Running population audit

Recorded [[M6 AEFS Running Replay Population Audit]], general compatibility guard, 17 affected intermediate histories, decoded payload counterexample checks and nine real SDK replays.

## [2026-10-12] Query & Update | Completed AEFS audit coverage

Completed 594/594 event-table audit, retained nine-history SDK replay boundary, and recorded general guard superseding the five-run workaround in [[M6 AEFS Running Replay Population Audit]] and [[M6 AEFS Documents Upload Temporal Replay Patch]].

## [2026-10-12] Query & Update | AEFS repair residual risks

Added replay coverage limits, incompatible-worker rollout risk and downstream business-activity validation boundary to [[M6 AEFS Running Replay Population Audit]].

## [2026-10-12] Query & Update | AEFS full replay validation

Recorded 24/24 SDK replay PASS across 17 intermediate, 4 modern and 3 legacy histories (5,529 events), baseline comparison, harness review corrections and remaining rollout/activity boundaries in [[M6 AEFS Running Replay Population Audit]].

## [2026-10-12] Query & Update | Temporal patching explanation

Added [[M6 Temporal Patching Mechanics]] covering replay-based selection, first encounters after deployment, retirement/retention and the current AEFS two-marker compatibility guard. Linked the M6 index.

## [2026-10-12] Query & Update | AEFS deployment checklist

Created [[M6 AEFS Replay Repair Deployment Checklist]], linked seventeen-run observation table and conditional release gates; refreshed current 24-history replay evidence in [[M6 AEFS Running Replay Population Audit]]. Production remained read-only.

## [2026-10-12] Query & Update | Buggy inline workflow blocks

Expanded [[M6 Temporal Patching Mechanics]] with replay-compatible direct fixes, crash/task-retry distinctions and recovery for historically committed wrong decisions. Updated index summary.

## [2026-10-12] Query & Update | Replay mechanics and AEFS version timeline

Created [[M6 Temporal Replay and AEFS Patch Timeline]] with full/cached replay distinction, live patched semantics and actual historical-event mismatch explanation.

## [2026-10-13] Query & Update | AEFS legacy data correctness

Created [[M6 AEFS Legacy Replay Versus Business Data Correctness]], corrected the abbreviated legacy flow, recorded three historical upload-deadline discrepancies and added a data-readiness gate to the release checklist.

## [2026-10-13] Query & Update | Upload completion actions

Created [[M6 APFS AEFS Upload Completion Actions]] with visible/hidden status transitions and current handler ownership differences.

## [2026-10-13] Query & Update | APFS monitoring creation APIs

Added [[M6 APFS Monitoring Creation APIs]] and indexed verified HTTP routes, payload contracts and workflow side effects.

## [2026-10-13] Query & Update | Detailed AEFS replay walkthrough

Expanded [[M6 Temporal Replay and AEFS Patch Timeline]] with exact scheduled/completed event pairs, handler selection/caller invocation and instance/upload/review deadline distinctions.

## [2026-10-13] Query & Update | FSMA Monitoring breadcrumb bug 1503090

Recorded the missing Monitoring query parameter, one-line fix, FMAP precedent, and Angular build validation in [[M6 FSMA Monitoring Breadcrumb Navigation]]; linked it from the M6 index.

## [2026-10-13] Query & Update | AEFS bug 1515736 browser diagnosis

Created [[M6 AEFS Auditor Opinion Outside LOV Diagnosis]], linked M6 index; recorded DEV reproduction, ingestion/display LOV validation gaps, and unverified historical AI provenance.

## [2026-10-13] Query & Update | APFS bug 1517411 browser diagnosis

Created [[M6 APFS Resubmission Review Completion Header Diagnosis]], linked the M6 index; recorded PROD current/previous task states, unscoped header selection, isolated source verification, proposed fix boundary, and raw task-order validation limitation.

## [2026-10-13] Query & Update | APFS and AEFS review completion header fix

Updated [[M6 APFS Resubmission Review Completion Header Diagnosis]] and M6 index with shared submission-scoped task selection, four header integrations, failing-to-passing regression evidence, 2,054 passing tests, coverage/build/lint results, and local commit c050532e.

## [2026-10-13] Query & Update | Management Letter Review completion header

Updated [[M6 APFS Resubmission Review Completion Header Diagnosis]] and M6 index with missing binding/data-load diagnosis, submission-scoped APFS date integration, AEFS route boundary, 2,060 passing tests, and local commit 5a9bf0b5.

## [2026-10-13] Query & Update | AEFS audited cleanup and fresh reset

Recorded the user-selected reset contract, local maintenance script, exact-run stop/Cosmos ETag/Redis guards, external callback freeze and no-auto-start boundary. Production remained read-only.

## [2026-10-13] Query & Update | AEFS cleanup input and API rewrite

Replaced the fixed seventeen-run/Cosmos implementation with aefsMonitoringId discovery and existing GET/hard-delete/patch-data APIs. Recorded non-CAS API/cache visibility limits, chunked resets and 54 fake-service tests. No production mutation.

## [2026-10-13] Query & Update | Remove Temporal lifecycle from AEFS cleanup

Recorded user-requested removal of all Temporal connection/inspection/cancel/terminate/polling and config. Script now uses data APIs only with version 3 plans; 39 fake-service tests pass. Production unchanged.

## [2026-10-13] Query & Update | AEFS notification cleanup uses meta.taskId

Applied the user-specified taskId notification filter for planning and post-delete checks; retained original Task IDs to detect late notifications. Version 4 plans and 42 fake-service tests pass. Production unchanged.

## [2026-10-13] Query & Update | AEFS cleanup console summary

Added record IDs/counts by container and explicit monitoring reset fields/totals to dry-run and pre-apply console output. Forty-three fake-service tests pass; production unchanged.

## [2026-10-13] Query & Update | Preserve aefs-review during AEFS cleanup

Removed review data from planning, API whitelist, cleanup and summary per user instruction. Version 5 plans reject old deletion scope. Forty-five fake-service tests pass; production unchanged.

## [2026-10-13] Query & Update | AEFS reupload with retained reviews

Documented exact-ID merge, manual/AI field rules, completed/action metadata retention and unmatched old rows. Existing mocked service tests 18/18 pass; production unchanged.

## [2026-10-13] Query & Update | AEFS review and record-scoped audit cleanup

User reversed review preservation: add aefs-review and audit/core-aefs-review via itemId. Version 6 plans, separate summary/backup and AUDIT_API_KEY configuration. Fifty-two fake-service tests pass; production unchanged.

## [2026-10-13] Query & Update | Simplify AEFS execute CLI

User removed plan/confirmation/maintenance requirements. --execute now discovers, backs up, summarizes and cleans up immediately. Fifty-four fake-service tests pass; production unchanged.

## [2026-10-13] Query & Update | Direct AEFS deletion and visible errors

User removed per-record verification GETs. Notification hard-delete uses literal id partition key. Diagnosed encoded-ID filter decode using local journal/fake backend; added safe API error/record context/progress stdout. Fifty-seven mocked/offline tests pass; production not called.

## [2026-10-13] Query & Update | Exact AEFS 94d1d482 replay failure clarification

Rechecked saved event89/93/99/105/117 and failure265; explained repeated code/history mismatch and prior fixed SDK PASS. Live Cloud session required login; tab closed, production unchanged.

## [2026-10-13] Query & Update | AEFS approval and send-submit replay experiment

Native SDK exact265prefix PASS vs baseline expectedfailure; separate intermediate209→261→299 fresh-worker experiment PASS with mocked activities. Live605/605 event tables checked separately. Production read-only.

## [2026-10-13] Query & Update | Full fresh AEFS605 population and forward replay proof

Four-agent read-only605-run/29111-event audit complete, identity+start timestamps verified. Groups528/53/16/4/4; current24SDK PASS with3older prefixes/1removed run explicitly distinguished. Corrected one stale old snapshot; recorded exact265 and local209/261/299 future-action proof. Production unchanged.

## [2026-10-14] Query & Update | FMAP/FSMA document audit bug 1410354
Confirmed ref-doc ownership and core-ref-doc audit scope; documented existing production fix and targeted regression tests. Live REG verification remains pending.

## [2026-10-14] Query & Update | APFS/AEFS review header PR

Recorded active m6 PR 106937 into dev and work item 1517411 linkage in [[M6 APFS Resubmission Review Completion Header Diagnosis]] and the M6 index.

## [2026-10-14] Query & Update | REG FMAP document audit observation
Confirmed deployed ref-doc and core-ref-doc queries in Chrome ADB profile; supplied action has no documents, so upload-to-audit verification remains incomplete.

## [2026-10-14] Query & Update | E-049450-015 production Complete Setup validation
Updated [[M6 E-049450-015 Complete Setup Visibility Diagnosis]] and M6 index with read-only production UI observations, missing legal agreement link validation, and distinction from lifecycle button visibility.

## [2026-10-14] Query & Update | Current local prd Complete Setup comparison
Recorded m6 prd HEAD 3b90a2e7, unchanged required-link validation, and direct-recipient-only completion gating; corrected applicability of earlier alternate-support findings.

## [2026-10-14] Query & Update | UCSR bug 1489810

Recorded local create-response overwrite diagnosis, latest-local-state reconciliation, regression coverage and deployed REG verification limits in [[M6 UCSR Setup Create Response Retains Field Edits]]; updated the M6 index.

## [2026-10-14] Query & Update | M6 Functions local Azurite connectivity

Updated [[M6 Operations and Testing]] with stopped Azurite diagnosis, recovery command, successful Functions host storage requests, and stopped Redis/Cosmos dependency status. Updated the M6 index.

## [2026-10-15] Query & Update | Verified SZM M6 production app roles through Azure CLI and Microsoft Graph; linked snapshot in M6 index.

## [2026-10-16] Query & Update | Verified Elbek Yusupov M6 production app roles through Azure CLI; saved snapshot and linked M6 index.

## [2026-10-16] Query & Update | Ticket 1510975 PRs into prd

Created frontend #107372 and backend #107371 from current prd, excluding backfill scripts; linked work item and recorded 48 Angular / 111 backend passing tests in [[M6 FA Setup Complete Alternate Eligibility]].

## [2026-10-16] Query & Update | APFS Deferral Entity FM Risk Rating

Recorded the component-to-service lookup and core/agency filters in [[M6 APFS Deferral Entity FM Risk Rating]]; updated the M6 index.

## [2026-10-16] Query & Update | Ticket 1510980 risk-rating year filter

Updated [[M6 APFS Deferral Entity FM Risk Rating]] and M6 index with the removed year filter, regression validation, branch and PR 107373 into dev.

## [2026-10-16] Query & Update | Remove obsolete risk-rating fiscal-year dependency

Updated [[M6 APFS Deferral Entity FM Risk Rating]] with the two-argument API, removed guards and 44 passing tests for PR 107373.

## [2026-10-16] Query & Update | Verified local APFS/AEFS Utils stable workflow IDs and normal duplicate rejection versus legacy failed-ID reuse; updated M6 utility note and index.

## [2026-10-16] Query & Update | Verified production E-056073-001 APFS FY2026 terminated execution and duplicate-ID start rejection; recorded read-only evidence in M6 utility note.

## [2026-10-16] Query & Update | Documented normal APFS/AEFS Utils failed-run restart implementation, stable/linked ID reuse, validation and global coverage limitation.

## [2026-10-16] Query & Update | Created APFS/AEFS Utils failed-run restart PR 107453 into dev, commit 522824cb; documented isolated validation and coverage threshold limitation.

## [2026-10-16] Query & Update | Created production PR 107464 for APFS/AEFS Utils restart, associated ticket 1526068, and recorded production-branch validation.

## [2026-10-19] Query & Update | Verified Dulguun Byambatsoo M6 production app roles through Azure CLI; saved snapshot and linked M6 index.

## [2026-10-19] Query & Update | APFS/AEFS completion header PR into prd

Updated [[M6 APFS Resubmission Review Completion Header Diagnosis]] and M6 index with dev merge confirmation, isolated prd cherry-picks, PR 107671, 135 passing focused tests, and production build validation.

## [2026-10-20] Query & Update | Verified Sohib T. Akramov M6 production app roles through Azure CLI; saved snapshot and linked M6 index.

## [2026-10-20] Query & Update | Verified Raushania Sibagatulina M6 production app roles through Azure CLI after user corrected the target person; saved snapshot and linked M6 index.

## [2026-10-20] Query & Update | E-052045-001 Complete Setup

Recorded live production instance/task/assignee evidence, current-session identity mismatch, production impersonation limitation, and separate AEFS validation issue in [[M6 E-052045-001 Complete Setup Session Diagnosis]].

## [2026-10-20] Query & Update | Loan Grant APFS versus AEFS requiredness

Confirmed APFS-only field rule versus APFS-or-AEFS Angular completion guard; recorded commit 14a3b094c5 / #1480161 and corrected scope of earlier production diagnosis.

## [2026-10-20] Query & Update | E-053055-001 APFS Complete Upload
Documented missing APFS document classification, active Dong Yan Project Analyst assignment, and limits of the current browser-session reproduction. Linked the M6 index.

## [2026-10-20] Query & Update | Dong Yan production permissions
Recorded Graph-verified readers assignment via SovOps Readers (Staff), no other production app roles, and separate active Project Analyst workflow authorization.

## [2026-10-20] Query & Update | Project Analyst upload completion authorization
Verified APFS complete-apfs explicitly allows project-analyst; distinguished Complete Setup task-assignee gating. Updated the diagnosis and M6 index.

## [2026-10-20] Query & Update | M6 E-051264-001 APFS Documents Permission Bypass

Recorded authenticated browser evidence, raw monitoring/task/request fields, Documents editability wiring and authorization-bypassing early return. Linked the M6 index.

## [2026-10-20] Query & Update | APFS additional-document permission fix

Updated [[M6 E-051264-001 APFS Documents Permission Bypass]] with confirmed permission policy, one-line local fix, red/green ChromeHeadless evidence (118 passing), lint and validation limits.

## [2026-10-20] Query & Update | APFS permission fix PRs

Recorded DEV PR 107802 and PRD PR 107803 in [[M6 E-051264-001 APFS Documents Permission Bypass]], with per-target commits, two-file scope and 118/118 tests passing on each branch.

## [2026-10-20] Query & Update | Confirmed nested Cosmos patch path semantics and linked M6 Cosmos Nested Patch Paths in the M6 index.

## [2026-10-21] Query & Update | Monitoring cleanup preservation option

Added [[M6 Monitoring Cleanup Preserve Item Option]] and updated the M6 index with the API/UI contract, preserved audit/cache behavior, validation and best-effort Temporal termination limitation.

## [2026-10-21] Query & Update | Monitoring preservation PR

Updated [[M6 Monitoring Cleanup Preserve Item Option]] with Azure DevOps PR 107967 targeting dev, commit and post-rebase validation.

## [2026-10-21] Query & Update | Remove newly added monitoring unit tests

Updated [[M6 Monitoring Cleanup Preserve Item Option]]: all three new test files removed at user request and pushed to PR 107967; implementation unchanged.

## [2026-10-21] Query & Update | Verified Khurshid I. Narmatov M6 production app roles through Azure CLI; saved snapshot and linked M6 index.

## [2026-10-21] Query & Update | Financial Accounting Setup field usage

Mapped all visible setup and non-submission fields, downstream monitoring/letter/report/PPR consumers, and existing-record deadline and AEFS validation caveats. Added [[M6 Financial Accounting Setup Field Usage]] to the M6 index.

## [2026-10-22] Query & Update | APFS/AEFS monitoring delete action

Added [[M6 APFS AEFS Monitoring Delete Action]] and linked it from the M6 index.

## [2026-10-22] Query & Update | Monitoring dev/prd pull requests

Updated [[M6 APFS AEFS Monitoring Delete Action]] with four active PR links, user-added FA reset visibility change and verified production validation.

## [2026-10-22] Query & Update | FM Team-only monitoring delete column

Updated [[M6 APFS AEFS Monitoring Delete Action]] with FM Team/alternate column visibility, confirmation guards, follow-up dev PR 108138 and production PR 108125 validation.

## [2026-10-22] Query & Update | Monitoring deletion due-date cutoff

Updated [[M6 APFS AEFS Monitoring Delete Action]] with the 2025 due-date eligibility rule, shared parser behavior and dev/prd commit references.

## [2026-10-22] Query & Update | Correct monitoring deletion cutoff to 30 September 2025

Updated [[M6 APFS AEFS Monitoring Delete Action]] with the clarified inclusive cutoff and boundary-test verification.

## [2026-10-22] Query & Update | Entity FM Risk Rating PR into prd

Updated [[M6 APFS Deferral Entity FM Risk Rating]] and M6 index with PR 108273, isolated cherry-picks and 44 passing regression tests.

## [2026-10-22] Query & Update | APFS/AEFS deletion rules 1533502

Updated [[M6 APFS AEFS Monitoring Delete Action]] with the confirmed fiscal-year policy replacing due-date rules, historical-data protections, eOps tooltip, data-loading guards and 171 passing tests on working/prd branches. Updated PRs 108138 and 108125.

## [2026-10-22] Query & Update | Monitoring shared tooltip styling

Updated [[M6 APFS AEFS Monitoring Delete Action]] with the app shared tooltip directive, standard info icon style and validation.

## [2026-10-22] Query & Update | Mutually exclusive monitoring action icons

Updated [[M6 APFS AEFS Monitoring Delete Action]] with Delete-vs-Info rendering, live Chrome verification on E-043197-013 and preservation of user-edited eligibility logic.

## [2026-10-22] Query & Update | Monitoring info icon size

Updated [[M6 APFS AEFS Monitoring Delete Action]] with the scoped 18px info icon and live browser verification.

## [2026-10-22] Query & Update | Monitoring advisory moved to column title

Updated [[M6 APFS AEFS Monitoring Delete Action]] with the changed header-only tooltip requirement, shared infoTooltip usage and live browser verification.

## [2026-10-22] Query & Update | Publish complete local FM updates and icon-only tooltip

Updated [[M6 APFS AEFS Monitoring Delete Action]]; added [[M6 FA Setup Reset Monitoring Options]] and [[M6 FM Team Nomination Published Retry]]. Published all local code to the original branch and dev/prd PRs, with build and 318/313 passing tests (one existing pending each).

## [2026-10-22] Query & Update | E-046122-003 historical APFS Delete diagnosis

Added [[M6 E-046122-003 APFS Historical Delete Diagnosis]] with observed raw/date-opinion blockers, workflow-derived display mismatch and removal of temporary diagnostics.

## [2026-10-22] Query & Update | Historical monitoring deletion by raw status OR

Updated [[M6 APFS AEFS Monitoring Delete Action]] with the user-authorized status-only OR rule, regression/live browser evidence, and supersession notice in [[M6 E-046122-003 APFS Historical Delete Diagnosis]].

## [2026-10-22] Query & Update | Protect monitoring rows with submission/review evidence

Updated [[M6 APFS AEFS Monitoring Delete Action]] and [[M6 E-046122-003 APFS Historical Delete Diagnosis]] with the latest all-year date/opinion guard, 96 passing tests and live Chrome verification.

## [2026-10-22] Query & Update | Publish local not-submitted opinion handling

Updated [[M6 APFS AEFS Monitoring Delete Action]] with the two raw opinion defaults treated as empty evidence and 17 passing focused tests.

## [2026-10-22] Query & Update | APFS/AEFS actual submission date display
Recorded ISO date formatting, migrated-record date fallback, native-record stale-date protection and 134-test/live-browser validation in [[M6 Monitoring Actual Submission Date Formatting]].

## [2026-10-22] Query & Update | FY2022 APFS opinion display diagnosis
Recorded confirmed runtime transition from persisted Unqualified to empty workflow-review opinion in [[M6 APFS FY2022 Migrated Auditor Opinion Display Diagnosis]].

## [2026-10-22] Query & Update | Migrated auditor opinion fallback implemented
Updated [[M6 APFS FY2022 Migrated Auditor Opinion Display Diagnosis]] with APFS/AEFS fallback rules, 77 passing regressions, build and live UI confirmation.

## [2026-10-23] Query & Update | REG FY2025 missing trash icon
Updated [[M6 APFS AEFS Monitoring Delete Action]] with E-049450-021 missing persisted statuses, browser evidence and direct helper verification.

## [2026-10-23] Query & Update | Allow deletion with uninitialized statuses
Updated [[M6 APFS AEFS Monitoring Delete Action]] with null/undefined status eligibility, retained evidence protection and APFS/AEFS shared behavior.

## [2026-10-23] Query & Update | Ticket 1506811 deleted FY2025 monitoring expectation

Updated [[M6 FA Setup Reset Monitoring Options]] and the M6 index from the ticket description and all 11 comments; distinguished historical retention from restoration of deleted records.

## [2026-10-23] Query & Update | FA setup stable Temporal workflow ID

Documented project-number:workflow-type IDs across API and nomination, closed-run reuse, concurrent-run rejection, patch compatibility, tests, and reset lifecycle boundary.

## [2026-10-23] Query & Update | PR 108125 contains remote 19-commit scope
Updated [[M6 APFS AEFS Monitoring Delete Action]] with prd source head 4ab3cc48b, full source range, 115 passing tests and build validation.

## [2026-10-23] Query & Update | Align dev PR and record Jacob provenance
Updated [[M6 APFS AEFS Monitoring Delete Action]]: dev PR 108138 matches the complete source Git tree at 6100b5c9b; prd contains all Jacob additions despite adapted commit history.

## [2026-10-23] Query & Update | E-053365-001 Complete Setup visibility

Recorded production instance/task completion evidence and UI gating in [[M6 E-053365-001 Complete Setup Completed Lifecycle Diagnosis]]; updated M6 index.

## [2026-10-23] Query & Update | E-053365-001 Reset FA clarification

Updated [[M6 E-053365-001 Complete Setup Completed Lifecycle Diagnosis]] with deployed business Reset gate and session FM-membership diagnostic limits; corrected stale origin/prd assumption.

## [2026-10-23] Query & Update | Jan Flores identity versus inspected M6 session

Updated [[M6 E-053365-001 Complete Setup Completed Lifecycle Diagnosis]] with confirmed Jan/G1F active FM assignment and distinct HOI browser-session evidence; direct Jan reproduction remains pending.

## [2026-10-23] Query & Update | Jan confirmed as reporter

Updated [[M6 E-053365-001 Complete Setup Completed Lifecycle Diagnosis]] to separate HOI inspection from Jan report and record ticket screenshot evidence plus shared Reset/Delete permission gate.

## [2026-10-23] Query & Update | Verified Mohammod R. Chowdhury M6 production app roles through Azure CLI; saved snapshot and linked M6 index.

## [2026-10-26] Query & Update | Documented AEFS Approved By E.4 rendering and verify-versus-complete persistence; updated M6 index.

## [2026-10-26] Query & Update | Compared APFS and AEFS Approved By: matching Verify/Complete semantics; AEFS alone backfills missing actor rows in completion activity.

## [2026-10-26] Query & Update | Ticket 1535924 core monitoring deletion feasibility

Created [[M6 APFS AEFS Audited Core Deletion Feasibility]] and updated the M6 index; documented audit, cascade, actor, UI and future-row scope findings. Analysis only.

## [2026-10-27] Query & Update | FA setup instance identity collision

Confirmed workflowId defaults to Cosmos instanceId; repeated execution with retained instance returns old tasks and overwrites runId. Documented missing lifecycle regression coverage and proposed explicit Temporal/business identity separation.

## [2026-10-28] Query & Update | Ticket 1535924 comment review

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and M6 index with Francis/Hoang behavior discrepancy, reset confirmation boundary, future-row scope and backfill concerns.

## [2026-10-28] Query & Update | Complete Setup monitoring child trace

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index with confirmed trigger/preservation/no-backfill requirements and source evidence: child creates/skips records without deleting; completing actor not propagated.

## [2026-10-28] Query & Update | Latest monitoring code recheck

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index: latest checkout still has no automatic deletion in creation child; confirmed future excludes current fiscal year.

## [2026-10-28] Query & Update | Existing APFS AEFS monitoring audit coverage

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index with core CRUD, utility Delete/system actor, due-date Update audit writers and worker/UI coverage gaps.

## [2026-10-28] Query & Update | Complete Setup versus generic CRUD auditing

Clarified in [[M6 APFS AEFS Audited Core Deletion Feasibility]] that primary Complete Setup creation has no Create audit; recorded remaining due-date, utility deletion and migration-backfill writers. Updated M6 index.

## [2026-10-28] Query & Update | Monitoring Create and Delete audit plan

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index; saved workspace tasks/plan.md and tasks/todo.md with UI deletion snapshot priority, failure recovery and later Create/system audit.

## [2026-10-28] Query & Update | Monitoring audit implementation and local verification

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and M6 index with implemented core/UI deletion snapshots, worker Create/system auditing, regression evidence and confirmed local Cosmos/browser test. Scenario 2 remains deferred.

## [2026-10-28] Query & Update | Isolate monitoring audit by active tab

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index with Setup/APFS/AEFS scope correction, red-green regression results and direct AEFS browser proof.

## [2026-10-28] Query & Update | Reset dialog eligibility and FY2025 correction

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index with actual reset-year source, empty checkbox diagnosis and correction of the introduced backend FY2026/FY2025 mismatch. No reset executed.

## [2026-10-28] Query & Update | Monitoring audit dev PRs created

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index with frontend 108981, Functions 108982 and worker 108983, isolated branches, latest-dev validation and separate test-only hook fix. No image attached per user preference.

## [2026-10-28] Query & Update | Create audit helper and stable identity rationale

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index with pending/source/completed flow, activity-scoped SHA-256 identity and retry boundaries.

## [2026-10-28] Query & Update | APFS AEFS Review header fiscal year

Created [[M6 APFS AEFS Review Header Fiscal Year]] and updated M6 index with hardcoded-header diagnosis, reactive monitoring-year binding, regression validation and isolated dev/prd branches.

## [2026-10-28] Query & Update | Review fiscal year PRs created

Updated [[M6 APFS AEFS Review Header Fiscal Year]] with dev PR 109014, prd PR 109013 and successful 80-test/production-build validation on both branch bases.

## [2026-10-29] Query & Update | FA instanceId separation impact scan

Documented FA-only worker/API/timer/reset touchpoints, existing activeTemporalId support, stale-run isolation risk, minimal UI impact, operational tooling, exclusions and validation scope. Static analysis only.

## [2026-10-29] Query & Update | Implement FA-only identity separation and replay compatibility

Recorded implementation, run-pinned task/timer routing, old-input patch guard, generated legacy FA/nomination replay proof, full-suite results, coordinated rollout, and dev PRs 109099/109100.

## [2026-10-29] Query & Update | Consolidate FA fixes into original PRs

Moved tested code and nondeterminism safeguards into original worker PR 108362 and backend PR 108363, preserving history and identical tested trees; new PRs are superseded.

## [2026-10-29] Query & Update | FA PR compatibility review and docs removal

Removed the added PR docs file. Real Temporal review reproduced old-worker/new-history TMPRL1100 and stale Cosmos run binding after reset; verified an open legacy FA resumes on new worker. Recorded merge blockers and retained temporary test evidence outside the repository.

## [2026-10-29] Query & Update | FA setup cold-start duplicate prevention

Added [[M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362]]; linked the M6 index. Recorded ticket/source evidence, recommended concurrency contract and unverified DEV deployment/runtime state.

## [2026-10-29] Query & Update | FA setup unique-lifecycle reservation alternative

Updated [[M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362]] with durable start reservation, UUID per lifecycle, ETag rotation, ambiguous-start recovery and all-caller adoption requirements. Proposal only.

## [2026-10-29] Query & Update | Cosmos reservation implementation plan for FA setup

Created [[M6 FA Setup Cosmos Reservation Implementation Plan]], linked the ticket diagnosis and M6 index. Recorded chosen equal unique IDs, 10 ordered implementation tasks, Reset recovery, real concurrency/replay checks and rollout gates. No implementation/deployment performed.

## [2026-10-29] Query & Update | FA Cosmos reservation implementation and ship review

Created [[M6 FA Setup Cosmos Reservation Implementation]], linked plan/ticket/index. Recorded five local commits, API/nomination/Reset contract, writer/stale-operation/retention/alias guards, independent reviews, 15 real infrastructure checks and deployment/advisory gates. No production writes or publication.

## [2026-10-29] Query & Update | Final FA reservation verification

Updated [[M6 FA Setup Cosmos Reservation Implementation]] with final committed full-suite results (Functions 2,964; worker 1,021), clean release build and all 15 real local checks. Production gates remain unchanged.

## [2026-10-29] Query & Update | FA reservation PRs into dev

Updated [[M6 FA Setup Cosmos Reservation Implementation]] with user-requested active Functions PR 109129 and worker PR 109130, cross-links and work item 1539362. Branches pushed; no merge/autocomplete/deployment.

## [2026-10-29] Query & Update | Independent Cosmos-only dev PRs

Created [[M6 FA Setup Cosmos Reservation Standalone PRs]], linked prior notes/index. Recorded explicit rejection of old identity foundation, new PRs 109133/109134 and abandonment of 109129/109130; verified ancestry, unchanged dev routing, equal-ID guards and final 2,946/1,022 tests plus 15 real local checks. No merge/deployment.

## [2026-10-29] Query & Update | FA split identity plan from dev
Created [[M6 FA Split Identity Plan from Dev]] and indexed it; recorded planning scope, reset/replay gates and evidence boundaries.

## [2026-10-29] Query & Update | FA split identity implementation and ship review
Updated [[M6 FA Split Identity Plan from Dev]] with implementation contract, real Reset chain evidence, addressed review findings, exact tests and production NO-GO boundaries; Functions CVE audit intentionally skipped.

## [2026-10-29] Query & Update | E-054073-001 production duplicate APFS monitoring

Recorded authenticated project-scoped Network evidence, prd source anchors, mocked execution reproductions, migration overlap and separate worker input-dedup defect. Updated [[M6 E-054073-001 Production Duplicate APFS Monitoring]] and the M6 index. No production mutations.

## [2026-10-29] Query & Update | Duplicate financial-accounting trigger verified

Updated [[M6 E-054073-001 Production Duplicate APFS Monitoring]] with controlled exact-field prd activity runs: one setup gives 7 native records, two setup rows give 14; clarified confirmed mechanism versus unconfirmed historical incident attribution.

## [2026-10-29] Query & Update | FA split identity dev PRs
Recorded Functions109241/worker109240, commits and companion delivery in [[M6 FA Split Identity Plan from Dev]]. No merge/deployment.

## [2026-10-29] Query & Update | FA rolling rollout constraint
Recorded no-global-stop constraint, worker routing alternatives and separate all-starter singleton admission requirement in [[M6 FA Split Identity Plan from Dev]]. Current PR enablement gates remain unmet.

## [2026-10-29] Query & Update | Remove FA identity feature flag
Recorded explicit always-on user correction, v2/v1 compatibility, final tests and updated dev PR commits in [[M6 FA Split Identity Plan from Dev]].

## [2026-10-30] Query & Update | Verified Mary Margareth M. Bernus M6 production app roles through Azure CLI; saved snapshot and linked M6 index.

## [2026-10-30] Query & Update | E-053264-001 APFS upload permission investigation

Recorded production task/roster/user evidence and explicit HOI-versus-MOQ reproduction limit; linked project index.

## [2026-10-30] Query & Update | APFS upload stale completion state reproduced

Verified deployed conditional completion update, same-project reset gap, red diagnostic harness and green in-memory correction; documented incident-attribution limit.

## [2026-10-30] Query & Update | APFS upload completion fix and dev PR 109347

Recorded regression proof, 130 passing logic tests, coverage/lint/format validation and linked dev pull request.

## [2026-10-30] Query & Update | APFS upload fix prd PR 109354

Recorded isolated prd cherry-pick, 130 passing tests with coverage and validation, and production-targeted pull request.
## [2026-10-30] Query & Update | Project-scoped Figma MCP configuration

Added the Figma remote HTTP MCP endpoint to the repository `.codex/config.toml`; Codex reports project scope with OAuth login still required. Updated the linked M6 Figma inventory after correcting the client-specific config location.

## [2026-10-30] Query & Update | FM Reassessment revamp planning #1535931

Recorded full Figma frame/child/10-column CRA inspection, existing routing/data/publish constraints, user-approved UI-first scope and deferred Remarks mapping in [[M6 FM Reassessment Revamp Ticket 1535931]]. Created ticket-local plan/checklist with 16 tasks and checkpoints; no application source changes or runtime verification.

## [2026-10-30] Query & Update | ORCA Azure DevOps shell environment diagnosis

Recorded supported token variables, missing desktop startup environment, successful read-only Azure PAT checks, and restart verification boundary in [[M6 ORCA Azure DevOps Environment]].

## [2026-10-31] Query & Update | FM Reassessment UI-first implementation and ship review

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] with the additive page/legacy comparison boundary, real PAP projection, async context/default regression fixes, native keyboard/label accessibility and verified wide-table paint containment. Recorded 2,161 passing frontend tests, production build/lint evidence, parallel specialist reports, dependency advisories, deferred Summary/upper persistence and mandatory rollback. Internal UI review is ready; full-ticket production remains NO-GO. No commit/push/deploy or real rating/Confirm/create test writes.

## [2026-10-31] Query & Update | FM Reassessment published-first rating correction

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and [[M6 FM Reassessment Confirm Button State]] with the user's single-rating/right-alignment contract, persisted-draft confirmation gate, failure/context isolation and actual desktop/narrow screenshots. Recorded 52 passing focused tests, build/lint success, and the remaining full-suite failure in the untouched FM Team Nomination date assertion. No DEV test writes, commit, push or deployment.

## [2026-10-31] Query & Update | FM Reassessment selector access and label variants

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] with main-world diagnosis of the development actor versus edit-roster mismatch, canonical project-aware access without bypass, and the four Figma label variants. Recorded actual menu opening and edit/Confirm integration through local API fixtures, 58 focused passing tests, build/lint success and the unchanged full-suite date assertion failure. No Core test writes reached shared DEV.

## [2026-10-31] Query & Update | FM Reassessment native popup hitbox correction

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] with the native padding-click reproduction, Material container-click fix, content-sized CRA popup, and actual painted-option verification using corner clicks and Space/Escape. Build/template lint passed; prior full-suite date failure remains. No shared DEV rating writes or permission bypass.

## [2026-10-31] Query & Update | CRA actual-tab diagnosis and retained permissions

Recorded direct inspection of both open JBJ reassessment tabs in [[M6 FM Reassessment Revamp Ticket 1535931]]: canonical edit access false, current year true, no pending save, all options available, and agreement between AuthService/project staff roster. User chose to keep current permissions. No source, assignment, feature-flag change or business write.

## [2026-10-31] Query & Update | FM Reassessment FM-team-only editing and disabled presentation

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] with the user's stricter project FM-team requirement, canonical primary/alternate/Graph matching, guarded editing events, disabled local forms/actions and permission-revocation dialog handling. Native browser verified JBJ readonly and JKJ/VIB editable without shared DEV writes. Recorded 80 passing focused tests, 2,207 full-suite passes / 17 skips, build/lint success and screenshots. Legacy page and unresolved upper persistence remain unchanged.


## [2026-10-31] Query & Update | FM Reassessment viewer filters and control alignment

Updated [[M6 FM Reassessment Revamp Ticket 1535931]]: Year/show-all remain usable for readonly viewers; Year label/select/checkbox share a centered desktop row and rating selects/Confirm share equal vertical centers. Native JBJ year/filter reads preserve edit denial; 400px layout stays contained. Recorded 35 passing targeted tests, latest build/lint success and inspected screenshots. No business writes or legacy/global style changes.

## [2026-11-03] Query & Update | Inactive task notifications ticket 1526724

Recorded rev10, all four comments and attached images in [[M6 Inactive Task Notifications Ticket 1526724]]. Documented APFS deferment alert metadata, recipient-only retrieval and limited realtime removal, proposed live-task filtering without altering read/history state, and separate My Tasks history acceptance. Proposal only; no application changes or deployed-data/runtime verification.

## [2026-11-03] Query & Update | Task notification references and persisted visibility proposal

Updated [[M6 Inactive Task Notifications Ticket 1526724]] with APFS/AEFS/FC/FMC and generic worker linkage, missing legacy task IDs, APFS document-request ID exception, reused PPRA/FMA/FA task identities and hidden-flag ordering risks. Ran the actual Angular notification callback in an isolated in-memory harness: hidden alert remains listed; checked APFS deferment Submitted/Completed definitions. No application changes or deployed-data access.


## [2026-11-03] Query & Update | FM Reassessment draft PR109498 into dev

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] with pushed UI-first/rebase integration commits and draft PR109498 targeting dev, linked ticket and verified screenshot attachments. New dev's original-FMA fieldset lock was reproduced, regression-tested and isolated from the new route. Full suite 2,382 pass / 17 skipped; build/hooks and authenticated viewer/FM-member smoke pass. No business test writes, auto-merge, merge or deployment; deferred persistence unchanged.


## [2026-11-03] Query & Update | E-057175-001 FM header published snapshot mismatch

Recorded read-only production investigation of incident 1542260 in [[M6 E-057175-001 FM Header Published Snapshot Mismatch]]. Actual page, identical header/table API responses and deployed selection confirm stale published Mikael Primary versus current Ezzat Primary; both new assignment rows lack publish snapshots despite nominated=true. Actual-method replay selects Mikael; nomination instance query returns empty. Historical submission failure unproven; no application or production-data changes.

## [2026-11-03] Query & Update | Submit Updates audited but publication rejected

Updated [[M6 E-057175-001 FM Header Published Snapshot Mismatch]] after user confirmation and direct audit/API inspection: Akmal submitted three times; Application Insights confirms six nominated PATCHes HTTP200 and twelve four-row publication PATCHes HTTP400. Exact Oct30 production release 440709 already contains publish-only handling and generates correct patches in isolated actual-method execution. Recorded generic UI error masking backend detail, request correlation IDs and remaining response-body/metadata access limits. No source edits, production writes or submit retries.

## [2026-11-03] Query & Update | FM-team publish schema missing from production branch

Updated [[M6 E-057175-001 FM Header Published Snapshot Mismatch]] with fresh authenticated production Network data and exact prd source comparison. Fetched m6-reference/prd at 3d54400 lacks both fm-team:publish metadata/rule files introduced by c6eb5c1 (#1512302). Four real-row snapshot payloads fail extracted common-api-ts 0.0.20 validateField with Invalid property publish; adding only the master field in isolated copies clears that rejection. Preserved distinction between proven production-branch gap and unread full live cache/original 400 body. No source edits, submit retries or production writes.

## [2026-11-03] Query & Update | FM-team publication fix already present in dev

Updated [[M6 E-057175-001 FM Header Published Snapshot Mismatch]] after the request for a development fix PR. Fresh origin/dev 9ffe8f7 already contains both complete fm-team:publish metadata/rule definitions from c6eb5c1; four production-row snapshots pass object-type and boolean permission contract checks. No missing development implementation, source changes, commits or PRs. Awaiting user decision whether to promote the existing two-file fix to prd instead; no deployment or live retry authorized.

## [2026-11-03] Query & Update | Approved two-file FM-team publish PR into prd

Updated [[M6 E-057175-001 FM Header Published Snapshot Mismatch]] with user-approved target change and active PR109610 into prd, linked to #1542260. Commit 98eb713 promotes only the two existing dev schema/rule files, verified by Azure DevOps changed-file readback. Full suite 17 suites / 8,022 tests passes; actual RuleExecutor/factory smoke rejects all four payloads on base prd schema, accepts them with final metadata/rules, and still rejects scalar snapshots. Original feature branch unchanged. No merge, auto-complete, deployment or production mutation.

## [2026-11-03] Query & Update | PRD deployment independent of REG

Updated [[M6 Operations and Testing]] with five-repository pipeline inventory, isolated Functions/reference dev/prd dependency fixes, reference PRD-only artifact selection, four successful Azure preview compilations and 48 local condition/dependency scenarios. Frontend/document pipelines already independent. Worker shared template remains inaccessible through repository API, SSH and preview; no guessed override. Original user branches/files preserved; no deployment or merge.

## [2026-11-03] Query & Update | Pipeline dependency PRs published

Recorded active Functions PR109631 to dev / PR109632 to prd and reference PR109633 to dev / PR109630 to prd in [[M6 Operations and Testing]]. Four isolated target-based branches pushed; each commit changes one pipeline file. No PR for already-independent frontend/document pipelines; worker template access remains blocked. No merge, auto-complete or deployment.

## [2026-11-04] Query & Update | E-055009-001 duplicate published Primary and hidden legacy rows

Created [[M6 E-055009-001 Duplicate Published Primary and Hidden Legacy Rows]] after authenticated, read-only production debugging. Identical header/table API responses contain nine migrated rows with matching draft/publish values, including both Peter and Jack active Primaries; M3 source already contains the same conflict. Deployed header selects the first published Primary via M3 identity lookup, while nomination hides four numeric legacy-user rows unresolved in M6 reference/user, including Peter and active Alternate Helen. Actual-method replay proves order dependence and exactly reproduces five visible rows. Audit and nomination instance queries return empty; no HTTP400 captured in this visit. No source fixes, production writes, submit retries or new PRs.

## [2026-11-05] Query & Update | E-049450-015 FA Setup stale assignment

Created [[M6 E-049450-015 FA Setup Stale Assignment]] from authenticated DEV Network responses and page snapshot. Current published primary SZM differs from persisted qa-review task/instance former primary BTI (inactive since Aug11); reported UBK not reproduced. Actual local reset-input invocation preserves stale primary and qaId. Original start/reset request and deployed reset implementation were not captured; no business writes, source fixes or reset attempts.

## [2026-11-05] Query & Update | FA Reset refreshes current primary and QA

Updated [[M6 E-049450-015 FA Setup Stale Assignment]] and [[M6 FA Setup Reset Assignment]] with the user-requested local Functions correction: both reset modes resolve current published primary/qaId and fail before destructive cleanup if unavailable, without stale-instance/nomination fallback. Focused85/85, full2,855 tests pass (18 existing skips), changed-file lint/syntax/format checks pass. Registered-handler HTTP smoke with real FM resolver and in-memory external boundaries proves fresh/replacement selection and safe missing-primary rejection; in-memory mutation caught. No deployment, live reset, commit or push.

## [2026-11-05] Query & Update | FA Reset PR109982 into dev

Published commit d8125031 on isolated `fix/fa-setup-reset-current-primary` from current origin/dev7b511fac; active non-draft [PR109982](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109982) targets dev with auto-complete disabled. Updated [[M6 E-049450-015 FA Setup Stale Assignment]]. Azure DevOps confirms exactly three files and successful mergeability. Current-dev reset90/90 and full3,015 tests pass (18 existing skips), with lint/format/syntax checks. Restored missing sibling fixture access in the isolated worktree; original feature worktree preserved. No merge, deploy or live reset.

## [2026-11-05] Query & Update | Remove README from FA Reset PR

Updated [[M6 E-049450-015 FA Setup Stale Assignment]] after the user's scope adjustment. Pushed8f26586b removing only the README addition and updated PR109982's Markdown description. Azure DevOps iteration2 verifies only implementation and regression tests remain in the net diff. Original worktree README also restored; no runtime changes, test reruns, merge or deployment.

## [2026-11-05] Query & Update | FA Reset PR109988 into prd

Published9059e1a6 from isolated prd baselinebbf285e8; active non-draft [PR109988](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109988) targets prd with auto-complete disabled. Updated [[M6 E-049450-015 FA Setup Stale Assignment]]. Azure DevOps confirms exactly two implementation/test files and successful mergeability; no README or DEV split-identity changes. Reset85/85 and static checks pass; full PRD suite2,831 pass,18 skipped,1 unchanged FC/FMC fake-timer timeout, also reproduced on untouched prd and explicitly disclosed in PR. Temporary baseline worktree removed; no merge/deploy/live reset.

## [2026-11-05] Query & Update | Manual APFS/AEFS start project eligibility

Updated [[M6 APFS AEFS Workflow Start Utility]] to remove the Administration/Active prerequisite only from manual monitoring-ID starts, preserving annual eligibility and all other safeguards. Published active PR109989 to dev (`1e8c20a2`) and PR109991 to prd (`16e4abfc`) from separate target-based worktrees; two source/test files each. Eight regression cases failed before and pass after; both branches pass43 focused tests and isolated registered-handler HTTP smoke. Full dev suite3,023 passes,18 existing skips; source lint/syntax/format pass,12 existing test-file lint errors disclosed. No external workflow starts, merges or deployment; original edits preserved.

Final production verification for the manual-start change:2,829 tests pass,18 skip,1 unchanged FC/FMC fake-timer timeout in `resetWorkflowTask.test.js`, matching the documented prd baseline failure. PR109991 description updated. Azure DevOps confirms both PRs active/non-draft and mergeable with exactly the two intended files; throwaway HTTP smoke harness removed.

## [2026-11-05] Query & Update | E-056223-001 reassessment confirmation race

Created [[M6 E-056223-001 Reassessment Confirm Race]] from authenticated production screen, exact FMA response and four raw audit records for incident1544580. Root Moderate and confirmation=true coexist with missing published Project rating; user Confirm is audited. Executed exact methods from deployed chunk-FVLEJGRR.js with captured initial state: holding reload reproduces the exact final audit payload; allowing refresh first publishes Moderate. Historical HTTP timing remains inferred, not directly captured. Proposed persistence/confirmation serialization and separately authorized scoped data repair; no source fixes, production writes, workflow actions or incident updates.

## [2026-11-05] Query & Update | Code-only fix for reassessment confirmation race

Updated [[M6 E-056223-001 Reassessment Confirm Race]] with the user-requested frontend fix on isolated `fix/1544580-reassessment-confirm-race` from current dev205cb4e63. Pending mutation guards, synchronized acknowledged raw snapshots/created IDs and safe publication prevent stale Confirm; no production data repair per user. Before-fix9 failures; focused21 and full2,301 pass with17 existing skips; build and changed-file lint pass. Real Angular service/control localhost smoke covers held reload, both ratings, failure rollback/retry and sibling publication isolation; in-memory guard-removal mutation detected. All throwaway harnesses/server removed; no commit/push/deploy or shared API mutation.

## [2026-11-05] Query & Update | Reassessment confirmation race PR110024 into dev

Published commit b7bc491a7 on `fix/1544580-reassessment-confirm-race` and created active non-draft [PR110024](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110024) targeting dev, linked to incident1544580. Azure DevOps confirms exactly six reviewed implementation/test files, source/target identities and successful mergeability. Commit lint/format hooks pass; earlier full2,301/focused21/build/lint and isolated browser smoke verification are recorded in the Markdown PR description. Updated [[M6 E-056223-001 Reassessment Confirm Race]]. Auto-complete not enabled; no merge/deployment/data repair.

## [2026-11-05] Query & Update | Reassessment confirmation race PR110025 into prd

Published a95941e0c as a clean cherry-pick of b7bc491a7 onto current prd2148de897, from isolated `fix/1544580-reassessment-confirm-race-prd`. Active non-draft [PR110025](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110025) targets prd and links incident1544580; server verifies exactly six implementation/test files and successful mergeability. Fresh focused21/full2,148 tests pass (21 existing skips), production build/lint pass, and actual-source Angular-signal/RxJS delayed-reload/failure/retry smoke passes without external writes. Updated [[M6 E-056223-001 Reassessment Confirm Race]]. No merge, auto-complete, deployment or production data repair; temporary smoke probe removed.

## [2026-11-06] Query & Update | Reassessment annual storage and upload requirements

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and its ticket-local plan/checklist. Authenticated Figma inspection confirms three upload types and no per-category create CTA across 12 headers; section-level action remains intended. User now selects annual aggregate storage/current-assessment Summary, with existing `conclusionSummary` reused and a separate section reference planned. Two source scouts plus actual Node in-memory execution show January 1 workflow rollover makes no core content writes; stage-transition initialization is non-idempotent and publishes top-level drafts. Four supplemental questions remain: document year association, published/draft source, confirmation carry-forward and CRA snapshot scope. No production source, PR, shared Core/SharePoint/Temporal mutation, dependency installation or new suite/build in this review.


## [2026-11-06] Query & Update | CRA rating provenance and three finalized decisions

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and ticket plan/checklist: user finalized project-wide documents, published-only annual carry-forward and retained confirmation. Traced category rating to first grouped core/control-risk published value, agency rating to agency map, and overall ratings to first FMA; no frontend max/average. Actual TypeScript/RxJS in-memory execution exercised seven read scenarios plus edit/Confirm, including mixed source years under Show-all and missing annual CRA/agency snapshots despite current-year FMA. Inspected sibling field-rule filters lack year; these are source findings, not deployed-rule proof. Q4 copy scope still awaits user's choice after explanation. No production source/PR changes, remote effects, dependency install or suite/build.


## [2026-11-09] Query & Update | Original FMA Risk Rating column retained

Updated [[M6 FM Reassessment Revamp Ticket 1535931]]: original Control Risk table retains Risk Rating as third column, readonly and merged per category, unlike the new Reassessment group-header selector. Actual-source Node probe executed column factory/shared-table selection/grouping and passed. No authenticated app tab was available; no live/deployed UI claim, application edits or shared-data writes.


## [2026-11-09] Query & Update | Annual category snapshot storage proposal

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and ticket plan/checklist: user now requires annual category snapshots. Recommended, not approved/implemented, embedding category rating/publish/confirmation in the existing annual core/agency record rather than a new container or first risk/action row. Recorded independent-container tradeoffs, granular PATCH/conflict handling, rules/audit/caller cutover and published-only rollover requirements. Actual Node helper execution verified nested-path conversion and exposed shallow validation-context merge limits; no Cosmos/rule/concurrency integration claim. No container provisioning, application edits, PR update or shared-data writes.


## [2026-11-09] Query & Update | FMAP latest-category cutover and production backfill safeguards

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and ticket plan/checklist with user-approved agency/year embedded categories and FMAP latest published source. Two scouts traced frontend/worker/report/export/outbound/validation/creation/sync consumers; FSMA still needs shared setup/PAP rating fields, so removal is FMAP-only after full cutover. Recorded pre-Administration/new-project initialization, live invalidation, original FMA/PAM publication scope and current migration drafts versus annual-copy semantics. Actual Node backfill-helper execution showed raw-promotion versus audit-preserving behavior. Planned scoped dry-run/manifest/conditional batch apply/rollback and T19–T22 checkpoints; no production scan/apply, source/reference edits, PR update or new suite/build.


## [2026-11-09] Query & Update | FM Reassessment annual implementation, backfill deferred

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], M6 index, memory and ticket plan/checklist/ship report. Implemented annual FMA/agency/category ownership, guarded ETag autosave/Confirm, published-only confirmed lifecycle, canonical FMAP consumers/producers, project-wide reassessment documents, latest Inherent, Executive Summary reference and original-FMA/PAM/audit isolation. User explicitly deferred every backfill operation/runner; no new container, git/deployment/shared business write. Full frontend2467/worker1048/reference8067 pass; Functions2928 pass with one untouched fake-timer timeout. Actual local HTTP Core and authenticated compiled-UI read-only smoke recorded with explicit external-fixture/live-infrastructure limits; full parallel specialist reports/resolutions and no-blind-data-rollback plan persisted. Production remains NO-GO pending data readiness, B4, red suite, dependency/live integration/human gates.


## [2026-11-09] Query & Update | Current Reassessment code flow and Confirm lifecycle coupling

Traced current page facade, annual autosave/rating Core writes, canonical FMAP resolver, document transport and annual workflow ordering in [[M6 FM Reassessment Revamp Ticket 1535931]]. Noted open-screen assignee start side effect and every successful rating Confirm attempting V2 annual-task confirmation without frontend all-category aggregation; data commit is independent of workflow result. Actual source-helper Node probe verifies published-vs-draft resolution and published-only confirmed next-year copy, with external Cosmos isolated. Clarified saved plain annual fields versus managed publication carry; no application changes, new tests or shared-data writes.


## [2026-11-09] Query & Update | Reassessment first-save fix and actual Chrome persistence

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, memory and ticket flow/plan/checklist/ship evidence. Fixed missing-annual-record rating first-save and facade late-read/version adoption after behavioral RED;81 focused frontend/13 Core tests and build pass. Full frontend2490success/17skips reached TOTAL but runner timed out during exit. Actual Chrome reproduced old DEV nested-field/category metadata400, created/read/reloaded linked DEV CRA, and proved all three ratings plus local Accept And Document creation/reload on real local Functions/Cosmos. Warmed only one real M3 agency relation into Redis localhost create-only; preserved user-selected identity, intervening runFunc=true and replacement host. Recorded published-default reload versus saved draft; no Confirm/Submit/Temporal success, production writes, deployment, commit/push or backfill claimed.


## [2026-11-09] Query & Update | Synchronized Reassessment backend retest passes locally

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, memory and ticket flow/plan/checklist/ship evidence. After user synchronization, actual localhost7071 native UI PATCHes for both nested confirmation paths and categoryAssessments returned200/ETag; reload GET200 proved persistence/publication retention. Three restoration PATCHes200 plus another reload restored original managed data. No code/config/identity changes, Confirm/Submit, snapshot deletion/first-create POST retest or backfill. Corrected present-tense remote400 claims: that evidence is historical; current remote deployment was not retested.


## [2026-11-09] Query & Update | Reassessment independent edit states and queued autosave

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, memory and ticket flow/plan/checklist/ship evidence. Reproduced all-three disabled flicker in actual Chrome and input loss with3 failing logic regressions. Implemented new-page field pending/Confirm separation, continuously editable Summary, coalesced serial upper/rating writes, canonical-version acknowledgement, explicit conflict retry and context isolation. Native rating-first/Summary-first typing preserves focus/latest data, PATCH200, max concurrency1 and reload/publication integrity; raw values restored without Confirm/Submit. First full frontend2494pass/17skip, final build/lint pass. Shared legacy/auth/backend/reference/worker and user runtime untouched; no new record, deployment or backfill.


## [2026-11-09] Query & Update | Final independent-field verification boundaries

Final source: focused71 tests exit cleanly; full frontend reaches TOTAL2494success/17skip but command times out after240s, so no clean final full-CI claim. The same symptom was recorded before this fix; no unrelated runner/config change or unchanged rerun. Final build/changed-file lint pass; final-source native probe retains Summary focus and true/false/false disabled states, PATCH/restore200. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], memory and ticket verification notes; isolated proof tab closed, original user tab/runtime preserved.


## [2026-11-09] Query & Update | Coordinated FM Reassessment draft PR handoff

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, memory and ticket handoff/checklist evidence. Published frontend109498, Functions110417, cross-project worker110416 and reference110415 into dev; API verifies all Active/draft/ticket-linked with correct commits and autocomplete off. Isolated unrelated branch history and preserved local config/runtime; retained dev cancellation guard, migrated legacy pending feedback and made the enabled-policy header test context explicit. Final frontend2516pass/17skip clean exit and build pass; Functions260ticket contracts, worker1080full/build and reference8067full pass. Full Functions CI and live integrated-browser/transport are not claimed; no deployment, merge, backfill or production approval.

## [2026-11-10] Query & Update | Reassessment Figma documents dialog and shared table

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Figma Design Inventory]], index, ticket evidence/checklist and memory. Read all three requested Figma nodes through existing authenticated read-only MCP; reuse FMA chip/upload widgets and `shared-table` without FMA persistence/workflow orchestration. Native Chrome covers actual table/collapse/scroll and dialog controls/validation/focus/file-chooser cancellation; final build/lint/format pass,42 existing contracts plus1 disposable row-rendering smoke pass (43 total), smoke removed. No real file Save/upload/copy, PR update, deployment or backfill; user environment/runtime and production gates preserved.

## [2026-11-10] Query & Update | Clean Reassessment filenames and confirmed reference deletion

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Figma Design Inventory]], index, ticket flow/checklist/evidence and memory. Figma31624:489004: hide only the UUIDv4 storage prefix in display labels; retain real URLs/names; replace Open with a permission-gated delete icon and common confirmation. Delete soft-deletes project-scoped Reassessment metadata only, preserving SharePoint files. RED filename regression,57 focused contracts, full2509pass/17existing skips with clean exit, build/lint/format and isolated rendered interaction smoke pass. Live local project has no document rows; no real deletion/remote transport claim, PR update or deployment. User runtime and backfill/production gates preserved.

## [2026-11-10] Query & Update | Publish document UI to existing Reassessment PRs

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, ticket evidence/checklist and memory. Frontend082ca3ff0 excludes environment; carried onto existing dev-integrated PR source as38f57ec43 and non-force pushed to109498. Full2531pass/17existing skips exits cleanly; production build and normal lint/format hooks pass. Other three PR sources already contain their ticket changes and remain unchanged. Final Azure readback08:35:21Z verifies all four Active drafts targeting dev, linked1535931, with expected SHAs and no autocomplete. Local runtime/other branches preserved; no merge, deployment, real document deletion or backfill.

## [2026-11-10] Query & Update | Inherent FMA parity, saved draft/Confirmed split and runtime blocker

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], Figma inventory/index, ticket plan/flow/checklist/evidence and memory. Inherent reuses canonical FMA table/grouping/indicators; native PNG project sector3200 resolves missing primarySector and now matches FMA. Latest user contract shows saved root drafts plus separate Confirmed publication; category raw projection corrected without changing official consumer policy. RED cases and76 scoped checks pass, disposable UI tests removed, final full2514pass/17existing skips/build/lint/format pass. Feature Functions30 contracts pass, but browser's remote DEV annual GET strips ETag; local7071 is root prd. No remote-error replay, config/runtime change, validation bypass, live Confirm, push/deploy/backfill; backend runtime decision pending.

## [2026-11-10] Query & Update | Approved feature-local aggregate draft save acceptance

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, ticket plan/flow/checklist/evidence and memory after the user selected local feature Functions. Replaced root-prd7071 with complete a9afc8d4 worktree/named service m6-1535931-feature-api, symlinked existing settings without copying secrets, and set local-only runFunc=true. Canonical annual GET includes ETag; real Chrome pre-mitigation and Overall Control draft PATCH200/reload succeed while publication stays empty. Restored pre-mitigation High; explicit Overall Control Moderate smoke draft remains, both flags false. Three draft writes/audit history, no Confirm/Submit/CRA creation, guard bypass, deploy/backfill or PR push. Remote DEV's earlier missing-version contract remains a separate release gate. Source test/build results predate only the local routing switch; no false rerun claim. Rollback/runtime ownership recorded.

## [2026-11-10] Query & Update | Move Overall publications to old Reassessment header positions

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, ticket plan/flow/checklist/evidence and memory. Both Overall cards now show published-only Risk Rating beside collapse in the header; only their two under-input Confirmed rows are removed, keeping14 CRA footers and draft/save/Confirm logic. Native collapse/reopen and768/1024/1304px containment/center alignment pass; new production build, scoped ESLint and formatting pass. Existing lifecycle500/badge/tracking console messages remain outside layout scope. No explicit data writes, config/runtime changes, tests added/full-suite rerun, commit/push/deploy/backfill.

## [2026-11-11] Query & Update | Left-align Reassessment risk selector and Confirmed rows

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, ticket evidence and memory for the user's screenshot correction. Two shared CSS justification changes left-align selects/Confirm and CRA Confirmed labels while preserving vertical centering, header publications and persistence logic. Native16 controls/14 Confirmed rows have0px left/vertical-center offsets; build and CSS formatting pass with existing warnings. No new tests/full-suite rerun, explicit data writes, config/runtime changes, commit/push/deploy.

## [2026-11-11] Query & Update | APFS AEFS deleted document fetch and frontend filtering

Added [[M6 APFS AEFS Deleted Document Visibility]] and linked the M6 index. The shared Documents service now fetches all metadata within project/type/monitoring scope, filters deleted rows before exposing active-only state and leaves callers unchanged. Two RED/GREEN regressions, full Angular 2516pass/17skip with clean exit, production build and changed-file lint pass; disposable actual-service smoke checks APFS/AEFS filters, legacy visibility and deletion, then is removed. Isolated localhost browser reaches ADB authentication; no authenticated rendering, real API transport, commit/push/deployment claim.

## [2026-11-11] Query & Update | APFS AEFS review audit subsection labels

Updated [[M6 Audit Genie Review Audit Trail]], M6 index and OpenWiki. APFS/AEFS review dialogs provide loaded-row subsection context so response/textResponse and comment audit labels include C.2/C.3-style question codes. No extra fetch, ID parsing, historical-data rewrite or Management Letter change. RED/GREEN history regression, four focused processor tests, production build and final changed-file lint/format pass. Disposable actual-dialog/browser smoke verifies both families with fixture API data; isolated debug DOM/screenshot shows 1spec/0failures, then scaffold/browser/service are removed. Authenticated real API transport, commit/push and deployment are not claimed.

Final audit-subsection verification: initial full suite exposed only two exact dialog-config forwarding assertions; removed those obsolete wiring tests rather than re-pinning implementation shape. Final full suite exits cleanly with 2,515 passed/17 skipped; all seven affected TypeScript files pass changed-file ESLint/Prettier. Production source unchanged since the successful build and actual-dialog browser smoke.

## [2026-11-11] Query & Update | Publish APFS AEFS review audit subsection PR

Published [m6 PR110653](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110653) into dev, commit9330d9e6b on fix/1540300-review-audit-subsections. Temporarily linked Incident1540300 without resolving/changing state. Isolated latest-dev worktree:2303pass/17skip, build/lint/normal hooks pass; uploaded fixture screenshot included in Markdown PR description. API readback confirms Active/non-draft/mergeable, exact seven-file audit scope, source SHA, ticket link, no autocomplete or automatic ticket transitions. Source workspace/index and deleted-doc/Reassessment/environment changes preserved; temporary publishing worktree removed. No merge/deploy.

## [2026-11-11] Query & Update | Publish all owned Reassessment follow-up code to PR109498

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, ticket plan/flow/checklist/evidence and memory. Root cb29c10ed/723d02b81 commit16 feature-only files with normal hooks; carried onto existing PR source as f60f50c03/c2fb40ce3 and non-force pushed. Integrated build/lint/format pass; all2536 test cases succeed/17existing skips but process hangs after TOTAL and times out300s, explicitly disclosed rather than reported as clean green. Markdown scope replaces old published-default UX and retains companion/history/release gates. API02:28:37Z confirms Active/draft/dev/ticket1535931/exact c2fb40ce35262454e81b2039ec24ad134520e9cd/no autocomplete. Other three PRs and unrelated source/config/runtime preserved; no merge/deploy/backfill or new data writes.

## [2026-11-11] Query & Update | Read-only ML section C overwrite investigation

Added [[M6 Incident 1540300 ML Section C Reprocessing]], index and memory. User requested diagnosis only for e96dc004… versus d67a8bf8… in E-056283-001. Actual prd-source importer in-memory probe proves3→1 leaves new1+old2+old3 and2→empty retains all old; equal counts overwrite even completed/manual-flag rows and other monitoring remains isolated. C uses apfs-ai-review-output, not protected A/B checklist. Read ticket/comment/two screenshots; production-specific payload/row comparison remains blocked: isolated browser login, expired API token/no CLI app consent, Cosmos firewall403. No source, workflow or production-data changes, permanent tests or fix.

## [2026-11-11] Query & Update | Explain historical CRA category risk source

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index. Historical5f13ca13 selects first core:control-risk row per agency/category, badge from publish.riskRating and draft from root riskRating; update/Confirm target the same row. Exact-selector execution proves order dependence rather than latest/max aggregation. Current retained old layout shares the migrated service and annual agency.categoryAssessments source, not historical storage. No application edit, test creation or external data read/write.

## [2026-11-11] Query & Update | Confirm ML reprocessing stale tail in production

Updated [[M6 Incident 1540300 ML Section C Reprocessing]], index and memory after user restored dedicated production sign-in. Scoped app GET responses prove both monitorings originally used identical ML MD5. Target e96dc004… replacement jobcc4b649f… uses AADB ML; C audit has five old Creates on2026-10-28 and only row1 system Update on2026-10-29 12:01:14UTC. Current state is new row1 plus old-file rows2–5; row3 was manually cleared later and all rows now approved/completed. Confirms upsert-without-stale-cleanup cause, not whole-result failure or automatic IA identity collision. Archived raw bodies401/unread, explicitly limited. No application code, workflow, ticket or production-data mutations; no fix.

## [2026-11-11] Query & Update | Discuss2026 baseline migration with separate draft/publication state

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and memory. User proposes year2026-only legacy conversion and first-control-risk category values, discussion only. Current model supports separate draft/published/confirmed; existing published-only rollover helper would lose pending drafts and is not the baseline utility. Verified old category flag aggregates any false across the group, unlike first-row value selection; flag policy remains open. Source/type scope, duplicate target detection, captured first-row order and invalid/missing state reporting are proposed safeguards. No application code, tests, production queries/writes, migration execution or PR changes.

## [2026-11-11] Query & Update | Pause ML fix and prepare BA scenarios

Added [[M6 Incident 1540300 BA Clarifications]], linked incident/index and updated memory. User explicitly paused implementation and requested the easiest root-cause explanation plus BA scenarios. Copy-ready confirmed cause: new row1 imported but old2–5 not removed. Twenty-six scenario groups cover AI result shape/count, manual field/subfield/empty edits, edited surplus rows, Complete/Approve ambiguity, positional identity, replacement versus supplement, retries/order/concurrency and partial persistence. Verified completion sets all aiGenerated flags false, unlike actual edit provenance; no final business policy inferred. No application code/tests, production cleanup or reprocessing PR changes.

## [2026-11-11] Query & Update | Confirm legacy sync and first-record migration policy

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and memory after user clarified category-level risk synchronization. Verified pre-a49d5a9 rules sync peer control-risk draft risks/FMAP copies and, on confirmed=true, peer flags plus FMAP/PAP ratings. Resolved earlier question: baseline migration copies draft/publication/confirmation from the same first record, not an aggregate of peer flags. No assumption of identical peer publications, raw-to-publish promotion or production consistency. Still discussion only: no application code, tests, production query/apply or PR changes.

## [2026-11-11] Query & Update | Review remaining2026 migration concerns

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index without reopening first-record state selection. Concerns cover source/type identity versus year-only stamping, duplicate annual targets, first-row order/source ids, invalid confirmed/publication state, rerun/concurrency protection and legacy-write cutover/cache/audit/conditional rollback. Dry-run/backup/manifest/batched apply are recommendations, not delivered utilities or production findings. No source/code/tests, production query/write or PR changes.

## [2026-11-11] Query & Update | Confirm exact source filter for2026 baseline migration

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and memory. User explicitly limits FMA/agency year2026 migration to createdFrom exactly fm-reassessment. Missing/other sources and original FMA stay untouched; first matching control-risk supplies all category state. This resolves source-scope ambiguity, not other dry-run/data-quality/cutover gates or authorization to implement/apply. No application code, tests, production queries/writes or PR changes.

## [2026-11-11] Query & Update | Accept no duplicates and clarify remaining migration examples

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and memory. User confirms no duplicate data; removed that open concern without rechecking production. Hypothetical A/B ordering example distinguishes synced draft values from differing publications; High/Low/false remains valid while High/Low/true violates the new confirmation invariant. Examples are explanatory, not observed production defects. No source/code/tests, production query/write, new selection policy or PR changes.
## [2026-11-11] Query & Update | Execute imported-local2026 baseline dry-run

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, ticket evidence and memory after user authorized read-only localhost data evaluation. Core GETs returned524FMA/76agency/3,831control-risk in exact source scope. Exported `/tmp/m6-1535931-baseline-2026-dry-run.json`:497existing FMA-year rewrites,91mapped category entries,1,707unmapped groups/728missing agency keys,184blank-category skips and2local projected target collision groups; production provenance/duplication not inferred. Actual backend state checks run offline accept590/600, reject8FMA+2agency; source hash unchanged, exact copies and in-memory idempotence pass. No application code, production query, HTTP mutation/business write, dependency install, apply runner or PR change. Normal GET cache warming and annual year-immutable PATCH constraints documented.

## [2026-11-11] Query & Update | Export complete baseline dry-run issue review

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, ticket evidence and memory with `tasks/1535931/dry-run-2026/issues.md` and10complete CSV inventories. Includes all44invalid category sources/8FMA,108issue occurrences,1,707missing-target groups,305divergent groups with1,213peer rows and overwrite/skip/No Data/watchlist inventories. Source-year mismatches are disclosed without inferring historical semantics or changing first-source policy. Independently parsed every saved CSV, verified counts, code/source coverage and links. No new API/production read, business write, application code, apply or PR change.


## [2026-11-11] Query & Update | Review proposed full ML section C replacement

Updated [[M6 Incident 1540300 BA Clarifications]], incident/index and memory. User proposes deleting all old C records and inserting new values on explicit ML re-upload, superseding field-preservation discussion; asks for concerns, not implementation. Source and captured snapshot show22completed A/B rows keep the ML page locked even after C replacement. Recorded manual-edit warning, valid-result/empty-result distinction, latest-job/retry ordering, precise monitoring/C-only scope, atomic snapshot/audit/cache consistency and replacement-versus-supplement trigger. No new production request, code/test/data change or PR.

## [2026-11-11] Query & Update | Record FMA duplicate resolution and clarify missing agency targets

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, issue report and memory. User confirms removing one E-056223-001 same-year FMA duplicate in local/production; accepted without rechecking or guessing surviving ID. Original snapshot preserved; E-053290-002's2025+2026 forced-baseline collision remains conceptually separate. One read-only local GET for E-052028-004 agencies returns200/empty array, explaining why valid Substantial/confirmed category source has no parent target. No creation, FMA rescan, production read/write, application code or PR change.

## [2026-11-11] Query & Update | Approve missing-target creation, No Data and blank-category skip

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], issue report, index and memory. User approves creating missing Reassessment agency/year2026 targets, treating exact empty-string ratings as No Data and skipping records without category. Confirmation preservation still needs clarification for true with no valid publication: real backend validator on an offline clone rejects retained true409 and accepts false with the nonempty draft unchanged. No flag/data write, target creation, new API read, application code or production apply.

## [2026-11-11] Query & Update | Finalize No Data confirmation policy

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], issue report, index and memory after user explicitly selected confirmed=false for No Data publication. Nonempty draft is retained, no publication fabricated, valid-publication confirmation preserved. This closes the confirmation edge for the approved create-missing-target/empty-as-No-Data/skip-blank-category policies. Offline actual-validator probe already proves No Data/false accepted versus No Data/true409. No utility implementation, normalization/data write, target creation, new API request or production apply.

## [2026-11-11] Query & Update | Preserve existing years and fill only missing year

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], issue report, index and memory. User proposes keeping existing year; recommended policy assigns2026 only to absent/null/empty year and new agency targets, superseding forced-year projection. E-053290-002 retains distinct2025/2026 records. In-memory year-only preview on retained snapshot finds0FMA/65agency additions, preserves every existing year, replay0 and unchanged source hash. Old-year FMA is not automatically copied into2026. No new API read, source/data write, full refreshed dry-run or production apply.

## [2026-11-11] Query & Update | Run refreshed full-rule migration dry-run V2

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, ticket reports and memory after fresh local source-only Core GETs. Plans0FMA year changes,8FMA flag updates,74existing agency updates,728new agencies,1,798category entries and184skips. Actual state-only validation1,328pass, canonical lookup1,752published/46No Data, source/year preservation and zero-change replay pass. Exported full V2 JSON/six CSVs and independently parsed all CSVs. Fresh API source still contains two E-056223-001/2026 IDs despite accepted deletion report; recorded source-alignment notice, no re-deletion/production check. Ordinary create validator rejects713preserved-publication seeds, requiring approved migration write seam. No business/API mutation, application code, permanent runner, PR change or apply.

## [2026-11-11] Query & Update | Recheck FMA reader and explain migration creation guard

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, issue report and memory. Requested fresh FMA GET returns524active/two E-056223-001/2026 IDs; no failure of user-reported deletion inferred. Runtime sockets prove feature worker connects tolocalhost8081; Core uses core/fma/direct annual GET, not Redis fallback. Actual offline minimal create-validator example accepts draft-only and rejects preserved publication/true400, explaining user-flow versus trusted migration writes without changing data rules or requiring re-Confirm. Exported fma-recheck.json. No production read, business write, application code, API mutation or apply.


## [2026-11-11] Query & Update | Implement approved ML Section C replacement and rereview

Updated [[M6 Incident 1540300 ML Section C Reprocessing]], [[M6 Incident 1540300 BA Clarifications]], index/memory and backend README. User approved full C replacement/manual-discard, rereview, upload warning, safe validempty/error handling and precise scope; declined late-callback guard under sequential UI gating. Implemented Cosmos snapshot batch, ML A/B reopening/manual preservation, scoped Redis HSCAN/MULTI and deletion-audit recovery after failures, canonical audit source-container normalization, request/document-createdDate selection across reload and persisted-job ML selection on retry. Actual local Cosmos/Redis conflict/replacement/empty/cachefailure/retry/other-IA/audit smoke passes; source-copy mutation caught.55focused backend/48Angular tests pass; full frontend2,537pass/17skip but runner times out afterTOTAL SUCCESS. Final related backend61suites/781tests pass with1existing resetWorkflowTask timeout; earlier full additionally has3failures against already-dirty fetch-m6-data script. Production build/lint pass, existing4.12MB/CommonJS warnings disclosed. Temporary UI harness/scripts/config and synthetic local records cleaned. No production write, commit/push or reprocessing PR update.
## [2026-11-11] Query & Update | Confirm clean FMA and review deployable e2e utility

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, plan/checklist/report and memory. Latest local FMA GET523/no duplicate/year missing; E-056223-001 keeps9e26b8c6-4b35-46ef-b873-c7e2f4193cdf, source notice closed. Saved latest JSON; FMA-only projection retains8No Data flag fixes. Reviewed existing migration/e2e dispatch, server-held keys, auth helper, timeout and direct Cosmos patterns; actual old helper promotes pending draft, so proposed distinct op with scoped dry-run/apply/batch/ETag/cache/audit/recovery. JWT gateway/LOCAL and coordinated reader deployment remain production checks, not verified vulnerabilities or new business requirements. No production request, business/API mutation, application code, permanent runner or deployment.

## [2026-11-11] Query & Update | Clarify standalone one-call migration utility

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, plan/report and memory. User explicitly requires a new independent utility and one e2e-tool apply call for the entire scope. Removed mandatory operator batch/cursor/resume, two-phase production calls and pilot-then-full invocation from current design. Fresh preflight/backup/apply/cache/audit/verification and any pagination execute internally in the same request; normal success returns one final summary. Partial Cosmos failure and actual HTTP timeout remain explicit constraints, not permission to substitute background workflows. No business-rule change, implementation or API/production write.

## [2026-11-11] Query & Update | Publish incident1540300 frontend/backend dev PRs

Updated existing [m6 PR110653](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110653) at `411f6cd348f1bf897947ed1deb38b0955dba91f1` and created [m6-functions PR110744](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110744) at `7b80bedd3bdcdbc8e0890d4f3b9d47cb0df61c28`, both into `dev`, ticket1540300 linked, reciprocal Markdown descriptions and frontend screenshots. Remote readback verifies active/non-draft/conflict-free, autocomplete unset, exact source commits and14frontend/7backend file scope, excluding Reassessment/environment/dependency/build/fetch-script edits. Exact isolated branch full suites exit cleanly: frontend2,327passed/17skipped; backend248suites passed/1skipped and3,071tests passed/18skipped. Focused48/55tests, frontend build and normal commit hooks pass. Original dirty-workspace failures remain separately documented. Updated [[M6 Incident 1540300 ML Section C Reprocessing]], [[M6 Incident 1540300 BA Clarifications]], [[M6 APFS AEFS Deleted Document Visibility]], [[M6 Audit Genie Review Audit Trail]], index and memories. Both isolated publication worktrees removed normally without force; original dirty workspaces preserved. Ticket remains Active; no merge, auto-complete, deployment, work-item transition or production cleanup.


## [2026-11-11] Query & Update | FA split identity PRD audit
Updated [[M6 FA Split Identity Plan from Dev]]: implementation absent from fresh Functions e11293be and worker4ae5790 origin/prd tips; no deployed-artifact check.

## [2026-11-11] Query & Update | FA split identity DEV audit
Updated [[M6 FA Split Identity Plan from Dev]]: code including no-flag version is present in fresh Functions81ccfe19 and workerf6ff7f6 origin/dev; runtime deployment not checked.

## [2026-11-11] Query & Update | Create incident1540300 PRD companion PRs

Created frontend [PR110791](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110791), branch `fix/1540300-review-audit-ml-prd`, tip `c58db1e1f60f15f533c8d4720ee565ad6bc294c4`, and backend [PR110792](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110792), branch `fix/1540300-ml-section-c-prd`, tip `c9cd7b1b147c589186bb5dc16ca1c04997c96145`, both targeting `prd`. Clean cherry-picks preserve patches from completed dev110653/110744 without unrelated dev ancestry; remote scope14frontend/7backend files and exact commits verified. Both active/non-draft/conflict-free, autocomplete unset, ticket1540300 and reciprocal companion links verified; frontend screenshots retain fixture/authentication limits. PRD frontend2,216pass/21skip and build/lint pass; backend55focused pass/lint pass. Full backend3,003pass/1failure/18skip: resetWorkflowTask.test.js:631 timeout reproduced on untouched prd e11293be, disclosed in PR, not modified or excluded. Ticket already Resolved since10:00:22.38Z; no transition performed. Updated [[M6 Incident 1540300 ML Section C Reprocessing]], [[M6 Incident 1540300 BA Clarifications]], [[M6 APFS AEFS Deleted Document Visibility]], index and memories. Removed all three isolated PRD/baseline worktrees normally; original dirty workspaces preserved. No PRD merge, auto-complete, deployment or production cleanup.

## [2026-11-11] Query & Update | Export supplied ML response as Section C JSON

Created workspace `output/apfs-section-c-e96dc004-91a4-42e2-92ba-89f5e06681e0.json`: one mapped record for core/apfs-ai-review-output, project E-056283-001 and the incident's target monitoring. Executed the actual current pure builder with local master reference data, preserving nested evidence, justifications, comments and aliases; JSON/mapping/IDs/flags/timestamps validated. Disclosed reference-label fallback for Internal controls and internal audit versus Internal Controls & Internal Audit and literal Other tag; no live-master parity claim. Timestamp1794391940 is export time, not historical job time. Updated [[M6 Incident 1540300 ML Section C Reprocessing]], index and memory. No code changes, DB/network writes or cleanup; later import/upsert alone does not delete old C tail or update A/B/cache/audit.

## [2026-11-11] Query & Update | Implement standalone one-call FM Reassessment migration

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and project index: new planner/guarded runner, strict e2e operation, full raw preimages/source pins and conservative recovery. Imported-local dry-run8FMA/74agency/728creates/1,798categories/184skips/0conflicts, no writes.134focused tests and scoped gates pass; isolated native one-POST846-target apply, actor provenance, replay and847-target conditional rollback/cache recovery exercised. Owned fixture services/page/namespaces removed. Parallel review closed code findings; production JWT/origin/gateway/audit-policy/version/edit-window gates remain. No deployment/push or imported-source/production apply; operator procedure in Functions README.

## [2026-11-11] Query & Update | Fix local7071 standalone migration registration

User-reported unknown-operation404 came from the older active ticket worktree, not migration data. Added only the two new services and registry/import/wrapper to that checkout; preserved settings/branch/shared helpers. Same URL explicit dry-run now200/success:true in804ms,0conflicts/failures/writes; syntax checks pass. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, memory and operator troubleshooting. Evidence saved in standalone-utility-live-7071-check.json. No manual restart, Apply, production operation or push.

## [2026-11-11] Query & Update | Publish standalone migration to existing ticket PRs

Functions110417 source advanced normally to440444c8a976c48b735ca3a970d7b5f507885a38 with exactly9owned utility/tests/e2e/runbook files; root ML/APFS/audit/settings/history excluded. Feature133tests/3suites, scoped gates/e2e build/normal hooks pass. Other three source commits unchanged; all4Markdown descriptions refreshed and Azure11:34:42.085Z verifies Active/draft/dev/ticket-linked/no autocomplete and exact sources. Actual7071post-push dry-run200/zero writes. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index/memory/tasks/evidence. No merge, deploy or imported-source/production Apply; production gates remain.

## [2026-11-11] Query & Update | Isolate aggregate Confirm feedback

Updated [[M6 FM Reassessment Revamp Ticket 1535931]]/index/memory/tasks: local three-file facade/template/logic fix separates per-field button feedback from serialized FMA writes, captures queued confirmation intent and invalidates it on edits/errors/navigation.2red regressions;43focused/182related pass, scoped gates/ng build pass. Native production-controls/real-services/in-memory-API smoke confirms sibling remains enabled and V1→V2→V3 publication,1spec/0failures/0console errors. App session needs SSO; no authenticated project claim. Temporary fixture/runner/tabs removed, no user runtime restart/business writes. No commit/push; earlier four draft PRs unchanged.

## [2026-11-11] Query & Update | Publish independent Confirm feedback fix

Frontend109498 advanced normally to35d4d1a32e4dba3477efd4a67e88510a3e7b7193: exact3files, excluding newer same-template loading removals/context/APFS/audit/environment/history. Integrated182related tests/build/scoped gates/normal hooks pass. Markdown refreshed; Azure13:47:41.583Z confirms exact source/description, Active/draft/dev/ticket-linked/no autocomplete. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index/memory/tasks/evidence; supersedes local-only status. No force/merge/deploy/runtime restart or data write.

## [2026-11-12] Query & Update | Synchronize local PR sources and park unrelated work

User selected clean sync with recoverable backups. Rootm6→feature35d4d1a32, rootFunctions→feature440444c8; only intentional frontend config remains dirty, reference/worker unchanged/clean. Stash6601e8c2(frontend19files)/4e8176fd(Functions16files), durable backup refs and old frontend backup branch retain all work/commits. Settings fingerprints match; API worktree detached at unchanged source, listeners retained. Root ng build passes and7071dry-run200/zero writes. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index/memory/tasks and local-sync-20261111T195647Z.json recovery manifest. No reset/clean/deletion/manual restart/remote operation/Apply.


## [2026-11-12] Query & Update | Remove unrequested success copy and explain missing annual snapshot

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index: removed two success/autosave helper messages locally without altering save/error/retry logic. Build passes; isolated production-fragment Chrome smoke verifies saved/saving/error/missing transitions; no authenticated transport claim. Read-only recent UI log/API evidence identifies E-053262-001 with2023reassessment and no2026snapshot; existing-year migration rule preserves this state. Generic guard wording is not evidence of a conflict. Temporary smoke cleaned; no business writes/commit/push.

## [2026-11-12] Query & Update | Create missing reassessment snapshots on first edit

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index/memory/tasks: user confirms zero annual rows are normal. Authorized current-year upper fields now edit without a record and create/readback once on first change, then queue conditional PATCHes; errors/conflicts/history remain guarded.156related tests pass (1existing pending), build/scoped checks and native actual-controls/in-memory-API smoke pass. No publication, automatic old-year copy, business writes or push. Disposable runner removed.

Follow-up in [[M6 FM Reassessment Revamp Ticket 1535931]]: reproduce/fix background refresh clearing first-create/readback failures by consuming absence proof before POST; explicit retry remains required. Final156related tests (1existing pending), build and scoped checks pass; artifacts1399/1401. No additional runtime/business-data mutation.

## [2026-11-12] Query & Update | Distinguish M3 local and M6 reference cache refresh APIs

Updated [[M6 Local M3 Redis Import]] and M6 index with verified7072M3/6380Redis versus7071M6/6379Redis boundaries, M3-to-M6 item sync, Cosmos-to-M6 Redis rebuild, M3's own selective Cosmos-to-Redis refresh and partition-index caveat. Recorded selective financing projection, stale-deletion/due-date side effects and runtime verification limits. Live registrations, read-only hash sizes, invalid-item400 and nonexistent-project merged200 verified; no valid refresh or business/cache write executed.

## [2026-11-12] Query & Update | Diagnose local agency403 and debounce reassessment text saves

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index/memory/tasks. LOCAL=true agency membership uses M6 Redis, not frontend M3; verified7project1026374 relations added HSETNX-only, preserving the prior row; helper now allows them and still rejects foreign IDs. No backend/role/production/snapshot change; local Cosmos-based merged endpoint remains separate. Added500ms Scope/Summary debounce with optimistic values and unchanged discrete/Confirm paths.6red regressions,57focused/162related tests (1existing pending), build/scoped checks and native501.1ms smoke pass. Disposable runner removed; no push.

## [2026-11-12] Query & Update | Push autosave follow-up to existing draft PR109498

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index/memory/tasks after user-authorized normal push35d4d1a32→d251e960f3847412342a85ec0229beb3f29f3462. Exactly7frontend files,401insertions/93deletions; environment/settings excluded, normal hooks pass. Prior162related tests(1existing pending)/build/native isolated proof retained, no extra full-suite/authenticated claim. Azure21:33:00.187Z verifies exact source/Markdown description, Active/draft/dev/ticket1535931/no autocomplete. Root only intentional frontend config dirty; Functions clean/no code change, local reference repair not pushed. No force/merge/deploy/Apply.

## [2026-11-12] Query & Update | Explain reassessment snapshot creation flow

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index with published seeding, Administration preparation, January 1 rollover and sparse first-edit creation. Verified Worker PR110416 e5592e3 publication hook remotely instead of treating root dev as feature source. Clarified embedded agency category states, plain-field versus published-rating carry-forward, preserved destinations, conditional writes and separate Temporal initiation. Exercised only pure annual record builders: official values copied with confirmation true and input objects unchanged. No database writes, job/workflow invocation, migration Apply or deployment.

## [2026-11-12] Query & Update | Clarify draft autosave and If-Match concurrency

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index: first POST→GET obtains the revision; subsequent PATCH returns the new revision; pending local edits queue behind FMA writes. Documented whole-document ETag scope, atomic Cosmos predicate,428/412 and explicit refresh/retry versus semantic merge. Real pure validator accepted matching ETag and rejected absent/stale headers with428/412; no DB writes or application source changes.

## [2026-11-12] Query & Update | Implement explicit FMA autosave conflict recovery

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and task code-flow for user-approved Load latest data versus Save my changes. Two agents supplied UI/regressions; services distinguish412/409, retain drafts, validate before discard/reset, refresh ETags for explicit pending-only writes and never replay Confirm. Additional red regression caught invisible failed rating choices; reactive pending projection preserves them. Native real-component/in-memory API proof covers dirty-form discard, sparse overwrite with fresh ETag, repeated rating conflicts, unchanged publish, zero completions/errors and mobile/keyboard actions. Actual authenticated tab redirected to SSO; no project data writes, push/deploy/Apply. Disposable smoke artifacts removed.

Verification/commit:235related tests pass,3pre-existing disabled legacy suites; fixed two existing fixtures for the new state contract, not production fallbacks. Production build/scoped lint/format and normal commit hooks pass with existing warnings. Local9d2cebafd contains11files/472insertions/55deletions; local environment excluded. No push/PR update/deployment or authenticated data writes.

## [2026-11-12] Query & Update | Push explicit conflict recovery to existing PR109498

User authorized normal fast-forward d251e960f→9d2cebafde00b15e6c03ae938bdd3216ea74e9b9. Azure readback verifies existing frontend PR109498/dev exact source, Active/isDraft=false. Draft state changed between pre/post reads; assistant only pushed/read metadata and did not modify draft/title/description/reviewers/target. Existing235related tests/build/scoped checks/native isolated proof remain the exercised evidence, not CI or authenticated transport proof. Environment excluded; no other repositories pushed, force/merge/deploy/data writes. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and task publication status.

## [2026-11-12] Query & Update | FA split identity targeted PRD PRs
Updated [[M6 FA Split Identity Plan from Dev]] with PR110882/110883, baseline-specific port/validation and unchanged baseline worker failure; no merge/deploy.

## [2026-11-12] Query & Update | Worker target corrected to main
Recorded workerMAIN PR110888, passing main-baseline tests and externally completed PRD PRs in [[M6 FA Split Identity Plan from Dev]]. No main merge/deploy or PRD revert.

## [2026-11-12] Query & Update | Remove identity-reset-spike
Recorded user-requested removal/launcher cleanup, e2d9ac3 in MAINPR110888 and passing tests/build in [[M6 FA Split Identity Plan from Dev]].

## [2026-11-12] Query & Update | Missing post-nomination workflows for 10015033-000

Added [[M6 10015033-000 Missing Post Nomination Workflows]] and index entry. Authenticated DEV browser confirms Completed nomination, published primary, empty setup API response, no six-family child instances and all Not Required switches locked after nomination. Source traces empty required-code early return and workflow-inferred UI defaults; exact Temporal execution remains unverified because Key Vault secret access is denied. Read-only investigation; no business mutations, reset, dispatch, code edits or tests.

## [2026-11-12] Query & Update | Check FMAP disabled Complete Setup bug 1551107

Added [[M6 FMAP Complete Setup Ticket 1551107]] and index entry. Read ticket rev2 and attachment; exact G1F setup is enabled in current DEV through direct/list navigation and screenshot-equivalent30-Dec date selection with backend writes intercepted. Reload verifies unchanged31-Dec persisted date/timestamp, incomplete setup and zero successful mutations. Served main-UVQOBOW6 last modified08:31:34UTC after report. No historical root-cause/fixed claim, code edit, deployment, completion or ticket update; previous document metadata repair paused for this user-requested investigation.

## [2026-11-12] Query & Update | Preserve Reassessment upload names and reject duplicates

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and existing task code-flow/plan/checklist for original filenames, no session UUID, FMA inline duplicate UI and preflight including legacy display names. Added opt-in Graph conflictBehavior=fail to prevent storage collisions/overwrite, based on official driveItem documentation.3red regressions;407related tests pass/3existing disabled, build/scoped lint/format pass. Actual MatDialog/file-input/SharePointService native smoke uses in-memory transport only and proves known duplicate0requests, storage409 unchanged contents/disabled Save and successful original-name save. System ChromeHeadless connection failed; managed Chrome150 Karma run completed407/exit0 with shutdown disconnect after TOTAL. Disposable artifacts removed; no push/deploy/live SharePoint or project writes.

Commit:local7d93fe4f8,15files/214insertions/120deletions; normal ESLint/Prettier hooks pass, environment/settings excluded. No push/PR update/deploy. Updated existing task/KB commit status; published9d2cebafd remains the last verified PR109498 source.

## [2026-11-12] Query & Update | Publish Reassessment duplicate-upload follow-up PR

For [[M6 FM Reassessment Revamp Ticket 1535931]], verified PR109498 already Completed and only commit7d93fe4f8 remains ahead of current dev. Normal push to new fix/1535931-reassessment-document-duplicates; created draft PR111003 → dev, linked #1535931. Azure readback confirms Active/draft, exact7d93fe4f84de2dfdb4af5bb12b8dae596afaa784 and15changed files. Local environment settings preserved/excluded, no force-push/deploy/data writes. Updated existing source note/index/task records; prior407related-test/build/browser evidence remains unchanged.

## [2026-11-12] Query & Update | Explain Processing FMAP setup rating source

Added [[M6 Processing FMAP Setup Risk Rating Source]] and index. Traced original CRA→setup creation, FMAP rating omission and annual-only published read projection without a stage branch. Actual TS function smoke proves no-annual null, publishedHigh over draftLow and omitted write rating; authenticated DEV10015033-000 Processing/Processing issues the annual-only query and returns empty agency/setup arrays. No create, data writes, source edits or permanent tests.

## [2026-11-13] Query & Update | Diagnose Reassessment agency-doc deletion error

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index. Traced UI set/deleted=true to Core reassessment document patch validator, whose mutable whitelist omits deleted and emits Document identity is immutable400. Actual exported-helper replay with a valid synthetic document reproduces exact400 while an allowed documentType edit succeeds. No source changes, database/network writes or real deletion. Required correction is a narrowly validated soft-delete operation, preserving identity and authorization; SharePoint file deletion remains out of scope.

## [2026-11-13] Query & Update | Fix Reassessment agency-doc soft-delete locally

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and existing task docs. Backend accepts only top-level deleted=true under existing authorization/identity guards. Core-handler primary/alternate tests fail400 before fix, then40related tests pass; persisted deleted metadata is excluded from filtered GET. Viewer/invalid/identity-edit requests remain rejected with no writes. Real-validator smoke, syntax/scoped lint/format pass; no Functions build script. No real document/SharePoint deletion, push or deployment.

Verification/commit follow-up:253Functions suites/3242tests pass,18skipped;4invalid-value regressions detect an inverted guard and40related tests pass after restoration. Local commit d36e130e,2files/44insertions/1deletion, normal related-test/lint/format hooks pass. No push/deploy; retained local host runs from a temporary ticket cwd and was not restarted/synchronized, so no live localhost loading claim.

## [2026-11-13] Query & Update | Publish agency-document deletion fix for bug1551268

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and existing task records. Verified bug1551268 title matches uploaded-document deletion failure; fetched Functions dev and confirmed only d36e130e/twofiles ahead. Normal push on fix/1551268-reassessment-document-delete and created Active/non-draft PR111051 → dev. Azure readback verifies exact d36e130e554778ab0a82e8687d7a113d969499d6, helper/Core-test scope and linked1551268. Markdown description includes existing verification/deployment limit/rollback; no autocomplete, force-push, merge, deployment or runtime reload.

## [2026-11-13] Query & Update | Verify access to all FM Reassessment query tickets

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index with saved query19181637-07f5-4f5c-b090-c40b471515a3, Shared Queries/M6/FM Reassessment bugs. Ran saved query and fetched all23work items with explicit repro/severity/assignee/state/comment fields; batch defaults otherwise omit these details. Dated snapshot19New/2Resolved/1Closed/1Pending Clarification. No comments/embedded screenshots opened, no ticket/code/PR mutation.

## [2026-11-13] Query & Update | Assigned Reassessment QA bug batch checkpoint

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and task records. Seven isolated implementation slices cover19assigned TODO bugs. User accepted1551107unrepro and chose original published FMA for1551455. Native DEV preview confirms15original CRA rows/10existing FMAP setups, presentation and isolated document-chip503→200retry without business writes. Build/lint and2761tests/17skips passed before native cold-creation discovery: raw project loading omitted canonical team permission context, so real direct URL remained disabled; correcting without bypassing guards. REG1533387waiting user SSO; no new PR, ticket-state change or deployment.

## [2026-11-13] Query & Update | Assigned FM Reassessment QA publication

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and catalog with PR111094/111095 non-draft,111096 Draft into dev;2770pass/17skip and native evidence boundaries. REG SSO complete; confirmed seven unresolved FMAP references and eight duplicate unlinked source pairs. Persisted full specialist reports/rollback and owner-decision prerequisites; no data repair/merge/deploy.


## [2026-11-13] Query & Update | Owner defers REG ticket1533387

Owner temporarily skips both FMAP recovery and original/annual lineage questions. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], task docs and PR111096 description; Draft/NO-GO retained, not fixed/risk-accepted.111094/111095 ready for review; no new code, data repair or deployment.


## [2026-11-13] Query & Update | Editable white document metadata1551434

Updated [[M6 FM Reassessment Revamp Ticket 1535931]]: user requires editable Agencies AND Document Type, white enabled cells, existing viewer guards. Native real GET/isolated save-failure/retry/reload and logged-in viewer proof observed.111095 completed; fresh follow-up PR planned against current dev, not a closed-PR push.


## [2026-11-13] Query & Update |1551434 follow-up PR111132 published

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and catalog: current-dev one-commit d7412eef,6files, Active/non-draft PR111132 linked1551434.2745tests/17existing skips, build/lint and native editor/viewer+isolated save/error/reload proof. Three specialists reviewed; coverage recommendations resolved. No live data write, merge or deploy.


## [2026-11-13] Query & Update | FM Reassessment revamp PR inventory

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index from live Azure DevOps: current revamp plus identified follow-ups has10created PRs,9Completed/1Abandoned/0Active, including5direct ticket links. Explicitly excludes earlier feature history;111132 nowCompleted and111096Abandoned.

## [2026-11-13] Query & Update | Original FMA SharePoint deletion differs from Reassessment

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index with shared component's conditional upload deletion, Graph DELETE transport, missing-filename/URL exclusions and locked versus other-error behavior. Actual component method executed in isolated Node/RxJS five-scenario smoke; no real SharePoint/Core write or source changes. Metadata service alone does not expose the preceding component-level file deletion.

## [2026-11-13] Query & Update | Current FM Reassessment CRA read flow

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index: exact-year canonical ratings versus cross-year show-all rows, M3/category skeleton, Core Cosmos annual reads, FMAP joins/dedupe, selected-year PAP remarks and current hidden Confirmed controls. Actual extracted selector smoke passed; no application/data changes or deployed-state claim.

## [2026-11-13] Query & Update | Reassessment stored-file deletion and Office identity

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and memory: user supersedes metadata-only deletion; exact Graph folder identity, Office Doc.aspx read proof, durable canonicalization before DELETE and partial cleanup/reload retry. Native writes isolated; keyboard/name/contrast verified; standard Graph DELETE uses recycle bin. Full review, runner-exit distinction and scoped rollback retained; no live destructive request/deployment.


## [2026-11-13] Query & Update | Publish Reassessment SharePoint deletion PR111177

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, memory, flow/checklist and full specialist/rollback report. Active/non-draft dev PR111177 linked1535931, exact c95c0936ff832ba2b32b0eb43251455c49376b44/9files verified in Azure. Final full2868pass/17existing skips exits0 with dots reporter; prior shutdown timeout disclosed. Production build/hooks/scoped lint and native isolated destructive-lifecycle/keyboard/name/contrast checks pass. No real file/reference/workflow writes, merge/deploy or legacy-source recovery. Owned preview/proof tab stopped; user runtime/settings/SSO preserved.


## [2026-11-13] Query & Update | Existing SharePoint deletion helper reuse

Clarified [[M6 FM Reassessment Revamp Ticket 1535931]] and index: removeItem deletes by relative path; the new scoped flow already reuses removeItemById after Graph identity validation. No claim that removeItem is broken; no source/PR change or live deletion for this explanation.


## [2026-11-13] Query & Update | Executive Summary guidance1551757

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, flow/checklist and memory from revision4/approved copy/QA screenshots. Existing shared textarea uses one placeholder for both input and tooltip; one page binding replaced, build/template lint/format pass, no value/autosave change. Native QA verification awaits user SSO in isolated visible Chrome with read-only guard; no PR/visual completion claim yet.


## [2026-11-13] Query & Update | Verify and publish Executive Summary1551757

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, memory, flow/checklist and scoped ship/rollback report. SSO completed after owned Chrome reopen; actual deployed old placeholder+tooltip fail approved comparisons, local-asset native preview passes both with unchanged field value and guarded writes. Published Active/non-draft dev PR111189 linked1551757, exact a12550054a3eedc62bb03a63299ce8956223bde2/one HTML file verified in Azure. Build/template lint/format/hooks pass; no permanent wording tests or unrelated behavior claims, merge or deploy.


## [2026-11-13] Query & Update | Reassessment file versus folder deletion concern

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and index: merged source looks up the parent folder with GET, validates the file facet/parent ID and deletes the file item ID only. Existing58SharePoint tests pass; folder results emit no DELETE. Generic low-level APIs and separate temporary permission-folder cleanup distinguished. No live deletion or source change; actual user's request/affected folder remains unidentified, so no claim that a reported incident is disproven.



## [2026-11-13] Query & Update | Five Reassessment QA fixes and prior deletion resolution

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, flow/checklist, full specialist/rollback report and memory. Three parallel implementation slices address five unique bugs; duplicate1552152 handled once. Core already writes document audit; frontend now discovers project/subtype IDs including deleted/all-year history and dispatches an isolated existing processor.2873tests/17existing skips, build/lint/format and guarded native UI/mixed-history proof pass; no live writes or remote REG-after claim.1551997 linked to prior merged111177/0486c8c2 and Resolved/Fixed rev4 verified. No new PR claim before publication.



## [2026-11-13] Query & Update | Publish five-ticket QA PR111194

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and task/ship records with Active/non-draft dev PR111194. Exact f7d3400a8e9f99e94316747c3f3acffb3d7a75e4/six files/five tickets/three screenshots/Markdown/no-autocomplete verified by ADO. Normal hooks and up-to-date rebase pass; preview and owned tabs cleaned up, unrelated services/user work preserved. No backend changes/PR, force-push, merge or deployment.1551997 remains Resolved on prior merged111177.



## [2026-11-13] Query & Update | Compare1535931 requirement history

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory after reading all45revisions/sixcomments. Isolated13-Nov changes37/40/41/42, distinguished formatting/admin revisions and11-Nov deferred scope. Single report, FMA inherent-row sources/readonly versus editable Overall Inherent, no-future-date and name updates documented. No feature-source change or compliance/rollback inference; prior annual-snapshot decisions remain authoritative pending owner reconciliation.



## [2026-11-13] Query & Update | Verify1552063/1551292/1551313

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], flow/checklist, full specialist/rollback report. Four mandatory controls and restored required field label use existing contracts; breadcrumb query encoded as path reproduced/fixed via queryParams; existing shared divider follows real7→5→7section changes, FM Action Plan card white. Full2874pass/17skips, build/lint/format/native QA click and presentation proof; no live business writes or expanded main-ticket scope. New PR publication pending, prior111194 Completed.



## [2026-11-13] Query & Update | Publish three-ticket QA PR111195

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and task/ship records with verified Active/non-draft dev PR111195, exact6b62d7cc800937b3bebfa79c98bf7f95361b9700/six files/three tickets/four screenshots. Full2874pass/17skips, build/lint/format/hooks and guarded real UI/Year7→5→7/breadcrumb click pass. Serialized only a missing same-ticket attachment after relation readback. Owned preview/tab stopped, unrelated/user work retained; no merge/deploy. Main-ticket history answer delivered separately.



## [2026-11-13] Query & Update | Compare1535931 requirements with implemented code

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory with seven-item source comparison and actual guarded DEV table observation. Existing1/3/4 and7logic distinguished from missing single-report policy2 and incorrect Inherent Entity/Project labels/descriptions/ratings5/6. No source changes, new tests, live writes or deployment certification.



## [2026-11-13] Query & Update | Implement1535931 items5/6/8

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and flow/checklist/full-review rollback report. Owner approved inherent labels/descriptions/rating mapping plus migrated disabled years only; two workers followed tests-first gate. RED5/85→GREEN85/85, full2877pass/17skips/build/lint/format and guarded native single/multiple-country/migrated/normal/direct-link proof pass. No live mutations/auth overrides; surrounding editable role explicitly not separately exercised. No extra single-report/backend/migration scope. Publication follows separately.



## [2026-11-13] Query & Update | Publish1535931 items5/6/8 PR111196

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and flow/checklist/full-review rollback record. Active/non-draft dev PR111196, exact697f139a9dc58c65f93ba42cb3c02b271889f72c/seven files/1535931/two settled screenshots verified in ADO.85focused/2877full pass/17skips, build/lint/format/hooks and guarded native shape/year tests recorded. No parent-feature resolution, live mutations, merge/deploy or extra report-replacement scope. Owned preview/tab cleaned up; user work preserved.


## [2026-11-13] Query & Update | Diagnose1551873 on tester REG project

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory with actual four-FMAP/zero-control-risk reads, including project-only real GET, native FMAP comparison and four-row controlled response projection. CRA driver/enrichment contract explains the empty table; source/year filtering alone is not the cause. No code, permanent tests, PR, migration or actual business writes. Original read-only REG view restored; historical reason for absent API data remains unproven.


## [2026-11-13] Query & Update | Resume1533387 root-cause investigation

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory. Actual REG1005624-000 has original/annual15risks, seven preserved FMAP links, but project/type and exact-linked-ID reads find no FMAP targets; project-only returns FC/FMC only. Agency-scoped guarded RED8visible→in-memory GREEN15visible proves the missing-target gate. Original Added badge checks ID presence, not existence. No source fix, migration/data repair, permanent tests or PR; historical deletion/migration cause remains unknown. Corrected raw network-guard lifetime assumptions; single-run probes cleanly blank/release their tab.


## [2026-11-13] Query & Update | Check1533387 creation timestamps

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory. Actual metadata places seven original risks on07-Oct12:28:50–51Vietnam, final modifications12:29:05–41, annual copies12:58:09; about37days old, predating ticket22-Oct. Current frontend creates FMAP by POST before linking the returned ID; existing IDs skip creation without checking targets. Source review is not a live creation test or proof of07-Oct deployed behavior. No code/data writes or repair.


## [2026-11-14] Query & Update | Diagnose1551445 with actual DEV reads

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and memory. Exact QA10014924-000?user=F9K has15original FMA risks/0annual risks/10resolvable FMAPs, normal CRA RED0visible. Relaxing only the control-risk GET source predicate yields an actual backend15record response and agency-scoped GREEN15visible with unchanged DEV assets. Draft/no-publish and FMA Not Started limitations recorded; no blanket all-years query proposed as a safe fix. No code/data repair/tests/PR or revival of abandoned111096.


## [2026-11-14] Query & Update | Clarify control-risk publication ownership

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory. Legacy Functions publishes individual original control-risk plus FMA aggregate; current Temporal publishes the FMA aggregate only. Corrected inference that missing row.publish proves unpublished FMA. CRA category Confirm remains agency.categoryAssessments publication, separate from per-action records. Source-only clarification, no code/data changes or completion action executed.


## [2026-11-14] Query & Update | Trace CRA before the revamp

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory with exact d06a626f2/5f13ca13b frontend boundary, legacy initializer and a9afc8d4/a49d5a9 cutovers. Old CRA reads per-action Reassessment copies, not fma.publish.controlRisks; category Confirm/initialization already created risk.publish.riskRating.09-Nov preparation now writes only FMA/agency ratings, leaving the same row reader without per-action preparation. Offline exact-function/AST smoke confirms old copies versus new no-risk-copy behavior and order-dependent first rating. Qualified earlier frontend-only diagnosis. No real lifecycle/data writes or source changes; probe removed, findings retained.


## [2026-11-14] Query & Update | Clarify Administration snapshot inputs

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] with the actual stageChanged+Administration trigger, separate Active-status notification, current UTC year and publication-source priorities. Clarified that no workflow-completion query guarantees source publication, category preparation still reads per-risk publication rather than the FMA aggregate, and same-stage Administration events do not normally reinitialize. Source-only explanation, no application/data changes.

## [2026-11-14] Query & Update | Explain AgentMemory repository

Added [[AgentMemory Persistent Memory for Coding Agents]] and indexed it. Recorded the repository's purpose as a local persistent-memory server for coding agents, including session capture, BM25/optional semantic recall, MCP/REST sharing, viewer/replay, and the distinction between session memory and the curated M6 wiki. No application or repository source changes.

## [2026-11-14] Query & Update | Compare AgentMemory with M6 Knowledge Base

Expanded [[AgentMemory Persistent Memory for Coding Agents]] with a capability comparison. Recorded that AgentMemory is an automatic session capture/recall layer, while the M6 Knowledge Base is the curated, source-backed and WikiLink-connected record; AgentMemory can complement but not fully replace it.

## [2026-11-15] update | Receiptify | PWA and confirmed-image lifecycle
- Summary: The user approved an installable PWA direction and changed confirmed receipts to retain structured data only; review images are deleted after successful publication through retryable cleanup.
- Pages: [[02 Wiki/Projects/Receiptify/architecture|Architecture]], [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]]
- Evidence: Conversation 2026-11-15; docs/spec.md sections 2–3; migration `0023_discard_confirmed_receipt_images.sql`.
- Status: confirmed decision / local implementation; browser E2E remains blocked by unavailable local Supabase Docker state.


## [2026-11-15] Query & Update | Review two-source CRA and dynamic Remarks revision

Recorded owner's revised contract in [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory: duplicated editable Reassessment Accept And Document rows; other rows from FMAP; ratings from agency snapshots. Verified completeSetup/PAP linkage and current selected-year remarks mapper, including quarterly recurrence and the setup-before-PAP persistence boundary. Open decisions cover intra-year current period, missing PAP fallback, Accept And Document remarks and historical live FMAP fields. No code/spec approval/runtime write or migration.


## [2026-11-15] Query & Update | Defer CRA Remarks questions to BA

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and memory: owner will consult BA, so all Remarks questions leave the active list. No default period/fallback/new-field decision or implementation is authorized by the deferral. Historical live-versus-frozen FMAP row content remains the only active non-Remarks question. No application/data changes.


## [2026-11-15] Query & Update | Clarify live CRA rows and schedule-year eligibility

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory: CRA row content is not annually snapshotted; Year compares a fixed scheduled date or an inclusive period-year interval. Removed the obsolete historical-freezing question and per-year-copy assumption. Only Show All polarity and unscheduled Accept And Document filtered-mode visibility remain to clarify. Remarks questions remain deferred to BA. No application/data changes.

## [2026-11-15] Query & Update | Approve CRA checkbox rules and save scoped specification

Owner approved both remaining source/filter rules: checked Show All bypasses schedule-year filtering; unchecked uses fixed-day calendar year or inclusive period-year range. Accept And Document remains visible in either state, independent of createdDate/legacy year. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and durable memory. Saved repository tasks/1535931/SPEC-cra-two-source.md as proposed for review; no application edits, tests, runtime business writes, migration or publication. Remarks questions remain deferred to BA.


## [2026-11-15] Implementation & Verification | CRA dual-source cutover, native acceptance hold

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and repository feature code-flow/checklist. Implemented independent retry-safe Accept preparation, live FMAP rendering, approved schedule filters, source-aware editing and conditional transition recovery; preserved annual ratings/BA-deferred Remarks. Closed specialist findings for source spoofing, shared promotion, prepared ETags, Year context, completion races/auth and demo preparation. Full frontend2794/backend3347 pass, scoped lint/build/syntax and isolated actual-helper smoke pass. Full backend lint remains65 unrelated errors/21 warnings. Native CRA proof awaits user SSO; owned login tab retained with persistent business-host blocks. No remote business writes, migration, commit, PR or deployment.

## [2026-11-15] Native Acceptance | CRA two-source filters, independent editing and Year gates

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, durable memory and feature delivery records after SSO. Authenticated Chrome passed five unique source rows, fixed-date/inclusive-period filters, Show All/viewer navigation, independent Accept PATCH/canonical v2/reload/original isolation, retained-component historical/current Year switching, live FMAP entry and creation permission gates. Browser API writes were intercepted into isolated fixtures; positive/negative role checks used explicit client membership fixtures after hydration, not assumptions from loading-state permissions. No shared business write, real workflow start, commit, PR or deployment. Full-suite/build/scoped-check results stand; unrelated repository lint errors and coordinated production release/preparation caveats remain explicit.

## [2026-11-15] Publication | CRA two-source dev PRs111219/111217/111218

Owner requested publication. Created Active/non-draft frontend111219, Functions111217 and reference111218 into dev; read back ticket1535931 linkage, exact source commits and15/13/16-file scopes, with local configuration excluded. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and repository feature records; companion descriptions cross-link and browser screenshots attach to ticket/frontend PR. Current-dev frontend2945 pass/17 skipped and production build pass; backend3408 pass/18 skipped/1 unchanged focal debug-mock failure, independently reproduced on pristine dev. Isolated Chrome copy-save/filter/Year/role proof re-passed; normal hooks passed. Original workspace preserved, owned tooling/worktrees cleaned. No merge, auto-complete, deployment or shared-data preparation.

## [2026-11-15] Query & Update | Explain original Processing CRA action outcomes

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory after owner clarified the required Processing CRA-to-FMAP sync. Inspected forward/reverse and mitigation-type reference diffs: existing outcome payloads retained; provenance guards isolate Reassessment copies without disabling original missing/null/FMA-source propagation. Documented that guards do not inspect phase and could block incorrectly tagged originals; no such bad data was established. No application/PR modification or runtime writes.

## [2026-11-16] Fix & Verify | Reassessment heading1552678

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory after reproducing the exact heading mismatch on authenticated local Angular with isolated read fixtures. Applied the explicit ticket wording to heading/section title/collapse accessible name only; preserved rating input and logic. Browser after-proof and production build pass, with zero business writes and budget/CommonJS warnings disclosed. No permanent copy test; isolated dev worktree preserves original workspace.

## [2026-11-16] Publication | Heading1552678 dev PR111237

Published Active/non-draft frontend dev PR111237, commitff51de4e31d8e909c45d1d580db2a30271b1a6c4, with normal hooks and before/after browser screenshots. Read back1552678 linkage and exactly one template file. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory. No merge/deployment/data changes. Owner additionally requested separate functional bug1552872; no scope mixed into heading PR.

## [2026-11-16] Fix & Verify | Accept transition requires no Setup Details1552872

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and code-flow after QA-link reproduction. Fixed reference section/eight field rules and guarded the inapplicable FMAP detail completion action; no setup-data clearing, original Processing-sync changes or backend production edits. Real-rule19-case suite proves9 failures on pristine metadata and19 pass with fix;69 sync cases and full frontend2945 pass, build/scoped lint/format pass. Both native isolated type transitions save canonical counterparts, survive reload and restore monitoring requirements; actual QA business writes blocked. Code/coverage reviews have no mandatory findings. Frontend/reference must release together; Functions is test-only.

## [2026-11-16] Publication | Accept setup1552872 dev PRs111247/111248/111249

Created/read back Active/non-draft dev frontend111247, reference111248, test-only Functions111249:1552872 links, exact2/9/1-file scopes and source commits verified, no local configuration/runtime backend changes. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and code-flow/checklist. Screenshots/companion links attached. Full frontend2945 pass, real rules19+sync69 pass, build/scoped checks/browser proof pass; full backend3433 pass/18 skipped/1 unchanged focal debug-mock failure disclosed. Runtime needs frontend + refreshed reference metadata, tests need matching reference checkout. Owned tooling/worktrees/downloads cleaned; original workspace preserved. No assistant merge/deploy/backfill. Earlier heading PR111237 observed Completed on dev by an external merge.

## [2026-11-16] Query & Update | Monitoring cleanup keep-checkbox deletion

Updated [[M6 Monitoring Cleanup Preserve Item Option]] and M6 index. PR107967 is completed into dev; current remote prd still omits the keep option in its handler and cleanup helpers. Isolated actual-helper VM smoke confirms APFS/AEFS preservation on current code versus deletion on the older PRD-worktree implementation, with ordinary deletion unchanged. User's selected environment/request and deployed package remain unverified; REG branch lookup failed and establishes no deployment fact. No business-data writes, implementation edits, tests, PRs or deployment.

## [2026-11-16] Fix & Verify | Five Reassessment QA fixes and1552911 annual-data hold

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and repository flow/checklist after four parallel implementation slices and independent code/security review. Corrected past planned-date Remarks, required Inherent control without sibling-save coupling, local nav width, Administration source choices/legacy labels and project-singleton report concurrency/reload behavior. Actual readonly QA evidence shows1552911 only has2024 FMA, no2026; no cross-year fallback/data mutation introduced. Full frontend2975 pass/17 skipped; backend3472 pass/18 skipped/1 unchanged focal debug-mock failure; build/scoped checks and isolated native/helper smokes pass. External API/role/SharePoint fixtures and no shared writes are explicit; owner annual-data decision remains pending.

## [2026-11-16] Publication | Monitoring item preservation PRD PR111274

User confirmed PRD and authorized a production-target PR. Published/read back Active, non-draft [[M6 Monitoring Cleanup Preserve Item Option|PR111274]] into prd: commit3c13af9b, exact four-file feature backport plus one obsolete authorization mock assertion removed. Backend3071 pass/18 skipped after supplying sibling reference fixture; actual-handler16-case smoke red on origin/prd and green on backport; dedicated Chrome proves APFS/AEFS keep and unchecked AEFS delete with sibling retention. E2E typecheck/build/scoped checks/hooks pass; local Node/envFile warnings disclosed. Original workspace retained; no merge/autocomplete/deploy/live cleanup or recovery.

## [2026-11-16] Publication | Five Reassessment QA dev PRs111275/111273/111272

Published/read back Active/non-draft frontend111275, Functions111273 and reference111272: exact19/5/2-file scopes/commits, intended five-bug links, companion links and screenshots verified;1552911 excluded as a data decision. Frontend rebased over unrelated intervening demo-color templates and full2975/17/build re-pass. Normal hooks and explicit test-path checks complete; backend3472/18/1 unchanged focal failure remains disclosed. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and flow/checklist. Owned temporary tools/worktrees/scaffolds cleaned; original workspace preserved. No merge/autocomplete/deployment/shared-data write. Owner annual preparation/data-team decision remains pending.

## [2026-11-16] Query & Update | Clarify1552911 selected-year data mismatch

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory:2024 published data versus no active2026 result, distinct original/Reassessment records, listing versus selected-year policy, lazy edit creation versus carry-forward. Runtime preparation/deletion history and migration responsibility remain unverified; explanation is not repair authorization. No code or shared-data changes.

## [2026-11-16] Query & Update |1552911 current-year Listing policy

Owner chose code-only current-year live FM Risk instead of annual-data repair. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, memory and flow/checklist. Corrected the review-discovered Q2 shared-map regression with separate annual/original/historical maps and real-helper combined coverage; focused75 and native actual/isolated/rebased Chrome scenarios pass, specialist closure approved. Actual DEV retains original and Q2 Substantial while live2026 is No Data.111275 is already Completed/source deleted, so a new follow-up dev PR is required. No shared business writes, migration, assistant merge or deployment.

## [2026-11-16] Publication |1552911 current-year Listing dev PR111322

Published/read back Active/non-draft [[M6 FM Reassessment Revamp Ticket 1535931|PR111322]] targetingdev, source8c503599, exactly five frontend files and1552911 association; no autocomplete. Completed111275 was not reopened. Final integrated frontend2975/17, build/scoped checks/hooks and rebased native three-source smoke pass; code/security/coverage closure approved. Two labeled real/fixture screenshots and confirmed resolution comment20290898 attach to the ticket. README, flow/checklist, wiki/catalog and memory reflect the owner-approved annual-only live rating with independent original and historical Q2 sources. No assistant merge/deploy/shared-data repair.

## [2026-11-16] Query & Update | Temporal failed execution ID reuse

Updated [[M6 APFS AEFS Workflow Start Utility]] and catalog with official Temporal reuse-versus-conflict semantics: ALLOW_DUPLICATE permits new runs after terminal Failed or Completed executions; FAILED_ONLY narrows eligible terminal states, while still-Running executions cannot duplicate. Rechecked current local monitoring starter's REJECT_DUPLICATE default, opt-in FAILED_ONLY and earlier Cosmos instance guard. No specific execution/deployed-policy diagnosis, source edits or runtime starts.

## [2026-11-16] Query & Update | Already-started on failed workflow restart

Updated [[M6 APFS AEFS Workflow Start Utility]] and index. User-reported skipped:already-started maps to caught Temporal already-started error; remote prd handler/starter contain opt-in FAILED_ONLY with default REJECT_DUPLICATE. Exact workflow ID, request flag, latest-run status and deployed package remain unverified. Distinguished restart checkbox from Keep monitoring item; no runtime starts/termination, code edits or policy changes.

## [2026-11-16] Query & Update | E-051337-001 authenticated APFS failure inspection

Created [[M6 E-051337-001 APFS Failed Workflow Restart Diagnosis]], linked [[M6 APFS AEFS Workflow Start Utility]] and catalog. User signed into test Chrome; observed run01a0eb36 terminal Failed at51 events, missing team-leader exception after generateApfsLetter/getProjectTeamLeaderId returned null. Exact WorkflowId equality search returned only that failed run; no active same-ID execution observed. FAILED_ONLY supports this terminal status, but actual rejected request flag/effective target/deployed handling remains uncaptured. Screenshots/history/list provide runtime evidence. No restart/reset/terminate/signal or data mutation.

## [2026-11-16] Query & Update |1551997 Cancel-before-Save upload

Read reopened QA comment/screenshots and preserved the prior111177 saved-document deletion history. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], flow/checklist, frontend README and memory: Reassessment selections remain local until Save, other shared consumers stay immediate, metadata retry reuses the uploaded URL and no compensating deletion is added. RED1/15, focused86, full2983/17/build/scoped checks and specialist closure pass. Authenticated QA REG was read-only; local candidate native Cancel/Close/Escape/Save uses explicitly isolated Graph/Core stores with zero shared business writes.

## [2026-11-16] Query & Update |1551997 Cancel enhancement dev PR111342

Published/read back Active/non-draft dev111342, source3523fc4d2b09bff1b43da7f9cdc0170a73e81852: exact six frontend/doc/test files,1551997 linkage, complete description and no autocomplete. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index, flow/checklist and memory. Attached two explicitly isolated-transport screenshots and comment20291647; no merge/deploy/live file write, ticket Active pending review/deployed QA.

## [2026-11-16] Query & Update |1551997 README exclusion

At owner request, removed only the README addition through dd6f0c33b53c842f2f327aaa3348c89f7860f09f and pushed to existing dev PR111342. Readback confirms five source/template/test files and no README diff; implementation unchanged, Markdown formatting passes. Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and memory; no merge/deployment or behavioral test rerun.

## [2026-11-16] Query & Update |1551313 FM Action Plan underline

Addressed latest QA comment20291794 with one scoped CSS declaration, preserving color, RouterLink, keyboard focus and previous card/group corrections. Native local-candidate RED/GREEN covers actual hover, focus/mobile and Enter-to-FMAP with isolated Core/no business writes; build/format/normal hooks pass, existing warnings disclosed. Published/read back Active/non-draft dev111353, sourcef8e111ed074a1db5136ff056a6b04cd3085b6be5, exactly one CSS file/no README, ticket/full description/no autocomplete verified; screenshot/comment20292098 attached. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and memory. No merge/deploy.

## [2026-11-16] Query & Update | E-048186-008 DEV FA Reset rejection

Created [[M6 E-048186-008 FA Setup Reset Diagnosis]] and linked the M6 catalog. Read-only Application Insights evidence shows09:17 replacement success, later already-started errors and09:29 project-specific active-instance rejection. Mapped frontend/backend split-identity Reset branches; no claim of confirmed orphan, worker mismatch or exact current binding. Browser login/relay, API401, listkeys/vault authorization, CLI app consent and Cosmos firewall prevent direct state inspection. No Reset replay, workflow/data mutation, source edits or deployment.

## [2026-11-16] Query & Update | Four FM Reassessment QA tickets

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory for1553595/1552488/1551456/1553272. Published/read back frontend dev111370 (13b868fd70a8f4eb3f7cd08c4dc91f32f84bfd43,10files,3ticket links) and Functions dev111369 (78345c8c4c12cc25e125162b9cbb04584356bc2f,2files,1553595), Active/non-draft/full descriptions/companion links/no autocomplete. Three screenshot attachments/four comments verified. Final frontend2998/17 and snapshot11/build/scoped checks/normal hooks pass; full Functions3475/18/one preexisting regional-focal debug-mock failure disclosed. Native constructor/hydrated-UI/description/inherent proofs isolate transport; actual REG reassignment already correct and guarded by regression. No README, merge/deploy or shared-data repair.

## [2026-11-16] Query & Update | FA Reset empty-instance correction

Updated [[M6 E-048186-008 FA Setup Reset Diagnosis]] and catalog to accept the user's current Get Instance observation (no active workflow). Executed existing source functions in memory: requireStartedWorkflowId accepts startWorkflowV2's202/accepted/temporalTimeout response, so Reset200 and replacement log do not prove Cosmos persistence. The36s deployed call fits, but does not prove, that timeout branch. Earlier active-instance log is historical; current Temporal state and missing-persistence cause remain unverified. No Reset/start/terminate, production write, source change or permanent test.

## [2026-11-16] Query & Update |1554227 Accept mitigation hyperlinks

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory. Actual REG1005708 showed6 Accept primary hyperlinks; canonical-type-gated plain text now retains normal FMAP links and separate recovery controls. Native candidate verifies no Accept link/focus/navigation and no business writes. Full frontend2998/17/build/scoped checks/normal hooks pass. Published/read back Active/non-draft dev111377,58c26f8aa8c742b715cf5ffa62cb31a336b88951, exact2component files/ticket/full description/no autocomplete; screenshot/comment20293028 verified. No README, merge/deploy or data changes.

## [2026-11-16] Query & Update |1554254 and1552488 source freshness

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and memory, correcting the earlier1552488 fresh-reload-only conclusion. Completed Accept sources leave FMAP Setup without altering history/pending recovery; kept-open Reassessment tabs refresh only two live source collections. Review-found rollback and inverse-order writer races were RED5 then fixed; focused159/final frontend3012/17/build/scoped checks pass. Native isolated transport proves actual type conversion/list removal/CRA retention and EA/IA tab-return movement. REG inspected read-only; no README, shared data writes or deployment. Regional Focal111383 independently merged into backenddev; actual merged invalidator also passed an isolated real Redis Cluster HTTP probe, so no duplicate backend PR.

## [2026-11-16] Query & Update |1554254/1552488 dev PR111394

Published/read back Active/non-draft [[M6 FM Reassessment Revamp Ticket 1535931]] follow-up111394, exact eight source/test files, commitsaf5a68b7978ede3417eefe40ed448e1ea8be8eaf/e9348df3f2d448b4c180df2ced441ce25b60527b, two work-item associations/full description/no autocomplete. Normal hooks pass; inverted eligibility mutation killed four tests and was restored. Comments20293287/20293288, labeled screenshots and PR relations verified. Wiki/catalog/memory updated with rollback and evidence boundaries; no README, merge/deploy or live business writes.

## [2026-11-17] Query & Update | Inactive task notification scope

Updated [[M6 Inactive Task Notifications Ticket 1526724]] and M6 index after reading rev13 and all six comments. Francis confirms all FYIs and only Completed/Cancelled; prior FYI-retention recommendation superseded. Rechecked local retrieval, realtime handling, APFS linkage and My Tasks history selection. Actual callback extracted/transpiled in memory confirms Completed alerts, Cancelled task messages and late Completed messages remain visible/unread, while existing Completed task messages are removed. No deployed diagnosis, application changes, ticket writes or business-data mutation.

## [2026-11-17] Query & Update | New notification lifecycle scope

Recorded the user's explicit new-data-only decision in [[M6 Inactive Task Notifications Ticket 1526724]] and the M6 index: no old-data support/backfill. Recommended a new-notification association boundary rather than a new-workflow-only cutoff. Rechecked task-ID reuse, APFS document-request IDs, cancellation fan-out and task/notification persistence ordering; documented creation-time completion FYIs and delayed-event resurrection risks. Source-only design review; no application changes or new runtime verification.

## [2026-11-17] Query & Update | Proposed task-notification association

Added an unimplemented taskLink contract proposal to [[M6 Inactive Task Notifications Ticket 1526724]] and catalog: exact Cosmos task/instance IDs on new notifications, one-to-many forward references without reverse arrays or join storage, explicit opt-in excluding old ambiguous metadata. Inspected actual resolveNotify multi-task behavior; documented task-specific ownership and separate document-request source identity. Clarified that terminal-only hiding does not require stage/occurrence IDs or imply per-stage expiry. No application changes, approval claim or new runtime verification.

## [2026-11-17] Query & Update | Future stage-scoped notification expiry

Refined the association proposal in [[M6 Inactive Task Notifications Ticket 1526724]] and catalog in response to stage-deletion extensibility: capture canonical stage plus a persisted task-stage occurrence ID now, keep terminal-only policy unchanged, and target old occurrences rather than stage names for return loops. Checked sequence/batch fields and task-reuse branch; sequence alone is not sufficient. Distinguished visibility hiding from irreversible hard deletion. Design only, no application changes or runtime verification.

## [2026-11-17] Query & Update | Choosing the expired notification round

Updated [[M6 Inactive Task Notifications Ticket 1526724]] and catalog: capture source occurrence before task mutation, persist accepted transition closure/opening identities, invalidate exact source references and guard stale actions/retries. Verified APFS Return->Cancelled->Documents Upload plus new resubmission monitoring, and deferment submit/return without stage change. Refined occurrence to an explicitly configured actionable round, not stage entry alone; existing response discriminator is notification dedupe identity, not lifecycle policy. Proposal only; no code or runtime changes.

## [2026-11-17] Query & Update | Notification design constraints approved

Recorded the user's explicit agreement to the three constraints in [[M6 Inactive Task Notifications Ticket 1526724]] and catalog: correct engine-owned associations, durable occurrence transition/retry semantics, and explicit Completed/Cancelled-only expiry policy. Retained new-notification/no-backfill/hide-only scope and runtime acceptance scenarios. Design agreement only; no application changes or runtime verification.

## [2026-11-17] Query & Update | SharePoint file utility concerns

Added [[M6 SharePoint File Utility Ticket 1554923]] and its M6 catalog entry. Read ticket rev7 and both comments via Azure CLI; inspected E2E/Functions/worker integration patterns and performed only non-mutating APIM probes (OPTIONS404, unauthenticated nested GET401). Recorded exact destination versus source filename, file-only scope, separate retryable cleanup, unresolved Blob DELETE/authentication prerequisites, debug-site/environment fallback and encrypted-result constraints. Proposal only; no application code, ticket updates, remote uploads/deletes or incident repair.

## [2026-11-17] Query & Update | SharePoint ad-hoc utility implementation

Updated [[M6 SharePoint File Utility Ticket 1554923]], M6 catalog and memory with approved happy-path scope, Gateway signature-validation confirmation, deferred Blob cleanup and existing debug/project mapping. Added local E2E multipart tool, guarded Functions dispatch/staging/wait and worker file operation with actual core/job result metadata. Backend3247 and worker1060 tests pass; E2E typecheck/build and worker build pass; scoped lint has zero errors/seven Temporal advisories. Real isolated Temporal plus local Graph/Blob/Cosmos substitutes proves upload/replace/delete; browser proves multipart/wait/results/cancel and390px no-overflow. Dedicated services/browser and throwaway inputs removed. No commit, deployment, ticket update or live data repair.

## [2026-11-17] Query & Update | All-workflow notification lifecycle implementation

Updated [[M6 Inactive Task Notifications Ticket 1526724]] and catalog for the authorized all-workflow implementation. Frontend dev111668 merged with retained490e887d5 source; Functions111669 published from0b1f771f after3539 passing tests/18 existing skips and normal hooks; worker final gate pending. Actual local Cosmos helpers/engine/API, native Angular refresh-race RED/GREEN, two real Temporal old/new replay pairs and mutation35fail/restored83pass provide scoped evidence. Server review led to minimal hidden payloads, recoverable task-first cancellation and retry receipt/bulk-query fixes; no production merge/backfill or deployed business-data repair.

## [2026-11-17] Query & Update | SharePoint utility dev PRs

Published/read back [[M6 SharePoint File Utility Ticket 1554923]] Functions111670 and worker111671 as Active/non-draft into dev, exact8/7files and ticket links, cross-linked Markdown descriptions and local UI screenshot. Commits81ebc6dc/bfe7fb0; normal hooks passed. Clean worktrees preserve original checkouts; additive dev import conflict resolved. Standards review consolidated canonical encoded-folder helper; spec approved. Final Functions3484tests, worker1129tests/build and E2E typecheck/build pass; four worker cancellation advisories disclosed. Mutation killed two tests/restored5pass; final real local Temporal smoke proves folder-create/upload/replace/delete with local external-service substitutes and retained blobs. Updated catalog/memory; no auto-complete, merge, deployment or live repair.

## [2026-11-17] Query & Update | Notification lifecycle dev delivery

Completed [[M6 Inactive Task Notifications Ticket 1526724]] across frontend111668, Functions111669 and worker111674; read back all three as Completed into dev and retained fix/1526724-notification-lifecycle in each repo. Feature commits490e887d5/0b1f771f/0fac338 preserve focused production backports. Final tests3066/3539/1244 pass with17/18/12 existing skips; frontend/worker builds, scoped lint/format and normal commit hooks passed. Local Cosmos helper8/engine4/API7 scenarios, native refresh-race proof and both Temporal old/new replay pairs cover terminal visibility and retry/round isolation. Documented source-less historical-input fail-closed behavior, optional stale-action guards, cross-document conflict semantics and coordinated rollout; source review findings closed. Removed owned verification scaffolds/services; retained scoped JSON evidence. No production merge/deployment, old-data backfill, task-history repair or deployed-environment validation.

## [2026-11-18] Query & Update | Remove worker README from SharePoint PR

Per user request, removed only the worker README addition from [[M6 SharePoint File Utility Ticket 1554923]] PR111671 and the original checkout. Commit5289ff5802266d4df2bca258202ed4b01ded47c5 pushed through normal hooks; remote PR readback confirms six remaining code/test files and no README diff. Functions/E2E docs retained. No runtime changes, tests/build rerun, merge or deployment.

## [2026-11-18] Query & Update | SharePoint production backport PRs

Published/read back [[M6 SharePoint File Utility Ticket 1554923]] Functions111778/worker111779 into prd as Active/non-draft, exact8/6files, no worker README, ticket and companion links, source073211e2/ee491dc. Scoped patches from completed dev111670/111671 applied to clean PRD basesbd9ce805/9d4dafb; retained PRD label behavior at one conflict. Backend3076tests, E2E typecheck/build, worker build and normal hooks pass. Worker full suite899pass/1fail/12skip; unchanged FM Review Manager test/source hashes recorded and failure disclosed, not fixed/rerun/silenced. Strict production-routing real local Temporal/browser smoke passes upload/replace/delete/wait/cancel against substitute external services; no actual production mutation. Screenshot linked; memory/catalog updated; owned scaffolds/services removed. No auto-complete, PRD merge or deployment.

## [2026-11-18] Query & Update | Correct Temporal release target to main

User corrected [[M6 SharePoint File Utility Ticket 1554923]] worker target to main. Functions111778 and worker111779 were already Completed into prd, so created new main111796 from335265f6 with scoped six code/test files, no README; sourcef03960d65b29374d64601fb040d58ce1758d9964. Remote readback verifies Active/non-draft/main/ticket/exact files/no auto-complete. Main1037tests/7existing skips/build/normal hooks and actual local Temporal smoke pass; four lint cancellation advisories. Functions target/source unchanged; completed-description edit rejected TF401181, so Closed info thread638324 carries the corrected companion link. Wiki/catalog/memory updated; owned smoke scaffolds removed. No main merge/deployment, production file repair or automatic revert of the existing prd merge.

## [2026-11-18] Query & Update | Action Progress opens new FM Reassessment

Updated [[M6 FM Reassessment Revamp Ticket 1535931]]: monitoring sidebar anchor and parent row both hard-coded the legacy destination; reuse Action Setup's canonical helper with preserved query parameters instead. Published/read back Active/non-draft dev PR111808, source74ca5118670191bdfcbf7298e4f5e8f76e8fcf11, exactly two TS/HTML files, no autocomplete. Production build/scoped lint/format/hooks pass; disposable real-template/real-Router ChromeHeadless smoke2/2 verifies anchor/row navigation and project/year/user context. DEV URL remains behind ADB Go SSO, disclosed as an authenticated-QA limit. Legacy route untouched; no backend changes, shared data writes, merge or deployment.

## [2026-11-18] Query & Update | Complete FM Reassessment production PR rollup

Published/read back [[M6 FM Reassessment Revamp Ticket 1535931]] production PRs m6/prd111833, Functions/prd111831, reference/prd111832 and user-confirmed worker/main111830. Complete missing source inventory21+6+4+1 PRs includes migration and every related approved QA fix, not all dev. Exact118/44/38/6-file scopes, six new reference definitions, source commits, full cross-linked descriptions, ticket associations and no autocomplete verified page-by-page. Preserved unrelated production/user changes; no README/env/dependency/generated edits. Closed first-seed1553595 parity, migration body-ETag CAS, generic document DELETE bypass and stale FMAP-origin transitions with RED/GREEN proof. Final frontend2776/21, Functions3434/18, worker1076/7 and reference8067 pass; builds/scoped checks/e2e typecheck/build/hooks pass. Actual isolated HTTP migration dry-run and compiled worker seed smoke pass; no production/live-cloud claim. Three specialist reports have no open Required code change; CVE/auth/data/cutover/recovery remain operator deployment gates. No merge/deploy/production apply. Evidence `/tmp/m6-reassessment-production/published-release.json`.

## [2026-11-18] Query & Update | Synchronize PRD into DEV across four repos

Created [[M6 PRD to DEV Synchronization 2026-11-18]] and linked M6 catalog. Published/read back Active/non-draft merge/prd→dev PRs frontend111844, Functions111845, reference111840 and worker111846; all remote merge statuses succeeded, no autocomplete/completion. Preserved original local checkouts except continuing the preexisting Functions merge, then merged latest PRD. Net scopes3/13/0/2files. Corrected auto-merged duplicate FA due-date side effect; preserved DEV lifecycle/ETag/notification/replay guards and intentional QA behavior. Frontend3066/17, Functions3552/18, reference8157 and worker1264/12 pass; builds/typecheck/normal hooks pass. Stale-reference55test failures resolved by consistent exact-index export, not assertion changes. Real local Temporal PRD/flag-era/current generated-history replay and internal Chromium labels pass; authenticated frontend QA remains behind ADB Go. Owned smoke services/browser/export removed; three branch worktrees retained. No production mutation or deployment.

## [2026-11-18] Query & Update | Audit trail creation timestamps

Added [[M6 Audit Trail Creation Timestamps]] and linked the M6 index. Documented isolated DEV worktrees, existing nowInSeconds helper, audit-only shared persistence, stable-ID preservation, frontend history reconstruction and indexed mixed-record report pagination. Local Cosmos and actual-source smoke proofs, audit frontend47/Functions3563/worker1266 test results recorded; PR links follow publication.

## [2026-11-18] Query & Update | Publish audit timestamp DEV PRs

Published and remotely verified [[M6 Audit Trail Creation Timestamps]] frontend111855, Functions111856 and worker111852: all Active/non-draft/dev with exact36/5/7-file scopes and linked descriptions. Fixed review's repeated-prefix export regression via bounded per-stream cursors and froze frontend date boundaries. Final frontend3072/17, Functions3576/18, worker1266/12; builds, scoped lint, normal hooks, real dialog/actual-report-class and local Cosmos smoke passed. Frontend/Functions coordinated deployment required. Original workspaces preserved; all owned smoke scaffolds removed. No merge, deployment, backfill or production mutation.

## [2026-11-18] Query & Update | Remove audit README changes

Per user request, removed only README additions from [[M6 Audit Trail Creation Timestamps]] PRs111855/111856/111852 and pushed normal follow-up commits b3bc49774/2d75fbd5/1fb11bcc. Remote changed-file readback confirms README absent in all three; net scopes35/4/6files. Code/tests unchanged; no test rerun needed. Updated PR descriptions and knowledge records; no merge or deployment.

## [2026-11-18] Query & Update | Publish production audit timestamp PRs

Published/read back [[M6 Audit Trail Creation Timestamps]] frontend111860→prd, Functions111859→prd, worker111858→main (previously confirmed worker production target): exact35/4/2files, no README, Active/non-draft, linked companions and no autocomplete. Isolated target-based patches exclude unrelated DEV features; preserved PRD reassessment +1 ordering and excluded DEV-only Final APFS test. Full frontend2229/21, Functions3108/18, worker1037/7; builds/scoped lint/normal hooks/independent reviews pass. Actual-source frontend, real local Cosmos bounded cursor and APP_ENVIRONMENT=prd worker audit smokes pass; own containers/script removed. Frontend/Functions coordinated deployment required. No merge, deployment, backfill or production mutation.

## [2026-11-19] Query & Update | Reset retained monitoring submission fields

Updated [[M6 Monitoring Cleanup Preserve Item Option]] and its M6 index entry: keep-mode now removes exactly the13 requested top-level fields for APFS/AEFS, retains other fields and monitoring audit, and invalidates Redis. Actual-source16-scenario in-memory smoke failed before and passed after; scoped lint/format passed. No live cleanup, workflow operation, deployment or PR created.

Full backend verification for the retained-monitoring reset:3497 passed,55 failed,18 skipped. The3 failed suites read sibling m6-reference FM setup/reassessment rules and shared RuleExecutor, not the changed monitoring modules; unrelated rules left untouched. Removed owned smoke script; no permanent tests or README changes.

## [2026-11-19] Query & Update | Publish retained-monitoring reset DEV and PRD PRs

Published/read back [[M6 Monitoring Cleanup Preserve Item Option]] DEV111939 and PRD111940: Active/non-draft, correct targets and exact2file scopes. Target-based commits cbbd6995/b673740a exclude unrelated DEV changes. Full suites3579/3112 passed with18skipped each using existing worktree reference fixture;16 actual-source smoke scenarios per target and scoped lint/format passed. Original checkout preserved. No merge/autocomplete/deployment or live data/workflow operation.

## [2026-11-19] Query & Update | Diagnose E-051073-003 AEFS reset point

Created [[M6 E-051073-003 AEFS Failed Activity Reset]] and linked the M6 index. Authenticated Temporal UI confirms applyTaskResponse activity18 exhausted10 attempts on mail HTTP502 at event121; reset marker124 retained that failure and new run failed after227ms without rerunning activity. Prepared PRD utility form for explicit workflow-task event118; real Dry Run returned401 with no saved PRD token. Documented whole-activity side-effect/partial-write risks and recovery verification gates. No actual reset, business data mutation, code change or deployment.

## [2026-11-19] Query & Update | Verify AEFS user reset and repeated trail entries

Updated [[M6 E-051073-003 AEFS Failed Activity Reset]] and index: authenticated Temporal run b599b947 has successful attempt1 applyTaskResponse and completed SignalR/in-app/M3, no pending activity. Decoded completed-result snapshot links instance currentTasks to new In Progress review task1b9c7ec1, upload task Completed, and confirms12 repeated complete trail entries across old retries and today's resets. Kept snapshot/live-data boundary explicit. Scoped API reads blocked expired token; CLI API consent absent, Cosmos readonly key RBAC denied and direct read firewall403. Requested PRD token in utils for monitoring/all-task audit. No assistant reset, cleanup, configuration or production mutation.

## [2026-11-19] Query & Update | Complete live AEFS post-reset data audit

Updated [[M6 E-051073-003 AEFS Failed Activity Reset]] and index after user saved PRD token. Existing UI read-only export returned1instance/3tasks/1definition, untruncated; exact monitoring load succeeded. Confirmed stale09:10 In Progress review task f7c9a7cb outside currentTasks, valid09:43 current task1b9c7ec1, and12 repeated complete trail entries. Monitoring upload flag/date preserved; raw submissionStatus is not the frontend's direct display source. Noted notification export's workflowInstanceId versus wfInstanceId coverage gap and legacy current-run routing semantics. Proposed narrowly scoped stale-task retirement only; no production mutation, copy, reset, cleanup, code or configuration change.

## [2026-11-19] Query & Update | Fix FM Readiness preapproval edit gate

Created [[M6 FM Readiness Preapproval Editing Incident 1556033]] and linked the index. Processing | Submitted for Approval now passes the RRP assessment status gate while UPDATE authorization, FM activity and approval-milestone locks remain intact. Regression failed before/passed after; 59 focused tests, production build, scoped lint/format and actual evidence-template dialog/lock-transition browser smoke passed. Removed temporary smoke files and closed browser/service. Full frontend suite running; no live upload, task reassignment, PR, commit or deployment.

Final verification for incident1556033: full Angular `npm test` passed **3,070 tests, 17 skipped** after smoke cleanup. Recorded this result in the incident page. No production change or deployment.

## [2026-11-19] Query & Update | Publish FM Readiness incident1556033 DEV PR

Published/read back [DEV PR112002](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112002), Active/non-draft, target dev, linked incident1556033 and exactly2files. Target-based commit c73750394 was built from current d2fa3e9 in an isolated worktree; original checkout preserved. Full suite3,079passed/17skipped, build, scoped lint/format and commit hooks passed. Updated [[M6 FM Readiness Preapproval Editing Incident 1556033]], memory and index. No merge/autocomplete/deployment or production mutation.

## [2026-11-19] Query & Update | Create notification lifecycle revert PRs

User changed requirements and requested reverting [[M6 Inactive Task Notifications Ticket 1526724]] implementation. Created/read back Active/non-draft dev PRs112007 frontend,112008 Functions,112005 worker, reverting111668/111669/111674 respectively; no auto-complete or merge. Fresh-dev mainline-1 reversions preserve later work and original branches; normal hooks passed. Full tests3030/3519/1135 pass with17/18/12 existing skips; frontend/worker builds pass. Preserved later worker Reset regression with a local persistence fixture after removing the original helper. Actual isolated Chromium/API/compiled-FYI-producer smoke passes; documented existing hidden records returning unchanged and unresolved running-history compatibility when Temporal patches are removed. Cleaned owned smoke scaffolds/server/browser; retained JSON evidence. No deployment, live history replay, production or business-data mutation.

## [2026-11-19] Query & Update | Deploy notification revert dev to DEV and REG

User reported merging all three revert PRs and authorized six DEV/REG deployments. Queued pinned dev runs frontend452132, Functions452134, worker452133; every selected deployment stage succeeded, all other environments disabled/skipped. Frontend/worker overall partiallySucceeded due to Snyk OSS findings17High/0Critical and37High/6Critical respectively; existing validators exited1 but pipelines continued. Functions overall succeeded while actual tests/coverage condition-skipped and App Insights annotations403 remained non-blocking. Verified current worker image/latest-ready revisions Running, frontend200/fresh assets and SSO, Function root401 only. Updated [[M6 Inactive Task Notifications Ticket 1526724]], [[M6 Operations and Testing]], catalog and memory with exact sources/run links/limits. No production, source/pipeline/permissions/gate changes, live history replay/reset or business-data migration. Own observer/browser cleanup completed; scoped JSON evidence retained.

## [2026-11-20] Query & Update | Review new notification tab and read requirements

Read1526724 rev37/all9comments and1558449 rev1/no comments. Used authenticated Figma MCP for exact34168:554767 context/screenshot/page metadata; user explicitly requires MCP, not web/browser. Created [[M6 Notification Tabs and Read State Ticket 1558449]], linked incident/catalog/Figma inventory and updated memory. Four unresolved business areas: retention/read trigger, Unread toggle semantics/default, Mark all as read scope, stable FYA/FYI purpose versus current task actionability. Source-grounded concerns cover new unprefixed producer messages, persisted task-shaped reminders skipping seen, read-save failure/live replacement and global badge consistency. Historical data excluded. No implementation, tests, builds, ticket changes, design writes or model CLI turns; bridge closed.

## [2026-11-20] Query & Update | Propose workflow state ownership

Created [[M6 Workflow State Ownership Proposal]] and linked the M6 index. Reviewed definition-driven workflow state, Cosmos-based transition decisions, task input/trail persistence and query endpoints; checked official Temporal history, message, retention and Continue-As-New documentation. Recommendation is proposed only: Temporal owns execution state, domain stores own business data/versioned submissions, and Cosmos retains query projections and durable audit. Recorded async handler serialization, idempotent effects, no cross-system transaction, Reset versus rollback and compatible running-workflow migration constraints. No application changes, runtime checks, tests, PR or deployment.

## [2026-11-20] Query & Update | Publish FM Readiness incident1556033 PRD PR

Created/read back [PRD PR112161](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112161), Active/non-draft, target prd, linked incident1556033 and exactly two files. Backport commit9f454f734 is based on prd1308ccf73; conflict resolution preserves PRD's single-argument milestone lock and adapts the DEV-only activity regression to the real PRD milestone guard. Full suite2,236passed/21skipped, production build, scoped lint/format, commit hooks and fresh actual evidence-dialog/lock-transition browser smoke passed. DEV112002 now confirmed merged. Updated [[M6 FM Readiness Preapproval Editing Incident 1556033]], index and memory; original checkout preserved, temporary harness removed. No production merge/autocomplete/deployment or data mutation.

## [2026-11-20] Query & Update | Implement reassessment Source and frozen action tables

Read both tickets1554921/1556152 revision5, all comments and three screenshots. Added shared Financial Management Review Report source plus reassessment/FMAP rule branches in an isolated reference dev worktree; preserved PAM/FSMA restrictions. Added opt-in CDK sticky columns to shared-table and enabled retained identities/headings in all FMAP/FSMA branches; bounded native reassessment tables pin headings. Narrow containers≤600px release horizontal pins after a320px browser check showed390px identities covering272px table content. Full frontend3052passed/17existing skipped, reference8172passed/17suites, final production build and scoped lint/template/CSS format passed; untouched TS assertion formatting and existing build warnings documented. Actual Angular component/RuleV2 fixtures prove source selection, eight conditional branches, four table modes, optional reorder, reassessment two-axis scrolling and320/768/1024/1440 geometry; no authenticated project/production sign-off. Created [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]], catalog and memory. Local uncommitted/unpushed changes only; no PR, ticket mutation, deployment or production data writes; original RRP edits preserved.

Final structured evidence: `output/1554921-1556152-ui-evidence.json`; 1440px geometry and zero final browser errors/warnings recorded. Both owned tabs and port4397 host were closed; disposable smoke workspace removed. Source worktrees remain local/uncommitted.

## [2026-11-20] Query & Update | Publish reassessment source and frozen-table dev PRs

User authorized dev PRs for both tickets. Created/read back Active/non-draft frontend112174 (1556152;038ab58e5ca68a737ce8b1c8e078b147b9bea3c7;7files) and reference112175 (1554921;cd38c11ffa9e70f752cc21e74cb90d51f6853367;4datafiles), targetrefs/heads/dev, correct ticket associations, clean mergeStatus3 and no auto-complete. Normal frontend ESLint/Prettier hooks passed, with incidental existing type-assertion formatting; restored the reference boilerplate README byte-for-byte after its legacy CRLF whitespace failure. Both Markdown bodies cross-link the companion PR and retain earlier3052/8172test/build/browser evidence boundaries; UI PR includes two local-fixture screenshots. Updated [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]], index and memory. Remote-scope evidence `output/1554921-1556152-pr-publication.json`. No test/build rerun for publication, force push, skipped hooks, unrelated RRP inclusion, merge, deployment or production data writes.

## [2026-11-20] Query & Update | Remove README and extend existing reassessment PRD promotions

User requested README removal and adding both fixes to existing PRD PRs. Frontend DEV112174 cleanup4c541b8d5 removed all README changes before user/external completion; both DEV PRs now Completed. Added frontend374ff46d8 to existing111833 and referencea70740c to existing111832 without new PRs. Refreshed frontend merge check exposed an audit FMA conflict with current prd; integration merge08314f262 preserves granular confirmation replay plus createdAt/production+1 timestamps. Added combined regression:9pass/1fail before, focused10pass afterward; final frontend2,790pass/21existing skips and build, reference8,067pass/17suites, native table/source/audit smoke and normal hooks pass. Both PRD PRs read back Active/non-draft/prd/mergeStatus3 with correct ticket links/no autocomplete; paged123/40file scopes exclude all README files. Updated [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]], [[M6 Audit Trail Creation Timestamps]], index/memory and evidence JSONs. Completed DEV112174 closed thread640180 records its corrected six-file scope. Owned4399 hosts/tabs/scaffolds removed; no target PR merge, deploy, force push, skipped hooks or production data writes.

## [2026-11-20] Query & Update | Check APFS upload notifications to FMS

Created [[M6 APFS Upload Processed FMS Notifications]] and linked the M6 index. Current local source has FYI | Document Processed in both M6 and M3 for PTL, PA and primary nominated active FMS, triggered by documents-upload.complete after processing, not visible complete-apfs. Actual-source in-memory smoke exercised both PTL/PA actors and both actions with external I/O intercepted: visible completion skipped both templates; processing completion generated both channel outputs including primary FMS and excluded alternate while primary existed. No production delivery, deployed parity or M3 consumer visibility claimed; no application code/tests/data changed.
## [2026-11-22] Ingest | Create personal database fundamentals study note

Created [[02 Wiki/Personal/Database Fundamentals - Index Transactions and Sharding]] at the user's request for personal study. The synthesis covers index structures and query plans, PostgreSQL transactions/ACID/MVCC/isolation/locking, partitioning versus replication versus sharding, shard-key and cross-shard trade-offs, practical exercises, official PostgreSQL evidence links and open questions. Updated the personal index, global index and personal knowledge map. No project code, source files or live databases changed.

## [2026-11-22] Update | Translate database fundamentals study note to English

Translated [[02 Wiki/Personal/Database Fundamentals - Index Transactions and Sharding]] from Vietnamese to English while preserving its structure, SQL examples, internal links, evidence URLs, exercises, and learning sequence.

## [2026-11-22] Update | Split database fundamentals into focused study pages

Reorganized [[02 Wiki/Personal/Database Fundamentals - Index Transactions and Sharding]] into a learning hub and four focused pages: [[02 Wiki/Personal/Database Indexes — How They Work and When to Use Them]], [[02 Wiki/Personal/Database Transactions and ACID]], [[02 Wiki/Personal/PostgreSQL MVCC and Transaction Isolation]], and [[02 Wiki/Personal/Database Sharding with PostgreSQL]]. Each page now focuses on definitions, internal mechanisms, when to use the concept, trade-offs, PostgreSQL examples, practice exercises, evidence, and related notes. Updated the personal and global indexes. No project code or live databases changed.

## [2026-11-22] Update | Expand database curriculum and separate algorithms

Created a structured [[02 Wiki/Personal/Database/index|Database Study Area]] with sections for index access methods, transactions/concurrency, and scaling. Added deep-dive pages for B-tree, hash tables, PostgreSQL index types, locking, isolation anomalies, MVCC, partitioning, replication, sharding, and their comparison. Moved the reusable algorithms foundation to [[02 Wiki/Personal/Algorithms/index|Algorithms and Data Structures]] and updated cross-links. Expanded common-mistake sections to explain causes, consequences, and avoidance. Updated personal and global indexes. No project code or live databases changed.

## [2026-11-22] Update | Add pre-use guidance for database mechanisms

Added explicit “Before using” sections to the focused index-access, transaction/ACID, sharding, and PostgreSQL concurrency pages. The guidance now asks learners to identify the query operator and write cost, business invariant and transaction boundary, measured bottleneck and shard key, and the smallest sufficient isolation/locking mechanism before applying each technique.

## [2026-11-22] Update | Surface index access-method mistakes

Added a visible “Common mistakes and why” section to [[02 Wiki/Personal/Database/02 Index Access Methods/PostgreSQL Index Types — B-tree, GIN, GiST, BRIN, and Hash]], covering access-method selection, ignored indexes, GIN write cost, BRIN correlation, overlapping indexes, and unrealistic benchmarks.


## [2026-11-23] Query & Update | Fix FMAP Column Settings frozen-column reorder

Read ticket1556152 QA comment20331512 and image; user confirms FMAP. Native real-dialog mouse drag reproduces Category/Active scrolling while old retained EA/IA/Mitigation columns remain frozen. Corrected frozen membership to the first two visible personalized columns in FMAP/FSMA Setup/Monitoring; mandatory selections, cached-order format, shared table API, reassessment headings and READMEs remain unchanged. Published DEV PR112349 (`f74fe0b67`) and backported to existing PRD111833 (`ea6877753`). DEV focused11/full3,052pass/17existing skips; PRD focused11/full2,790pass/21existing skips; builds, scoped lint/format and native component/dialog/storage/two-axis-scroll proof pass. Both PRs remotely Active/non-draft/clean merge/no auto-complete; full scopes4/125files, no README. QA comment20332326 links PRs and labelled local screenshot. Evidence lives under `output/1556152-column-settings-*.json`; owned harnesses, tabs and4401servers removed. No target merge, deployment or production data mutation. Updated [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]] and corrected the stale retained-ID memory guidance.

## [2026-11-23] Query & Update | Fix missed Temporal DEV writer for first Reassessment content

Investigated reopened1553595/comment20325113 and both QA images. Functions111369 is merged, but worker dev12316d80 still copies original-FMA Date/Scope/Summary during first annual publication seeding. Restricted its allowlist to Overall Inherent, matching the directly inspected existing MAIN111830/7bac0571 source. Existing regression RED1fail/14pass→GREEN15; full worker1,135pass/12existing skips, build/scoped checks/normal hooks pass. Actual compiled service smoke proves blank first content, official-rating/confirmation preservation, original/annual-edit preservation and idempotence with zero network attempts. Published worker DEV112353 (`4edd79866c95080fed76640660b446682a035bf9`), remotely Active/non-draft/clean merge/ticket-linked/no auto-complete, exactly two files/no README. MAIN111830 remains unchanged and already equivalent. Protected REG attempts stop at ADB Modern Authentication; no live record/audit provenance or cleanup. Historical build452574 is Partially succeeded with SAST error/deploy-variable warnings, not REG deployment proof. QA comment20332723 records findings/limits. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], index and memory; evidence `output/1553595-*.json`; owned smoke script/tab removed. No target merge, deployment or shared-data mutation.

## [2026-11-23] Query & Update | Review BA notification clarification response

Read1558449 rev4/two comments and unchanged1526724 rev37/nine comments. Gladys20333699 accepts retention after completion/read, interaction-based read independent of workflow success, Unread Off=all/On=unread/defaultOff, category/current-recipient bulk read without workflow actions and immutable FYA/FYI. BA explicitly overrides global bell recommendation with selected-category unread counts. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], index/memory; only remaining UI wording is moved to Read tab versus the approved category-tabs/toggle model. Prior producer/read-write/realtime safeguards remain implementation concerns, not new BA questions. No code, tests, builds, ticket/design writes or deployment; new-data-only scope unchanged.

## [2026-11-23] Query & Update | Close final notification Read-tab clarification

Read all four1558449 comments. Gladys20333941v2 explicitly confirms retained read status/original FYA-FYI category, exclusion only from Unread-on view, visibility when Off and no separate Read tab. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog and memory: no outstanding BA questions for the agreed new-data-only scope; engineering classification/read-persistence/realtime/bulk/count safeguards remain implementation responsibilities. No code, tests, ticket/design changes or deployment.

## [2026-11-23] Query & Update | Audit FM Reassessment notification destinations

Traced current frontend, Temporal, Functions and reference paths. Found legacy in-app/helper URLs, legacy worker email URLs and project-root fallback in conditional legacy Functions mail. Corrected existing route seams; promoted the existing frontend path constant to core and migrated callers, preserving original FMA, supplied years, guards, recipient/read policy and all existing data. Native actual-card/router clicks pass for task, stored FYI, generic reminder and live SignalR; compiled real mail renderer/actual JS resolver pass with zero network attempts. Functional suites: frontend3,056/worker1,135/Functions3,514pass with inherited skips; builds/scoped checks/hooks pass. Retired eight duplicate exact-five-source census cases after1554921, preserving PAM/FSMA invariants. Repository-wide Functions CI coverage fails unchanged gates; backend PR is Draft, not declared CI-ready. Published/read back cross-linked DEV112370/112369/112368, source a6400c77e/096f5ac/7bab620d, exact8/3/3files/no README/no auto-complete,1535931 links and extra Functions1554921 link. Existing production PRs were not updated. Historical email hrefs/explicit overrides/legacy manual page remain; generic reminders have no year. Updated [[M6 FM Reassessment Notification Destinations]], parent/index/memory; evidence `output/reassessment-notification-*.json`. Owned smoke scripts, browser tab and4403server removed. No merge/deployment/actual mail or business-data writes.

## [2026-11-23] Query & Update | Disable APFS monitoring-page document generation

Removed reminder, deferment response, deferment memo/resubmission, and follow-up generation effects plus their obsolete private state/helpers from the APFS monitoring component. Shared service/API/backend/Temporal generation and SignalR ready handlers remain unchanged. Four new no-generation cases failed before removal, then the focused component suite passed117 and full frontend suite passed3,069 with17 skipped. Actual-source constructor/effect smoke confirmed zero requests/no generation loading across all four stages after removal. Production build and scoped ESLint/Prettier passed; bundle/style-budget and Moment CommonJS warnings remain. No live authenticated page check, commit, PR, or deployment. Updated [[M6 Project Workflows]] and the M6 catalog; disposable smoke removed.

## [2026-11-23] Query & Update | Publish APFS page-generation DEV PR112374

Isolated the APFS component/spec from a behind-DEV checkout containing unrelated FM Readiness edits. Applied only those changes to current origin/dev627049c9b; fresh npm ci,117focused/3,051full tests (17skipped), production build and scoped lint/format passed. Committed588ca08a6f15703d0f4974760a4eacda5138e021, pushed fix/apfs-disable-page-document-generation and created [PR112374](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112374)→dev. Azure readback confirms Active/non-draft, exactly2APFSfiles and successful merge preview; no auto-complete, merge or deployment. Updated [[M6 Project Workflows]] and catalog. Original working-tree changes remain untouched.

## [2026-11-23] Query & Update | Design new-data notification tabs and read state

User requested technical approach only. Fresh MCP dev-source reads identify frontend task-response and Completed-live removal paths that conflict with retention, plus producer upsert/read-reset risk. Added [[M6 Notification Tabs and Read State Technical Design]] and linked [[M6 Notification Tabs and Read State Ticket 1558449]]/catalog/memory: explicit immutable category, recipient notification identity, narrow read/shared bulk writes with per-ID acknowledgement, monotonic GET/live reconciliation, retry-safe creation and backend/producers-before-UI deployment while preserving existing PATCH read wire shape. Historical records stay unclassified/untouched. No application code edits, runtime tests/builds, branches/PRs or deployments.

## [2026-11-23] Query & Update | Narrow APFS PR112374 to reminder letters only

User clarified that only reminder-letter generation should be removed. Restored original deferment response, deferment memo/resubmission queue and follow-up generation; net production diff deletes77 reminder-only lines. Corrected both owned local APFS files without touching unrelated FM Readiness edits. Actual-source four-stage smoke proves no reminders and preserved stage-specific requests;120focused/3,054full tests pass (17skipped), production build/scoped checks/normal hooks pass. Pushed22d903dd14b081a5ff1b16d8e22eb6ed381c4399 and updated [DEV PR112374](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112374) title/body; Azure confirms exact source, two APFS files, Active/non-draft/dev target and successful merge preview. Updated [[M6 Project Workflows]], catalog and memory to supersede all-document removal. Smoke removed; no live authenticated page check, auto-complete, merge or deployment.

## [2026-11-23] Query & Update | Explain removed APFS accounting-context helpers

Clarified that accounting context denotes loaded agency/financial-accounting records, not a removed model/schema/API. Only reminder-effect readiness/reload helpers and flag were removed; constructor loading and shared generator collection-load/exact-agency validation remain. Recorded the distinction in [[M6 Project Workflows]]. Source explanation only; no application changes or additional verification runs.

## [2026-11-23] Query & Update | Publish PRD reminder-only APFS backport112380

Confirmed DEV112374 merged329723cd with source deleted. Applied corrected net reminder-only diff from627049c9→22d903dd onto PRD2a88316, cleanly touching only the APFS component/spec (77production lines removed; accounting loading/guards and other generation preserved). Fresh PRD120focused/2,238full tests pass (21skipped), build/scoped lint/format/normal hooks pass; actual-source four-stage smoke confirms no reminders and preserved response/memo/follow-up requests. Published9f5445ef096edeffdd6d3d387d3098311b744490 as [PR112380](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112380)→prd, Active/non-draft, exact2files, successful merge preview and no auto-complete. Updated [[M6 Project Workflows]], index and memory. No PRD merge/deployment/live project-page check; original local edits remain untouched.

## [2026-11-23] Query & Update | Correct My Task reassessment link and verify reported notification source

Found My Task's independent `getTaskLink` switch missed by the first notification audit; changed its annual case to the canonical core constant without touching year queries or other task routes. Regression proved old href, then80 My Task logic tests/build/scoped checks/hooks pass. Native actual component/table/API projection/Angular path clicks prove two project/year pairs, missing-year default and original FMA control, zero runtime errors; local API/auth/rule/destination fixtures, no deployed certification. Published b0a3130bca6779595e696aa73ef388ac68b80ad2 into existing DEV112370, exact2follow-up/10cumulative files, Active/non-draft/mergeStatus3, updated/read-back title/body/screenshot/peer links. User interjected that notifications still open old screen: remote DEV and PRD both retain the explicit legacy deserializer override, while fixed PR remains open. No additional legacy notification URL builder found in updated source; DevTools only about:blank, so no live payload inspected. Updated [[M6 FM Reassessment Notification Destinations]], index and memory; saved both source/publication and native smoke JSON. Owned smoke files/tab/server removed,4403port free. No README, merge, deployment, production promotion or cloud/business-data writes.

## [2026-11-23] Query & Update | Implement categorized notification tabs and retained read history

Implemented user-approved1526724/1558449 feature on fresh isolated dev-based frontend/Functions/worker/reference worktrees with common feat/1558449-notification-read-state branch; original dirty checkouts preserved. [[M6 Notification Tabs and Read State Ticket 1558449]] and [[M6 Notification Tabs and Read State Technical Design]] record immutable categories, independent durable reads,100-ID/10-write bounded bulk with truthful partial outcomes, same-ID insert-only creation, retained completion/cancellation history and19 reference overrides in6definitions. Full suites pass3,065/3,626/1,241 with existing17/18/12skips; frontend/worker builds and scoped checks pass with disclosed warnings. Actual-source local browser+HTTP and compiled worker smoke proves retention/reload/cancel/scope/retry without Azure writes; desktop/mobile screenshots and JSON evidence retained, throwaways/service/tab removed. Killed category-isolation mutation and shared notify.app.category regression prove test sensitivity. No push/PR/merge/deploy/live data/configuration changes; release requires reference import before UI activation.

## [2026-11-23] Query & Update | Record verified local notification feature commits

Committed common feat/1558449-notification-read-state branch locally: frontend8d1d5f83ad12306498db4142a77607bff9472c9a, Functionsc0d1b80d8f2a65207985278ad7357daa7f8ab88e, worker93f6a4fcd579e77b1690cea211d5f2378f35bb89, reference7580d6b68c451798d712cd01e62a69a864061a48. Normal hooks/Functions related tests completed; no bypass. [[M6 Notification Tabs and Read State Ticket 1558449]] includes exact commits, test/build/runtime evidence and release import prerequisites. No push/PR/merge/deployment/live changes; original checkouts preserved.

## [2026-11-23] Query & Update | Update existing production PRs with reassessment route parity

User explicitly requested PRD PR update. Backported notification/My Task DEV fixes onto existing release sources, resolving frontend imports without DEV-only Activity/test dependencies. Published frontend111833→prd/fd3dfd3fc0d9f9b2193a841ce9de76dc9887e757, worker111830→main/2751d8b38529cd6a46523b2fd061d8f9f4396798, Functions111831→prd/21092a0facf5259f7583e3119daebc91a706a98b; complete132/9/46-file lists read back, scoped follow-ups10/3/3files, no README. Existing Active/non-draft states, correct targets,1535931 links, no auto-complete and full release scope preserved; descriptions/screenshot/peer links verified. Production-source focused/full suites pass91/2,794 frontend (21existing skips),26/1,076 worker (7),52/3,429 Functions (18). Frontend/worker builds and scoped checks/hooks pass; actual9-case browser navigation plus compiled real annual mail/legacy resolver smoke pass locally with0mail-network connections/no email delivery. Canonical dependency-root correction resolved initial local protobuf suite-load duplication; final Functions test:ci still exits1 solely for unchanged global coverage gates, disclosed without baseline claim/bypass. Updated [[M6 FM Reassessment Notification Destinations]], parent/index/memory and production-route JSON evidence. Owned scripts/tab/server removed,4403port free. Reference111832 unchanged; no merge/deployment/data mutation/global legacy redirect or historical-email rewrite.

## [2026-11-23] Query & Update | Publish notification category/read DEV pull requests

User authorized PR creation. Pushed verified common feat/1558449-notification-read-state branches and created frontend112408, Functions112409, worker112406, reference112407→dev. Readback confirms all Active/non-draft, source SHAs match local verified commits,18/35/35/7files and mergeStatus3 preview; no auto-complete or merge. All link1526724/1558449 and contain matching Markdown evidence, rollout prerequisites and companion links; frontend desktop/mobile screenshots uploaded. Repaired missing frontend work-item associations explicitly and verified. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog/memory and output/1558449-notification-pull-requests.json. No code changes/repeated tests, pipeline queue/deployment or live reference/data writes.

## [2026-11-23] Query & Update | Remove notification README updates from all four DEV PRs

Restored exact pre-feature README.md contents and pushed README-only commits to frontend112408, Functions112409, worker112406 and reference112407. Azure DevOps complete file-list readback confirms no README in any PR and17/34/34/6remaining files. Implementation/tests and PR descriptions unchanged; no behavior test rerun, merge or deployment. Recorded latest heads and evidence in [[M6 Notification Tabs and Read State Ticket 1558449]], catalog and lifecycle memory.

## [2026-11-23] Query & Update | Trigger four notification DEV and REG pipelines from dev

User confirmed all four PRs merged. Triggered frontend454124, Functions454127, worker454125, reference454126 from refs/heads/dev with DEV/REG enabled and all other environments disabled. Reference plan=false/test=true. Independent run readbacks verify exact source commits and requested parameters; initial frontend queued, other three started. Frontend preview-only shared-template permission failure did not prevent actual queue acceptance. No pipeline edits, stage skips or approval bypass; deployment/import completion unconfirmed. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog/memory and output/1558449-notification-dev-reg-pipeline-triggers.json.

## [2026-11-23] Query & Update | Reassess monitoring deletion audit ticket1535924

Reviewed revision17/all8comments, prior direct-user decisions, current Complete Setup/creation source and live Functions PR108982. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index: latest stakeholder reply approves scenario2, but Active backend PR excludes it; current path skips rather than deletes and omits completing actor. Retained prior FY>current-year, submitted/review preservation, Complete Setup trigger and no-backfill boundaries; identified exact protected-data predicate and asynchronous cleanup/audit integrity risks. Analysis only; no application edits, runtime deletion, tests or ticket posting.

## [2026-11-23] Query & Update | Clarify uploaded-document preservation for1535924

User confirmed keeping monitoring with uploaded documents and treating approved scenario2/technical safeguards as implementation work. Recorded in [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index. Source inspection finds isUploadCompleted resets false on additional-document requests in both APFS/AEFS, so false alone must not authorize deletion of previously uploaded items. No new business blocker, application edits, runtime verification or ticket posting.

## [2026-11-23] Query & Update | Select ref-doc existence guard for1535924

User selected preserving monitoring with any linked ref-doc. Verified exact project/type/apfsMonitoringId-or-aefsMonitoringId linkage and existing backend monitoring-document query pattern. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index; any-document guard must not inherit the existing narrower documentType filter, query failure is not empty, and conservative interpretation retains soft-deleted references. Source assessment only; no application changes or runtime/database verification.

## [2026-11-23] Query & Update | Propose scenario2 deletion design before implementation

Prepared proposed1535924 delta design with Complete Setup trigger, ref-doc preservation, Functions-owned reuse of PR108982 audited cleanup, authoritative completion actor, durable candidate/audit recovery, concurrent ref-doc write reservations and Temporal replay/identity compatibility. Current checkout lacks the unmerged deletion module; proposal explicitly depends on integration adapted to current lifecycle policies. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index. No application changes, runtime checks, deletion, tests, ticket posting or approval assumed.

## [2026-11-23] Query & Update | Simplify1535924 design to ref-doc-only content guard

User removed isUploadCompleted=false and selected ref-doc alone. Updated tasks/1535924/SPEC-future-monitoring-deletion.md and [[M6 APFS AEFS Audited Core Deletion Feasibility]]/index: flag true/false/missing and additional submission/review-field checks do not affect scenario2 content eligibility; existing trigger/project/Required/future-year rules remain. Acceptance cases revised for both reference outcomes. Design only, awaiting broader approval; no application changes or tests run.

## [2026-11-23] Query & Update | Assess legacy notification category restoration delta

User superseded new-data-only scope with a request for Functions/e2e title-based FYI/FYA backfill and All-only display when neither matches. Inspected merged-feature worktree filtering/read/date contracts and existing internal notification backfill UI. Recorded in [[M6 Notification Tabs and Read State Ticket 1558449]]: required frontend eligibility and backend All bulk-read change, recommended missing category for All-only, both-token ambiguity, preserved read/deletion/identity state, _ts reordering risk and admin dry-run/paged conditional patch safety. Updated catalog/memory. Assessment only: no application edits, tests, live data reads/writes or migration execution.

## [2026-11-23] Query & Update | Distinguish BA All-tab contract from legacy fallback

Re-read1558449 revision19 description and all4comments via MCP. Preserved exact “All - reflects all notifications (FYA and FYI)” wording, confirmed combined read/unread/category-scoped bulk/bell behavior, and separated the user's newly requested no-marker legacy All-only/title-inference extension from BA statements. Clarified that prior legacy exclusion came from new-data-only scope, not BA demanding old data be hidden. Updated [[M6 Notification Tabs and Read State Ticket 1558449]] and catalog; no code, tests, live-data changes or ticket posting.

## [2026-11-23] Query & Update | Confirm frontend All cannot depend on category backfill

User confirms All means every eligible recipient notification, including uncategorized history. Recorded required frontend eligibility and consistent backend All bulk-read changes in [[M6 Notification Tabs and Read State Ticket 1558449]] and catalog. Title-category utility is enrichment, not a prerequisite for All visibility; recipient/deletion restrictions remain. Clarification only, no source/data changes.

## [2026-11-23] Query & Update | Approve legacy notification prefix classification

User accepts all legacy-migration concerns/safeguards and specifies FYI/FYA always lead the title. Recorded trim-leading-whitespace, case-insensitive prefix-only classification in [[M6 Notification Tabs and Read State Ticket 1558449]], catalog and lifecycle memory. Neither stays uncategorized/All-only; later title markers do not compete, existing authored categories remain protected, and no classification question remains. Requirements confirmation only; no application changes, tests or live migration execution.

## [2026-11-23] Query & Update | Implement and verify legacy notification restoration

Implemented inclusive frontend All/read and Functions/e2e notification-category-backfill on common fix/1558449-legacy-notification-categories branches. Prefix-only trim/case rules, authored-category retention, legacy timestamp freeze, bounded conditional paging and original-cursor retry are complete. Frontend3,072tests/build/lint, Functions3,689tests/lint, e2e43tests/typecheck/build and two specialist reviews pass. Reproduced the existing Functions global coverage gate failure in pristine dev; all four coverage percentages improve, thresholds untouched. Actual-source browser/HTTP local adapter smoke proves pre-backfill display, zero-write preview, partial apply/retry, Stop/Resume, unchanged state/time, repeat no-op and7HTTP guards. Desktop visual captured;390px no-overflow metrics pass, native mobile capture limit recorded. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog and memory. Owned scaffolds/services/tabs/baseline cleaned. No README edits, live migration, deployment, source push or PR creation.

## [2026-11-23] Query & Update | Commit verified legacy notification implementation locally

Committed m6/2757d5874 (2files) and Functions/e2e/40a8206d (11files) on fix/1558449-legacy-notification-categories. Normal frontend lint/format and backend related Jest/lint/format hooks passed without bypass. Recorded commits in [[M6 Notification Tabs and Read State Ticket 1558449]], catalog/memory and runtime delivery evidence. No README, push/PR, deployment or live migration execution.

## [2026-11-23] Query & Update | Approve ref-doc-only monitoring cleanup and record write-fence design

Recorded user implementation approval, isolated package bases, authoritative ref-doc-only eligibility and durable reference/linked-work/creation coordination in [[M6 APFS AEFS Audited Core Deletion Feasibility]] and the project catalog. Permanent same-partition sentinel CAS plus source Create is the selected delayed-write fence; business source deletion remains physical and internal sentinels stay hidden. Interim local 90-assertion native smoke and Angular audit rendering passed; final recovery refinements remain under verification. No deployment, push or live business cleanup.

## [2026-11-23] Query & Update | Publish legacy notification DEV follow-ups on original feature branches

Created frontend DEV PR112463/source4ad6df367 and Functions/e2e DEV PR112464/source24af72be from restored feat/1558449-notification-read-state branches. Both Active, mergeStatus3,2/11files, linked tickets/companions; only legacy commits plus equivalent submit-guard conflict avoidance added, no later dev history imported. Fresh source verification:3,068frontend/3,689Functions/43e2e tests, frontend/e2e builds and e2e types pass. Actual built route proves legacy/default/reset submit ownership and desktop visual; smoke tab/service cleaned. Requested source retention/no-fast-forward without auto-complete; false deletion field omitted in readback. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory and evidence. Existing coverage gate remains documented; no README, merge, deployment or live migration.

## [2026-11-23] Query & Update | Trigger legacy notification follow-up DEV and REG deployments

Confirmed112463/112464 merged and fix ancestry in dev. Queued Functions1635/run454300 at29450a6c then frontend1636/run454301 at373a91d2d, self refs/heads/dev, DEV/REG=true, TST/FIX/PRD=false. Actual YAML, accepted run resources/parameters and initial Build Started reports verified; backend only existing npm-auth/NodeTool warnings. No pipeline edits/stage skips/gate bypass, worker/reference redeploy, production target or live notification migration. Completion/authenticated smoke not certified; independent runs do not enforce cross-repo ordering. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog and memory; evidence output/1558449-legacy-notification-dev-reg-pipeline-triggers.json.

## [2026-11-23] Query & Update | Fix notification sidebar height and narrow-screen clipping

Authenticated DEV project-tasks geometry shows1534px drawer/533px card/440px list/996px unused. Committed2CSS-file fix ffdd21f8f on original feat/1558449-notification-read-state: full-height flex propagation, one list scroller, fixed controls and drawer max-width. Actual-source Angular/Material local RED→GREEN,7font-loaded dense viewports,4empty/sparse cases, scrolling/filter/keyboard checks and desktop/mobile pixels pass; production build, scoped format and normal hooks pass with existing budget/CommonJS warnings. Scaffolds/generated smoke build/services/tabs/probe cleaned. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory and output/1558449-sidebar-layout-evidence.json. No README, push/new PR/deployment or notification/task writes.

## [2026-11-23] Query & Update | Publish same-branch sidebar DEV PR112510

Normal-pushed original feat/1558449-notification-read-state with verified CSS commit ffdd21f8fc1e7f87794f65e73554cf9b01daff3b. Created active non-draft [m6 DEV PR112510](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112510), preserving original feature/legacy lineage; no later dev merge. Azure confirms source/target, exact2CSS-file scope, mergeStatus3 and associated1526724/1558449. Uploaded actual-source synthetic desktop/mobile screenshots; no live notification contents. Auto-complete off and source-retention requested. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory and output/1558449-sidebar-layout-evidence.json. No README, merge, deployment or data mutation.

## [2026-11-23] Query & Update | Implement ref-doc-only future monitoring cleanup 1535924

Completed isolated Functions/worker/frontend implementation after approved design: explicit-false Required + future UTC year + exact scope; linked ref-doc alone protects, independent of upload/submission/review state. Canonical actor/snapshot audit, durable ref/activity/creation recovery, permanent identity fences, old-link retirement and private-control-safe reads/counts integrated. Final full tests3941Functions/1658worker/3084frontend pass; worker/frontend builds, generated Temporal replay and actual Angular audit surfaces pass. Owned real-Session native backend159checks, compiled-worker10scenarios and public paging41assertions pass with exact fixture cleanup. Corrected earlier local Eventual versus Strong claim; actual Azure management metadata shows Session/one writer, with no setting/data writes. Existing Functions global coverage remains below unchanged thresholds; no CI-green claim. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], catalog, durable memories and tasks/1535924 spec/evidence. No commit/push/new PR/deployment/live cleanup/backfill; Azure identity, deployed histories and full M3 journey remain release verification.

## [2026-11-23] Ingest | Coursera Data Analyst — Data Wrangling

Created [[02 Wiki/Personal/Data Analysis/index]] and the bilingual Data Wrangling note from the user-provided course summary. Expanded it with formatting, units, data types, simple scaling, Min-Max, Z-score, binning, one-hot encoding, model-selection guidance, leakage/outlier cautions, Python examples, and a practical checklist. Updated the Personal Wiki index, Global Index, and Sources Index.

## [2026-11-23] Update | Split Data Wrangling notes by language

Split the Data Wrangling material into separate English and Vietnamese pages for easier reading. Converted displayed formulas to Obsidian-compatible `$$ ... $$` blocks and updated the Data Analysis index, Global Index, and Sources Index links.

## [2026-11-23] Query & Update | Correct MKL FYI FM Team Nomination cards

Authenticated DEV inspection proves fixed88px legacy-format Material row clips supplied nomination context and omits project code. Original notification branch now uses content-sized cards with16px title, project number/name, escaped multiline note, timestamp and isolated native actions; no backend/data/category/read changes. Actual-source RED→GREEN across five desktop/tablet/mobile viewports, metadata variants, mouse/native Enter/Space and unchanged modern rich card;4existing focused tests/build/lint/format pass with existing budget/CommonJS warnings. Recorded Angular false-return/native-key guard trap. Owned scaffolds/build/service/tabs cleaned. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory and output/1558449-nomination-ui-evidence.json; synthetic screenshots retained locally. No README/push/PR/deployment or live notification/task mutation.

Local commit m6/c4ddb5327 on original feat/1558449-notification-read-state:4files,101insertions/143deletions; normal ESLint/Prettier hooks passed. Temporary live-payload copies removed, synthetic screenshots/evidence consolidated under workspace-root output/. No source push/new PR/deployment.

## [2026-11-23] Query & Update | Publish same-branch nomination UI DEV PR112531

Normal-pushed original feat/1558449-notification-read-state and created active non-draft [m6 DEV PR112531](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112531), exact sourcec4ddb5327799af266361b02f9bb39cf8ff2cdaaa. Azure confirms4project-notification files, targetdev, associated1526724/1558449 and successful merge preview. Uploaded synthetic desktop/mobile screenshots and included prior exercised browser/test/build proof. Auto-complete off; no-fast-forward/source-retention requested with deletionfalse omitted/null in readback. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory and evidence. No README/source edits/merge/deployment or new test run during publication.

## [2026-11-23] Query & Update | Remove nomination-card trash control on existing DEV PR

User requests consistency with other notifications. Removed legacy trash button/icon CSS and actionless footer; retained project/name/note/time and native public task actions/read activation. Actual-component1280/390/320px smoke, settled mouse/Enter/Space isolation3reads/3responses/0deletes,4existing tests/build/lint/format pass with existing warnings. Cleaned all owned scaffolds/build/server/browser. Committed/pushed32a696b5f4470adde49247488faa504166f29e0c on original branch and updated [m6 DEV PR112531](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112531) with current synthetic-component screenshots. Azure confirms exactsource/targetdev, Active,4files, successful merge preview, auto-complete off. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory and evidence. No README/backend/lifecycle/data changes or merge/deployment.

## [2026-11-24] Query & Update | Keep FMAP/FSMA headings visible in small and zoomed viewports

Read ticket1556152 revision23/latest screenshot; reproduced an outer-versus-inner scroll clipping defect despite existing sticky headings. Added a scoped, viewport-aware heading directive to all four FMAP/FSMA table hosts, preserving personalized horizontal freezing and narrow-table access. Native feature-template fixtures, mouse-wheel chaining, Enter/tab lifecycle, reordered attributes, resize and nested offset isolation pass;3,071full regressions/17existing skips,11focused, final production build and scoped lint/format pass with existing warnings. Updated [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]], catalog and memory. Original APFS/RRP edits preserved; local fix only, no README, remote push, new PR, deployment or production data write.

Local delivery recorded: `73b36eabc` on `fix/1556152-small-screen-header`, `.worktrees/m6-1556152-small-screen-header`;6files,83insertions/1deletion, normal hooks pass. Owned verification browser/server and both disposable fixture directories removed; Angular configuration restored. Evidence JSON updated; no push/PR.


## [2026-11-24] Query & Update | Resolve M6 dev audit conflict and publish worker unit-test repair

Resolved existing M6 PR108981 against deve799363c9: preserve monitoring project scope plus FM Activity Setup audit, and keep APFS live IDs container-scoped so deleted-only history remains discoverable. Normal-pushed final34f870b8d without force/hook bypass; removed initial hook-only unrelated formatting, retaining original17feature-file scope. Final3079tests/17skips,132focused tests, production build, lint/format/hooks and7actual compiled-handler browser cases pass; Azure confirms Active/successful merge preview. No full authenticated journey claim or scenario2 promotion. Delegated worker dev repair produced test-only PR112592/source8a7206df2 on freshe8e77ea: obsolete Redis cache assumptions replaced by persisted retry-state equality;1246tests/coverage/build/lint/hooks pass,12existing skips, onefile+2/-6. Parent verified actual outputs/code/PRs; auto-complete off for new worker PR, source retained, neither PR completed/deployed. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], [[M6 Operations and Testing]], catalog and durable memories; original/unpublished work preserved and owned smoke resources cleaned.
## [2026-11-24] Query & Update | Publish FMAP/FSMA small-viewport header DEV PR112594

Normal-pushed `fix/1556152-small-screen-header` and created [m6 PR112594](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112594) into dev for1556152. Azure confirms Active/non-draft, exactsource73b36eabc917047943da9182df8512c53f58d197,6intended frontend files and successful merge preview. Markdown body embeds labelled synthetic FMAP/FSMA screenshots, prior3,071tests/build/native-browser evidence, QA/zoom limits and rollback. Updated [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]], catalog, memory and publication evidence. No source edits/new test run, README changes, auto-complete, merge or deployment; user APFS/RRP edits untouched.


## [2026-11-24] Query & Update | Mark notifications read with one browser request

Local red regressions reproduce client100-ID fan-out/partial-error toast on transport failure and old backend400for205IDs. Committed/pushed same original branches: Functions56b1456a3bab234c0ea4401c6723d8816b11c885 (2files) moves batching behind the endpoint; frontend6b62ce07f479ee319550066c0f16b6db70282fd6 (3files) sends one complete snapshot and preserves truthful acknowledgements. Actual panel/service/API methods→real local HTTP→actual Functions handlers/Cosmos helpers with owned in-memory storage proves one205-ID FYA request/205writes/peak10, excluded arrivals/other categories across reload, one207-ID partial request/206reads, and one503request/0writes. Original live database failure not independently identified; no Azure identity/storage/live-data claim. Frontend16focused/3068full and Functions33focused/3689full pass (17/18existing skips); production frontend build, scoped lint/format and normal hooks pass with existing warnings. Created active DEV[Functions112597](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112597) and [frontend112598](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112598); Azure verifies exactsource/scopes and successful merge previews. Backend-first rollout, frontend-first rollback, auto-complete off. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog/memory/evidence; owned scaffolds/build/services/browser cleaned. No README/worker/reference/lifecycle changes, merge/deploy or real notification writes.
## [2026-11-24] Query & Update | Publish standalone action-plan freeze and sticky-heading PRD PR112600

Prepared an eight-file backport directly from production65feadeef instead of promoting full-dev/full-reassessment. Combined initial shared-table support, personalized first-two-visible-column freezing and viewport-aware headings. Real PRD component/dialog/CDK drag/drop/persistence/cancel/reset/hide/tab/resize smoke and11focused/build/lint/hooks pass. Full suite2,237pass/1fail/21skips; unchanged detached production independently reproduces the same UCSR computed-style failure (54pass/1fail), explicitly documented without unrelated test changes. Normal-pushed a6e0c546701b72b10aff370d7c358023703d7f2a; Azure verifies [m6 PR112600](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112600), targetprd, Active/non-draft,1556152association,8files and successful merge preview. Synthetic PRD screenshots and rollback embedded; broad111833 overlap noted. Updated [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]], catalog, memory/evidence. Owned smoke/server/browser/baseline resources cleaned; user edits untouched. No auto-complete, merge, deployment or production write.


## [2026-11-24] Query & Update | Resolve Functions monitoring-audit PR108982 dev conflicts

Composed three conflicts on isolated dev-based worktree: current createdAt/legacy-_ts cursors plus pending-status SQL visibility before paging, moved fake-timer repair, and developer-only cleanup without breaking legitimate early utility routes. Normal hooks/push published a47686065d83c09bd9c6f74e8466610de6d5ffc2 to existing [PR108982](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/108982); Azure confirms Active,15files and successful merge preview against advanced dev93da368. Tested source incorporated d742573. Focused217/full3724tests pass,18existing skips; current reference dev37877ba via M6_REFERENCE_ROOT resolved stale-sibling data failures without test edits. Scoped lint/format and mandatory related-test hooks pass; unchanged coverage thresholds still fail, no CI-green claim. Native actual Core handlers/Cosmos/Redis/Temporal prove membership, actor/snapshot/history, exact termination/cache isolation/retry dedupe and28hidden/7visible report rows across2/2/2/1pages; owned resources cleaned. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], [[M6 Operations and Testing]], catalog/memory and PR thread642075. No force push, hook bypass, scenario2 import, PR completion, deployment or live cleanup.
## [2026-11-24] Query & Update | Update existing FM Reassessment PRD111833 with final action-table headings

Based on live releasefd3dfd3fc, applied only six-file73b36eabc header follow-up while retaining personalized freezing and notification/My Task routing. Normal hooks/push publish3d3e8cfc9a76fbb8b7a59f417290e295d49afb77 to the existing source, not a new PR. Integrated11focused/build/real four-mode dialog/drag/reload/scroll smoke pass; full2,793pass/1same unchanged-baseline UCSR assertion/21skips remains explicit. Azure confirms [PR111833](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111833) Active/non-draft/prd, correctsource/work items, successful merge preview and133files across two pages. Updated bounded description without dropping coordinated links, ETag or exact security/data/rollback warnings; informational thread642097 embeds current synthetic release screenshots. Updated [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]], catalog/memory/evidence. Owned source scaffolds/runtime removed; original APFS/RRP edits, other-repo PRs and standalone112600 untouched. No auto-complete, target merge, deployment or business-data write.


## [2026-11-24] Query & Update | Review Cost Estimates requirements before implementation

Read all seven tasks under1560863, parent description/12acceptance scenarios, all eight comments and three embedded mockups. Compared current FMA Review Progress table/sidebar/actions/validation and Cost Estimates activation points. Recorded unresolved batch-versus-type approval, version lifecycle, submitted evidence permissions, automatic review-start semantics, FYA/FYI contradictions, activation/assignment/closure and validation/date gaps in [[M6 Cost Estimates Requirements Review 1560863]] and linked the Design index. Requirements/source review only; no application edits, runtime verification, PR or deployment.

## [2026-11-24] Query & Update | Publish Cost Estimates BA clarification questions

Posted user-requested Markdown comment20344177 on story1560863 after checking latest discussion. Azure confirmed saved text and rendered eight numbered question groups, prioritizing submission unit/versioning/document permissions and explicitly separating proposals from requirements. Updated [[M6 Cost Estimates Requirements Review 1560863]] with publication evidence. No application changes.

## [2026-11-24] Query & Update | Clarify Cost Estimates workflow trigger stages

Re-fetched story1560863 and tasks1561236/1561294. Distinguished Not Started task/workflow-record creation on saved FMS assignment from RF review routing on Submit for Review → Continue, with document Save remaining preparation. Recorded unspecified Temporal start boundary and parent scenario4's compressed wording in [[M6 Cost Estimates Requirements Review 1560863]]. No application changes or additional Azure comment.

## [2026-11-24] Query & Update | Prioritize Cost Estimates written requirements over outdated mockups

User confirmed mockups are outdated. Updated existing Azure comment20344177 to version4, preserving the user's version3 greeting/mention; removed screenshot/navigation questions and speculative sidebar columns, and recorded explicit requirement behavior instead of redundant action/start questions. Azure saved response verified changes. Updated [[M6 Cost Estimates Requirements Review 1560863]] and project feedback memory; no application changes.

## [2026-11-24] Query & Update | Check Regional Focal notification triggers

Updated [[M6 Regional Focal Resolution]] with current Settings source, actual-handler isolated change/same-focal Save smoke showing zero FYI starts, retained generic worker delivery and historical assigned/unassigned recipients. Fresh Azure reads confirm DEV111393 and PRD111857 completed; deployment/mailbox behavior remains unverified. Updated M6 index; no application changes, live writes or mail.

## [2026-11-24] Query & Update | Restore Regional Focal assigned and unassigned notifications

User superseded update-only decision and requested restoring the removed notification logic. Restored original trigger on local backend branchfix/restore-regional-focal-notifications while preserving cache/reassignment/audit behavior. RED/GREEN recipient regression and32 focused tests pass; actual-handler/starter localhost HTTP PATCH proves200, reassignment, both notification targets and region/audit/cache effects without external writes or mail. Removed an unrelated obsolete UCSR wording/configuration test exposed by the full suite; no UCSR production changes. Updated [[M6 Regional Focal Resolution]], M6 index and durable project memory. No PR, push or deployment.

Restoration finalized:275 backend suites/3724 tests pass,18 existing skips. Local commits`70416fa3` (obsolete UCSR copy-test removal) and`91104270` (Regional Focal restoration); normal commit hooks pass. No backend build script; handler syntax check passed. No push, PR or deployment.

## [2026-11-24] Query & Update | Publish Regional Focal notification restoration DEV PR

Pushed backend branchfix/restore-regional-focal-notifications and created [PR112678](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112678) into dev. Azure response confirms Active/non-draft and expected branch pair; description records3724 passing tests, isolated HTTP proof and retained original retry/same-focal send semantics. Updated [[M6 Regional Focal Resolution]], index and project memory. No merge, autocomplete, PRD PR or deployment.

## [2026-11-24] Query & Update | Backport Regional Focal notification restoration onto PRD

Created isolated branchfix/restore-regional-focal-notifications-prd from freshprdcd3010b and applied only restoration91104270, without conflicts or unrelated dev cleanup. Fresh31 focused tests and source quality/syntax pass. Actual prd baseline/candidate handler plus starter localhost HTTP proves200 and zero→one FYI batch with assigned/new and unassigned/old targets, preserving region/audit/cache. Updated [[M6 Regional Focal Resolution]] and durable memory; no live mail, data writes or deployment.

## [2026-11-24] Query & Update | Publish Regional Focal notification restoration PRD PR

Created [m6-functions PR112682](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112682), Active/non-draft, branchfix/restore-regional-focal-notifications-prd→prd, commitbae8339. Two-file restoration only, excluding unrelated DEV cleanup;31 focused/3113 full tests pass,18 skips, fresh actual-prd HTTP comparison and normal hooks pass. Updated [[M6 Regional Focal Resolution]], M6 index and project memory. No merge, autocomplete, deployment, external writes or real mail.

## [2026-11-24] Query & Update | Unify frontend layout and below-header scrolling

Updated [[M6 Frontend Layout and Scroll Ownership]] with direct-local changes to the Angular shell, rule-backed page wrapper and both content-body variants. Authenticated localhost checks with MKL/ANB show two My Tasks scroll owners and no shell scroll. E-055002-001 Nomination/Preliminary had duplicate 32px padding; redundant wrappers were removed and measured at one 32px inset matching Financial Analysis. Build, 11 existing focused tests and affected-source lint pass; build budget/CommonJS warnings remain. No worktree, commit, PR or deployment.

## [2026-11-24] Query & Update | Repair monitoring gutter and block-parent Setup collapse

Recorded two local layout corrections in [[M6 Frontend Layout and Scroll Ownership]]: APFS/AEFS Monitoring reserve a 32px inline-end gutter only while Quick Navigation is open; E-049423-005 Setup receives explicit page-host height under its block parent. Browser proof shows monitoring gap 1→33px, closed padding/margin 0px, Setup page height 0→668px with six visible/rendered agency rows and working body scroll. Exact non-impersonated Setup URL and MKL/ANB regression screens were exercised. Production build passes with existing budget/CommonJS warnings. No business-data writes, commit or deployment.

## [2026-11-24] Query & Update | Restore country routes and covenant tabs

Extended [[M6 Frontend Layout and Scroll Ownership]] with bounded Country Detail/Covenants route hosts; restored BAN Overview, country/sector assessments, CAP list/detail and projects. Parent browser proof covers direct routes, country/sector tab navigation, CAP15/project25 rows and scrolling with fixed header; all three covenant tabs render visibly. Accounting tab insets now match Covenants at32px; APFS/AEFS Quick Navigation aligns with monitoring cards at1440/1024 widths and remains fixed on scroll. Final build/lint pass;80 focused tests pass,1 existing skip. Existing budget/CommonJS warnings retained. No business-data edits, worktree, commit, PR or deployment.

## [2026-11-24] Query & Update | Reserve Project Covenants navigation gutter

Updated [[M6 Frontend Layout and Scroll Ownership]] after user-reported close table/navigation spacing. PC's zero inner padding and fixed drawer `me-3` margin made cards overlap the drawer area by14px. Scoped active-form reservation now includes the existing32px page inset plus1rem drawer margin. Browser measures32px card-to-navigation gaps at1440/1024 widths, unchanged32px left inset and zero shell scroll; closing navigation clears padding. No business behavior or data changes.

## [2026-11-24] Query & Update | Tighten Project Covenants navigation spacing

User questioned the initial32px gutter. Reduced only the card-to-Quick-Navigation gap to24px; retained32px outer page inset and drawer margin compensation. [[M6 Frontend Layout and Scroll Ownership]] records browser measurements at1440×1000 and1024×768:24px gap,32px left inset, shell scroll0 and closed extra padding0. CSS-only adjustment verified on localhost; no business-data changes.

## [2026-11-24] Query & Update | Diagnose Alex's ticket1535924 Scenario2 failure

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and the M6 index from Alex's09:02UTC comment and four screenshots: manual-trash Scenario1 passes; future cleanup fails on E-053276-002/Tripura Urban Planning & Development Authority. Fresh ADO confirms older PR108981/108982/108983 completed but explicitly exclude automatic deletion. Fresh remote worker dev skips false-Required agencies without reconciliation; executing its real activity with in-memory external adapters leaves both eligible FY2027 fixtures intact (expected0, actual2). Scenario2 remains separate/local. Retest must follow successful second Complete Setup; FY2026 stays and linked ref-docs protect. No REG mutation, application edit, deployment or independent REG-binary certification.

## [2026-11-24] Query & Update | Unify Reports and audit every Angular route

Recorded [[M6 Angular Route Layout Audit]] and extended [[M6 Frontend Layout and Scroll Ownership]]: all21 Reports and index, FMAP/FSMA hosts, FM PPR, Reassessment/UCSR, eight APFS/AEFS screens and seven reachable standalone forms. Extracted all10 route arrays with TypeScript AST:71 concrete leaf patterns,2 wildcard screens,7 redirects. Corrected bare APFS/AEFS redirects; final report gutter is24px outside the main scrollport. Browser proof covers independent scrolling,32px insets, responsive header and390px overlay. Final build and targeted ESLint pass;185 existing focused tests pass. Four screens remain explicitly unverified for permissions/real IDs; UCSR groups and disbursement/evidence have separate data/integration limits. No business-data writes, worktree, commit, PR or deployment.

## [2026-11-24] Query & Update | Verify T0A Settings and enlarge typography

User supplied T0A for local Settings. Updated [[M6 Angular Route Layout Audit]] and [[M6 Frontend Layout and Scroll Ownership]] from all four authorized tab checks. Removed redundant scroll/padding layers, scoped tab CSS, aligned content at32px and raised table/header text to14px with12px role descriptions. Desktop,1024px scrolling and390px keyboard/horizontal-table behavior verified; no configuration-write requests captured. Reports regression retains0 tab padding after Settings. Build/lint pass;6 existing Settings save-service tests pass. Remaining unverified route cases are three missing-ID details, not Settings access. No permission changes, business-data edits, worktree, commit or deployment.

## [2026-11-24] Query & Update | Publish ticket1535924 Scenario2 dev PRs

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index and task verification with Functions PR112750/b448a83f, worker PR112749/648871b3 and frontend PR112748/9ff821ff. All target dev, Active, successful merge preview, auto-complete off, ticket-linked and cross-linked; originals preserved. Final4,052backend/1,657worker/3,084frontend tests pass, builds/replay/scoped checks pass; existing Functions global coverage gate remains red.44native compiled-worker/HTTP/Session-Cosmos/Redis/Temporal checks and actual Angular audit browser rendering pass. Closed duplicate-maintenance source deletion and audit-plan mutation bypasses. Owned fixtures/services/scaffolds/tabs cleaned; no merge, deployment, live cleanup or backfill. Live Azure identity/topology/history and writer-drain prerequisites remain.

## [2026-11-24] Query & Update | Remove README changes from ticket1535924 PRs

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index and task source metadata after the user's scope request. README-only commits8716a92d/7bc76f95 restore Functions/frontend pre-PR content and are pushed to PR112750/112748. Remote file lists confirm no README deltas; worker PR112749 already had none. Implementation, tests and other documentation unchanged; no tests/builds rerun, no merge or deployment.

## [2026-11-24] Query & Update | Explain worker1535924 change size and responsibilities

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index after the user questioned the Temporal diff. Actual committed numstat separates2workflow files(+43/-7),18other-production(+2637/-638),20logic tests(+7014/-328),6scripts/docs/config(+676/-31). Explained persisted completion/replay versus chosen cross-cutting source/linked-write/creation/recovery guards; Functions remains destructive owner. Named broader persistence review scope and that tests do not prove minimum design. No implementation/PR changes; any split must land guards before destructive activation.

## [2026-11-24] Query & Update | Publish frontend layout PR

Updated [[M6 Frontend Layout and Scroll Ownership]], [[M6 Angular Route Layout Audit]], project index and scroll-ownership memory with [PR112778](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112778), `fix/unify-page-layout-scroll` → `dev`, commit8b94ed7a7. Existing local working copy retained, no worktree. Both scoped reviews approved; pre-commit ESLint/Prettier, post-hook production build and271 existing tests passed with1 existing skip. Final T0A Settings/MKL Country Risk browser smoke confirms14px table text,759px report body,24.40625px filter gutter and shell scroll0. Three PR screenshots uploaded and byte-verified. Active/non-draft, successful merge preview, auto-complete off; no merge, deployment or policy bypass. Existing missing-ID/data/integration limits remain documented.

## [2026-11-24] Query & Update | Remove README changes from layout PR

Updated [[M6 Frontend Layout and Scroll Ownership]], [[M6 Angular Route Layout Audit]] and project index after the user's request. README-only commit `acdf4ddfc` restores exact pre-PR content and is pushed to [PR112778](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112778). Remote inventory confirms138 changed files and no README. Layout code unchanged; no tests/builds rerun for this documentation-only correction. PR remains Active targeting dev; no merge or deployment.

## [2026-11-24] Query & Update | Restore simple1535924 dev PRs after merge/revert

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], project index, existing task spec/verification and durable memory. User rejected broad write-fence/recovery design; published minimal Functions112787, worker112785 and frontend112786 into dev, cross-linked/ticket-linked, Active, successful merge previews and auto-complete off. Abandoned old active Functions112750 with description/commits preserved; old worker/frontend112749/112748 were already merged/reverted. Backend/worker each change five production files; no README/shared persistence/framework changes. Review found/fixed bounded cross-completion pending-audit handoff and manual create collision. Final full tests3776/1284/3084, worker/frontend builds, five generated-history variants,33actual compiled-worker HTTP/JWT/Session-Cosmos/Redis/Temporal checks and actual APFS/AEFS audit browser proof passed. Owned emulator Exit139 recovered by restart; no production weakening. Unknown deletion time remains blank; prior actor/snapshot/audit and references retained. Residual simultaneous ref-doc upload race explicitly documented; known global Functions coverage gate not remeasured. Owned resources/scaffolds removed. No merge, deployment, live cleanup or backfill.

## [2026-11-24] Query & Update | Explain minimal1535924 file count and optional split

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and index with runtime/test/replay/doc classification and ownership rationale. Worker chooses when; Functions reuses existing audited deletion; frontend only renders unknown time. Source search confirms the focused HTTP adapter has one production caller, so its separate file is an optional organizational split, not a Temporal requirement. Retry/handoff and deployed-history compatibility explain extra implementation independently of the simple business predicate. No code, PR or runtime changes; no tests rerun for this explanation.

## [2026-11-24] Query & Update | Restore original FULL1535924 after explicit selection

User explicitly selected original complex pre-simple code, not removal of all changes. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index, task spec/verification and durable memories. Normal follow-up commits restore Functions8716a92d as`a9dc5254` and worker648871b3 as`2489babd` in existing PRs112787/112785; frontend112786 unchanged because feature content already equals original7bc76f95. Worker preserves advanced-dev26835ccb subject-link/notification-mail fix. Original fences/reservations/manifests/recovery/visibility/maintenance restored; simple-only adapter/handoff removed. Published inventory67/46/5 files, no README, all Active into dev, previews successful, auto-complete off and ticket linked. Final backend540focused/4052full and worker306focused/1657full pass; worker build, scoped lint/format, five original replay variants plus simple-history compatibility and40actual native checks pass. Actual source/refdoc guarded writers reject deleted identity/link. Existing frontend proof reused for identical code. Known coverage gate not rerun/weakened. Old112750 preserved closed with restoration thread642923. Owned resources/scaffolds removed; no force-push, merge, deployment, live cleanup or backfill.

## [2026-11-24] Query & Update | Explain restored1535924 runtime flow in plain language

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index and durable memory from actual restored source. Separated business selection/delete/create from logical admission, manifests, permanent fences and explicit recovery. Recorded that Complete Setup persists before child cleanup; cleanup failure does not roll setup back, retries are bounded and stale completion skips creation. Explained broader writer changes prevent admission bypasses; no additional business guards. No code, PR or runtime changes; no tests rerun for explanation.

## [2026-11-24] Query & Update | Investigate PRD HTTP Function outage

Created [[M6 PRD HTTP Function Outage 2026-11-24]] and linked project index. Read-only live Azure evidence: HTTP host stopped12:32:35UTC, last completed HTTP12:30:29UTC, platform buckets12:35onward all5xx while timer groups continue. Recorded curl zero-byte timeouts, successful11:32deployment metadata with malformed response caveat, older Datadog/Node errors without causal attribution, misleading detector limitations and safe authorized recovery checks. No restart, configuration/deployment change or production data write.

## [2026-11-24] Query & Update | PRD restart blocked by Azure RBAC

Updated [[M6 PRD HTTP Function Outage 2026-11-24]] and index. User authorized restart; actual15:48:23UTC `az functionapp restart` failed with AuthorizationFailed for Microsoft.Web/sites/restart/action. No restart or bypass performed. Subsequent GET/api/keys still timed out15s; recent HTTP/start-stop query empty. Recovery requires an authorized operator or approved RBAC/PIM activation; post-restart verification remains unavailable.

## [2026-11-24] Query & Update | Run real Functions Host and enable runFunc for local UI test

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index, task receipt and durable memory. User requested actual Host, not wrapper smoke: launched restored `func start`7071 with background timers disabled and owned Azurite; flipped only local frontend development runFunc to true, uncommitted. Authenticated visible browser loaded real All Projects through localhost API200/CORS204. Safe actual reconciliation probe returns503 missing worker application auth; real visibility guard returns409 on current Eventual Cosmos. Existing root worker18397 lacks restored code and was preserved. SignalR3000 unavailable. Did not click Complete Setup/reset/delete or weaken guards/provision cloud identity. Host/Azurite and runFunc=true left active for user; cleanup E2E remains explicitly blocked, not passed.

## [2026-11-24] Query & Update | Isolate restored worker and align real local Host

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index, runtime receipt and memory after clearing the agent-actionable worker-version blocker. Original platform hardcodes default queue; left platform and user worker18397 untouched. Temporary SDK launcher uses actual compiled source2489babd registration/workflows/130activities/interceptors on m6-default namespace,1535924-real-host queue; worker RUNNING and Temporal reports one poller. Restarted only owned Host as real1535924-functions-host-v2 with matching queue; actual All Projects/UI API200 re-observed. Host/Azurite/restored worker remain live. No business mocks, cloud identity provisioning, policy weakening, PR changes or project Complete Setup/reset/delete. Full cleanup E2E remains blocked by missing real app authentication and configured Eventual Cosmos.

## [2026-11-25] Query & Update | Investigate Alex1535924 findings after rollback

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and project index after reading revision59,
all11 comments, Alex/Maria screenshots and fresh remote repository/PR state. Functions112787 and
worker112785 are Abandoned; frontend revert112800 Completed, superseding earlier Active claims.
Distinguished FY2026 due date30-Sep-2026 from actual submission and retained its preservation rule.
Worker dev still has creation-only completion after reconciliation revert. REG browser access
redirected to ADB login; no deployed-build/data certification, application edit or live reset/delete.
Prior rollback makes implementation-versus-ticket-reply intent the remaining user decision.

## [2026-11-25] Query & Update | Fresh1535924 dev fix with concurrent-upload protection

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], project index and task spec/receipt with
the user's fresh-dev and concurrent-upload selections. Kept abandoned PRs untouched. Implemented
focused authenticated reconciliation, atomic ref-doc guards and durable admission before Temporal
termination. Native30 dependency-backed checks, worker1286 tests/build, seven generated replay
variants, frontend6 tests/build and real Chromium audit rendering pass. Backend190 focused pass;
two unrelated full-suite tests and one lint issue also reproduce untouched dev. Independent guard
and deletion/worker reviews PASS after failing-before/passing-after admission regressions.
No commit, push, deployment or live business deletion. Local credentials/metadata adapters and
REG authentication limits recorded; owned native fixtures and proof services cleaned.

## [2026-11-25] Query & Update | Publish fresh1535924 dev PRs

User requested PR creation. Published Functions112811 at2a5b70c6, worker112810 atfca6b98d and
frontend112812 atf1d46a02. Verified dev targets, Active/non-draft state, exact source commits,
ticket1535924 links, successful merge previews and23/10/2 changed files. README.md unchanged.
Descriptions cross-link companions, state baseline test/lint failures and rollout limits; frontend
includes actual Chromium screenshot. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]],
index, task spec/receipt and durable memory. No code edits, new test claims, CI monitoring,
auto-complete, merge, deployment or live business deletion.

## [2026-11-25] Query & Update | Separate1535924 application and ad-hoc tool scope

User clarified the application does not call `internal-dev`, including `hardDelete`; these are
dev-team ad-hoc repair tools. Recorded the boundary in [[M6 APFS AEFS Audited Core Deletion Feasibility]],
the project index and existing durable memory. Distinguished app shared-persistence guards from
additional per-tool safeguards. No code/PR edits, new verification claims or live data operations.

## [2026-11-25] Query & Update | Correct1535924 ownership for isolated worker network

User confirms worker cannot reach/authenticate to Functions. Temporarily drafted112811/112810,
removed the callback/auth/configuration, moved automatic cleanup/audit directly into worker and
restored manual/ad-hoc/import/export/maintenance behavior to dev. Functions keeps six app guard files.
Reproduced and fixed overlap404 fabricated timestamps and admitted retries stranded by missing FA
setup rows, including cross-type recovery. Native direct proof passes38 assertions with zero
Functions requests; worker1301 tests/build/lint and seven generated replays pass. Reduced Functions
3764 pass with two known untouched-dev FMAP failures. Both final independent source reviews PASS.
Published Functions1183d155 and worker232d5929 to existing dev PRs112811/112810. Frontend112812
atf1d46a02 unchanged. ADO verifies all Active/non-draft, ticket1535924 links, merge previews,
auto-complete off and scopes6/15/2. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index,
task spec/receipt and durable memory. Owned fixtures/services/scaffolds cleaned; user services untouched.
No CI-green claim, merge, deployment, live identity or deployed-history certification.

## [2026-11-25] Query & Update | Trigger merged dev into DEV and REG

Observed1535924 PRs112811/112812/112810 Completed and pinned current dev merge commits. Triggered
Functions455472/frontend455473 for DEV and REG only; observed both Functions deployment stages
succeeded, then triggered worker455479 with SIT/UAT/PRD explicitly disabled. Readback verified all
three branch versions and environment selections. No merges, stage skips, YAML overrides or policy
bypass performed. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], [[M6 Operations and Testing]],
task receipt/spec, index and memory. Frontend/worker were still in progress at readback;
final deployment success, application health and deployed histories were not certified.

## [2026-11-25] Query & Update | APFS notification read404 and opaque URL identity

Network269/369 and latest dev254fac57 identify the LJA first-notification404 as PATCH identity corruption, not APFS navigation. No Cosmos data access. Encode only PATCH/DELETE ID path segments; preserve stored IDs, bulk JSON, auth and workflow URLs. Actual Angular/native Functions-host replay and RED/GREEN API regressions prove the fix; latest-dev3,086tests/17existing skips, release-branch23API tests, both builds and scoped lint/format pass with existing warnings. Published frontend DEV112851/source9506af7d8 on original feat/1558449-notification-read-state via two clean cherry-picks, exact2-file scope and successful Azure merge preview. No merge/deploy or README/backend change; owned scaffolds/services/tabs/integration worktree cleaned. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog and memory; manual completion must retain the source branch.

## [2026-11-25] Query & Update | Plan Container Apps jobs and internal-tools migration

Created the proposed plan at m6-container-app/docs/migration/scheduled-jobs-and-internal-tools-plan.md. Read-only AST reconciliation covers32timers/22files,19internal JavaScript files,25HTTP registrations,72Utils selectors and25migration keys. Source inspection and official Azure/Nest docs support two execution entrypoints in the existing Nest project, without unrelated consumers. Recorded PR dependencies, folder ownership, runtime/logic/resource gates and disable-drain-enable cutover. Preserved PRD reminder-off policy and Angular's legacy /api/keys dependency. Added [[M6 Container Apps Jobs and Internal Tools Migration Plan]], linked the older [[M6 Functions NestJS Migration Architecture]], index and durable memory. No application code change, business-job execution, PR, deployment, deployed-state or runtime-parity claim.

## [2026-11-25] Query & Update | Confirm separate Azure resources for jobs and HTTP

User confirmed jobs deploy separately on Azure Container Apps Jobs, while HTTP endpoints deploy on Azure Container Apps. Updated the migration plan, [[M6 Container Apps Jobs and Internal Tools Migration Plan]] and durable memory to distinguish this confirmed deployment boundary from proposed code layout and shared-image choices. Recorded independent deployment targets, per-resource configuration/identity and rollout/rollback; HTTP deployment must not update or execute jobs automatically. No application implementation or Azure deployment performed.

## [2026-11-25] Query & Update | Clarify shared code in Container Apps structure

User requested explicit placement for constants, helpers, utilities and other shared code. Updated the migration plan and [[M6 Container Apps Jobs and Internal Tools Migration Plan]] with proposed shared/constants, shared/utils and shared/types, feature ownership for domain code, and platform ownership for technical providers/HTTP adapters. Kept one utils name, no generic SharedModule, no unused scaffolding and no reverse runtime/domain imports into shared. Updated index and durable memory. No application code or deployment changes.


## [2026-11-25] Query & Update | Publish complete monitoring feature into PRD

Created ready Functions112870, worker112871 and frontend112872 targeting prd from isolated feature-only branches. PRD lacked Scenario1; exact original manual/Create/audit waves and corrected direct-worker Scenario2 are combined without unrelated dev, package/platform/pipeline/README changes. Remote readback confirms tested35a5f731/6ad4f8f4/77092792,20/20/15file scopes,1535924 links, successful merge previews and auto-complete off. PRD-target Functions3197pass/18skip; worker961pass/12skip plus one unchanged baseline QA-manager assertion; build/focused21, frontend14/build/lint, seven generated replay cases, native50 actual Session SDK/Redis/Temporal assertions and actual Angular dialog pass. Independent source/native reviews PASS; screenshots attached and linked. Source-inspected manual timestamp retry limitation is tracked in child1562517, preserving Scenario1 parity. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index, task spec/receipt and durable memory. Owned proof services/container/UI drivers/temp exports/dependency symlinks cleaned; user services and main checkouts preserved. No PRD merge/deployment, cloud identity, full M3, deployed-history or CI-green claim.


## [2026-11-25] Query & Update | Publish notification feature and fixes into production

Created ready frontend112875/Functions112876/reference112874 to prd and worker112873 to main from clean release/1558449-notifications-production branches. Original feature branches retained; exact21/43/5/31file scopes, source SHAs, both tickets, reciprocal links, successful merge previews and no auto-complete verified. No unrelated DEV ancestry, README/package/pipeline/platform edits, merges, deployment, definition import or live backfill. Added the required production ifMatch dependency with native-SDK state tests, preserved production-only functionality and omitted absent DEV workflows. Production-source full tests2,253/3,285/1,132, utility43logic/typecheck/build, actual Angular/Functions-host click/bulk/reload/mobile, producer retries and conditional backfill proofs pass. Independent source and proof reviews approve within same-family runtime limits. Global backend coverage fails on untouched production too; thresholds/policies unchanged and PR112876 discloses it. Existing test-file format gate also reproduces on baseline, new block canonical. Owned scaffolds/services/tabs and coverage-baseline worktree cleaned. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog and memory.

## [2026-11-25] Query & Update | Start Container Apps migration with real regions pilot

Implemented the P01 HTTP/job baseline and regions reference-sync pilot in m6-container-app. Node24/ES2024 build,81unit/20HTTP e2e/6deployment-input tests, type-aware lint and both Bicep compilations pass. The final amd64 non-root image passed11actual Docker/MDM/Cosmos assertions, including reads/writes, preserved manual fields, repeat, rejection/failure and shutdown. Independent review passed; removed3redundant comments and unused Mau deployer advisories. Reproduced inherited deactivation-before-country-patch retry loss in both original Functions source and compiled target; created/read back Task1562543 without inventing production incident or triage metadata. Updated [[M6 Container Apps Jobs and Internal Tools Migration Plan]], index, repo plan/runbook/README and memory. P01 release gates and P02 remain open; no source/caller changes, commit/PR, deploy, schedule or retry activation. Emulator cannot certify Cosmos RBAC/RU; startup/memory budgets and cloud approvals remain unverified.


## [2026-11-25] Query & Update | Refresh existing notification production PRs

Updated descriptions of112875/112876/112873/112874 and read back exact text, unchanged sources/targets/scopes, both tickets, successful merge previews and no auto-complete. Fetched original notification branches already contain every approved fix; no code commit or new test run. DEV reference16cd83a/112856 changes pre-closing Approved/Declined to FYI, but its definition is absent from prd. PR112874 now explicitly leaves that correction with the separate1545433 workflow promotion rather than importing new business flow. Existing coverage/format limits remain. No merge/deploy/live data operations. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory and release receipt.

## [2026-11-25] Query & Update | Review Gladys's untagged notification classification rule

Read all six1558449 comments and rev54 through MCP, including Gladys20354164v2. Recorded action-required FYA, informational FYI, preserved existing tags and universal All membership. Remaining questions cover the business meaning of action versus UI buttons, and whether the new-notification reply extends to historical untagged records. Traced current producer, creation, filtering and title-prefix backfill boundaries. A storage-free probe confirms uncategorized creation rejects input with or without actions; no full API/database validation claimed. Updated [[M6 Notification Tabs and Read State Ticket 1558449]] and catalog. No code/PR/ticket changes, deployment or Cosmos access.

## [2026-11-25] Query & Update | Confirm new-only notification classification scope

User explicitly confirms the new classification rule applies only to new notifications. Existing data remains handled by the existing backfill utility. Historical-scope concern is closed; do not expand the title-prefix migration to infer action-based categories. Only the definition of business action versus UI buttons/navigation remains open. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog and memory. No code, PR, ticket or database changes.


## [2026-11-25] Query & Update | Resolve agency IDs in monitoring audit

User reports agency IDs at REG E-051077-003. Executable failing-before checks identify omitted lookupContext in DEV's APFS-specific audit action and missing canonical agency map in the accounting context. Reused buildAgencyLookupMap, preserved historical snapshots/queries and published DEV112897 atbd2e12a8. Updated open complete-feature PRD112872 to6bee09fe with16files; its existing route already passes context. DEV81/PRD34 focused tests, both production builds, scoped lint and actual APFS/AEFS Angular dialog checks pass. New screenshot attached to1535924 and linked from both PRs. Remote readback verifies heads/scopes/ticket links/merge previews/auto-complete off. REG redirects to ADB login; no authenticated deployed-version, full-suite, CI-green, merge or deployment claim. Driver index-path and fixture metadata mistakes were corrected without app changes. Owned artifacts/services/tabs/dependency symlinks cleaned; user environment edits preserved. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], catalog, task receipt/spec and memory.


## [2026-11-25] Query & Update | Assess Gladys Cost Estimates clarification

Read story1560863 comment20346422 version6 and re-fetched all eight requirement records/discussions. Confirmed batch workflow, per-type version counters, blank Others version, state-based edits, FYA return/FYI approval, primary task ownership/alternate access, Loan Closed actual-date lock and one visible task across multiple workflow records. Retained only partial-approval wording, subsequent-batch membership and missing-RF/date exception concerns. Classified mutable SharePoint content as an accepted limitation, not an unanswered snapshot requirement. Updated [[M6 Cost Estimates Requirements Review 1560863]] and its catalog entry. No application changes or Azure comment writes.

## [2026-11-25] Query & Update | Correct APFS audit fix using unaffected AEFS control

Supersedes the earlier shared-map diagnosis. User confirms AEFS is unaffected. Identical route/processor checks pass for AEFS and fail only APFS because its separate branch omits context:44pass/1APFSfail. Deleted that branch so APFS uses the existing AEFS accounting-service path. Removed unsupported shared-map changes and synthetic alias tests. DEV112897 at45ee8b5a now has only two project component/test files;80 focused tests, lint, production build and actual paired dialogs/project queries pass with zero final console errors. PRD112872 at9943db714 has15files and exactly matches original77092792 tracked content after forward-reverts, verified by git diff --exit-code; original runtime/review evidence applies, no fresh PRD rerun claimed. Updated both descriptions, final screenshot, task receipt/spec, [[M6 APFS AEFS Audited Core Deletion Feasibility]], catalog and memory. Remote heads/scopes/ticket links/merge previews/auto-complete off verified. No merge/deployment or authenticated REG claim. Owned driver files/build/server/tab/dependency symlink cleaned; user edits preserved.


## [2026-11-25] Query & Update | Post focused Cost Estimates follow-up for Gladys

User requested the remaining questions in the story discussion. Posted comment20355585 on1560863 with a Gladys mention and three numbered questions covering whole-batch approval, A v2/B v1 submission membership, and missing-reviewer/date exceptions. Proposals remain unconfirmed; resolved questions are not repeated. Independent Azure readback verifies saved version1, all headings and parsed mention. Updated [[M6 Cost Estimates Requirements Review 1560863]]. No application changes.

## [2026-11-25] Query & Update | Read Gladys final Cost Estimates follow-up

Read story1560863 comment20356007 version1 directly from Azure. Gladys confirms whole-batch approval, Option A/new-draft-only membership and keeping undated tasks with warnings. RF must resolve from the M3 primary regional department and FM Module Admin assignment; missing-RF draft/submission gating is not explicitly answered. Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and memory, distinguishing the conservative draft-allowed/unroutable-submit-blocked recommendation from confirmed rules. No Azure comment writes or application changes.

## [2026-11-25] Query & Update | Ask final missing-RF submission question

Posted user-requested comment20356074 on story1560863, mentioning Gladys and asking only whether to allow draft saving but block unroutable Submit for Review until RF data is corrected. Resolved batch/version/date decisions are not reopened. Separate Azure readback verifies text, version1 and parsed mention. Updated [[M6 Cost Estimates Requirements Review 1560863]]. No application changes.

## [2026-11-25] Query & Update | Implement and publish prefix-only new notification categories

Read all eight1558449 comments, including Hoang20355094v2 and Gladys20355589 approval. Implemented final-title FYI/FYA prefixes with optional category and All-only for untagged new notices; no action inference, title rewrite or legacy migration change. Verified production/feature Functions3324/3728 and worker1172/1280 full assertions, worker builds, scoped lint and actual-source insertion smoke. Removed obsolete category config/reference metadata; exact JSON/production baseline proof retained. Published DEV112925/112924/112923 on the original branches and updated production112876/112873. Frontend112875 source unchanged; corrected metadata. Retired zero-diff reference112874. Read back heads/scopes/tickets/merge previews and no auto-complete; repaired missing ticket links sequentially. Fresh production coverage exits1 on inherited global thresholds, not test assertions. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog, memory and release receipts. No merge, deployment, Cosmos access or live backfill. Temporary smoke source removed.

## [2026-11-25] Query & Update | Restore effective optional notification category configuration

User selected valid configured FYA/FYI before final-title prefix, then All-only. Restored optional backend/worker metadata ownership and forwarding in both retained feature/release branches,25backend and53worker config values per tree, plus14production/19feature reference values. Exact JSON restoration preserves all titles, recipients and transitions. Full backend3369/3773 and worker1229/1337 assertions pass; builds, scoped lint and four-tree actual-source insertion smoke pass with no cloud/data access. Production coverage remains below unchanged global thresholds. Independent review initially failed due provider capacity; fresh reviews dispatched after the full600000ms cooldown. Publication remains gated. Updated [[M6 Notification Tabs and Read State Ticket 1558449]] and [[M6 Notification Tabs and Read State Technical Design]]. No README/frontend/backfill changes, merge or deployment.


## [2026-11-25] Query & Update | Close final Cost Estimates BA clarification

Read Gladys comment20357212 version1, which quotes and explicitly accepts the full missing-RF proposal: permit otherwise editable draft saves, block Submit, identify missing department/RF assignment and preserve draft/Returned state without substitute reviewer. All questions raised in [[M6 Cost Estimates Requirements Review 1560863]] are now answered. Updated assessment, catalog and memory. External-link/SharePoint mutation remains an accepted limitation. No application changes or Azure comment writes.

## [2026-11-25] Query & Update | Propose scoped Cost Estimates implementation plan

Inspected current task projection, FMA document contracts, applicability/nomination dispatch, Temporal registration and due-date mapping. Prepared `tasks/1560863/plan.md` plus checklist mapping all seven BA tasks, with nine units, acceptance/runtime checks, three checkpoints and four proposed repo PR labels. Reuse existing engine/storage; scope latest-task projection to Cost Estimates; preserve historical batches and validate permissions server-side. Existing `tasks/plan.md` FA work remains untouched. Updated [[M6 Cost Estimates Requirements Review 1560863]]. Planning only, no application edits, test/build/runtime results, PR or deployment.

## [2026-11-25] Query & Update | Publish configured-category restoration on retained branches

Published user-selected configured-category priority after fresh independent correctness and comment/slop approval. Production Functions112876/source2d4757fc, worker112873/sourcec7f299a3, restored reference112874/sourceeaa0d10 and unchanged frontend112875/source6c0fe319 are Active. DEV Functions112925/source8bd6fdfd and worker112924/sourcef25f8049 are Active; empty reference112923/sourceb7c3306 is Abandoned. All original branches retained, normal hooks/non-force pushes passed, exact Azure heads/targets/scopes/tickets and no auto-complete verified. Prior note's3369/3773/1229/1337 figures are Jest test counts, not individual assertion totals. Post-commit actual-source insertion smoke passes; temporary runner removed, JSON proof retained. Inherited production coverage threshold failure remains unchanged. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog, memory and release trail. No merge, deploy, cloud/data access, backfill or README/frontend/e2e utility code change.

## [2026-11-25] Query & Update | Refine Container App native runtime and exception ownership

Recorded the user's rejection of one-to-one Function execution/logging contexts and requirement for typed ConfigService, injected structured AppLogger and consistent public4xx/generic5xx exceptions. Updated [[M6 Container Apps Jobs and Internal Tools Migration Plan]] and added [[M6 Container App Native Runtime and Exceptions]]. Captured actual failed-before checks for compressed error responses, JWKS outages, CSV validation and swallowed Nest shutdown-hook errors; targeted fixes and checks are recorded without claiming complete migration or cloud verification. Independent exception review identified remaining batch/cause gaps now being fixed. No PR, deployment or schedule activation.


## [2026-11-25] Query & Update | Add diagrams to Cost Estimates implementation plan

Added three Mermaid diagrams to `tasks/1560863/plan.md` for lifecycle, task/batch/version relationships and PR dependencies/readiness. Actual Mermaid parser validates all three saved blocks. Resolved isolated Eval import failure by testing a fresh Node process and supplying the parser's DOM prerequisite; no app dependency changes. Updated [[M6 Cost Estimates Requirements Review 1560863]]. Planning diagrams only; no application edits, browser-render proof, PR or deployment.

## [2026-11-25] Query & Update | Complete category-first notification DEV and REG rollout

User reported DEV merges and authorized dev-branch DEV/REG deployment. Functions455879/source9c854604 and worker455881/source88bde409 both have completed/succeeded DEV and REG stages, verified from actual Azure timelines and exact MCP source/parameter readbacks. All other environments explicitly disabled and existing non-target stages skipped. Worker overall partiallySucceeded from SAST succeededWithIssues; backend test stage succeeded while its actual test task was skipped by existing configuration. No CI-green claim or gate change. Current frontend455705/f344f5d3 and reference455552/c599dd91 already have both target stages succeeded, so no redundant deploy/import. Both bounded observers exited and temporary source removed; inputs, observations and final receipt retained in output/1558449-category-first-dev-reg-deployment.json. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], catalog, memory and decision trail. No production deployment, backfill, direct Cosmos query or authenticated business-flow smoke.


## [2026-11-25] Query & Update | Clarify Cost Estimates container ownership

Source-checked agency-doc persistence/project partition, workflow instance/task/definition/notification writes, comment trail projection and environment-gated task audit. Updated `tasks/1560863/plan.md` and [[M6 Cost Estimates Requirements Review 1560863]] with explicit container mapping, SharePoint binary storage, proposed cycle/version fields and latest-task projection semantics. No new container or implementation introduced.

## [2026-11-25] Query & Update | Verify full native jobs/tools migration and exception policy

Updated [[M6 Container Apps Jobs and Internal Tools Migration Plan]] and [[M6 Container App Native Runtime and Exceptions]] with full compiled ownership, native DI/config/logger and uniform RFC9457 behavior. Complete native suite917passed/0failed/1opt-in skip; separate HTTP20, infra12 and caller9 checks, strictTS/build and caller typecheck/build passed. Independent HTTP/native correction reviews approved. Recorded actual owned Cosmos/Redis, signed HTTP/JWKS, persisted Temporal restart, SMTP/MailHog and standalone verified TLS proofs, plus non-root patched-image runtime and visible caller target. Preserved worker/queue/cloud/parity limits; no deployment, cutover, source retirement or PR. Targeted dependency upgrades now audit clean; corrections tracked by Task1562959. Rewrote the pilot-only runbook for generic commands and actual deployment settings. Inherited retry defect remains Task1562543.


## [2026-11-25] Query & Update | Prefer ref-doc for Cost Estimates project-batch evidence

Compared shared RefDocService/component/metadata and FM readiness/PAP consumers against FMA agency-doc shape and agency-selection consumers. Revised the proposed plan to core/ref-doc with type=cost-estimates, itemId=cycle instance ID, server-owned version metadata and audit/core-ref-doc. Kept instance batch membership authoritative. Recorded shared-type/payload/version-column/audit/auth regression work and no fake agency/monitoring/date fields in [[M6 Cost Estimates Requirements Review 1560863]]. Earlier agency-doc choice was a proposal, not an implementation; no data migration, app edits or cloud writes.

## [2026-11-25] Query & Update | Close native hardening and repair visual-proof evidence

Closed local correctness/security Task1562959 with final suites, independent reviews and patched-image evidence. Saved the current zero-vulnerability audit separately from the pre-fix report. Independent closure audit caught a clipped screenshot; compared actual browser/window metrics, reduced the emulated viewport without application CSS changes, and persisted an independently inspected image showing the effective operations target. Saved the compositor lesson in global memory. Owned browser/server and temporary npm credentials were removed. [[M6 Container App Native Runtime and Exceptions]] remains locally implemented and release-gated; Task1562543 and cloud/worker/parity/capacity gates remain open.


## [2026-11-25] Query & Update | Pin Cost Estimates initial trigger to nomination completion

Source inspection corrects vague saved-assignment wording. Required toggle explicitly saves config only; Nominate → Continue completes FM Team Nomination and its Temporal worker then starts required activity children. Cost Estimates will be added to that hook, not triggered by saving a draft member or toggling Required. Updated plan diagram/T2/checklist and [[M6 Cost Estimates Requirements Review 1560863]]; existing completed nominations stay in T9 migration scope. No application changes or new BA questions.

## [2026-11-25] Query & Update | Add frontend Cost Estimates bootstrap for existing FMS assignments

User requests automatic initialization when opening an eligible project that already has published FMS. Updated plan/checklist and [[M6 Cost Estimates Requirements Review 1560863]] to share a server-owned idempotent ensure contract with nomination completion, preserve all existing cycles and reject active-only/failed-read-as-empty checks. Explicit Not Required, legacy missing config, stage/status policy, concurrency/202 and unvisited-project coverage are tracked. All three Mermaid diagrams parsed successfully. Planning only; no app code, runtime verification, Azure writes or cloud execution.

## [2026-11-25] Query & Update | Format migrated Nest code for readability

Formatted 388 TypeScript files under m6-container-app/src and test with existing Prettier settings and blank lines between methods/logical blocks. Canonical AST checks retained behavior; normalized equivalent quoted property keys rather than treating quote removal as a logic change. Settled Prettier's second-pass chain layout before its check. Strict types/build, native/coverage gates, 917 logic tests with one gated skip, 20 HTTP E2E tests and actual compiled HTTP 200/401/400/503 smoke passed. Updated [[M6 Container App Native Runtime and Exceptions]] and scoped memory. No API/refactor/dependency change, Docker rebuild or deployment.


## [2026-11-25] Query & Update | Refactor native job ownership and restore three-developer authorization

Updated [[M6 Container App Native Runtime and Exceptions]], migration docs and scoped memory. Split technical Temporal client ownership from workflow-domain policy, removed forwarding layers, consolidated ordered APFS/AEFS rules and kept private types beside their owner. Snapshot migration phases preserve request-local journal/ETag/recovery state. Restored the original three OIDs for internal-dev without copying decode-only/LOCAL bypasses; generic job and keys-client policies remain distinct. Strict types/build/architecture/coverage/policy gates, 954 logic tests, 28 HTTP tests, separately enabled Temporal integration, 56 monitoring and 14 snapshot compiled comparisons passed. Actual SDK and signed compiled HTTP/JWKS proofs passed, including all three developers, denied bypasses and configured heartbeat37. Independent final reviews are in progress; no new Docker image or live Entra/cloud/worker-completion proof, deployment, source retirement, automatic retries/schedules, commit or PR. All owned Temporal proof servers were stopped.

## [2026-11-25] Query & Update | Close independent native refactor and developer-access review

All four independent behavior/security/maintainability/comment reviews approved the frozen source with no must-fix. Applied only their two unused test imports and two comment deletions, proved production AST equivalence and exact test delta, then reran strict types/build, 954 logic tests with one gated skip, 28 HTTP tests, formatter, native/compiled authorization/CLI gates successfully. Closed local-correction Tasks1563072/1563082/1563084 at revision2. Persisted reviewed-to-delivered fingerprints and updated [[M6 Container App Native Runtime and Exceptions]], runtime runbook, index and memory. Owned Temporal port7235 was confirmed free; unrelated7233 was untouched. No new Docker/cloud/worker-completion proof or release/cutover authorization; inherited Task1562543 remains open.
## [2026-11-25] Ingest | Coursera Fundamentals of AI Agents — Module 1

Created [[02 Wiki/Personal/AI Agents/Comparing AI System Designs]] and [[02 Wiki/Personal/AI Agents/When to and Not to Use AI Agents]] from two user-provided course readings. Added both pages to the Personal Wiki and Global Index. Notes are written in English as requested.


## [2026-11-26] Query & Update | Implement and verify Cost Estimates1560863

Updated [[M6 Cost Estimates Requirements Review 1560863]], M6 index and scoped memory with the implemented four-repo feature, core/ref-doc ownership, published-assignment eligibility, shared idempotent initial producers, versions/history, durable effects, cancellation recovery and rollout prerequisites. Actual local UI/API/Temporal/Cosmos flows, two-tab pending/restart, completed nomination/replay, full affected suites/builds, independent reviews and real ops-fm-doc XLSX download passed. Original-source/feature-source request-count comparison stayed equal on the measured dataset. Recorded the final blank-context regression fix, baseline lint failures and external/deployed-history limits. No PR, deployment, production backfill or cloud write.

## [2026-11-26] Query & Update | Publish Cost Estimates dev PRs113060–113063

Updated [[M6 Cost Estimates Requirements Review 1560863]], M6 index and scoped memory with all four active/non-draft dev PR links, verified remote heads, story associations and auto-complete-off state. Isolated rebases preserved newer dev behavior and full native suites/builds passed. Current-dev smoke found and fixed Task1563165 audit filter double-decoding through failing-before/passing-after regressions and real API/UI record retrieval, without stored-ID migration. Attached an explicitly earlier local screenshot, recorded empty CI/status policy reporting and retained cloud/deployed-history limits. No merge/deploy/backfill; owned smoke resources stopped.

## [2026-11-26] Query & Update | Remove Cost Estimates worker callbacks and README changes

Updated [[M6 Cost Estimates Requirements Review 1560863]], M6 index, task contracts and scoped memory for operator correction1563393. All four dev PRs have README blobs byte-identical to dev. Worker uses direct live Cosmos/M3 context and Temporal producers; obsolete internal Functions route/key removed. Six failing-before focal regressions, final Functions3,940/worker1,498 suites/build, independent reviews and actual no-Functions single-slot plus public HTTP proofs pass. Remote heads, descriptions and work-item links verified; owned records/histories archived and services stopped. No merge/deploy/backfill or live-provider certification.

## [2026-11-26] Query & Update | Fix destination-less regional focal FYI download

Traced regional-focal producer, card, read handling and shared URL dispatch. Chromium actual-method replay downloaded null.html from empty href/download='null'; actual Angular service regression failed2cases/18passed. Added one blank-destination boundary while preserving read acknowledgment and valid links, with no title case or invented route. DEV44focused/3090full and production33focused/2255full tests, both builds/scoped lint and no-download replay pass; correctness/comment reviews approve. Fixed production test provider spy found by audit. Published same branch names through DEV113094/sourcea922395eb and updated existing production112875/sourcef1e2a3949; exact heads/targets/tickets/scopes and no auto-complete verified. Root worktrees with user edits untouched. Owned diagnostic tabs/server and temporary source removed. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory, decision trail and receipts. Authenticated feed unverified due SSO; no direct Cosmos, backend/worker/README change, merge, deploy or migration. Evidence output/1558449-regional-focal-download-evidence.json.

## [2026-11-26] Query & Update | Diagnose E-050285-002 missing monitoring after FA Complete

Created [[M6 E-050285-002 FA Monitoring Creation Failure]], linked the M6 index and saved scoped memory. Read-only Functions and Container Apps logs prove Reset HTTP200, parent Complete success and a child reconciliation ZodError on string createdDate across all three attempts. Verified running revision431, image/build455894 and exact source232653610805c5d4ea2d5347d58259cc364d5e05. Created and read back DEV Bug1563478 with exact run/error evidence. Recorded that reconciliation fails before year eligibility or creation; offending row/container/string format remain unverified because Cosmos is firewall-denied and browser access requires ADB sign-in. No code correction, project mutation, workflow recovery, deployment or PR.


## [2026-11-26] Query & Update | Explain Cost Estimates syncProjects

Updated [[M6 Cost Estimates Requirements Review 1560863]] and M6 index with source-backed bulk-versus-single synchronization semantics, four live assignment/date fields, focal-cache/Settings callers, terminal-history exclusions and Functions→Temporal direction. Distinguished this helper from bootstrap and worker producer acceptance; recorded sequential error propagation and503 on pending timeout. No new runtime/tests or product edits.

## [2026-11-26] Query & Update | Publish isolated production layout PR

Updated [[M6 Angular Route Layout Audit]], [[M6 Frontend Layout and Scroll Ownership]], project index and scroll-ownership memory with [PRD113101](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113101), source `release/prd-unify-page-layout`, commit `a3f22d02e`. Read back DEV112778 as completed. Promoted only its layout patch onto prd, preserving production bindings and excluding absent annual Reassessment/Project Risk Register screens. Remote132-file scope has no README/config/dependency changes. Hooks/build,245 existing tests with5 skips, Angular AST conservation and actual-component desktop/handset smoke pass. Fixed the isolated fixture's missing `.content` ancestor, not product code. Signed-in full-route audit remains unavailable at federation login. Production PR Active/non-draft, successful merge preview, no auto-complete. Main dev checkout preserved, ordinary clone/fixture/browser/server cleaned; no worktree, production merge, deployment or policy bypass.
## [2026-11-26] Query & Update | Explain FA reconciliation timestamp responsibilities

Updated [[M6 E-050285-002 FA Monitoring Creation Failure]] with top-level instance creation ordering, separate Complete trail identity, later-action supersession checks and their distinction from fiscal-year eligibility. Recorded that the observed top-level error path does not identify the source container or row. No code or project-data change.

## [2026-11-26] Query & Update | Add financial-accounting createdDate normalization script

Updated [[M6 E-050285-002 FA Monitoring Creation Failure]], the M6 index and scoped memory with the operator-requested `scripts/patch-financial-accounting-created-date.js`. The script reads the full API collection, normalizes strings with the requested Date/1000 formula, defaults to dry-run, backs up original timestamps privately, and patches only createdDate through the cache-aware ad-hoc endpoint. All91 script tests and actual CLI HTTP-fixture runs passed for mixed values,105 conversions across batches, idempotence, invalid dates, malformed reads and response-confirmation failures. Documented target/auth, timezone, partial-run and concurrent-edit limits. No live API use, data migration, worker fix/recovery, commit or PR.

## [2026-11-26] Query & Update | Remove FYA from requested document submission notices

Removed only three FYA keys for APFS review/deferment and AEFS “Requested Documents Submitted” templates. Kept unprefixed titles and all other values; new notices resolve to absent category/All-only, not FYI. Updated existing consumer behavior expectations; three failed-before cases now pass in the1,399-test full worker suite. Build/postbuild, scoped lint/format and actual compiled resolver/built-template smoke pass. Created worker DEV PR113150/source28045ebc on the original feature branch name from dev23265361; exact3files, ticket1558449, source/target, Active/non-draft state, merge preview and no auto-complete verified. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], catalog, memory and output/1558449-requested-documents-category-evidence.json. No production backport, merge, deployment, README change, direct Cosmos or historical notification patch.

## [2026-11-26] Query & Update | Backport requested document category removal into existing production PR

On explicit user request, cherry-picked only DEV28045ebc as04c11d27 onto the retained worker production release branch and updated existing PR112873→main. Only the same three category keys and matching expectations are added to the existing feature; no DEV merge/unrelated ancestry and overall32file PR scope unchanged. Fresh production1,229tests/112suites pass with7existing skips, build/postbuild, scoped lint/format and actual compiled resolver/built-template smoke pass. JSON comparison confirms every other value preserved. Normal non-force push and exact source/target/ticket/Active/non-draft/merge-preview/no-auto-complete readback verified. Updated [[M6 Notification Tabs and Read State Ticket 1558449]], index, scoped memory and production/category evidence receipts. Other repositories unchanged. No new PR, merge, deployment, direct Cosmos or old-data patch.


## [2026-11-26] Query & Update | Start Cost Estimates host preview

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and runtime notes with persistent loopback preview services, primary014 draft/version2/history and RF015 Review in Progress URLs. Actual browser Save/Submit/RF-open and persisted API reads pass. Kept real API/worker business paths, fresh workflow execution IDs and local fixture identities. Restored actual app Material icon-font imports in preview-only HTML; captured the loaded UI and opened the host browser. No cloud deployment/application data write or shipping source/README/PR change.

## [2026-11-26] Query & Update | Cost Estimates UI design access blocked

Recorded the operator's date typography, buttons, status badges and workflow sidebar corrections in [[M6 Cost Estimates Requirements Review 1560863]], its catalog entry and runtime notes. Figma nodes34085:519319 and34101:564844 are the requested visual references. No dedicated Figma MCP is mounted, desktop MCP is unavailable and actual browser MCP access requires login. Captured unchanged local page/sidebar states and inspected existing M6 components. No product changes, visual-parity claim, business-acceptance claim or PR updates. Preview services remain running.

## [2026-11-26] Query & Update | Align Project notification cards and remove APFS viewport gap

Updated [[M6 Frontend Layout Contract]], [[M6 Angular Route Layout Audit]], catalog and scroll-ownership memory. Direct local three-file change aligns Project cards with APFS/AEFS title/avatar/unread/timestamp sizes, moves unread dots into headers, preserves themed hover and click/action behavior, and removes obsolete CSS. The accounting parent, not agency-card margin, caused the32px external gap; source correction preserves32px top/horizontal insets with no bottom padding. Rebuilt layout replay confirms gap0 across desktop/tablet/handset and short/long content; actual notification component fixtures confirm native clicks/keyboard/actions and390px wrapping. Production build, targeted lint/formatting and172 existing tests pass. Authenticated route remains at federation login; no signed-in data-page claim, no new UI tests, README/worktree/commit/push/PR/deployment changes. Owned probe resources removed.

## [2026-11-26] Query & Update | Publish notification parity and APFS viewport dev PR

Updated [[M6 Frontend Layout Contract]], [[M6 Angular Route Layout Audit]], catalog and scroll-ownership memory with [DEV PR113158](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113158), branch `fix/notification-card-parity-apfs-bottom-gap`, commit `961701a8f`. Remote scope is exactly the three intended frontend files, no README. Hooks pass and committed objects equal the source already covered by production build/172 tests/native smoke, so unchanged checks were not repeated. Actual committed notification component screenshots were rebuilt, uploaded and byte-verified for desktop/mobile. Published description and source/target/head verified; Active/non-draft, merge preview successful, auto-complete off. Authentication and accounting-replay limits remain explicit. Owned screenshot resources cleaned; no worktree, production PR update, merge, deployment or policy bypass.
## [2026-11-26] Query & Update | Resolve Functions112870 and narrow worker112871

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], catalog and scoped memory. Functions normal merge3754ab651 retains monitoring-reference guards plus target ETag behavior, removing the LOCAL bypass.216 focused/3451 full tests with18 skips, scoped lint/syntax and actual Cosmos SDK loopback smoke pass. All33 full-lint errors occur in original-source-identical files. Worker657f457b9 restores baseline documentation and removes two proof scripts;20→17file scope, no docs/scripts, unchanged runtime/package/lock, build and78 focused tests pass. Normal-pushed both existing branches; verified exact heads, prd targets, linked ticket, successful merge previews, Active/non-draft and no auto-complete. Updated descriptions distinguish historical checks. No force-push, merge, deployment or live data change.


## [2026-11-26] Query & Update | Correct Cost Estimates UI from authorized Figma designs

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and task runtime notes after actual Figma MCP access to nodes34085:519319 and34101:564844. Eight frontend files correct date typography/formatting, raw header timestamps, button variants, status badges and the432px sidebar through existing M6 components. Native development build,47 affected tests and actual browser dialog/history/close/narrow-viewport checks pass. Written task1561295 revision6 remains authoritative; no mock-only comment/reassignment command, API/worker/README change or PR publication. Saved actual visual evidence and left corrected localhost4283 preview running.

## [2026-11-26] Query & Update | Publish production notification and APFS follow-up

Updated [[M6 Frontend Layout Contract]], [[M6 Angular Route Layout Audit]], catalog and scroll-ownership memory with [PRD PR113170](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113170), source `release/prd-notification-parity-apfs-bottom-gap`, final head `903ced7b8`. Concurrent production notification merge PR112875 advanced the target to `28691bffd`; resolution preserves that new production behavior and45 non-layout bindings rather than restoring the old Material card. Final build,53 existing tests, lint/format hooks and native desktop/390px component smoke pass. Restored two hook-formatted inherited audit files to exact target objects without disabling hooks; temporary local formatting ignore removed. Remote final scope is exactly three CSS/template files, no README/TS/tests/config changes; Active/non-draft, successful merge preview, auto-complete off. Final screenshots uploaded and byte-verified, authentication/replay limits explicit. Earlier layout PR113101 and dev follow-up113158 are now Completed. Owned ordinary clone/browser/server/screenshots cleaned; main local working content preserved. No merge to prd, force-push, policy bypass or deployment.
## [2026-11-26] Query & Update | Correct Temporal production PR target to main

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], catalog and feedback memory. Rebuilt only the17-file monitoring feature on main e30b6da1 instead of naively retargeting a43-file prd-derived diff. Preserved main behavior and fixed an integration retry duplicate through a failing-before/passing-after regression. Build/1291 tests with7 skips, scoped lint0 errors/10 warnings and seven real loopback Temporal replay/gating cases pass. Normal-pushed2855a9b20 and opened [main PR113190](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113190); verified exact main target/head,17 runtime/test files, no docs/scripts, linked1535924, Active/non-draft, successful merge preview and auto-complete off. Abandoned wrong-target112871 after verifying the replacement. Observed Functions112870/frontend112872 Completed into prd and preserved their history. No merge/deploy/live normalization; Bug1563478 remains separate.

## [2026-11-26] Query & Update | Update Cost Estimates dialogs and notifications

Updated [[M6 Cost Estimates Requirements Review 1560863]] and the M6 catalog. Read all nine additional Figma nodes through MCP and applied eight after the operator excluded the agency dropdown. Existing M6 controls now render the document, Submit, Approve, Return, and notification designs. Final development build,91 affected tests, and native desktop/414px checks pass. Real local Submit and Return commands leave99986-014 batch2 Returned and editable;99986-015 remains Review in Progress. Evidence is `output/cost-estimates-1560863-nine-ui-proof.json`. Persistent preview is localhost4283 under `ce-preview-ui-figma-complete`. API, worker, README, and PR heads are unchanged. Changes remain local and uncommitted.


## [2026-11-26] Query & Update | Check audit timestamp commit against worker main

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and catalog after fetching worker main e8e9465e1, now containing merge PR113190. Requested commit161e91a719e7ed0caf26815d1b6388608206574c is not an ancestor; git cherry reports no whole-commit patch equivalent. The linked final-apfs-declaration-service.ts exists at that commit but not in main's tree. No source changes, cherry-pick, merge or deployment.

## [2026-11-26] Query & Update | Attribute Final APFS service and distinguish the timestamp backport

Updated [[M6 Audit Trail Creation Timestamps]], [[M6 APFS AEFS Audited Core Deletion Feasibility]] and catalog. Live1547307/1547385 titles/requirements identify Final APFS review confirmation and deletion of future agency monitoring. Git attributes the linked service to1dafd94e, absent as ancestor/patch equivalent on fetched main e8e9465e1 along with its service files. Conversely92a6c49 is an ancestor of main and Azure PR111858 is Completed with only existing disbursement/task timestamp writers. Clarified that the Final APFS worker feature has not reached main while production audit timestamps have. No code changes, cherry-pick, deployment or live/frontend/API verification.

## [2026-11-26] Query & Update | Trace worker release unit-test failures to partial feature integration

Updated [[M6 Operations and Testing]] and the M6 catalog after fetching release/dev/main and tracing local release268cbf8b rebase history. Original suite reports11 failures/1311 passes/7 skips. DEV93f6a4fc contains missing pre-closing mock and distinct-notification-ID changes;14 existing pre-closing cases pass with those fixture changes in an isolated snapshot. Its two existing Final APFS retention tests fail against release runtime, proving categorized history deletion. DEV161e91a7 additionally contains feature-specific audit timestamp hunks excluded from production92a6c49a. No original source change, cherry-pick, push, deployment or live data access.

## [2026-11-26] Query & Update | Verify scoped release integration in an isolated snapshot

The release snapshot with only the missing pre-closing fixture integration and Final APFS notification-retention hunk passes120suites/1324tests with7skips, including the two existing DEV retention cases. Audit timestamp hunks were not applied. Saved JSON evidence under `/tmp/m6-worker-release-26-nov-*proof.json`; original branch remains unmodified. Updated [[M6 Operations and Testing]] with verification boundaries.

## [2026-11-26] Query & Update | Repair and verify local worker release integration

Operator authorized fixing release/prd-26-nov-v1. Updated two feature services, two test files and README with the scoped notification/audit integration, without whole-commit cherry-picks. Eight new regression cases fail before runtime changes and pass afterward; focused24/24 and full120suites/1330tests pass with7existing skips. Build, scoped lint/format and eight compiled-service in-memory smoke scenarios pass. Two independent static reviews report no introduced notification/audit defect. No commit/push/PR/deploy/live writes; existing audit read-before-upsert concurrency limit is unchanged. Updated [[M6 Operations and Testing]] and catalog. Correction to the earlier investigation log: the isolated pre-closing suite had15existing cases, not14, as confirmed by its saved JSON.

## [2026-11-26] Query & Update | Publish README-free worker release repair on a separate branch

Removed only the authored README addition and committed exactly four service/test files as `4038b2938d047cb02e21d6eadaa7c03778a94be5`. Operator chose a new remote branch because local release was rebased and non-fast-forward. Normal push created `fix/prd-26-nov-v1-apfs-integration`; remote readback confirms the exact commit and unchanged release `8c1ec74c83b07256e8e7d7e59c47ae72046289be`. Updated [[M6 Operations and Testing]], catalog and release-integration memory. No force-push, PR, deployment or live data mutation.

## [2026-11-26] Query & Update | Open narrow release repair PR113211

Created [worker PR113211](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113211) into release/prd-26-nov-v1. Rebuilt the source from target8c1ec74c and cherry-picked only repair4038b293 as7360e6bb to exclude main monitoring changes carried by the earlier rebased branch. Release-based117suites/1268tests pass with7existing skips; build and scoped lint/format pass. Azure readback confirms exact source/target commits, exactly4service/test files, README excluded, Active/non-draft and successful merge preview. Auto-complete disabled, source retained; no merge/force-push/deploy. Updated [[M6 Operations and Testing]], catalog and release-integration memory.

## [2026-11-26] Query & Update | Correct Cost Estimates document actions and labels

Updated [[M6 Cost Estimates Requirements Review 1560863]] and the catalog with the operator's document-list requirements. Removed Edit, changed Delete to the existing direct command without confirmation, and displayed filenames while preserving destination URLs. Development build and 57 focused tests pass. Browser proof directly deleted an owned temporary document, reloaded persistence, and preserved approved history and the original version2 row. Evidence is `output/cost-estimates-1560863-document-actions-proof.json`. Local preview remains on4283; API, worker, README, and PR heads are unchanged.

## [2026-11-26] Query & Update | Compare release CSS and restore APFS scrolling

Updated [[M6 Frontend Layout Contract]], [[M6 Angular Route Layout Audit]], catalog and scroll-ownership memory. Compared release `360ec5ace` with dev `5e9f21e34`: global/shared Page/Section/Tab and APFS/AEFS leaf CSS match;17 stylesheet differences include12 dev-only files and five modified existing files. Accounting's missing sidebar flex constraint lets its body grow beyond a clipped viewport. A nine-selector-line local CSS correction bounds both workflow-sidebar host and drawer; no unrelated styles promoted. Final rebuilt-source long/short APFS/AEFS replay passes desktop/tablet/handset, native wheel/final-row reachability, fixed header/document and one main body scroll owner. Build/format pass with existing warnings. Authenticated route remains federation-login blocked; no full data-page pass claimed. Main checkout is the requested release branch with one uncommitted CSS correction, no README/TS/API changes, commit/push/PR/worktree. Owned replay artifacts and processes cleaned.

## [2026-11-26] Query & Update | Check Covenant scroll isolation and fix clipped scrollbar

Updated [[M6 Frontend Layout Contract]], [[M6 Angular Route Layout Audit]], catalog and scroll-ownership memory. Accounting's APFS selector cannot affect Covenants; the Covenant baseline independently clips its expanded scroll-container edge inside bounded ancestors even though wheel scrolling works. Moved the existing right-edge expansion to the direct tab host, preserving table widths/gutters. Constrained the mobile tab group and made its toggle buttons non-shrinking with a selector that beats emulated child CSS, preventing hidden whole-page x-scrolling and overlapping labels. Final source replay passes all three Covenant paths across desktop/tablet/handset with long/short content, native wheel/end reachability, no clipping, readable labels and fixed header/document. APFS/AEFS regression passes six viewport cases. Final build/format pass with existing warnings. Two local release parent-CSS changes remain, no README/TS/API/config changes, commit/push/PR. No signed-in business-page pass claimed; owned replay scaffolds/browser/server/screenshots cleaned.

## [2026-11-26] Query & Update | Verify live scroll edges and restore APFS History navigation

Updated [[M6 Frontend Layout Contract]], [[M6 Angular Route Layout Audit]], catalog and scroll-ownership memory after user-assisted ADB sign-in. Real MKL-query pages confirm Accounting right-edge alignment with preserved card/Setup widths, all Covenant right edges and removal of their outside bottom inset, native AEFS/FC end scrolling, and fixed header/document. APFS History's blank nav label came from a data-nav-title/title contract mismatch; shared reader now prefers navigation metadata and retains legacy titles. Red-before/green-after rendered-label regression and seven focused tests pass; final build/lint/format pass with existing warnings. History header and existing agency anchor clicks were observed, no due-date workflow actions exercised. Four local source/test files remain modified on release, no README/API/config change, commit/push/PR. User browser kept open, separate verification tab closed; real desktop evidence supersedes prior replay-only limits for covered routes.

## [2026-11-26] Query & Update | Commit verified release layout and navigation fixes

Committed the four verified frontend files directly on `release/prd-26-nov-v1` as `da0ffc6df`, `fix(layout): restore monitoring scroll and history navigation`. Updated [[M6 Frontend Layout Contract]], [[M6 Angular Route Layout Audit]] and scroll-ownership memory with commit provenance. ESLint/Prettier hooks passed. Prior signed-in UI checks, seven focused tests and production build cover these unchanged source changes. No README, unrelated files, new branch, push or PR.

## [2026-11-26] Query & Update | Explain Azure Container Apps Job runtime for M6

Extended [[M6 Container App Native Runtime and Exceptions]] and its index entry with Job definition/execution/replica concepts, shared-image HTTP versus finite entrypoints, one-command Nest application context, cleanup/exit outcomes, logging and identity boundaries. Source confirms32 CLI commands do not create32 Azure Jobs or schedule them; current deployment takes one selected Manual Job configuration with retry0 and one replica. Inspected HTTP trigger calls the domain service directly, not ARM. Cross-checked Microsoft trigger/UTC cron/retry/concurrency/start-permission documentation. Actual compiled CLI rejected unknown command and invalid input before business bootstrap; no business operation, Azure start, deployment, schedule activation or source change.

## [2026-11-26] Query & Update | Clarify Azure Job schedule configuration

Updated [[M6 Container App Native Runtime and Exceptions]] and its catalog entry with Schedule trigger configuration, five-field UTC cron and the20:00 Vietnam to13:00 UTC example. Confirmed the repository still hardcodes Manual with no cron parameter. Checked official CLI documentation: updating an existing Schedule cron is supported, but update does not expose trigger-type. No application/IaC changes, Azure write or schedule activation. Legacy-writer cutover, overlap and container-start latency remain explicit constraints.

## [2026-11-26] Query & Update | Distinguish many Job resources from repeated manual provisioning

Clarified [[M6 Container App Native Runtime and Exceptions]] and its index entry. Independently scheduled operations have separate Job configurations, but a Bicep collection deploys them without manually issuing create commands or rebuilding images per operation. Names must be unique; the Microsoft quickstart image does not contain M6 commands. Current repo still deploys one jobSettings object and has no bulk loop. Grouping operations under one dispatcher changes failure/retry/timeout ownership and is not an automatic scheduler feature. Explanation only, no source/IaC/cloud changes.

## [2026-11-26] Query & Update | Explain Bicep infrastructure-as-code ownership

Added Bicep's role to [[M6 Container App Native Runtime and Exceptions]] and its index entry. Distinguished desired Azure resource configuration, ARM deployment and actual scheduled business execution. Existing job.bicep is an infrastructure template, not Node code or a scheduler; editing/committing it alone does not change Azure. Cross-checked Microsoft's overview. No application changes, template changes or deployment.

## [2026-11-26] Query & Update | Check out Cost Estimates branches on the host

Updated [[M6 Cost Estimates Requirements Review 1560863]] and the catalog. Switched the four host repos to their Cost Estimates branches without losing unrelated API untracked files. The old worktree directory was already deleted; recovered20 latest UI paths from retained source maps and exact historical CSS/test snapshots. UI changes remain uncommitted. Recovered the existing local preview and fixture receiver under output against host source, without recreating worktrees or reseeding data. Build,100 combined frontend tests, two fixture self-checks, and browser checks pass. Evidence is `output/cost-estimates-1560863-host-checkout-proof.json`. No commit, push, backend-suite rerun, live-provider check, or deployment.

## [2026-11-26] Query & Update | Verify Cost Estimates trigger for Administration Active

Added [[M6 Cost Estimates Administration Active Trigger]]. Source review confirms `administration-active` is an allowed Cost Estimates initialization pair in frontend and backend; documented the additional eligibility and deduplication conditions and the Temporal start path.

## [2026-11-26] Query & Update | List Cost Estimates supported project states

Extended [[M6 Cost Estimates Administration Active Trigger]] with the five accepted stage/status pairs: Processing/Processing, Processing/Submitted for Approval, Processing/Approved, Administration/Signed and Administration/Active. Clarified that these pairs satisfy eligibility but do not alone imply an immediate event-driven start.


## [2026-11-27] Query & Update | Verify real Cost Estimates auto-trigger on localhost4200

Updated [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Cost Estimates Administration Active Trigger]] and the catalog. Reproduced the real E-043197-013 `ln` rejection and corrected the existing financing eligibility lists in Angular, Functions and worker to accept ln/grnt. Failing-before regressions now pass6 frontend,55 Functions and75 worker tests. Restarted the stale4200 dev server and restored its existing commented M3 web-app URL. Authenticated navigation automatically created Not Started batch1; persisted reload retained one instance and the same Temporal run without another ensure request. Verified UBK can add a document and ANB cannot edit this Not Started batch. No assignment, README, PR or document command changed. SignalR and full business acceptance remain unverified.


## [2026-11-27] Query & Update | Correct Cost Estimates upload alignment and task label

Updated [[M6 Cost Estimates Requirements Review 1560863]] and the catalog. Requirements1561236,1561294 and1561295 specify Task Flow as Cost Estimates, not Cost Estimates with a Batch1 suffix. Removed the suffix from the existing template without changing cycle or version data. Figma and native browser inspection traced misalignment to redundant offsets on the relatively positioned Material radio indicator. Removed those two scoped CSS declarations. Development build and real4200 checks pass for both source selections, cancellation and opening the unchanged workflow details. Existing business data was preserved; no Save or workflow command was sent.

## [2026-11-27] Query & Update | Diagnose REG 1005785-000 UCSR edit lock

Added [[M6 REG 1005785-000 UCSR Missing Setup Workflow]] and the catalog entry. Authenticated REG inspection confirms disabled Setup controls for DCP despite active primary FM membership. UCSR Setup and Monitoring GETs return 200 with empty arrays; broader project query finds FMA and FM Readiness only. Release frontend da0ffc6df requires an assigned current Setup task for this non-migrated project. Actual-source in-memory checks prove missing workflow blocks edits even with Update permission, while assigned and other-assignee task cases differ correctly. Worker release4038b29 documents the nomination child-start path. No live writes, resets, code edits, or deployment occurred; historical creation/deletion cause remains unverified.


## [2026-11-27] Query & Update | Fix Cost Estimates sidebar entry and Return overlay

Updated [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Cost Estimates Administration Active Trigger]] and the catalog. Removed instance-query-driven sidebar opening and reset drawer state on project page activation. Reproduced Quick Navigation's nonreactive cached open state, then migrated shared ContentBody state to a signal and made disabled visibility explicit without changing z-index. A failing-before transition regression now passes with12 combined tests and the development build. Actual local resubmission, review entry and Return completed without navigation overlap. E-043197-013 ends Returned with both documents and versions unchanged and an explicit Local UI verification comment. No authorization, assignment, backend, worker, README or PR change was made. Broader shared-layout visual checks and Approve remain unverified.


## [2026-11-27] Query & Update | Explain local Cost Estimates version testing

Extended [[M6 Cost Estimates Requirements Review 1560863]] and its catalog entry with the manual UBK submit, ANB approve and next-document upload procedure. Read-only browser inspection confirms Returned with two version1 documents. Source confirms versioning per document type from approved history, unchanged candidate versions during Return, unversioned Others, and automatic next-cycle creation on Save after Completed. Documented reloads without SignalR and real SharePoint effects of local file uploads. No approval, version2 creation, business mutation or test run was performed for this explanation.


## [2026-11-27] Query & Update | Remove unrequested approved-batch helper text

Updated [[M6 Cost Estimates Requirements Review 1560863]] and the catalog. Deleted only the explanatory approved-batch paragraph and its template condition. Development build passes; the authenticated local Completed/current-instance view confirms the text is absent. Workflow/version behavior is unchanged, and no business command was sent.


## [2026-11-27] Query & Update | Confirm the missing-due-date warning is required

Re-read all seven story1560863 comments and updated [[M6 Cost Estimates Requirements Review 1560863]] and the catalog. Gladys's comment20356007 explicitly requires keeping the task without a due date and showing a warning when the milestone date is absent. Distinguished this requirement from the removed optional approved-batch helper paragraph. Exact warning copy/layout is not prescribed. No source change, warning removal, runtime mutation or test run was performed.

## [2026-11-27] Query & Update | Diagnose REG FMAP frequency and date autosave

Added [[M6 REG 1005995-000 FMAP Autosave Required Risk Rating]] and its catalog entry. DCP can select One-time and30-Nov-2026 locally, but both handlers log required fm-setup:risk-rating and issue no PATCH. Live rules require the missing rating for this active FMA-created item; release da0ffc6df validates the whole record before saving. Risk Rating is display-only. Reload confirms the same ETag/timestamp and absent frequency/date/rating. A browser-only rule counterfactual timed out and provides no positive result. No source edit, business write, reset, or deployment occurred.


## [2026-11-27] Query & Update | Distinguish document visibility from review membership

Updated [[M6 Cost Estimates Requirements Review 1560863]] and the catalog. Fresh local API read confirms E-043197-013 retains Expenditure Category v1, Financier v1 and new Expenditure Category v2 across Completed and In Progress instances. The current table filters by selected workflow, so old Financier is hidden rather than deleted. BA Option A explicitly concerned review membership, not page visibility. Recorded the proposed separation between latest-per-type project references and new-draft-only review membership. No implementation or data mutation occurred during this check.


## [2026-11-27] Query & Update | Ask BA to confirm version visibility before UI changes

Posted comment20367837 on story1560863 mentioning Gladys Bautista. Asked what Reference Documents and Links displays after saving v2, during In Progress/Returned and after Completed; whether v2 replaces v1 at Save or approval; and how older versions and workflow snapshots are accessed. Kept the confirmed new-drafts-only review membership and approved-document read-only rules separate from visibility. Updated [[M6 Cost Estimates Requirements Review 1560863]] and the catalog. The latest local read confirms both workflows are Completed and all three document records remain stored. At the user's direction, paused the display change before any source edit; no write-path test or business mutation was performed.

## [2026-11-27] Query & Update | Verify dev supports deleted APFS monitoring audits

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and the catalog after fetching all three dev references. Confirmed core DELETE routing, durable snapshots/actor, completed DELETE rendering and project-scoped discovery after source removal. Actual-source in-memory APFS/AEFS smoke preserves prior history/snapshot and emits one visible row after retry, with pending rows hidden. No REG deletion, application edit, deployment or historical backfill; the reported1005709-000 incident remains an environment/data diagnosis beyond this dev-source support check.

## [2026-11-27] Query & Update | Diagnose REG APFS hidden DELETEs and agency UUIDs

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and the catalog with authenticated REG1005709-000 evidence. Backend retains completed MKL DELETE snapshots for FY2030/2031. Deployed APFS-only audit config filters by surviving IDs and omits lookup context, hiding deleted rows and showing CREATE agency UUIDs despite available M3 names. Browser-local project-filter override renders both DELETE rows; no live writes. Runtime source still has the branch removed by dev45ee8b5a8. A separate shared-route prototype timed out, was explicitly removed, and supplies no positive result. Original page restored. Legacy Update audits lack projectNumber and need compatibility consideration in any fix. No deployment, backfill, code edit or deletion.

## [2026-11-27] Query & Update | Implement APFS audit environment alignment

Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]] and memory with the isolated four-file release fix and matching dev compatibility delta. Shared Accounting context resolves agency names; project scope retains DELETEs and bounded current IDs retain legacy Updates. Failing-before query regression is green; release2393/dev3092 full tests and both production builds pass. Independent query/context reviews pass. Actual REG GET returns all9 expected rows; native compiled APFS/AEFS dialog replay displays names and complete history with a clean final console. No live business writes or deployment. User requested a PR targeting release/prd-26-nov-v1.

## [2026-11-27] Query & Update | Publish APFS audit release alignment PR113318

Created [PR113318](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113318) into the requested release/prd-26-nov-v1 from cb063a61, linked1535924. Azure readback confirms exactly4 frontend files, Active/non-draft state and a successful merge preview. Review threads, PR build queue and policy evaluations return empty; no CI-success, merge or deployment claim. Preserved the matching tested dev compatibility delta locally as d6c492e without publishing a second PR. Updated [[M6 APFS AEFS Audited Core Deletion Feasibility]], index and memory.


## [2026-11-27] Query & Update | Implement BA-confirmed Cost Estimates Display 2

Read Gladys's comment20368726 version2 on story1560863. Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and durable memory. Removed workflow scoping from the project reference table, migrated all callers and added row-ownership guards so older approved versions remain read-only beside new drafts. Regression failed before the fix; all25 Cost Estimates logic tests and the development build pass after. Actual reviewer, preparer and historical-route views show Category v1, Financier v1 and Category v2 with unchanged separate review memberships. Isolated compiled-method permission checks and two independent static reviews pass. No backend/worker/README changes, business writes, uploads, workflow commands, commits or pushes.


## [2026-11-27] Query & Update | Diagnose PRD notification-category-backfill 400

Updated [[M6 Notification Tabs and Read State Ticket 1558449]] and catalog. Fresh PRD bf37e5f0 retains the migration helper but loses its router import/dispatch through release PR113213 after notification PR112876 merged. Backend457329 pins the same commit; successful PRD deployment task identifies the reported function app. Actual isolated production handler returns the exact400/Bad request for a valid dry-run body, without external requests or writes. Repair direction is a focused guarded dispatch restoration, not payload changes or whole-file rollback. No code fix, PR, deployment or live backfill.

## [2026-11-27] Query & Update | Push Cost Estimates UI to existing PR113063

Published d2dddaf74c12f02146bde0b5b40a5b909393ab95 to the existing frontend PR113063 into dev; no new PR. Exact clean-commit verification passed25 focused tests (24 Cost Estimates plus1 Quick Navigation) and development build. Preserved localhost config, .audit and local financing-code patches outside the25-file UI commit. Updated PR Markdown and current real-project screenshot, [[M6 Cost Estimates Requirements Review 1560863]], catalog and publication memory. Azure confirms the source SHA, Active/non-draft state and mergeStatus2 conflicts against dev5e9f21e3. Active threads and both PR/source Pipeline queries are empty; no CI-green claim. Stopped at the conflict without rebase, force-push, merge or deployment; next work needs dev synchronization and shared-caller drift review.


## [2026-11-27] Query & Update | Publish PRD notification backfill hotfix PR113377

Created [PR113377](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113377) into prd from bb7d8ce2, linked1558449. Restored the exact DEV dispatch without whole-branch promotion; migration helper and production authorization/APFS routes remain unchanged. Re-enabled nine existing endpoint regressions: four fail before repair, all pass after. All utility/helper suites pass271 tests; nine actual-source local HTTP scenarios pass without cloud access. Full suite has3493 passes/21 skips/one existing UCSR category assertion failure, reproduced on untouched PRD with production reference fixtures. Azure confirms Active/non-draft, exactly three files and successful merge preview; policy/build queries empty. Updated [[M6 Notification Tabs and Read State Ticket 1558449]] and catalog. No merge, deployment or live backfill.

## [2026-11-27] Query & Update | Resolve Cost Estimates PR113063 dev conflicts

Published normal merge d9574a50b03b1cf74cc07ee7ab36adf1e87bd186, combining d2dddaf with dev5e9f21e3. Resolved the notification CSS conflict by retaining upstream header unread-dot/shared action layout and Cost Estimates typography, without the duplicate legacy override or obsolete offsets. Full clean suite3136 passed/17 skipped, production build and scoped ESLint pass. Actual host UI retains versions1/1/2 and correct notification header dots; no business mutations. Azure confirms matching source, Active/non-draft state and mergeStatus3 successful preview. PR Pipeline list empty; build warnings remain. Preserved local environment/eligibility edits; no rebase, force-push, PR merge or deploy. Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and publication memory.


## [2026-11-27] Query & Update | Diagnose repeated PRD HTTP outages and Redis exception

Created [[M6 PRD HTTP Function Outage 2026-11-27]], linked the catalog and saved durable Redis-event guidance. Read-only App Insights/platform diagnostics confirm HTTP completion gaps07:03–07:36,07:44–08:07 and08:24–08:55UTC, graceful HTTP-host draining, platform5xx and continuing timers. Redeploying the same commits temporarily restores serving. Redis uncaught worker exits stop02:08UTC and do not coincide with the afternoon incidents; actual deployed-source/real-SDK isolated replay proves zero error listeners permit a fatal exit1. Temporal binary/encrypted result warning is caught and falls back to Cosmos. No Azure-internal drain/reactivation root cause established. Current unauthenticated GET returns401 and recent invocation telemetry shows resumed serving, not certified authenticated recovery. No source fix, tests, PR, production restart/configuration change/deployment or business writes.

## [2026-11-27] Query & Update | Recheck active PRD HTTP outage at12:47UTC

Updated [[M6 PRD HTTP Function Outage 2026-11-27]] and catalog with a new live incident. Last completed HTTP is11:12:45UTC; three serving instances gracefully drain/stop11:14–11:15. Platform5xx continue through returned12:05bucket; timers succeed12:45. Same-source redeploy457576 finishes12:20with successful PRD deployment, but no completed HTTP invocation recovery is established. No matching Redis uncaught/Node exit/Temporal warning; later gRPC stream error follows redeployment. ARM remains Running with no HTTP Always Ready instances. Generic platform detector lacks Flex support and supplies no root cause. No production mutation or business request; escalate Azure with exact UTC/instance evidence and treat Always Ready only as an approved containment experiment.

## [2026-11-27] Query & Update | Reproduce signed pre-handler HTTP activation failure

Deepened [[M6 PRD HTTP Function Outage 2026-11-27]] with exact deployedcf00source, two independent read-only startup/preload audits, per-instance lifecycle and a signed dependency-free production GET. Operator redeploy457598 restores HTTP13:02; serving instances drain13:08; valid bearer/scoped-key probe stalls beyond60seconds despite completed TLS, and parallel authenticated ARM runtime status returns408. No business dependency can explain this probe; no completed HTTP or replacement HTTP-start trace appears afterward while timers continue. Corrected NoScriptHost warning attribution to timer startup, not HTTP. Current Redis listener survives isolated error replay. Preserved sanitized request IDs and explicit remaining Azure/VNet/APIM access limits; no credential values persisted. No production mutation or source change.

## [2026-11-27] Query & Update | Trace Terraform ownership and private deployment storage

Updated [[M6 PRD HTTP Function Outage 2026-11-27]] and catalog after examining tse-references/sovops main9db4846d and m6 branch16e40858. The repo exports worker/network reference data and reads workspace sovops-m6-prd; it does not declare the Functions HTTP host or Always Ready. Fresh ARM confirms empty Always Ready and VNet route-all. Deployment storage sam6fnprdsea disables public access and has two approved private endpoints, making the actual Flex subnet's package-storage DNS/Blob routing a relevant unproven activation hypothesis. Bounded storage/DNS telemetry query yields no matches; workstation DNS cannot certify VNet resolution. No Terraform execution, deployment, restart or production write; distinguish authorized Always Ready containment from a proven fix.

## [2026-11-27] Query & Update | Clarify Cosmos configuration versus provisioning

Updated [[M6 PRD HTTP Function Outage 2026-11-27]] with exact M6 Cosmos endpoint and PRD TCP443 network-output locations in tse-references/sovops. Focused source search confirms these are consumer/reference settings, not Cosmos account/database/container or RU/replication/backup configuration. Existing incident catalog link retained. No Terraform or Azure writes.


## [2026-11-30] Ingest & Create | AI Engineer Bootcamp study notes

Created [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] and 12 English topic/comparison/practice notes covering supervised, unsupervised, semi-supervised, self-supervised, reinforcement and deep learning, plus N-grams, RNNs, LSTMs and Transformers. Added hypothetical worked calculations, trade-offs, NLP evolution, cross-links, nested tags and recall answers. Registered the public course outline and primary learning references in [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope]]. Clarified that paid lecture material was not accessed and preserved earlier course notes. Updated personal/global/source indexes; checked note structure, internal links and worked arithmetic.


## [2026-11-30] Extend | CNN and LLM development lifecycle

Added [[Knowledge Base/02 Wiki/Personal/AI Engineering/Neural Network Architectures/Convolutional Neural Networks|Convolutional Neural Networks]] and [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Phases of Building an LLM]] with seven linked stage notes: Dataset Engineering, Model Design, Pretraining, Preliminary Evaluation, Post-Training, Fine-Tuning, and Final Testing and Evaluation. Included a worked CNN filter/shape/parameter example and a hypothetical ParcelPal assistant across the lifecycle; clarified that fine-tuning overlaps post-training and that evaluation is continuous. Added three recall exercises, extended source metadata and personal/global/source indexes, and linked from existing deep-learning, self-supervised-learning and Transformer notes. Checked wikilinks, note structure, index reachability and numerical examples. No paid lecture content was accessed.

## [2026-12-01] Query & Update | Investigate Ruth production notification visibility

Created [[M6 Ruth Production Notification Visibility 2026-12-01]], linked the catalog and updated notification memory. Read current prd source and deployment stages, compared relevant dev notification code, and used the already signed-in Chrome for Testing. A recipient-filtered production read returns 11 nondeleted FYA records for Ruth across 7 projects. Actual deployed UI response replay renders All11/FYA11/FYI0 and Unread11 with a visible drawer and no page error or business write. Historical Ruth-specific GETs return200 with no correlated exception. Available SSO belongs to the operator, not Ruth, so her actual empty-session cause is not certified. No code, PR, deployment, backfill or read-state changes.

## [2026-12-01] Query & Update | Replace proposed monitoring Utils UI with a manual script

Updated [[M6 APFS AEFS Workflow Start Utility]] and its M6 catalog entry. The user requested a standalone script instead of a new Utils endpoint and e2e-app screen. Added the non-migrated record scan contract, default dry-run, existing starter reuse, environment keys, CLI commands, failure behavior and concurrency limits. Twelve focused tests and actual CLI subprocess smoke against a local fixture API passed. No live scan, workflow start, commit, PR or deployment.

## [2026-12-01] Query & Update | Restrict monitoring workflow script to FY2025 and FY2026

Updated [[M6 APFS AEFS Workflow Start Utility]] and its catalog entry for the user's year restriction. Candidate selection and execute rereads now accept only monitoring fiscalYearEnded 2025 or 2026, as strings or numbers. The year-boundary regression failed before and passed after; 13 focused tests passed. Actual CLI dry-run/execute smoke against a fixture API excluded FY2024/FY2027 for both types. No live environment scan or workflow start.

## [2026-12-01] Query & Update | Continue monitoring starts after individual record errors

Updated [[M6 APFS AEFS Workflow Start Utility]] and its catalog entry. Execute now collects per-record reread, HTTP, service and unconfirmed-start errors, continues through all candidates, and prints counts plus a sanitized error table keyed by type/project/monitoring ID. CLI exit code 1 is deferred until the batch completes; configuration and initial scan errors still stop. Sixteen focused tests passed after four failing-before regressions. Actual fixture-API CLI smoke produced four failures, one start and one skip, verified all errors in the summary and secret redaction, then exited 1. Dry-run exited 0 without additional writes. No live workflow starts or automatic retries.

## [2026-12-01] Query & Update | Clarify normal monitoring starter migration scope

Updated [[M6 APFS AEFS Workflow Start Utility]] and catalog. Current local handler/service code does not restrict the normal monitoring-ID starter to migrated records or a fiscal year. Actual-service in-memory smoke accepted both migration flags for APFS and AEFS. The standalone script adds its own non-migrated FY2025/FY2026 selection. Existing project, actor, AEFS-required and duplicate guards remain. No production behavior or real workflow start was asserted.

## [2026-12-01] Query & Update | Plan historical notification read restoration and retention

Created [[M6 Historical Notification Read State and Retention Ticket 1565502]], linked the M6 catalog, and saved workspace tasks/1565502/plan.md and todo.md. Read ticket revision1, current remote production GET/client source, historical frontend read paths and shared timestamp/migration helpers. Actual local GET fixture smoke returns old read/unread/missing-seen rows and preserves stored state, with zero writes. Historical task-open and local-only failure behavior mean exact recovery depends on durable evidence; no deployment-reset cause is asserted. Proposed evidence-backed one-time restoration plus non-destructive age filtering, with BA gates for recipient scope and age semantics. No application code, production data, ticket, PR or deployment changes.

## [2026-12-01] Query & Update | Review four FM Reassessment requirement tickets

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and its catalog entry after reading live tickets1535931/1563212/1563397/1563424, ten comments, recent revisions and three screenshots. Recorded pending decisions on older overdue versus latest-past monitoring selection, absent selected-year PAPs, draft validation, cross-year rescheduling, shared-form scope, empty Accept and Document action edit targets and date boundaries. Static source confirms separate PAP remarks versus setup status/date/link projection and Not Yet Due-only active filtering. SharePoint mockup video requires SSO; standalone selector import failed on Angular alias resolution, so no runtime or deployed behavior is claimed. No application, reference, ticket, PR or production data changes.

## [2026-12-01] Query & Update | Clarify system-wide legacy notification reset proposal

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and workspace plan/checklist. User defines all-system notification scope and proposes marking legacy rows lacking createdDate read. Recorded the distinction between a legacy reset and accurate read-history restoration, unread-badge risk, unverified post-27-Nov createdDate coverage, and older timestamp-enriched rows. Deferred one-year semantics and Archive meaning for later BA questions; no BA contact, source change or production operation.

## [2026-12-01] Query & Update | Clarify notification ticket date wording

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and workspace plan after fresh live revision1 read. User excludes read interactions never persisted successfully. Ticket says "as of November 27", not December27, and defines an observation date rather than notification creation cutoff. No BA contact, source change or data write.

## [2026-12-01] Query & Update | Post notification clarifications to Maria Eden

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and workspace plan with authorized ticket comment20386874. Posted all remaining requirement questions and verified the actual Maria Eden Person mention through independent comment readback. Awaiting BA response; no code, deployment or production notification data changes.

## [2026-12-01] Query & Update | Confirm notification deployment date and revise BA comment

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and workspace plan. User confirms production deployment on27-Nov-2026. Edited existing comment20386874 to version2 with confirmed date context, removed the date clarification question, and preserved Maria Eden mention plus remaining migration/retention questions. API update confirms the saved text. No code or production notification data changes.

## [2026-12-01] Query & Update | Prefer ad hoc notification data repair

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and workspace plan for user's data-patch-first direction. Removed API/client retention from default scope; retained BA distinction between one-time archive cleanup and ongoing retention, plus existing read-contract compatibility. No feature code, new ticket comment, script or production write.

## [2026-12-01] Query & Update | Cross-check FM Reassessment requirements against authenticated Figma

Updated [[M6 FM Reassessment Revamp Ticket 1535931]] and its catalog after Chrome DevTools MCP inspection of actual design/prototype frames. Confirmed separate older/newer Reassessment pages, updated reordered form34380-578595, all seven CRA columns across both agencies, duplicate Financial Reporting labels over External Audit content, and separate Save/Complete Setup screens. Business selection/validation/date concerns remain pending. Direct Figma MCP remains unmounted and the Desktop endpoint refuses connections; browser inspection is not reported as Figma API extraction. Temporary screen-reader adaptation restored. No application, Figma design-content, ticket, PR or project data changes.

## [2026-12-01] Query & Update | Publish coordinated Cost Estimates production PRs

Updated [[M6 Cost Estimates Requirements Review 1560863]], M6 index and Cost/ADO-association memories. Created reference113622, API113623 and frontend113624 into prd, plus fresh-main worker113629. All Active/non-draft, cross-linked, exact heads/targets/scopes and conflict-free previews verified; story/correction associations repaired where absent and read back. Frontend2430/reference8194/main-worker1451 tests and builds pass; committed API retains one reproduced baseline Redis timeout. Actual final worker lifecycle/recovery/version/RF/cancellation and three SDK replays pass with explicit external fixtures; public handler loopback HTTP denies unauthenticated/spoofed requests. Story comment20387343 and attached snapshot record proof. Activation1565623 and inherited audit gap1565624 remain explicit. No merge, deploy, production data write or backfill; no README changes or worker-to-Functions calls.

## [2026-12-01] Query & Update | Read Eden notification clarification and screenshot

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog and workspace plan/checklist after reading both comments, ticket revision4 and attachment205d8f66-efa9-4546-ad9d-ce6ed7bc249f. Eden20387603 defines completed/approved review FYA as Read and approves creation-date/calendar-year/strict cutoff UI hiding, no permanent backend deletion, age-independent unread visibility and unchanged My Tasks. Missing-createdDate blanket reset is not approved; missing-date archive handling and ongoing versus one-time cleanup remain unanswered. Ruth screenshot shows already-approved APFS deferment FYA examples. No ticket reply, feature code, script or production write.

## [2026-12-01] Query & Update | Close missing notification creation-date concern

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and workspace plan/checklist. User confirms all current records have createdDate > 0; accepted without rerunning a confirmation query. Closed missing-date handling, removed _ts fallback and missing-field reset from the direction. BA review-status read repair and creation-date calendar-year UI-hide rules remain. No code, ticket comment or production mutation.

## [2026-12-01] Query & Update | Ask BA whether notification retention is ongoing

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] with authorized comment20388556 asking one-time cleanup versus ongoing automatic retention. Independent readback confirms saved question and Maria Eden Person mention. Current proposal remains ad hoc; no code, job or production patch.

## [2026-12-02] Query & Update | Confirm ongoing automatic notification retention

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog and workspace plan/checklist after reading all4 comments. Eden20388592v2 explicitly confirms Scenario2 is an ongoing automatic retention rule. One-time archive patch is insufficient; evaluate minimal feed/UI filtering before adding a job or persistence flag. Historical FYA read repair stays separate, records retained and unread/My Tasks unchanged. No feature implementation, ticket reply, job or production patch.

## [2026-12-02] Query & Update | Design ongoing notification visibility and historical read repair

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog and workspace tasks1565502 with low-level-design.md. Two read-only slices and parent source inspection support frontend-only computed retention without backend job/schema/API change, plus an independent conditional manifest-based script. Tracked DI-01 distinguishes emitting Completed task from next requested obligation; DI-02 records cross-container race limits. Actual installed-library date/projection probe passes strict cutoff, leap-day, read-now/stale-merge/day-transition assertions. No application code, build/full-suite, ticket reply, production query/write or PR; implementation checks remain planned.

## [2026-12-02] Query & Update | Confirm UTC for FM Reassessment date rules

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], its catalog entry and [[m6-reassessment-utc]] after the user chose UTC. Latest-past/overdue date comparisons must not depend on browser timezone. Due-today inclusion and the precise overdue boundary remain separate pending decisions. No application code, global timezone setting, ticket or project data changes.

## [2026-12-02] Query & Update | Reconcile eleven Reassessment concerns and ask Maria Eden

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and [[m6-reassessment-clarifications]]. Refreshed all four tickets/comments, resolved Maria Eden Divinaflor's exact identity, posted authorized English clarification20392636v1 on1535931, and independently verified questions1/2/3/4/6/7 plus the actual Person mention and UTC/plain-text context. Source confirms no direct FMAP creation route or list button; new actions originate in Reassessment. User's item8 clarification withdraws the conflicting-Figma-versions concern. Recorded approvals9/10/11 without an implementation claim. Local FMAP browser attempt is SSO-blocked and left for the user. No application code, reference configuration, PR or project data changes.

## [2026-12-02] Query & Update | Diagnose disabled Cost Estimates upload on REG

Updated [[M6 Cost Estimates Requirements Review 1560863]] and its catalog entry. Inspected the authenticated REG1005658-000/MKL page, captured API responses and actual deployed bootstrap/upload predicates. M3 and reference/project use grnt, while the deployed frontend excludes raw finance codes and the API rejects the Grant project. Published primary FMS, Administration/Active and no actual closure rule out the suspected assignment/stage blockers. Story1560863 comment20392704 records evidence and existing alias-fix PRs without claiming deployment. No application code, workflow trigger, upload or project-data changes.

## [2026-12-02] Query & Update | Correct FMAP creation-source scope with APFS and AEFS Review

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and [[m6-reassessment-clarifications]]. User correctly identifies additional creation sources. Traced both + New Risk Item entrypoints, separate dialogs and field namespaces, E.5 actionPlans draft persistence, and complete-review Temporal promotion into core:fm-setup with Accept and Document exclusion. Reopened item5 as cross-entrypoint scope; absence of an FMAP-list creation route is not evidence of a Reassessment-only writer. Proposed default preserves APFS/AEFS Review behavior unless BA expands scope. Existing six-question comment20392636 unchanged. No application code, new ADO comment, live risk creation or review completion.

## [2026-12-02] Query & Update | Add APFS and AEFS creation-scope question to existing BA comment

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and [[m6-reassessment-clarifications]]. At the user's request, edited comment20392636 to version2 instead of adding another comment. Inserted question5 on whether the new form order, mandatory rules and mitigation-type behavior also apply to APFS/AEFS Review dialogs. Independent API readback verifies questions1 through7, exact preservation of the original six questions and the actual Maria Eden Person mention. Reassessment-only scope remains a proposal pending BA. No application code or project-data changes.

## [2026-12-02] Query & Update | Implement and publish notification retention frontend

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog and workspace design after authorized separate-dev-worktree implementation. Frontend commit4841433 is ready PR113759 targeting dev, linked1565502. Focused56/full3153 tests, production build, lint/format and actual component/service fixture browser proof pass;17existing skips and build warnings recorded. Two independent Functions repair review findings require actual specialized metadata support and exact-linked same-second submit handling before companion PR. Existing CLI boundary proof passes dry-run, conditional/idempotent/partial/retry/conflict and ten-worker bounds. Original checkouts preserved; no production access, data patch, merge or deployment.

## [2026-12-02] Query & Update | Publish canonical M3 Cost financing fix to DEV

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and [[m6-cost-estimates-dev-prs]]. Three one-line predicate fixes recognize ln/grnt; test-first regressions fail before and pass with frontend25/API68/worker75 plus frontend/worker builds. Independent correctness/comment reviews pass. Native Chromium opens the real upload dialog while exclusions remain disabled; actual API handler/service and built worker initialize through loopback with external-I/O fixtures, reject unauthorized commands and preserve idempotency. Published ready DEV PRs113763 frontend,113762 API and113761 worker, independently verified exact heads,2/3/2-file scope, successful merge previews and no auto-complete. Removed temporary worktree drivers and closed preview resources. Recorded the earlier unauthorized comment and explicit ticket-write permission boundary. This fix made no ticket writes, associations, project mutations, merge or deployment and makes no CI-green/REG-fix claim.

## [2026-12-02] Query & Update | Complete notification retention and repair dev PR delivery

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog and workspace design/plan/checklist with ready dev PRs113759/113760, exact commits and cross-links. Required actual-producer-schema and exact-linked same-second corrections are implemented, tested and approved by a fresh independent security reviewer. Final90focused/4042full Functions tests pass; frontend56focused/3153full plus build/browser proof pass, existing skips/warnings recorded. Final real Node CLI fixture proves four specialized families, generic same-second, intentional unresolved truthful exits, only five justified conditional patches, unchanged task/other fields and zero repeat writes. PR readback verifies non-draft/dev/exact5+2files/workitem; single check finds no threads or CI runs, not CI-green certification. Original source checkouts preserved, owned proof resources/scaffold cleaned and evidence retained. No merge/deploy/live data access or patch.

## [2026-12-02] Query & Update | Trigger merged Cost financing fixes to DEV and REG

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and [[m6-cost-estimates-dev-prs]]. After explicit user deployment approval, verified completed PRs and pinned current dev merge revisions. Queued frontend459103/API459102/worker459104 with DEV and REG selected and all other environments false. Independent pipeline-run readback verifies exact branch, commit and persisted switches; all in progress with no result yet. Preview template READ denial on frontend/worker did not block normal queues; no auth/ACL/template changes were needed. No ticket writes, PRD target, application/workflow command or post-deploy success claim.

## [2026-12-02] Query & Update | Explain Cost ensure pending identity and readiness

Updated [[M6 Cost Estimates Requirements Review 1560863]] and catalog. Ran the actual cycleIdentity helper, which produces the user's1005658-000:cost-estimates:initial ID. Traced API-created HTTP202 pending through existing incomplete projection, Temporal deadline/30-second wait, final projection check and non-running duplicate branches. Traced worker initialization and persisted readiness marker without inferring worker outage or successful creation from the payload. Read-only pipeline follow-up confirms all three deployment runs completed Succeeded; that does not prove project workflow readiness. No ensure retry, code change, work-item or live project mutation.

## [2026-12-02] Query & Update | Reconsider backend ownership of notification age filtering

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and catalog after the user questions UI ownership. Re-read existing GET, frontend projection, read acknowledgements and SignalR merge. UI-only was a contract-minimizing choice, not a BA or technical mandate; backend GET filtering can centralize server-clock policy without a job/archive write. Recommend backend ownership of the shared feed while explicitly preserving client reconciliation for immediate post-read/open-tab age transitions. GET-only does not update already-loaded memory. No code/PR mutation, query execution, new runtime claim or production change.

## [2026-12-02] Query & Update | Clarify Cost recovery after delayed worker deployment

Updated [[M6 Cost Estimates Requirements Review 1560863]] and catalog. Delayed worker availability alone does not prove failed execution. Traced ensure's duplicate rejection, non-running pending and partial-Cosmos short circuit, and confirmed page Refresh performs only a GET. Documented state-dependent ensure versus controlled Temporal Reset without deleting history or bypassing identity/readiness. Checked installed CLI reset help, not a live reset. No application code, ticket, Temporal execution or project-data mutation.

## [2026-12-02] Query & Update | Record failed Cost execution and explain Reset

Updated [[M6 Cost Estimates Requirements Review 1560863]] and catalog after the user confirms Temporal FAILED. Accepted the observation without reconfirmation. Explained Temporal Reset for an initial initialization failure with the same Workflow ID/new run, not repeated ensure, a fabricated ID or deleted Cosmos history. The recovery point must precede failed initialization; later business actions require history review. No live recovery, API retry, ticket or project-data mutation.

## [2026-12-02] Query & Update | Investigate production Keep monitoring item recurrence

Updated [[M6 Monitoring Cleanup Preserve Item Option]] and its catalog entry. Confirmed completed PRD preservation/reset PRs and build458002 deployment evidence. Executed the actual packaged handler/helpers in8 isolated APFS/AEFS scenarios; keep=true retains the item, while false/omitted deletes it. Found the11:42Vietnam AEFS cleanup trace but no body/result. Cosmos and deployment-storage network restrictions plus unavailable existing browser session prevent incident-specific verification. Requested project/item and saved payload/result rather than rerunning destructive cleanup or changing unproven code. No production mutation or application source change.

## [2026-12-02] Query & Update | Publish backend-owned notification retention cutover

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, memory and workspace design/plan/checklist after explicit user request. Backend GET alone filters old Read using shared UTC helpers; UI deletes its age policy and only refetches authoritative feed. Same ready dev PRs113759/113760 now heads5bb17e2/c491a84, exact5/4files and ticket1565502 verified; merge computations succeed, auto-complete off. Final54focused/full3151 Angular and99focused/full4045 Functions tests pass with17/18existing skips, build/lint/format and actual final Angular/Node handler browser proof pass. Client2060 cannot override server cutoff; midnight triggers one GET/zero writes; stored fields/tasks preserved. Independent review approves; one obsolete comment plus dead preservation sets/loop removed and reverified. Historical script/test byte-identical and manual one logical batch, not scheduled. No review findings or CI runs in single status check, only system ref-update threads; no CI-green claim. Owned runtime/scaffold cleanup complete; no merge/deploy/cloud data access/patch.

## [2026-12-02] Query & Update | Diagnose SharePoint utility production 500

Updated [[M6 SharePoint File Utility Ticket 1554923]] and catalog. Correlated all five production requests with JSON SyntaxError at utils.js290, confirmed successful PRD build458002 source78b6faae lacks the multipart route/import, and executed that exact dispatcher locally with a Fetch Request. Multipart reproduces the exact error before any external dependency; JSON control returns400 Bad request, final assertions exit0. Recommend restoring the existing guarded formData dispatcher before generic JSON parsing. No source edit, production replay, file mutation, PR, deployment or worker-readiness claim.

## [2026-12-02] Query & Update | Complete PRD-only monitoring preservation review

Updated [[M6 Monitoring Cleanup Preserve Item Option]] and catalog after the user restricts investigation to PRD code without Cosmos. Pinned remote PRD78b6faae and read complete Git source. Four actual route-action multipart serialization checks pass for checked/unchecked APFS and AEFS. Confirmed exact cleanup source matches the earlier eight isolated scenarios. No checked-mode deletion defect established; missing/false flags still select deletion. No further production probe, application source change, test file, deployment or data mutation.

## [2026-12-02] Query & Update | Attribute SharePoint multipart regression

Updated [[M6 SharePoint File Utility Ticket 1554923]] and catalog. Git diff identifies a186c8e3 by author/committer Phu Truong as deleting the helper import and multipart branch. Remote PR113213 records Phu as creator/completer and bf37e5f merge to PRD on27-Nov13:22Vietnam. Build457227 deploys that merge at13:31 with tests skipped. Actual parent/commit dispatcher comparison passes, proving helper reached before and exact production SyntaxError after. No discussion explains intent; no conflict-resolution claim, source edit, production request, deployment or file mutation.

## [2026-12-02] Query & Update | Restore SharePoint multipart dispatcher locally

Updated [[M6 SharePoint File Utility Ticket 1554923]] and catalog. Restored original helper import and guarded formData dispatch before shared JSON parsing, without touching the helper/UI/worker or unrelated E2E files. New route regressions reproduce3exact JSON parser failures before and5pass after;28focused tests pass with2existing skips. Actual HTTP/AzureHttpRequest/dispatcher/helper smoke passes binary upload, encoded destination/MIME, delete, validation, denied authorization, failed workflow and JSON DNS control with local external-service substitutes. ESLint/Prettier pass. Full suite3508pass/2fail/21skip; UCSR expected-object category mismatch and Redis not-ready timeout disclosed, not modified or rerun on baseline. Existing utility docs updated. No commit, PR, push, deploy or production mutation.

## [2026-12-02] Query & Update | Compare DEV and PRD monitoring preservation

Updated [[M6 Monitoring Cleanup Preserve Item Option]] and catalog. Pinned remote DEV85be503a and PRD78b6faae. Confirmed identical checkbox/request adapter, route deletion function, reset constants, cleanup helper and four API validation/dispatch blocks. Four actual-handler/helper checks isolate the access difference: developer-denied callers get403 on DEV but item-preserving200 on PRD. Unrelated DEV additions and PATCH ETag changes do not supply a missing preservation fix. No Cosmos access, production request or application source edit.

## [2026-12-02] Query & Update | Publish SharePoint dispatcher restoration PRD PR

Updated [[M6 SharePoint File Utility Ticket 1554923]], catalog and [[m6-sharepoint-adhoc-utility]]. Published ready PR113839 targetingprd from isolated production-base78b6faae branch, commita8ac4e4. Independent remote readback verifies exact3files, linked1554923, successful merge calculation and auto-complete absent. Candidate28focused tests/2existing skips, lint/format and actual HTTP/AzureHttpRequest/handler/helper smoke pass; Markdown description discloses full-suite3508pass/2fail/21skip and local external-service substitutes. Original checkout/unrelated E2E work preserved. No CI-green/reviewer approval claim, merge, deploy or production mutation.

## [2026-12-02] Query & Update | Diagnose encrypted Cost initialization response

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and [[m6-cost-estimates-dev-prs]]. Real Temporal SDK executeUpdate plus actual Cost waitForUpdate reproduces Unknown encoding: binary/encrypted against fixture successful gRPC outcome, while json/plain succeeds and network is blocked. Traced missing Cost fallback versus existing V2 Cosmos confirmation and related command/sync boundaries. Recorded strict readiness and operation-confirmation requirements, no blanket error suppression or Reset-as-codec-fix. Throughput checkpoint n/a, read-only investigation. No code/PR/ticket mutation, encryption-key access, live workflow start/reset/retry or shared-data writes.

## [2026-12-02] Query & Update | Diagram encrypted Cost initialization confirmation

Updated [[M6 Cost Estimates Requirements Review 1560863]] and catalog with the requested Mermaid sequence. Replaced its duplicate prose flow with the worker/Temporal/API/Cosmos interaction and current error versus proposed readiness-confirmation branches. Explicitly marked worker success as an illustrative scenario, not observed live state, and the correction as unimplemented. No application, ticket or workflow mutation.

## [2026-12-02] Query & Update | Publish notification query pushdown and standalone repair

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog and [[m6-notification-retention-server-owned]]. Functions dev113760 now head9ab98c30ec759d581eb2b8d901fc9dd6b97a7138 with two net GET/test files; frontend113759/5bb17e2 unchanged. Repair/native tests moved to local root scripts outside Git/PR/deployment, with explicit dotenv and Node separator usage. Actual handler/SDK/Cosmos UTC/type proof, manual CLI5patch/0rerun, stale ETag412 and DI-03 top-level system_self normalization verified; nested business/ETag guards retained. Functions3949 pass/18skips, root209 pass, final106 focused pass, independent query/security approval and clean comment audit. Ticket20396342 records resolved defect/scope. Owned local databases cleaned; shared services preserved. Single PR status check sees no builds. No RU/latency claim, production inventory/patch, merge or deployment.

## [2026-12-02] Query & Update | Add link-only SharePoint download operation

Updated [[M6 SharePoint File Utility Ticket 1554923]], its catalog entry and utility memory. Download reuses the existing Temporal workflow, Graph resolver and APIM Blob staging; only metadata enters Temporal/Cosmos, while HTTP carries the base64 bytes for browser Save. Focused79worker/35Functions/4logic tests, worker build, E2E production build and actual local Temporal/browser binary download passed. Preserved unrelated untracked artifact files that block full E2E typecheck. No live SharePoint operation, deployment, commit or new PR.

## [2026-12-02] Query & Update | Publish paired DEV SharePoint download PRs

Updated [[M6 SharePoint File Utility Ticket 1554923]], catalog and memory with Functions113875/e2dcd8de and worker113874/494f2265. Both targetdev, Active/non-draft, exact seven/two-file scopes and companion descriptions verified remotely; merge previews succeed and auto-complete is absent. Fresh30Functions/79worker/4logic tests, worker compilation and E2E typecheck/build pass; lint/runtime warning and live-service/full-suite/CI limits recorded. Isolated source branches preserve original unrelated edits; temporary publication worktrees removed. No merge, deployment or CI babysitting.

## [2026-12-02] Query & Update | Complete SharePoint download DEV and REG deployments

Updated [[M6 SharePoint File Utility Ticket 1554923]], [[M6 Operations and Testing]], catalog and memory. User-merged dev Functionsf804ecbb/worker a5d1b8d were pinned in runs459502/459503 with DEV/REG only. All four selected stages succeeded; exact OneDeploy terminal active states and new ready worker image/revisions proved rollout. Recorded worker1,525pass/12skip, Snyk108high/6critical partiallySucceeded, Functions actual tests skipped and annotation403, valid deployment JSON plus trailing HTML,401-only reachability and unverified authenticated download/Temporal health. No retry, gate/config/repo edit, frontend or PRD deployment.

## [2026-12-02] Query & Update | Convert notification repair to API-only transport

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, task design/runbook and memory. User-completed113760/113759 remain closed; new ready dev113883/765394a6 adds four API/test files on fresh dev. Root manual script remains local/outside Git, uses HTTP only and requires updated backend deployment plus fresh v2 manifest. Real API/local SDK proof verifies paging, six conditional patches, zero dry-run/repeat writes,412 race protection and unchanged tasks/other fields. DI-04 trailing-backslash corruption and DI-05 empty metadata continuation rejection fixed with failing-before/passing-after/native HTTP coverage; independent server/security/delta reviews approve.4027Functions pass/18existing skips,262root pass/0skip including152repair cases; lint/format pass. Comment20397658 and final evidence record publication, authorization and local-bridge authentication limits. Owned API database deleted204 and hosts stopped; shared services preserved. No production access/patch, additional merge or deployment.

## [2026-12-02] Query & Update | Simplify notification repair CLI and expose safe actionable failures

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, task runbook and memory. User requested default scripts/.env, colocated reports, no-flag dry-run/bare --execute. Retained manifestv2/API-only/ETag/evidence and atomic0600/prewrite guarantees; gitignored default reports/temps. DI-06 generic error suppression fixed with existing redactor. Independent review exposed DI-07 null/invalid-manifest preflight; reused validator before API initialization and actual-server binding afterward, with failing-before/passing-after coverage/fresh approval. Native Node/localHTTP proves1candidate/0dry-run writes,1patch,repeat0extra writes,immutable manifest/private outputs and safe401/403 hints.154repair/264root pass,0skips; lint/format/comment gate pass. Actual root CLI smoke names missing API_BASE_URL/missing dry-run without real.env/network. No backend/frontend/PR/deployment or production execution change; owned fixtures removed.


## [2026-12-03] ingest | Đặc tả MVP Knowledge Base qua MCP

Tạo [[Knowledge Base/02 Wiki/Projects/Knowledge Base MCP/MVP Specification|Đặc tả MVP Knowledge Base qua MCP]] từ các quyết định của người dùng trong cuộc trao đổi: một nguồn Markdown tập trung cho agents trên nhiều máy, space personal/project, app quản lý metadata và graph, optimistic concurrency và agent tự merge. Đặc tả gồm cấu trúc dữ liệu, 13 tools MCP, các luồng đọc/tìm/ingest/cập nhật/log, tiêu chí nghiệm thu và lựa chọn triển khai còn mở. Giữ auth, backup, giao dịch nhiều page và chống gửi trùng ngoài MVP. Cập nhật Projects Index và Global Index; chưa tạo repo hoặc triển khai ứng dụng.


## [2026-12-03] update | Chốt tech stack Knowledge Base MCP

Cập nhật [[Knowledge Base/02 Wiki/Projects/Knowledge Base MCP/MVP Specification|Đặc tả MVP Knowledge Base qua MCP]] theo quyết định người dùng: Go backend, SDK MCP Go qua Streamable HTTP, SQLite + FTS5, Markdown, dashboard React/TypeScript build bằng Vite và nhúng trong executable Go, một listener cho dashboard/API/MCP. Thay catalog.json/tags.json bằng SQLite; phân biệt catalog lưu chính với index/quan hệ xây lại từ Markdown. Bổ sung cấu trúc repo, hợp đồng build/run mục tiêu và tiêu chí nghiệm thu đóng gói. Đây là cập nhật tài liệu, không phải xác nhận ứng dụng đã build hay kiểm thử hoàn tất.

## [2026-12-03] Query & Update | Cost Estimates async DEV PRs

Cập nhật [[M6 Cost Estimates Requirements Review 1560863]] và M6 index với API113951, worker113952, frontend113953. Luồng mới chỉ chờ enqueue acknowledgement, lưu kết quả core/job rồi notify bằng SignalR; frontend xác nhận qua exact receipt và fresh view. Ghi rõ346 API tests,102 worker tests cùng local Temporal/five replays,98 frontend tests/build và browser proof cho pending dialogs/lost events/sibling cancellation. Không ghi/link ticket, deploy hay thao tác workflow live. Thứ tự rollout khi được cho phép là worker, API, frontend; provider/SSO/deployed-history limits vẫn còn.

## [2026-12-03] Query & Update | Authorized async Cost Estimates DEV REG rollout

Theo yêu cầu người dùng, kiểm tra ba PR đã merge và trigger các pinned dev commits. [[M6 Cost Estimates Requirements Review 1560863]] ghi worker459938 đã deploy DEV/REG thành công nhưng tổng run partiallySucceeded do Snyk OSS108 high/6 critical. Sau đó queue API459944 và frontend459945; cả hai đang chạy khi readback. Tất cả run chỉ bật DEV/REG, tắt môi trường khác. Không bypass security, ghi ticket hay reset/retry workflow live.

## [2026-12-03] Query & Update | Add local read-only FYA report inspector

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], task design/checklist, catalog, memory and env example. Clarified unsupported-rule/request metadata fails before task lookup, not missing workflow. New localhost4317 viewer reads existing dry-run/execution reports, composes filters/search and pages50rows; Inspect reads only the selected full CURRENT notification through bound existing GET-only API, with saved/live/ETag distinction and server-only credentials. Actual browser desktop/mobile/syntheticHTTP covers paging,11composed matches, zero pre-Inspect backend calls, current record, XSS, error/retry and390px fit. Real23410row report filters work without live reads or data mutation.25viewer/full289root pass/0skip, lint/format and independent safety approve; one redundant comment removed. Core/report hashes unchanged. No backend/PR/deployment/repair execution or real live-record API certification. User viewer retained; proof resources cleaned after evidence.

## [2026-12-03] Query & Update | Five Cost Estimates bugs and DEV PRs

Read all five bugs and comments; updated [[M6 Cost Estimates Requirements Review 1560863]] and index/memory. Four encrypted-result mechanisms already use merged async code, proven through current production-module fixtures without claiming live closure. Corrected1566976 at source-owned RF/task/project notification context and shared24hour display. Created worker113962, reference113963 and UI113964, no API diff. Red/green, committed worker103/frontend102 tests/builds, reference7/API80 and two independent source reviews pass. Remote/trail audits pending. Shared REG browser remains paused for explicit SSO login confirmation; no ticket writes, new deployment or historical notification repair.

## [2026-12-03] Query & Update | Link Cost bug work items to implementation PRs

Theo yêu cầu bổ sung của người dùng, liên kết1566976 với PR113962/113963/113964 và bốn bug encrypted-result với PR async đã merge113951/113952/113953. [[M6 Cost Estimates Requirements Review 1560863]] và memory ghi mapping,15artifact links đã readback từ ticket lẫn PR; trạng thái New và số comment không đổi. Chỉ cập nhật association và mô tả PR cho nhất quán, không ghi comment, chuyển trạng thái, deploy hay test SSO.

## [2026-12-03] Query & Update | Resolve legacy FYA reviews by workflow instance metadata

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], task runbook/checklist, catalog and memory. FA/FMA/PPR default-start notifications can resolve meta.definition.code/meta.wfInstanceId without top-level workflowCode/taskstage, then query exact QA/project/subject tasks through existing API. No instance-completed shortcut. Corrected DI-08 legacy task lacks completedDate using only persisted unique complete trail for the new rule variant; DI-09 provided Temporal task references require QA stage. Red/green and fresh independent safety approval;161repair/full296root pass/0skip, lint/format and comment gate pass. Actual native CLI/localAPI gives1candidate/1pending/1unresolved,0dry-run writes,1patch,repeat0extra/stable ETags, unchanged tasks/later-backfilled notification. Real supplied DEV metadata read401, no actual instance/task read or patch; real report unchanged. Fresh dry-run/viewer Refresh required after valid credentials. No backend/UI/schema/PR/deployment change.

## [2026-12-03] Query & Update | Complete notification-fix DEV REG rollout

Theo yêu cầu người dùng, deploy các merged dev heads theo thứ tự worker459970, reference459976 với plan=false/test=true, rồi API459978 và frontend459979. [[M6 Cost Estimates Requirements Review 1560863]], index và memory ghi cả tám deployment stages DEV/REG succeeded, môi trường khác tắt/skipped. Worker/frontend tổng partiallySucceeded do Snyk OSS108high/6critical và26high/0critical; không bypass. Readback xác nhận exact SHAs/params và completed runs; audit cùng model family xác nhận phạm vi/thứ tự, parent xác nhận consumer completion sau đó. Không ghi ticket, backfill notification cũ hay reset workflow live. Kiểm thử SSO/nghiệp vụ vẫn chờ login, không suy từ pipeline thành đã đóng bugs.

## [2026-12-03] Query & Update | Diagnose Completed workflow notification mismatch

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and catalog after live read-only task queries. The sample's linked QA task is Completed, but the repair filter excludes its absent subject ID. Persisted notification date predates task creation and submit; sender differs from submit actor, while completion recipient matches. Relaxing query alone cannot prove historical fulfillment. Existing backfill permits later links but individual causation remains unproven. Refreshed dry-run45candidates/18310unresolved/0patches; no code change, direct Cosmos access or repair execution.

## [2026-12-03] Query & Update | Scan workflow task notification linkage

Created [[M6 Workflow Task Notification Linkage Audit 2026-12-03]] and linked the M6 catalog. Four read-only slices inspected freshly fetched DEV archives, not mixed feature/prd checkouts. All23 active definitions map to worker exports. Actual PPRA engine/Functions modules with synthetic external boundaries prove start/submit/read/retry/cancel linkage, reset missing two wfInstanceId notifications, and instance status advancing before an injected task-write failure. Actual FMAP/FMC/FC setup starts create tasks without app notifications. Recorded APFS lifecycle-dedupe and V1/V2 divergence as source-level risks; retained terminal history remains intentional. No source/test/ticket/PR changes, deployment, live feed/Temporal/Cosmos read, or data mutation.


## [2026-12-03] Query & Update | Adopt completed-instance FYA repair policy

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, memory and task runbook/checklist. User explicitly removes subject-ID/task/actor/date gates; existing instance GET completed:true now suffices, with explicit identity, manifestv3, fresh instance digest and notification ETag safeguards.139focused/249root tests, native synthetic CLI execute/conflict/repeat proof, lint/format and fresh safety approval pass. Real DEV dry-run479candidate/15269unresolved/0patches includes sample293e810a; actual restarted viewer filters and current-record Inspect match its ETag. No backend change, deployment, new PR or real execution. Quiet-window/nontransactional limit remains.


## [2026-12-03] Query & Update | Bulk-map task-or-instance FYA repair

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], linked [[M6 Workflow Task Notification Linkage Audit 2026-12-03]], catalog, memory and task runbook. User extends Seen eligibility to Completed tasks and adds aliases/legacy bridges/unique stage/known URL IDs. Latest directive removes N+1 through full normal task/instance snapshots and paged raw notifications plus duplicate-preserving maps.173focused/284root tests, native dual-proof/conflict/repeat smoke, lint/format and fresh safety approve. Real DEV741candidate/9668unresolved/0patches with1instancebulk/1taskbulk/0pointlookups; actual task-ID viewer search/current Inspect matches ETag. No latency speedup claimed, backend change/deployment/new PR or real execute. Memory/nontransactional limits retained.


## [2026-12-03] Query & Update | Unify notification task and workflow ownership

Updated [[M6 Workflow Task Notification Linkage Audit 2026-12-03]], the M6 catalog, and source architecture docs for root `workflowInstanceId`/`taskId`. Existing mixed checkouts were changed in place without touching unrelated work. New producers and consumers share the root contract; history is normalized without database backfill. Document-request IDs remain separate. Frontend-first rollout is required.

Native actual-module HTTP flow, 15 serialized equivalence cases, nine worker/backend ownership cases, and adapter-isolated cleanup dry-run pass. Independent review caught and closed foreign-lifecycle cleanup and Cosmos null-comparison errors. Angular70/build, worker1535/build, Functions3549 excluding the observed Redis timeout, final diagnostic4, root cleanup32, and scoped lint pass. Cloud Cosmos SQL, live Temporal/SSO, email and M3 delivery were not exercised. No commits, PRs, deployments or live writes.

## [2026-12-03] Query & Update | Publish canonical notification ownership DEV PRs

Updated [[M6 Workflow Task Notification Linkage Audit 2026-12-03]], the M6 catalog and linkage memory with ready DEV PRs [frontend114008](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114008), [Functions114012](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114012), and [worker114013](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114013).

Fresh isolated worktrees preserve the original dirty checkouts and older linkage worktrees. Exact remote scopes are4/35/23files with sourceefb6b6bc/9867a54f/cae47973, Active/notdraft, targetdev and auto-completeoff. Descriptions cross-link the three PRs. Frontend84/build/lint, Functions4097 with Redis timeout excluded and isolated test prerequisites, worker1579/build/zero-error lint, fresh HTTP smoke and independent safety review pass. Live Cosmos/SSO/replay/outbound and CI remain uncertified. No merge, deployment or backfill; frontend-first rollout required.

## [2026-12-03] Query & Update | Assess synchronous Cost initialization

Updated [[M6 Cost Estimates Requirements Review 1560863]] and its catalog entry. Page loading until durable initialization is feasible without replacing async transport. Actual worker already owns context revalidation and instance/task creation; Functions owns HTTP actor/auth plus start/readback. A bounded HTTP wait on Cosmos is optional, but Temporal getInstance/result still needs a compatible encrypted-payload converter, and final workflow completion is not initialization. Actual-module fixture probe demonstrated pending/repeat/ready with one execution and no result decode; no live latency or SSO claim. Proposal only; no production code/ticket/PR/deployment/recovery change, and the pending SSO gate is unchanged.

## [2026-12-03] Query & Update | Add nomination-project and audit-orphan Seen rules

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, memory and runbook. User accepts any completed same-project fm-team-nomination instance and APFS/AEFS unresolved-instance cleanup, distinct from actual completion. V5 extracts pure policy/shared validation, preserves bulk Maps and fresh conditional execute. DI-12/13/14 have red/green coverage;197focused/308root, native proof/conflict/repeat smoke, lint/format and fresh final safety approve after nullable optional evidence blocker fixed. Real DEV3266candidate/0patches includes66nomination-project/2406APFSorphan/61AEFSorphan, with zero pointlookups. Actual browser project search/new proof Inspect matches ETags. No real execute/backend/deployment/commit/new PR; nontransactional/missing-link semantics documented.


## [2026-12-03] Query & Update | Explain first-future-item fallback in the existing Eden comment

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and [[m6-reassessment-clarifications]]. User reports Eden requested a sample and authorizes translating the Vietnamese explanation into English and editing the current comment. Updated20392636 to version3 with a hypothetical UTC quarterly date table beneath question2, PAP1 future fallback and PAP2 latest-past comparison. Independent API readback verifies all7 questions, preserved prior text and Maria Eden Person mention. Empty-year behavior remains open; no new BA approval, application code or project-data change.

## [2026-12-03] Query & Update | Locate Cost Estimates SharePoint uploads

Updated [[M6 Cost Estimates Requirements Review 1560863]] and its index entry with source-backed upload mapping: no dedicated subfolder, empty rootFolder, Projects in local development, Financial Management as the production-like fallback subject to the injected library title. No application changes or live SharePoint verification.

## [2026-12-03] Query & Update | Explain notification ownership utility complexity

Updated [[M6 Workflow Task Notification Linkage Audit 2026-12-03]] and its catalog entry after the user questioned the utility. Source and recorded decisions distinguish canonical root ownership from runtime legacy normalization, guarded correlation, cleanup priority, and generated Cosmos SQL. Explained the no-migration compatibility cost and canonical-only cutover tradeoff. This does not authorize migration, removal of historical support, or PR revisions. No application code or tests changed.

## [2026-12-03] Query & Update | Implement accepted Cost initialization loading UI

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and existing Cost memory. Local branch fix/cost-estimates-initialization-loading preserves async API/worker and receipt-plus-Cosmos readiness, adds bootstrap/initialization loading with spinner/Refresh and failure exit, and preserves ready-history visibility. Red3failed54passed, final77passed; actual-component temporary rendered smoke reproduced and closed ready-history P2, final4passed. Scoped lint/format and final development build pass. Two independent same-family reviewers passed; smoke scaffolding removed. No publication, ticket/deployment/live workflow change or authenticated SSO action; parent pre-milestone behavior unchanged. Evidence is .audit/cost-initialization-loading/decisions.tsv.

## [2026-12-03] Query & Update | Accept canonical-only notification ownership

Updated [[M6 Workflow Task Notification Linkage Audit 2026-12-03]], its index entry, source architecture note and linkage memory. The user explicitly accepts unresolved historical ownership while keeping old cards visible and existing best-effort navigation. This supersedes runtime metadata/correlation recovery, encoded-prefix guards and generated identity SQL; no migration/backfill/live write is needed. Native pre-edit GET/frontend smoke pinned display, base navigation and unchanged source data. Existing DEV PRs114008/114012/114013 remain the update targets.

## [2026-12-03] Query & Update | Make every FM Team Nomination notification eligible Seen

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, memory and runbook. User replaces project completion with unconditional nomination cleanup across categories, including FYI. V6 removes project matcher/map/query, stores explicit policy proof and preserves ETag/digest/Seen-only execution; other FYA/audit rules unchanged.195focused/306root, native all-category/drift/repeat/0fresh-reference proof, lint/format and independent safety pass. Comment0HOLD after parser/HttpRequest/source proof. DEV4446candidate/0patches includes1237nomination candidate/436already-read. Actual FYI current-record Inspect/whole-workflow filter verified, viewer retained. No real execute/backend/deploy/commit/new PR.

## [2026-12-03] Query & Update | Publish canonical-only notification cutover

Updated [[M6 Workflow Task Notification Linkage Audit 2026-12-03]], catalog and linkage memory after removing legacy ownership normalization, prefix guards, generated identity SQL and postfilters. Existing DEV PRs114008/114012/114013 now point to4685833ee/54988eb9/4f8710f0 with exact aggregate scopes4/34/22files, Active/non-draft/auto-complete-off/merge-preview3 and updated cross-linked descriptions verified remotely. Neither utils/notification file remains in the aggregate diff. Frontend62/build/lint, Functions4083/18skip excluding the known Redis timeout file, worker1565/12skip/full-coverage/build/lint and native worker/storage/HTTP/frontend smoke passed. Independent safety/comment reviews found no actionable findings. Historical cards remain raw with existing best-effort navigation; no inferred task actions or ownership repair. No merge/deployment/backfill/live data writes; live Cosmos/SSO/deployed Temporal/CI remain uncertified.

## [2026-12-03] Query & Update | Publish Cost initialization loading DEV PR

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and Cost memory with [PR114044](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114044), Active/notdraft into dev, commit b8c2dedd44b50cc1faed1e63542c94670cf412e4. Remote readback confirms six intended frontend files and exact source/target SHAs. PR records77 local logic checks, four temporary rendered smoke scenarios, development build/lint and two same-family reviews. SSO/screenshots/live delivery and PR CI remain uncertified. No deployment, live workflow recovery or ticket comments/state changes; parent pre-milestone behavior unchanged.

## [2026-12-03] Query & Update | Verify M3 Azure Functions timer timezone

Created [[M3 Azure Functions Timer Timezone]] and linked the M6 index. Read-only Azure CLI verified all five M3 environments lack WEBSITE_TIME_ZONE/TZ; production uses Linux Flex Consumption FC1. Live production timer metadata confirms UTC expressions with manual Manila offsets, including 16:03 UTC → 00:03 PHT. Microsoft documentation confirms default UTC and unsupported timezone overrides on Linux Flex. No settings changes, job invocation or execution-history inspection.

## [2026-12-03] Query & Update | Clarify Cost SharePoint folder task1570153

Updated [[M6 Cost Estimates Requirements Review 1560863]] and catalog after reading task1570153 rev1 and its only comment. Recorded Processing/Administration, References/Others and Draft/vN/category rules; current worker-owned per-category version allocation, UUID filenames, shared environment prefixes and cache-key impact. Read-only path segmentation confirms and/or would create an unintended extra folder level. User clarification required for version semantics, safe category spelling and filename collisions before implementation. No application, ticket or SharePoint writes.

## [2026-12-03] Query & Update | Read Eden's seven FM Reassessment answers

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, [[m6-reassessment-clarifications]] and [[m6-reassessment-utc]]. Live ADO check finds Eden comment20408790v1 at10:13:35.983UTC, and the complete reply confirms latest Q2 selection, latest Not Complied earlier-year fallback only when selected-year PAPs are absent, Specific Dates year boundary, first-future fallback, Basic/Setup validation phases, planned-date reporting year, unchanged other creation sources and blank-action Accept immutability. Not Complied starts after the due day's end in the confirmed UTC context. Eden asks whether blank-action Accept deletion can be allowed; no approval is inferred. Due-today latest-past eligibility remains unexplicit. No new ADO comment, application code or project-data mutation.

## [2026-12-03] Query & Update | Clarify frontend notification backward compatibility

Updated [[M6 Workflow Task Notification Linkage Audit 2026-12-03]], catalog and linkage memory after the user questioned notification.service compatibility. Source and native actual-service execution confirm metadata-only Approve notices open their URL without a dialog, while root-task notices open the correct task dialog. Display/basic navigation is not full action/exact-cycle compatibility; prior wording overstated old-logic preservation. Proposed only canonical-first frontend reads with existing legacy fallbacks if old behavior must remain, without backend normalization, generated SQL or migration. No application/PR changes, browser action or live data writes.

## [2026-12-03] Query & Update | Assess Accept and Document deletion audit readiness

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and [[m6-reassessment-clarifications]]. The user favors deletion in principle and asks about Audit Trail; this is a technical enhancement assessment rather than another unanswered BA rule. Recommend soft delete of the Reassessment copy, one meaningful Delete event with actor/time/agency/category and before-delete content, and history retention after reload without altering annual ratings or FMAP/PAP. An actual unchanged-processor in-memory Node smoke renders Create/Update but omits `/deleted=true`; source tracing shows deleted risk IDs/context would drop out of history discovery on reload. Recorded AD-AUDIT-01/02 as implementation-readiness gaps. No source change, ADO mutation, browser deletion or live-data write. Due-today latest-past selection remains open.

## [2026-12-03] Query & Update | Implement Cost SharePoint folders1570153 locally

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and [[m6-cost-estimates-dev-prs]] after the user confirmed per-document versions, the physical Outputs and-or Components folder and original filenames with collision errors. Implemented isolated frontend/Functions/worker placement contract, missing-folder creation, no-overwrite writes, destination-scoped retries and authoritative stage/version checks. Observed341frontend/122API/135worker checks, Angular/worker builds, scoped lint, seven native HTTP fixture scenarios and two independent same-family PASS reviews. Recorded old root/UUID behavior as historical. No commit, PR, deployment, ticket write or live provider/SSO action. Metadata rejection after bytes may leave unreferenced files; never auto-delete.

## [2026-12-03] Query & Update | Reply to Eden on Accept and Document deletion

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and [[m6-reassessment-clarifications]]. At the user's request, posted English HTML comment20409271v1 on1535931 responding to Eden item6. Proposed soft deletion of only the Reassessment copy, one meaningful Delete audit event and retained prior history after reload, without altering original FMA risks or annual ratings. The comment explicitly says audit support needs implementation. Fresh readback verified exact text and the Eden Person mention; original20392636v3 unchanged. No source or project-data writes.

## [2026-12-03] Query & Update | Explain repair Pending versus viewer Unavailable

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]] and catalog. Pending is the repair outcome for usable linked work without qualifying completion proof, not a claim about Temporal running status. Unavailable is a null/undefined/empty display fallback; workflow/stage notation can show absent stage beside an eligible nomination candidate. Source traced, no behavior change or real execution.


## [2026-12-03] Query & Update | Publish Cost folder1570153 DEV pull requests

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and [[m6-cost-estimates-dev-prs]] after explicit user publication authorization. Created frontend [114103](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114103), API [114101](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114101) and worker [114102](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114102). Final remote readback verified exact sources0a43aaf/68f5597/d064d3d, dev targets, Active/non-draft state, intended12/5/5-file scopes, companion links and task1570153 associations. Current dev bases matched the verified implementation, so no rebase or behavior change was needed. No README, dependency symlink or temporary smoke was published. No merge/autocomplete/deploy or ticket comment/state transition. CI and live provider/SSO outcomes remain uncertified. Evidence `local://cost-folder-1570153-published.json`.
## [2026-12-03] Query & Update | Restore legacy frontend notification field fallbacks

Updated [[M6 Workflow Task Notification Linkage Audit 2026-12-03]], catalog, source architecture note and linkage memory. User explicitly requires old FE fields. Added only six canonical-first reads using meta.task.id/meta.wfInstanceId, without synthetic roots, ambiguous task IDs, helper APIs, backend normalization or task guessing. Regression-first f79e5ed observed6failed/50passed; fix4cbe51150 passed65notification/model tests, build, lint/format, native legacy/canonical dialog/Approve-submit/Start/sidebar/APFS/Cost checks and worker/storage/HTTP/frontend smoke. Independent correctness/comment reviews found no actionable findings. Remote readback confirms frontend114008 head4cbe51150, four-file scope, dev/Active/non-draft/auto-complete-off/merge-preview3 and exact descriptions for all three PRs. Backend/worker heads/code unchanged. No merge/deployment/backfill/live write; browser SSO and live task execution unverified.

## [2026-12-03] Query & Update | Add exact missing linked-task Seen cleanup

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, memory and runbook. User approves reported1cac333f/task1dd04104 and analogous FYA when exact explicit task is absent through API, even with pending instance. V7 separates missing-linked-task/orphan-task from completed work and audit-instance orphan, preserves all safety and freshly rejects restored tasks.207focused/318root, lint/format, native restoration/conflict/Seen-only/repeat and independent safety pass; comment0HOLD/deletions/suppressions. DEV7052orphan-task candidates/0patches; actual reported N/task search/current-record Inspect matches ETag and absent Seen. Viewer retained, no real execute/backend/deploy/commit/new PR by assistant.

## [2026-12-06] Query & Update | Inspect legacy Cost preview service failure

Updated [[M6 Cost Estimates Requirements Review 1560863]] and catalog after the supervisor reported `ce-preview-ui-host-verified` exit1. Retained logs identify the temporary4283 proof UI and historical missing tsconfig/main/Bootstrap inputs, not the terminal exit trigger. Native lsof showed only the4200 application listener across the two requested ports. No proof recreation, restart, code/PR/ticket/deployment change or authenticated-browser action. Listener availability is not UI/SSO health certification.

## [2026-12-06] Query & Update | Cosmos DB knowledge map

Compiled [[M6 Cosmos DB Knowledge Map]] with official Microsoft references and local M6 Cosmos helper observations. Updated M6 index; no production access or application changes.

## [2026-12-06] Query & Update | Cosmos partition and ETag deep dive

Created [[Cosmos DB Partition and ETag Deep Dive]] using self-contained online-store examples, independent of M6. Covers partition design, hot keys, transactions, concurrency, conditional writes, stock races and retries. Updated M6 index and knowledge-map backlink; official Microsoft sources checked; code illustrative, no live database operations.

## [2026-12-06] Query & Update | Personal Cosmos DB learning area

Moved the Cosmos knowledge map and Partition/ETag deep dive from M6 to 02 Wiki/Personal/Database/Cosmos DB. Organized 29 Markdown pages (19 learning/reference notes and 10 indexes) across nine sections, with a six-stage roadmap, eight labs and a capstone. Added resource model, RU/capacity, modeling, SDK/CRUD, query/pagination, indexing, sessions, transactions/idempotency, change feed, TTL, diagnostics, security, recovery and advanced architecture. Retained M6-only observations in [[M6 Cosmos Usage Notes]]. Updated Personal, Database, global and M6 indexes; sources checked against Microsoft Learn. Examples/labs have not been run against a live database.

## [2026-12-07] Query & Update | Cosmos index visibility and PostgreSQL comparison

Verified the existing Cosmos index.md and database-index lesson on disk. Added named [[02 Wiki/Personal/Database/Cosmos DB/Cosmos DB Learning Index|Cosmos DB Learning Index]] listing all lessons; retained index.md compatibility and added Home/Personal/Database/global entry points. Added [[Cosmos DB vs PostgreSQL]] and [[Choosing Cosmos DB or PostgreSQL]], linked to roadmap and Start Here. Expanded database indexing with partition-vs-index distinction and composite example. Official Microsoft/PostgreSQL sources checked; selection recommendations are synthesis, examples unexecuted.

## [2026-12-07] Query & Update | Assess Cost reviewer1570654 local readiness

Updated [[M6 Cost Estimates Requirements Review 1560863]] and catalog after reading task1570654rev6/comment20411243v1. Frontend/API/reference have manager/QA flows, but root worker is an older dirty checkout. Actual-module fixture execution confirmed new actions rejected400, manager rejected403 and manager-only synchronization leaving old task/notification ownership unchanged. Current country reviewer trigger excludes Cost. Recorded QA candidate-policy and Accept/Completed matrix ambiguities without inventing BA decisions. Local4200 returned200 and targets DEV Functions, not local backend. Corrected the initially headless browser attachment by explicitly using existing visible Chrome and foregrounding it; paused at ADB SSO for user login. No application/branch/ticket/shared-data changes or end-to-end pass.

## [2026-12-07] Query & Update | Reproduce Cost reviewer1570654 browser blocker

Updated [[M6 Cost Estimates Requirements Review 1560863]] and M6 catalog after the user's Testing-profile SSO login and local M3 repair. Actual4200 UI calls local7071/7072, superseding the earlier DEV-host assumption. Checked FMS/non-assignee document gating, required-field validation, Cancel and Completed history. A labeled synthetic-link Save created cycle3 and initial FMS FYA but left the link unpersisted and receipt e8624c39-a26a-43bd-a9d4-c615856c8d90 pending. Read-only Temporal history in m6-default confirmed costEstimatesCommandRequested event6 and only initializeCostEstimates activity5; current worker has no handler for the API's signal. Also confirmed new workflow creation omits fmReviewManagerId and fresh cycle3 inputs lack it. Manager/QA transitions remain blocked, not passed. Preserved older documents and all user source changes; no ticket write, commit, PR, deployment or manual workflow mutation/recovery.

## [2026-12-07] Query & Update | Fix three Cost Estimates document bugs

Created [[M6 Cost Estimates Document Bug Fixes 1570563 1570135 1570559]], linked it from the M6 index and updated existing Cost memory. Local source fixes cover immutable-Graph-target worker cleanup, per-upload retry-cache isolation, repeatable unversioned Others and transient SharePoint web-preview links. Native PDF reproduction established embedded Title behavior. Final206frontend/110worker checks, both builds, scoped lint and two independent reviews pass; deterministic race probes retain replacement bytes after stale attempts. Concurrent reviewer edits were preserved and their narrow typing/fixture seams aligned. Existing OpenWiki documents lifecycle/rollout limits; feature README additions were removed under the saved operator convention. No commit, PR, ticket write, deployment, historical orphan cleanup or live provider deletion. Original tenant verification remains paused at user SSO.

## [2026-12-07] Query & Update | Complete local Cost reviewer1570654 integration

Updated [[M6 Cost Estimates Requirements Review 1560863]], M6 catalog, OpenWiki and worker-alignment memory after implementation and authenticated browser verification. Fixed the worker's missing async signal/receipt contract, manager context and reviewer transitions, post-save country synchronization, and the hardcoded Cost header action label. Original cycle3 Save completed once; manager Accept/Return/Reassign and QA Decline/Accept/Return/resubmit/Approve were exercised on4200. Final persisted cycle3 is Completed with one version3 test link; earlier documents/cycles remain. SignalR port3000 delivered operation and notification events; connection logs no longer include token query strings.148 API tests,144 worker tests, both builds and actual completed-history replay passed. No shared-country assignment mutation, email delivery certification, commit, PR, ticket write or deployment.

## [2026-12-07] Query & Update | Publish Cost document fixes to DEV

Updated [[M6 Cost Estimates Document Bug Fixes 1570563 1570135 1570559]], M6 index and Cost memory with ready frontend[114485](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114485) at9cdfecf1 and worker[114486](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114486) at2f69d980, both targeting dev. Fresh isolated bases08d6afc5/185d8430; exact6/7-file scopes exclude ongoing reviewer and other dirty work. Target200/141checks, builds/lint, actual-worker smoke and two independent publication reviews pass. Verified non-draft Active status, auto-complete off, cross-links, source commits,3/2bug associations and successful merge previews; repaired missing frontend associations sequentially. Uploaded PNG native-UI smoke and byte-verified download. No PR/source-ref builds or policy evaluations observed; no CI-green, merge, deployment, ticket comment/state change or live provider cleanup claim.

## [2026-12-07] Query & Update | Fix independent Cost reviewer integration findings

Added the independent-review follow-up to [[M6 Cost Estimates Requirements Review 1560863]] and updated OpenWiki, memory and catalog. Two regressions failed before the fixes: lowercase/mixed-case financing selected null/REG instead of the country manager, and failed Submit A could run successfully on duplicate delivery after Save B while its failure receipt was delayed. Reused the shared country selector and extended serialization through terminal receipt persistence behind a Temporal patch. Final worker build and212 tests across nine suites pass. Actual completed cycle3 replay and an isolated real-server receipt-gate smoke with new-history replay also pass; the latter used in-memory activity adapters and no Cosmos writes.

## [2026-12-07] Query & Update | Close Cost reviewer legacy-upgrade receipt race

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog, OpenWiki, memory and sanitized evidence with final213-worker-test verification. Independent follow-up reproduced the receipt race across unmarked legacy history and live patch activation. New commands now wait for outstanding legacy receipts without changing replayed activity ordering. Native smoke stopped the old worker with an async receipt pending, resumed the actual new worker, proved Save/duplicate blocking until receipt completion, and replayed the combined history. Final actual cycle3 replay also passed. Independent country and receipt reviewers report no remaining findings in their respective scopes. No publication or deployment for1570654.

## [2026-12-07] Query & Update | Fix Cost returned submission links 1570032

Created [[M6 Cost Estimates Returned Submission Links 1570032]] and updated the M6 index, OpenWiki and memory. Actual notification/task methods selected the returned batch and loaded its comment but left the panel closed. Added the existing one-shot URL fields and reused the shared reactive auto-open helper, with matching-project readiness and persistent batch/actor selection. Both original native entry paths now open Submission Details with the reviewer comment.112 focused checks, build, scoped lint and12 native browser cases passed. Removed the incidental task query-object test rather than re-pinning it. Preserved rerunnable session proof outside the checkout. No authenticated tenant run, new commit/PR, ticket mutation, or deployment; prior document PRs114485/114486 and concurrent edits remain separate.

## [2026-12-07] Query & Update | Publish Cost returned-panel fix to DEV

Updated [[M6 Cost Estimates Returned Submission Links 1570032]], the M6 index and memory with [PR114502](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114502). Isolated481a431 from currentDEVb371d6ac has exactly five files and excludes prior document/reviewer/environment changes.106 focused checks, build, scoped lint,12 native checks and independent review passed. Verified source/target, Active non-draft state, auto-complete off, successful merge preview, bug1570032's durable relation and the167,048-byte PNG readback. No validation builds, policy evaluations, statuses or review threads were present. Recorded the documented POST attachment method, typed build filter and preview policy API after correcting request errors. No authenticated tenant run, merge, deployment, or explicit ticket state/comment write.

## [2026-12-07] Query & Update | Publish Cost reviewer1570654 fixes to DEV PRs

Updated [[M6 Cost Estimates Requirements Review 1560863]] and catalog after the user's commit request and explicit worker-companion approval. Existing frontend114447/API114446 now serve15352a7/e5fe6c5; new worker114503 servese0f302c, all targeting dev. Isolated worktrees preserve root dirty edits and exclude unrelated upload/FA/notification/environment changes. Worker current-dev port preserves authoritative ownership and merged deletion guards. Publication review exposed missing Reassigned/Declined mail plus RF wording/FYA Returned subject; real mail regressions failed before and passed after fixes. Exact1/4/22-file commits, frontend build,148 API tests, worker build/252 tests, scoped lint0errors/22warnings, native replay/upgrade and six captured mail renders passed. Remote Active/non-draft status, dev targets, source SHAs, auto-complete off, successful merge previews, cross-links and three durable task associations verified. No newly pushed-head CI or PR validation builds observed, merge, deployment, actual email delivery or shared-country mutation.

## [2026-12-07] Query & Update | Audit Cost reviewer1570654 DEV deployment gap

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and memory from completed PR records, current dev ancestry, exact build source revisions, timelines and frontend checkout log32. All three source heads are merged into dev. API462392 at4e95ea9, worker462391 at0e0d942 and reference461976 at4342a09 successfully deployed the required versions to DEV. Frontend462378 successfully deployed17620af, but current devb5608ef additionally contains4950b762d/15352a726 across eight task files. Latest cross-branch build lookup found no later frontend run. Recorded frontend1636 DEV-only rerun as the remaining action. SAST issues explain partial aggregate results without failing DEV deployment stages. Read-only audit; no pipeline trigger, deploy, source mutation or deployed-app E2E.

## [2026-12-07] Query & Update | Queue authorized current-dev frontend rerun

Updated [[M6 Cost Estimates Requirements Review 1560863]] after the user reported RF ownership and requested rerun. Fresh dev still points tob5608ef and contains the task. Preview/CLI reads of shared templates were denied; the original pipeline's normal queue operation accepted run462425 at10:23:43Z with immutable self revisionb5608ef and DEV-only parameters. No definition/ACL/data changes or duplicate runs. Native stage watcher is pending; deployment and post-deploy ownership remain unconfirmed.

## [2026-12-07] Query & Update | Confirm authorized frontend DEV redeploy

Updated [[M6 Cost Estimates Requirements Review 1560863]], catalog and memory after run462425 completed at10:32:59Z. DEV deployment succeeded withb5608ef; actual build checkout log31 pins the PR114447 merge. Unit-test/build jobs passed and TST/REG/FIX/PRD were skipped. SAST issues account for the aggregate partial result. Native watcher verified immutable source and DEV-only flags through completion; run readback and actual checkout close the prior stale-frontend deployment gap. No duplicate run, definition/ACL/data mutation, workflow reset or post-deploy ownership test. Recorded that the user's Regional Focal observation remains unverified after deployment.

## [2026-12-07] Query & Update | Open selective notification1565502 PRD PRs

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, memory and root design/checklist/evidence after the user's production PR request. Fresh completed DEV113759/113760/113883 first-parent deltas produce m6 PR114532 at6bcb903 and Functions PR114533 atfe239ff, targeting prd from separate fresh-prd worktrees. Exact5+6files and all remote blobs match verified source, ticket1565502 is linked, both Active/non-draft, merge computation succeeds and autocomplete is off. FE50focused/2407full/build/style/19actual-source browser checks pass. BE122focused/style/7real local Cosmos/13actual handler-helper-SDK-HTTP scenarios pass. FullBE3559pass/2fail/21skip is disclosed with unchanged-source M3 external-copy and Redis fake-timer provenance, without baseline execution or CI-green claim. Independent source/security/comment reviews approve. Cross-linked PR descriptions include synthetic screenshot attachment; one status pass finds no threads/matching builds. Owned workers/proof resources cleaned, original checkouts/worktrees/user services and v7 local manual-repair evidence preserved. Backend rollout first; no merge, deployment or real data repair. Evidence output/1565502-prd-delivery-evidence.json.

## [2026-12-07] Query & Update | Fix remaining Cost assignment portrait 1566976

Created [[M6 Cost Estimates Assignment Notification Actor 1566976]] and updated OpenWiki, index and memory. Confirmed earlier113962/113963/113964 are merged and current producer/UI already supply complete assignment text and24-hour date. Reproduced the remaining FMS/system portrait mismatch from actual worker payloads. The isolated frontend selector now uses the notification's saved RF ID for photo hydration and name/portrait, without rewriting from.user or other notification types.71 frontend checks, one actual-producer probe, build, lint and11 rendered browser checks passed. Fixed a strict index-signature compiler error without suppression. Corrected the negative fixture's reused notification ID rather than changing app icon/merge behavior. Native click delivery was unreliable, so final input cases used the main-page fixture API with observed real DOM/images. No new commit, PR, deployment, ticket write, historical record repair, or authenticated tenant acceptance.

## [2026-12-07] Query & Update | Publish Cost assignment avatar DEV PR114539

Updated [[M6 Cost Estimates Assignment Notification Actor 1566976]], catalog and memory after the user's PR request. Fresh DEV remainedb5608ef and both working/committed deltas matched the previously verified five-file patch byte-for-byte. Normal commit98fb990 and push produced frontend DEV114539, Active/non-draft with auto-complete off and successful merge computation. Server readback verified exact scope, source revision and durable bug1566976 association in both directions. Attached fixture PNG matched its125802-byte download. Retained71 frontend checks, one actual-producer probe,11 rendered checks, build and scoped lint; no source/base change justified rerunning them. Initial branch/merge builds, policies, statuses and threads were empty, not CI-green. No independent-review, authenticated tenant, merge or deployment claim. Unrelated worktrees and earlier completed PRs remain unchanged.

## [2026-12-07] Query & Update | Publish notification ownership production PRs

Updated [[M6 Workflow Task Notification Linkage Audit 2026-12-03]], catalog and linkage memory. Completed DEV114008/114012/114013 supplied only the reviewed notification deltas. Created frontend [114551](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114551)→prd, API [114552](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114552)→prd and worker [114550](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114550)→main atfca2f61f/f0ba59fc/e43fa13c. Exact source/base/4-33-18-file scopes, Active/non-draft/auto-complete-off/merge-preview3 and cross-linked descriptions verified remotely. Kept production legacy FE fallbacks, read/category/retention/V1-V2/termination/history semantics; did not import absent Cost features. FE50/API3510/worker1340 checks, FE/worker builds, coverage/lint,15-case actual-main business equivalence, native HTTP/action smoke and independent reviews pass. Known Redis timeout file excluded; existing skips/warnings and CI/SSO/live provider/replay limits recorded. No merge/deployment/backfill/live write. Evidence local://notification-production-published.json.

## [2026-12-07] Query & Update | OrbStack to Kiri Docker migration

Created [[M6 OrbStack to Kiri Docker Migration 2026-12-07]], indexed Compose snapshot and critical Cosmos /data persistence finding; migration not executed.

## [2026-12-07] Ingest, Structure & Lint | Web Development Foundations

Created [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Nền tảng web thực dụng]] in the user-requested order: Database → Networking → Operating Systems → Software Design and Testing → Security → Distributed Systems. Added 27 curriculum files: 18 Vietnamese lessons, six section indexes, a root roadmap, [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Study Tracker|study tracker]] and [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Capstone Order Application|order-application capstone]]. Lessons include mechanisms, examples, failure cases, labs, completion criteria, open questions and sources. Linked existing Database deep dives without moving or replacing them. Preserved the scoped user request as a raw source and registered 31 primary technical sources with access dates in [[Knowledge Base/01 Sources/summaries/Web Development Foundations Sources|the source register]]. Updated global, Personal, Database and Sources indexes. Scoped validation passed for 29 new Markdown files and 145 internal wikilinks, with frontmatter, balanced code fences, table alias escaping, lesson/index coverage and all 18 tracker rows initially pending. Educational labs are instructions for future execution, not claimed test results; no application was built, no lab run or deployment performed.

## [2026-12-07] Query & Update | Kiri m3-cosmos startup diagnosis

Updated [[M6 OrbStack to Kiri Docker Migration 2026-12-07]]: PostgreSQL 16 data incompatible with 18.6 image; other Cosmos uses fresh PG18 writable-layer /data. Read-only diagnosis, no runtime changes.

## [2026-12-07] Query & Update | Kiri M3 reset still reuses PG16 volume

Updated [[M6 OrbStack to Kiri Docker Migration 2026-12-07]] with unchanged external volume creation time versus recreated container and repeated PG16/18.6 failure; no data deleted.

## [2026-12-07] Query & Update | Restored original M3 and M6 Cosmos images on Kiri

Updated [[M6 OrbStack to Kiri Docker Migration 2026-12-07]]: backed up PG18 /data, preserved prior M3 volume, started both pinned original images on separate persisted PG16 volumes; PostgreSQL/Gateway/Explorer checks passed.

## [2026-12-07] Query & Update | Removed unused PostgreSQL18 data

Updated [[M6 OrbStack to Kiri Docker Migration 2026-12-07]]: explicitly authorized deletion of old PG18 M3 volume and both PG18 archives; legacy Cosmos containers remain running.

## [2026-12-07] Query & Update | Neovim .env explorer visibility

Created [[M6 Neovim Snacks Explorer Environment File Visibility]]; corrected local plugin configuration and verified installed explorer filter before/after.

## [2026-12-07] Query & Update | M6 browser SSO persistent profile

Recorded isolated browser configuration, MSAL LocalStorage caching, workspace persistent profile override, and pending login/headless verification.

## [2026-12-07] Query & Update | M6 QR authentication polling

Documented observed IBM QR initiation and repeated state polling, and visible OTP/password alternatives; no authentication secrets recorded.

## [2026-12-07] Query & Update | M6 SSO successful network observation

Verified interactive login, Entra token HTTP200 and authenticated API calls; second tab reused session without QR. Restart/headless remains unverified.

## [2026-12-07] Query & Update | M6 parallel feature browser isolation

Recorded per-feature browser contexts/control sessions and authenticated-state bootstrap recommendation; backend data and origin limits remain explicit. No parallel setup implemented.

## [2026-12-07] Query & Update | OMP browser SSO profile alignment

Updated [[M6 Browser SSO Persistent Profile]] and the M6 index. Replaced workspace MCP isolated mode with the existing Codex persistent profile path. JSON/profile assertions passed; actual MCP initialization/list_pages reached a profile-lock error because another server owns the browser. No browser was stopped, no credentials exported, and no restart authentication claim made.

## [2026-12-08] Query & Update | Fix Cost Estimates Reassign after QA acceptance

Added [[M6 Cost Estimates Reassign After Accept 1572859]], its catalog entry and [[m6-cost-reassign-after-accept]]. Test-first source evidence isolates the API acceptance-only permission, missing review-stage action and persisted task-action UI gap. Local nine-file fix in four isolated worktrees retains live manager authority, replacement acceptance and evidence/history; no task migration or worker runtime change. Frontend121/API134/worker189/reference12 checks, frontend/worker builds, scoped lint, actual-module command smoke, seven native fixture-rendered scenarios and two independent reviews pass. Temporary drivers/config were removed and preview/tab closed. No commit, PR, ticket write, deployment or live SSO/provider claim.

## [2026-12-08] Query & Update | Cost notification styling follow-up 1566976

Updated [[M6 Cost Estimates Assignment Notification Actor 1566976]] and its index/memory. Confirmed prior avatar PR114539 merged; new screenshot/comment20429775 reproduces separate Cost-only CSS overrides. Published DEV PR114603,c755f66 with exactly two files/39 deletions. Actual rendered style parity fails before/passes after;11 UI behavior/layout checks, production build, HTML lint and exact screenshot upload/download bytes pass. Temporary fixture/server/tab removed. No ticket mutation, merge, deployment, CI-green or authenticated acceptance claim.

## [2026-12-08] Query & Update | Publish Reassign after Accept DEV PRs

Updated [[M6 Cost Estimates Reassign After Accept 1572859]], catalog and [[m6-cost-reassign-after-accept]]. User authorized publication. Created ready DEV frontend114610/API114608/reference114607/worker tests114609 with test-first commits and companion links. Frontend rebased onto deva7bdce73;121 checks and development build pass again. Azure exact2/3/2/2-file scopes, source heads, successful merge previews and all four PR+bug artifact relations verified. Frontend native PNG POST/download bytes match. Auto-complete off; bug remains New with zero comments. No merge, deployment, workflow reset, CI-green or SSO acceptance claim.

## [2026-12-08] Query & Update | Reopened Cost upload site lookup 1566794

Added [[M6 Cost Estimates Upload Site Lookup 1566794]], its catalog entry and [[m6-cost-upload-site-1566794]]. Read ticket/comment/screenshots, verified deployed REG settings against frontend/worker/provisioner conventions, queried exact/prefix directory aliases and REG provisioner Azure metadata/logs. No naming mismatch established; CLI site reads403 and no matching group/log records are not site-absence proof. Persistent browser awaits user SSO. No application fix, tenant/ticket write, deployment or PR; no mock-only success claim.

## [2026-12-08] Query & Update | Correct REG shared-site premise for 1566794

Updated [[M6 Cost Estimates Upload Site Lookup 1566794]], index and [[m6-cost-upload-site-1566794]] after the user recalled shared REG storage. Actual old/current Git helper execution passes and proves the fixed prj_52286-001_reg return before July10 e59eed021 versus current per-project routing; its directory group still exists. Withdrawn inference that source/provisioner agreement proves intended REG policy. Cosmos historical-link read hits private-network firewall; SharePoint REST needs interactive auth. No source, tenant, session/network config, ticket or PR changed.

## [2026-12-08] Query & Update | Deploy Reassign after Accept dev to DEV and REG

Updated [[M6 Cost Estimates Reassign After Accept 1572859]], index and [[m6-cost-reassign-after-accept]]. User authorized dev rollout. Confirmed all four PRs Completed and pinned exact dev merge revisions. Reference462785 APPLY cost-estimates completed before Functions462794/frontend462795; worker462786 also deployed. All eight DEV/REG stages succeeded and other environments were disabled/skipped. Actual source checkout/apply/upload logs, worker Running/Ready image462786, exact OneDeploy status4 prefixes and fresh public frontend200 shell headers recorded. Pipeline checks reference8559/frontend3315/worker1652pass12skip; API tests/coverage skipped, Snyk frontend26high/worker108high6critical and annotation403 remain. Direct Cosmos firewall403 and ARM HTML suffix limit readback; no SSO incident-closure claim, ticket update, reset or network/auth change. Evidence is `.audit/cost-reassign-1572859/deployment-summary.md`.

## [2026-12-08] Query & Update | Compare yesterday REG artifacts for1566794

Updated [[M6 Cost Estimates Upload Site Lookup 1566794]], catalog and [[m6-cost-upload-site-1566794]]. User confirms one REG site per project and pre-yesterday upload success. Actual artifacts/source methods from successfully deployed builds462197/462313 produce equal config and physical-upload sequences for both affected projects. Worker cleanup is delete-only. Fixture proof does not exclude wider lifecycle/auth regression. Exact failed request URL still missing; persistent browser is at SSO. No speculative routing/provisioning, application, tenant, ticket or PR changes.

## [2026-12-08] Query & Update | Investigate Cost document editing 1573065

Added [[M6 Cost Estimates Document View Mode 1573065]] and catalog entry. Ticket screenshot shows Word Editing mode; browser reaches ADB SSO. ChromeHeadless reproduces inherited Office edit/default/missing actions with3failures; isolated shared-helper action=view candidate passes111 URL/service checks. Microsoft launch-mode guidance and Graph preview permission caveat recorded. No ACL change or claim of enforced read-only security. Live Office verification awaits login; no commit, PR, deployment, ticket mutation or real-file edit.

## [2026-12-08] Query & Update | Verify authenticated document access boundary

Updated [[M6 Cost Estimates Document View Mode 1573065]] and catalog. User completed M6 SSO; live REG Word/Excel links preserve action=default. Actual original Word and candidate action=view launches both return SharePoint AccessDenied403. User confirms no SharePoint access. Distinguish read-only opening from enforced read-only file permissions; URL parameters cannot grant access or revoke existing edit rights. No document edits, ACL changes or publication.

## [2026-12-08] Query & Update | Explain SharePoint permission gap to Gladys

At the user's request, posted bug1573065 comment20431888v1 and mentioned Gladys Bautista. Independent comment readback confirms content and parsed Person mention. Explained view-mode versus original-file edit prevention, current SharePoint403 and missing permission-management identity; requested BA confirmation and site-owner/admin coordination while preserving M6 upload/new-version permissions. Updated [[M6 Cost Estimates Document View Mode 1573065]] and catalog. No ticket state/assignment, application code, ACL, PR or deployment changes in this action.

## [2026-12-08] Query & Update | Investigate Cost task From and status 1573402

Added [[M6 Cost Estimates Task Sender and Status 1573402]] and catalog entry. Read complete bug/no discussion, six screenshots, prior1570654 matrix/Gladys clarification, and two independent source traces. Authenticated REG UI plus project-only workflow reads confirm current reassigned task/instance display Review in Progress while Accept/Decline remain available. Historical raw task origins support generic From selector cause. Recommended Cost-only sender projection/name loading and pending-stage label correction, preserving audit actors and acceptance gates. Recorded existing-data reconciliation implication, old matrix conflict and FM QA Manager wording ambiguity. No application edits, permanent tests, workflow transitions, ticket writes, PR or deployment.

## [2026-12-08] Query & Update | Ask Gladys about Cost task sender/status requirements

At the user's request, posted bug1573402 comment20432286v1 and tagged Gladys Bautista. Explained current REG reassigned/pending-acceptance evidence, status conflict with1570654, proposed Submitted-for-Review-until-Accept rule, ambiguous FM QA Manager role, and all three proposed From identities. Separate readback confirms complete questions and parsed Person mention. Updated [[M6 Cost Estimates Task Sender and Status 1573402]] and catalog. Awaiting BA confirmation; no code, workflow, ticket state/assignment, PR or deployment changes.

## [2026-12-08] Query & Update | Production project country and region lookup

Added [[M6 Project Country and Region Lookup 20261208]] and catalog/memory links. User-authorized production-only GET queries resolve all154 unique project numbers from266 input occurrences through project, financing, country and region reference data.153 recognized project regions; E-049456-002 has FSM/RMI countries and missing project.regionId, recorded separately from both countries' PARD mapping. Repeated live lookup and independent CSV parsing verify coverage, geography fields, duplicates and original order. Full table and unique/original-order CSVs saved under `.audit/project-country-region-20261208/`. No production data or access-policy changes; credentials stayed in memory/stdin.

## [2026-12-08] Query & Update | Resolve Cost task status and manager-role concerns

Read Gladys bug1573402 reply20432553v1, all two comments, bug revision5 and task1570654 revision16. Gladys confirms pending Submitted for Review until new QA acceptance, including replacement after acceptance and existing pending labels, and FM QA Manager means FM Review Manager. Bug wording and manager reassignment matrix rows are corrected. Some QA-receives rows remain stale; recorded as documentation drift rather than another unresolved BA question. Updated [[M6 Cost Estimates Task Sender and Status 1573402]] and catalog. No application code, workflow data, ticket writes, PR or deployment.

## [2026-12-08] Query & Update | Summarize deduplicated production project geography

Updated [[M6 Project Country and Region Lookup 20261208]] and catalog from the saved production snapshot. Removed112 duplicate occurrences, leaving154 unique projects and31 country codes. Added region/country-group breakdown; both totals asserted154. Kept E-049456-002 as a separate missing-region multi-country group to avoid double-counting or silently assigningPARD. No fresh API call, credential use or production change.

## [2026-12-08] Query & Update | Fix Cost banners and delete feedback1570672

Created [[M6 Cost Estimates UI Feedback 1570672]], catalog/memory links and workflow documentation. Read the durable three-item task and modal screenshot rather than narrowing to the banner-only comment. Native before proof showed zero dialogs and one immediate delete command, then no completion toast. Isolated frontend DEVf993269 now reuses the house confirmation and receipt-backed success alert, with both exact banner replacements and stale-context rechecks. Removed three obsolete wording assertions rather than repinning them; all81 behavior tests remain and pass. Nine native actual-source UI checks, production build, scoped lint and formatting pass. Saved before/after evidence, exact four-file patch and four PNGs. Fixture reset/storage and execution-world observation issues were corrected only in the driver. API/identity/global-theme/navigation limits remain explicit. No commit, PR, deployment, ticket update or tenant-data mutation.

## [2026-12-08] Query & Update | Publish Cost UI DEV PR114684

Updated [[M6 Cost Estimates UI Feedback 1570672]], catalog and memory after the user's PR request. Fresh DEV stayedf993269, and working/committed deltas matched the verified four-file patch byte-for-byte. Normal commit142a56a and push produced frontend DEV114684, Active/non-draft with successful merge computation and auto-complete off. Server readback verified exact file scope, source revision, Markdown description and durable task1570672 link in both directions. All four modal/pending/success/historical PNG URLs returned byte-identical downloads. Retained81 focused tests,9 actual-source native browser checks, production build, lint and formatting without rerunning unchanged source. Initial branch/merge builds, policies, statuses and threads were empty, not CI-green or independent-review certification. No merge, deployment or tenant-data change; unrelated checkouts remain untouched.


## [2026-12-08] Query & Update | Implement confirmed Cost task sender and status1573402

Updated [[M6 Cost Estimates Task Sender and Status 1573402]], catalog and [[m6-cost-task-sender-status]]. User authorized implementation. Isolated frontend Cost-only sender/name preload and stale pending display projection, canonical pending-stage status and mirrored worker coverage preserve audit actors/acceptance gates. Test-first red frontend13/worker7, then242/191/12 checks pass. Real command smoke with canonical definition emits states rendered by actual Angular task component/table in20 cases, including manager changes and old pending labels. Actual app development build, scoped lint and independent correctness review pass; one explanatory comment removed. No API/worker production change, stored-data migration, live mutation, commit/PR/deployment. Temporary smoke scripts/entry/bundle/service/tab removed; evidence retained. Full-suite/CI/deployed acceptance remain unrun.

## [2026-12-08] Query & Update | Publish Cost sender and pending-status DEV PRs

Updated [[M6 Cost Estimates Task Sender and Status 1573402]], catalog and [[m6-cost-task-sender-status]] after user authorization. Normal test-first commits/push created ready DEV frontend114694/reference114692/worker tests114693. Frontend rebase exposed one obsolete pending-message wording assertion; deleted only that assertion and retained persistence behavior checks, then242 tests and development build pass again. Server readback verifies exact7/2/2 files, source heads, successful merge previews, all three durable bug associations and companion Markdown links; frontend PNG POST/download bytes match. No merge, auto-complete, deployment, workflow/data repair or CI-green claim. Original dirty checkouts untouched.

## [2026-12-08] Query & Update | Fix remaining DEV unit-test wording failure

User requested unit-test repair. Read frontend463014/463002 logs rather than rerunning an unmodified failure.114694 was already merged;463014 has one remaining failure in FmActivityWorkflowService because old pending-word assertion contradicts the new Processing update banner. Deleted only that assertion in a fresh dev worktree, preserving all durable cancellation/actor/fresh-view checks. Focused23/full3352pass17skip/scoped lint pass. Published one-line test-only DEV114699 at94b5ed1; exact file scope, ready/Active/dev target, successful merge preview and1573402 association verified. No matching source-branch builds at lookup time, no CI-green/merge/deploy claim. Updated [[M6 Cost Estimates Task Sender and Status 1573402]], catalog and [[m6-cost-task-sender-status]].

## [2026-12-08] Query & Update | Follow up with Eden on due-today CRA selection

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and [[m6-reassessment-clarifications]]. At the user's request, posted English HTML comment20433503v1 on1535931, tagging Maria Eden Divinaflor and explicitly requesting an answer in comments to the remaining question7. The example contrasts an item due05-Dec with one due08-Dec when hypothetical today is08-Dec-2026UTC. Propose selecting the due-today item without changing the confirmed end-of-day Not Complied rule; ask “include today” or “strictly before today”, or another explicit rule. Fresh readback verified full saved content after observed quote-entity normalization and the Eden Person mention. No original-comment edit, application change, project-data write or BA approval claim.

## [2026-12-08] Query & Update | Recover FYA viewer report loading without regenerating data

Updated [[M6 Historical Notification Read State and Retention Ticket 1565502]], catalog, memory and local launch instructions after the reported load error. Existing version7 report30799rows was present; retained4318 rejected it with400 requiring version2, despite serving current HTML. Corrected the prior recommendation after actual4317 API200 and browser report/filter rendering with50rows and zero errors. Preserved both user servers and current report; closed proof tab. Documented explicit ports, /api/report health rather than root HTML, and the no-flag dry-run generation command using scripts/.env. No source feature edit, token/live Inspect validation, report regeneration or repair. Evidence output/1565502-viewer-load-recovery-20261208.json.

## [2026-12-08] Query & Update | Implement SharePoint upload availability messages and disablement

Updated [[M6 Cost Estimates Upload Site Lookup 1566794]], catalog and [[m6-cost-upload-site-1566794]]. User supplied exact denied/pending-creation text and Graph itemNotFound / Requested site could not be found. Isolated frontend branch fix/sharepoint-upload-availability preserves routing and the existing capability probe, propagates non403 errors, centralizes classification and disables unavailable physical uploads. Cost external links and metadata-only retries remain independent; generic/APFS/agency copied-URL guards remain. Red regression1failed63passed, then321 focused and3397 full17skip pass. App build, scoped lint/style,23 native rendered checks with explicit external fixtures and independent correctness/comment reviews pass. No tenant permission/provisioning repair, live provider acceptance, commit, PR or deployment.

## [2026-12-08] Query & Update | Publish SharePoint upload availability DEV PR

Updated [[M6 Cost Estimates Upload Site Lookup 1566794]], catalog and [[m6-cost-upload-site-1566794]] after user authorization. Normal commit/push56c5612 publishes ready DEV114725 with exactly15 frontend files. Dev target matches the verified implementation base; no rebase or implementation edit was needed. Readback confirms Active/non-draft/dev target, source head, successful merge preview,35-line Markdown description, both screenshot POST/download byte matches and durable1566794 association. The bug remains Active. Existing321 focused/3397 full17skip/23 rendered/build/lint/style/review evidence is retained. No CI query or babysit, merge, auto-complete, deployment or tenant repair. Evidence `.audit/sharepoint-upload-availability/publication.json`.

## [2026-12-08] Query & Update | Fix omitted initial Cost task sender stage

Updated [[M6 Cost Estimates Task Sender and Status 1573402]], catalog and [[m6-cost-task-sender-status]]. User-reported DEV All Tasks shows Ronald/Renz for initial Cost rows. Authenticated scoped records have not-started stage and correct RF inputs. Actual deployed helper causal replay proves only draft was recognized; no missing deployment/data repair explains these rows. Local one-line shared predicate correction preserves audit/ownership/state; three regressions fail QA Reviewer versus RF before correction, then262 focused/full3400pass17skip/build/lint pass. Actual component/template/table renders correct Ezzat/Akmal names for captured DEV data in All and both My scenarios. No live data, commit, PR, ticket or deployment changes. Temporary preview files/bundle/service/tab removed, existing authenticated tabs retained. Evidence `.audit/cost-task-from-dev/verification.json`.

## [2026-12-08] Query & Update | Publish initial Cost task sender DEV PR

Updated [[M6 Cost Estimates Task Sender and Status 1573402]], catalog and [[m6-cost-task-sender-status]] after user authorization. Normal commit/pushf4dad40 creates ready DEV114742 with exactly3files,15 additions/1 deletion. Target dev matches the verified implementation base; no rebase or behavior edit was needed. Readback verifies Active/non-draft/dev target, source head, successful merge preview,29-line Markdown description, screenshot POST/download byte equality and durable1573402 association. Bug was already Resolved and remains Resolved. Existing262 focused/full3400pass17skip/build/lint/3 rendered replay evidence retained. No CI query/babysit, merge, auto-complete, deployment or live data change. Evidence `.audit/cost-task-from-dev/publication.json`.


## [2026-12-08] Query & Update | Refresh Cost production PR integration

Created [[M6 Cost Estimates Production Refresh 20261208]] and catalog link for the authorized refresh of existing frontend113624/API113623/reference113622/worker113629. Scoped completed DEV inventory; isolated production-target-aware merges retain canonical eligibility and shared MAIN infrastructure. Pre-fix independent review blocked worker receipt CAS and renamed cleanup and API typed-job statuses. Created child Tasks1573643–1573645 without changing original ticket states. Reference full8199 passes; other initial failures are recorded, no green/published claim. Fresh correction rounds preserve provider identity, first terminal receipts and transport errors. No merge, deployment or tenant mutations.

## [2026-12-08] Query & Update | Show pending warning for missing SharePoint list

Updated [[M6 Cost Estimates Upload Site Lookup 1566794]], catalog and [[m6-cost-upload-site-1566794]]. Ready DEV114744,2f0acf9, adds exactly the supplied missing-list message to existing sharePointUploadError; no new formatter/routing/permission contract. Tests-first143pass/3fail becomes147focused/3401full pass with17 skips; production build/lint and five real-dialog fixture cases pass. PR readback verifies exact3 files/source/dev/Active/non-draft/successful merge preview; settled screenshot68297-byte equality verified. No ticket write/association, merge, auto-complete, deployment, CI-green or live provisioning claim. Temporary harness source/config and owned tabs/services cleaned up.

## [2026-12-08] Query & Update | Recover stopped local frontend

Updated [[M6 Cost Estimates Requirements Review 1560863]] after the supervised local4200 process exited143 and the port had no listener. Restored the existing npm start command on127.0.0.1:4200 using persistent service `ce-local4200-restored-20261208`. Angular bundle generation passed and localhost root/main.js returned HTTP200. No code/config changes, browser/SSO restart, workflow mutation or pipeline rerun; authenticated behavior remains unverified by this recovery.

## [2026-12-08] Query & Update | Remove Cost document URL info tooltip

Updated [[M6 Cost Estimates UI Feedback 1570672]], catalog and [[m6-cost-ui-feedback-1570672]] for the separate screenshot request. Ready DEV114745,7ec2a1e, removes only the Cost URL placeholder that generated its info icon/tooltip. Required label, helper text and URL Save gates remain; empty-field placeholder also disappears. Real Add/Edit dialog fixture rendering verifies absence, required document type and six URL cases, plus empty-edit gating. Application development build/lint pass after rebase onto45a86801. Server readback confirms exactly1file/1deletion, source/dev/Active/non-draft/successful merge computation,29-line Markdown and screenshot byte equality. Temporary preview entry/config/bundle removed and owned browser/service closed. No unrelated ticket association, new UI unit test/full-suite rerun, CI query, merge, deployment or tenant save/upload. Evidence `.audit/cost-document-url-tooltip/publication.json`.


## [2026-12-08] Query & Update | Verify frozen Cost production refresh

Updated [[M6 Cost Estimates Production Refresh 20261208]] and [[m6-cost-production-refresh]]. Final approved frontend scope includes114742/114744/114745 and a necessary one-line house-input accessible-name binding. Final FE2641pass/24skip/production build/AOT/scoped lint; native9deletion+7availability+6URL cases, named URL and no tooltip. API424focused/135final transport pass,18nativeHTTP checks after canonical fixture correction; full3759pass/21skip/1knownRedis timeout. Worker1554pass/7skip,233focused/build,104post-cleanup,0lint errors/23warnings; real local Temporal recovery/serialization/QA flow, generated163event replay and real SDK conditional-body proof pass. Reference8199pass. Independent gates PASS, six comments removed, no fake replay annotation. User was informed of unauthorized creation1573643–1573645; no further ticket writes, including relations, will occur. Existing PR links remain. No merge/deploy/live-provider acceptance.

## [2026-12-08] Query & Update | Publish Cost production PR refresh

Updated [[M6 Cost Estimates Production Refresh 20261208]], catalog and [[m6-cost-production-refresh]]. Normal commits/pushes update existing113624/113623/113622/113629, heads16372c515/fc56ed68/8dc80e6/f4457c8. Server readback verifies original prd/prd/prd/main targets and unchanged production bases, Active/non-draft, successful merge computation, no auto-complete and exact60/59/19/47-file feature-only scopes. Four22–28-line briefings and seven PR attachments match readback bytes; JSON verification uses supported TXT attachment format. Original1560863/1563393 associations remain on both surfaces; no further ticket writes. Final verification/native proof and preserved rollout/baseline limits are in each PR. No force push, new PR, merge, deployment, data repair or CI-green claim.

## [2026-12-09] Query & Update | Close FM Reassessment include-today concern

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog, [[m6-reassessment-clarifications]], [[m6-reassessment-utc]] and memory index. Fresh ADO read finds Eden20439518v1 confirming “Please include today”; the user acknowledged agreement. Updated existing20433503 tov3 with one Quarterly action and Q1–Q4 monitoring items, hypothetical30-Jun selecting Q2 due today rather than Q1, and overdue only from01-Jul00:00UTC if still outstanding. The comment records Eden's answer rather than reopening the question. Readback verified full saved content after observed HTML quote escaping and the Person mention. Removed stale pending status from current memories. No additional question, application change, project-data write or implementation-complete claim.

## [2026-12-09] Query & Update | Implement confirmed FM Reassessment updates

Updated [[M6 FM Reassessment Revamp Ticket 1535931]], catalog and [[m6-reassessment-clarifications]] for1535931/1563212/1563397/1563424. Four isolated writers and review fixes integrated on one named branch per repository. One UTC selected-PAP state, seven CRA columns, source-specific creation validation, FMAP overdue edits and owned Accept soft deletion with preserved audit are implemented. FE3471pass/build, reference8567pass, actual Core loopback smoke and native authenticated viewer/filter/navigation/scroll proof recorded. Backend4175pass/18skip/one known unchanged-dev Cosmos URL import failure. Removed unrequested generation-journal prototype after review; track GEN-BASELINE-01 instead of claiming retry convergence. No README, worker, production data, deployment or role bypass. PR publication remains pending at this entry.

## [2026-12-09] Query & Update | Publish shared ref-doc guard scope fix

Added [[M6 Shared Ref Doc Guard Scope]], [[m6-shared-ref-doc-guard-scope]] and their index links. Functions DEV[114994](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114994), head cb29674, follows failing regression commit e24d2d0. Fresh ADO readback verifies Active/non-draft/dev, exactly three files and successful merge computation; auto-complete off. Monitoring capability validation now depends on current/next APFS/AEFS links rather than all shared ref-doc writes. Unlinked CRUD retains conditional transactions and account-default lookup. Focused186/full4189 pass with18 existing skips, scoped lint/syntax and independent invariant review pass. Parent reran actual core HTTP/SDK proof against a disposable Strong emulator and Eventual substitute, including a forced-Session negative control. Unsupported-account proof is substituted, not live Azure. No merge, deployment or tenant data writes.

## [2026-12-09] Query & Update | Require knowledge commits and pushes with personal email

Saved the user's convention in [[knowledge-base-session-commits]] and the global memory index. Commit session-owned knowledge changes and push before ending each session. Use `Hoang Nguyen <xuanhoang30071999@gmail.com>` for both author and committer. This supersedes the earlier commit-only rule and temporary M6 email fallback. Do not include unrelated vault edits, force-push, rewrite shared history or change Git configuration.

## [2026-12-09] Query & Update | Record authorized Obsidian main destination

The user selected `https://github.com/hoangnx30/obsidian`, branch `main`. Its existing history contains the complete vault with knowledge files under `Knowledge Base/`. Local bootstrap history is independent, so publish only session-owned notes and index/log additions from a checkout based on remote main. Preserve existing remote notes and unrelated local memory edits. Inspect tree paths with `git ls-tree --full-tree` when running from a subdirectory. Verify the remote main commit after a normal, non-forced push.

## [2026-12-10] Query & Update | Publish isolated ref-doc production backport

Updated [[M6 Shared Ref Doc Guard Scope]], catalog and [[m6-shared-ref-doc-guard-scope]]. DEV114994 is Completed/0ac96e19. Published PRD[115025](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115025),head1141b6df on fix/ref-doc-monitoring-guard-scope-prd from prde864e010. Clean regression/fix cherry-picks preserve exactly three files, not a dev merge. Readback verifies Active/non-draft/prd,head and successful merge computation;auto-complete off. Locked production dependencies0.0.21/4.5.1,170focused/lint/syntax/independent review and parent-rerun production HTTP/SDK native smoke pass. Full3573pass/21skip/one Redis timeout; untouched prd reproduces it. Eventual rejection is substituted; native emulator is Strong. No test weakening,tenant writes,PRD merge or deployment.

## [2026-12-10] Query & Update | Synchronize PRD into DEV without production writes

Added [[M6 PRD to DEV Synchronization 2026-12-10]]. Created frontend115035, Functions115036 and reference115032 from isolated integration branches. All Active/non-draft/dev with successful merge computation and autocomplete off. Superseded direct conflicted frontend115028. Worker PRD is already an ancestor of DEV. Frontend3,477/backend4,206/reference8,567 tests pass; production build/Angular lint, changed-backend lint and native Redis/audit/definition smoke pass. Global backend lint errors outside scope and SSO/live-provider/CI limits remain explicit. No PR completion, deployment or production writes.

## [2026-12-10] Query & Update | Fix Overview reassessment agency ratings

Added [[M6 Overview Reassessment Agency Ratings 1571515]] and its catalog link. DEV PR115038 corrects Administration agency entity/six-pillar sources, preserves Processing and excludes drafts. Regression precedes source fix; four-file scope includes one stale banner-wording assertion deletion. Full3357pass/17skip, final37focused, production build/scoped lint and actual-component Chrome rendering pass. Synthetic-input screenshot is in the PR. Live tenant acceptance remains SSO-blocked; no merge/deploy/data repair.

## [2026-12-10] Query & Update | Verify production Overview publication schema

Updated [[M6 Overview Reassessment Agency Ratings 1571515]] after authentication completed. Live sample E-045371-007 reproduces seven No Data values; Reassessment publishes entity Moderate, Internal Controls Substantial and five Low pillars. Production stores pillars in control-risk, unlike DEV's agency.categoryAssessments. Published separate PRD115044, head8fc0b944, exact3files/Active/non-draft/successful merge computation; DEV115038 links and warns against direct backport. PRD2407pass/24skip, six regressions, build/lint and real-payload local rendering pass. No migration, repair, merge or deployment.

## [2026-12-10] Query & Update | Limit Overview rating fix to production

The user confirmed PRD-only scope because DEV is revamping its schema. Abandoned DEV115038; PRD115044 remains Active at8fc0b944 with unchanged application code. Recorded Processing's original-FMA top-level agency.controlRiskRating/control-risk.riskRating mapping, including No Data for missing ratings and no published-only guarantee. Existing recorded Processing regression passes; no new code, merge or deployment.

## [2026-12-10] Query & Update | Diagnose FIX reassessment reporting-year leakage

Updated [[M6 Overview Reassessment Agency Ratings 1571515]] with FIX-YEAR-LEAK-01. Authenticated E-054293-001 selects2026 but Show All includes a2027 Planning/Substantial publication alongside2026 Internal Controls/Moderate. Turning Show All off restores year eq2026 and Planning No Data; Overview already matches the correct year boundary. Source traces the dropped year filter and yearless agency/category map. Edit/confirm wrong-year targeting is a source-derived risk, not exercised. Read-only browser/API investigation; original filter restored, no application/ticket/PR changes or record-edit actions attempted.

## [2026-12-10] Query & Update | Correct PRD Reassessment annual ratings

Updated [[M6 Overview Reassessment Agency Ratings 1571515]] with [PRD115137](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/115137), head dcf329bd4b0032091a49d944adb77427820be520. Annual rating/verification/write selectors now use project and reporting year while raw actions/audit retain Show All scope. Recorded pre-dedup control availability, loaded-context guards, captured creation year and invalidation after discarded saves. All13 annual regressions and2,418 full tests pass with24 existing skips; build/lint pass with existing warnings. Native actual-parent replay proves correct2026 badges, local edit/Confirm isolation and dedupe controls; compiled delayed-source creation retains2026 after navigation to2025. Separate unchanged agency-create race recorded as source-derived risk. Updated Overview115044 to Completed. No ticket writes, tenant repair, merge or deployment.

## [2026-12-11] Query & Update | Recheck monitoring item preservation

Updated [[M6 Monitoring Cleanup Preserve Item Option]] and its catalog entry. Fetched PRD4279d911 and confirmed local e2e action/adapter plus cleanup helper/constants match PRD. Eight isolated actual-source checks cover APFS/AEFS checked, unchecked, absent and invalid-string flags. Checked retains monitoring identity/audit and resets submission fields; unchecked or absent deletes; string true returns400. No checked-mode deletion reproduced. No application edits or live mutations.

## [2026-12-11] Query & Update | Capture actual monitoring Keep request

User selected unauthenticated local capture. Actual browser form, running e2e-app5173 and temporary capture-only API7071 produced cleanApfsMonitoringItem JSON with boolean keepMonitoringItems=true. Receiver returns409 and executes no cleanup. Exact captured body replayed through PRD4279d911 source retains the sample with response200. Sanitized session evidence saved; receiver stopped and owned tab closed.

## [2026-12-11] Query & Update | Reproduce Keep monitoring cache disappearance

Recorded MON-KEEP-CACHE-01 in [[M6 Monitoring Cleanup Preserve Item Option]]. Actual PRD cleanup unconditionally HDELs retained monitoring IDs; collection fallback trusts nonempty Redis hashes. APFS/AEFS scenarios against disposable Redis7.4.12 prove Cosmos retains M1/M2 while list returns only M2 with zero Cosmos reads; direct-ID fallback/backfill restores M1. Earlier cleanup-only proof missed the read path. Disposable container removed; no production probe.

## [2026-12-11] Query & Update | Fix Keep monitoring cache visibility locally

Keep publishes persisted reset records; only Delete HDELs monitoring. Accepted reviewer cold-cache finding led to opt-in atomic existing-hash publication in shared setCacheSafe; default callers unchanged. Warm/cold failing-before regressions now pass48focused checks.8real Redis scenarios plus multi-record publication, scoped lint and syntax pass. Original-workspace full coverage run has4,145pass/18skip but patchData import Invalid URL and global coverage gates fail. README updated; temporary containers removed.

## [2026-12-11] Query & Update | Publish monitoring Keep cache fix to DEV

Published [[M6 Monitoring Cleanup Preserve Item Option]] as Active/non-draft [DEV115228](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115228), head7ea9f727 on fix/monitoring-keep-cache-20261211 from latest DEV50f071ae. ADO readback confirms dev target and exact four-file scope; no auto-complete. Locked target dependencies/common-api-ts0.0.21 installed;48focused checks/lint pass, full4,192pass/18skip/17source-rule failures plus patchData import failure and coverage below thresholds. Updated durable memory from invalidation to atomic existing-hash refresh. No merge/deploy/data repair; original workspace retained.

## [2026-12-11] Query & Update | Publish production monitoring Keep cache backport

Updated [[M6 Monitoring Cleanup Preserve Item Option]] with observed DEV115228 completion171f77ce and Active/non-draft [PRD115235](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115235). Isolated fix-only branch from PRD4279d911, head22e36b14; fresh readback confirms prd target, four files, successful merge preview and no auto-complete.48focused checks/lint pass with locked PRD dependencies; full3,579pass/21skip/1Redis-readiness timeout and coverage below thresholds. No expectations/threshold changes, PRD merge/deploy or data/cache repair.

## [2026-12-11] Query & Update | Publish e2e Cosmos data export into DEV PR

Added [[M6 E2E Cosmos Data Export]], catalog entry, and durable memory. Active/non-draft [DEV115239](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115239), head9afd8d6b, targets dev with exactly four e2e-app files. Reuses migration/get-data and selected-environment server-side keys; downloads raw JSON including metadata. All50logic tests, typecheck/build and actual built-app fixture browser downloads passed. Verified screenshot attachment bytes. Existing Node/envFile warnings disclosed. No live tenant export, SSO acceptance, merge, deployment, or data mutation; original checkout changes preserved.

## [2026-12-11] Query & Update | Correct export with backend Utils operation

Updated [[M6 E2E Cosmos Data Export]] and durable memory after the user rejected the React-only implementation. Added POST utils/get-data with developer authorization, scope validation and raw SDK reads; moved the export caller to its Utils function key. Existing DEV115239 now has head449c2aa and six files, confirmed by readback. New handler regression failed before;150Utils handler tests,50app tests, scoped lint/format and typecheck/build pass. Actual handler, real Cosmos SDK and disposable emulator verified browser JSON downloads including generated metadata, empty/selected/missing containers,400/401/403 and unchanged source documents. Screenshot attachment bytes verified; emulator and smoke services stopped. No tenant export, full Functions-host run, merge or deployment.
