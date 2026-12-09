# M6 Cost Estimates Task Sender and Status 1573402

Related [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Cost Estimates Reassign After Accept 1572859]] and [[M6 Project Workflows]].

## Goal and scope

Read-only investigation of [bug1573402](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1573402), revision1, REG, severity2, no comments when inspected on2026-12-08. No application changes, workflow transitions, tests, ticket writes, PRs or deployments.

The ticket reports five cases. Draft upload From should be RF rather than FMS; manager acceptance From should stay FMS rather than manager; reassignment before/after QA acceptance should show Submitted for Review rather than Review in Progress; accepted QA From should be the handing-off manager rather than QA. The ticket literally calls that role FM QA Manager, which is not an established separate role in the inspected implementation.

## Actual runtime evidence

Authenticated REG All Tasks for project E-054463-001 currently shows Jan Flores, Review in Progress, From Jericho N. Perez. The matching instance and current task both persist stage=reassigned, status/displayStatus=Review in Progress. The task's origin action is reassign-review; its actions include Accept Review and Decline but not Approve/Return. Thus the new reviewer has not inherited acceptance. The pending stage has the wrong displayed label according to this bug.

Authenticated project-only task reads also show persisted draft tasks whose sender is FMS and review tasks whose origin is start-review and sender is the accepting reviewer. Together with the frontend selector, this supports the reported sender mechanism. Historical states were inspected, not replayed or recreated. Evidence is `.audit/cost-task-status-1573402/runtime-evidence.json`, `live-reg-task-row.png` and the six downloaded ticket screenshots. Broad all-project response capture was deleted after extracting scoped evidence.

## Source mechanisms

Frontend source snapshot is `.audit/cost-readonly-1573065/m6`. Worker/reference snapshots are `.audit/cost-reassign-1572859/`; source provenance is not a blanket claim of live version equality.

- `m6/src/app/features/task/project-task/project-task.component.ts:1981-2027` selects From generically. Raw In Progress/Reassigned prefer taskPreparerId, otherwise task.from.user wins. Accepted Cost tasks have raw status Review in Progress, so they use the accepting actor. No Cost role/stage-specific sender rule exists.
- The same component at1442-1459 selects the current task's From, while Cost branches754-765 and814-822 restore the instance status. Changing instance.from alone is insufficient.
- Its graph-user preload at1593-1610 does not explicitly collect regionalFocalId/fmReviewManagerId. A new display rule must also resolve those names when absent from cache.
- `m6-reference/workflow/definition/cost-estimates.json:193-194` labels the pending reassigned stage Review in Progress. Reassign actions from submitted/reassigned/review all target it. The separate accepted review stage remains Review in Progress.
- Worker `workflow-service.ts:903-910,2316-2331` sets new-stage task sender to the acting user. These are legitimate origin/audit identities, not evidence to rewrite globally.
- `cost-estimates-service.ts:310-319,413-439` preserves explicit qaId during team synchronization. A team sync is not itself a QA replacement. Explicit reassign-review already forces replacement acceptance; clearing qaId would misroute reviewer authority.

## Recommendation and boundaries

Add a Cost-only sender display projection with stage/participant precedence, preserving audit actors and unrelated workflows. Use RF during initial preparation, actual submittedBy/preparer for manager review, and the confirmed manager/handoff identity for QA review. Cover My/All Tasks and uncached participant names.

Change only reassigned.status to Submitted for Review, including the worker's mirrored definition fixture and status assertion. Existing acceptance authorization should remain unchanged. Existing persisted reassigned instances/tasks will not automatically receive the new label; a scoped reconciliation would need to update both while leaving actual review tasks untouched. This is a migration implication, not authorization to perform one.

## Requirements conflicts at initial investigation, superseded below

[Task1570654](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1570654) currently explicitly uses Review in Progress for manager-to-QA reassignment. Its only discussion, Gladys20411243, endorses that matrix and predecessor-flow behavior. Bug1573402 expects Submitted for Review and includes a requirement excerpt supporting that expectation. Confirm/update precedence rather than silently claiming the old matrix already matches.

The older matrix also has the previously recorded QA Accept-to-Completed inconsistency; this investigation does not propose changing Accept into Approve. Scenario4's FM QA Manager likely refers to FM Review Manager, but that remains an inference needing confirmation.

