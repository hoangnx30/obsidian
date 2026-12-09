# M6 FA Split Identity Plan from Dev

## Status — 2026-10-29

Planning only. User explicitly requested checkout dev and a new plan for FA stable Temporal ID with independent business instances. No implementation, runtime test, deployment or PR mutation performed in this pass. This supersedes the root planning direction of Cosmos reservation; it does not claim the existing reservation PRs were changed.

## Contract

FA setup means fa-reporting-auditing-setup. New temporalId field stores {projectNumber}:fa-reporting-auditing-setup, reused only after execution closure. Business instance.id remains unique and immutable; tasks/notifications/audit/cache keep business links. Other workflows retain defaults; UCSR can opt in later.

Common resolver reads temporalId, then historical activeTemporalId alias, then instance.id. Stale A actions must never target B. A saved runId alone is insufficient after administrative Temporal Reset: first task is a real local Temporal spike for Reset lineage, per-RPC handle semantics and races. Optional temporalFirstExecutionRunId is a proposal pending that evidence. Business Reset creates a lifecycle; administrative Reset preserves one.

## Replay and rollout

FA identity and nomination child changes require legacy patch branches preserving old commands/payloads, including historical inputs containing ignored instanceId fields. Generated legacy histories and available deployed histories should be replayed. New worker supporting old histories does not prove old pollers support new histories; require old-worker drain/isolation or supported version routing. Stable IDs do not exclude legacy timestamp executions: pause all FA writers and audit Temporal plus Cosmos during cutover.

## Plan

Repository tasks/plan.md and tasks/todo.md contain eight tasks: contract/Reset spike; persistence; safe task routing; timer/expiry/Reset routing; API stable starts; nomination/tool paths; integration/replay matrix; cutover/runbook. Each has dependencies, acceptance criteria and verification. Retry-token/lost-ACK semantics remain a review decision; independent HTTP requests without stable request identity cannot be promised exactly-once.

## Baseline and evidence

Local dev: Functions 68e6eec4, worker a9b4b95, frontend 549217e54. Functions/frontend behind remote-tracking dev; no fetch/pull. Existing local frontend config and untracked worker experiments preserved. Historical wiki evidence informed risk selection, not fresh runtime verification.

Related: [[M6 FA Setup Stable Temporal Workflow ID]], [[M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362]], [[M6 Temporal Running Workflow Code Changes]], [[M6 Temporal Patching Mechanics]].


## Implementation and ship review — 2026-10-29

Implemented locally from dev on feat/fa-temporal-instance-identity in Functions and worker, still uncommitted. User explicitly approved multi-agent execution and ship review. New instances use temporalId plus immutable temporalFirstExecutionRunId, temporalIdentityVersion1, distinct business ID and current runId. Start policy validates canonical core project and applies FAIL conflict/ALLOW_DUPLICATE closed reuse. Flag FA_SETUP_SPLIT_ID_ENABLED defaults off; UCSR and other workflows keep old start identities.

Real Temporal proved administrative Reset preserves firstExecutionRunId; fresh B gets a different chain. Chain Update/Terminate protect reused-ID lifecycle, while Signal/Describe omit the chain fence. Common routing therefore verifies the first history event against the persisted immutable chain and pins the actual run. This also avoids needing Functions to decrypt worker-encrypted child input. Missing chain requires configured-converter input proof or rejection. Unsupported identity versions fail closed.

Independent reviews found and fixed: early terminal reply overwritten by initial snapshot (split handlers now wait initialization), cleanup ignoring older split A when selected B is legacy (guard full group), camelCase fallback gap, stale completion deadline synchronization before verification, and overdue fallback writing Cosmos after split Temporal rejection. Negative and strict happy-path regressions cover these.

Final Functions243 suites/2968 tests pass,18 skipped; worker109 suites/1015 pass,12 default opt-in/existing skipped. Five real Temporal scripts pass, including generated old/current FA+nomination replay, initial terminal Update/Signal barrier, production Functions service/service+service/nomination races, Reset and stale A isolation. Separate real disposable Cosmos test passes retained A/B links, partial-write reconciliation and wrong-chain rejection; root scripts20 tests pass. Activities/external HTTP/auth are substituted where documented; not a deployed full-system E2E claim.

