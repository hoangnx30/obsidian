---
name: m6-future-monitoring-ref-doc-guard
description: Direct worker cleanup; app ref-doc guards; no Functions network dependency
type: project
modified: 2026-11-26T08:40:19.906Z
---

## Current production target correction — 26-Nov-2026

The user corrected the Temporal production target to main, not prd. Current worker [PR113190](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113190) is based on main e30b6da1 and published at2855a9b20e787f701df5c795675f71aa25fcd471. It has17 runtime/test files, no docs/scripts and a successful merge preview; Active/non-draft and auto-complete off. Old wrong-target112871 is Abandoned with the replacement link. Functions112870 and frontend112872 are observed Completed into prd; do not apply their branch convention to the worker.

Only the reviewed monitoring feature delta was moved. Main's year selection, start-stage, split-identity and duplicate-child behavior were preserved; no inherited prd SharePoint/identity-spike changes were brought across. Retry integration merges recovered and existing monitoring by ID, with a failing-before/passing-after behavior test. Main build/1291 tests with7 skips and seven real loopback Temporal replay/gating cases pass; scoped lint0 errors/10 warnings. No merge/deploy/live normalization; Bug1563478 remains separate. See [[m6-worker-production-target]].

## Current network correction — 25-Nov-2026

The user states worker and Functions networks do not communicate and the worker has no permission
to call Functions. Treat this as deployment ground truth. Never implement an HTTP callback,
new Functions token/scope/identity, or a retry/fallback gateway for Scenario2.
**Why:** the published HTTP ownership assumption is invalid, despite local adapter checks passing.
**How to apply:** keep automatic deletion/cascade/audit in a worker activity/service using existing
Cosmos, Redis and Temporal connections. Functions retains only app ref-doc persistence guards.
Manual Functions deletion and per-tool internal-dev/ad-hoc behavior remain baseline.

PRs112811/112810/112812 are now Completed into dev. Observed merge heads are Functions65725843,
worker9d5da306 and frontend254fac57. The assistant did not merge them.
User requested dev-branch pipelines for DEV and REG. Functions455472/frontend455473 were queued
first; actual Functions dev/reg stages succeeded before worker455479 was queued at02:16:19Z.
All runs pin refs/heads/dev plus the observed SHA and enable only DEV/REG. Worker explicitly disables
SIT/UAT/PRD; Functions/frontend disable TST/FIX/PRD. Frontend/worker were in progress at readback.

The direct implementation passes38 real Session-Cosmos/Redis/Temporal assertions with zero
Functions requests,1301 worker tests, build and scoped lint. Both final independent reviews PASS.
Reduced Functions3764 pass/two known untouched-dev FMAP failures. Historical30 HTTP-adapter
checks do not certify the direct architecture. Pipeline queue/stage success is not business-health proof.

Only acknowledged successful source DELETE supplies its timestamp, captured before cache work;
overlapping404 and lost acknowledgements remain unknown (`null`). Resume admitted/terminal intents
for both types before mutable FA setup lookup. Confirmed missing setup after recovery returns
`superseded`, skipping creation; fresh missing or ambiguous/failed authority stays fail-closed.
Deploy Functions app guards first and drain unfenced app writers before worker cleanup. Raw ad-hoc
ref-doc repairs must not overlap cleanup. Live business health and deployed-history compatibility remain uncertified.

## Historical HTTP implementation and publication — superseded

The user chose a fresh fix from dev and concurrent-upload protection, then explicitly requested
PRs into dev. Old Functions112787/worker112785 are Abandoned; frontend revert112800 is Completed.
Do not revive those branches or treat their full-restoration design as current.
Fresh branch is `fix/1535924-concurrent-upload-dev-20261125`, in the three `*-1535924-fresh` worktrees.
Functions base483e6af8, worker26835ccb and frontend7c5b5597 were fetched and unchanged before publication.

Reuse audited deletion and the existing monitoring creation child. Same-partition ref-doc guard
transactions fence late uploads; no old global source/task/notification fence or reservation framework.
Durable audit `cleanupStarted` CAS precedes Temporal termination. Pre-admission cancellation preserves
the execution and reopens upload; admitted retries finish the original authorization.
Unknown actual deletion time stays unknown. **Why:** a cancelled operation must not leave a retained
source with a terminated execution, and a source-absent retry cannot invent its deletion time.
**How to apply:** preserve exact completion actor/snapshot, any-ref protection and future-year rules.

