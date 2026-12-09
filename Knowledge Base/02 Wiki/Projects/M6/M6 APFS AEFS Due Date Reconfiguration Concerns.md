# M6 APFS AEFS Due Date Reconfiguration Concerns

## Initial discussion — superseded by full ticket reread

The initial discussion used pasted requirements; the subsequent full reread identified the authoritative source as work item 1513289. This is analysis only; no implementation or business decisions have been approved. The new scope differs from bug1535819's future-year wording: eligibility is FY2025 onward with Not Yet Submitted status, including past/current fiscal years. FY2024 and older are excluded. Existing submission/review activity is to be protected; existing Document Upload task identities must be retained, due dates synchronized, and old due-date-based notifications replaced for the assigned FMS primary/alternate, PTL and project analyst.

## Initial concerns — see updated assessment below

1. Define ongoing submission independently from an In Progress workflow task. A Document Upload task can already be In Progress before actual submission. Clarify partially uploaded files, actualSubmissionDate/isUploadCompleted and review-stage evidence; the Not Yet Submitted label alone may not distinguish every transitional state. Confirm exclusions apply consistently to all eligible years, not only FY2025.
2. Choose the trigger: every successfully persisted month change, or setup completion after reset. The ticket says once the FMS updates the value, whereas the earlier bug required reset and completion. Autosave can otherwise reconcile and regenerate notifications repeatedly during editing.
3. Define behavior when a new date is already past, becomes future again, or skips an existing reminder window. Changing FY2025 deadlines can affect overdue follow-up/escalation branches. Decide whether replacement notifications appear immediately or at their ordinary schedule.
4. Define affected open tasks beyond Documents Upload: reminder-letter review/send, follow-up and deferment-related activity also reference deadlines. Preserve task/workflow IDs, assignees and history; avoid reset/recreation. Completed/submission-review tasks and protected records must remain unchanged.
5. Scope notification deletion narrowly to changed monitoring/task and due-date-generated events. Prefer removal from the panel with audit preserved. Clarify whether M3 and email are in scope; deleting an M6 record cannot undo an already delivered email or M3 event.
6. Clarify whether primary/alternate means both all active nominated FMS members or only the assigned actor. Resolve current active PTL/PA recipients and deduplicate users holding multiple roles.
7. Make synchronization idempotent and race-safe across monitoring, task snapshots, Redis and notification producers. Recheck eligibility before writing if submission/upload starts concurrently. Retry partial failures without repeated removal or duplicate reminders, and prevent a scheduled old-deadline notification from racing the update.

## Current implementation evidence

- The setup month field is autosaved through FinancialAccountingSetupService; the worker setup-completion creation activity currently skips existing monitoring keys.
- Tasks store dueDate and from.inputs.dueDate separately from the core monitoring dueDate. Dedicated reminder queries read task.from.inputs.dueDate, so changing only a monitoring row is insufficient.
- APFS notification configuration schedules Document Upload reminders three months before submission due date, with M3/M6 channels. Other generic reminders include due-today/due-soon events.
- APFS/AEFS hasExistingNotification guards use monitoring ID, stage, recipient and notificationEvent, without including a due-date revision. Generic FM reminder dedupe similarly keys workflow/task/recipient/event. A replacement strategy must account for these guards and any already-published events.
- notificationRecipientResolver prefers nominated primary FMS rows when available, rather than always returning all alternates.
- Existing shared deadline helpers clamp month ends; retain those rules. The rejected calendar closing-year cap must not be reintroduced.

## Suggested implementation direction (not approved)

Use one per-monitoring reconciliation operation shared by APFS and AEFS. Only update eligible rows whose calculated date actually changes, preserve identity and history, synchronize relevant open task fields/caches, and reconcile due-date notifications with retry/deduplication protection. Do not change data during this requirements review.

## Related

- [[M6 FA Setup Future Due Dates After Reset]]
- [[M6 Configurable APFS AEFS Due Months]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 APFS AEFS Follow-up Notification Dedupe]]


## Full source review — 2026-10-26

Read work item [1513289](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1513289), revision 63, complete Description and Acceptance Criteria and all 11 comments (API count and totalCount both 11). This is requirements analysis only; no implementation or data changes are authorized by this review.

### Confirmed requirements

- FY2025 onward, Not Yet Submitted, per agency; FY2024 and earlier excluded.
- Gladys comment 20148987 confirms Hoang's question 20148937: FY2026 ongoing submission/review is also excluded. Description, AC and comment 20148705 now include this. Do not repeat FY2026 exclusion as an open concern.
- Assigned primary/alternate FMS may configure; others cannot. APFS default 6, AEFS 12, required when checked, numeric range 6–12.
- Retain existing Document Upload tasks and update their deadlines. Replace old deadline-based panel notifications for FMS primary/alternate, PTL and PA. Task replacement/reset is not an open design option.

