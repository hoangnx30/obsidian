# M6 APFS AEFS Audited Core Deletion Feasibility

Latest correction, 2026-11-26: the Temporal production target is main, not prd.
Worker [PR113190](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113190) was subsequently merged. Freshly fetched origin/main is e8e9465e1be2dd1184e0ed4160829a21c0c62c2b, titled "Merged PR 113190".
Its reviewed feature source is2855a9b20 with17 runtime/test files and no docs/scripts.
Wrong-target112871 is Abandoned. Functions112870 and frontend112872 were observed Completed into prd.
No deployment, live timestamp normalization or cloud/deployed-history certification is claimed.


## Assessment — 2026-10-26

Ticket [1535924](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535924), “Allow recording of deleted APFS or AEFS monitoring items in the audit trails”. Feasible, but requires coordinated deletion and audit-display changes, not only a frontend URL replacement. Analysis only; no application changes or live deletions performed.

Ticket requires one DELETE row per monitoring item: deletion date, actual user, section `APFS/AEFS Monitoring - {Agency Name} - For Fiscal Year End: {FY End}`, and blank Field Name/To/From. Covers trash actions and future items deleted after requirement unticking/reset. The template repeats a date under Updated by, but its example uses a person; actual authenticated actor is the reasonable interpretation.

## Evidence in local source

- Frontend APFS/AEFS monitoring services call `postUtils(cleanApfsMonitoringItem/cleanAefsMonitoringItem)`. FA setup reset also calls these operations before recreating selected reset-year items.
- `m6-functions/src/functions/internal-dev/utils.js` permits authenticated non-developers through a special 403 bypass for those two names. Removing that exception restores the existing developer allowlist, after all ordinary UI callers move.
- `src/utils/internal/apfsAefsUtil.js` deletes monitoring records, linked reviews (including APFS ML reviews), jobs, workflow instances/tasks/notifications and attempts exact-run Temporal termination. It also deletes prior audit history and writes replacement Delete records as `system`. This maintenance behavior must not be carried unchanged into normal business deletion.
- `src/functions/core.js:del` hard-deletes one record, removes cache, writes Delete with `getUserId(request)` and emits SignalR. Its `removeTaskIfNeeded` only handles FMAP/FSMA setup records; it has no APFS/AEFS cascade. Its audit record contains no project, agency or fiscal-year snapshot. It deletes before writing audit, so audit-write failure can leave a deletion without a trail.
- `m6/src/app/shared/components/dialogs/audit-trail-table/processors/apfs-monitoring.processor.ts` skips Delete records without changes. Initializer registers APFS monitoring but no AEFS monitoring processor. Deleted-row display requires explicit support.
- FA setup audit configuration currently loads only financial-accounting and builds item IDs from surviving records. Monitoring deletion entries must remain discoverable after the monitoring record is gone, using project-scoped audit metadata/querying rather than only current IDs.
- `m6-functions/src/functions/auditTrailReport.js:resolveProjectNumbers` uses Create changes or live core records. A bare Delete for a hard-deleted item can lose project attribution; snapshot support should include this report.

## Recommended design

Use `DELETE /core/apfs-monitoring/{id}` and `DELETE /core/aefs-monitoring/{id}` as public entrypoints. Delegate monitoring cases to a focused shared business service; keep generic deletes unchanged for other containers. Reuse carefully scoped lifecycle cleanup, never invoke developer HTTP utilities from core or delete existing audit history. Validate caller/project membership and current persisted deletion eligibility on the server, retaining frontend rules.

Capture projectNumber, agencyId/name and fiscalYearEnded from authoritative persisted data before deletion. Keep snapshot metadata distinct from field-change operations so the UI renders exactly one DELETE row with blank field/value columns. Audit with the requesting user; automatic cleanup must retain the original actor rather than defaulting to system. Route future-row cleanup through the same domain operation, even when initiated by worker activity rather than HTTP.

Stop the linked execution before destructive cleanup, require confirmed termination or confirmed absence, and handle partial failures/retries explicitly. Cosmos containers, Temporal and audit storage are not one atomic transaction. Define retry/deduplication and audit durability so failure cannot silently delete a record without a trail or report success with running workflows. Keep developer cleanup available under its existing allowlist for maintenance.

## Remaining scope gap

In checked-out branches (`m6`: feature/1513289-configurable-apfs-aefs-due-months; Functions/worker: fix/fa-setup-stable-workflow-id), targeted source searches did not identify a confirmed automatic future-row deletion path for ticket scenario 2. The visible FA reset path targets a fixed reset year and selected workflow-linked records, not a verified general future-year rule. Confirm deployed behavior/branch and cutoff semantics before implementing that scenario. Do not assume the endpoint migration alone covers it.

## Implementation validation

Focused logic tests should cover APFS/AEFS cascades and item isolation, original actor, snapshot data, preserved prior history, forbidden callers and persisted eligibility, termination/audit/partial-write failures and safe retry. Audit processor/query tests must prove deleted items remain visible with the required section and blank value columns. Cover future-row deletion selection separately, preserving historical/protected rows. No runtime tests were run for this assessment.

## Related

- [[M6 APFS AEFS Monitoring Delete Action]]
- [[M6 APFS AEFS Workflow Cleanup by Monitoring ID]]
- [[M6 Monitoring Cleanup Preserve Item Option]]
- [[M6 Project Workflows]]

## Ticket comment review — 2026-10-28

Read all three ticket comments. Hoang's comment 20148401 says unticking alone currently does not delete monitoring records, to avoid irreversible accidental deletion. Francis's later comment 20150512 (26-Oct-2026 17:03 GMT+7) says testing the prior week showed automatic future-row deletion when unticking and asks for those deletions, as part of reset, to appear in the audit trail.

This confirms Francis's expected audit coverage, but is stakeholder-reported behavior, not runtime/source verification. The earlier source-search gap remains. Treat this ticket as adding audit coverage to actual deletion paths; do not infer authorization to add immediate destructive deletion to checkbox autosave.

Remaining concerns: distinguish checkbox change/autosave from confirmed reset and completed setup; identify tested environment/build and exact steps to reconcile the two comments; define future by the existing business rule (fiscal year vs due date, agency scope and protected submissions); preserve the initiating user across asynchronous cleanup and emit one event per actually deleted item. The phrase about previous future years being deleted is ambiguous about backfilling historical events. Recommend prospective logging unless backfill is explicitly requested. If earlier records/history are gone, original actor/time cannot be reconstructed reliably; never fabricate them.

No implementation, ticket reply or live deletion performed. Related: [[M6 APFS AEFS Monitoring Delete Action]].

## Complete Setup clarification and source trace — 2026-10-28

User clarified: scenario 2 runs after Complete Setup, uses fiscal year, preserves items with submission/review, and requires no historical audit backfill. Actor attribution was explained as recording the actual Complete Setup clicker even when background execution performs the deletion.

Verified local worker branch feature/1513289-configurable-apfs-aefs-due-months: fa-reporting-auditing-setup.ts afterTaskReply checks completed and non-Cancelled instance, then starts createApfsAefsMonitoring child. Child calls createFaMonitoringRecords in activities/fa-monitoring-creation.ts, which creates missing per-agency/fiscal-year monitoring records and selects workflow starts.

No deletion exists in this activity: createMonitoringRecordsForType returns [] immediately when no agency requires the monitoring type (lines 147-152); when only some agencies remain required, records belonging to other agencies are skipped in the returned in-memory list (line 169), not deleted from Cosmos. Therefore the remembered child creation path exists, but it does not currently implement future-row cleanup in this checkout. This is source evidence only, not a statement about the deployed build Francis tested.

If scenario 2 must be implemented here, evaluate future-row cleanup before the no-required-records early return, with agency/type scope and preservation of actual submission/review evidence. This expands work beyond merely adding audit to an existing deletion in this path. Exact fiscal-year cutoff still needs to be explicit; do not substitute due date or silently assume whether current fiscal year is included.

Actual actor is available as ActorReply.user (definition-driven.ts passes processedReply.user to applyTaskResponse and the original reply to afterTaskReply). The FA hook currently ignores _reply; child input has only assigned fmTeamMemberId/projectTeamLeaderId and activity receives projectId/projectNumber. Pass the completing actor separately; primary assignee may differ from an alternate completing the setup. Do not use original workflow initiator or assigned FM member as a proxy for actual clicker.

No source changes or live operations performed.

## Latest checkout recheck and fiscal-year cutoff — 2026-10-28

User confirmed future fiscal year excludes the current year, and accepted recording the actual Complete Setup actor. For current year 2026, only FY2027+ is eligible for this automatic cleanup; preserve FY2026 and all earlier years and every item with submission/review. No backfill.

Re-read after user pulled latest code: worker HEAD a9b4b95, Functions HEAD 68e6eec4, frontend HEAD 4a221e004. The Complete Setup -> createApfsAefsMonitoring -> createFaMonitoringRecords path still has no monitoring deletion. No-required records return [] at activity lines 147-152, non-required agencies are skipped at line 169. Existing activity characterization test selects/skips deleted/non-required/future records; selection does not physically delete them. The actor is still not passed from the FA completion reply to the child activity. Thus prior source conclusion remains after pull, and scenario 2 requires adding deletion, not only adding audit to deletion in this sub-workflow. No application edits or live tests/deletions.

## Existing monitoring audit writers — 2026-10-28

Source inspection confirms audit database containers core-apfs-monitoring and core-aefs-monitoring. Generic core POST writes Create with field snapshot, PATCH writes Update with patch operations, DELETE writes Delete with authenticated user but no deleted-record snapshot (core.js lines 500, 819, 878). Internal apfsAefsUtil.js removes previous matching audit entries then writes Delete as system for both monitoring types. financialAccountingDueDateService.js writes Update audits for monitoring deadline changes via writeUpdateAudit with null request (system actor).

Worker createFaMonitoringRecords writes directly via cosmosService.upsertMany. Neither that activity nor CosmosService contains automatic monitoring audit writers, so cannot claim all monitoring mutations are audited. Workflow task audit is a separate mechanism. APFS monitoring UI processor exists but skips bare Delete; AEFS monitoring processor is not registered. These are code capabilities, not a live Cosmos inventory or proof of actual stored rows. No runtime queries or code edits.

## Business-flow audit clarification — 2026-10-28

User emphasized monitoring records are primarily created by Financial Accounting Complete Setup, not direct user core POST. Rechecked activity and CosmosService: Complete Setup monitoring creation has no Create audit writer. Generic CRUD support must not be presented as evidence this primary business flow is audited. Outside generic direct CRUD, verified writers are due-date synchronization Update/system, utility cleanup Delete/system (with historical audit removal), and the explicitly invoked migration generateAuditTrails.js operation, which supports both monitoring containers and backfills Create/system entries. Migration backfill is an operational tool, not automatic Complete Setup auditing, and is not requested for ticket 1535924. Actor/task history remains distinct from monitoring-record audit.

## Audit implementation plan — 2026-10-28

User requested planning Create/system audit for Complete Setup and prioritizing ticket 1535924 scenario 1 UI deletion. User proposed retaining the complete deleted monitoring record in audit. Plan saved in workspace tasks/plan.md and tasks/todo.md; no application implementation yet.

Prioritized slices: (1) core monitoring DELETE delegates to a business service retaining previousRecord snapshot, actual authenticated actor and project/agency/FY metadata; preserve old history, confirm workflow stop, recover pending/completed deletion without false success or duplicate audit; (2) migrate APFS/AEFS UI services; (3) one DELETE display row with blank field/value columns and project-scoped discovery after source deletion; (4) migrate other ordinary utility callers including setup reset before restoring developer-only allowlist; (5) separately add worker Complete Setup Create/system audit with operation-owned created IDs across retry. Stable audit IDs alone do not repair an audit failure if retried activity skips the source row as preexisting.