Fix Root Causes shaped the separation between display identity and legitimate audit actor data. Prove It Works required authenticated UI/API evidence rather than a source-only conclusion. Throughput checkpoint is n/a for read-only investigation.

## Clarification posted on 2026-12-08

At the user's request, posted [comment20432286 version1](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1573402/comments/20432286) and tagged Gladys Bautista. A separate list-comments readback confirms the saved questions, link to1570654, actual REG evidence, proposed sender rules, and a parsed Person mention targeting her verified identity.

The first question explicitly asks whether this bug supersedes the older matrix, proposing Submitted for Review until replacement acceptance, then Review in Progress, for initial reassignment and replacement after acceptance. It distinguishes the wrong label from inherited acceptance and notes existing pending records need a label correction.

The second asks whether FM QA Manager means FM Review Manager. Proposed From rules are RF during preparation, actual submitting FMS after manager acceptance, and the manager who reassigned the submission after QA acceptance. These remain proposals awaiting Gladys, not approved rules. Audit actors, reviewer assignment and fresh acceptance must remain intact. No code, workflow data, ticket state/assignment, PR or deployment changes were made; only the authorized comment was added.

## Gladys confirmation on 2026-12-08

Read all two bug comments, with no continuation token. Gladys [comment20432553 version1](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1573402/comments/20432553), modified2026-12-08T06:44:33.883Z, states: “Confirming the proposed interpretation and matrix has been corrected already.” She quotes the proposed rule covering every manager-to-QA assignment/reassignment, initial and replacement after acceptance: Submitted for Review until the newly assigned QA accepts, then Review in Progress. The quoted interpretation also includes correcting labels on existing pending records.

She explicitly confirms “FM QA Manager” = “FM Review Manager” and asks Renz to correct the term. A separate bug field read at revision5 already shows FM Review Manager in scenario4. The original role ambiguity is resolved; no third manager role should be introduced. Sender rules follow the bug's explicit RF/FMS/manager expectations; her reply specifically addresses the ambiguous role name rather than separately restating every sender row.

Separately read task1570654 revision16, changed2026-12-08T06:41:51.257Z. Manager reassignment rows now say Submitted for Review. Some immediately following QA-receives-before-Accept rows still say Review in Progress, so the matrix is not fully internally consistent. This is residual documentation drift, not a reason to reopen the clear, newer BA rule. Use Gladys20432553 and corrected bug1573402 as precedence. The previous QA Accept-to-Completed matrix inconsistency is not approval to change the review acceptance semantics.

Both raised concerns are closed. Implementing the sender display correction, pending-stage label correction and scoped handling of already-persisted pending labels is now specified. This response only read Azure and updated local knowledge; no application code, tenant/workflow data, ticket comments/state, PR or deployment changed.

## Implemented locally on 2026-12-08

User authorized implementation after Gladys confirmation. Isolated frontend, reference and worker worktrees are under `.audit/cost-task-status-1573402/`, each on `fix/cost-task-sender-status-1573402`. No commit, PR, deployment, ticket mutation or live workflow/data repair was requested or performed. Original dirty checkouts remain untouched.

The frontend's existing shared `cost-estimates-task-projection.ts` now owns Cost-only sender/status display. Initial draft shows RF; accepted manager review uses actual submittedBy/preparer, including alternate; accepted QA review prefers historical handoff manager before mutable participant metadata. Both My/All task fetch paths pass history and preload selected identities. Returned/declined/completed and unrelated workflow semantics are retained. The shared pending-status projection also serves the actual Cost summary/detail strategy.

Old pending records with `stage=reassigned` now display Submitted for Review without rewriting stored status, audit actor, or approval history. Canonical reference `reassigned.status` and the mirrored worker test definition use Submitted for Review for future transitions. Accepted `review` remains Review in Progress. No production worker engine or Functions code change is needed.

Before production edits, frontend behavior regressions failed13/passed106; worker command cases failed7/passed4/skipped64. After correction,242 frontend checks,191 worker checks and12 canonical reference lifecycle checks pass. The real application development build and scoped frontend/worker ESLint pass.