### Current unresolved business details

1. Description retains “Due dates must be set before project effectiveness,” while the new scope changes existing FY2025+ monitoring. Clarify whether this sentence only governs initial setup and whether a persisted edit or Complete Setup is the recalculation trigger.
2. Replacement notification timing is undefined: immediate replacement versus existing reminder schedules, including already-past dates, shortening, extending and crossed reminder windows. Deleting an old reminder does not establish that a new one is currently due.
3. Broad wording says corresponding tasks/workflows follow the new date, but explicit retention/update only names Document Upload. Clarify reminder-letter, follow-up, escalation and deferment tasks that may already exist for an unsubmitted record.
4. Notification panel is explicit; M3 notifications/email are not. Clarify channel scope and whether already-read old panel reminders are removed too. Keep deletion scoped to the affected task and deadline events.
5. Description requests legal-agreement tooltip guidance, but Oct13 comment 20070209 gives exact range-only tooltip text. Reconcile intended final wording.
6. Resolved by user on 2026-10-26: this feature has not been deployed to production. Production data repair for bug1535819 is not required in the current scope; remove this from the open concerns.

### Engineering safeguards, not unanswered business rules

Eligibility must be checked against submission/review state when applying changes, not only the visible status label or a task's In Progress status. Preserve task/workflow identity and history; synchronize monitoring, task date snapshots and caches. Retry safely across partial writes, notification deletion/recreation and concurrent submissions. Ensure FMS alternate recipients are included as required. These are implementation obligations rather than reasons to reopen already-confirmed scope.

Related: [[M6 FA Setup Future Due Dates After Reset]], [[M6 Configurable APFS AEFS Due Months]], [[M6 APFS AEFS Follow-up Notification Dedupe]].

### User clarification — production rollout

The user confirmed the configurable due-month feature has not been deployed to production. A production backfill for inconsistent data caused by this feature is therefore outside the current scope. This resolves concern 6; it does not establish whether non-production fixtures are consistent.


## Follow-up answers supplied by user — 2026-10-26

These are pasted stakeholder answers, not independently re-fetched ticket comments. Analysis only; no code changes or external messages requested.

### Resolved or narrowed

- Existing production setup is reopened through Reset until further FM Team notice. This resolves access after setup completion and confirms post-effectiveness reconfiguration is intended. The precise save/completion event remains an implementation detail to establish; do not claim the answer explicitly chose Complete Setup.
- Reminder-letter and follow-up-letter processes remain on hold in production. When enabled, only future scheduled letter dates apply; past dates must not be newly enabled. Already-active follow-up-review reversal is considered a possible change request rather than a current supported scenario.
- M3 notifications are explicitly in scope in principle: retract when M6 due dates/status change. Jacob's design/implementation assistance is an integration dependency, not authorization to contact him and not evidence a retraction interface exists.
- Combined tooltip “Enter 6–12 months after fiscal year-end, according to the legal agreement.” accepted for checking during usability testing, not final user validation.
- Obsolete monitoring records attributed to dirty eOps data are handled through an ad hoc fix; exclude completed data fixes. This does not authorize automatic record deletion or establish a precise completed-record predicate.

### Remaining concerns after these answers

1. “Nearest future fiscal year” in the answer about an already-active follow-up review conflicts with the broad FY2025+ Not Yet Submitted applicability if interpreted globally. Confirm it is limited to that exceptional letter scenario rather than overriding the main scope.
2. Future-only letter scheduling does not settle M6 Document Upload notification replacement timing: immediate or scheduled, including crossed windows and a newly overdue deadline.
3. M3 retraction design remains to be agreed with Jacob. No external contact has been made. Email behavior remains unspecified if included in deployment scope.
4. Due-month changes alone should not be assumed to add/remove fiscal years. Verify the generation boundary condition before implementing the pasted assumption that an increase requires more monitoring records. Retain existing fiscal-year/date rules; no automatic obsolete-record cleanup is authorized.

Related: [[M6 APFS AEFS Monitoring Due Dates]], [[M6 FA Setup Future Due Dates After Reset]].


## Notification identity design discussion — 2026-10-26

User proposes persisting M3 idempotency keys, associating notifications with tasks, and retracting through an Azure event bus or HTTP. User specifically requires replacement notifications for the same Document Upload task to have distinct keys. This is design review only, no implementation approved.

Item 1 clarification: “nearest future fiscal year” is ambiguous against FY2025+ Not Yet Submitted scope. Example: an eligible unsubmitted FY2025 record versus an instruction to start only with FY2027. Interpret the future-year exception as limited to already-active follow-up review unless stakeholders explicitly replace the main applicability rule.

