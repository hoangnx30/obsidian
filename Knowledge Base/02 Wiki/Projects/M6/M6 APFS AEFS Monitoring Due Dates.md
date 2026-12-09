# M6 APFS AEFS Monitoring Due Dates

## Summary

Azure work items 1475704 and 1475856 exposed two related APFS due-date concerns: the APFS submission due date for month-end fiscal years, and the downstream Task Monitoring due dates shown on APFS task rows.

## Current Task Logic

The APFS task due-date matrix from the APFS notification CSV maps to the Temporal worker as follows:

- Reminder Letter Review: [[M6 Project Workflows]] starts APFS with `submissionDueDate - 3 months - 1 week` in `sovops-m6-default/src/utils/apfs-due-date.ts`.
- Reminder Sent to EA/IA: `submissionDueDate - 3 months`.
- Documents Upload: `submissionDueDate`.
- Follow-up Letter Review / Sent: spawned from overdue Documents Upload. APFS starts at `submissionDueDate + 2 weeks`, then reset rules move it to `+2 months + 3 weeks` / `+3 months`, and later `+5 months + 3 weeks` / `+6 months`.
- Audited Financial Statements Review: `actualSubmissionDate + 8 weeks`.
- Audit Letter Review / Sent and Deferment response tasks: calculated from the action completion time via `nowInSeconds()`, matching “after completion/approval/upload” semantics even though some local variables are named `actualSubmissionDate`.

## Root Cause for Month-End Submission Due Date

The APFS submission due date is upstream of task due dates. Work item 1475704 states that FY end Dec-31 should produce APFS due Jun-30, but the app shows Jul-1.

The likely root cause is month arithmetic when creating monitoring records:

- `sovops-m6-default/src/activities/fa-monitoring-creation.ts` uses `Date#setMonth(+6)` in `calculateDueDate`.
- `m6-functions/src/utils/monitoringDates.js` also uses `Date#setMonth(monthsAfterFiscalYearEnd)` for non-12-month offsets.

For local calendar dates, `Dec 31 + 6 months` rolls to `Jul 1`. Once that monitoring `dueDate` is persisted, all APFS task dates derived from `submissionDueDate` shift by one day.

## Implication

The task formulas are mostly aligned with the APFS CSV. The fix should focus on monitoring-record due-date calculation so APFS month-end fiscal years preserve end-of-month behavior, then regenerate or patch affected `core:apfs-monitoring.dueDate` rows and related workflow task due dates if already created.

## Links

- [[M6 Project Workflows]]
- [[M6 Migrated Project Workflow Bootstrap Plan]]
- [[M6 APFS AEFS Follow-up Notification Dedupe]]

## Implementation Update - 2026-08-23

The month-end fix was implemented in both APFS monitoring creation paths:

- sovops-m6-default/src/activities/fa-monitoring-creation.ts now adds six months with a clamped month helper, so Dec-31 fiscal year end produces Jun-30 rather than Jul-1. Regression coverage was added in src/__tests__/activities/fa-monitoring-creation.test.ts.
- m6-functions/src/utils/monitoringDates.js now uses the same clamped month behavior for non-12-month monitoring offsets. Regression coverage was added in __test__/utils/monitoringDates.test.js, and __test__/services/m3ProjectDataService.test.js expectations were updated from the old roll-over behavior.

PRs into prd:

- sovops-m6-default PR 98909.
- m6-functions PR 98910.

## Implementation Update - 2026-08-24

Live diagnosis on project `10008478-001`, APFS monitoring `bf67d661-e3a5-416f-ae43-c38188917d27`, confirmed that the `Audited Financial Statements Review` complete action calculated `Audit Letter Review` due date as `2026-09-06`, correctly two weeks after `2026-08-23`. The persisted `audit-letter-review` task later displayed `2026-08-30` because `WorkflowService.applyTaskResponse()` merged the `audit-letter-review.complete` response inputs back into the completed task snapshot; that response carried the next `send-audit-letter` due date, one week after audit-letter completion.