Normal worker build passes in a clean task-source snapshot excluding original untracked experiments; experiments remain untouched in user checkout. Changed lint has no errors, existing warnings acknowledged. No dependencies/lockfiles/platform bootstrap changed.

Local code verification GO, production deployment NO-GO pending inherited anonymous destructive FA Reset route protection, legacy/pending audit, old-poller isolation, exported deployed-history replay, approved authenticated smoke and baseline advisory triage. Worker audit inherited23 findings (1critical dev-only Handlebars/11high); production exploitability not fully established. User explicitly skipped external Functions CVE audit after automatic approval review rejected dependency-metadata egress. No deployment, cleanup, merge, PR publication or flag enablement. Full local evidence, limitations and compatible rollback are in repository tasks/ship-report.md.

Related: [[M6 Temporal Patching Mechanics]], [[M6 Operations and Testing]].


## PR delivery — 2026-10-29

At explicit user request, created active non-draft PRs targeting dev: [Functions109241](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109241), commit765f720c; [worker109240](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/109240), commitaf0e3a0. Reciprocal companion links and Markdown validation/rollout descriptions added. Hooks passed, branches pushed; no merge/deployment/flag enablement. Worker original untracked experiments excluded. Root workspace scripts/docs/task reports remain local outside the two repo PRs.


## Rolling rollout constraint — 2026-10-29

User cannot stop all FA starters and replace all old workers together. Current PR rollout assumptions are not satisfied; flag alone is insufficient. Local platform bootstrap still uses default queue without deployment-version routing. Candidate choices are supported Worker Deployment Versioning with explicit legacy adoption verification, or a separate new task queue while keeping old queue/code unchanged. A new workflow name on a shared unversioned queue does not isolate old pollers.

Worker history isolation and project singleton admission are distinct: legacy timestamp and new stable IDs can run simultaneously. Every FA starter (including in-flight old nomination children) must participate in common routing/admission, or affected projects must remain legacy until those writers drain. No global downtime is intrinsically required; however, no new-only lock or query-before-start can enforce singleton against unchanged bypassing starters. This is a constraint/design discussion, no PR code changes. See [[M6 Temporal Running Workflow Code Changes]] and [[M6 Temporal Patching Mechanics]].

Official references: https://docs.temporal.io/best-practices/worker ; https://docs.temporal.io/develop/typescript/workflows/versioning


## User correction: remove feature flag — 2026-10-29

User explicitly requests automatic behavior on deployment and no infrastructure routing configuration. This supersedes prior feature-flag and mandatory routing/cutover instructions in the design discussion. New FA starts now always select split identity by workflow code; unrelated workflow policies and legacy instance routing remain unchanged. No environment toggle, new queue, Worker Versioning setup or platform bootstrap modifications.

Worker new nomination path uses patched(nomination-fa-split-always-on-v2). Historical v1 enabled/disabled results and prefeature history retain their old branches; the historical activity is kept only for pending/replay compatibility and returns constanttrue with no environment read. No flag variable remains in production code/tests/fixtures.

Functions full243 suites/2969 tests pass (18 skipped). Worker full109 suites/1017 tests pass (12 skipped). Real Temporal5-script suite passes; exact-source replay uses a9b4b95 and af0e3a0 plus current code,16 waiting/completed histories and2 pending-policy histories. Clean task-source build passes, original experiments untouched. Three incremental specialist reviews find no blockers; pending-policy replay is tested but replacement-worker execution of that pending activity not separately integration-tested. Deployed runtime/binary overlap is not claimed.

Pushed Functions c7b53405 to [PR109241](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109241) and worker a97a4331 to [PR109240](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/109240), both targeting dev. Descriptions/runbook updated to current no-flag contract. No merge/deploy.


## PRD source audit — 2026-11-11