Observed code (local checkout):
- Worker APFS M3 activity computes workflowId:taskId:stage:action:recipient, logs it and returns only the first recipient key; its outgoing meta does not include the key. AEFS has a parallel path.
- Functions APFS/AEFS timer path already includes meta.idempotencyKey built from event, monitoringId and recipient, without deadline revision. It sends M3 before persisting M6 records and M6 duplicate checks are not revision-aware.
- Therefore enabling one worker field alone cannot establish a shared replacement/retry contract.

Proposed design, not a settled M3 contract:
- Persist a notification delivery record per channel and recipient, with taskId, workflowInstanceId, monitoringId/type, notificationEvent, deadlineRevision and deadline snapshot, external correlation key and delivery/retraction status.
- Stable notification key for a delivery generation: domain + taskId + event + recipient + channel + persisted deadlineRevision. New replacement increments revision atomically; retry reuses the same key. Due date alone fails 6-to-7-to-6 and a new random value on each send fails retry dedupe. Revision is shared for a real deadline change and is not incremented by no-op saves/retries.
- Distinguish target identity from command identity: delete targets old notification key; delete command gets its own stable operation key. New create targets a new notification key. Different create/delete commands must not reuse one transport MessageId.
- Persist send intent before publishing (outbox or equivalent recoverable state), track pending/published/confirmed separately, retain old key until retraction is confirmed. Queue acceptance does not prove M3 deletion.
- Agree M3 lookup semantics with Jacob: idempotencyKey may only dedupe requests and may not locate a stored resource; an externalNotificationId could also be required.
- M3 must handle late old create after delete (tombstone/version policy), duplicate delete and older revisions. Do not depend on transport ordering alone, including if HTTP and bus are combined.
- Store all recipient keys, not only firstIdempotencyKey. Persist M3-only deliveries independently of whether M6 panel creation is configured.

Azure Service Bus duplicate detection uses transport MessageId within a configured time window; a payload meta.idempotencyKey is a separate application contract. Source: https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection

Related: [[M6 APFS AEFS Follow-up Notification Dedupe]].


## User decision — follow-up stage exclusion, 2026-10-26

User clarified: if monitoring has already reached the follow-up-letter process, leave it untouched. FY2025 Not Yet Submitted records remain eligible for due-date updates under the original applicability rule when still in Document Upload. Therefore “nearest future fiscal year” must not become a global cutoff. Stage exclusion takes precedence over the Not Yet Submitted label: an already-follow-up record must not be updated merely because the status remains Not Yet Submitted. Preserve its existing dates, tasks, workflow and notifications. This resolves scope concern 1.

User temporarily deferred item 2 (notification identity/retraction design). Retain earlier design notes as proposals only; do not treat them as implementation approval.


## Current follow-up suppression confirmed — 2026-10-26

User states Follow-up Letter Review is disabled across current production instances. Local code confirms the internal option is skipFollowUpLetter; it maps to instance.context.inputs.skipOverdueTaskSpawns with apfs-follow-up or aefs-follow-up. Both worker WorkflowService and Functions overdueTaskSpawnService inspect this list when deciding whether to spawn overdue tasks. This is spawn suppression, not evidence of cancelling existing follow-up tasks or live verification of every production instance.

No remaining business clarification blocks the currently agreed due-date scope. Preserve the existing per-instance suppression flag during Reset/reconfiguration; do not enable the paused letter process as a side effect. Continue preserving already-follow-up records under the user's previous explicit decision. Notification identity/M3 retraction remains deferred, not solved or approved for implementation.


## Local implementation authorized and completed — 2026-10-26

User requested implementation on the existing feature/1513289-configurable-apfs-aefs-due-months branch, with no push and local review first. All four repositories switched/reused that branch; only m6-functions and m6 contain local changes. No new commits, pushes or PRs were made. No production data was changed. Notification identity, replacement and M3 retraction remain deferred.

### Implementation

- Added m6-functions/src/services/financialAccountingDueDateService.js, shared by core financial-accounting POST/PATCH due-month saves and validated FA setup completion through V1/V2 response handlers. Monitoring generation remains with the existing worker and fiscal-year boundaries.
- Scope: FY2025+ unsubmitted monitoring per agency/type; absent persisted status follows the existing UI's unsubmitted default, with actual submission/upload, review, resubmission and task-stage evidence taking precedence. Follow-up records and completed workflows are protected; queued upload completion is also protected via pendingResponse.
- Patch only monitoring dueDate, existing Document Upload task root/from.inputs deadline snapshots and instance context.inputs deadline snapshots. Preserve IDs, assignments, trails and skipOverdueTaskSpawns. No workflow restart or Temporal command-sequence change.
- Batch agency workflow/task reads, refresh Cosmos configuration/monitoring before writes, use Cosmos ETag IfMatch, update Redis and write derived audit entries. Repeated save/completion repairs partially updated snapshots rather than creating tasks.
- Server-side due-month configuration permission checks use published active nominated project FMS membership, including primary and alternate.
- Removed the separate legacy AEFS generator's implicit correction of existing deadlines, which could otherwise change submitted/historical records. Existing-data due-date updates go through guarded reconciliation.
- Updated shared Angular tooltip to the provisionally accepted legal-agreement plus 6–12 wording.

