---
type: synthesis
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/project
  - m6/testing
---

# M6 Operations and Testing

M6 uses separate package-level commands for frontend, backend functions, Temporal worker, and document-generation service validation. Run commands from the relevant package directory.

## Package Commands

| Package | Common Commands |
|---|---|
| `m6/` | `npm start`, `npm run build`, `npm test`, `npm run test:headless`, `npm run test:ci`, `npm run lint` |
| `m6-functions/` | `npm start`, `npm test`, `npm run test:ci`, `npm run lint`, `npm run lint:fix` |
| `sovops-m6-default/` | `npm run dev`, `npm run dev:watch`, `npm run build`, `npm test`, `npm run test:ci`, `npm run test:coverage:temporal` |
| `ops-fm-doc/` | `npm run start:dev`, `npm run build`, `npm run test`, `npm run test:e2e`, `npm run test:cov` |

## Validation Strategy

1. Run targeted unit tests for the changed area.
2. Run the relevant package build or lint check.
3. Add workflow-specific coverage or integration tests when the change touches shared workflow, validation, orchestration, or service behavior.

## Operational Cautions

- Do not document or commit live secret values.
- `local.settings.json` is local-only for Azure Functions.
- Temporal workflow code must remain deterministic.
- Workflow behavior can depend on service ordering and message timing; tests should reflect actual runtime paths.
- Prefer package scripts and source evidence when README commands are outdated or generic.

## Evidence

- `openwiki/operations/testing.md`
- Repository `AGENTS.md`
- Raw source folder: `Knowledge Base/01 Sources/raw/M6 OpenWiki/`.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Sovereign Operations Management]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]


## Functions Local Storage Connection Refused (2026-10-14)

`m6-functions/local.settings.json` uses `AzureWebJobsStorage=UseDevelopmentStorage=true`. The local Functions host needs Azurite, whose Blob endpoint is `127.0.0.1:10000` (Queue: 10001; Table: 10002). `npm start` only runs `func start`; it does not start the support containers.

On 2026-10-14, the existing Azurite container was `Exited (255)` since two days earlier. Starting it with `docker compose -f docker-compose.dev.yaml start azurite` from `m6-functions/` restored host storage connectivity. Azurite logs confirmed successful host-lock requests and lease acquisition. The cause of the earlier container exit was not established. Redis and Cosmos DB containers were also stopped; APIs using those local services need them started separately.

For normal local setup, use the existing `docker-compose.dev.yaml`; `docker compose -f docker-compose.dev.yaml up -d` starts the configured support services. No connection-string change is needed for this incident.

Related: [[M6 Sovereign Operations Management]], [[M6 OpenWiki Source Summary]].

## PRD Deployment Independence (2026-11-03)

The requested invariant is that PRD waits for its build/quality prerequisites, not REG deployment. Inspected fresh `dev` and `prd` pipeline versions in all five application/reference repositories.

- `m6/pipeline.yml`: already depends on `test`; no REG dependency or change needed.
- `m6-functions/pipelines.yml`: isolated changes for both targets replace `prd.dependsOn: reg` with `build` and require `succeeded()`, preserving the PRD branch and manual-selection gates.
- `m6-reference/pipeline.yml`: same dependency/success changes; build now also runs for PRD-only manual selection or non-manual PRD execution, producing the `drop/build-output.json` artifact without another environment selected.
- `ops-fm-doc/pipeline.yml`: the `right-integration-pattern/pipelines` main template already passes `dependsOn: [build]` to PRD. No dependency change needed. Repository has `develop`, not `dev`; existing template production branch gating remains unchanged.
- `sovops-m6-default/pipeline.yml`: extends `standard-task-execution-pattern/pipelines/pipelines/app.yml`. Read via repository name, SSH and server-side PRD-only preview all fail with access denied; template graph cannot be verified or safely changed. Build 440780 identifies template repository ID `0d1c10ef-f90f-42df-810e-7fc1480a6b7b`.

Verification: Azure DevOps preview compilation succeeded for all four changed branch variants with only PRD selected; expanded YAML confirms `prd.dependsOn: [build]`. A throwaway local YAML/condition smoke exercised 48 dependency, manual-selection, build-result and reference-artifact selection scenarios. No pipeline run, deployment, merge or auto-complete was requested.

