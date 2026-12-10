# M6 shared ref-doc guard scope

Investigation on 2026-12-09. The user reports FMC/FC create, update and delete failures with `Reference protection requires non-expiring /projectNumber storage and single-writer Session-or-stronger Cosmos`.

## Confirmed cause

Azure DevOps `m6-functions` branch `dev` was read directly for `src/functions/core.js` and `src/utils/monitoringReferenceGuard.js`. Both contain the inspected guard path. `persistMonitoringReference` calls `assertSupported` before reading the current document or calculating monitoring links. Consequently, storage prerequisites for APFS/AEFS deletion coordination also gate ordinary shared documents without monitoring links.

The local shared `RefDocService.addRefDoc` constructs `projectNumber`, `type` and optional `itemId`, without APFS/AEFS monitoring IDs. Its declared document types include `fc`, `fmc`, `fmap` and `fsma`.

## Affected entrypoints

| Operation | Inspected call path |
|---|---|
| POST create-only | `core.js:722-726` calls `persistMonitoringReference` directly for ref-doc. |
| POST ordinary | `core.js:727` calls `upsertRecords`; `cosmos.js:180-186` routes every core/ref-doc record to the guard. |
| PATCH, including soft delete | `core.js:1212` calls `patchRecords`; `cosmos.js:219-227` routes core/ref-doc to the guard. |
| DELETE | `core.js:1153` calls `deleteRecordsById`; `cosmos.js:90-97` routes core/ref-doc to the guard. |
| Other writers | `upsertRecordsAllSettled`, `upsertManyRecords`, `deleteManyRecords` and `deleteRecordsByQuery` also route through the guarded helpers. |

These helper line anchors describe the inspected local checkout. Remote DEV core and guard source were separately confirmed; deployed package identity was not inspected.

## Verification

A read-only `node -e` probe executed the real local `persistMonitoringReference` with synthetic container/account responses. Complete unlinked records with projectNumber and type `fc`, `fmc` or `another-feature` each produced the exact reported 409 for create/upsert/patch/delete under an Eventual account fixture. No document query was reached. Changing only consistency to Session, with one writer, reached the document query. This isolates the broad storage precondition independently of payload partition omissions or old monitoring links.

A separate probe constructed the installed SDK's actual `DatabaseAccount` class. For account ID `localhost`, the SDK normalized writableLocations to an empty array even when the input supplied one location. The same cloud-account fixture retained one location. Thus an emulator-shaped SDK account can fail the guard's one-writer-length check despite Session consistency. The user's actual failing metadata and environment remain unobserved.

## Recommended correction

Keep generic ref-doc CRUD independent of monitoring-only storage requirements. Centralize classification in shared persistence rather than adding an expanding FMC/FC exemption list in core.js. Guard decisions must account for persisted and resulting `apfsMonitoringId` and `aefsMonitoringId`, including link addition, removal and relinking. Type alone is insufficient because existing guard behavior intentionally protects untyped linked documents.

Do not bypass reserved internal guard IDs or the separate Cost Estimates authorized-command boundary. Preserve conditional versions when classifying and writing existing documents so a concurrent relink cannot be overwritten through the ordinary path. The linked-document guard continues to enforce its storage requirements; no recommendation to weaken consistency or deletion safety is made.

The initial unlinked helper test used supported Session/single-writer fixtures and missed the unsupported-storage interaction. The implementation below adds unlinked CRUD and linked/unlinked transition coverage.

The initial investigation was read-only. The user then approved implementation and a PR into dev.

## Implementation and DEV PR

[Functions DEV PR114994](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114994) contains exactly three files: `src/utils/monitoringReferenceGuard.js`, its existing regression test and `README.md`. Branch `fix/ref-doc-monitoring-guard-scope` was published from isolated `/tmp/m6-functions-ref-doc-guard`; the primary checkout was preserved. Regression `e24d2d0` precedes fix `cb29674`. Initial readback was Active/non-draft/dev; fresh readback on 2026-12-10 confirms Completed, merged into dev as `0ac96e19`.

The fix scopes `assertSupported` to the union of current and next links, retains the core/ref-doc boundary, and uses account-default consistency for the initial lookup. Existing conditional transaction semantics are unchanged. No type-specific exemptions, UI/worker changes, configuration changes or data migration.

Observed regression results are three failures before the fix, then 186 focused tests and 4,189 full-suite passes with 18 unchanged skips. Scoped ESLint and syntax checks pass. Full-suite prerequisites were a matching detached m6-reference origin/dev snapshot and a syntactically valid local COSMOS_ENDPOINT; the stale primary reference checkout was not modified. Independent invariant review found no patch-introduced issue.

Parent reran `bash /tmp/ref-doc-runtime-smoke.sh` successfully. Real core-handler loopback HTTP with actual shared Cosmos helpers and SDK passed FC/FMC create-only, ordinary create/upsert, metadata PATCH, soft delete and physical DELETE against a disposable Strong-consistency emulator. The Eventual substitute separately reproduced baseline409, allowed corrected unlinked CRUD and rejected linked APFS/AEFS mutations. Reintroducing the initial forced Session read in an in-memory source copy made the driver fail400, proving the consistency-option regression check. External role/rule/Redis/SignalR boundaries were substituted; no deployed Azure authentication or replication claim. Smoke containers and HTTP servers were cleaned up.

No merge, deployment or live tenant upload was performed. PR CI is not certified. This focused change does not certify separate pre-existing manual monitoring-deletion paths.

## Production backport on 2026-12-10

[PRD PR115025](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115025) uses `fix/ref-doc-monitoring-guard-scope-prd`, head `1141b6df757df03715f95bd4e939bcb05c2e394a`, based on prd `e864e010`. Regression cherry-pick `5ad7a102` precedes the clean fix/docs cherry-pick. No dev merge or unrelated production change. ADO readback verifies Active/non-draft/prd, exact same three paths and successful merge computation. No auto-complete, merge or deployment.

Production lock dependencies common-api-ts0.0.21/Cosmos4.5.1 were installed independently of DEV. Regression reproduced three failures before the fix; production guard/core/Cosmos suites pass170 tests. Syntax, scoped ESLint and independent production-wiring review pass. Full3573pass/21existing skips/one Redis fake-timer timeout; the exact Redis suite on unmodified prd reproduces the same timeout. No assertion, skip or timeout was changed.

Parent reran `bash /tmp/prd-ref-doc-runtime-smoke.sh`. Actual production core, Cosmos adapter and locked SDK passed native persisted FC/FMC CRUD on a disposable Strong emulator. Eventual substitution separately proves baseline409, corrected unlinked CRUD and linked-write rejection. Forced-Session negative control produces400 instead of200. Roles/rules/Redis are substitutes; native Eventual and deployed auth/replication/provider behavior are not certified. Own containers and HTTP servers were cleaned up.

Related [[M6 Cosmos Usage Notes]], [[M6 APFS AEFS Audited Core Deletion Feasibility]], [[M6 FMAP FSMA Supporting Document Audit Trail]] and [[M6 Cost Estimates Requirements Review 1560863]].