### Verification

- Functions: 9 relevant Jest suites, 225 passing tests and 1 pre-existing skipped test. Focused coverage of reconciliation and due-month utilities: 99.09% lines, 88.54% branches, 100% functions.
- Worker: 21 existing monitoring-creation tests plus 38 due-date utility tests passed. Worker/reference sources remain unchanged.
- Angular production build passed with existing bundle/CSS budget and CommonJS warnings. Changed backend files pass ESLint and git diff --check.
- Browser verification attempted via dedicated Chrome DevTools session, but localhost redirected to ADB authentication. No authenticated UI end-to-end or live Cosmos integration claim is made; no project values were modified in the browser.

Related: [[M6 Configurable APFS AEFS Due Months]], [[M6 FA Setup Future Due Dates After Reset]].


## Current Chrome local end-to-end verification — 2026-10-27

User explicitly requested their current Chrome profile and local project E-043197-013 with user=UBK. Used the Chrome ADB extension profile and existing tab, rather than the isolated DevTools profile. Database evidence was restricted to the local Cosmos emulator at localhost:8081, with Redis localhost. Worker mail uses local MailHog. No production data or external notifications were deliberately modified.

### Approval and browser flow

- Captured project baseline before mutation to /private/tmp/m6-due-months-E-043197-013-before.json.
- Reset dialog disclosed hard deletion of the current FA setup lifecycle/tasks/notifications. User explicitly approved confirming that Reset. AEFS monitoring reset checkbox remained unchecked. Only the FA lifecycle was replaced; existing APFS/AEFS instances/tasks were retained.
- Validated invalid APFS=5 and AEFS=13 are not persisted and disable Complete Setup after validation. Tested PNG Power APFS 8→9→10 and AEFS 12→10, IPBC APFS 7→6 and AEFS 12→11 through the UI.
- Monitoring UI displayed PNG APFS FY2026 1-Nov-2026 at 10 months and IPBC APFS 1-Jul-2026 at 6 months. AEFS FY2025 Not Yet Submitted rows changed; IPBC FY2026 with actual submission date stayed untouched despite displaying Not Yet Submitted/Under Review.
- Verified the shared tooltip's rendered aria-label includes range plus legal-agreement text.
- Restored original month settings (PNG APFS8/AEFS12; IPBC APFS7/AEFS12) through UI. Completed Setup through the normal confirmation; fields locked and Reset button returned.

### Real integration defect found and fixed

The first valid UI save persisted the setting and task/instance snapshots but failed before monitoring updates. Root cause: reconciliation attempted to audit derived instance-input changes into nonexistent audit/workflow-instance. Existing audit containers include workflow-task and core-apfs-monitoring/core-aefs-monitoring. Fixed service to audit task and monitoring changes only, preserving the existing audit schema; instance inputs remain derived snapshots. A focused regression reproduced the failure with missing workflow-instance audit before the fix and passed afterward. Retried browser saves then updated monitoring and task dates together.

### Final evidence

- Counts unchanged: 4 APFS + 38 AEFS monitoring rows, including pre-existing duplicates. No monitoring cleanup/deletion was performed.
- All original APFS/AEFS workflow and task IDs preserved, along with every original skipOverdueTaskSpawns value.
- All 22 excluded historical/submitted/actual-submission records are identical in business fields to baseline.
- 16 eligible AEFS records now have recalculated deadlines under restored settings; their old deadlines were inconsistent with current setup. Thus settings were restored, not every old inconsistent deadline.
- New FA setup instance E-043197-013:fa-reporting-auditing-setup:1793067413441 is Completed.
- Final Functions verification: 9 suites, 226 pass, 1 pre-existing skipped test; changed files pass ESLint and diff whitespace checks. No commit or push.
- Local SignalR negotiation already failed before edits. Persistence/UI verification used normal tab navigation and direct local Cosmos comparisons; real-time SignalR refresh is not claimed.
- Temporary screenshots/evidence only under /private/tmp, no screenshot/docs added to repositories. Final screenshot: /private/tmp/m6-due-months-final-setup.png.


## Additional QA matrix — 2026-10-27

User requested the remaining tests and an explicit Pass/Failed/Not Tested report, keeping code local with no push. Only a standalone opt-in test runner was added in m6-functions/__test__/integration/financial-accounting-due-months.local.cjs; no production-source changes were made in this QA pass. No further Reset or setup writes were performed on E-043197-013. A pre-existing modification to m6/src/environments/environment.development.ts was left untouched.

### Passing evidence