Changes use target-based branches/worktrees rather than promoting unrelated development changes into production. Related: [[M6 Architecture Overview]], [[M6 Sovereign Operations Management]].

### Created Pull Requests

| Repository | Target | Pull Request | Commit |
|---|---|---|---|
| `m6-functions` | `dev` | [109631](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109631) | `e1f61aa7` |
| `m6-functions` | `prd` | [109632](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109632) | `33bc6a68` |
| `m6-reference` | `dev` | [109633](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/109633) | `37bbcda` |
| `m6-reference` | `prd` | [109630](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/109630) | `27a9c64` |

All four creation responses report active status and the expected source/target refs. Each commit changes only its pipeline file. No PR was created for already-independent pipelines or the worker whose template cannot be read.

## DEV and REG Deployment Observations — 2026-11-19

For the user-merged notification revert, normal pipeline queues succeeded despite frontend/worker preview compilation denying template READ permission. Do not infer normal queue denial from preview alone or introduce YAML overrides to work around it.

Current pipeline IDs: frontend1636 and Functions1635 in itd-sovops; worker2359 in standard-task-execution-pattern. One run can deploy both DEV and REG from a pinned dev self version. Explicitly disable other target parameters: frontend/Functions use deploy_to_tst/deploy_to_fix; worker uses deploy_to_sit/deploy_to_uat; all use deploy_to_prd=false.

Runs452132/452134/452133 deployed all six selected stages successfully. Frontend and worker overall partiallySucceeded because Snyk high/critical validators failed under existing continue behavior. Functions overall succeeded, but actual tests/coverage were skipped by NODE|22 != node despite a green test stage; release annotation403 did not block package deployment. Inspect task logs, selected stages and readiness rather than interpreting overall status as a clean security/test result.

Read-only worker ARM checks verified current image, matching latest/ready revisions and Running state. Frontend200/SSO and Functions401 probes do not prove authenticated business health or Temporal history compatibility. Full links/counts/revisions and scope limits: [[M6 Inactive Task Notifications Ticket 1526724]].

## Worker dev historical-gap unit-test repair — 2026-11-24

User requested a subagent to repair current worker dev unit tests and create a PR back to dev.
Fresh remote base `e8e77ea654df887068c8e6f07bdcc058f9b57b2f` includes merged monitoring PR108983.
CI build454735/log30 showed two historical APFS/AEFS gap-test failures: stale Redis assertions
expected only newly created rows and no cache refresh on retry. Production intentionally caches
existing plus created rows; repeated caching is not a duplicate persisted-record write.

[Worker DEV PR112592](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112592)
changes only `src/__tests__/activities/fa-monitoring-creation.test.ts` (2 additions/6 deletions).
It removes cache-interaction coupling and compares the persisted record set across retry.
Exact missing-year/due-date creation, existing records, workflow IDs and no duplicate Cosmos
writes remain asserted. No production changes, test cases removed, new skips, or weakened gates.

Verification:121 suites/1246 tests passed; existing4 suites/12 tests skipped. Coverage passed
all unchanged50% gates: statements80.45%, branches64.57%, functions82.68%, lines81.37%.
Build, scoped ESLint/Prettier and normal commit hooks passed. No runtime smoke applies to this
test-only repair; no deployment/live mutation occurred. Parent reviewed the test and independently
read actual suite/build output and PR metadata.

Published source `8a7206df2e2199d791f0655b8d377375d143e222`,
`fix/dev-unit-test-fixtures-20261124` → `dev`, PR Active with successful merge preview.
Auto-complete is off and source retention requested. Original checkout and unpublished scenario2
worktree were preserved. Related: [[M6 FA Monitoring Workflow Start Selection]],
[[M6 APFS AEFS Audited Core Deletion Feasibility]].

## Reference dependency in isolated Functions test worktrees — 2026-11-24

`fmAdministrationSourceOptionsRules.test.js` loads real reference JSON from M6_REFERENCE_ROOT
or the sibling `m6-reference` directory. A stale sibling lacking Financial Management Review
Report caused two failures while verifying Functions PR108982, although its code was unrelated.
Pin M6_REFERENCE_ROOT to an isolated checkout of the intended current reference branch rather
than changing assertions/data or overwriting another task's reference worktree.