Snapshot covers the full monitoring business record, not all related reviews/documents/tasks, and does not add restore capability. Check Cosmos audit-document size before deletion; never silently truncate. Scenario 2 and historical backfill remain deferred. Existing unrelated frontend environment edit must be preserved.

## Implemented locally — 2026-10-28

Supersedes the earlier source observations about missing creation auditing and unaudited UI deletion: implementation now exists in the current working trees, without commit/deployment/PR. Scenario 2 and historical backfill remain excluded.

Functions: core monitoring DELETE delegates to monitoringDeletionService. It checks project FM membership and persisted trash eligibility, durably stores previousRecord (all business fields and nested data) with the actual actor and project/agency/FY context before deleting, confirms exact linked execution termination, retains an item-scoped cleanup plan for retries and preserves previous audit history. Pending/completed operation states prevent false success display. ETag protection detects a changed source; missing run IDs on incomplete workflows fail closed. Confirmed cache invalidation errors propagate for retry. Setup reset uses the core route with a guarded reset intent (Not Started FA setup, fixed reset year, linked monitoring workflow). Utility item-cleanup exceptions are removed; maintenance is developer-only again.

UI: APFS/AEFS trash services and setup-reset caller use core. FA audit includes monitoring under explicit project filters, so deleted IDs remain discoverable. Both processors render one lifecycle row with actual deleting user, section label and blank Field Name/From/To. The generic dialog still rejects unscoped missing-ID queries. Audit report project attribution uses retained metadata. Agency name is snapshotted when backend references provide it; missing local labels resolve through the UI agency lookup.

Worker: Complete Setup monitoring activity delegates new records to monitoring-create-audit. Create intents are persisted before source insertion, scoped to the activity execution and stable per-item IDs; finalized events use system and retain original creation values. Retry recovers its own intents without auditing old unrelated rows or overwriting user changes. A Delete snapshot prevents a pending creation retry from resurrecting a deleted record. No workflow orchestration command changes.

Verification: 172 focused Functions tests, 47 Angular tests plus final 13-test audit recheck, 30 worker tests passed. Functions new service/helper combined coverage: 79.13% branches and 92.75% lines, meeting configured thresholds. Angular development and worker builds passed. Lint found no new errors; preexisting Temporal cancellation-signal warnings remain in unchanged HTTP call sites.

Connected directly to the user's existing Chrome tab for localhost:4200/projects/E-043197-013/fm-setup/aefs-monitoring?user=UBK. Confirmed API localhost:7071 and Cosmos hostname localhost (ENV dev does not mean the database is remote DEV). After user action-time confirmation, deleted only IPBC AEFS FY2029 record 5880ce97-2734-492a-8823-334e8bdedf29. Cosmos confirmed source absent, prior audit retained, completed Delete event user 50286a9a-0617-458c-8f05-f7f47c7e0cdc (Bernard Kera), and previousRecord exactly matching the saved pre-deletion business record. Audit remained visible after reload, with agency/year and blank field/value columns. Screenshot /tmp/m6-monitoring-delete-audit.png. Existing SignalR negotiation failures were observed separately.

Both APFS/AEFS Create/system helpers were also executed against local Cosmos with isolated LOCAL-AUDIT-1535924 fixtures: one source and one completed audit each, unchanged counts after retry. Four fixture documents were removed after saving evidence to /tmp/m6-create-audit-local-evidence.json. No actual Complete Setup/reset action was executed on the user's project; those integrations are covered by focused tests plus helper runtime verification. The user's preexisting runFunc=true environment edit was preserved.

Workspace docs: tasks/plan.md, tasks/todo.md and m6-functions/docs/monitoring-audit.md. Roll out backend support before frontend/worker changes; old loaded frontend utility calls will receive 403 after developer restrictions and require reload.

## Audit scope correction by active tab — 2026-10-28

User clarified AEFS Monitoring must show only AEFS monitoring audit, not Financial Accounting Setup history. Prior implementation aggregated all three containers via the setup service. Corrected getAuditTrailContainers to default to financial-accounting for Setup and return only apfs-monitoring/aefs-monitoring when the project shell supplies the active monitoring type from its route. Only the selected monitoring container receives the explicit project scope, preserving discovery after source deletion.

Three new regression tests failed with the previous combined container list, then all 42 related FA service/audit tests passed after the fix. ESLint and Angular development build passed. Direct user-browser verification on E-043197-013 AEFS tab showed only the retained Bernard Kera DELETE for IPBC FY2029, with all Setup updates absent. Screenshot /tmp/m6-aefs-audit-only.png. Related workspace documentation and tasks/todo.md updated.

## Reset dialog eligibility and year correction — 2026-10-28

User reported no APFS/AEFS FY2026 reset choices in the Reset Financial Accounting Setup dialog. Re-read CURRENT frontend source: RESET_MONITORING_FISCAL_YEAR is FY2025, not FY2026; the current frontend HEAD also has FY2025 (not an uncommitted year change). Earlier conversation/documentation describing the reset UI as FY2026 is superseded by this observation. This fixed reset year is distinct from the manual trash unrestricted-year threshold of 2026 and from scenario 2 future-year rules.

Checkboxes are conditional: the UI queries monitoring rows of the fixed fiscal year, then shows a type only when at least one row ID matches context.inputs.apfsMonitoringId/aefsMonitoringId of its workflow instances. Completed eOps-only records instead show an explanatory message; empty/no-workflow matches show no checkbox. Query errors also fall back to an empty candidate list.

Direct browser inspection of the user's current E-043197-013 Setup page showed the Reset dialog with only FA workflow/task/notification reset text, no monitoring checkboxes. Read-only local Cosmos verification using the same string-year filter: APFS FY2025 returned 0 records, AEFS FY2025 returned 3, neither type had eligible records linked to its workflow instances. No Reset confirmation or deletion performed.

An introduced backend guard used FY2026 and did not match the current UI's FY2025. Corrected only backend RESET_MONITORING_FISCAL_YEAR to FY2025 and the reset-success regression fixture; frontend year and manual deletion rules unchanged. Updated implementation documentation.

## Feature branches and dev PRs — 2026-10-28

Created feature/1535924-monitoring-audit separately in frontend, Functions and worker. All three are based on their latest fetched origin/dev; worker's one feature commit was rebased from main without bringing release/other feature history.

- [Frontend PR 108981](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108981), commit 76d6a12c4. Latest-dev validation: 50 focused Angular tests and development build passed.
- [Functions PR 108982](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/108982), feature commit 95724288 plus separate test-only commit 8b4e73fa. The existing resetWorkflowTask test awaited rejection before advancing fake timers and blocked the mandatory hook; changed the test to observe rejection, advance timers, then assert. Hooks passed without bypassing them.
- [Worker PR 108983](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/108983), commit 1cba03b. Latest-dev validation: 32 creation/audit/child tests and worker build passed, preserving configurable due-month behavior already in dev.

All PRs are Active, non-draft, target dev and cross-link companions with Markdown descriptions. None merged or deployed. User runFunc=true environment modification remains local/uncommitted. Screenshot upload was blocked by automatic approval review; user explicitly chose PRs without attached screenshots, so no image was uploaded. App attachment tool did not accept Azure DevOps PR URLs; the direct links above remain valid.

## createMonitoringWithAudit and SHA-256 rationale — 2026-10-28

Read the current helper on the feature branch. It writes pending Create/system intents before source insertion, creates missing source items, then finalizes audit. Retained intents allow retries to complete audit without overwriting existing source changes; Delete snapshots prevent resurrection.

SHA-256 generates stable source IDs from operationId + container + agencyId + fiscalYearEnded; operationId is workflow runId + activityId. A retry of that activity derives the same UUID-shaped source ID and monitoring-create-{id} audit ID, including when an earlier audit write succeeded but its acknowledgement was lost. Hashing is for deterministic identity, not data encryption. SHA-256 itself is a replaceable implementation choice (available in node:crypto); the stable identity/recovery contract matters. It covers retries within one activity execution, while existing agency/project/year checks handle reuse of prior monitoring. No code changes made for this explanation.

## Ticket reassessment — 2026-11-23

Read ticket revision 17 and all eight comments. Maria Eden's latest comment 20335365 says Hoang's query is covered by scenario 2 and to proceed. This supports including automatic cleanup; it does not explicitly restate the October 28 proposed preservation/cutoff rules. Earlier direct user decisions recorded above remain the working boundary: after Complete Setup, FY strictly later than the current year, preserve submission/review data, actual completing actor, no backfill. Recommend copying those rules into ticket acceptance criteria rather than asking the user to decide them again.

Current checked-out source still returns immediately when no agencies require a type (`fa-monitoring-creation.ts:147-152`) and skips non-required agencies in memory (`:170`); this is not persisted deletion. The completion hook ignores `_reply` (`fa-reporting-auditing-setup.ts:73`) and passes assignee IDs, not the completing actor, into the creation child. The child passes only projectId/projectNumber into the activity. These are source observations, not a fresh deployed-runtime verification.

Live Azure DevOps readback of [Functions PR 108982](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/108982) confirms it remains Active and explicitly excludes automatic future-year deletion/scenario 2. Its guarded fixed-FY2025 reset intent is distinct from future-year cleanup. The linked PR therefore does not complete the newly reaffirmed scenario.

Remaining concerns: define exactly which uploaded/draft/submitted/review fields protect a row; trigger cleanup on successful Complete Setup, not checkbox autosave or merely opening/confirming reset; scope explicit false to the correct project/agency/type; retain original actor and actual deletion timestamp across asynchronous retries; stop linked running workflows and reconcile tasks/caches before reporting success; emit one completed audit per actual deletion, retain snapshots/history, and do not duplicate events or recreate deleted rows on retry. Missing creation milestone dates and the no-required-agencies early return must not bypass cleanup. Display-only discrepancy: ticket examples use hyphens while prose requests blank Field Name/From/To; prefer existing blank behavior.

Related: [[M6 FA Setup Monitoring Reconciliation Proposal]] records an older broader soft-deletion proposal whose implementation was reverted; do not import its historical/submitted-record scope into this ticket. No application changes, runtime deletions, tests, or ticket comments performed for this reassessment.

## Uploaded-document preservation clarified — 2026-11-23

User explicitly clarified: preserve monitoring items with uploaded documents, using the existing upload indicator. Scenario 2 is approved business scope, not a question to escalate again; lifecycle/audit/retry risks are implementation responsibilities. No additional business blocker identified within the previously agreed future-year/Complete Setup scope.

Source caveat: both monitoring models expose `isUploadCompleted`, but this is mutable completion state, not proof that documents never existed. APFS `requestAdditionalDocuments` sets it false at `sovops-m6-default/src/workflows/apfs.ts:860-865`; AEFS does the same at `src/workflows/aefs.ts:703-707`. Therefore `isUploadCompleted !== true` alone is not safe deletion eligibility: a previously uploaded item awaiting additional documents must remain protected. The implementation must use authoritative uploaded-document evidence and recheck persisted eligibility immediately before deletion. Do not assume the user meant this particular flag without verifying its semantics. No application edits or runtime verification performed.

## Ref-doc existence guard selected — 2026-11-23

User selected the concrete preservation rule: if a monitoring record already has ref-doc, do not delete it. This replaces reliance on upload-completion flags. Verified `RefDocMonitoringService.loadRefDocs` links by projectNumber, type and the exact `apfsMonitoringId`/`aefsMonitoringId` (`ref-doc-monitoring.service.ts:46-59`). Backend `apfsPreClosingMonitoringService.js:478-484` already queries ref-doc by monitoring ID for a narrower APFS-document eligibility check; that documentType restriction must not be copied into this ticket's any-ref-doc guard.