- 68 assertions against real local Cosmos/Redis passed with isolated LOCAL-QA fixture identities. QA definitions differ from actual APFS/AEFS to avoid timer/Temporal activity; own fixtures, audit entries and cache records are removed automatically. Local endpoint guards prohibit remote Cosmos/Redis.
- Both APFS and AEFS: FY2025/FY2026 unsubmitted eligible; FY2024 historical, submitted, actual-submission, review, follow-up, completed upload, pending submit, resubmission, deleted monitoring and completed workflow protected.
- 6/12 month boundaries, agency/type isolation, unchanged task identities/assignees/skip flags, future records without workflows, leap/month-end clamping (2027-02-28 and 2028-02-29), Redis snapshots, no-op repeated completion/audit counts, stale task repair and real ETag rejection passed.
- Real published FM-team query checks passed for primary/alternate, inactive, not-nominated and unassigned actors. API enforcement also has unit coverage; this is not a full alternate browser save.
- 52 frontend logic tests passed under ChromeHeadless. Initial sandbox run aborted during build; rerun outside sandbox with two build workers passed.
- 13 setup/child monitoring workflow tests, 15 backend overdue-spawn tests and 1 targeted worker skip-spawn test passed. The name-filtered worker run deselected its other 60 tests; do not count them as passed. Earlier unchanged-source backend regression: 226 pass, one pre-existing skip.
- All Tasks in current Chrome/UBK shows current deadlines for E-043197-013, including PNG APFS 1-Jan-2027 and IPBC APFS 1-Aug-2026.

### Open failure and untested scope

- FAILED: My Tasks shows no rows for the local project's upload tasks. Their original snapshots have to assignees but no taskReviewerId; My Tasks query and isTaskAssignedToCurrentUser require taskReviewerId. See [[M6 APFS AEFS My Tasks Missing Reviewer Metadata]]. This was reported, not fixed during the test-only pass.
- NOT TESTED as full E2E: alternate browser save/completion, actual two-user concurrent submission versus configuration save, and real-time SignalR refresh. Existing automated/DB coverage must not be described as full browser E2E. Notification/M3 replacement/retraction and re-enabled letter processes remain explicitly deferred/out of scope.
- Temporary detailed report: /private/tmp/m6-due-months-qa-report-20261027.md; raw assertion results: /private/tmp/m6-due-months-local-integration-report.json. Screenshots remain in /private/tmp only. No commit/push.


## My Tasks QA expectation corrected by user — 2026-10-27

User confirmed initial Documents Upload receiver remains null and upload tasks before submission belong only in All Tasks. The previously reported My Tasks failure was an incorrect expectation. Preserved strict APFS/AEFS taskReviewerId filtering and existing FC/FMC/other-task behavior; no runtime fix or metadata backfill is appropriate for this case.

A new null-receiver logic regression plus existing project-task/participant tests passed (96). Current-Chrome verification with six temporary local fixtures showed exactly the two tasks whose receiver was UBK in My Tasks, regardless of to; null/other receivers stayed out. All six showed in All Tasks. Fixtures and cache were removed; original tasks remain unchanged. Full alternate/multi-user-race/SignalR and deferred notification E2E limitations from the QA matrix remain unchanged. See [[M6 APFS AEFS My Tasks Missing Reviewer Metadata]] and [[M6 APFS Task Actor Mapping]]. No commit/push.


## Audit scope reduced by user — 2026-10-27

User requested temporarily removing the new audit trail writes for workflow-task deadline updates, since the requirements do not ask for them. In financialAccountingDueDateService.patchDueDates, only core monitoring updates now call writeUpdateAudit; workflow task and instance snapshots still update with ETag/cache protections but add no audit entries from this reconciliation flow. Other existing workflow audit behavior is outside this change.

Updated service regression rejects any workflow audit write while requiring monitoring audit. Real local integration additionally asserts workflow-task audit count is zero and both monitoring audit counts are positive. Verification: 226 backend tests pass (one existing skip); 69 real Cosmos/Redis checks pass; ESLint and diff checks pass. Own fixtures cleaned; no existing-project mutation, commit or push.


## Committed and PRs opened into dev — 2026-10-27

User explicitly authorized commit/push and PR creation for changed repositories on feature/1513289-configurable-apfs-aefs-due-months, superseding the previous local-only restriction.