Actual-module smoke drove the real CostEstimatesService, WorkflowService and canonical definition through preparation, alternate submission, manager/QA acceptance, manager change, replacement gating and approval, with external HTTP blocked and external data/delivery ports explicit fixtures. It verified old-QA denial, replacement Approve rejection until Accept, and retained documents/preparer/due date. Its emitted states fed the actual Angular ProjectTaskComponent/template/shared table. Twenty rendered cases pass across My/All modes, including historical handoff identity after manager change and stale persisted pending labels. Identity/data-load boundaries were fixtures; no live Graph, full-shell/icon-font parity or Temporal scheduling certification is claimed.

Independent correctness review found no findings. Comment review identified one explanatory comment, which was deleted; no suppressions, external constraints or unresolved review findings remain. Temporary smoke entry/config/scripts/bundle were removed, and owned preview service/tab closed. Evidence is `verification.md`, `worker-smoke-views.json`, `rendered-smoke.json` and `fixed-old-pending-task.png` in the audit directory. Full repository suites, CI and deployed DEV/REG acceptance were not run. Release frontend and canonical reference definition together when authorized; this is a display correction for old records, not a DB migration.

## Authorized DEV publication on 2026-12-08

User requested PRs to dev. Created ready, Active frontend[114694](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114694), reference[114692](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/114692) and worker-test[114693](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114693). Source heads are frontend2ec4a87a9f805891b96b373495535da87d3ff315, referencea4479bd10a45f7c6c298ea985780560a840b3e35 and worker01080e5744cb13fafa9bf8b67c5ed7009d7108fc. Test-first commits precede implementation/fixture corrections; normal hooks were not bypassed. Deslop required no production cleanup.

Frontend rebased onto fresh dev, which included the independent Cost banner change. A bootstrap test then failed only because it required the obsolete word pending. Removed that one wording assertion, retaining saved-result/document-preservation checks. All242 focused frontend checks and the real development build pass again. This adds one test file to the frontend scope, totaling7; reference and worker each contain exactly2 files. Previously recorded worker191/reference12/native/rendered/review evidence is retained without unnecessary reruns.

Independent Azure PR readbacks verify all targets refs/heads/dev, non-draft/Active state, exact7/2/2 file lists, successful merge previews, expected source heads and PR work-item refs. Bug1573402 has all three durable PullRequest ArtifactLinks and remains New. Markdown descriptions cross-link companions; frontend includes the rendered screenshot, uploaded with POST and verified by byte-identical download. Auto-complete is off. No merge, deployment, workflow reset or CI-green/deployed acceptance claim. Evidence is `.audit/cost-task-status-1573402/publication.json`; original dirty checkouts remain untouched and temporary untracked worker/reference dependency links were removed.

## Unit-test follow-up on 2026-12-08

User requested unit-test repair after PR114694 was merged into dev atb6a1d4ec2cc7553eb763e52665d6e66a0d3be968. Frontend pipeline463014 confirms one failure: `FmActivityWorkflowService` durable cancellation test still expects pending text to contain pending, but the banner is now Processing update. Pipeline total is1failed/3351passed. The earlier463002 run also had the bootstrap wording assertion, already removed by114694.

In a fresh dev worktree `.audit/unit-tests-20261208/m6`, branch `fix/dev-pending-unit-tests-20261208`, removed only the obsolete wording assertion from `fm-activity-workflow.service.spec.ts`. Retained exact operation ID/actor, busy state, durable cancellation, fresh-view gating and document/persistence behavior assertions. No production code or runtime behavior changed. Focused suite passes23; full `npm run test:headless` passes3352, with17 existing skipped cases. CI failure was taken from logs without rerunning an unmodified failure. Original dirty checkouts remain untouched.

Published test-only follow-up [DEV PR114699](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114699), commit94b5ed1fafd36dd03faa1b142330a2e810343024. Azure readback confirms Active/non-draft/dev target, exactly one changed spec file, successful merge preview, linked1573402 and auto-complete off. Full3352/17skip and focused23 checks plus scoped ESLint pass locally. No matching source-branch build exists at lookup time; no new CI-green, merge or deploy claim. Publication evidence is `.audit/unit-tests-20261208/publication.json`.

## Initial Not Started sender omission found on DEV

The user reported Ronald Tolentino and Renz Llantos in From on `https://dev.m6.sovops.adb.org/tasks/project-tasks`. After the user completed SSO, authenticated All Tasks shows Cost Estimates for E-053203-001 and E-052245-001 as Not Started with those audit actors in From.