Proposed guard: any persisted matching ref-doc protects its exact monitoring item, regardless of isUploadCompleted, documentType or sourceType (upload/URL). Conservative interpretation of “already has ref-doc”: do not add an active-only filter to destructive eligibility; even a retained soft-deleted ref-doc protects the item unless the user later explicitly narrows that rule. This is stricter than the UI, which hides deleted documents. A failed query must not be treated as no documents. No ref-doc merely permits evaluating the remaining future-year/Required/protected-history conditions; it does not independently authorize deletion.

Assessment only: source linkage verified; no application implementation, database query, runtime deletion, tests or ticket posting performed.

## Scenario 2 design proposed for review — 2026-11-23

User requested design before implementation. Proposed delta document: `tasks/1535924/SPEC-future-monitoring-deletion.md`, status proposed, no application changes or execution.

Keep Complete Setup as the sole trigger. Extend the existing monitoring-creation child with completion context and a replay-safe cleanup activity before existing creation. Functions owns reconciliation and reuses the audited deletion module from unmerged PR108982 rather than duplicating lifecycle cleanup in the worker. Proposed worker-only endpoint verifies persisted completed FA instance/task/trail and derives the project/actual actor; no arbitrary userId or caller-supplied eligibility. Completion identity and a durable candidate manifest make retries resume the original selection, including items whose source is already absent.

Eligibility remains explicit-false Required for resolved agency/type, future fiscal year, no ref-doc and no existing submission/review evidence. Any matching ref-doc including soft-deleted/upload/URL/any document type protects the item; no active-only or documentType filters. New guard is for automatic scenario2, not a silent change to manual trash/fixed-year reset rules. Missing/ambiguous setup, malformed year or failed queries cannot authorize deletion.

Per-item sequence: acquire mutation reservation, reread authoritative eligibility/documents, save pending audit snapshot, confirm exact linked Temporal executions stopped, refresh cleanup plan, clean only linked work through current persistence/lifecycle policies, conditionally remove source and invalidate caches, finalize one DELETE audit. A shared durable per-monitoring reservation must also cover ref-doc creation/relinking; source ETag alone cannot prevent a document being added concurrently. Interrupted document writes conservatively block deletion; no automatic lock stealing. Existing pending/completed audit recovery must be extended without overwriting original actor/snapshot. Full distributed atomicity is not claimed.

Adapt old PR code to current `workflowIdentity` and notification persistence/history contracts; it is not present in the current checkout and must not be blindly merged as current production behavior. Backend/worker identity permission and endpoint routing are release prerequisites. Verification proposed, not run: APFS/AEFS eligibility/isolation/ref-doc cases, concurrent document write, failure/retry/actor retention, current-year rollover, exact-run identity, old-history replay and disposable local Complete Setup + database/audit smoke. Related: [[M6 APFS AEFS Workflow ID Pattern]], [[M6 Temporal Patching Mechanics]].

## Ref-doc-only eligibility correction — 2026-11-23

User removed the isUploadCompleted=false condition and stated only ref-doc is sufficient. Updated the proposed delta design: ref-doc existence alone is the content-evidence preservation guard; true/false/missing upload flag does not change the result. No extra submission/review-field predicate remains in scenario2; this supersedes earlier preservation rules based on those fields. Project/agency/type scope, successful Complete Setup, explicit false Required, future fiscal year and operational safety/auth/recovery remain unchanged. Manual trash/fixed-year reset rules are not changed. Updated acceptance cases to cover flag independence in both ref-doc-present and ref-doc-absent cases. Design-only correction; no application edits, tests or runtime changes.

## Implementation approved; distributed-write fencing — 2026-11-23

User approved code changes after the ref-doc-only design. Implementation uses isolated `feat/1535924-future-monitoring-deletion` worktrees: Functions base `c8d55e67`, worker `4126e753`, frontend `94888afa4`; original dirty checkouts are not the integration target. Current status: verification and recovery refinements in progress, not deployment-ready certification.

The business predicate remains future UTC FY + explicit false Required in the exact project/agency/type, with any linked ref-doc protecting regardless of upload/submission/review fields. Ref-doc creation, relinking and removal use exclusive invocation identities and conditional document versions. Durable internal manifests in `audit/core-ref-doc` gate acquisition versus writing; recovery fences delayed updates/deletes with document ETags and reconciles receipts from the actual link. Internal manifests do not render as business audit events. Source reservations cannot simply expire or be borrowed by another request for the same document.

Review identified two additional concurrency boundaries: late task/instance/notification/review writes need source reservations, and an older creation activity must not insert after a newer completion's manifest selection. Creation therefore reserves its persisted originating FA lifecycle before preparing inserts; maintenance must preserve those server-owned claims and cannot move an active instance out of its canonical project/definition scope.

A physical source deletion followed by delayed Create cannot be fenced by merely observing that the source once existed. Chosen protocol: retain a permanent, same-partition internal `monitoring-create-fence-<monitoringId>` record; create the business source atomically with an ETag-conditional open-to-committed fence transition. Recovery can close an open fence, and committed/closed fences are never reopened/deleted by supported application paths. The business source can still be physically deleted; the internal identity sentinel is excluded from ordinary monitoring reads. This is one lifecycle fence, not an additional upload/document eligibility flag. Drain old unfenced writers before cutover.

Observed before the final recovery refinements: 90-assertion loopback Functions/Cosmos/Redis/Temporal smoke passed with exact owned-fixture cleanup; native Angular audit-dialog APFS/AEFS rendering and reload passed, including blank unknown deletion date and hidden pending/unrelated-project rows. Full frontend 3,084 tests passed; Functions 3,711 tests passed but configured global coverage failed; worker build and generated-history replay passed. These are local handler/JWKS adapters, parked Temporal runs and generated replay histories, not real Azure identity, deployed-history or full project-navigation certification. Final evidence must supersede these interim counts. Related: [[M6 Temporal Patching Mechanics]], [[M6 APFS AEFS Workflow ID Pattern]].

## Verification refinements and Azure consistency finding — 2026-11-23

A delayed linked ref-doc CREATE was reproduced after recovery had converged the write, a supported hard-delete removed it, and source deletion was admitted. The identity can no longer be physically freed: linked/ever-linked reference hard-delete retains a minimal same-ID, actual-partition tombstone without document payload or monitoring FKs. It is not linked evidence. Ordinary soft-deleted references still preserve their content/FKs and protect the source. Recovery pins Cosmos None separately from null.

Read-only metadata inspection found workflow instance/task/notification partitions `/id`, audit `/itemId`, coordinated core `/projectNumber`, and project `/number`; inspected local containers had no default TTL. Read-only DEV Azure management metadata confirmed the relevant workflow/core/audit partition paths. Worker addressing uses actual SDK metadata, not notification `/to` assumptions. Eligibility/lineage helper suites passed 25 tests after shared fiscal-year parsing and canonical pre-closing identity classification refinements.

Read-only Azure CLI inspection of `ADB-Non-Production` found DEV/TST/REG/FIX M6 Cosmos accounts use Session consistency with one East Asia read/write region. No Azure settings or business data were modified. Source reservations alone do not establish another client's cross-container query horizon. Earlier immediate-read local smoke used vnext accounts whose raw policy was actually Eventual; it is not Strong-consistency or Azure replication certification. [Microsoft consistency documentation](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels) and [override documentation](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-manage-consistency#override-the-default-consistency-level) explain partition-bound session tokens and prohibit upgrading a Session account to Strong per request.

Chosen resolution preserves existing account configuration: successful harmless control CREATE/conditional PATCH acknowledgements in every current physical range, followed by explicit Session queries on that SDK client while business source writers remain fenced. Read-only probes establish routing, not freshness. Opaque session tokens remain SDK-managed. Actual account metadata must show one writer and Session-or-stronger; unsupported topology/capacity or unacknowledged writes fail closed. SDK localhost metadata omissions are handled through its public authenticated HTTP transport, not fabricated policy. An exclusively owned classic emulator on HTTPS18081 reported actual Session/one writer and passed real control Create/Patch, revision refresh and absent-point-read proof with trusted public CA and endpoint discovery pinned off; its disposable probe database was removed. This does not certify Azure replication or authorize rollout. Final-declaration callers now share the canonical owner without changing their separate eligibility or executing historical backfill.

## Final local implementation evidence — 2026-11-23

Implementation is complete in the three isolated ticket worktrees; original checkouts remain untouched. This supersedes the interim verification counts above. The approved ref-doc-only rule is unchanged. Audit actor/snapshot come from persisted completion/source, retries retain one completed event, and pending/unknown outcomes are not shown as completed deletions. Public source/ref reads bypass stale Redis business snapshots; paginated reports exclude private coordination before slicing/counting.

| Surface | Final observed result |
| --- | --- |
| Functions | 3,941 tests passed, 18 skips; 289 passing suites. Coverage command still exits 1. |
| Worker | Build and 1,658 tests passed, 12 skips; 131 passing suites. |
| Frontend | Build and 3,084 full-suite tests passed, 17 skips; 359 focused tests passed. Actual APFS/AEFS Angular audit rendering and reload verified. |
| Session native backend | 159 checks passed; 134 owned identities and 3 exact parked executions cleaned without errors. |
| Compiled worker native | 10 scenarios passed; late children, fresh-read cancellation, lost acknowledgements and atomic source identity fences; 4 exact executions cleaned. |
| Native public paging/counts | 41 assertions passed across APFS/AEFS/ref-doc; 15 fixtures cleaned. Real role extraction with LOCAL unset, not Azure host authentication. |
| Temporal replay | Generated legacy/new/legacy-input/superseded/failure histories passed waiting/pending/completed replay. |

Functions global coverage remains a pre-existing release gate: final statements75.55%, branches65.87%, functions79.12%, lines77.09% remain below80/70/80/80, although all improve on the isolated baseline. Thresholds were not lowered and no tests were skipped to make the gate pass. Scoped production lint passed; existing worker warnings were not suppressed. Correctness/security source reviews approved, including the observed concurrent-probe starvation fix and canonical409 translation of source-delete ETag conflicts.

Evidence is retained in `tasks/1535924/verification.json` and the approved spec. Final backend evidence was `/tmp/1535924-backend-runtime-77a1ab5a-6936-4477-b265-c33dc20dfcf7.json`; test/replay outputs are linked from that manifest. Native HTTP/JWKS and activity transport are trusted local adapters around real services; acknowledgement-loss gates are not actual process crashes/network outages. These checks do not certify live Azure identity/replication, deployed histories or the full M3-backed setup journey. Real application identity/audience/idtyp, supported topology, writer drain and deployed-history verification remain release prerequisites. No commit, push, new PR, deployment, live cleanup or historical backfill was performed. Related: [[M6 Temporal Patching Mechanics]], [[M6 APFS AEFS Workflow ID Pattern]], [[M6 APFS AEFS Deleted Document Visibility]].

## Existing M6 PR dev conflict resolved — 2026-11-24

User reported a conflict in [M6 PR108981](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108981).
This is the older manual-deletion/audit PR, not the unpublished scenario2 implementation above.
Original source76d6a12c4 was integrated with deve799363c9 in isolated worktrees.
The one textual conflict in `ProjectDetailComponent.openAuditTrailDialog` combined independent
monitoring project scope and FM Team nomination's FM Activity Setup audit. The standalone dev
APFS path also retains explicit project scope and puts live IDs in `itemIdsByContainer`, avoiding
the reader's intentional empty-global-ID short circuit that otherwise hides deleted-only history.