- m6 commit 4a221e0044bdeb791314dcba3eda832872aaff73: tooltip guidance and null-receiver regression, two files. [PR 108736](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108736).
- m6-functions commit 10e73e1df46be67533f78eaf912d2b905a578d1e: guarded deadline reconciliation and unit/local integration tests, 15 files. [PR 108737](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/108737).
- Both PRs are active, target refs/heads/dev, mergeStatus=Succeeded (3), and source hashes match the pushed commits. Source branch name is unchanged. Prior remote feature refs had been deleted; normal pushes recreated them without force, rebase or merging unrelated dev history into the production feature branch.
- Both normal pre-commit hooks passed. Backend hook also ran related Jest tests. Previously recorded validation remains: 226 backend tests, 69 real local DB/cache checks, 96 receiver/task logic tests, 52 setup logic tests, Angular build and browser checks.
- Work item 1513289 linked to both PRs; 1535819 additionally linked to backend. Descriptions are Markdown and cross-link companion PRs, explicitly deferring notifications/M3 and excluding workflow-task audit.
- No new source differences in worker/reference, so no PRs created for them. Local environment.development.ts change remains uncommitted; no screenshots/docs/settings included.
- PRs were not merged; autoCompleteSetBy is null. Requested deleteSourceBranch=false via CLI, but server still returns completionOptions null for active PRs, so retention is not asserted as enforced; preserve the source branch when manually completing these PRs for production use.
- Codex artifact attachment was attempted for both URLs, but the app rejects ADO PR URLs. Ordinary verified PR links remain available in chat.


## REG browser reproduction — 2026-10-30

User requested testing current Chrome on REG project E-054463-001 as SZM, and confirmed the destructive FA workflow reset at action time. Monitoring records were retained; no monitoring delete/reset was selected.

- Baseline: Ministry of Transport APFS 11 months, Ministry of Finance APFS 12 months; AEFS both 7. Existing Transport APFS FY2026–2030 all had 30-Jun deadlines in the following year.
- Reset succeeded; changed only Transport APFS 11 → 10, then Complete Setup succeeded. After browser reload, setup still shows 10/7 and 12/7, all inputs disabled and Reset available.
- FAILED: Transport existing Not Yet Submitted FY2026–2030 due dates remain 30-Jun after Complete and reload, expected 31-Oct of the following year for 10 months after 31-Dec FY-end. FY2026 linked monitoring ID remains b03639e8-c980-4cf8-b70f-b55d81ea6ae7. Finance future FY2027–2030 remain 30-Jun despite its pre-existing 12-month setting.
- Finance submitted FY2023–2026 due dates remain unchanged; its FY2026 ID remains 03296e82-7103-4709-af71-54d3a3432c35. All 13 APFS rows remain visible.
- REG final state intentionally remains Completed with Transport APFS 10 months for reproduction; other month settings untouched. No code changes, commits, pushes or deployment performed. No API/network payload trace was captured, so the root cause and backend deployment version are not yet established. AEFS deadline update was not tested in this pass.
- Evidence snapshots/screenshots kept only in /private/tmp/reg-E-054463-*; see [[M6 Configurable APFS AEFS Due Months]] and [[M6 FA Setup Future Due Dates After Reset]].


## Local source review after REG failure — 2026-10-30

Current source checkouts are dev (not the former feature branch). Backend contains reconciliation hooks on core setup saves and V1/V2 completion. Worker intentionally skips existing monitoring keys. No source edits made during review; user frontend environment edit and untracked worker files left untouched.

Confirmed gap: financialAccountingDueDateService.js lines 143–148 silently skips a candidate if both persisted setup and monitoring lack a parseable fiscalYearEnd. UI tableData displays a country fiscal_year fallback, and worker creation resolves its country fallback separately. In-memory harness using the real reconciliation service: FY2026 at 10 months updates to 31-Oct-2027 when fiscalYearEnd is present; missing on both records yields zero writes and resolves successfully, retaining 30-Jun-2027. Completion validation checks months only, so cannot surface this failure. Recommend shared fallback resolution or a clear validation error instead of successful no-op.

Do not assert this explains E-054463-001: frontend onFieldChange also saves displayed fiscalYearEnd, so REG persisted source data and deployed backend version still require verification. Existing service/utils suites 54 pass, core/V2 endpoint suites 112 pass (166 total); endpoints mock the reconciliation service, and service fixtures always provide setup fiscalYearEnd, so those green suites do not cover the missing-fiscal-year failure. See [[M6 Configurable APFS AEFS Due Months]].


## REG Network evidence rules out missing fiscalYearEnd — 2026-10-30

User challenged the hypothetical missing-fiscalYearEnd explanation. Read actual current-profile Chrome DevTools Network on the authorized REG tab. GET /api/core/financial-accounting filtered by E-054463-001 returns fiscalYearEnd: 2026-12-31 for both agency IDs 17941_1463493 and 16942_1463493. Earlier captured response showed APFS 10/12; a newer response visible during inspection showed APFS 9/9 and Transport AEFS 9, indicating additional changes outside this inspection. Agent made no setup mutations in this Network inspection.