Scoped read-only workflow queries return one instance and task per project, all with `stage=not-started`, status/displayStatus Not Started and sequence0 tasks. Both instance inputs and task sender snapshots already contain Regional Focal IDs. Directory reads resolve the expected initial senders to Ezzat U. Oriakhail for E-053203-001 and Akmal Nartayev for E-052245-001. No missing-RF repair or user-name cache repair is required for these rows.

The deployed task module `chunk-N5QB5XQP.js` already calls the merged sender projection in `chunk-2II7FZNU.js`. Its initial branch only recognizes `draft`. Invoking that actual exported helper in the authenticated page against both captured records returns undefined. Changing only their cloned stage to draft returns the exact stored RF ID. Thus the omission is in the display predicate, not absence of the merged implementation or RF metadata. Generic From then legitimately falls back to the persisted QA audit actor, producing the wrong initial display.

The local follow-up lives in `.audit/cost-task-from-dev/m6`, branch `fix/cost-initial-task-sender`. Production change is one line in `costEstimatesTaskSender`: apply the existing guarded initial-RF branch to `not-started` as well as `draft`. Return/decline/submission-history checks, terminal states, audit actors, assignees, manager/QA review behavior and missing-participant fallback remain unchanged. No interfaces, workflow state, worker/API, schema, authorization or deployment changes.

Three regressions were added in the existing task projection and ProjectTaskComponent suites. Before the fix, My and All task assertions fail `QA Reviewer` versus `Regional Focal`, and task-snapshot fallback fails undefined versus rf; total3failed/116passed. After the fix,262 focused checks pass. The complete frontend suite passes3400 with17 existing skips. The original application development build and scoped ESLint pass.

The actual Angular ProjectTaskComponent, original template and shared table render the captured DEV records with correct RF names in All Tasks and each assignee's My Tasks, across three scenarios/four checked rows. External data boundaries are explicit fixtures and unrelated startup metadata I/O is bypassed; external HTTP is blocked. This is corrected local replay, not a changed DEV deployment or live authorization proof. Diagnostic column personalization makes From visible in the saved screenshot. Icon resources and unrelated M3 project metadata are omitted, so this is not full-shell visual-parity proof.

Evidence is `.audit/cost-task-from-dev/diagnosis.json`, `scoped-workflows.json`, `deployed-replay.json`, `rendered-smoke.json`, `verification.json`, `dev-before.png` and `local-fixed-all.png`. Raw browser response bodies had already been evicted; narrow authenticated GETs used the existing application headers privately. No credentials or broad all-project bodies were persisted. Temporary preview entry, HTML, tsconfig and generated bundle were removed; owned preview service/tab were closed, authenticated DEV and REG tabs retained.

Fix Root Causes added the missing legitimate initial stage in the shared projection rather than replacing displayed QA names or rewriting audit data. Laziness Protocol kept the one-line production correction. Prove It Works used an actual deployed-helper causal check, failing consumer regressions and rendered captured-data proof. No commit, PR, ticket mutation, deployment or tenant-data change is included in this follow-up. DEV retains the old predicate until the frontend follow-up is published and deployed.

## Authorized initial sender DEV PR

The user requested publication. Ready [DEV PR114742](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114742) contains commit `f4dad40c94ac862a9ffab6ae355567ec387c8ef8` from `fix/cost-initial-task-sender` into `dev`. The verified base and current dev both remain13f6a0e5, so no rebase or implementation edit was needed. Deslop found no additional cleanup; the commit contains exactly the one-line production correction and three regressions in two existing spec files.

Server readback verifies Active/non-draft/dev target, matching source head, exactly3files, successful merge preview,29-line Markdown briefing and the screenshot. Attachment POST/download bytes match. Both PR workItemRefs and bug ArtifactLink contain1573402/114742. The work item was already Resolved before publication and remains Resolved; no reopen or state transition was requested or performed.

Evidence is `.audit/cost-task-from-dev/publication.json`. Prior262 focused/full3400pass17skip/build/lint and three rendered captured-data scenarios remain applicable because publication changed no implementation. CI was not queried, and no babysit, merge, auto-complete, deployment, workflow reset, tenant authorization or stored-data change is included.
