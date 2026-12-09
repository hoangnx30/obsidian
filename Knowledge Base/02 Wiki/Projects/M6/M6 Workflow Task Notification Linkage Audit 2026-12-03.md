# M6 Workflow Task Notification Linkage Audit 2026-12-03

Goal: determine whether workflows, human tasks, and notifications are linked across the current development source.

Verdict: linked, but not uniformly coupled. All 23 active reference definitions resolve to exported worker workflows through the Functions name map. A task does not guarantee an app notification. Notification read state does not represent task completion. Reset cleanup and multi-record persistence have reproducible gaps.

Related: [[M6 Project Workflows]], [[M6 Architecture Overview]], [[M6 Workflow State Ownership Proposal]], [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Historical Notification Read State and Retention Ticket 1565502]], [[M6 APFS AEFS Reminder Cross Workflow Notification Diagnosis]].

## Evidence boundary

Four freshly fetched `origin/dev` archives were inspected without changing the working checkouts. Root checkouts were mixed feature, production, and release branches, so they were not treated as one coherent current system.

| Repository | Inspected revision |
| --- | --- |
| m6 | `2043a9500630411feff70ebb97fa639f17ebe517` |
| m6-functions | `ab6262e546a43cf9294752e3d63f39dfe5339d5c` |
| sovops-m6-default | `92204a3abd9bd48dd6d05ac4876ed620b6a6e742` |
| m6-reference | `0b2567ad00e41aa32714dcc04c24007c3fb4983d` |

Four read-only research slices covered the engine, backend/jobs, frontend, and definition/registration coverage. Parent verification corrected overbroad findings from those slices. In particular, deterministic initial notification identity applies only to UCSR monitoring, Cost Estimates, split-identity starts, and applicable reconciliation paths. It does not apply to every initial workflow notification.

This is not a deployed-system audit. No live Cosmos, Temporal, recipient feed, SSO session, email, or M3 delivery was inspected. No application source, tests, tickets, PRs, workflow records, or notification records were changed. Local smoke used actual modules and synthetic external adapters.

## Identity and ownership

| Record or concern | Current link |
| --- | --- |
| Cosmos workflow instance | `instance.id`, definition, subject, `currentTasks` |
| Temporal execution | Workflow ID and run ID; FA split identity additionally persists `temporalId`, identity version, and first-execution run binding |
| Human task | `task.id`, `workflowInstanceId`, legacy `instanceId`, definition and subject; task trail stores responses |
| Generic engine notification | Independent notification ID, recipient `to`, category, `meta.wfInstanceId`, optional `meta.task.id` and task status/stage snapshot |
| Certain stable-start notifications | Also add `meta.workflowInstanceId`, `meta.taskId`, template/media/recipient and deterministic notification ID |
| Scheduled APFS notification | Root `workflowInstanceId`; `meta.task.stage/status`, but no exact task ID in that object |
| Specialized worker APFS notification | `correlationId = workflowId`, `correlationType = workflow`, `runId`, and `meta.taskId/stage/action/apfsMonitoringId` |
| Generic daily FYI | Task correlation rather than necessarily a workflow-instance field |
| Business record | Project/country subject plus `apfsMonitoringId`, `aefsMonitoringId`, PAP ID, or FM setup ID, depending on family |
| Read state | Recipient-owned notification `seen`; independent of task actions/status |

The schema is therefore a set of conventions, not one universal foreign-key contract. Monitoring ID is not a workflow lifecycle ID. Notification ID is not task ID. Notification task status is a creation-time snapshot, not an authoritative live task lookup.

Source anchors at the revisions above:

- Worker `src/services/workflow-service.ts:399-427,2281-2364` creates instances and task links.
- Worker `src/services/workflow-service.ts:508-515,716-755,2791-2843` distinguishes stable-start metadata from general notifications.
- Worker `src/activities/apfs-notification.ts:402-460` persists specialized notification correlation and task/monitoring metadata.
- Functions `src/services/apfs/apfsNotificationService.js:288-313` creates the scheduled APFS shape.
- Functions `src/utils/workflowIdentity.js` and `src/functions/workflow/updateTaskResponseV2.js` resolve lifecycle-aware Temporal handles.

## End-to-end operation

Legacy Functions start/response endpoints still perform direct database transitions. V2 endpoints route to Temporal signals or Updates. Worker activities call `WorkflowService.startWorkflow` and `applyTaskResponse`; stage/action definitions determine task assignment and transitions. App notification persistence, SignalR, cache, and mail are subsequent effects, not one transaction with instance/task writes.