The worker fix keeps `complete` response `dueDate` available for next-task creation and audit trail, but preserves the completed task's existing `from.inputs.dueDate` snapshot. Regression coverage in `sovops-m6-default/src/__tests__/services/workflow-service.test.ts` asserts that a completed task keeps its own due date while the newly-created next task receives the forwarded due date.

The same completed-task snapshot bug also affects `Reminder Letter Review`: when that task completes, the APFS handler carries the next `Send Reminder Letter` due date (`submissionDueDate - 3 months`) in response inputs, which must not overwrite the completed review task's own `submissionDueDate - 3 months - 1 week` snapshot. APFS due-date parsing no longer applies a separate business timezone conversion; date-only strings, timestamps, and `Date` values are normalized with the host process timezone. On the current host, the persisted timestamp `2027-06-29T16:00:00Z` is local `2027-06-30`, so `Reminder Letter Review` calculates to `2027-03-23`.

## Diagnosis Update - 2026-08-28

Diagnosis for project `E-056140-001` found that the deployed `fm-setup/apfs-monitoring` tab does not filter APFS monitoring rows by year in the Angular service. The tab loads `core:apfs-monitoring` with `projectNumber eq '<projectNumber>'`, then groups rows by agency and `fiscalYearEnded`. Therefore a missing 2026 row on that page points to data creation or agency/setup eligibility, not a frontend year filter.

APFS monitoring rows are created by [[M6 Project Workflows|Financial Accounting, Reporting and Auditing Setup]] / `createApfsAefsMonitoring` from `core:financial-accounting` rows where `apfsRequired === true`, for each year from project effectivity year through closing year. The daily APFS/AEFS new-year timer only starts workflows for existing current-year monitoring rows; it does not create missing `core:apfs-monitoring` rows.

Follow-up browser/API inspection after login showed that `E-056140-001` currently has two APFS-required financial-accounting rows and twelve APFS monitoring rows: two agencies for each fiscal year `2026` through `2031`. The project also has two APFS workflow instances in progress, each linked via `context.inputs.apfsMonitoringId` to one of the fiscal-year `2026` monitoring rows. This state was reached after manually resetting the project setup workflow, so it should be read as confirmation that the setup completion path can create the rows, not proof that annual/backfill automation already covers existing projects.

The APFS/AEFS annual new-year job had an inverted duplicate guard: it skipped records when no workflow instance existed and attempted to start records when an instance already existed. The fixed behavior is to start workflows for current-year monitoring rows with no linked workflow instance and skip rows that already have one. This still does not create missing monitoring rows; missing-row backfill remains separate from workflow-start backfill.

Implementation update on 2026-08-30: the APFS/AEFS annual new-year workflow-start job now gates each monitoring row by live project state before resolving FM/PTL actors or calling Temporal. It starts workflows only when the related project is `Administration / Active` (or the coded M3 values `stage:administration / status:active`) and returns `project-not-administration-active` for other project states. This keeps annual APFS/AEFS workflow creation aligned with the Administration monitoring lifecycle.

The Temporal setup-completion creation path now treats workflow-start candidates as all APFS/AEFS monitoring records with `fiscalYearEnded >= currentYear`, not only records whose fiscal year equals the current year. If a project already has future records such as `2027` and `2028` but is missing current-year `2026`, the activity creates the missing `2026` row, preserves the existing future rows, and returns `2026`, `2027`, and `2028` so the parent `createApfsAefsMonitoring` workflow starts children for all three. Historical rows before the current year may still be backfilled when missing, but they are not returned as workflow-start candidates.

## `createFaMonitoringRecords` execution walkthrough - 2026-09-06

`createFaMonitoringRecords` first resolves the project effectivity date and the Loan Closed milestone. It returns empty APFS/AEFS result arrays if either boundary is absent. Otherwise it identifies migrated projects, derives the inclusive effectivity-year-to-closing-year range, and processes APFS and AEFS in parallel.