Using reference dev37877ba, the merged backend sourcea4768606 passed3724tests/275suites with18
existing skips. Its unchanged global coverage thresholds still failed; report that separately from
test failures. The same dependency environment was supplied to normal commit hooks.
Related: [[M6 APFS AEFS Audited Core Deletion Feasibility]].

## Scenario2 guard-first DEV and REG queue — 2026-11-25

For ticket1535924, all three PRs were observed Completed before triggering pinned dev merges.
Functions455472 and frontend455473 queued first; actual Functions DEV/REG stages succeeded before
worker455479 queued. Only DEV/REG enabled, all other environments explicitly disabled. Readback
checked exact branches, commits and parameters. Frontend/worker completion and business health
were not certified. See [[M6 APFS AEFS Audited Core Deletion Feasibility]] for links and merge SHAs.

Repository-filtered pipeline-definition queries require `repositoryType: TfsGit`; omitting it
returned “Repository type is missing/invalid.” No preview/template workaround was needed to queue.

## Worker release integration gaps after rebase to main, 2026-11-26

Read-only investigation of `release/prd-26-nov-v1` at `268cbf8bbbd98404fcfa842f15718cbb1a5c72b6`.
Fetched `origin/dev` is `9642eb51`, `origin/main` is `e8e9465e`, and remote release is `8c1ec74c`.
Local reflog records a rebase onto main finishing at 16:01:46 +0700. Local and remote release
have 14 and 12 unique ancestors respectively. Patch comparison identifies equivalent rebased
feature commits, so ancestor counts alone do not identify missing features.

`npm test -- --runInBand --silent --json` reports 1 failed suite, 119 passed suites,
11 failed tests, 1311 passed tests and 7 skipped tests. All failures are in
`src/__tests__/activities/apfs-pre-closing-monitoring.test.ts`, with
`this.cosmos.createNotificationOnce is not a function`.

Runtime `CosmosService.createNotificationOnce` exists. Production backport `9cc88c71`,
included through notification PR112873, changed persistence to insert-only but intentionally
excluded DEV-only pre-closing and Final APFS files. Replaying the older feature commits onto
that base reintroduces fixtures that omit this method and give every notification ID `random`.
DEV commit `93f6a4fc` contains the missing fixture integration, including distinct IDs per
notification intent and request revision. Adding only the method in an isolated snapshot
reduces failures to two, because insert-only persistence reuses the earlier `random` record.
Adding the DEV fixture identity/state changes makes all 15 existing pre-closing tests pass.

The same DEV commit contains a runtime integration absent from the release:
`final-apfs-declaration-service.ts` must retain categorized FYA/FYI notification history.
Both existing DEV regression cases, Completed and Cancelled future workflows, fail against
release runtime because cleanup removes every notification. This was exercised only in a
throwaway snapshot, without cloud access.

DEV audit commit `161e91a7` also has missing feature-specific hunks in
`writePreClosingAudit` and `writeSystemDeleteAudit`. They preserve `createdAt` on retries,
using existing `createdAt`, then Cosmos `_ts`, then `nowInSeconds()`. Production backport
`92a6c49a` covers only disbursement and generic task audit writers. These missing feature
hunks are established by source/history comparison, not a live audit reproduction.

Recommendation: port only the feature-specific hunks and their existing regression tests.
Do not cherry-pick either whole DEV commit or force-push the rebased release based on SHA
counts. Original source and branch remain unchanged. Related:
[[M6 Audit Trail Creation Timestamps]],
[[M6 Notification Tabs and Read State Ticket 1558449]],
[[M6 APFS AEFS Audited Core Deletion Feasibility]].

Isolated verification with the fixture integration and notification-retention hunk passes
120 suites and 1324 tests, with 3 suites and 7 tests skipped. The count includes the two
existing DEV retention regression cases. Audit timestamp hunks were not applied in this
proof. Evidence files are `/tmp/m6-worker-release-26-nov-tests.json`,
`/tmp/m6-worker-release-26-nov-dev-gap-proof.json` and
`/tmp/m6-worker-release-26-nov-complete-proof.json`. The snapshot was temporary; these
results do not mean the original release branch is repaired or deployment-ready.

### Local release repair authorized and verified

The operator requested the code repair, then requested removing README changes and publishing.
Commit `4038b2938d047cb02e21d6eadaa7c03778a94be5` contains only the two feature service files
and their two test files. README is restored. No whole DEV commit was cherry-picked.