The frontend queries instance/task records for My Tasks and All Tasks. Project task links select the relevant project screen and monitoring/setup item. Notifications use their own IDs for read operations and task IDs when available for task responses. Many alerts only navigate to the relevant screen.

Evidence:

- Worker `src/workflows/definition-driven.ts:44-219` exposes start, reply, and instance handlers.
- Functions `src/services/workflowService.js:15-154` and `src/functions/workflow/updateTaskResponse.js` retain legacy persistence.
- Worker `src/services/workflow-service.ts:813-920,961-1189,1211-1285` loads task/instance/definition, applies transitions, and emits effects.
- UI `src/app/core/services/api.service.ts:1538-1608` provides legacy/V2 response APIs and metadata-based resolution.
- UI `src/app/features/task/project-task/project-task.component.ts:1658-1740` covers task navigation.
- UI `src/app/layout/notification/services/notification.service.ts:179-245,506-549` separates read acknowledgements from task responses.

## Active definition coverage

Inventory method: parse `m6-reference/workflow/definition/*.json`; exclude `*-bak` snapshots and require `active === true`. Compare each definition code against `resolveWorkflowName` mapping and the worker index's exported function/const declarations. Result: 23 definitions, 23 resolvable worker exports, no missing active definition registration.

| Family | Active definition codes | Notification route |
| --- | --- | --- |
| Project QA assessments | `project-preliminary-risk`, `financial-management-assessment`, `financial-analysis` | Generic stage/action app and mail |
| Readiness and reassessment | `fm-readiness-assessment`, `fm-reassessment` | Configured assignment/action app and mail |
| Nomination | `fm-team-nomination` | Custom orchestration with shared persistence; app/mail and child starts |
| FA and UCSR | `fa-reporting-auditing-setup`, `use-of-country-systems-reporting`, `use-of-country-systems-reporting-monitoring` | Configured app/mail, including unlock and monitoring cases |
| APFS and AEFS | `apfs`, `aefs`, `apfs-pre-closing-monitoring` | Shared persistence plus specialized workflow/activity/job notifications; APFS app delivery is not inferred solely from generic definition channels |
| Covenant lifecycle | `fmc-setup`, `fc-setup`, `fmc`, `fc`, `pc-tagging`, `project-covenants-unlock` | Monitoring/unlock/action producers exist; FMC/FC setup definitions explicitly have empty media |
| Action plans | `fmap-setup`, `fmap-monitoring` | Tasks exist; setup has no notify block; monitoring has empty media |
| Country and sector | `country-fm-assessment`, `sector-fm-assessment` | Definition-driven tasks and initial app alerts |
| Cost Estimates | `cost-estimates` | Reference-backed command-queue workflow with operation-keyed notifications and stronger conditional writes |

Registration anchors: worker `src/workflows/index.ts:1-39`; Functions `src/services/temporalService.js:12-44`. The UCSR setup filename is singular `use-of-country-system-reporting.json`, while its definition code is plural `use-of-country-systems-reporting`.

Job/document/AI/sharepoint workflows do not all represent human task workflows. They were traced as supporting integrations, not counted as missing human-task definitions.

## Findings register

These are local audit findings, not newly created Azure DevOps tickets.

### LNK-01. Reset misses existing notification linkage conventions

Status: reproduced with actual producer and reset modules, synthetic persistence.

Functions `src/services/migration/resetFmWorkflows.js:98-108` selects only `c.meta.workflowInstanceId`. Ordinary PPRA start and submit notifications from the current worker use `meta.wfInstanceId`. Scheduled APFS notifications use root `workflowInstanceId`; specialized worker APFS uses workflow correlation metadata.

The smoke created an actual PPRA instance, task, initial notification, and submit notification. Actual reset in `dryRun:true` matched one migrated instance and one task, but zero of its two linked notifications. Its query adapter evaluated the exact metadata field requested by the production query. This proves a producer/consumer schema mismatch locally, not the number of orphan notifications in any deployed environment.

Risk: explicit migration reset can leave historical cards pointing at deleted lifecycle records. This differs from intentionally retaining history after ordinary completion/cancellation.

### LNK-02. Instance, task, and notification writes are not atomic

Status: reproduced by failure injection into actual `applyTaskResponse`.

Worker `src/services/workflow-service.ts:1159-1174` patches the instance before the updated/new task writes at `1211-1237` and notification writes at `1250-1254`.

For an actual PPRA `accept` action, the synthetic task storage rejected its write. The persisted instance changed from `For QA Review` to `QA Review In-Progress`, while the stored task remained `Not Started` and otherwise unchanged. Recovery depends on retries/reconciliation. No claim is made that every interrupted transition remains permanently inconsistent.