For each type, the activity filters `core:financial-accounting` by `apfsRequired === true` or `aefsRequired === true`. Missing agency fiscal-year ends fall back through M3 agency-partner -> master business-entity -> reference country `fiscal_year`; an unresolved or invalid value throws non-retryable `MissingFiscalYearEnd`. Existing monitoring is keyed by `agencyId:projectNumber:fiscalYearEnded`. Every agency/year in the inclusive range gets a due date (fiscal-year end plus six months for APFS or twelve months for AEFS, with month-end clamping); missing rows and rows with stale due dates are bulk-upserted and the returned records are written to the matching Redis hash.

The committed rule selects current and future monitoring (`fiscalYearEnded >= currentYear`) as child-workflow start candidates and excludes historical years. Candidates are sorted by year, agency, then id. AEFS plans carry only the monitoring id. Normal APFS starts at `reminder-letter-review`; migrated APFS due on or before 2026-08-22 23:59:59 UTC starts at `documents-upload` and suppresses the `apfs-follow-up` overdue spawn.

On 2026-09-06 the local worker checkout contained uncommitted changes that diverged from that rule: newly upserted rows were selected only for the exact current year, while every existing row was selected regardless of year. The focused activity suite then failed 5 of 14 tests because newly created future-year IDs were omitted. Treat that checkout state as work in progress, not the canonical behavior described above.

## Live REG Diagnosis - 2026-09-10

Work item `1475856` was reproduced on REG for project `1005480-000`, APFS monitoring `e76c8719-2040-4181-b519-5884c8708ae7`. The authoritative Submission Details due date is `30-Sep-2027`, and the first two task dates correctly derive from it (`23-Jun-2027` for Reminder Letter Review and `30-Jun-2027` for Reminder Sent to EA/IA). The completed Documents Upload task incorrectly displays `24-Sep-2026`.

The wrong value is not a submission-date arithmetic result. It equals two weeks after the `10-Sep-2026` review completion date and is also the displayed Audit Letter Review due date. The data flow therefore copied a later-stage deadline into the completed Documents Upload task snapshot.

The underlying design hazard is that `from.inputs.dueDate` has two responsibilities: it is displayed as the current/completed task's historical deadline, and it transports a newly calculated deadline into the next stage. `apfs.ts` deliberately replaces `dueDate` while preparing later tasks, while `WorkflowService.responseToTask()` merges response inputs back into the source task. Angular then renders `task.dueDate ?? task.from.inputs.dueDate`, so a contaminated persisted task is displayed without client-side recalculation.

Current worker source contains a guard that preserves a completed task's existing input date when a `complete` reply carries the next task date. The focused `workflow-service.test.ts` regression test passes, and REG pipeline `407124-20260903-01` reports a successful REG deployment of a commit containing that guard. However, the live workflow completed on `10-Sep-2026` still exhibits the contamination. This means the remaining defect is in an uncovered end-to-end transition path or live task mutation, not in the current pure due-date utility. The existing unit test covers a single direct completion but not the asynchronous Documents Upload -> Audit Genie -> review chain and does not assert every completed row remains immutable through later transitions.

The durable fix seam is to stop overloading the generic `dueDate`: preserve an immutable source-task due date, pass the next task date under a stage-specific input (or explicit `nextTaskDueDate`), and add an integration test that runs the complete APFS task chain and asserts all previously completed task dates after each transition. Existing contaminated workflow-task records require data repair or workflow reset because a deployment does not rewrite them.

## Durable Implementation - 2026-09-10

The worker now separates the two responsibilities. APFS completion handlers put calculated downstream deadlines in `nextTaskDueDate` while retaining the source task's own `dueDate`. `WorkflowService.applyTaskResponse()` builds a transition-only context that maps `nextTaskDueDate` to the new stage's `dueDate`, removes the transition field before persisting task inputs, and preserves both root and `from.inputs` due-date snapshots on the completed source task. Legacy completion payloads that still use `dueDate` remain supported.