Final source `34f870b8d702f7f7b3ad8c89c6e774a28c22e157` was normal-pushed to the same
`feature/1535924-monitoring-audit` branch. Normal ESLint/Prettier hooks ran; seven unrelated
formatter-only dev changes from the initial merge were removed through a scope-preserving
follow-up merge, without skipped hooks or rewritten published history. Final net scope remains
17 original feature files,258insertions/58deletions. Azure readback confirms Active and successful
merge preview against deve799363c9; PR was not completed or deployed.

Verification:final full frontend3079 tests passed/17 skips;132 focused tests, production build,
scoped lint/format and normal hooks passed. Existing budget/CommonJS warnings remain.
Seven real-Chrome smoke cases invoked the production-compiled audit handler: deleted-only/live
APFS, AEFS, financial-accounting isolation, combined team/activity, activity disabled and
foreign-project failure. Local dependency fixtures were used; this is not authenticated project
navigation or dialog rendering. Owned browser/server/scaffolds were cleaned. Evidence screenshot:
`/var/folders/00/vnskhrc17_b2sgfgdj30l5_w0000gn/T/omp-sshots-15da24cbc1679ccb.webp`.
Related worker test-only follow-up: [[M6 Operations and Testing]], DEV PR112592.

## Existing Functions PR dev conflict resolved — 2026-11-24

[Functions PR108982](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/108982)
was updated on the same `feature/1535924-monitoring-audit` source branch to
`a47686065d83c09bd9c6f74e8466610de6d5ffc2`. The tested merge incorporated dev
`d7425738032b0209822e4bbe8ea8883c61fef01a`; final Azure readback reports Active and successful
merge preview against subsequently advanced dev `93da368dc6bc892218010ff9c939cca0cc5452b9`.
Final PR scope is15files. No force push, skipped hooks, scenario2 import, completion or deployment.

Three conflicts were composed semantically: retain dual createdAt/legacy-_ts cursor streams and
saved-project attribution; filter incomplete operation statuses in SQL before stream OFFSET/LIMIT;
retain the target's already-fixed fake-timer test at its moved path; keep legitimate early utility
routes and one request-name declaration while removing the old nondeveloper cleanup403bypass.
The reset test has no remaining net change relative to dev.

Verification:217focused tests/9suites passed; full3724tests/275suites passed with18existing skips.
Scoped ESLint/Prettier and mandatory normal related-test/lint/format commit hooks passed.
The full suite used isolated reference dev37877ba via M6_REFERENCE_ROOT; an initial stale sibling
reference caused two missing Financial Management Review Report option assertions, resolved by
the correct dependency checkout without changing tests or reference data.

Native exported Core/APFS/AEFS handlers passed actual Cosmos/Redis/Temporal checks with real
published FM-team membership: nonmember403, original actor/full snapshot/prior history retained,
alternate-member retry with exactly one completed Delete, exact linked-run termination,
unrelated-run preservation and scoped cache/child removal. Actual dual-stream report SQL excluded
28noncompleted records before paging and returned7visible records across pages2/2/2/1 without
missing/duplicates; project attribution survived source deletion. All owned databases,17Redis
fields,4Temporal histories, Docker/services, harness and CA were cleaned.

| Coverage metric | Observed | Unchanged gate |
| --- | ---: | ---: |
| Statements | 74.52% | 80% |
| Branches | 64.13% | 70% |
| Functions | 77.64% | 80% |
| Lines | 75.82% | 80% |

All tests pass but test:ci still exits1 for these global thresholds; no CI-green claim.
Native evidence `/tmp/108982-native-smoke-evidence.json` uses actual handlers and synthetic bearer
claims through real decode/RBAC helpers, not Functions Host/key/JWKS enforcement or cloud
replication certification. Source verification does not certify the later dev merge-preview tree.
Resolution evidence is also recorded in PR thread642075. Related: [[M6 Operations and Testing]].

## Alex's failed Scenario 2 — 2026-11-24