### LNK-03. Scheduled APFS dedupe is not lifecycle-scoped

Status: source-confirmed predicate gap; live recurrence not inspected.

Functions `src/services/apfs/apfsNotificationService.js:74-95` dedupes by monitoring ID, stage, recipient, event, and non-deletion. It does not include workflow instance ID or task ID. The caller at `448-465` skips creation when this predicate finds a match.

Consequence under a new lifecycle reusing the monitoring ID: an old notification satisfying the predicate suppresses a fresh reminder. Worker action notifications use stronger workflow/task/action identities, so this is not a claim about all APFS producers.

The older cross-workflow task-selection problem described in [[M6 APFS AEFS Reminder Cross Workflow Notification Diagnosis]] is not simply repeated here. Current APFS task queries include definition code and monitoring-ID guards at `100-150`.

### LNK-04. Notification responses choose V1/V2 differently from the generic API

Status: source-confirmed divergence; mixed-instance end-user failure not replayed.

UI `src/app/layout/notification/services/notification.service.ts:520-541` derives V2 from `environment.temporalWf`. UI `src/app/core/services/api.service.ts:1538-1588` can instead resolve the actual task's instance and inspect `temporal` or `runId`; explicit booleans bypass that resolver. Unlock handling also explicitly forces V2.

Risk: a legacy notification or configuration drift can send an action to a different engine than the instance owns. This is a routing risk, not proof that every current environment is misconfigured.

### LNK-05. Task creation does not universally create a notification

Status: observed with actual start module and current definitions.

`fmap-setup.json` has assignment/actions but no notify block. `fmc-setup.json:48-63` and the equivalent FC setup block explicitly set `media: []`. The engine normalizer enables channels only through explicit app/mail config or media at `workflow-service.ts:2665-2704`.

Actual starts of FMAP, FMC, and FC setup each produced one task and zero app notifications. This is the configured start behavior. It is not automatically a product defect, and it does not imply that no later reminder/job can notify about these tasks.

### LNK-06. Dangling non-APFS integration vocabulary

Status: source inventory only.

`non-apfs` remains in frontend codes and Functions `projectAssessmentWorkflows` at `temporalService.js:47-56`, but has no active reference definition, explicit name mapping, or exported worker workflow in this snapshot. Its resolver falls through to the literal `non-apfs`; the task UI has no dedicated route case and defaults to preliminary.

Treat it as unsupported or legacy vocabulary until a real active caller is established. Do not count it as a broken one of the 23 active registered definitions or invent a new workflow to fill the gap.

## Synchronization and delivery risks

Generic notification IDs use random UUIDs unless a stable-start or operation-specific path replaces them. Insert-only creation preserves read state for the same ID, but cannot dedupe two attempts that generated different IDs. APFS/AEFS/FC/FMC specialized producers use stronger identities.

Some post-response notification hooks catch delivery errors. A committed task transition is therefore not proof of email/M3/SignalR delivery. Some optional nomination child-start failures are logged rather than propagated; parent completion alone does not prove all optional child workflows exist.

The notification UI treats SignalR as invalidation and re-fetches the server feed. `notification.service.ts:133-166,745-749` replaces the list using a versioned GET result and merges read state for returned IDs. There is no direct live-message insert. A stale server result can temporarily omit an arrival; this remains an inference about backend consistency, not a reproduced lost-notification defect. Client preservation of every missing row would conflict with server-owned retention unless the protocol distinguishes deletion/retention from stale absence.

Task and notification screens have separate fetch/refresh paths. Their lists are not a single transactionally synchronized view.

## Correct lifecycle semantics

A workflow can have multiple tasks and multiple recipient notifications. An FYI recipient need not be the current assignee. FYA is fixed at notification creation, not a live active-task classification.

Opening a notification or its action dialog marks the notification Read independently of the business action result. Mark all as read must not complete tasks. Completing/cancelling a task does not automatically mark all linked notifications Read or delete them. These are the approved history semantics, not broken linkage.

Current DEV Functions `src/functions/notification/getUserNotifications.js:27-36` applies server-owned retention to Read notifications older than the calendar-month cutoff. Unread history is not hidden solely for age. No terminal-status join is used to expire ordinary notification history.

## Exercised verification

The smoke loaded actual DEV TypeScript through the installed compiler and actual Functions JavaScript through an isolated module loader. Cosmos, Redis, Graph directory lookup, SignalR, and HTTP/cloud side effects were replaced only at external boundaries. No real Graph mail or network calls were allowed. An in-memory query adapter is not Cosmos SDK/query-engine verification.