Because APFS is already deployed, the workflow change is guarded by Temporal patch marker `apfs-next-task-due-date-v1`. Histories without the marker retain the legacy activity payload during replay, while new executions use the separated contract. Unit coverage verifies both marker branches, the Documents Upload transition, source-task immutability, next-task assignment, and removal of the transient field from persisted task inputs.

Validation completed in `sovops-m6-default`: all 942 runnable tests passed (107 suites passed, 2 skipped), the TypeScript build passed, and targeted lint completed with no errors. Existing lint warnings are outside this change. No live task data was repaired; affected records still require a targeted repair or workflow reset.

The implementation was committed as `d7b195a6` on `fix/1475856-apfs-task-due-date` and opened against `dev` as Azure DevOps PR `102102`, linked to work item `1475856`.

### PR 102102 impact review

The generic engine behavior is opt-in: `WorkflowService` changes behavior only when an input explicitly contains `nextTaskDueDate`, and repository-wide search shows APFS is currently the only producer. Other definition-driven workflows, Azure Functions endpoints, workflow definitions, and Angular consumers continue using the legacy `dueDate` contract unchanged.

Within APFS, the intentional effect covers the seven completion transitions that calculate a downstream deadline: Reminder Letter Review, Reminder Sent, Documents Upload, Audited Financial Statements Review, Audit Letter Review, Deferment Approval, and Response Letter Review. Submit, return, resubmission, follow-up spawn/reset, assignment, and document-processing status actions are unchanged. Notification templates do not interpolate these task due-date fields; APFS notification context resolves the authoritative submission deadline from the monitoring record, so notification content and recipients are unaffected.

Temporal replay risk is contained by patch marker `apfs-next-task-due-date-v1`: old event histories retain the legacy activity input during replay, while new transitions use the separated field. The remaining operational boundary is persisted data: the fix prevents future contamination but does not repair previously corrupted task rows.

## Corrected live diagnosis and follow-up - 2026-09-10

REG project `10015120-000`, APFS monitoring `188a1a6f-43c9-4aca-bca6-35533be39b41`, disproved the assumption that PR `102102` fully fixed new transitions. Its Documents Upload task updated at `10-Sep-2026 14:12:04`, after REG worker image `410816-20260910-01` became the sole active healthy revision at about `12:09`, but still changed to `24-Sep-2026`. The next Audited Financial Statements Review task correctly received `05-Nov-2026`.

The exact missing write path is Angular `ApfsStrategy.buildDocumentsUploadResponse()`: it added `dueDate = now + 2 weeks` to both normal and deferment Complete Upload payloads. The visible action is `complete-apfs`, while PR `102102` protected next-stage routing at the later hidden `complete` action. Therefore the client value contaminated the source task before the new worker guard ran; the guard then correctly preserved an already-wrong snapshot.

The corrective implementation spans two repositories:

- Angular PR `102176` removes the client-computed due date and asserts that neither normal nor deferment upload payloads contain it.
- Worker PR `102175` strips client `dueDate` from Documents Upload actions for compatibility with already-deployed frontends, calculates the next deadline from the actual next stage, and uses `deferment-request-approval` rather than `audited-financial-statements-review` for deferment uploads.

Worker PR `102175` uses Temporal marker `apfs-documents-upload-due-date-v2`. Its fallback preserves both the post-PR-102102 payload and the legacy deferment activity sequence during replay; new histories sanitize the input and use the corrected stage calculation. The worker must deploy before or together with Angular PR `102176`. Existing contaminated records, including the two reproduced REG records, still require reset or targeted repair.

Corrective validation: Angular focused strategy tests passed `6/6` and the production build passed. The worker passed 941 tests across 107 runnable suites (6 tests and 2 suites skipped), focused workflow/service tests passed `79/79`, and the TypeScript build passed.

## Post-revert focused verification

After PR `102102` was reverted on worker `dev` by PR `102222`, focused source tracing confirmed the date calculator is not the failing component. APFS workflow initialization calls `calculateApfsTaskDueDate` with stage `documents-upload` and the monitoring record's submission due date; the utility returns that date unchanged.

