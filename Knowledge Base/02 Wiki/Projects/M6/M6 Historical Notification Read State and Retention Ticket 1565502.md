# M6 Historical Notification Read State and Retention Ticket 1565502

Current repair is version7 in [[#Exact missing linked-task Seen cleanup]], combining exact missing-task FYA cleanup with unconditional nomination/completion/audit rules. Production PRs are in [[#Production promotion to prd on 2026-12-07]]. Earlier versions record implementation history.

Historical API delivery, 2026-12-02: original [Functions PR113760](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113760) and [m6 PR113759](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113759) are user-completed. [API follow-up113883 → dev](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113883), head765394a6244d1be96d29e0c27694ff7357cbe5af, adds four API/test files. Manual repair/tests/pure policy remain local m6-project/scripts outside Git/PR and use HTTP only. Current v7 reuses normal task/instance GETs plus notification maintenance/conditional APIs, without an additional backend deployment. Latest DEV snapshot/map and browser proof are in [[#Exact missing linked-task Seen cleanup]]; generating a manifest does not authorize real execution.

CLI defaults remain scripts/.env, no-flag dry-run and reviewed-manifest --execute, with separate private colocated reports. Latest manual scan evidence is in [[#Exact missing linked-task Seen cleanup]]; earlier validation counts describe historical phases. Production/quiet-window execution authorization is separate from generating a manifest or creating production PRs.

Related: [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], [[M6 Ruth Production Notification Visibility 2026-12-01]], [[M6 Inactive Task Notifications Ticket 1526724]].

## Ticket requirements

Initial snapshot of [Task1565502](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1565502), revision1, New, priority2, had no comments or relations. Subsequent BA replies and PR associations are recorded below.

1. Notifications already read by an FM user since Go-live appear unread as of November 27. Restore actual read state while keeping genuinely unread notifications unread.
2. Read notifications more than one year old must no longer appear in the panel.

The initial ticket text supplied no affected recipient, notification IDs, exact deployment, Go-live date, age base, timezone or deletion instruction. Later user/BA confirmations below close those scope questions.

## Source evidence

Fresh Azure DevOps reads of `m6-functions` branch `prd`, `src/functions/notification/getUserNotifications.js`, show a recipient/nondeleted query without an age predicate. The handler preserves stored seen rather than resetting it.

Fresh `m6` branch `prd`, `src/app/layout/notification/services/notification.service.ts`, has persisted markRead, monotonic session merge and recipient/deleted eligibility. It has no age filter. The non-task branch of `openAfterApfsNotificationSeen` still performs a separate PATCH and marks local seen=true on error. This is a source-grounded failure-path risk, not a reproduced cause of this ticket.

Historical frontend commit `6c48c3ef2e1e2687871059097ff5a44cb2760ecf` has type-task URL-open paths without read persistence, and error paths that mark read only in local state. This proves some historical read interactions could lack durable evidence. It does not establish which artifact ran in the affected user session or that a deployment reset stored true values.

Local `notificationReadService.js` already supplies ownership checks, server partition resolution, conditional ETags, bounded writes and per-ID outcomes. `src/utils/notification.js` preserves valid createdDate or freezes the previous effective `_ts` before patching. Category backfill deliberately preserves seen and cannot reconstruct read history.

## Initial recovery hypothesis (superseded by BA review-completion clarification)

Do not mark every pre-deployment or completed-task notification read. Neither age nor task completion proves the recipient opened a notification.

Audit an affected account and split results into persisted-read/UI mismatch, evidence-backed recovery, and unknown. Recover only from correctly matched recipient/notification read evidence such as a reliable pre-change snapshot. An API invocation without a confirmed matching read outcome is insufficient. Backup cannot recover a read that was never persisted.

If evidence exists, prefer a manual one-time script using existing storage/authentication helpers, not a new Utils UI or endpoint. Require default dry-run, approved manifest, partition/recipient checks, scanned ETags, timestamp preservation, per-ID outcomes and rerun safety. Unknown rows remain unchanged. Any business-approved blanket reset must be described as a reset, not accurate restoration.

## Retention decision

Two designs were considered: logical filtering, or persisted archive/job processing. Recommend logical filtering because the requirement is removal from the panel, not record destruction or an Archive UI.

Proposed policy pending BA approval: hide only `seen === true` records whose trusted creation date is strictly earlier than one calendar year before the current UTC date. Exactly-on-cutoff records remain visible. ReadAt-based retention is a different contract; no reliable readAt field was observed. Missing or untrusted dates remain visible and are reported. Cosmos `_ts` is last mutation time, not proof of creation/read time.

Apply the same semantics in GET and the shared client projection used by panel/category/bell/mark-all, after live merging and after read acknowledgements. An old unread notification remains visible until it is read, then disappears without reload. Preserve confirmed read knowledge so stale SignalR cannot resurrect a hidden row. Re-evaluate on panel opening/refresh; no exact midnight transition guarantee is approved.

This is a new age-based exception to the retained read history approved in 1558449. Do not add Archive/Read tabs, hard-delete records, apply TTL to unread history, change categories or invoke workflow actions.

## Implementation sequence and gates

1. Establish affected recipients, sample IDs, deployed artifacts, read-history availability and the precise age rule. Deliver recoverable/unknown counts without writes.
2. Reproduce and fix any remaining persistence/load/live defect before running recovery that would otherwise be undone.
3. Build and preview evidence-backed restoration, if recovery evidence exists. Pilot before broader separately approved production execution.
4. Implement API/client retention. Cover old read, old unread, recent read, exact cutoff, invalid dates, category/uncategorized rows, reload, live updates, read ack, mark-all and recipient isolation.
5. Exercise actual DEV/REG API and browser; use normal reviewed repository-specific releases, backend before frontend. Production deployment and repair require separate authorization. Record exceptions and compare persisted states with visible lists.

Expected implementation scope is Functions GET/shared notification/date utilities, Angular notification service/shared date policy, existing logic tests and a recovery script only if supported by evidence. No worker/reference/schema/pagination changes are justified yet.

## Executed verification and limits

Executed the actual local GET handler in a VM with a synthetic Cosmos read result. Old-read, old-unread and missing-seen rows all return. Stored true is preserved; omitted seen stays omitted. Query contains recipient/deleted restrictions but no age filter. Zero writes and no cloud calls.

This is a feed-behavior smoke, not production-incident reproduction. No production records, backup availability, affected user browser session or read-log retention were inspected for this ticket. No application tests/builds, commits, PRs, migration or deployment ran. Earlier Ruth investigation is contextual evidence only, not the affected recipient for this task.

## User clarification after initial plan

User clarifies that scope is all notifications in the FM system, across recipients. Single-account restriction is superseded; retain per-document ownership checks and do not resurrect deleted rows.

User proposes setting seen=true for legacy notifications lacking createdDate and understands notifications created after 27-Nov-2026 all have that field. The latter is an unverified producer/data assumption, not a newly observed deployment fact. Validate before using field absence as the migration selector. Existing timestamp enrichment can give old rows a createdDate, so field presence alone does not prove post-cutover creation. Missing is not automatically equivalent to null, zero or invalid.

Explain concern 1 concretely: a false/missing stored read value can represent either never opened or opened without durable persistence. The proposed legacy reset avoids reconstructing that history but can mark genuinely unread rows read. It removes their unread badge/filter presence without completing their tasks. Call it a reset, not exact historical restoration. Preserve current read-state for rows with createdDate under this proposal.

Do not contact BA yet. Keep the one-year age semantics and meaning of Archive as deferred BA questions. Setting seen on missing-date rows does not establish their age or authorize automatic archival. No code or production data changes are authorized by this clarification. Updated workspace plan/checklist; no runtime rerun for this documentation-only change.

## Exact date wording and narrowed recovery scope

User explicitly excludes recovering interactions whose read state was never saved successfully by old code. Do not keep that as a recovery requirement or blocker.

Fresh live ticket revision 1 still says "as of November 27", not December 27. This describes when the unread-display problem was observed. It does not define notifications created on or after that date. Title says "Past read notifications before deployment"; requested restoration refers to notifications already read "since Go-live". No creation-date cutoff is specified. Distinguish the user's createdDate-based legacy reset proposal from the literal BA requirement. No BA contact or production operation.

## Clarification posted to Maria Eden

User authorizes posting all remaining clarifications and tagging Maria Eden. Added comment20386874 to ticket1565502 on 2026-12-01. Identity lookup resolves Maria Eden Divinaflor; independent list_comments readback confirms a Person mention targeting `38b97a6f-fe77-6370-a1ea-38ba422a6ac3`.

Comment covers observation versus creation cutoff, proposed missing-createdDate read reset and genuinely unread impact, calendar-year/365-day/read-versus-creation age semantics, Archive meaning, age-independent unread visibility and missing-date archival policy. It records all-system scope, excludes reconstruction of never-persisted reads and requires dry-run before production migration. Awaiting BA response. This supersedes the earlier instruction to defer BA contact; no production notification data changed.

[Posted clarification](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1565502#20386874)

## Confirmed production deployment date

User confirms the relevant production deployment occurred on 27-Nov-2026. This is user-provided operational evidence; do not keep the date itself as an open BA question or rerun deployment checks merely to confirm it.

Updated existing comment20386874 to version2, preserving Maria Eden's mention. Removed the date/observation-versus-cutoff clarification item and the December27 comparison. Added confirmed deployment context. Remaining questions concern legacy missing-createdDate reset, one-year age semantics and Archive behavior. Comment update response confirms the saved version and exact text. This does not establish complete createdDate coverage for every producer or authorize data migration.

## Ad hoc data-patch direction

User prefers treating the task as an ad hoc data repair without feature-code changes. Default to a one-time script with dry-run, conditional writes and per-record outcomes. The original API/client retention implementation is no longer the default scope.

Scenario1 can be a data-only legacy read reset once its target population is agreed. Scenario2 remains a BA distinction: one-time cleanup versus ongoing automatic retention. A one-time patch does not hide future notifications as they age. Data-only archive also depends on approved Archive semantics being supported by the existing storage/read contract; do not invent an unconsumed archived field or equate Archive with deletion. Feature changes require demonstrated need and explicit scope, not speculative prevention work.

No additional ticket comment, script, application change or production patch was performed for this discussion.

## Eden response: review completion and archive semantics

Read all two comments and refreshed ticket revision4. [Eden comment20387603](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1565502#20387603), version1, created2026-12-01T08:26:05.153Z, supplies the new business contract:

- "when the Review has been completed or approved, FYA notifications should be marked as Read", specifically to resolve Ruth's issue.
- Age starts at notification creation, one calendar year, strictly older than cutoff. Only Read notifications are hidden.
- Archive means hide in UI, not permanent backend deletion. Unread stays visible regardless of age. My Tasks behavior must remain unaffected.

This is an explicit business rule connecting completed/approved review to FYA read-state. It supersedes treating task completion as categorically unusable for this repair. It does not approve marking every row lacking createdDate Read. Preserve the user's system-wide scope while mapping each notification to its corresponding recipient and exact review/approval occurrence; do not mark unrelated or pending review notifications Read.

Downloaded and visually inspected attachment205d8f66-efa9-4546-ad9d-ce6ed7bc249f. Ruth's email says previously approved deferment letters reappeared under FYA since Friday. Screenshot displays APFS Deferment Submitted for Approval examples E-059002-001, E-055049-001, E-057245-001 and E-059319-001, matching the notification family in [[M6 Ruth Production Notification Visibility 2026-12-01]]. Screenshot itself does not establish database notification/review IDs or statuses.

Missing/unreliable creation-date archival handling and one-time cleanup versus ongoing automatic retention are not separately answered. Keep ad hoc-first scope; no automatic feature expansion. Next proposed artifact is a dry-run mapping with completed/approved, pending and unmatched outcomes. Confirm existing UI-hide support before choosing any archive patch; an unconsumed archived field does not hide records.

No reply comment, application code, script, test execution or production data mutation was performed for this read-only BA review.

## Creation-date completeness confirmed by user

User confirms all current records have createdDate > 0. Treat this as operational ground truth, without rerunning an audit merely to verify it. Missing/nonpositive creation-date archival handling is no longer an open concern. Do not add _ts fallback or missing-field read reset.

Use createdDate for the BA-approved calendar-year strict-cutoff archive selection, limited to seen=true, UI-hide only, backend retained and My Tasks unaffected. Read repair remains FYA mapped to the corresponding Completed/Approved review. The user's date-completeness confirmation does not change that selector. One-time cleanup versus ongoing retention remains separately unanswered.

## Retention cadence question posted

User authorizes asking BA whether Scenario2 is one-time or ongoing. Added [comment20388556](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1565502#20388556) on2026-12-01, explicitly contrasting ad hoc cleanup with an automatic long-term age rule. States the current direction is a one-time script without a permanent job/feature change and preserves all agreed age/read/backend/My Tasks rules.

Independent latest-comment readback confirms comment20388556 and Maria Eden's Person mention. Awaiting answer; no additional question about createdDate completeness and no application or production data change.

## Ongoing automatic retention confirmed

Read all4 live comments on2026-12-02. [Eden comment20388592](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1565502#20388592), version2, says exactly: "This will be an ongoing automatic retention rule." This directly answers Scenario2 cadence question20388556 and supersedes the ad hoc-only archive direction.

A one-time archive data patch is insufficient. Evaluate the smallest lasting feed/UI visibility policy rather than assuming a permanent scheduled writer, archived field or deletion is required. Proposed policy remains hide seen=true rows strictly older than one calendar year by createdDate, retaining backend documents, age-independent unread visibility and unchanged My Tasks. Initial feed, live/read acknowledgements and crossing the age threshold need consistent behavior.

The reply does not decide the implementation mechanism or extend Scenario2 cadence to every future FYA read-state transition. Historical FYA review-completion repair remains a separate path. All records have positive createdDate per user. Raised BA requirement questions are now answered; technical mapping and minimal retention design still need implementation proof. No source change, job, ticket reply or production mutation in this review.

## Proposed low-level design

User requests design only under poteto-mode. Full handoff is workspace `tasks/1565502/low-level-design.md`, with PR-A/frontend and PR-B/Functions-script as planning identifiers, not created PR numbers. Both code changes branch independently from current prd; frontend deploy precedes separately authorized production repair.

Selected ongoing-retention shape: keep existing complete GET and private NotificationService canonical store; public notifications becomes a computed Read/age-filtered projection. Refresh reconciliation must use raw canonical state rather than the new visible projection, or confirmed hidden Read state can be lost. Keep categories/count/bulk downstream. A service-owned UTC cutoff timer plus visible/focus rescheduling covers midnight and sleeping tabs without API calls. No backend archive job, field, migration, API contract or My Tasks change. Device-clock authority and unchanged full-feed payload are explicit tradeoffs.

Tracked correctness issue DI-01: generic meta.task.id can refer to the emitting task rather than the obligation requested by its FYA. Verified `notification.apfs.json:172-203` shows Submitted for Approval requests approval, while Deferment Request Approved requests Response Letter submission. The latter cannot be marked Read just because its emitting approval task is Completed. Repair must classify the requested obligation and map an exact task/recipient/occurrence; unresolved families remain reported, not silently treated as fixed.

Tracked concurrency boundary DI-02: conditional notification ETag patch cannot atomically guard the linked task in another container. Manifest-based execution re-reads exact completion evidence and notification state, patches only seen=true, skips conflicts and never broadens matching. No generic patch-data endpoint, producer schema migration, workflow/task writes or automatic seen=false rollback.

Parent inspected actual source after both read-only investigations. Actual Node throwaway probe `/tmp/m6-1565502-design.K8pS7V/retention-probe.cjs` uses installed moment-timezone and backend addUtcMonths to check strict UTC cutoff, leap-day clamping, old-unread/read-now behavior, canonical state preservation, stale merge and day transition. Passed assertions are design-prototype evidence only. LSP unavailable; no Angular browser, cloud data, build/full-suite or deployment proof. Unit/live/operational gates remain unchecked for implementation. Existing user worktrees/branches are preserved.

## Authorized dev implementation and frontend verification

User authorizes implementation and ready PRs into dev using separate worktrees. This supersedes the design's original prd bases. Frontend `.worktrees/m6-notification-1565502` starts at a72613c2af26c1bec11f77a7ce70e30a79467030; Functions `.worktrees/functions-notification-1565502` starts at39fcae797bbe52d8365855c4fa5f8d2378b0ec4c. Both use feat/1565502-notification-retention. Original checkouts remain untouched.

Frontend implements raw canonical reconciliation plus computed Read/age visibility, existing shared UTC helpers, and one next-midnight timer outside NgZone with re-entry for updates. Scheduling outside Angular preserves ApplicationRef stability in this zone-based app. Focus/visible/refresh re-arm and DestroyRef cleanup are covered. No API/model/template/My Tasks changes.

Executed56focused and3153full Angular logic tests with17existing skips, production build and scoped lint. Build retains bundle/CSS-budget and moment CommonJS warnings. An initial implementation-pinned timer-spy test polluted Jasmine timer restoration; replaced it with observable post-destruction behavior, then focused/full checks passed.

Actual Angular component/service browser replay through an isolated HTTP fixture proves initial/category/Unread views, persisted reads and reload, failed-read retention, category-scoped bulk, stale GET/live protection, UTC midnight without added HTTP, retained canonical data on clock rollback and recipient isolation. Tasks fixture snapshot is unchanged. Screenshots and JSON evidence live under output/1565502-retention-* and output/1565502-ui-runtime-evidence.json. This is local source-runtime proof, not Azure authentication or live PRD certification. Independent frontend correctness review approves with no required findings; no new frontend comments were flagged.

Functions initial focused43/full3995 tests with18existing skips pass, but independent security/correctness review requires actual specialized producer metadata support and exact-linked same-second submit handling. A fresh correction owner is implementing those two findings. No PR, deployment or production mutation yet.

## Final repair correction and verification

The fresh correction owner changes only the script and its behavior tests. Normalization now handles both nested generic metadata and exact source-emitted APFS/AEFS/FC/FMC activity documents. Activity correlation identity requires workflow correlation type, matching definition, known title/stage, submit action, exact task ID and domain context. Co-present identity/context aliases must agree. Generic records do not gain a correlation-ID fallback.

Exact-linked single-submit/single-complete occurrences accept notification creation in the same Unix second as submission. Completion equality, missing-task-ID lower equality, repeated cycles and handoff/result events remain unresolved. This follows actual whole-second producers rather than an arbitrary tolerance.

Final focused90/full4042 Functions tests pass, with18existing skips. Scoped ESLint/Prettier pass. A fresh independent security reviewer reads both complete final files and actual producer/persistence/template contracts, approves with no remaining required findings and confirms only conditional notification seen writes.

Actual final Node CLI through the real shared patch helper and isolated stateful SDK boundary proves four specialized families plus a generic exact-linked same-second case. Dry-run yields5candidate/3intentional unresolved and zero writes; execute patches5 only, preserving task snapshots and all non-read notification fields; rerun yields5already-read,3unresolved and no further writes. All three exits remain1 because unresolved is never blanket success. Evidence is output/1565502-cli-source-schema-evidence.json. No cloud call or production mutation.

Production inventory, unsupported-family reconciliation, approved manifest and quiet-window authorization remain separate gates. Notification ETag does not provide cross-container atomicity; no automatic seen=false rollback is offered.

## Published PRs and handoff

- [m6 PR113759 → dev](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113759), source4841433e7af94a3b5965d615b1259671259eb230, basea72613c2af26c1bec11f77a7ce70e30a79467030. Five service/shared-helper/test files only.
- [Functions PR113760 → dev](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113760), sourcef885f4ae72a270b5222f1a49a3b3af7ca9793948, base39fcae797bbe52d8365855c4fa5f8d2378b0ec4c. Script and test only.

Both Active/non-draft PRs independently read back with correct dev target, source/base commits, exact scope, ticket1565502 and cross-links. No auto-complete, reviewer vote or merge performed. Server merge computations succeed. Single check pass returns no review threads or pipeline runs for PR merge/feature refs; local pass is not CI green. Human interaction review remains before frontend merge.

Preserved worktrees `.worktrees/m6-notification-1565502` and `.worktrees/functions-notification-1565502`, branch feat/1565502-notification-retention in each repository. The read-only sibling m6-reference worktree supports isolated Functions tests. Owned proof tab/server stopped and throwaway runtime scaffold removed; durable summaries/screenshots remain under output. No README changes. Final delivery and status evidence are output/1565502-delivery-evidence.json, output/1565502-pr-readback.json and output/1565502-pr-status-check.json.

Laziness Protocol selects UI-only projection rather than a job/schema/API. Make Operations Idempotent selects reviewed manifests, conditional seen-only writes and already-read no-op. Prove It Works requires actual Angular/Node fixture execution and limits claims to observed local behavior. Device clock, unknown-family unresolved outcomes and cross-container quiet-window gates remain explicit.

## Backend ownership questioned after PR publication

User asks why age filtering is implemented in UI instead of backend. This is a design question, not an instruction to mutate the published PRs. Source recheck confirms getUserNotifications.js:28-32 currently returns the recipient's entire nondeleted feed without age predicates. Frontend NotificationService:59-67 alone owns the new age projection. The original choice minimized backend contract changes and supports in-memory read acknowledgements/live events and midnight transitions without another GET; it is not required by BA's hide-in-UI wording.

Backend filtering is valid and does not require archive writes, a field or a scheduled job. The existing GET can use a server-computed UTC calendar-year cutoff, returning all Unread plus Read on/after the cutoff while leaving stored records untouched. This centralizes feed policy and avoids returning hidden Read history. Recommendation on reconsideration is backend ownership for the shared feed rule, rather than treating UI-only as a technical necessity. No implementation cutover is approved or performed in this exchange.

A GET-only predicate evaluates a snapshot. Existing markRead success calls applyRead, which only changes in-memory seen=true, and SignalR merges directly into memory; neither re-runs GET. Already-loaded records also do not disappear when time passes merely because a backend predicate exists. Immediate post-read and open-tab midnight behavior therefore still need deliberate client reconciliation/refresh if preserved. Do not promise a backend WHERE clause can replace every client lifecycle path or silently relax these behaviors.

Published PRs and original verification remain unchanged. This is source-grounded rationale, not a new backend runtime/query-plan certification. Laziness Protocol favors reusing the GET over adding a job/schema; backend ownership and live client reconciliation are separate decisions.

## Authorized backend cutover implementation

User explicitly says to move retention to backend and asks whether repair runs once. Confirmed: ongoing retention is evaluated on each GET; the independent historical FYA script is manual/ad hoc for one logical batch, with dry-run/execute and safe reruns after failures, not a recurring job.

Backend getUserNotifications uses the existing addUtcMonths/new Date/toUnixSeconds helpers for UTC-midnight minus12clamped calendar months, then filters exactly seen===true and createdDate<cutoff before existing _ts sort/gzip. Recipient authorization, deleted query and JSON array contract remain unchanged. No records/tasks are mutated. Filtering is in the backend response, not an optimized Cosmos predicate; recipient Cosmos reads are unchanged and no RU/query-speed gain is claimed.

Frontend removes the cutoff helper/signal/age projection and exposes the ordinary readonly server feed. Successful single/bulk reads acknowledge locally then refetch; eligible SignalR events invalidate instead of inserting unfiltered documents. One outside-NgZone next-UTC-day timer, focus and visible wake request an authoritative feed. This is a feed-refresh timer, not a second age policy. Request/recipient guards, partial bulk/category errors and captured active actions remain. The obsolete live-arrival loop, two sets and its one comment are deleted following independent review.

Verification: backend9feed tests plus unchanged90repair tests pass; full Functions4045pass with18existing skips. Frontend54focused/full3151pass with17existing skips; production build and scoped lint/format pass. After dead-code cleanup, final54focused/lint/format and actual-source replay compilation pass. Independent correctness/security reviewer approves; comment review has no remaining finding or HOLD.

Actual local Node handler with real date/common helpers and isolated Cosmos read boundary proves gzip, recipient403, strict server cutoff and immutable stored records. Final compiled Angular component/service uses that HTTP handler. Client clock2060 still displays server-eligible Read2026; read success/failure/category bulk, stale SignalR invalidation, server-authoritative new live data, visible wake, recipient switch, real reload and actual UTC timer pass. Midnight causes exactly one GET, zero writes, unchanged records/tasks. Non-read fields remain unchanged. Evidence and screenshots are output/1565502-backend-runtime-evidence.json and output/1565502-backend-feed-*.png. Fixture lacks production icon/avatar assets; no visual styling changes or authenticated Azure/live Cosmos certification.

Historical repair script and tests are byte-identical to approved f885f4ae72a270b5222f1a49a3b3af7ca9793948; exact Git comparison exits0 and its90tests still pass. No script scheduler/endpoint/automatic execution added. Deploy backend then matching frontend, followed by separately authorized inventory/manifest/quiet-window repair.

## Backend cutover publication complete

Normal verified commits: frontend5bb17e23abf24a3e81093719cf245a53d8ac2301, Functionsc491a84d8c0ba86cb4f9e5acec2efd81c89214d9. Updated existing PR titles/descriptions replace UI-only ownership with server eligibility plus thin-client invalidation and explicitly label the script one-time/manual. ADO readback confirms Active/non-draft/dev, exact five frontend/four Functions files, ticket1565502, matching heads, companion links and mergeStatus3; auto-complete remains off. Only system ref-update threads and no PR/feature pipeline runs at the single check, so no CI-green claim.

Current evidence: output/1565502-delivery-evidence.json, output/1565502-backend-pr-readback.json, output/1565502-backend-pr-status.json and output/1565502-backend-runtime-evidence.json. Earlier delivery archived as output/1565502-frontend-only-delivery-evidence.json. Owned browser/Node host stopped and scaffold removed; original worktrees/sources preserved. No production inventory, script execution, deployment or merge. Backend-first paired rollout, approved manifest and quiet-window gates remain.

## Query pushdown and prior standalone iteration

The user explicitly requested earlier exclusion and a no-deployment manual entrypoint. The GET binds numeric server UTC midnight minus12clamped calendar months and adds `(NOT IS_BOOL(c.seen) OR c.seen = false OR c.createdDate >= @cutoff)` to the existing recipient/deleted guards. Boolean Read strictly before cutoff is absent from SDK-returned rows; missing/null/nonboolean seen remains eligible. Authorization, gzip array and `_ts` ordering stay unchanged; no stored notification/task mutation, TTL, archive flag or job. No RU/latency benefit was measured.

Historical, superseded transport: the prior root repair used backend Cosmos helpers/SDK directly. User explicitly rejected direct Cosmos access. That adapter and export are now deleted, not retained as a fallback. Root scripts is not in a Git repository, so neither original PR nor the API follow-up publishes the script/native tests/local query regression. See the API-only section below for the current configuration and deployment gate.

The original private-output/required-path command guide is superseded by the API-only and simplified CLI sections below. Script is not deployed, but maintenance/conditional API updates must deploy first. Direct-Cosmos manifests must be regenerated as version2; reviewed evidence/quiet-window and production authorization still apply.

DI-03 surfaced during actual local Cosmos/SDK execution. Query and point-read snapshots differed only by top-level system `_self`, falsely invalidating all five unchanged candidates. Fingerprints now remove only that URI from the canonical clone. Explicit notification/task ETag checks and nested business metadata remain intact; a regression fails before the fix, and nested `meta._self` drift still conflicts. This is not cross-container atomicity; quiet-window/manual reconciliation remains necessary.

Real SDK/local emulator proof gives zero dry-run writes, five proven candidate patches and zero repeat writes with stable ETags. Pending/unresolved rows, tasks and non-read fields remain unchanged. A real stale conditional patch returns412 without mutation. The actual handler's SQL executes through Cosmos across six UTC/leap/offset cases with missing/null/string/number/array/object seen; fetched IDs are checked before HTTP processing, not through a fake SQL interpreter. Functions full3949 pass/18existing skips; root native209 pass and final formatted repair/query106 pass/0skip. Independent query/security reviews approve; comment audit is clean. No Azure/production behavior or CI-green certification.

Historical ADO readback at that iteration showed original PRs Active/non-draft/dev with frontend five/backend two files; they are now Completed, not reopened. Comment20396342 records DI-03 and the earlier direct-Cosmos split. Eden20392980 prioritizes Scenario1 for Ruth. Current API-only correction and deployment prerequisite are recorded in comment20397658.

Historical query/direct-Cosmos artifacts remain `output/1565502-query-pr-readback.json`, `output/1565502-query-pr-status.json`, `output/1565502-cosmos-query-prototype.json`, `output/1565502-standalone-real-cosmos-evidence.json` and `output/1565502-query-cleanup-evidence.json`. Earlier canonical delivery is archived as `output/1565502-direct-cosmos-delivery-evidence.json`; current canonical evidence now describes API-only delivery.

## API-only manual repair correction

Laziness Protocol reuses existing `getWorkflow` and `patchData` instead of adding a job, new deployed function, client SDK or dependency. Internal-dev `maintenance=true` exposes raw task/notification ETags, deleted-task ambiguity, real fetchNext pages1–100 and container RID/partition metadata. Ordinary gzip-array/deletion/UCSR behavior stays intact. Same patch function/key adds `/conditional`, requires every concrete reviewed ifMatch and maps SDK412 without retry. Old API lacks that route; it cannot silently strip the condition.

Client `createApiAdapter` uses API_BASE_URL, ACCESS_TOKEN, WORKFLOW_API_KEY and execute-only PATCH_DATA_API_KEY. No redirects, direct SDK/Cosmos credentials or fallback. Manifestv2 binds API URL/RIDs/partition paths; discard/regenerate direct-Cosmos v1 plans. Preserve exact review occurrence, actor/completion evidence, private prewrite report, seen-only ACK verification and safe no-write reruns. Task-read/notification-patch is not atomic across containers; quiet-window/manual reconciliation remains mandatory.

Baseline real API proof showed GET omits ETags and ordinary patch drops stale ifMatch. New client rejects that deployment before writing. Native client with cloud SDK imports forbidden and no Cosmos credentials then traversed HTTP/actual worktree handlers/helpers/real local SDK:111notifications/8tasks,2pages,6patches,0dry-run/repeat writes, stable repeat ETags and unchanged tasks/non-read fields. Injected post-recheck conflict returned412/no Seen mutation;403auth,400paging/tag and ordinary GET compatibility passed. This was a local HTTP bridge, not Azure Functions host/EasyAuth/production certification.

DI-04: whole-string escaped-quote conversion corrupted JSON closing delimiters for trailing-backslash identities, falsely producing0candidate/exit0. Content-only encoding fixes it. Native regression fails before; real API valid recipient/context/instance pilot gives1candidate/1patch/0repeat afterward, preserving other fields. DI-05: valid empty metadata pages may contain continuations; initialization now exhausts them with the existing guarded generator. Plan/execute regression fails before and patches1 after; actual Axios/no-SDK HTTP smoke traverses metadata continuation and finds1candidate.

Latest-dev backend4027pass/18existing skips,75focused API/feed and scoped lint/format pass. Final root262pass/0skip includes152HTTP repair cases and actual retention-query checks; root lint/format pass. Independent API server, full client security and fresh metadata-delta reviewers approve. Comment audit removes one redundant test comment, retaining four evidence-backed protocol comments; no suppressions. No frontend changes/rerun here, RU/latency measurement or CI-green claim.

PR113883 readback confirms Active/non-draft/dev, exact four-file scope, ticket1565502, successful merge computation and no auto-complete; single status check found no threads or PR/feature builds. Current evidence includes `output/1565502-delivery-evidence.json`, API before/current/trailing proofs and follow-up readback/status. Owned API database deletion returned204, owned hosts stopped and scratch removed; shared Cosmos services and both worktrees preserved. Production and API deployment remain separately gated.

## Simplified CLI after operator feedback

Generic abort hid the actual failure. Native no-argument/missing-config regressions failed before with that stderr. Existing maintenance-error formatting now names missing API variables, env-file errno/path, missing/invalid manifest and HTTP status/access hints, redacting credentials and excluding raw API bodies/JSON excerpts. Actual root CLI smoke prints `[FAILED] API_BASE_URL is required` and a concrete missing-manifest recovery message.

From m6-project, run `node scripts/repair-fya-notification-read-state.js` for dry-run, review `scripts/repair-fya-notification-read-state.dry-run.json`, then run the same command with `--execute`. It consumes that manifest and writes `scripts/repair-fya-notification-read-state.execute.json`. Both use scripts/.env and script-relative paths, regardless of cwd. Overrides stay optional. User replaced outside-workspace restriction with colocated reports; atomic0600/prewrite/report-not-manifest guarantees remain and default reports/temps are gitignored.

Independent review caught valid-JSON null/invalid structures reaching metadata discovery and a null TypeError. Existing validator now handles null/invalid bindings/rows and runs locally before API initialization, then compares actual discovered scope before PATCH. Regression fails before with `Cannot read properties of null (reading 'version')`; fresh security review approves. No auto-plan-and-write or ETag bypass added.

Native Node/Axios/localHTTP from another cwd proves colocated config/output,1candidate/0dry-run writes,1conditional patch,repeat0extra writes/1already-read,immutable manifest and0600files.401/403 retain status/hints but omit a secret-bearing body.154repair/264root pass,0skips, lint/format pass; four protocol comments kept,0HOLDs/suppressions. Evidence includes `output/1565502-simple-cli-error-smoke.json` and current delivery JSON. New tests/smoke use isolated synthetic/empty env, not real scripts/.env; no production/backend/frontend/commit/PR/deployment change. Owned fixtures removed.

## Local read-only report inspector

Run `node scripts/view-fya-notification-report.js`, open http://127.0.0.1:4317. Optional --port changes the loopback port. Dry-run/execution report selector, composed outcome/workflow/reason/recipient/search filters and50-row server pagination work on the existing report without rescan/schema changes. Missing workflow code has an explicit filter. Existing23410rows render50perpage/469pages; original report and repair script hashes stay unchanged.

Unsupported/ambiguous obligation does not prove a missing workflow. This is the source-rule/request metadata gate, and scan skips task lookup for it. `No exact target task occurrence` is a distinct post-lookup reason. Inspector shows saved reason/family/identity and explains the difference.

Report data is identity-only, not original full notification JSON. Selecting Inspect reads the CURRENT full record through the existing API adapter, execute:false, exact id/partition, complete API/RID/partition scope binding and report revision guards. Saved/live JSON and changed ETags are explicit. Browsing/filtering/paging never reads backend data or loads credentials; inspection loads server-side scripts/.env credentials, never exposes them in browser. No directCosmos/PATCH/execute/delete/arbitraryfile/URL path. Server is loopback-only with Host/Origin/CSP/no-store and text-rendered payloads.

Native Node/Axios/local API and actual desktop/mobile browser proof covers123synthetic rows,50/23page sizes,11composed matches, zero backend requests before Inspect, exact current raw record/ETag drift, literal HTML/XSS safety, execution/empty/error/retry states and390px fit. Real report aggregates/filters were verified with zero live-record requests, no PII screenshot/export.25viewer/full289root tests pass/0skip, lint/format pass; independent security approves and redundant implementation comment removed. No deployed-auth/real live-API certification, backend/frontend change, repair execution or PR/deployment. Viewer remains running for user; proof-only hosts/tabs/fixtures cleaned after evidence.

## Legacy default-start instance-linked reviews

User's Financial Analysis example has meta.wfInstanceId and meta.definition.code, not top-level workflowCode/meta.task. The resolver now supports the source-proven legacy default-start QA family for financial-analysis, financial-management-assessment and project-preliminary-risk. Registry request variants distinguish these from existing submitted task/activity families. No generic instance-completed rule, new API endpoint or opaque-ID parsing is added.

Existing raw task GET uses exact instance/stage/projectNumber/definition/subject. Metadata aliases, requested recipient, submit sender, completion recipient, task creation and unique ordered interval must agree. Legacy meta.task may be absent; provided Temporal task metadata must name QA stage/id/status. Pending, wrong-project/actor, later-backfilled occurrences, cycles and ambiguity stay out of automatic writes; existing conditional seen-only/manifest evidence/ETag guarantees remain.

Independent review exposed DI-08: legacy task completion persists a timestamped trail but no task.completedDate, while the first fixture inherited that synthetic field. Source-shaped red/green correction now uses that unique persisted complete timestamp only for new default-start rules when the stored field is undefined. Present contradictory dates reject; actual task digest/evidence remain truthful. DI-09 requires stage on provided Temporal task references, without rejecting omitted legacy references. Fresh final reviewer approves; four existing protocol comments remain accurate.

Backfill source can assign old notifications to a currently open instance, so wfInstanceId alone does not prove historical ownership. Authorized supplied-case DEV API trace stopped at401 metadata authentication; no actual instance/task state or real patch was certified. Native Node/Axios/localAPI source-shaped proof gives1candidate/1pending/1unresolved,0dry-run writes,1conditional patch and repeat0extra/stable ETags, preserving tasks and later-backfilled notification.161repair/full296root pass/0skip and lint/format pass. Existing real report remains unchanged. After valid API credentials, rerun the no-flag repair dry-run and Refresh viewer; old manifest execute does not discover new candidates. No backend/UI/schema/PR/deployment changes.


## Live sample diagnosis after credential refresh

Read-only API reproduction for notification `293e810a-3361-4a4a-a11f-4e699794de28` finds zero tasks under the repair's full filter. Querying only its stored workflowInstanceId returns task `2508f5ed-3312-4e1f-a899-a8686a933ba7`, stage qa-review, status Completed. Instance, stage, projectNumber, definition and subject code match; task.context.subject.id is absent, so the required subject-ID predicate excludes this existing task. The generic no-exact-task reason does not mean the instance or task is absent.

Independent persisted evidence still prevents safe automatic Read classification. Notification creation is 2026-05-14T09:54:27Z; task creation is 2026-08-04T03:25:37Z, submit is 2026-08-04T03:26:03Z, and complete is 2026-09-09T04:57:19Z. Notification sender 293570e3-030d-4a88-9a71-a44e54c41d31 differs from submit actor f8b9b8f4-8c67-46a7-8124-52525fd59e55. Completion actor does match recipient f0e79abb-52b0-45e4-ab25-ffa4d98223ab. Relaxing subject-ID matching alone cannot make this historical notification eligible.

The existing notificationWfInstanceBackfill.js resolves missing links to one currently open instance by subject code and definition, without a creation-date bound. This makes a later link possible, not proven for this individual record. No real repair or code change was made during diagnosis. Evidence is output/1565502-sample-task-diagnosis.json. The refreshed dry-run scanned 23452 notifications, with45candidates,5081already-read,16pending,18310unresolved and0patches. Its exit1 reflects unresolved outcomes, not authentication failure. Related [[M6 Notification Tabs and Read State Technical Design]].


## User-approved instance-completed policy

The user explicitly removes context.subject.id and accepts a linked Completed instance as sufficient for FYA Seen. The script now applies linked-instance-completed to every FYA with a consistent explicit instance identity, without task existence, history, sender, recipient-action, title, workflow-family or chronological eligibility gates. This includes the sample's later-linked workflow intentionally. Missing/conflicting identity and missing/duplicate/invalid instances stay unresolved; false/absent completion stays pending.

Use existing normal workflow/instance GET by exact id; its completed flag must be boolean true. No backend changes or new deployment are needed. Raw notification metadata/ETags and conditional seen-only PATCH remain. Version3 binds notification API/container/RID/partition and instance:{id,completed:true,digest}. Instance API exposes no ETag/RID; execute re-reads full instance evidence, bypasses scan cache and rejects changes/reopening. Old manifests must be regenerated. Instance read plus notification patch is not atomic.

Separate scratch workspaces isolate CLI/tests and viewer/schema/tests; parent owns integration, assets, config docs and verification. Removed obsolete task rules/APIs and viewer explanation rather than keep a compatibility branch. Failing-before actual sample is unresolved vs candidate; unchanged replay passes after.139focused repair/viewer and249fullroot tests pass/0fail/0skip, scoped Node/browser lint and format pass, fresh CompletedInstanceSafety approves. Native CLI/Axios/parser/localAPI smoke proves1candidate/1pending/0drywrites, reopen and stale-ETag conflicts,1conditionalpatch and repeat0extra; instances/pending unchanged, task requests0.

Real DEV dry-run version3 totals23452notifications with479candidate,5081already-read,2623pending,15269unresolved and0failed/0patches.15210lack valid workflow identity;59lack a unique linked instance. Sample293e810a is now candidate. Exit1 reflects unresolved rows, not auth. Report0600 is updated at the default path. Browser proof on the restarted localhost4317 viewer exercises combined search/candidate filtering and exact current-record Inspect with unchanged ETag and zero errors. No real execute/deployment/new PR; user viewer retained, proof tab closed. Evidence: output/1565502-instance-policy-evidence.json. Related [[M6 Notification Tabs and Read State Technical Design]].


## Bulk snapshots and task-or-instance completion

User extends the one-off repair to completed instances OR Completed tasks and explicitly replaces slow N+1 lookups with full snapshots/maps. Existing normal instance/task GETs fetch complete nondeleted arrays once; raw notification pages retain ETags/RID/partition. Build duplicate-preserving ID and instance/stage maps, never overwrite ambiguity. The shared decision algorithm runs against map lookups in scan and uncached exact API reads in execute. Memory grows with reference populations; no new API/deployment/dependency.

Resolve meta.wfInstanceId, meta.workflowInstanceId, root workflowInstanceId and workflow-typed correlation; task links meta.task.id/meta.taskId/task-typed correlation. Legacy task.instanceId and modern workflowInstanceId can bridge to Cosmos instance records. Never infer Cosmos ID from Temporal runId/temporalId or parse opaque suffixes. Read wfInstanceId URL parameters and Cost Estimates route instanceId locally, never fetch links or guess from generic project paths. Instance+stage fallback requires a unique task across all statuses. Direct task identity ignores historical stage/status snapshots. Conflicting explicit identities stay unresolved.

Version4 adds taskContainer name and discriminated instance/task evidence while notification alone has RID/partition/ETag scope. Completed task proof works with pending/missing instance proof; direct Completed instance requires no task. Task-mediated instance proof preserves the bridge digest and nullable task status. Execute compares the exact reviewed proof, never silently switching branches. Reopen/change/delete/ambiguity conflicts before conditional seen-only PATCH; reads and PATCH remain nontransactional.

DI-11 stale stage guard failed unresolved vs candidate before correction; permanent regression now passes.173focused/284full root script tests pass0fail/0skip, scoped lint/format and fresh BulkLinksSafety approve. Native CLI/Axios/parser/localAPI proves3candidate/1pending,1instancebulk/1taskbulk/0referencepointcalls/0drywrites,3changed-proof conflicts,3conditionalpatches and repeat0extra; references and pending row unchanged. Two narration comments and one bulk config implementation comment removed; corrected policy/fresh-manifest public guidance retained, no HOLD/suppressions.

Real DEV v4 dry-run loads28590instances/21900tasks/23452notifications. Counters show1instancebulk/1taskbulk/235notificationpages/0pointlookup, with741candidate (678instance/63task),5081already-read,7962pending,9668unresolved,0failed/0patches. No wall-time speedup claim is made from this single coverage run. Existing sample293e810a stays candidate; a real task-completed candidate is searchable by task ID in the restarted localhost4317 inspector, whose current-record read matches ETag and leaves Seen unchanged. Screenshot/zero browser errors observed, proof tab closed, viewer kept. No real execute/backend change/deployment/new PR. Evidence output/1565502-completion-links-evidence.json. Related [[M6 Workflow Task Notification Linkage Audit 2026-12-03]].


## Nomination project completion and APFS/AEFS orphan policies

User explicitly adds two manual Seen rules. FM Team Nomination checks all nondeleted instances of exact code fm-team-nomination and matching context.subject.code/project number; any completed:true record can qualify even beside a pending/new lifecycle or stale explicit notification link. Notification subject.code/number/from.inputs.projectNumber must agree. Deterministic completed selection preserves duplicate selected-ID ambiguity; linked-work positive fallback remains.

Only APFS/AEFS additionally accept missing referenced instance or no resolvable instance link, including task-mediated absence. Existing pending instances are not orphan merely because tasks are missing. Invalid/conflicting aliases, duplicate matches, malformed task records and API errors never prove absence. Missing-link means no resolvable identity, not global nonexistence of every same-project instance. Report labels orphan separately and never fabricates completed:true; only notification.seen can change.

Version5 uses project-instance/orphan proof tags with selected instance/absence and bridge digests. Pure scripts/lib/fya-notification-policy.js owns indexing/decisions and shared total semantic validation for CLI/viewer; CLI owns HTTP/I/O/scope. All three bulk streams and zero per-row API lookup remain. Execute freshly queries project/absence and rejects changed selected evidence, appeared instances, restored tasks, proof switching or notification drift before conditional ETag PATCH. Normal references expose no RID/ETag; cross-container reads/PATCH remain nontransactional.

DI-12 keeps invalid duplicate nomination IDs visible for ambiguity; DI-13 removes irrelevant stale-stage gating on exact absence. DI-14 nullable fields first preserved obligations/unproved selectors; independent review then caught null optional task/instance/absence rejecting entire reports. Expanded existing public viewer regression failed400vs200 before narrow presence correction; candidate/patched still require real proof and tagged null required evidence rejects. Final197focused/308root tests pass0fail/0skip, lint/format and fresh ExceptionsFinalSafety approve. One redundant comment removed, no HOLD/suppressions.

Native CLI/Axios/parser/localAPI proves1project+2orphan candidates/0drywrites,3changed-proof conflicts,3conditional Seen patches and repeat0extra; pending existing-instance/ordinary rows and reference data stay unchanged. Real DEV v5 covers23477notifications/28599instances/21925tasks with1instancebulk/1taskbulk/235notificationpages/0pointlookups.3266candidate includes66nomination-project,2406APFSorphan,61AEFSorphan and733ordinary proofs;5086already-read,7956pending,7169unresolved,0failed/0patched. Dataset changed since prior scan; no exact policy-only delta or latency speedup is claimed.

Actual localhost4317 browser verifies project-number search and both new proof kinds with live full notification reads, matching ETags, absent Seen and zero errors. Proof tab closed and final v5 viewer retained. Report0600 updated; no real execute, backend change, deployment, commit or new PR. Evidence: output/1565502-exception-rules-evidence.json and output/1565502-exception-rules-native-smoke.json. Related [[M6 Workflow Task Notification Linkage Audit 2026-12-03]].


## Unconditional all-category FM Team Nomination cleanup

The user supersedes the completed-project rule with all FM Team Nomination notifications eligible Seen. Consistent exact stored root workflowCode/meta.definition.code establishes the family; null/undefined aliases are unset, while conflicting/malformed non-null aliases do not establish it. Project number, instance/task links and completion no longer matter. This includes FYI and absent category, not only FYA. Preserve valid identity/partition/date/Seen/ETag, nondeleted and recipient/createdBefore scope. Other FYA completion and APFS/AEFS orphan policies are unchanged.

Version6 stores obligation:{rule:'fm-team-nomination-all'},completion:'nomination-policy', with no project/instance/task/absence proof. No completed:true is fabricated. Remove obsolete project matcher/index/fresh query. Group FYA OR root/meta nomination alternatives before other query constraints; ordinary non-FYA stays outside scope. Execute rereads only N for nomination, checks reviewed digest/ETag and conditionally sets Seen; reference changes are intentionally irrelevant. Reject manifests1–5. Shared policy validation and viewer migrate in one cutover; root script remains manual/API-only/outside Git.

Prechange native assertion returned pending. Final195focused/306root tests and lint/format pass. Native CLI/Axios/common-api/HTTP fixture proves3category variants, ordinary FYI excluded, pending ordinary FYA retained,3N-drift conflicts,3synthetic Seen-only patches,0fresh reference reads and repeat0extra; reference data stays unchanged. NominationAllSafety approves. Comment review0deletions/0HOLD/0suppressions after actual dependency parser/HttpRequest probe and handler source proof. Initial test-only unused destructures fixed without suppression.

Real DEV v6 finishes2026-12-03T07:09:37.468Z:23722notifications/28600instances/21935tasks,238notificationpages/1+1referencebulk/0pointlookups,4446candidate/5171already-read/6989pending/7116unresolved/0failed/0patched. FM nomination has1237candidate/436already-read and0pending/unresolved. Population/data changed from v5, so no exact rule-only delta or latency gain is inferred. Private report0600 updated.

Actual browser verifies whole nomination/candidate filter1237 and a genuine FYI nomination's current API record with matching ETag, absent Seen and no reference completion evidence. Screenshot/zero errors observed; proof tab closed, final v6 viewer retained on localhost4317. No real --execute, backend/deployment/commit/new PR. Other linked-work proof reads/PATCH remain nontransactional. Evidence output/1565502-nomination-all-evidence.json and output/1565502-nomination-all-native-smoke.json. Related [[M6 Workflow Task Notification Linkage Audit 2026-12-03]].


### Viewer label meanings

Pending is a repair outcome, not necessarily a stored task/Temporal status. The resolver found usable linked work but no qualifying completion proof, so the script does not set Seen for that row. A task with Not Started or In Progress can appear in this group. This does not prove the Temporal execution is running.

Unavailable is only the viewer fallback for a null, undefined or empty display value. The table renders workflowCode / stage; fm-team-nomination / Unavailable means notification stage metadata is absent, not that the workflow instance cannot be found. Missing display metadata can coexist with candidate. Nomination eligibility ignores stage and work completion. Source: scripts/fya-notification-report-viewer/app.js text/renderRows and scripts/lib/fya-notification-policy.js linkedDecision/familyOf.


## Exact missing linked-task Seen cleanup

The user reports notification1cac333f-98cf-4a63-8ee3-e0b74a40278d referencing missing task1dd04104-e28b-47ea-8a49-2cb62eecf81d and approves analogous FYA cleanup across families. V6 resolved the exact task ID but grouped zero and duplicate matches as unresolved. V7 distinguishes zero exact matches: valid explicit task ID with no live task via normal API qualifies Seen, including when its instance remains pending. No-ID/stage-only lookup, conflicting/malformed IDs, duplicate/malformed returned task rows and API errors do not establish absence. This is not a claim of physical Cosmos deletion.

Version7 proof is obligation:{rule:'missing-linked-task',taskId},completion:'orphan-task',absence:{kind:'missing-task',taskId}, with exact matching keys/IDs and no instance/task completion evidence. Reuse existing maps/shared generator/adapter. Direct Completed-instance proof can win first; otherwise missing-task precedes audit-instance orphan. Other nomination/completion/audit rules and FYA-or-nomination population remain. Fresh execute rereads exact task and rejects restoration of any status, N drift or proof switching before conditional Seen-only patch. Old manifests1–6 reject. Viewer searches missing-task IDs and reads N only on Inspect; no task/instance/snapshot state is changed.

207focused/318root tests and lint/format pass. Before-change target assertion failed unresolved vs candidate. Added regression initially compared normalized JSON fixture to undefined-valued source; parent fixed pre-execution snapshot comparison, not production logic, and corrected viewer fixture ID. Native CLI/Axios/common-api/HTTP smoke proves2missing candidates, existing-task pending, stage-only unresolved,2restored pending/Completed conflicts/0writes,2synthetic Seen patches and repeat0extra; references unchanged. MissingTaskSafety approves; comment0deletions/HOLD/suppressions,4source-proven protocol keeps.

DEV v7 finishes2026-12-03T13:45:09.424Z with23731notifications/28602instances/21945tasks,238rawpages/1+1referencebulk/0pointlookups.7052candidate all orphan-task;9628already-read/6991pending/60unresolved/0failed/0patched. Reported N is candidate for the exact task. Actual browser N-ID filter/current API Inspect confirms same task selector, matching ETag, absent Seen and no fake completion; exact task-ID search finds it. Screenshot/zero errors observed, proof tab closed, final v7 viewer4317 retained; report0600. Data/read state changed since prior scan, no policy-only delta or speedup claimed.

No real --execute by the assistant for this change, backend/app feature edits, deployment, commit or new PR. Task restoration can race the final N patch because absence/PATCH are nontransactional; use a quiet window. Evidence output/1565502-missing-task-evidence.json and output/1565502-missing-task-native-smoke.json. Related [[M6 Workflow Task Notification Linkage Audit 2026-12-03]].


## Production promotion to prd on 2026-12-07

The user requests production notification PRs. Fresh ADO confirms DEV113759,113760 and113883 Completed. Selective first-parent backports use fresh isolated prd worktrees, not a whole-dev merge. Root adhoc scripts/reports/private env and later task-ownership changes remain outside both PRs.

| Repository | PR to prd | Head | Changed files |
| --- | --- | --- | --- |
| m6 | [114532](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114532) | `6bcb903c7cf82bfb9608cee46bcbf960f0af2bcd` | 5 |
| m6-functions | [114533](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114533) | `fe239ff97f71a94d55fdba98dc82d4d2d310b856` | 6 |

FE keeps server eligibility authoritative and refreshes after read ACKs/live invalidation/day/focus/visibility. BE owns UTC SQL retention plus internal-dev raw paging and conditional ETag patch. Existing production date/Cosmos/UCSR helpers are reused. No new scheduler, deletion, client age filter, package or config change.

Fresh readback confirms both Active/non-draft, target refs/heads/prd, work item1565502, exact source/file sets and successful merge computation. Autocomplete is off. All11 remote Git blobs match verified source; PR descriptions cross-link companions. The frontend screenshot is actual compiled source over synthetic HTTP, attached to the ticket as164623f5-287c-4340-bc3e-0295aeb4c691. This is not production visual/auth/data proof.

FE50focused/2407full tests, production build, scoped lint/format and19browser checks pass with zero browser/console errors. BE122focused tests,7real local Cosmos retention cases and13actual handler/shared-helper/SDK/HTTP scenarios pass, including auth/gzip/paging, Seen-only mutation and stale412/no fallback. Independent frontend/backend-security/comment reviews approve. No comments require removal and deslop adds no unrelated edits.

Full BE3559pass/2fail/21skip. M3 external-definition copy equality conflicts with FYA category in the sibling reference JSON; Redis readiness fake-timer test times out. Both failing test/implementation blobs equal prd basea5ab3f7e and do not import changed handlers. No baseline run, rerun or suppression; do not claim measured baseline failure or CI-green. One status pass finds no review threads or matching source/PR-merge builds.

Keep backend-before-frontend rollout. Azure host/EasyAuth, live Redis and production data remain untested. Build budget/CommonJS warnings and the local screenshot icon-font fallback are documented. Source owners/reviewers/verifiers and owned proof resources are stopped/cleaned; original checkouts, new worktrees and user services are preserved. No merge, deploy or real data repair execution.

Evidence `output/1565502-prd-delivery-evidence.json`, per-repository verification/readback JSON/logs. The v7 manual repair evidence above remains separate. Related [[M6 Workflow Task Notification Linkage Audit 2026-12-03]].


## Viewer report-load recovery on 2026-12-08

The report was not missing. The default dry-run JSON already had version7 and30799rows. Retained server4318 returned HTTP400 “Expected a version 2 report with the selected mode, scope and rows.” Its current HTML shell did not prove compatible retained API code. The earlier instruction to use4318 was incorrect.

Existing http://127.0.0.1:4317/api/report returned HTTP200,30799total and50first-page rows. Actual browser rendered the report and filters with no load error or browser error; proof tab closed, both user servers retained. Snapshot counts are12680candidate,6988already-read,1633unresolved and9498pending. This is inspection, not a newly generated report or data execution.

To generate a fresh report intentionally, run `node scripts/repair-fya-notification-read-state.js`. It defaults to dry-run, reads scripts/.env and writes scripts/repair-fya-notification-read-state.dry-run.json; then refresh the Dry-run report in a compatible viewer. Do not add --execute to generate a report.

Use explicit viewer ports and validate `/api/report`, not just `/`, before recommending an already-running server. A retained Node process does not reload module code after report/schema upgrades. No app/script feature changes, real backend Inspect, token validation, report regeneration or repair. Evidence output/1565502-viewer-load-recovery-20261208.json. Related [[M6 Workflow Task Notification Linkage Audit 2026-12-03]].