[Alex's comment20348203](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1535924/comments/20348203),
created09:02UTC, reports Scenario1 manual-trash audit PASS for migrated/new projects, but
Scenario2 future-row cleanup FAIL on REG project `E-053276-002`, agency
`Tripura Urban Planning & Development Authority`, user `i1r`.
The four attached screenshots show persisted APFS/AEFS Required Yes→No changes and surviving
monitoring rows. They do not establish absence of linked ref-docs or a second successful
Complete Setup after reset/untick; do not mutate REG to confirm the reported failure.

Fresh ADO readback confirms the older PRs completed into dev: M6 PR108981 at
`3186f85afd243b3aed1636af38f72fbd7bc7a536` (02:35UTC), Functions PR108982 at
`f2c2f5a33b7cb92f8697aa06df4d7d23d5492005` (02:59UTC), worker PR108983 at
`e8e77ea654df887068c8e6f07bdcc058f9b57b2f` (02:13UTC).
Their descriptions explicitly exclude automatic future-year deletion. This supersedes the
earlier Active/merge-preview observations above, not the unpublished Scenario2 status.

Fresh remote worker dev source confirms `createApfsAefsMonitoring` calls only creation, with
no reconciliation activity. `createMonitoringRecordsForType` filters Required===true, then
returns immediately when none remain (`fa-monitoring-creation.ts:148-153`); it does not
remove existing rows for deselected agencies. The setup hook dispatches after completed,
noncancelled setup, not on checkbox autosave. The separate local worker worktree contains
the missing persisted-completion/reconciliation hooks, absent from current remote dev.

Executed the fresh remote dev production activity through TypeScript transpilation/VM with
in-memory external adapters: Required=false for both types, currentYear2026, existing
FY2027 APFS/AEFS rows and no linked ref-doc fixtures. Actual: both rows remain; queries
touch only project, workflow instance and financial-accounting; returned workflow-start
lists are empty. Expected remaining eligible rows0, actual2: red-capable runtime probe
confirms missing cleanup, not merely an audit-dialog display issue. No live REG access,
deployment, application edits, permanent tests or data mutation were performed. REG binary
and exact row/reference eligibility were not independently certified.

Required delivery is the already-approved Scenario2 integration, not another manual-trash
fix: after successful Complete Setup, delete only exact project/agency/type rows with explicit
false Required, FY strictly greater than current UTC year and no linked ref-doc; retain
isUploadCompleted-independent evidence semantics and truthful actual-user Delete audit.
Alex highlighted2026–2031, but under the agreed2026 clock FY2026 stays; only2027 onward
can qualify. Retest must complete setup again and check authoritative ref-doc existence.
The earlier implementation handoff did not distinguish local completion from merged delivery
clearly enough. Related: [[M6 Operations and Testing]], [[M6 Temporal Patching Mechanics]].

## Scenario2 PRs published to dev — 2026-11-24

User authorized PR publication, not merge/deployment. Separate fresh-dev integration branches
`fix/1535924-scenario2-dev-20261124` preserve the original dirty worktrees.

| Repository | Active dev PR | Source commit |
| --- | --- | --- |
| Functions | [112750](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112750) | `b448a83fddb30e2272b792d819f09cd6ee566b83` |
| Worker | [112749](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112749) | `648871b3e2fc562f3bd6dc182aaf72fcb5b12826` |
| Frontend | [112748](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112748) | `9ff821ff8faf1f3b4a01fb2880910df62a418004` |

ADO final readback: all Active/non-draft, target `refs/heads/dev`, mergeStatus3/successful,
auto-complete off, linked ticket1535924 and cross-linked companion PRs. Tested dev bases were
Functions483e6af8, worker6c6de591 (including PR112592), frontendaaade6b33. This supersedes
the earlier unpublished-only status; it does not mean dev or REG has the feature yet.

Final integration tests: Functions4,052 passed/18existing skips/292suites; worker1,657/12/
131suites with build and five generated replay variants; frontend3,084/17 with production
build and53focused audit tests. Scoped lint/format and normal commit hooks passed. Existing
Functions coverage gate remains failing: last measured before final security additions,
with4,040tests passing and75.36/65.83/78.92/76.87percent versus unchanged80/70/80/80gates;
no final remeasurement or CI-green claim. Existing frontend build/worker lint warnings remain.

Fresh-dev source review exposed two maintenance bypasses absent from the original inventory:
exact duplicate Apply directly deleted sources, and generic audit maintenance could retarget
saved cleanup plans or erase durable ownership. Both are fixed through canonical source
hard-delete refusal and protected submitted/persisted audit-operation guards; dry-run/per-item
failure reporting and ordinary historical audit maintenance remain. Final correctness/security
source reviews report no remaining Required/Critical findings.

Native integrated smoke passed44checks through the compiled worker activity, real loopback
HTTP/JWT verification and actual owned single-writer Session Cosmos/Redis/Temporal:
eligible future rows physically removed despite upload/submission/review flags, reference/
current/prior/required/foreign-project preservation, exact split-run termination with unrelated
run preserved, original actor/full snapshot/prior audit, cache invalidation, notification read
history and no duplicate Delete on same-completion retry. Initial owned capacity/incomplete
split fixtures were corrected; an earlier visibility dependency failure failed closed.
No production guard was weakened. Owned emulator/services/executions/Redis fields/scaffolds
and browser tabs were cleaned. Evidence: `/tmp/1535924-scenario2-pr-native-evidence.json`.

Actual compiled Angular audit component/processor/shared table rendered APFS/AEFS confirmed
dates and blank unknown deletion timing, blank lifecycle field cells and hidden pending rows.
[Screenshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/3bbba296-0547-4526-bfca-6333582fba93?fileName=1535924-scenario2-audit-unknown-date.png)
is included in the frontend PR. Its API inputs and native app credentials/JWKS were local
fixtures/adapters, not live Azure identity, Functions Host, deployed-history or full M3 setup
journey certification. Backend guards and truthful frontend must precede patched worker
activation; verify topology/principal/history and drain unfenced writers. No live cleanup,
historical backfill, merge or deployment performed. Related: [[M6 Operations and Testing]].


## README changes removed from PR scope — 2026-11-24

At the user's request, Functions/frontend READMEs were restored exactly to their
pre-PR dev versions and published as README-only commits `8716a92de9bd10104cab422191b5aeed3452a75b`
and `7bc76f9557b0b40dbd025ebab74ce031db340553`. Remote PR112750/112748 file lists
confirm README is absent; remaining scopes are67/5files, both Active targeting dev
with successful merge previews. Worker PR112749 already had no README changes.
Code, tests and worker characterization documentation remain unchanged. No test or
build rerun for documentation-only reversions; normal commit hooks were retained.


## Why the worker PR is large — 2026-11-24

User questioned Temporal PR112749's size. Measured actual committed diff
`6c6de591..648871b3`, rather than treating all added lines as workflow logic:

| Group | Files | Added lines | Removed lines |
| --- | ---: | ---: | ---: |
| Workflow orchestration | 2 | 43 | 7 |
| Other production code | 18 | 2637 | 638 |
| Logic tests | 20 | 7014 | 328 |
| Scripts, docs and configuration | 6 | 676 | 31 |

The core trigger forwards the persisted completion task/trail, invokes Functions
reconciliation before existing creation, and patches command changes for legacy
Temporal replay. The worker does not duplicate the destructive business owner:
Functions validates eligibility and performs deletion/audit.

Most extra production code is a chosen cross-cutting write-admission/recovery
protocol, not additional BA conditions. FA creation reservations prevent an old
setup's delayed writer inserting after a newer cleanup selection; permanent
source fences prevent same-ID resurrection; linked activity reservations prevent
late task/notification/review/disbursement writes after source deletion.
`cosmos-service.ts` applies admission at the shared worker persistence seam.
Partition/Session visibility helpers address correct conditional-write location
and cross-container authority reads; app-only HTTP transport authenticates the
cleanup/recovery owner. Tests exercise interruption, concurrency and recovery.

Tradeoff: this is broader than a small after-Complete-Setup hook and affects
monitoring persistence, not merely workflow orchestration. The invariants justify
addressing concurrent writers, but passing tests does not establish that every
abstraction is the minimum necessary design. If split for review, write-admission
guards must land before enabling the destructive trigger; do not reduce diff by
silently dropping the ref-doc/concurrent-writer preservation guarantee.
This explanation changed no implementation or PR.

## Simple restoration after merge/revert — 2026-11-24

The user rejected the broad worker/persistence implementation and explicitly chose keep-it-simple.
This decision supersedes the preceding write-fence/recovery requirements, including their atomic
concurrent-writer guarantee. Business eligibility, actual actor and truthful audit remain required.
Source ETags plus current setup/reference rechecks do **not** make separate ref-doc writes atomic.

| Repository | Replacement dev PR | Source | Files |
|---|---|---|---:|
| Functions | [112787](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112787) | `1e61df92` | 10 |
| Worker | [112785](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112785) | `7e5cc477` | 10 |
| Frontend | [112786](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112786) | `a24e805f` | 5 |

All three are Active, target dev, link1535924, have successful merge previews and auto-complete off.
Worker/frontend originals112749/112748 were merged and reverted; backend original112750 remained
Active and is now Abandoned, retaining its original commits and description under a supersession note.
Original dirty worktrees were preserved. No merge, deployment, live cleanup or historical backfill.

### Minimal implementation and retry correction

- Functions retains one focused app-authenticated reconciliation and the existing audited deletion
  owner. Require exact project/agency/type, explicit false Required, valid future UTC FY and no linked
  ref-doc. Any URL/upload/untyped/soft-deleted reference protects; upload/submission/review flags do not.
- Worker changes only five production files: persisted completion capture, patched monitoring child,
  activity export, focused activity and existing-identity HTTP adapter. Creation, due dates, system
  audit, shared Cosmos persistence and PR112592 retry behavior remain unchanged. Preserve all three
  previously deployed patch IDs and the previous creation-command completion payload for replay.
- A failed/retained automatic attempt A must not permanently block validated completion B or an
  ordinarily authorized eligible manual deletion. The existing owner archives unchanged-source A as
  non-successful `superseded`, preserves actor/snapshot/cleanup identities, then conditionally establishes
  B. Interrupted archive/replace is idempotent. Never reassign completed or source-absent pending A.
  The latter completes under its original actor with an unknown deletion time; the small audit UI
  renders that completed event's Date blank. Non-completed archives stay out of successful Delete views.
- No README, dependencies, shared write fences, creation reservations, visibility barriers, maintenance
  rewrites, notification/final-declaration changes or generic recovery endpoints.

### Verification of the replacements

| Package | Focused passed | Full passed | Existing skips | Build |
|---|---:|---:|---:|---|
| Functions | 173 | 3776 | 18 | JavaScript; not applicable |
| Worker | 85 | 1284 | 12 | Passed |
| Frontend | 53 | 3084 | 17 | Passed with existing warnings |

Scoped lint/format passed; worker retained seven unsuppressed Temporal warnings and no lint errors.
Independent source correctness/security reviews cleared after handoff/create-collision regressions.
Five generated real-source history variants cover reverted legacy, actual previously merged worker,
new, superseded and failure paths at pending/waiting/end boundaries.

Actual compiled worker activity → HTTP/JWT verification → owned Session Cosmos/Redis/Temporal passed
33 checks: real DELETE204 acknowledgement loss, same-completion original-actor/snapshot unknown-date
recovery, ordinary AEFS deletion, current/prior/Required/foreign-project/ref-linked protections, untouched
references/prior audits, cache invalidation, exact split executions and later retry idempotency.
Actual compiled Angular component/processor/shared table passed APFS/AEFS date, actor/section,
lifecycle/pending visibility and console checks.
[Audit screenshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/07469f91-1cbb-4af5-8ebb-986ea76c0286?fileName=1535924-simple-restored-audit.png).
Owned services/container/fields/tabs and throwaway scripts were removed.

Limits: generated local application credentials/JWKS, parked runs, fixture browser API and generated
histories are not live Azure identity, Functions Host, deployed history exports or a full M3 Complete
Setup journey. An owned classic emulator crashed Exit139; a restart and targeted harness diagnostics
produced the final passing stable-source run without production changes. Previously failing Functions
global coverage gate was not remeasured or weakened. Deploy/configure the companion Functions endpoint
before enabling the worker. Residual simultaneous ref-doc upload race is explicitly accepted by this
simpler design, not silently solved. Current receipts: `tasks/1535924/verification.json` →
`simpleRestoration`; earlier broad-integration results are historical only. Related:
[[M6 FA Setup Future Due Dates After Reset]], [[M6 APFS AEFS Deleted Document Visibility]].

### Why the minimal replacements still touch several files

The file count reflects the chosen cross-repository ownership and supporting verification, not
the complexity of the Required/future-FY/ref-doc predicate.

| Repository | Runtime files | Logic-test files | Replay scripts | Existing docs | Total |
|---|---:|---:|---:|---:|---:|
| Functions | 5 | 4 | 0 | 1 | 10 |
| Worker | 5 | 3 | 1 | 1 | 10 |
| Frontend | 4 | 1 | 0 | 0 | 5 |

Worker owns when to reconcile after persisted Complete Setup, before creation. Functions owns
eligibility and reuses the existing manual-deletion audit/cleanup implementation; duplicating that
implementation in the worker would create two deletion owners. This choice adds an authenticated
HTTP seam and configuration. Frontend changes only render truthful unknown deletion time; they do
not decide eligibility. Retry/handoff and briefly deployed workflow-history compatibility add
implementation independently of the simple business predicate.

Not every split is mandatory: source search finds `postFaMonitoringReconciliation` has only one
production caller, `activities/fa-monitoring-reconciliation.ts`. Separating the small HTTP adapter
into `services/fa-monitoring-reconciliation-client.ts` is an organizational choice, not a Temporal
requirement. Combining it with the activity is a simplification candidate, not an applied change.
File count is not a sufficient defense of architecture; avoid treating all current files as the
irreducible minimum. This explanation changes no code or PR.

## Original full restoration selected after simple — 2026-11-24

The user explicitly chose “Khôi phục bản original phức tạp” when asked to distinguish restoring the
original full code from removing all changes. This supersedes the preceding simple implementation.
Existing PR IDs and branch history were retained; no force-push or additional PRs.

| Repository | Existing dev PR | Restored source | Original feature snapshot | Files |
|---|---|---|---|---:|
| Functions | [112787](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112787) | `a9dc5254` | `8716a92d` | 67 |
| Worker | [112785](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112785) | `2489babd` | `648871b3` | 46 |
| Frontend | [112786](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112786) | `a24e805f` unchanged | `7bc76f95` feature paths | 5 |

All Active into dev, successful merge previews, auto-complete off, linked1535924 and no README delta.
Normal follow-up commits reverse the simple delta and restore the exact original feature, not a new
design. Functions' complete staged tree matched its original snapshot before commit. Worker differed
from its original only in the three intended advanced-dev subject-link/notification-mail files from
PR112369; dev26835ccb was merged and preserved. Frontend already exactly matched the original feature,
so only metadata changed. Historical branch suffix `simple-restore` was retained to preserve PRs.

Restored original reconciliation/recovery, source/ref-doc/linked-writer admission, permanent identity
fences, creation reservations/manifests, Cosmos partition/visibility controls, maintenance protection,
tests/tooling/existing docs and original package manifests. Simple-only HTTP adapter and automatic
superseded-attempt archive/handoff are removed. Original creation uses completion context again.
Business eligibility remains exact scoped false Required/future UTC FY/no ref-doc, independent of
upload/submission/review flags. Prior actor/snapshot/audit and references remain protected.

| Package | Focused tests passed | Full tests passed | Skipped tests | Build |
|---|---:|---:|---:|---|
| Functions | 540 | 4052 | 18 | JavaScript; not applicable |
| Worker | 306 | 1657 | 12 | Passed |

Scoped lint/format passed; worker retains forty unsuppressed warnings and zero errors. Original five
generated replay variants passed; additional simple7e5cc477 history replayed through restored workflows
at waiting/pending/completed boundaries. Frontend tests/build/browser were not rerun because its code
is identical; existing APFS/AEFS audit UI evidence remains applicable to that same source.

Actual restored compiled activity → HTTP/JWT → original lifecycle/visibility controls on owned Session
Cosmos/Redis/Temporal passed40 checks. Verified eligible APFS/AEFS deletion, protected source/reference
ETags, actual actor/full snapshot, prior audit, cache invalidation, permanent creation fence, exact split
termination/unrelated execution retention, notification read-history retention and idempotent manifest
retry. Actual guarded source creation refuses a deleted ID; actual reference admission refuses linking
the deleted source. Owned container/services/executions/Redis fields and temporary script/CA removed.

Limits remain: generated local credential/JWKS adapters and parked runs are not live Azure identity,
Functions Host, production history exports or full M3 journey certification. Verify real principal/
audience, single-writable-region Session-or-stronger topology, deployed histories and drain unfenced
writers; deploy guarded persistence before trigger activation. Known global Functions coverage gate
was not rerun or weakened. No merge/deployment/live cleanup/backfill.

Old112750 stays Abandoned to avoid duplicate PRs; closed informational thread642923 records the latest
choice and points to the current restored implementation while keeping original history. Current
receipt: `tasks/1535924/verification.json` → `originalFullRestoration`; prior `simpleRestoration`
is explicitly historical. Related: [[M6 FA Setup Future Due Dates After Reset]],
[[M6 APFS AEFS Deleted Document Visibility]].

### Plain-language execution flow of the restored full implementation

The business path is small; the additional implementation coordinates concurrent writers and
interrupted work across worker/Functions/Cosmos. This is an architectural choice, not additional
Required/ref-doc business rules or an intrinsic Temporal requirement.

```mermaid
flowchart TD
  A["Complete Setup persisted successfully"] --> B["Worker starts monitoring child"]
  B --> C["Child calls Functions reconciliation"]
  C --> D{"Scoped monitoring eligible for deletion?"}
  D -->|No| E["Retain that record"]
  D -->|Yes| F["Reserve source; snapshot and pending audit<br/>Stop exact workflows; retire linked work<br/>Delete source; complete audit"]
  E --> G["Finish cleanup selection"]
  F --> G
  G --> H["Worker runs existing creation for required monitoring"]
```

Eligibility: exact project/agency/type, explicitly false Required, valid future UTC FY and no linked
ref-doc. Any upload/URL/untyped/soft-deleted reference protects; upload-completion/submission/review
flags are irrelevant to this automatic predicate. Functions derives project/actor from the persisted
completion task/trail; worker sends completion identity, not arbitrary IDs or actor overrides.

| Term | Plain meaning |
|---|---|
| Manifest | Persisted work list/progress so cleanup/creation retries know which items are already handled. |
| Reservation | Logical application-level ownership; conflicting upload/activity work prevents deletion from proceeding, rather than being ignored. Not a global database lock. |
| Fence | Permanent identity guard that refuses delayed recreation of a deleted source; linked-work tombstones also prevent insert-once recreation. |
| Recovery | Verify uncertain interrupted ownership, then resume the same operation. It does not restore physically deleted data or blindly unlock based on elapsed time. |

The cleanup child starts only after Complete Setup has persisted. A successful setup status is
therefore not proof cleanup has finished; child failure does not roll setup back. Normal reconciliation
activity failures retry up to three attempts and prevent subsequent creation. A superseded setup also
skips stale creation. A process death can leave an unknown executor claim; original recovery routes
must verify it rather than automatic age-based claim theft. Frontend only renders audit.

The wider file impact exists because ref-doc writers, source creation and background activity writers
must participate in admission/fences too; protecting only the deletion method would leave bypasses.
Core source reading order: `fa-reporting-auditing-setup.ts:74-140`,
`create-apfs-aefs-monitoring.ts:31-53`, `monitoringReconciliationService.js:133-277`,
`monitoringDeletionService.js:341-717`. No code/PR changes or checks rerun for this explanation.

### Actual Functions Host and runFunc local test — 2026-11-24

At the user's request, changed only `m6/src/environments/environment.development.ts` to
`runFunc: true` (uncommitted local runtime change) and launched real `func start` from restored
Functions worktree source`a9dc5254`. Core Tools4.14.0 / Host4.1052.200.26352 reports Running at
http://localhost:7071. Owned Azurite serves real Host storage; registered background timers are
disabled through process environment, not production edits. Existing frontend4200/worker remain.

Authenticated dedicated visible browser verified real localhost API routing: CORS204, reference/
metadata/ruleset/core/M6Merged/PPR200 and actual All Projects rows rendered. Empty My Projects was
only an assigned-user filter; selecting All Projects loaded real local data. This is actual Host
and frontend routing proof, not the earlier Node HTTP wrapper and not completed cleanup E2E.

Actual runtime findings, with remaining blockers and resolved setup issues:
- Actual Host POST to a nonexistent non-mutating reconciliation probe returns503. Host reason:
  `Monitoring worker authentication is not configured`. Required app tenant/worker principal/audience
  are absent from Functions settings; worker scope/principal/local app credentials are absent too.
  Worker URL is now supplied as localhost7071 at runtime; actual application credentials are required.
- Configured local Cosmos http://localhost:8081 actually reports Eventual. Calling original production
  visibility guard against it returns409 requiring single-writable-region Session-or-stronger.
  Existing local account policy was not changed or the guard weakened.
- Resolved the old-worker issue without replacing user worker18397 (`f6ff7f64`, default queue).
  Restored source`2489babd` now runs as`real1535924-restored-worker` on isolated queue
  `1535924-real-host` in namespace`m6-default`; actual Temporal API reports one workflow poller.
- Browser also observes refused SignalR localhost3000 negotiation; no console-clean claim.

Did not click Complete Setup/reset/delete on existing projects: setup would persist before the
known blocked cleanup. No cloud provisioning, authentication bypass, policy change, PR change or
fake success. Real Host service`real1535924-functions-host-v2`, owned storage
`real1535924-azurite` and restored worker`real1535924-restored-worker` remain running for the user's
requested local testing; `runFunc` stays true. Host uses the same isolated task queue.
Current receipt: `tasks/1535924/verification.json` → `realFunctionsHostLocalRun`.

The original platform entrypoint hardcodes queue`default`, so local queue isolation uses temporary
`/tmp/m6-real1535924-worker.cjs` with the actual compiled production `register()`, workflows,
130 activities and interceptors, not business mocks. Platform source is untouched. V2 Functions
start/reply handlers honor `TEMPORAL_TASK_QUEUE`; Host was restarted with the isolated value.
Actual All Projects UI/API200 was re-observed after alignment. Fresh disposable workflows can use
this queue; old default-queue histories still belong to the preserved user worker. Remaining hard
blockers are real application authentication and supported Cosmos consistency, not worker version.


## Alex comment investigation after rollback — 2026-11-25

Read work item1535924 revision59 and all11 comments. Alex comment20348203 reports manual deletion
and audit passed for migrated/new projects, but future rows remain after reset and deselection.
Maria comment20348726 explicitly preserves the row with30-Sep-2026 due date. Its screenshot shows
FY2026, Not Yet Submitted, with no actual submission date. Do not describe30-Sep-2026 as an actual
submission. Alex's highlighted block includes FY2026–2031; FY2026 is outside the approved future-year
deletion scope. FY2027–2031 remain candidates only if their exact Required/ref-doc conditions pass.

Fresh Azure DevOps reads show Functions112787 and worker112785 Abandoned, both closed on
2026-11-24 around16:09–16:10UTC. Frontend revert112800 is Completed with merge7c5b5597.
These live records supersede the earlier Active-PR statements in this page and verification receipt.
The PR descriptions still describe restoration and must not override actual status.

Fetched origin/dev in all three repositories without changing checked-out files. Worker origin/dev
completion hook still starts createApfsAefsMonitoring without reconciliation context. Worker dev
history contains the merge and subsequent revert of112749/112776. Backend dev history retains
manual audited deletion108982, not the abandoned full reconciliation change.

Attempted read-only REG access at Alex's E-053276-002 setup URL. Browser redirected to ADB Modern
Authentication, so current deployed build, Cosmos records and workflow outcomes were not inspected.
No Complete Setup, reset, business delete, application edit, PR update or deployment was performed.
Ask the user whether to implement a fresh scoped fix after rollback or only prepare a ticket reply.
Do not silently revive abandoned PRs. Related: [[M6 FA Setup Monitoring Reconciliation Proposal]].

## Fresh dev fix with concurrent uploads — 2026-11-25

The user selected “Sửa mới từ dev” instead of reviving the abandoned implementation, then selected
“Bảo vệ upload đồng thời” after the read-before-delete race was explained. These choices supersede
the older simple-versus-full restoration decisions. After local verification, the user requested new dev PRs.

Fresh worktrees are `.worktrees/functions-1535924-fresh` at dev483e6af8,
`.worktrees/worker-1535924-fresh` at dev26835ccb, and `.worktrees/m6-1535924-fresh` at dev7c5b5597.
All use local branch `fix/1535924-concurrent-upload-dev-20261125`.
The existing audited deletion owner and creation child remain the boundaries. Successful persisted
Complete Setup passes exact instance/task/trail identity to one service-authenticated Functions
reconciliation before creation. Checkbox autosave/reset alone do not delete. No backfill.

The confirmed business rule remains exact project/agency/type, explicitly false Required, valid
strictly future UTC year, and no exact ref-doc. FY2026 stays in2026. URL-only, untyped and soft-deleted
refs protect. Upload/submission/review flags do not add exceptions. The actual persisted completer
and complete source snapshot remain in the stable per-item Delete audit; old history is preserved.

The scoped concurrency protocol stores permanent reserved guards in the same ref-doc project
partition. Reference writes validate the authoritative source/project and atomically replace guard
revisions with the reference. A deletion claim establishes the partition Session horizon before
checking all exact refs. Late prepared uploads fail instead of orphaning. Public, bulk and
maintenance paths share that boundary and cannot expose or mutate reserved guards.
This does not restore the former global task/notification/source fence and reservation framework.

Independent review found that cancellation must precede Temporal termination, not merely physical
record cleanup. Two regressions failed before correction. Final eligibility and the audit ETag CAS
`cleanupStarted` now occur before the first irreversible action. A durable cancellation releases
the guard without terminating the retained execution. Admitted retries finish the original
authorization. Same-owner overlapping cancellations cannot strand uploads.

Actual native proof passed30 checks using the SDK, an owned single-writer Session emulator, Redis,
exact Temporal termination, HTTP/RSA/JWT and the compiled worker activity. It exercised delayed
upload, lost upload/deletion acknowledgements, changed pre-admission eligibility, overlapping
cancellations, exact protected refs, actor/snapshot, retry uniqueness, and unknown deletion time.
The ordinary SDK resolves missing point reads with status404 and no resource; the guard now handles
that confirmed absence explicitly. Production capability checks remain fail-closed.

Worker full suite passed1286 with12 skipped and build passed. Seven generated legacy/historical/
current parent-child replay variants passed. Frontend processor6 tests and production build passed.
Actual Chromium audit rendering showed confirmed dates, the actual actor, `No Data` for unknown
deletion time, and no pending row. Temporary UI entry files were removed. Guard and
deletion/orchestration independent reviews PASS.

Functions focused190 tests pass. Full suite has3791 passing,18 skipped and2 FMAP source-option
failures; both also fail untouched dev483e6af8. The cleanup-script top-level-await lint error also
reproduces at that base. No unrelated test/reference, coverage gate or lint suppression was changed.
Worker warnings and frontend bundle/CommonJS warnings remain.

Proof uses local signing/token adapters and actual raw emulator topology because the SDK omits
localhost locations. It is not Azure Functions Host, live identity, replication-lag, deployed-history,
or full M3-backed setup certification. Deployment requires Entra app-token `idtyp`, supported
single-writer Session-or-stronger metadata and draining unfenced writers. REG remains login-blocked.
Owned databases/fields/runs were cleaned; owned proof services were stopped.
Current receipt is `tasks/1535924/verification.json` → `freshDevConcurrentUploads`.
Related: [[M6 FA Setup Monitoring Reconciliation Proposal]].

## Fresh dev PR publication — 2026-11-25

Published [Functions112811](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112811)
at2a5b70c6, [worker112810](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112810)
atfca6b98d and [frontend112812](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112812)
atf1d46a02. Remote changed-file counts23/10/2 match the scoped worktrees; no README.md edits.
All target dev, are Active/non-draft, link1535924, and have successful merge previews.
Auto-complete stays off. Companion links, verification limits and baseline failures are in Markdown
descriptions. Frontend includes the verified Chromium screenshot.

Deslop inspection needed no code edits. Existing verification applies to the identical committed
implementation; no new test/runtime result is claimed for publication. CI was not monitored,
merge and deployment were not performed, and abandoned PRs were not revived.
Spec, receipt, memory and index now point to this PR set.

## Ad-hoc tooling boundary clarification — 2026-11-25

The user confirms the app does not call `internal-dev/hardDelete` or other `internal-dev` endpoints.
These are dev-team ad-hoc repair tools, not application paths. The published changes in
`hardDelete.js` and `importTestData.js` are additional maintenance safeguards, not prerequisites
for the normal Scenario2 app flow. Shared Cosmos helpers remain the app persistence boundary,
and tools using those helpers also inherit its guards. Direct SDK repair concurrent with live
reconciliation requires separate operational coordination.

No code, PR or verification result changed during this clarification. Do not infer approval to
remove all maintenance safeguards from a statement about who calls the tools.

## Direct worker ownership after network isolation — 2026-11-25

The user states the worker has no permission or network path to Functions. The HTTP callback and
new tenant/audience/service-principal configuration were invalid assumptions, not requirements.
The corrected `reconcileFaMonitoring(identity)` uses existing worker Cosmos/Redis/Temporal clients.
It preserves the completion identity, patch IDs and creation barrier. No Functions gateway,
token, callback or `FA_MONITORING_*` settings remain.

Functions retains only six app ref-doc guard implementation/test files. Manual deletion,
`internal-dev/hardDelete`, import/export and maintenance tools are restored to dev. Ad-hoc tools
are never called by the app; raw repairs must not overlap cleanup. Deploy Functions guards first
and drain older unfenced app writers before enabling worker cleanup.

Two required independent-review findings were reproduced and fixed:
- Same-owner overlap could use an earlier source read to fabricate deletion time after a404.
  Timestamp now comes only from an acknowledged successful source DELETE, before cache awaits;
  lost acknowledgements and404 completion preserve unknown time (`null`).
- Admitted cleanup could strand when its final FA setup row disappeared. Both types' saved
  admitted/terminal intents now resume before fresh setup validation. Confirmed missing authority
  then returns `superseded`, skipping creation. Fresh missing and ambiguous/failed reads fail closed.

Final local evidence is38 compiled-activity assertions using two independent actual Session SDK
clients, real Redis and exact legacy/split Temporal runs, with zero Functions requests. Includes
prepared/committed upload races, overlap/cancellation, exact child partitions, cache invalidation,
actor/snapshot/history, and source-absent retry after all FA rows disappear. Owned fixtures and
proof services were cleaned/stopped. Worker1301 tests pass with12 skipped; build/scoped lint and
seven generated replay variants pass. Reduced Functions3764 pass with the same two baseline FMAP
failures and18 skipped. Frontend source and its six tests/build/Chromium evidence are unchanged.

DirectFinalGuard and DirectFinalCleanup independently report PASS without mandatory findings.
Native proof restores authenticated actual localhost account metadata omitted by SDK normalization;
no production bypass exists. This is not live cloud identity/audit permission, replication-lag,
full M3 journey or exported deployed-history certification.

Correction commits are Functions`1183d155f1a2d49898cce55b5dc25c9950e7526d` and
worker`232d5929b9116a1caea62a6633d86a2ae52bc737`. PRs112811/112810 were temporarily draft and are
now Active/non-draft, as is unchanged frontend112812 atf1d46a02. ADO readback confirms sources,
dev targets,1535924 links, successful merge previews, auto-complete off and scopes6/15/2.
Descriptions now explain direct ownership; no README.md/platform/env changes. CI was not monitored.
Receipt `tasks/1535924/verification.json` → `workerDirectReconciliation`.
Related [[M6 FA Setup Monitoring Reconciliation Proposal]] and [[M6 FA Setup Future Due Dates After Reset]].

## DEV and REG deployment request — 2026-11-25

ADO confirms PRs112811/112812/112810 Completed and their merge commits were the current dev heads.
The assistant did not merge them. Queue parameters select only DEV and REG with explicit false
for all other environments. Each self resource pins `refs/heads/dev` and its observed merge SHA.

| Component | Run | Pinned dev merge | Verified state |
| --- | --- | --- | --- |
| Functions | [455472](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=455472) | `65725843ee644c43d5fe384f6aa004dffee13f13` | DEV/REG stages succeeded |
| Frontend | [455473](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=455473) | `254fac574d131cff5e0731593fe7a49e7f30bc57` | In progress at readback |
| Worker | [455479](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=455479) | `9d5da306f235eae66ccff0e63a766d50b83adfb3` | In progress at readback |

Functions and frontend queued first. Actual Functions DEV/REG stage success was observed through
the build timeline before worker queued at02:16:19Z, preserving the app-guard-first rollout order.
Readback verified branch, versions and environment parameters for all three runs. No stage skips,
YAML overrides, policy bypass, additional merge or direct business-data operation was introduced.
No final frontend/worker deployment success, authenticated application health or exported deployed
history compatibility is claimed. Related [[M6 Operations and Testing]].

## Whole-feature PRD promotion — 2026-11-25

The user requested the entire feature into prd. Neither the Scenario1 manual lifecycle audit nor
the corrected Scenario2 direct-worker cleanup was present there. Promote exact feature waves,
not all of dev, using isolated `release/1535924-monitoring-prd-20261125` branches.

| Component | PR into prd | Source | Scope |
| --- | --- | --- | --- |
| Functions | [112870](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112870) | `35a5f7310bf6cbd4b7a67d13f19a29a32c849693` |20files|
| Worker | [112871](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112871) | `6ad4f8f4ac2db4db1a74e3b3c488ae02f35631d8` |20files|
| Frontend | [112872](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112872) | `77092792852df7b6fe6a670b854023946ec4bdc3` |15files|

Production adaptations reuse prd Temporal identity routing and preserve existing error, date,
current-year child and frontend service-selection behavior. Create retry returns only the exact
durable operation's live rows, so lost audit/source acknowledgements cannot drop child starts or
resurrect deleted sources. No HTTP callback/token, backfill, package/platform/pipeline/README or
unrelated dev changes are included. App never calls developer-only ad-hoc tools.

Production-target Functions full suite passes3197tests/18skips against isolated referenceprd62c2a1a.
Worker has961pass/12skip and one pre-existing FM review-manager assertion reproduced on untouched
prd cc2a86da. Its build and21 final focused tests pass. Frontend14 logic tests, production build
and affected-file lint pass. Seven generated prd/historical/current replay cases pass, but exported
deployed histories are not certified.

Native50 assertions use actual independent Session Cosmos SDK clients, Redis and exact Temporal
runs, with zero Functions HTTP. Added Scenario1 cases exhaust real bounded SDK retries, then recover
Create child IDs, preserve one System audit and exercise the actual manual owner with explicit
platform/query/cache/identity fixtures. This is not Functions Host/live authorization or cloud
replication-lag evidence. Owned service/data/cache/execution fixtures were cleaned.

Actual promoted project audit action, initializer, processor, dialog/template and shared table
rendered native-generated records in Chromium with production change detection. APFS has six
completed rows including two No Data dates; AEFS has three completed rows; System/manual/actual
completer actors and isolated empty Setup are visible. Pending/cancelled rows are hidden.
The browser uses fixture app context, not authenticated full project navigation.
[APFS screenshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/750d87a8-0a7d-41d6-bbaa-40720e33f5ea?fileName=1535924-prd-apfs-audit.png)
and [AEFS screenshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/4369dfee-387b-4aac-90d2-1c77896e6be3?fileName=1535924-prd-aefs-audit.png)
are attached to1535924 and linked from the frontend PR. Throwaway UI driver files/tab were removed.

Independent cross-boundary, worker-safety and native-artifact reviews PASS. Nine accepted comment
lines were removed and local names clarified without new suppressions. Remote readback verifies
exact heads/file scopes, prd targets, ticket associations, companion links, successful merge previews
and auto-complete off. Existing unrelated PRD PRs remain unchanged; CI-green is not claimed.

Deploy Functions app guards first, drain unfenced old writers, then worker; coordinate UI/backend
legacy-route cutover. Avoid overlapping raw developer repairs. Source-inspected Scenario1 manual
retry timestamps remain parity and are tracked in child
[1562517](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1562517); worker unknown source
delete time already stays null. No PRD merge or deployment performed. Receipt
`tasks/1535924/verification.json` → `prdPromotion` is current.
Related [[M6 FA Setup Monitoring Reconciliation Proposal]] and [[M6 Operations and Testing]].

## Agency IDs in APFS audit — corrected after AEFS comparison

The user confirms AEFS is not affected. AEFS already uses the accounting service's standard audit
path with lookup context. DEV's APFS-specific branch bypassed that path and omitted context.
With the same original agency/context fixture, AEFS passes and only APFS fails, showing agency-1
instead of Agency One. Baseline44pass/1fail is `artifact://436`.

Remove the APFS-only branch and use the existing AEFS flow. Do not change the accounting service
or shared lookup helper. The prior agency-map extension and synthetic partner-alias tests were
over-scoped; they did not establish an AEFS defect and have been removed. Historical snapshots,
actors, dates and per-container/project audit scope remain unchanged.

DEV [112897](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112897), source
`45ee8b5a8284687989250cbed3ba976852ecd1d3`, now contains only the project component and paired
APFS/AEFS behavior tests.80 focused tests, scoped lint and production build pass. Actual project
action, unchanged accounting context, registry, processor, Angular dialog and shared table render
both types with fixture transport. Current and historical names remain readable, and exact
selected-container/project queries retain deleted-only history. Final console has zero errors.
[Aligned APFS audit screenshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/2d10f043-3f3b-43f0-a440-c5033c22d367?fileName=1535924-apfs-aefs-aligned.png)
is attached to1535924 and linked from the corrected PR descriptions.

PRD [112872](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112872) already
used the shared route. Forward-reverts39ebbc05c/9943db714 return it to the exact original77092792
tracked tree at `9943db714f9d90c8a1640669c3957f413030f8f0`; `git diff --exit-code` confirms no
content difference. Feature scope returns to15files. Original independent review and runtime
evidence apply to identical content; no new PRD build/test run after restoration is claimed.

Readback confirms exact heads/scopes, targets, ticket associations, Active/non-draft state,
successful merge previews and auto-complete off. No backend/worker, data, dependency, README or
pipeline change. No merge/deployment or authenticated REG claim; earlier login/relay limitations
remain. Earlier alias-derived81/34counts and screenshot are superseded, not current evidence.
Driver-only metadata and closing-dialog observation mistakes were corrected without app guards.
Owned driver source/config/build/server/tab/dependency symlink cleaned. Receipt
`tasks/1535924/verification.json` → `agencyNameFix` is current.
Related [[M6 Operations and Testing]].

## PR conflict and worker scope maintenance — 2026-11-26

The operator requested conflict resolution for [Functions112870](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112870), then removal of docs/scripts from [worker112871](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112871).

Functions source `35a5f7310bf6cbd4b7a67d13f19a29a32c849693` incorporated prd `422a32765c90a6b2d4aa97bbf26b7998db754f7d` through merge commit `3754ab6519cb7b231560b885359d6bbedac33c52`. Only `src/utils/cosmos.js` conflicted. The resolution retains the monitoring-reference guard and the target's conditional PATCH implementation. It removes the obsolete LOCAL early return that would otherwise bypass the ETag predicate. Public signatures and non-reference PATCH behavior remain compatible.

Validation passed216 focused tests and3451 full tests, with18 existing skips. Scoped helper lint and syntax passed. A standalone smoke used the actual merged helper and Cosmos SDK over owned loopback HTTP. Both LOCAL modes rejected stale writes and preserved valid and unconditional updates without modifying unrelated fields. The smoke was rerun against the committed source. Whole-repository lint still reports33 errors/21 warnings; every error-bearing file is byte-identical to the original source. No unrelated lint cleanup was included.

Worker commit `657f457b9bbee2b3ce2b3bd0524714cb95ebf0b2` restores `docs/fa-monitoring-creation-characterization.md` to prd and removes the two PR-added proof/replay scripts. Runtime `src/`, package manifest and lockfile content are byte-identical to original source `6ad4f8f4ac2db4db1a74e3b3c488ae02f35631d8`. Build and78 focused tests passed. The existing QA-manager baseline failure documented in the original promotion was not rerun for this source-identical scope correction.

Both commits were normal-pushed to their existing source branches. Azure readback confirms the exact heads, prd targets,20/17 file counts, no worker docs/scripts, successful merge previews, linked1535924 and auto-complete off. PR descriptions distinguish current checks from historical promotion evidence. Isolated checkouts preserve unrelated user changes. No force-push, PR completion, deployment or live business-data operation was performed.

## Worker production target corrected to main — 2026-11-26

The operator corrected the release target for `standard-task-execution-pattern/sovops-m6-default`: production PRs go to main. Do not inherit the Functions/frontend prd convention.

Simply comparing old PR112871's source to main would expose43 changed files, including unrelated identity-spike scripts. Instead, the verified17-file monitoring delta was extracted from the prd-based feature and applied to main `e30b6da1bdd92631486739d6909b0248495941b0`. No docs, scripts, package, pipeline, platform or inherited SharePoint/identity migration changes were included.

The main integration preserves its fiscal-year eligibility, existing-monitoring starts, APFS start-stage, duplicate-child handling and lifecycle identity behavior. Main's existing-record results must be merged with records recovered by the audited creation helper. A new behavior test failed because retry returned the same monitoring ID twice; an ID-keyed merge now keeps one workflow start without changing unrelated records.

Build and the full main-based suite passed1291 tests with7 skips. Scoped lint has0 errors/10 warnings. Seven cases ran against an exclusively owned loopback Temporal server and replayed generated main-baseline, historical patch and current histories, including success, reconciliation failure, superseded completion and legacy child inputs. A first proof-driver bundle attempt failed because its webpack hook was passed under the wrong SDK option; the driver option was corrected, not the production code, before the successful run.

Commit `2855a9b20e787f701df5c795675f71aa25fcd471` was normal-pushed on `release/1535924-monitoring-main-20261126`. [PR113190](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113190) targets `refs/heads/main`, links1535924, is Active/non-draft, has a successful merge preview and keeps auto-complete off. Readback confirms17 runtime/test files and no docs/scripts/platform/package changes. Only after that readback was wrong-target112871 Abandoned with the replacement link.

Functions112870 and frontend112872 were observed Completed into prd during this correction. Their historical companion links/descriptions were not rewritten. Known DEV timestamp-format Bug1563478 remains separate; this correction did not normalize live data, recover a production child, merge the worker PR or deploy anything. See [[M6 E-050285-002 FA Monitoring Creation Failure]].

## Creation-timestamp commit presence check — 2026-11-26

The operator asked whether [161e91a719e7ed0caf26815d1b6388608206574c](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/commit/161e91a719e7ed0caf26815d1b6388608206574c), "fix(audit): preserve creation timestamps in worker audit trails", is on main. After fetching origin/main at e8e9465e1be2dd1184e0ed4160829a21c0c62c2b, git merge-base --is-ancestor exits1. A single-commit git cherry check reports "+", so the complete commit has no patch-equivalent commit in main either. The linked src/services/final-apfs-declaration-service.ts exists at161e91a7 but is absent from main's tree. This is commit/tree evidence, not certification of every shared file's timestamp semantics. No cherry-pick, code change, merge or deployment was performed.

## Distinguish Final APFS from the shared timestamp fix — 2026-11-26

The final-apfs-declaration-service.ts named in161e91a7 belongs to1547307/1547385, "Final APFS confirmation during review" and agency-specific future APFS monitoring deletion, introduced by1dafd94e. Both tickets are Closed, but that worker implementation and its service files are absent from fetched main e8e9465e1. This is separate from1535924's audited setup-reconciliation feature.

Audit creation timestamps themselves already reached worker main through production backport92a6c49/Completed PR111858, limited to the existing disbursement and task writers. The complete DEV161e91a7 is not on main because its additional DEV-only service changes were excluded. Thus the previous SHA/whole-patch check must not be read as saying production has no timestamp feature. See [[M6 Audit Trail Creation Timestamps]] for ticket links and production evidence. No cherry-pick/code/deployment action; no frontend/API or live-environment certification.

## Fresh dev support check for REG report — 2026-11-27

The operator reported missing audit rows after deleting APFS monitoring on REG project1005709-000 as MKL and asked whether dev already implements the feature. Fetched origin/dev in frontend, Functions and worker; inspected isolated snapshots at frontend5e9f21e34, Functions82eef72c and worker9642eb5. No application files or REG data changed.

Manual deletion support is present in the fetched dev source:

- Angular `apfs-monitoring.service.ts:118-120` calls `deleteCore('apfs-monitoring', monitoringId, projectNumber)`.
- Functions `src/functions/core.js:1067-1085` routes monitoring DELETE to `monitoringDeletionService.deleteMonitoring` with the authenticated actor.
- `src/services/monitoringDeletionService.js:189-208,263-276` persists a pending Delete with project, agency, fiscal year, actor and full business `previousRecord`, preserves old history, then finalizes the event as completed with `deletedAt` after cleanup. Its latest path-specific commit on dev is95724288.
- Angular registers `MonitoringRecordProcessor` for both APFS and AEFS at `audit-trail-initializer.ts:104-113`. `monitoring-record.processor.ts:20-43` renders one completed DELETE lifecycle row with agency/FY and blank Field Name/From/To; pending events stay hidden.
- `project-detail.component.ts:1713-1733` supplies the selected monitoring container and project scope. `audit-trail-table.component.ts:132-141` queries by container and projectNumber instead of depending on surviving monitoring IDs. The APFS/AEFS context alignment commit45ee8b5a8 is present on fetched dev.

Executed the actual fetched-dev Functions service, deletion eligibility helper and Angular processor classes in an isolated in-memory smoke. For APFS and AEFS, deletion removed the fixture source, retained previous audit history and the complete snapshot, recorded the actor, and produced exactly one audit after retry. Passing the completed event to the actual frontend processor produced the expected DELETE row and blank field/value columns. Passing a pending event produced no visible success row. Storage, membership, clock and cache were local adapters; no cloud calls or REG deletion occurred. This proves source behavior, not deployment status or full distributed-runtime correctness.

Conclusion: dev already contains the manual monitoring deletion/audit-display feature associated with1535924. The supplied REG incident still requires separate deployed-version and stored-audit diagnosis; do not claim a REG fix, deployment, or historical audit backfill from this source check.

## Authenticated REG diagnosis: deleted audits and agency IDs — 2026-11-27

Supersedes the preceding REG-verification limit for this specific project/page. Opened REG project1005709-000 APFS Monitoring as MKL. The actual history dialog shows seven rows, including CREATE rows with agency UUIDs and no DELETE rows. No deletion was performed.

The actual GET filters `core-apfs-monitoring` by `container eq 'apfs-monitoring' and itemId in [...]`, where the list contains15 currently surviving monitoring IDs. Both deleted IDs are excluded. A read-only GET using `container eq 'apfs-monitoring' and projectNumber eq '1005709-000'` returns HTTP200 and four records: two completed DELETEs and two completed CREATEs.

Confirmed DELETE records:

- `monitoring-delete-9cf431371f0ecf13a6683c77e70baa0f3254ce76fc9efca2b069b11972dff869`, item `ca49fbc1-2b23-4000-91b0-ed1b2a5f0585`, FY2031, deletedAt1795751628. Dialog time27-Nov-2026 10:53:48.
- `monitoring-delete-ec5e651c8ebed4defbe6a17bb6848d58077efba3318ee606cac318332438d667`, item `a66c7f00-0b52-47b6-838e-9fea388dc98e`, FY2030, deletedAt1795752262. Dialog time27-Nov-2026 11:04:22.

Both events retain project1005709-000, `operationStatus: completed`, `agencyName: Andhra Pradesh Road Development Corporation`, previousRecord, and actor `537f4e20-5975-4722-a0b0-f248c3ead9b8`. REG reference users resolve that actor to Mikael R. Andersson/MKL.

Changing only the audit GET filter in a browser-local interceptor makes the existing REG dialog render both DELETE rows with the actor and agency name. This is successful actual-surface proof that these events are stored and the deployed processor can display them. Screenshot before `/var/folders/00/vnskhrc17_b2sgfgdj30l5_w0000gn/T/omp-sshots-15de1a1e5d0175ff.webp`; after query override `/var/folders/00/vnskhrc17_b2sgfgdj30l5_w0000gn/T/omp-sshots-15de1a57df017600.webp`. Neither is a deployed fix.

The user additionally reported agency IDs instead of names. Both CREATE events have agencyId `199a8852-28e8-4aae-a04b-33340164d9de` and no agencyName. REG M3 agency-partner data maps that partner ID to agency3639; business-entity data names it Andhra Pradesh Road Development Corporation. The name is available, not absent upstream.

Inspected actual deployed methods by importing already loaded runtime modules. Main asset is `main-R6XBM7LF.js`; `ProjectDetailComponent` is exported by `chunk-TIXOZBJZ.js`. Its `openAuditTrailDialog` has an APFS-only branch that loads current monitoring rows and constructs an audit config with `itemIds`, but no `lookupContext` or `projectNumberByContainer`. The normal accounting branch below it provides both. Thus the APFS branch independently causes live-ID filtering and missing agency-name lookup. DELETE rows can still show the name from their snapshots; CREATE rows fall back to agencyId.

Dev commit45ee8b5a8284687989250cbed3ba976852ecd1d3 removes the APFS-only branch and reuses the existing shared accounting path. Its deletion was re-read from git. REG's inspected method still contains the defective branch, so it is behaviorally missing this correction; the bundle's exact source SHA was not established.

A later browser-only prototype/shared-route probe timed out and is not positive proof of full name-resolution behavior. Its temporary override was explicitly removed, the original method verified, and the page reloaded. A repeat read confirms the same two completed DELETE records. Captured business mutation attempts are empty. No code, REG records, deployment, deletion, or backfill was changed.

Compatibility warning for any subsequent fix: the five legacy Update audit records visible under the old item-ID query have no projectNumber. The project-scoped query returns the four modern lifecycle records but excludes those older Updates. Preserve or explicitly address legacy discoverability when implementing the frontend correction; do not erase or fabricate audit history. Related [[M6 Audit Trail Creation Timestamps]].

## Release alignment implementation and proof — 2026-11-27

User requested code alignment, then explicitly requested a PR targeting `release/prd-26-nov-v1`. Implemented in isolated release branch `fix/apfs-audit-env-alignment`, base da0ffc6df. The original dirty Cost Estimates checkout remains untouched.

Four-file release scope: remove the APFS-only project audit shortcut; use unchanged Accounting lookup context for both monitoring types; extend Accounting ID discovery with an optional selected monitoring/project scope; include explicitly project-tagged lifecycle rows plus missing-project-number rows whose IDs belong to that exact project/container. The legacy OR branch cannot admit a different explicit project or container. No backend, auth, deletion, date formatting, dependency, README, or audit-data change.

Added two focused query regressions. Before implementation, the legacy-history case failed with project-only scope; after implementation78 focused release tests passed. Full release suite passed2393 with24 existing skips. The matching compatibility delta in local dev branch `fix/apfs-audit-legacy-dev` passed91 focused and3092 full tests with17 skips. Both production builds passed with the existing bundle/style/CommonJS warnings. Scoped release lint and Prettier check passed. Independent query-boundary and context/caller reviewers returned PASS.

Executed the actual patched query generator against the authenticated, read-only REG API. HTTP200 returns all9 expected records:2 CREATE,2 completed DELETE and5 legacy Updates. A disposable compiled Angular app exercised the actual project handler, Accounting service, registered processor and dialog using that captured response. Native APFS and AEFS controls displayed the names, DELETEs and all legacy rows. AEFS was a control replay of the captured APFS-shaped records with the AEFS container, not a live AEFS mutation. Fresh final console errors0. Proof adapter initially lacked metadata/date methods; those adapters were corrected without application guards or unrelated app edits.

Screenshot: https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/d0b207e7-07d0-4b45-aab0-20b302b865ff?fileName=1535924-reg-apfs-audit-alignment.webp

Temporary proof entrypoint, fixture and tsconfig were removed before staging; owned proof server/tabs stopped. User requested release PR publication only, not merge/deployment. PR details will follow publication. No live business write or historical backfill occurred. Legacy rows lacking both project attribution and surviving source identity remain outside reconstructable scope.

## Requested release PR published — 2026-11-27

Created [PR113318](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113318), `fix(audit): restore deleted monitoring history and agency names`, from `fix/apfs-audit-env-alignment` to the explicitly requested `release/prd-26-nov-v1`.

Source commit `cb063a61eaf3740bda02a3d9e14de26148c31867`; target `da0ffc6dfb5dda93ce2a9a4942fa3c1d132fb7fc`. Azure readback confirms Active/non-draft, exactly4 changed frontend files, linked1535924, and successful merge preview. No active review threads, build runs for `refs/pull/113318/merge`, or policy evaluations were returned at publication. This is not a CI-success claim. Auto-complete was not enabled; no merge or deployment was performed.

The matching dev compatibility delta is preserved locally as commitd6c492e on `fix/apfs-audit-legacy-dev`; it was not pushed or made into a second PR because the user requested the release PR. Baseline dev already contains the APFS shared-context correction. The source of this PR includes the bounded legacy-history addition needed to retain the live REG Update rows.