Local proof passed30 actual SDK/Session-Cosmos/Redis/Temporal/HTTP/JWT/compiled-activity checks.
Backend190 focused tests pass; full3791 pass with2 unrelated FMAP failures also reproduced untouched dev.
Worker1286 tests/build, seven generated replays, frontend6 tests/build and actual Chromium audit pass.
Independent guard and deletion/worker reviews PASS. No live Azure identity/REG/deployed-history claim.
Deployment needs application-token configuration, supported metadata and drained unfenced writers.
Published dev PRs [Functions112811](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112811)
at2a5b70c6, [worker112810](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112810)
atfca6b98d and [frontend112812](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112812)
atf1d46a02. All Active/non-draft, linked1535924, successful merge previews and auto-complete off.
No publication code edits; prior verification applies. CI was not monitored. No merge or deployment.

The user clarified that the application never calls `internal-dev/hardDelete` or other
`internal-dev` endpoints. The dev team uses them only for ad-hoc data repair.
**Why:** maintenance tools are not application execution paths.
**How to apply:** keep app concurrency requirements separate from optional maintenance safeguards;
do not justify extra per-tool guards as necessary for normal Scenario2 behavior. Shared persistence
guards still apply when a dev tool calls the same helper. Direct SDK repair concurrent with live
cleanup is a maintenance-operation risk, not an application user flow. This clarification alone
does not authorize removing existing protection or changing the published PRs.
Related: [[m6-monitoring-cosmos-write-fences]], [[M6 APFS AEFS Audited Core Deletion Feasibility]].

## Historical restoration context — superseded

**Latest explicit decision — 24-Nov-2026:** user selected “Khôi phục bản original phức tạp”, not removing all changes. Original full implementation is restored in existing [Functions112787](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112787) source`a9dc5254`, [worker112785](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112785) source`2489babd`, [frontend112786](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112786) source`a24e805f` unchanged. Original snapshot deltas8716a92d/648871b3 reinstated, worker advanced-dev26835ccb preserved. All Active into dev, successful merge previews, auto-complete off, linked1535924 and README unchanged. Normal follow-up commits, no force-push/merge/deployment/live cleanup/backfill. Earlier keep-simple directives below are historical; full fences/recovery are current again.

For ticket 1535924, automatic cleanup runs only after successful FA Complete Setup, for the exact project/agency/type with explicit false Required and fiscal year strictly greater than the current UTC year. Any linked ref-doc in that project protects the monitoring item, including URL, any document/source type and soft-deleted references. `isUploadCompleted` true/false/missing and submission/review fields are not additional preservation conditions. **Why:** the user explicitly replaced upload-state flags with authoritative ref-doc existence; requested additional documents can reset the upload flag despite existing evidence. **How to apply:** keep this automatic rule separate from manual trash and fixed-FY2025 reset eligibility; never infer empty evidence from a failed query. User approved the design before implementation. Related: [[M6 APFS AEFS Audited Core Deletion Feasibility]], [[m6-monitoring-retained-reset]], [[m6-fa-reset-current-primary]].

The original full implementation selected for restoration includes same-ID/partition tombstones, sealed source identity fences, write reservations and reference-link retirement. They prevent delayed resurrection and preserve surviving reference editability. **How to apply:** restore the exact original snapshot rather than inventing new infrastructure or keeping simple-only audit handoff; verify with existing tests/replay and real native dependencies. Related: [[m6-monitoring-cosmos-write-fences]].

M6 PR108981 (`feature/1535924-monitoring-audit` → `dev`) is the older 17-file manual-deletion/audit feature, separate from unpublished scenario2 worktrees. Its dev merge must preserve both monitoring `projectNumberByContainer` and FM Team nomination's `fm-activity-setup` audit scope. The dev standalone APFS path must store surviving IDs under `itemIdsByContainer`, not top-level `itemIds: []`: the shared audit reader intentionally short-circuits an explicitly empty global list before applying project scope. **Why:** choosing either conflict side drops another feature, and an empty global list hides deleted-only APFS history. **How to apply:** combine the independent audit additions; preserve project scoping without weakening the reader's empty-scope safety guard.

Backend PR108982 is the older manual-deletion/snapshot companion, not scenario2. When merging current dev, retain its dual `createdAt`/legacy `_ts` audit cursor streams and filter incomplete operation statuses in SQL before each stream's OFFSET/LIMIT, not after pagination. Keep the target's already-fixed concurrent fake-timer test at its moved `__test__/utils/internal/` path. Developer utilities keep one early request-name declaration and their legitimate public routes, but no nondeveloper403 exception for old monitoring cleanup utilities. **Why:** picking either conflict side blindly loses cursor correctness, deadlock protection or authorization hardening. Functions worktree rule tests also need `M6_REFERENCE_ROOT` pinned to a current isolated reference dev checkout; a stale sibling can lack the Financial Management Review Report option without any backend code defect.