GET /api/core/apfs-monitoring returns a future Transport FY2027 row 2bab7e8e-177e-4777-992f-24a3b7addc44 with matching project/agency, fiscalYearEnd: 2026-12-31, dueDate 1845936000 (30-Jun-2028 UTC), and no persisted submission/review status. A future Finance FY2030 row likewise has fiscalYearEnd and the old six-month due date. Thus the missing-fiscal-year gap does NOT explain this REG reproduction. Do not describe the synthetic missing-field harness as the project root cause. Reconciliation execution/deployed backend and persisted workflow evidence remain unverified. Screenshot /private/tmp/reg-E-054463-network-financial-accounting.png.


## Concrete Complete Setup path and actual-value harness — 2026-10-30

Frontend completeSetup awaits saveForCompletion then lifecycle.complete; lifecycle explicitly uses V2 action complete, wait true. V2 detects fa-reporting-auditing-setup from context.definition.code and awaits syncFinancialAccountingDueDatesForProject(instance.context.subject.code) before dispatching the Temporal task response. Captured REG FA instance 1793327510635 is Completed and has exactly that definition code and project E-054463-001; those guards match. APFS instance GET shows only two FY2026 instances, not future FY2027.

Ran the real local reconciliation service with in-memory Cosmos/cache/audit adapters using actual Network values for setup e828c751-3620-4b9c-ab0e-70c8c1b94d5c, agency 17941_1463493 and future FY2027 monitoring 2bab7e8e-177e-4777-992f-24a3b7addc44. With fiscalYearEnd 2026-12-31 and initial dueDate 1845936000, service emits one core monitoring set /dueDate for both 10 months (31-Oct-2028) and 9 months (30-Sep-2028). Both assertions passed. This is mocked I/O, not a REG execution proof.

The known row cannot be explained by submission/FY/fiscalYear/identity guard rejection in local code. Normal awaited write errors would reject V2 rather than allow completion. REG may be executing a different code path/version, reading different source data than the GET cache, or losing writes after reconciliation; exact cause remains unproven without server trace. Current Network log has zero responseV2 requests because earlier completion traffic was not retained after reload; do not claim the actual POST handler was captured. Worker itself skips existing monitoring keys, so worker deployment alone cannot update their due dates. No new REG mutations or code edits in this review.


## Pipeline overwrite identified — 2026-10-30

User was correct that dev had been deployed to REG. Backend run [439898](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=439898) built dev 6632d72a02d605a4dfb698a13091f5f61192ecbe (same local HEAD; reconciliation commit 10e73e1d is its ancestor). REG stage and AzureFunctionApp task succeeded; task log 39 targets fn-flex-sovops-m6-reg-sea at 2026-10-29 08:16 UTC (15:16 Vietnam). Archive log 13 includes the reconciliation service and V2 handler.

However later backend run [439950](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=439950) built refs/heads/prd at 8bd12ef8cebd1dcbc3c870898a8f11291609f2da, with deploy_to_reg=true and deploy_to_prd=true. Both stages succeeded. Task log 22 targets the SAME REG function app at 08:32:49–08:32:55 UTC (15:32 Vietnam), after the dev deployment; task log 27 targets production at 08:38 UTC. Local git inspection of exact prd commit confirms src/services/financialAccountingDueDateService.js does not exist and updateTaskResponseV2 has no reconciliation call before Temporal dispatch. This later prd deployment overwrote REG with code lacking the deadline sync, explaining the observed complete-success/no-date-update behavior.

Frontend run [440046](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=440046) used dev fc636bdd and succeeded REG at 2026-10-29 09:46 UTC, later than its prd run 439951; overall partial result is SAST, not REG failure. Worker run [440410](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=440410) used dev a9b4b95d (same local worker HEAD), REG stage succeeded; partial overall result is SAST.

A new backend dev run [440431](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=440431) was already queued by user at 2026-10-30 02:46 UTC, uses 6632d72a and REG=true; at inspection build succeeded and REG was in progress. Agent only inspected pipelines/logs/git; did not queue/retry/deploy anything. Recommend verify this run's REG completion then retest before code changes.


## Placement recommendation discussed — 2026-10-30

User confirmed the REG feature works after backend redeployment and asked whether reconciliation belongs in Temporal or Functions. Recommendation (not an agreed implementation change): use Temporal to orchestrate reconciliation associated with Complete Setup, with all Cosmos/Redis/audit I/O in a focused worker activity; Functions retains authorization, request validation and dispatch. This aligns creation/reconciliation ownership and gives durable retries/history for partial work beyond an HTTP request. Activities must remain idempotent and recheck eligibility/ETags; Temporal does not make cross-record writes transactional or fix submission races automatically.

Current FA workflow starts monitoring creation in afterTaskReply, which definition-driven queues without awaiting before returning the task update. Moving reconciliation there unchanged would allow Complete to be reported before synchronization. If completion must wait for synchronization, place the activity in the awaited pre-completion path and preserve replay compatibility for existing instances. Current autosave-triggered reconciliation is a separate behavior contract: do not silently drop it or move to completion-only without user agreement. Current functioning implementation can remain pending a scoped refactor; no code changes authorized by this architecture question. See [[M6 Configurable APFS AEFS Due Months]].