- Restored the pre-closing insert-only notification fixture, including distinct intent/revision IDs.
- Retained FYA/FYI notification documents and cache records during Final APFS cleanup.
- Ported the two feature audit-writer timestamp hunks from DEV161e91a7.
- Added eight regression cases for new audit entries, existing timestamps, explicit zero and
  legacy `_ts`, while retaining consumer-visible notification and workflow cleanup assertions.

Before the runtime fix, audit regressions received `undefined` instead of1900000000 and
cleanup regressions received an empty notification history. After the fix, focused tests pass
24/24 and the full suite passes120suites/1330tests with3suites/7tests skipped. `npm run build`,
scoped ESLint and Prettier passed. JSON evidence is `/tmp/m6-release-repair-focused.json`
and `/tmp/m6-release-repair-full.json`.

A throwaway Node runner loaded the actual compiled service modules without Jest and exercised
eight scenarios. It verified pre-closing retry timestamp preservation and Final APFS storage/cache
history retention, remaining record cleanup and audit timestamps. Cosmos/Redis boundaries were
in-memory; no cloud access occurred. Two independent static reviewers found no introduced
notification or audit defect. Read-before-upsert remains non-atomic, matching DEV; concurrent
first-writer safety was not added or claimed.

Normal push published `fix/prd-26-nov-v1-apfs-integration` after the operator selected a new
branch rather than rewriting release history. Remote readback confirms commit `4038b293`
and unchanged `release/prd-26-nov-v1` at `8c1ec74c`. No force-push, PR, deployment or live data
mutation. No workflow orchestration, API signature, dependency or configuration changes.
The temporary smoke runner and review patch were removed.

### Release-targeted PR113211

The operator requested a PR into `release/prd-26-nov-v1`. Directly using the earlier rebased
source would bring additional main monitoring changes. An isolated source branch was therefore
created from release `8c1ec74c`, with only repair `4038b293` cherry-picked as
`7360e6bbf51007d1c8c6f5f2501a10c0a8c72055`.

[Worker PR113211](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113211)
targets `release/prd-26-nov-v1` from `fix/prd-26-nov-v1-apfs-integration-release`. Azure
readback confirms exactly four service/test files, no README, Active/non-draft and successful
merge preview. Auto-complete is explicitly disabled and the source branch retained.

Release-based verification passed117suites/1268tests with3suites/7tests skipped, plus build
and scoped ESLint/Prettier. The four files match the independently reviewed original repair
exactly. Evidence is `/tmp/m6-release-pr-full.json`. The different test count reflects exclusion
of main's additional monitoring feature, not removed tests. No merge, force-push or deployment.

## SharePoint download DEV and REG deployment — 2026-12-02

After the user merged download PR113875/113874, authorized `dev` deployment ran Functions [459502](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459502) at `f804ecbb82679ee4cf9391a204c74181b6f7486a` and worker [459503](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=459503) at `a5d1b8d1bd5b827a40eb90274746ba5596a22a55`. Both selected DEV/REG deployment stages succeeded. All other environments were disabled; no frontend or PRD rollout.

Flex AzureFunctionApp task completion was early. DEV task39 ended09:21:34Z after polling OneDeploy once at status0/complete=false, but platform deployment `11ccb633-f0ce-432b-8933-257741e0a187` finished09:22:10Z. Verification read both exact deployment IDs and established status4/complete=true/active=true. AppInsights annotation403 did not block package upload. Functions test/coverage tasks remained skipped by `NODE|22 != node`; overall green is not test proof. Deployment API responses appended an HTML Runtime Error after valid JSON; preserve raw response and do not infer API health.

Worker has overall partiallySucceeded from current Snyk108high/6critical OSS findings while its DEV/REG deployment tasks succeeded. Unit tests passed1,525 with12 skips. Independent ARM checks establish new ready revisions DEV443/REG522, image459503-20261202-01, provisioningSucceeded and Running state; verifier additionally checked Healthy active one-replica revisions. No gate, approval, dependency, repository or retry change.

Unauthenticated Functions probes returned401 only; live Temporal polling and authenticated file download remain unverified. Details, package IDs, digest and evidence pointers are in [[M6 SharePoint File Utility Ticket 1554923]].