Fresh git fetch origin prd confirms split identity is absent from both PRD branches. Functions origin/prd e11293be (2026-11-10) has no workflowIdentity.js, no identityVersion/chain fields and still generates timestamp IDs. Worker origin/prd4ae5790 (2026-08-23) lacks split patches/metadata and retains input.instanceId || workflowInfo().workflowId. Original feature and always-on commits are not ancestors of either PRD tip; full source grep also rules out the same implementation landing via a squash under those identifiers. This checks branch source only, not deployed artifacts. User local modifications were preserved; no branch switch or merge.


## DEV source audit — 2026-11-11

Fresh origin/dev confirms implementation is present in both repos including always-on/no-flag correction. Functions81ccfe19 contains original feature, test relocation and c7b53405; helper and production call sites exist. Workerf6ff7f6 containsaf0e3a0/a97a433, FA split marker, nomination always-on-v2 patch and chain metadata. All expected commits are ancestors of DEV tips. This contrasts with the same-day absent PRD audit. Branch source only; deployed DEV artifacts not checked.


## Targeted PRD promotion — 2026-11-12

At explicit user request, created active non-draft [Functions PR110882](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110882) and [worker PR110883](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/110883), both targeting prd. Source branches feat/fa-temporal-instance-identity-prd were built from Functions1a17a32b and worker4ae579024ea080b0bd17f133339f016dfe93038a in isolated worktrees. Original user branches/checkouts untouched. This is only the FA feature backport, not all DEV changes.

Functions heads26a88a2f (a46ca5c9,7ea2b24c,26a88a2f) are three patch-identical cherry-picks of original implementation/test-relocation/no-flag commits. Worker headf11f915c (c35e637a,90194f55,f11f915c) preserves PRD semantics during four conflicts, adds only needed FA enum/test mocks and verified split-only Reset rebind. No DEV internal support, due-month validation, APFS start-stage change or general legacy run rebind was imported. No flags/infra/dependency/lock changes.

Functions full246 suites3054pass18skip; focused247pass. Worker focused69pass, normal build/typecheck pass, real Temporal5scripts with explicit PRD baseline and16+2historyreplays pass. Separate real disposable Cosmos persistence test passes and cleans its database. Worker full100suites881tests pass,1fm-review-manager assertion fails; exact same failure reproduced on clean archived PRD (10pass1fail). It was disclosed, not altered or skipped.

Three specialist reviews approve scoped PR creation with no introduced blockers. Both server merge previews succeed and descriptions cross-link companion PRs. No merge/deploy/live-data mutation. Deployed auth/artifacts/histories and external CVEs unverified; user preference to skip external audit retained. Detailed local evidence in tasks/fa-identity-prd-promotion.md.


## Worker target correction to main — 2026-11-12

User corrected worker target to main. Fresh API inspection found workerPR110883 already Completed into prd (merge9d4dafb6) and FunctionsPR110882 already Completed into prd. Do not retarget completed PRs or revert merged history without authorization. Existing prd state left unchanged.

Created active [worker MAIN PR110888](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/110888), based main65165e3b33b913d0f8bf5a5143dc51a8a21a1639 on feat/fa-temporal-instance-identity-main. eb23a2c/bae928b are clean, patch-identical original af0e3a0f/a97a4331 cherry-picks; no PRD-specific adaptations or unrelated backlog. Main already has the original required shared features. Functions target remains prd.

Main verification:87focused tests,109suites1019full tests pass12skip; normal build/typecheck and code lint pass;5realTemporal scripts with explicit main baseline and16+2replay histories pass; separate real disposable Cosmos test passes. Prior PRD baseline failure is absent on main. Original user checkouts unchanged, isolated server cleaned up. No main merge/deployment or prd revert by agent. Local report tasks/fa-identity-prd-promotion.md has exact evidence.


## Remove exploratory identity spike — 2026-11-12

User requested removal of identity-reset-spike. Worker MAIN PR110888 commit e2d9ac3 deletes its8script/fixture/readme files and the associated Jest launcher. No production code changes; retained unit and Cosmos tests stay. Full109suites1019tests pass7skipped, normal build passes. Prior realTemporal5/16+2 replay results remain historical evidence on bae928b; removed harness command is no longer advertised as current PR command. Final PR net scope11files; no main merge/deploy.