The overwrite chain is: Angular `ApfsStrategy.buildDocumentsUploadResponse()` adds `dueDate = now + 2 weeks`; the `complete-apfs` handler copies that input unchanged; `WorkflowService.responseToTask()` merges all response inputs over the persisted `task.from.inputs`; its preservation guard applies only to action `complete`, not `complete-apfs`; the updated task is then upserted. Task Monitoring renders `task.dueDate ?? task.from.inputs.dueDate`, exposing the overwritten two-week value. Therefore `workflow-service.ts` is the generic persistence point, but the incorrect value originates in the Angular upload payload and passes through the APFS handler unsanitized.

Git history explains why the overwrite exists. The generic task-input merge was intentional: workflow action responses update routing actors and other context that later stages and action notifications need, so response fields were designed to win over the prior `task.from.inputs`. The two-week Angular value was introduced separately in commit `afcb33857` (`update for response letter data`) alongside deferment response-letter deadline changes. It was later retained inside the shared normal/deferment Documents Upload response builder by refactor `b4c7b94e2`. No contract distinguished current-task metadata from next-stage inputs, so a deferment-oriented downstream date leaked into normal `complete-apfs` and was treated as an update to the current task. The later `complete`-only preservation guard recognized the general collision but did not cover the earlier `complete-apfs` action.

The focused post-revert design is to keep the generic input merge but make task due dates immutable across stage transitions. `baseCtx` may retain the calculated downstream `dueDate` so `resolveStageTasks` passes it to the new task, while `responseToTask` must preserve the source task's existing input due date whenever `actionSpec.next` is present. Normal `complete-apfs` has no `next`, so its client due date must be removed in Angular and defensively stripped in the APFS handler. Deferment should calculate `deferment-request-approval` due date in `apfs.ts`, parallel to the normal APFS calculation for `audited-financial-statements-review`. The `documents-upload.complete-deferment.setDueDateTo` definition rule must also be removed or changed because it separately assigns the downstream date to the source task's root `task.dueDate`. Any deployed workflow-code change requires a Temporal patch marker and legacy replay branch.

## Local post-revert implementation

The locally reviewed implementation keeps the existing `dueDate` transport contract rather than reintroducing `nextTaskDueDate`. Angular no longer adds `now + 2 weeks` to Documents Upload responses. APFS workflow handlers defensively remove client due date under Temporal patch `apfs-documents-upload-due-date-v2`; normal uploads calculate Audited Financial Statements Review due date, while deferment uploads calculate Deferment Request Approval due date. The patch fallback retains the old payload and deferment activity sequence for replay.

`WorkflowService.responseToTask()` now treats a response due date on any stage-changing action (`actionSpec.next`) as next-task context: `baseCtx` still supplies it to task creation, but both root `task.dueDate` and `task.from.inputs.dueDate` on the source task are restored to their prior snapshots. This also neutralizes `complete-deferment.setDueDateTo` without requiring a reference-definition change.

`setDueDateTo` is an action-level current-task mutation, not a next-task assignment. `responseToTask()` interpolates the configured expression against the merged action context and writes the numeric result directly to root `task.dueDate`. It is useful on non-transition actions such as `submit` when the current task's root due date must be populated or refreshed from `from.inputs`. On actions with `next`, however, the merged context may already contain the downstream due date; applying `setDueDateTo` would copy that date onto the completed source task. The local source-snapshot restoration therefore keeps `setDueDateTo` effective for non-transition actions while neutralizing it when the due date is being transported to a new stage.