## Bug 1540234 diagnosis; Temporal migration paused — 2026-10-30

User interrupted the newly requested Temporal migration/PR to investigate bug 1540234 first; no source edits or commits had occurred. Read work item rev3 (Resolved; zero comments): reset completed FA setup, change due months, do not Complete, navigate monitoring; expected existing deadlines unchanged until completion, actual immediate recalculation.

Root cause in current local dev is explicit autosave synchronization: component onFieldChange updates model and calls saveFinancialAccounting; core PATCH handler line740 invokes syncFinancialAccountingMonitoringDueDates after saving. Helper lines768–785 checks only relevant month/Required operation fields then calls syncFinancialAccountingDueDates. POST line547 also invokes it. The service checks selected Required/months and monitoring eligibility, not FA lifecycle completion. Therefore ordinary draft autosave patches existing deadlines before the Complete action. Existing core.test.js expects this autosave sync behavior; it is the implementation contract that conflicts with the ticket, not UI caching or Temporal delay.

Recommended correction in the requested upcoming Temporal refactor: ordinary setup saves persist draft configuration only; reconcile eligible existing monitoring deadlines in an awaited completion activity before the FA task is persisted as Completed. This supersedes the earlier recommendation to preserve autosave sync once the new ticket requirement is accepted directly by user. Diagnosis only for now; no ticket edits, source edits, commit or PR. See [[M6 Configurable APFS AEFS Due Months]].


## Bug 1540234 fixed locally; Temporal migration cancelled — 2026-10-30

User explicitly cancelled moving the reconciliation logic to Temporal and requested fixing this bug in Functions. Removed reconciliation import/calls/helper from core POST/PATCH autosaves. Kept due-month validation and assigned-FMS authorization checks. Existing V1/V2 Complete Setup reconciliation remains awaited before workflow completion dispatch; service comments now describe completion retries rather than setup-save retries. No worker or UI source changes.

Regression-first verification: five draft-save tests (POST plus APFS/AEFS months and Required PATCHes) failed against old code because they invoked sync; all pass after removal. Added V2 tests holding reconciliation pending to prove completion is not dispatched early, and rejecting reconciliation to prove the task is not completed on failure. Final six targeted suites: 189 passed, one pre-existing skipped. ESLint, Prettier and diff checks pass. Browser REG retest not performed for this local-only change. Four backend files changed on the user's current dev checkout; no branch switch, commit, push, PR, deployment or user-file cleanup performed. Unrelated worker untracked identity files and frontend environment edits remain untouched.


## Bug 1540234 committed and PR opened — 2026-10-30

User authorized PR into dev. Transferred only the four fix files from current dev to the existing production feature branch feature/1513289-configurable-apfs-aefs-due-months, preserving its original history without merging unrelated dev commits. Commit 66e7e7d75ebc4b97f5371d74c69a26f1e986853c (fix(fa-setup): apply monitoring deadlines only on completion; Refs #1540234) pushed normally; remote branch had previously been deleted and was recreated under the same name.

Created [m6-functions PR 109335](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109335), active and non-draft, target dev, linked bug1540234. Verified mergeStatus=Succeeded (3), source hash matches and exactly four changed files. Description is Markdown and requests retaining the source branch for production. No merge/deploy/Temporal migration. Revalidated on the older feature base: 188 tests pass, one pre-existing skipped (one fewer existing test than newer dev). Normal commit hooks pass; backend working tree clean. Own transfer stash removed; other stashes left untouched. Artifact attachment attempted, but Codex rejects Azure DevOps PR URLs.

## Production PRs — 2026-11-06

Created scoped release/1513289-apfs-aefs-production branches from current production targets because historical feature branches included unrelated dev commits. Preserved original branches. All four PRs active with successful Azure DevOps merge previews: m6 110107 → prd; m6-functions 110108 → prd; m6-reference 110109 → prd; sovops-m6-default 110110 → main. Worker repository name verified in Azure DevOps. See [[M6 Due Months Input Boundaries 1541549]]. Validation: frontend 168 tests and production build, Functions 205 Jest tests (1 existing skipped) plus 5 utility tests, reference 5 JSON files parse, worker 136 tests and build. No merge, deployment, or production backfill.

## Follow-up 1547584 — migrated offsets

Ticket description (no comments at review): retain APFS 6 / AEFS 12 defaults and 6–12 range; for migrated projects display actual months derived from historical due date minus fiscal year end, then carry previous-year setup forward. New projects follow completed FMS setup. Existing missing-field backfill uses constants and does not derive offsets. Open: historical year selection per agency/type, off-range and non-whole-month values, and whether/how to update already populated settings. Explanation only; no implementation.