Alex's 24-Nov-2026 comment20348203 reports manual-trash Scenario1 PASS and automatic Scenario2 FAIL on E-053276-002. PR108981/108982/108983 have completed into dev but explicitly exclude automatic future deletion; fresh worker dev still filters Required===true and skips deselected agencies without cleanup. A runtime probe of fresh remote production activity leaves both eligible FY2027 fixtures intact. **Why:** the separate Scenario2 local implementation was never included in those older PRs; local verification is not merged/deployed delivery. **How to apply:** integrate Scenario2 explicitly rather than patching audit display or claiming the old PRs delivered it; retest after successful second Complete Setup, retain FY2026 under a2026 clock and any linked ref-doc. Screenshots do not prove ref-doc absence or second completion; REG binary/row eligibility remains unverified.

Historical broad dev integration identified exact-duplicate monitoring Apply and generic audit-maintenance mutation as additional persistence seams, and hardened them alongside the private fence/recovery owner. Those changes were reviewed in the old broad PRs, not the new minimal replacements. **How to apply:** do not claim the old global hardenings landed with the current focused PRs or transplant stale broad snapshots onto dev; preserve these findings as historical context rather than current implementation requirements.

Historical broad PR set: Functions [112750](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112750), worker [112749](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112749), frontend [112748](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112748). Its4052/1657/3084 test counts and44native checks are historical, not certification of the minimal replacements. Worker/frontend were merged then reverted; backend is now Abandoned. **How to apply:** use the replacements below and their own source/evidence; never describe the broad infrastructure as required by Temporal itself.

The user explicitly requested removing `README.md` changes from the Scenario2 PRs. **Why:** README edits are outside the desired PR scope. **How to apply:** restore Functions/frontend READMEs to their pre-PR dev versions and publish README-only follow-up commits; worker README already has no delta. Leave implementation, tests, worker characterization documentation and rollout evidence in the PR descriptions/KB unchanged.

README cleanup was published and remotely verified at2026-11-24T11:56:27Z: Functions PR112750 source8716a92d (67files) and frontend PR112748 source7bc76f95 (5files), README absent from both diffs. Worker README remains unchanged. Only README content changed in these follow-ups; implementation/tests and worker characterization docs are untouched.

Historical simple phase published Functions112787 source`1e61df92`, worker112785 source`7e5cc477` and frontend112786 source`a24e805f`, replacing old112750/112749/112748 after merge/revert. Its3776/1284/3084 full tests and33native checks apply to that simple source only. Current full restore has4052backend/1657worker tests, worker build, original five replay variants plus simple-history compatibility and40actual compiled-activity HTTP/JWT/Session-Cosmos/Redis/Temporal checks. Frontend remains identical to original7bc76f95 feature paths; existing proof reused without reruns. Use `tasks/1535924/verification.json` → `originalFullRestoration`. Old112750 remains Abandoned only to avoid duplicate PRs, with closed restoration comment642923.

Preserve all three deployed patch IDs (`fa-setup-monitoring-completion-v1`, `fa-monitoring-reconciliation-v1`, `fa-monitoring-creation-completion-v1`) and command payloads through restoration. **Why:** merge/revert does not erase histories; generated simple7e5cc477 histories successfully replayed through restored original workflows. Original full creation uses completion context for reservations again; do not keep the simple-only “creation ignores it” comment/assumption. The simple superseded-attempt archive/handoff is removed; original full manifests/reservations/recovery restored. **How to apply:** maintain original snapshot behavior, current-dev fixes and truthful actor/snapshot/unknown-time audit. Verify real app identity, single-writer Session-or-stronger topology, deployed histories and drain unfenced writers before activation; generated credentials/parked runs do not certify Azure/Functions Host/full M3. Known global Functions coverage gate was not rerun or weakened.

Complete Setup is persisted before its monitoring child reconciles/deletes/creates. **Why:** `afterTaskReply` starts a child with `startChild`, not an awaited child result; Completed setup is not proof cleanup finished. **How to apply:** investigate child/activity status for QA cleanup failures rather than rolling back or reinterpreting the setup flag. Cleanup failure blocks subsequent creation, ordinary activity retries are bounded at three attempts, and superseded completion skips stale creation. Process-death unknown executor claims require verified recovery, not time-based automatic stealing. Frontend only renders audit; see the plain-language flow in [[M6 APFS AEFS Audited Core Deletion Feasibility]].

Actual local Host test after full restoration: real Host7071, local frontend runFunc=true uncommitted, actual All Projects UI/API200/CORS204. Restored worker source2489babd now RUNNING on isolated1535924-real-host queue in m6-default, actual one workflow poller, matching Host queue; user worker18397/default preserved. **Why:** runFunc only reroutes frontend, not service-to-service identity/consistency. Actual reconciliation503 says app auth unconfigured; production visibility guard409 rejects local8081 Eventual. **How to apply:** supply real tenant/principal/audience and worker scope/client secret, supported single-writer Session-or-stronger Cosmos, fresh disposable workflow on isolated queue and SignalR3000 before claiming E2E. Original platform hardcodes default; local SDK launcher`/tmp/m6-real1535924-worker.cjs` loads actual compiled registration/workflows/130activities/interceptors without changing platform or mocking business. Current live services: real1535924-functions-host-v2, real1535924-azurite, real1535924-restored-worker. Do not bypass auth/change shared policy/complete existing setup into known failure. Receipt: `realFunctionsHostLocalRun`.