| Scenario | Observed result |
| --- | --- |
| Actual reference PPRA start then submit | Same task ID persisted, instance moved to QA review, assignee became reviewer, notification carried instance/task identity, notification SignalR emitted |
| Actual notification read service | Own recipient's ID acknowledged, another recipient's ID rejected, task records unchanged |
| Actual same-ID producer retry | Existing Read notification remained Read |
| Actual PPRA accept with rejected task write | Instance status advanced while stored task stayed unchanged |
| Actual migration reset dry-run on PPRA records | Instance/task selected; both `meta.wfInstanceId` notifications missed |
| Actual FMAP/FMC/FC setup starts | Each created a task with no app notification at start |
| Actual PPRA cancel | Instance became terminal and task Cancelled; notification count and another recipient's unread state stayed unchanged |
| Definition/name/export inventory | All active reference codes resolved to exported worker entrypoints |

No permanent tests were added or run for this read-only investigation. No UI browser flow, deployed workflow history replay, or historical data repair was performed.

## Recommended order

1. Establish a canonical lifecycle/task correlation contract and fix the identified reset consumer against all current producer shapes. Do not rename notification IDs or infer lifecycle from monitoring ID alone.
2. Scope scheduled APFS reminder dedupe to the intended lifecycle or task occurrence.
3. Use one ownership-based V1/V2 routing decision for notification actions and task actions.
4. Address interrupted multi-record transitions with explicit recovery/idempotency rather than claiming that Temporal makes external writes atomic.
5. Confirm whether silent setup notifications are intentional before changing definition channels.

These are recommendations, not implementation approval. Existing approved notification retention and read semantics remain unchanged.

Principle applied: Prove It Works. Source inspection was followed by actual-module smoke and failure injection; source, synthetic runtime, and deployed behavior remain separate claims.

throughput checkpoint: n/a, read-only investigation

## Local implementation after the audit

The user requested one ownership shape and canceled the earlier script request. The implementation changes the existing mixed working checkouts in place, not the pinned DEV audit archives above. Existing unrelated changes remain untouched. No commits, PRs, deployments, backfill, or cloud writes were performed.

### Canonical ownership

- New workflow notifications persist root `workflowInstanceId`, the Cosmos instance ID.
- Task-scoped notifications also persist root `taskId`, the exact Cosmos task ID.
- Workflow-only notices omit `taskId`. Non-workflow notices omit both fields.
- Notification IDs, transport correlations, Temporal runs, monitoring IDs, and document-request IDs remain separate.
- New producers stop authoring notification identity through `meta.wfInstanceId`, `meta.workflowInstanceId`, `meta.taskId`, or `meta.task.id`. Business metadata and task stage/status snapshots remain.

Functions feed normalization and frontend ingestion read known historical aliases without rewriting stored records. Valid canonical strings take precedence, then ordered legacy fields. Specialized APFS/AEFS/FMC/FC workflow correlations require the matching producer code, definition code, alert type, workflow correlation type, and encoded notification-ID prefix. Arbitrary correlations cannot establish Cosmos ownership.

Historical `upload-additional-documents` notifications can store a document-request ID in `meta.taskId`. That value is not promoted to canonical task ownership. New specialized notices preserve this business reference as `meta.documentRequestId`; they omit `taskId` unless an actual Cosmos task is available.

### Consumers and safety

Frontend navigation and task actions read root fields. Existing route parameter names stay unchanged. A notice missing exact task ownership only navigates; the project-wide latest-unlock-task lookup is removed.

Functions cleanup/export boundaries and the two worker cleanup boundaries retrieve historical candidates, then apply canonical-first ownership filtering. An effective workflow ID outranks a matching task ID. This prevents foreign lifecycle records with conflicting legacy fields from entering deletion inputs. Worker candidate SQL is shared in `src/utils/constants.ts` and does not gate fallback on `IS_DEFINED`; invalid canonical values must reach the ownership filter.