Removing every APFS `setDueDateTo` is not fully backward-safe. Dedicated APFS reminders and generic daily due/overdue jobs primarily query `task.from.inputs.dueDate`, but Task Monitoring prefers root `task.dueDate` before falling back to inputs. For new tasks, removing all four rules can work only if root due dates are initialized at stage creation or the display contract changes. Existing deferment tasks may already have a root due date; removing the non-transition `deferment-request-approval.submit` update could leave that root stale while inputs change, and the UI would continue showing the stale root. The low-risk cleanup is to remove or neutralize `setDueDateTo` only on actions with `next` (`documents-upload.complete-deferment`, `deferment-request-approval.complete`, and `response-letter-review.complete`) while retaining it on `deferment-request-approval.submit`, or otherwise migrate all deferment stages to stage-level due-date assignment with an existing-task repair plan.

## Unified server-side deferment due dates

The final local design supersedes the partial-removal option above. All four APFS `setDueDateTo` definition entries and the engine's special interpolation hook were removed. Every deferment deadline is now calculated by the worker through `calculateApfsTaskDueDate`: Documents Upload -> Deferment Request Approval is two weeks; Deferment Approval submit updates the same approval task to one week; approval completion -> Response Letter Review is two weeks; response-review completion -> Response Letter Sent is one week. The Angular strategy no longer calculates any of these deadlines and its now-unused week-offset helper was removed.

`WorkflowService.responseToTask()` now owns the storage distinction generically. When an action has `next`, the response due date remains available in `baseCtx` for new-task creation but both due-date fields on the source task remain unchanged. When an action has no `next`, a response due date updates both root `task.dueDate` and `task.from.inputs.dueDate`, which supports the reviewer deadline change on Deferment Approval submit without `setDueDateTo`. Temporal patches protect the new Documents Upload and Deferment Approval submit handlers while retaining legacy replay behavior.

Final local validation: Angular strategy tests `8/8`, Angular production build, worker focused tests `87/87`, worker full suite `944` tests across 107 runnable suites (6 tests and 2 suites skipped), worker build, valid APFS definition JSON with no remaining `setDueDateTo`, and targeted ESLint with no errors. Changes remain uncommitted for review.

The unified design was subsequently split into three active PRs against `dev`, all linked to work item `1475856` and reporting no merge conflict: worker PR `102239` (commit `20b8984`), Angular PR `102240` (commit `cd5012af`), and reference-definition PR `102241` (commit `e4c2735`). Recommended rollout order is worker first, then definition and frontend together or afterward. The user's unrelated local Angular `environment.development.ts` change remains outside the commit and PR.

## DEV AEFS FY2025 timeliness diagnosis - 2026-10-05

Read-only browser inspection of project `E-054364-001` showed the migrated AEFS FY2025 row with due date `31-Mar-2026`, actual submission date `21-May-2026`, and `1.7` months delayed. The monitoring table therefore displays `Late (<=6 months)` by design.

The list uses the shared APFS/AEFS monitoring helpers in `m6/src/app/shared/utils/ppr-monitoring.utils.ts`: a submission is on time only when the actual date is on or before the due date; later submissions are grouped as `Late (<=6 months)` or `Late (>6 months)`. The displayed `1.7` is the rounded calendar-month calculation: one month from March to May plus the remaining day-of-month fraction `(21 - 31) / 31`.

The due date is also consistent with the AEFS creation rule in `m6-functions/src/services/aefs/aefsService.js` and `m6-functions/src/utils/monitoringDates.js`: AEFS adds twelve months to the agency fiscal-year end. For this agency, fiscal year end is `31-Mar`, so FY2025 is due `31-Mar-2026`. This diagnosis found no UI rendering defect or incorrect workflow status; changing the label would require correcting one of the persisted source dates or changing the business rule.

Related: [[M6 Project Workflows]], [[M6 APFS AEFS Monitoring Display Source]].

Local validation passed: Angular strategy tests `6/6`, Angular production build, worker focused tests `77/77`, worker full suite `942` tests across 107 runnable suites (6 tests and 2 suites skipped), worker build, and targeted ESLint with no errors. Existing lint/build warnings remain unrelated. Changes were left uncommitted for local review; the user's pre-existing Angular `environment.development.ts` change was preserved.

