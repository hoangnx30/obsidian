---
name: m6-worker-dev-unit-test-idempotency
description: Worker DEV PR112592 asserts persisted idempotency, not Redis call counts
type: project
modified: 2026-11-24T02:31:05Z
---

# Worker dev unit-test idempotency repair — 2026-11-24

Related: [[m6-monitoring-cosmos-write-fences]], [[m6-audit-created-at]].

## Evidence and cause

Fresh remote `sovops-m6-default` dev base: `e8e77ea654df887068c8e6f07bdcc058f9b57b2f` (merged PR 108983). CI build 454735, unit-test log 30, failed only the APFS/AEFS parameterizations of `fills missing %s years after each agency latest historical record and remains idempotent`: 2 failed, 1244 passed, 12 pre-existing skipped tests; 120 passed suites and 4 skipped suites.

The test assumed Redis is written with newly created records only and never refreshed on retry. Current `createMonitoringRecordsForType` intentionally caches existing plus created records (fa-monitoring-creation.ts lines 303–310). A repeat call can refresh Redis without violating source-record idempotency. No production defect was established.

## Repair

Only `src/__tests__/activities/fa-monitoring-creation.test.ts` changes. Remove obsolete Redis payload/call-count coupling from the historical gap/idempotency test, preserving its exact missing-year/due-date creation, preservation of existing records, current-year workflow IDs, and no repeated Cosmos write assertions. Strengthen retry validation from length-only to equality with the saved post-creation persisted record set. Existing deadline/cache tests remain unchanged. No test cases were removed or newly skipped; no production code or app documentation changes.

## Verification

`npm run test:ci -- --runInBand` passed: 121 suites, 1246 tests; unchanged 4 skipped suites / 12 skipped tests. All default 50% global coverage gates passed: statements 80.45%, branches 64.57%, functions 82.68%, lines 81.37%. Evidence: tool artifacts 292/295. `npm run build` passed including template/prompt postbuild copy (artifact 299). Scoped ESLint and Prettier check passed on the changed test. No runtime smoke or live business mutations: test-only change, production behavior unchanged.

Dedicated branch `fix/dev-unit-test-fixtures-20261124`, isolated worktree `.worktrees/worker-dev-unit-tests-20261124`. Original checkout and unpublished worker feature worktree untouched. PR metadata will be reported to the parent for knowledge-base integration.

## Publication

Committed with normal ESLint/Prettier hooks: `8a7206df2e2199d791f0655b8d377375d143e222` (one file, 2 insertions / 6 deletions), pushed without force. PR [112592](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112592) targets `refs/heads/dev` from `refs/heads/fix/dev-unit-test-fixtures-20261124`. Readback: Active (`status: 1`), merge succeeded (`mergeStatus: 3`), source commit above, target/base `e8e77ea654df887068c8e6f07bdcc058f9b57b2f`, exactly the single test file changed. Explicit PR update disabled auto-complete and source-branch deletion.