Independent review caught a newly introduced foreign-workflow deletion path. Before the fix, direct FA reconciliation and final APFS cleanup regressions lost the expected `foreign-workflow` and `foreign-task` records. The shared postfilter closes that path. A second review caught the Cosmos cross-type `taskId != null` predicate; the diagnostic now uses `IS_STRING(...)`, consistent with [Cosmos comparison semantics](https://learn.microsoft.com/en-us/cosmos-db/query/operators#equality-and-comparison-operators).

### Exercised runtime proof

Actual modules ran through worker generation, insert-once persistence, the Functions handler served over localhost HTTP, and frontend ingestion/navigation/action methods. Exact task/workflow ownership survived the flow. A repeated notification ID preserved Read state; historical source records were unchanged.

Fifteen pre-change versus post-change serialized producer scenarios preserved display content, recipients, categories, read state, workflow codes, and snapshots. Nine direct worker/backend ownership-filter scenarios agreed on canonical precedence, foreign workflow exclusion, legacy task conflicts, document requests, and malformed encoded correlation input. The existing redundant-cleanup CLI dry-run selected canonical and historical owned records while excluding a conflicting foreign canonical record, with external I/O replaced by local adapters.

These proofs do not execute the Cosmos query engine, live Temporal histories, SSO browser navigation, email, or M3 delivery. Notification read/retention semantics, delivery identities, task transitions, and Temporal command sequences are unchanged. Unrelated audit findings about dedupe, atomicity, routing policy, or silent setup channels remain outside this refactor.

### Rollout

Deploy the frontend canonical-field reader before switching producers, then Functions and the worker. Legacy-only frontends cannot consume ownership stored only in root fields. No automatic repair or reassignment of unidentified historical notifications is added.

Related source documentation: `openwiki/architecture/overview.md#notification-ownership`. Related concepts: [[M6 Architecture Overview]], [[M6 Project Workflows]], [[M6 Notification Tabs and Read State Technical Design]].

### Final local verification

- Angular notification suite: 70 passed. Production build passed with bundle/CSS budget and CommonJS warnings. Scoped lint passed.
- Worker final full suite: 1,535 passed, 12 skipped, 126 passing suites. Build and final scoped safety lint passed. The direct cleanup scenarios include canonical, historical, invalid canonical, foreign workflow, and conflicting task-alias records.
- Functions full run outside `src/utils/redis.test.js`: 3,549 passed, 21 skipped, 266 passing suites. The initial complete run observed a 5-second Redis readiness-test timeout. Redis production/test files were not changed or rerun to confirm it. After deleting one query-wiring-only test, the remaining four diagnostic behavior tests passed.
- Existing root cleanup suite: 32 passed. The redundant-cleanup CLI also passed the adapter-isolated native dry-run.
- Independent review findings were fixed. The last ownership review reported no remaining Important/Critical findings in scope. Comment reviews removed 13 narrated lines; external UTF-16 and Jest-registry constraints remain.

No claim is made that the unexcluded Functions full suite is green, that Cosmos SQL was executed against a live account, or that the mixed local branches represent one deployed DEV revision.

## Completed DEV pull requests

The user subsequently requested PRs into `dev`. Notification-only patches were transferred into fresh worktrees under `.worktrees/notification-ownership-dev/`, not committed from the mixed original checkouts. Existing dirty roots and older `*-notification-linkage` worktrees remain untouched.

| Repository | Completed PR into dev | Source commit | Changed files |
| --- | --- | --- | --- |
| Frontend `m6` | [114008](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114008) | `4cbe51150f7e801bbb5a58fc867b745bcdbb8a8a` | 4 |
| Functions `m6-functions` | [114012](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114012) | `54988eb9bc804996cb6ed4049d10ddc84f88c0a4` | 34 |
| Worker `sovops-m6-default` | [114013](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114013) | `4f8710f02a2920bbee34fdc72379868b98b4140a` | 22 |

All use branch `refactor/notification-ownership-dev` and target `refs/heads/dev`. They were initially published Active/non-draft with auto-complete disabled and successful merge previews, then read back as Completed on 2026-12-07. Their exact reviewed source commits and four/34/22-file deltas, not later DEV changes, define the production promotion below.

### Initial fresh-dev integration and checks

Frontend baseline `2043a950` preserved server-owned retention, thin-client refresh, TestBed teardown, and the existing notification mutation API/routing policy. The model/service applied cleanly; conflicting specs were adapted to the authoritative-feed path. Its 84 notification tests, production build, scoped lint, and native actual-service ownership smoke passed. Bundle/CSS budget and CommonJS warnings remain.

Functions baseline `ab6262e5` retained the server UTC retention query while adding response normalization. The full run passed 4,097 tests with 18 skipped, excluding the previously observed Redis readiness-timeout test. A detached `m6-reference` fixture worktree at `0b2567ad` and dummy `COSMOS_ENDPOINT=https://unit-tests.invalid` with an empty connection string supplied test prerequisites only. No configuration file or real credential was committed. Scoped lint passed.

Worker baseline `92204a3a` also moved initial-notification recovery and Cost Estimates deduplication through the shared broad candidate query and exact postfilter. The original Cost Estimates API/fixture behavior remains. A callback annotation was removed to preserve generic-filter inference; the fresh-dev assignment-notice test now asserts root ownership. Full Jest passed 1,579 tests with 12 skipped, followed by a successful build. Scoped lint reported zero errors and 14 warnings. Both document-request activities were inventoried and left unchanged because they do not directly persist notifications.

The native actual worker → insert-once storage → localhost Functions HTTP → frontend consumer flow passed again against the fresh-dev worktrees. Same-ID Read state, canonical precedence, exact task actions, unchanged historical records, and four feed/live normalization cases passed. Independent safety review reported no patch-introduced Important/Critical findings. Final comment review required no changes.

Live Cosmos SQL, SSO browser navigation, deployed Temporal replay, and outbound delivery remain unverified. CI is not certified by these local checks. Deploy the frontend reader before Functions and worker producers.

### Utility complexity clarification

The user questioned the notification utility's size after PR publication. The ownership additions serve historical compatibility, not the canonical schema itself. Functions `normalizeNotificationIdentity` reads known legacy fields; `specializedWorkflowInstanceId` limits correlation fallback to known producers; `filterNotificationsByOwnership` prevents task matches from overriding foreign workflow ownership; generated identity SQL applies legacy resolution before JavaScript normalization is available. Worker repeats ownership filtering at its own persisted-row boundary.

The implementation chose to preserve known historical links without a data migration. That decision leaves legacy field precedence, domain exceptions, and SQL generation in the runtime utilities. New canonical records need only root `workflowInstanceId` and `taskId`; they do not require workflow-family or encoded-ID inspection. A genuinely canonical-only runtime requires legacy data to be standardized first, or an explicit acceptance that unidentified historical notices lose task/workflow actions. Moving the same resolver into another file alone does not remove its complexity.

At that point, the explanation did not authorize a migration or compatibility removal. Existing insert-once/read-state protections are independent of ownership normalization and must not be discarded with legacy resolution.

### Accepted canonical-only cutover

The user then explicitly accepted unresolved historical ownership. Old notifications should still be fetched and displayed; their existing business navigation is best effort. This supersedes the earlier requirement to recover exact historical task/workflow links. No migration, backfill, repair script, or live data write is authorized or needed.

The target runtime reads only root `workflowInstanceId` and `taskId` for ownership. Remove metadata/correlation promotion, specialized encoded-ID guards, generated identity SQL, broad candidate queries, and JavaScript legacy postfilters. Keep existing URL construction, notification content/metadata, category/history policy, authorization, retention, insert-once behavior and read acknowledgements.

Canonical cleanup can use a small static predicate shared within each package. Match root workflow IDs first; only when `workflowInstanceId` is absent may a root task match apply. A foreign workflow must not be overridden by a coincident task ID. Old metadata-only records are not recovered for ownership cleanup/deduplication or exact task actions.

Before editing, the actual Functions GET and frontend service preserved an old card's title, preview, category, metadata, base URL `/projects/P1/preliminary`, and stored source record without starting a task. Ingress also synthesized root IDs from old metadata; that synthesis is the part explicitly being removed. This baseline is adapter-isolated native execution, not SSO browser or live Cosmos evidence. The existing three DEV PRs are the publication targets.

### Canonical-only implementation and publication

The accepted cutover is implemented and published as one normal follow-up commit per existing PR, without rebasing published history or force-pushing. Azure DevOps readback confirmed the heads and changed-file counts in the table above, `refs/heads/dev` targets, Active/non-draft status, auto-complete disabled, merge-preview status `3`, and the exact updated cross-linked Markdown descriptions.

Neither package's `utils/notification` file remains in the aggregate PR diff. The proposed legacy ownership resolvers, generated identity SQL and postfilters were removed rather than moved elsewhere. Existing category, notification creation, timestamp and saved-read-state utilities remain unchanged from DEV. Canonical cleanup uses the small shared constants; dedupe/recovery use direct root comparisons. Existing business URL construction remains intact.

| Package | Final tests | Other checks |
| --- | --- | --- |
| Frontend | 62 notification/model tests passed | Production build and scoped ESLint passed; existing budget/CommonJS warnings remain |
| Functions | 4,083 passed, 18 skipped | Scoped ESLint passed; only the previously observed Redis readiness-timeout file was excluded |
| Worker | 1,565 passed, 12 skipped | Full coverage gate and build passed; scoped ESLint had 0 errors and 14 existing warnings |

The focused worker run passed 173 tests but could not meet the repository-wide coverage threshold when collecting all source files from a subset; the subsequent full coverage run passed the gate. Verification also exposed lost query-result type inference after removing the generic ownership filter. `WorkflowService` already has a local `Notification` type, now used for the result annotation. The existing monitoring-deletion test store was updated from broad legacy candidates to the canonical query contract, retaining meaningful lifecycle, foreign-record and raw-history assertions.

The final native actual worker → insert-once storage → localhost gzip HTTP GET → actual frontend service smoke passed. It checked 15 canonical producer scenarios, persisted Read state on same-ID retry, exact raw old records, unchanged card content/base navigation, no inferred historical task action, and the exact canonical task action. The historical base destination matched the pre-edit pin. These are adapter-isolated module/HTTP checks, not browser or live-database proof.

Independent safety review found no Important/Critical regressions. The latest comment/suppression review found no actionable changes; two comments disappeared with their removed prefix-inference paths. No new suppressions, compatibility shims, migrations, backfills, scripts, merges, deployments or live data writes were introduced. Mixed original checkouts, prior worktrees, unrelated services and the worker dependency symlink were preserved.

Live Cosmos SQL, authenticated SSO navigation, deployed Temporal replay, outbound delivery and CI remain uncertified. That canonical-only revision left historical records without root ownership outside exact ownership cleanup/dedupe/actions. The subsequent frontend restoration below separates legacy UI reads from canonical-only backend queries. See [[M6 Historical Notification Read State and Retention Ticket 1565502]] for the separate historical read-state work; this cutover does not change that policy.

### Frontend backward-compatibility clarification before restoration

The user asked whether the `notification.service` changes were backward-compatible with old data. Before the restoration below, they were not fully compatible. Rendering and basic URL navigation remained, but legacy metadata-only task actions and exact workflow targeting did not. Describing all old frontend logic as preserved was too broad.

At frontend commit `4685833ee`, `see()` read root `taskId` at line277 and root `workflowInstanceId` for sidebar targeting at line328. `respond()` read root `taskId` at line501; after marking the card read, a missing root task ID opened the URL and returned before showing the workflow dialog. A populated old `meta.task.id` did not restore that action.

Native execution of the actual `NotificationService.respond()` confirmed the difference. An Approve notice with only metadata IDs opened `/projects/P1/preliminary` with no task dialog. The equivalent notice with canonical root IDs opened the dialog for `old-task`. External dependencies were adapter-isolated; no browser, live action or stored data was changed.

If preserving old frontend behavior is required, the smallest proposed fix is canonical-first reads with fallbacks to the exact fields the old frontend already used. This belongs at the frontend consumer, not in a backend identity normalizer, encoded-prefix resolver or generated SQL layer. It does not require a data migration. This Q&A did not change application code or the PRs.

### Restored existing frontend field fallbacks

The user explicitly approved fallback to old fields because old notifications remain. Frontend PR114008 now prefers root `taskId` and `workflowInstanceId`, falling back only to the original FE reads `meta.task.id` and `meta.wfInstanceId`. The six existing consumer expressions cover Start, response dialog/submission, generic sidebar targeting, APFS request-panel selection, and Cost Estimates URL construction/open.

Direct consumer fallbacks were chosen over filling synthetic root IDs in `deserialize()`. That keeps metadata/source/model fields intact, supports raw and hydrated inputs, and avoids derived roots surviving a later metadata-only refresh through `mergeNotification()`. There is no helper, backend normalizer, encoded-prefix resolver, ambiguous `meta.taskId` fallback, correlation inference, or latest-project-task lookup. Missing exact references still mean navigation only.

The regression-first commit `f79e5ed` failed with `TOTAL: 6 FAILED, 50 SUCCESS`. The generic sidebar expected `wfInstanceId=older-cycle` but got only `wfAutoOpen=1`; legacy Start/dialog and APFS/Cost targets also failed. The fix commit `4cbe51150f7e801bbb5a58fc867b745bcdbb8a8a` passed all 65 notification/model tests, the production build, scoped ESLint, and Prettier after formatting one spec. Existing build budget/CommonJS warnings remain.

Native actual-service smoke verified both metadata-only and conflicting-root inputs. Dialog, successful Approve submission, Start, sidebar workflow, APFS request and Cost Estimates batch all selected the expected exact IDs; root IDs won conflicts. The first successful-submit smoke attempt had an incorrectly modeled signal adapter; making it callable, as the actual `_inFlight()` contract requires, allowed real RxJS completion/finalization to pass. No application change was needed for that adapter error.

The worker → insert-once storage → localhost gzip HTTP GET → actual frontend service smoke also passed with raw historical data and saved Read state unchanged, old Start selecting `old-task`, and canonical Start selecting `exact-task/1`. These are adapter-isolated native checks, not live task execution or SSO browser proof. Independent correctness and comment reviews found no actionable findings; no comment/suppression changes were introduced.

Azure DevOps readback confirmed frontend head `4cbe51150f7e801bbb5a58fc867b745bcdbb8a8a`, the unchanged four-file aggregate scope, Active/non-draft status, dev target, auto-complete off and merge-preview3. Companion source heads54988eb9/4f8710f0 are unchanged; only their descriptions were clarified to distinguish FE legacy reads from canonical-only backend/worker ownership queries. All three descriptions were read back exactly. No merge, deployment, migration, backfill, backend/worker code change, or live data write was performed.

## Production promotion

The user requested production PRs after the DEV merges. The reviewed notification-only deltas were ported into fresh `.worktrees/notification-ownership-production-20261207/` worktrees, not merged from DEV wholesale. Frontend and Functions target `prd`; worker targets production `main` per [[m6-worker-production-target]].

| Repository | Production target | Active PR | Source commit | Files |
| --- | --- | --- | --- | --- |
| Frontend `m6` | `prd` | [114551](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114551) | `fca2f61f2d5310f7ba407f33a5562193bc02d701` | 4 |
| Functions `m6-functions` | `prd` | [114552](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114552) | `f0ba59fc1e0eab1b259dab016ca43ab8da88510c` | 33 |
| Worker `sovops-m6-default` | `main` | [114550](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114550) | `e43fa13c0ac5b0bfdc394ac0bab4afead2be636e` | 18 |

All three use source branch `refactor/notification-ownership-prod-20261207`. Azure DevOps readback verified exact source revisions, target bases da5cf5e9/a5ab3f7e/726d2288, complete four/33/18-file scope equality, Active/non-draft state, auto-complete off, merge-preview3 and exact cross-linked descriptions. Source DEV PR links and companion production links are included. No merge or deployment was performed.

### Production adaptations

- Frontend keeps PRD direct SignalR merge, local read/category/retention behavior, existing APFS routing and V1/V2 dispatch. It has four existing ownership consumers rather than DEV's six because Cost Estimates notification branches/constants are absent on PRD. Canonical root IDs take precedence over `meta.task.id` and `meta.wfInstanceId`; no latest-project-task guessing or hydration normalization.
- Worker main has no Cost Estimates feature. Cost command dedupe/constants/link hunks and three absent Cost test/fixture files were not imported. Existing generic/FYI/specialized producers, canonical initial recovery, cleanup scope, final-APFS categorized history, timestamps and Temporal command ordering were preserved.
- Functions keeps raw GET/auth/gzip/retention, insert-once/read/timestamp behavior and production Temporal termination identity. One incidental literal workflow-definition-copy test failed against production's existing `category: FYA`; the test and now-unused imports were deleted instead of repinning wording/schema snapshots or changing reference data. Forwarding-only source test additions were omitted.
- No helpers, compatibility resolvers, dependencies, configuration, reference definitions, migrations or backfills were added. Original roots, prior worktrees, unrelated services and dependency symlinks remain untouched.

### Production-based verification

Frontend notification checks passed 50 tests with two existing skips, followed by a successful production build, scoped ESLint and Prettier. Existing bundle/CSS budget and CommonJS warnings remain.

Functions passed 3,510 tests with 21 skips across 265 passing suites, excluding only the previously observed `src/utils/redis.test.js` readiness timeout. Focused consumers passed179/one skip; behavioral M3 tests passed54/six skips. Scoped source lint passed. Read-only reference fixtures were based on production `m6-reference/prd`54db2da4; the dummy valid Cosmos URL was a test import prerequisite, not committed configuration.

Worker main passed 1,340 tests with seven skips, the full coverage threshold and build. Focused notification consumers passed286. Scoped lint had zero errors and14 existing warnings. The disposable Cosmos integration gate was disabled; no emulator/live SQL proof is claimed.

Before editing, the actual main `WorkflowService.resolveNotify` produced a 15-case business-output baseline. Post-port projections match it exactly after excluding intentionally moved identity/UUID/time fields. Actual worker → insert-once storage → localhost gzip HTTP GET → actual frontend service smoke preserved same-ID Read state, raw historical cards, exact legacy task fallback and canonical task targeting. Actual FE legacy/canonical dialog, successful Approve submission, Start, sidebar and APFS request-panel checks also passed.

Independent correctness review found no findings across producers, transport, canonical query scoping, deletion, history and receiving UI/API consumers. Comment review accepted15 obsolete narrated lines removed and two public-contract JSDoc fields retained, with no new suppression or actionable finding.

Deploy the frontend reader before producer cutover. Historical alias-only records remain outside canonical backend/worker ownership cleanup and dedupe, while FE reads its existing legacy fields. CI, authenticated SSO, live Cosmos SQL, deployed Temporal replay and outbound delivery remain uncertified. No live data write, merge, auto-complete or deployment was performed.