## Withdrawn closing-year cap proposal — 2026-10-21

**Superseded by user clarification:** the original fiscal-year-containing-closing-date logic is correct. The proposed calendar-year cap was reverted and PR107969 abandoned. FY2031 may be valid for a Closing Date in 2030 when that date falls in the fiscal year ending in 2031.

Local diagnosis of project `E-054272-001` confirmed Closing Date `30-Jun-2030`, Effectivity Date `22-Jul-2025`, agency fiscal-year ends `04-Feb` and `31-Mar`, and two persisted APFS rows with `fiscalYearEnded: 2031`. The AEFS API also contained two FY2031 rows. These were real stored records, not a frontend year-label conversion.

The worker activity `src/activities/fa-monitoring-creation.ts` used `getFiscalYearContainingDate(closingDate, agencyFiscalYear)` as the inclusive upper bound. Because June 30 is after both agency fiscal-year ends, the helper returned 2031. The initial proposal was to cap generated labels at the calendar Closing Date year; the user subsequently rejected that interpretation and confirmed the original fiscal-year boundary rule. The local fix retains fiscal-year-containing-effectivity logic for the start and uses `new Date(closingDate).getFullYear()` for the upper bound. It covers APFS and AEFS through their shared creation activity. Backend `calculateMonitoringDueDates` already caps its record-year loop at `closingYear`, so no backend change was needed for the extra FY2031 label.

Due dates are separate from fiscal-year labels: an FY2030 statement can be due in 2031 based on the configured month offset. The fix does not truncate due dates at closing. Existing FY2031 monitoring records are preserved; no live deletion, update, workflow reset or patch was executed. Historical record cleanup remains a separate operation. No workflow orchestration commands were changed.

Regression: `npm test -- --runInBand src/__tests__/activities/fa-monitoring-creation.test.ts -t 'caps generated APFS and AEFS fiscal years'` failed before the fix for February/March fiscal-year ends by returning an extra 2031, while June/December boundaries passed. After the fix all 24 activity tests passed, including existing tests updated from the old closing-fiscal-year interpretation. Full worker suite passed 1,004 tests across 109 suites (2 suites/6 tests skipped); build passed; scoped ESLint had no errors and two existing cancellation-signal warnings. Changes remain local and uncommitted.

Related: [[M6 Configurable APFS AEFS Due Months]], [[M6 FA Monitoring Workflow Start Selection]], [[M6 Project Workflows]].

### DEV PR on the original feature branch — 2026-10-21

The closing-year fix is published in [worker PR 107969](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/107969), targeting `dev` from the original `feature/1513289-configurable-apfs-aefs-due-months` branch. That remote branch had been deleted after completed PR107352; it was recreated from the existing local feature history as requested for later production deployment. Original feature commit `4dad15d` remains an ancestor. The fix is commit `f947dff`; merge commit `e3ba6e2` synchronizes current DEV while preserving its migrated-project filter and updating the corresponding year-bound expectations.

Validation on the final synchronized branch: 1,011 tests passed across 109 suites (2 suites/6 tests skipped), build and commit hooks passed. PR diff contains only the activity’s closing-year cap and focused test changes. The original checkout and its other local edits were preserved. No database cleanup was performed.

### Revert and test-folder cleanup — 2026-10-21

User confirmed the original logic is correct. Worker commit `50837ac` restores the closing fiscal-year boundary and its original expectations. The worker feature branch now has no file diff against DEV, and PR107969 is abandoned. Earlier statements identifying FY2031 as necessarily erroneous are withdrawn. Existing database records remain untouched. Verification: 1,007 worker tests and build passed.

The feature's three backend due-month test files moved from `src/utils` to `__test__/utils`, with relative imports and mocks adjusted. Worker and e2e-app tests already reside in their respective test directories. Backend commit `d15e3384` and [PR107984](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/107984) target DEV from the same `feature/1513289-configurable-apfs-aefs-due-months` branch. All 21 moved tests and scoped ESLint passed; production logic is unchanged.