## Whole-feature PRD promotion — 25-Nov-2026

The user requests the entire feature into prd, not just the final6/15/2-file Scenario2 delta.
PRD lacks Scenario1. Promote its exact merged feature deltas108982/108983/108981 plus the
corrected final Scenario2 aggregate, not a broad dev merge. Isolated branches are
`release/1535924-monitoring-prd-20261125`; scopes20 Functions/20 worker/15 frontend files.

Target adaptations preserve prd Temporal identity routing, HTTP error behavior and monitoring
date/current-year selection. Create retries must return still-live records belonging to the exact
durable operation so persisted-source/lost-audit-ACK recovery does not lose child starts.
Actual source `upsertMany` has bounded retry; one-shot ACK loss may recover internally, so exhaust
its retries to exercise the outer activity retry. Do not misdiagnose that as swallowed errors.

Production-target verification is Functions3197pass/18skip against referenceprd62c2a1a;
worker961pass/12skip with one QA-manager assertion also reproduced unchanged atprdcc2a86da.
Worker build,21 post-cleanup focused tests, frontend14 logic tests/productionbuild, seven generated
prd/historical/current replays, native50 real-service assertions and actual Angular audit dialog
with native-produced rows pass. Independent source/native reviews PASS. Manual timestamp retry
semantics remain source parity and are tracked in child1562517. No PRD merge/deployment requested.

Initial25-Nov PRD publication links are [Functions112870](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112870),
[worker112871](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112871)
and [frontend112872](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112872), at
`35a5f731`, `6ad4f8f4` and `77092792`. **Why:** PRD needs both feature scenarios, not only the final
dev correction. **How to apply:** preserve the original `prdPromotion` receipt as historical runtime
evidence; use the current production correction above and live worker113190/main readback, not112871/prd.
Deploy app guards/drain writers before worker; coordinate UI. Auto-complete remains off.
No PRD merge/deployment performed; manual timestamp follow-up1562517 remains explicit.

## Agency labels in monitoring audit — corrected after AEFS comparison

The user confirms AEFS is not affected while APFS is affected on REG E-051077-003.
Before alignment, the same route/processor regression passes for AEFS but fails only for APFS,
showing agency-1 instead of Agency One:44pass/1fail in artifact://436.
**Why:** DEV's APFS-specific audit branch bypasses the standard accounting service path and omits
its lookupContext; AEFS already takes that standard path with agencyAssessments and names.
**How to apply:** APFS now uses the existing AEFS path; retain that single path rather than copying
dialog configuration. DEV112897 at45ee8b5a has only project component/paired behavior tests;
80focused tests, lint, production build and actual paired dialogs/project queries pass.
Shared accounting/helper changes and synthetic alias tests were removed. PRD112872 was forward-
reverted to9943db714 with15files, exactly the original77092792 tracked tree; no fresh PRD checks
claimed after restoration. Do not infer an AEFS defect from invented aliases. Preserve snapshots,
actors, dates and project/container scope. REG authentication remains unavailable; no live fix,
merge or deployment claim. Use current `agencyNameFix` receipt; earlier81/34counts are superseded.

## Earlier PR maintenance snapshot — 26-Nov-2026

The operator requested conflict resolution for Functions112870 and then removal of docs/scripts from worker112871. Functions source35a5f731 was merged locally with prd422a3276 in an isolated checkout. The only conflict was patchRecords: retain the monitoring-reference guard, remove the obsolete LOCAL early return and preserve prd's ETag-aware local/cloud branch. Scoped lint,216 focused tests,3451 full tests with18 skips and actual Cosmos SDK loopback HTTP smoke passed. Full lint reports33 errors/21 warnings; every error-bearing file is byte-identical to the original source, not introduced by resolution.

Worker cleanup restores docs/fa-monitoring-creation-characterization.md to prdcc2a86da and removes only the two PR-added local proof/replay scripts. The runtime src/package/lock content remains identical to source6ad4f8f4. Worker build and78 focused tests passed. Normal pushes published Functions3754ab6519cb7b231560b885359d6bbedac33c52 and worker657f457b9bbee2b3ce2b3bd0524714cb95ebf0b2. Azure readback confirms both Active/non-draft, targetprd, successful merge previews and auto-complete off; scopes are20/17files and worker has no docs/scripts. Descriptions were updated and read back. No force-push, PR completion, deployment or live business-data changes.
