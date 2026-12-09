# M6 Monitoring Cleanup Preserve Item Option

## Contract — 2026-10-21

The internal e2e-app **Reset Monitoring Item** tool has a **Keep monitoring item** checkbox. Checked requests send `keepMonitoringItems: true` to `utils/cleanApfsMonitoringItem` or `utils/cleanAefsMonitoringItem`, with `projectNumber` and `monitoringId`. The two project cleanup operations also accept the option. Omitted or false retains the existing deletion behavior; non-boolean API values are rejected before cleanup.

Originally, preservation left the monitoring record, Redis entry and monitoring audit history unchanged. The 2026-11-19 change below supersedes that field/cache behavior. Reviews (including APFS ML reviews), review audit cleanup, jobs, workflow tasks, notifications and workflow instances retain existing cleanup behavior and selection rules. No monitoring Delete audit event is written for a retained record; cleanup does not restart a workflow.

The existing `cancelTemporalWorkflow` helper force-terminates the instance ID/run ID through Temporal; termination remains best effort with failures logged by that helper. No live workflow or data cleanup was executed while implementing this option.

## Source and validation

- `m6-functions/src/functions/internal-dev/utils.js`: option validation, routing and success response.
- `m6-functions/src/utils/internal/apfsAefsUtil.js`: guards monitoring deletion, cache removal and audit deletion/writes.
- `m6-functions/internal/e2e-app/app/routes/utils/reset-monitoring-item.tsx` and `utils.tsx`: checkbox, payload and matching confirmation.
- Focused Jest logic/API tests, e2e-app payload tests and TypeScript typecheck cover preservation, default deletion, invalid inputs and item scoping.

## Related

- [[M6 Operations and Testing]]
- [[M6 AEFS Audited Workflow Cleanup and Fresh Reset]] — separate audited CLI cleanup with a different lifecycle contract.
- [[M6 Cleanup Data E2E Temporal Controls]]

## Pull request

[PR 107967](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/107967) targets `dev` from `feat/preserve-monitoring-items-on-cleanup`; commit `e3e65c4d`. Rebased onto current dev without conflict; 47 focused Jest tests, 6 payload tests and e2e-app typecheck passed after rebase. Commit hooks passed related tests, ESLint and Prettier.

## Test removal — 2026-10-21

At the user’s explicit request, commit `f7bfc60a` removes all three newly added unit-test files (backend cleanup, API handler and e2e-app payload tests). PR 107967 now contains only the four implementation files. Earlier recorded passing test counts describe historical verification before those files were removed. Existing tests remain unchanged; the final deletion diff passed `git diff --check`.

## Investigation — 2026-11-16

User reports that checking **Keep monitoring item** still deletes the item. Read-only Azure DevOps inspection confirms PR 107967 completed into `dev` on 2026-10-21; current remote `dev` contains `keepMonitoringItems`, while current remote `prd` does not. Remote `prd`'s item cleanup handler calls `clean(projectNumber, context, monitoringId)` without forwarding the option; both PRD cleanup helpers unconditionally delete monitoring records.

The current e2e-app checkbox has the native `on` value. Its action maps that value to a boolean and its request adapter sends `keepMonitoringItems: true`. Therefore a newer local harness targeting an older backend can show a preservation confirmation while the backend still deletes the monitoring record. This is a confirmed source-version hazard, not yet proof of which deployment handled the user's request.

An isolated JavaScript VM smoke executed the actual current and PRD-worktree cleanup helpers with in-memory Cosmos/Redis boundaries. For APFS and AEFS with `keepMonitoringItems: true`, current helpers retained the original monitoring record/audit and deleted reviews; PRD-worktree helpers deleted the monitoring record and replaced its audit history with a Delete event. Current helpers with `false` retained normal deletion behavior. No live cleanup, business-data writes, code changes, tests, deployment or PR creation occurred.

The user's selected environment, actual submitted request and deployed package remain unverified. A branch named `reg` was not available through the repository query; do not infer REG's deployed contents from that result. Before retrying cleanup, establish the target environment and ensure its deployed handler and helper both support preservation. Keep mode does not clear monitoring fields or restart workflows.

## PRD backport preparation — 2026-11-16

User confirmed the affected target is **PRD** and authorized a PR into `prd`. Created isolated branch `fix/preserve-monitoring-items-prd-20261116` from remote `prd` commit `94e3d503`; applied the four-file feature delta from merge `2cbde09b` without conflicts or unrelated DEV changes. Removed only the obsolete three-argument mock-call assertion from the existing authorization test; retained its successful non-developer access assertion. No new permanent test files.

Validation on the backport: 16 isolated actual-handler/actual-cleanup scenarios passed across APFS/AEFS, item/project scopes, true/false/omitted flags, invalid-type rejection, cache/audit preservation and sibling isolation. The same smoke against `origin/prd` failed because keep=true deleted the item. Full backend suite passed 3,071 tests with 18 pre-existing skipped tests after supplying the existing sibling `m6-reference` checkout through a temporary symlink; initial isolated-worktree run lacked that fixture. Utility app typecheck/build and scoped ESLint/Prettier passed; build/typecheck report the local Node22.14 versus required >22.22 warning and deprecated envFile warning.

A dedicated Chrome fixture run exercised the full real React Router form/action, request adapter and backend handler/helpers against in-memory boundaries: checked APFS and AEFS retained M1 and removed its workflow data; unchecked AEFS deleted M1 while retaining sibling M2. Screenshots captured checked/unchecked surfaces. No production API cleanup or live Temporal operation was executed.

## PRD pull request — 2026-11-16

Published [PR 111274](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111274), **Active / non-draft**, from `fix/preserve-monitoring-items-prd-20261116` into `prd`. Source commit `3c13af9b4b349fbdc692f64cc5831ef90c93c494`; target baseline `94e3d503dcf5d987d58a35e54edfdab206e11739`. API read-back confirms exactly five changed files: the four original feature implementation files and one removed obsolete assertion in the existing authorization test. Normal commit hooks passed. No merge/autocomplete/deployment or production data recovery performed. Deploy this backend change before retrying keep-mode in PRD; it does not restore already-deleted records.

## Retained-record field reset — 2026-11-19

The user requested that `keepMonitoringItems: true` retain the monitoring item but remove exactly these 13 top-level fields: `submissionType`, `auditorOpinionApfs`, `submissionStatus`, `reviewedStatus`, `disbReconD7`, `ineligibleMisuseFraudCorruptionD8`, `auditLetterUrl`, `dateUploaded`, `actualSubmissionDate`, `acceptanceDate`, `rejectionDate`, `isUploadCompleted`, `reminderLetterUrl`.

Both APFS and AEFS cleanup helpers now delete those keys and persist the retained records through existing Cosmos `upsertRecords`. The field list lives in `src/constants/financialAccounting.js`; a shared private helper in `src/utils/internal/apfsAefsUtil.js` applies it. Missing fields are harmless and `isUploadCompleted: false` is removed too. Other fields—including `auditorOpinion` (distinct from the explicitly requested `auditorOpinionApfs`), ID, project, agency, fiscal identity, due date and creation properties—remain unchanged. Monitoring audit history remains retained. Redis entries for changed records are invalidated with the existing best-effort cleanup path; omitted/false flags retain normal deletion.

An isolated Node VM smoke ran the actual cleanup source with in-memory Cosmos/Redis boundaries. It failed before implementation because all 13 fields remained, then passed 16 APFS/AEFS scenarios covering item/project scopes, true/false/omitted flags, sparse records, exact field removal, sibling/other-project isolation, audit retention, review cleanup and cache invalidation. Scoped ESLint and Prettier checks passed. No production data, live Temporal execution or deployed backend was modified; local changes are not a deployment.

Full backend run (`npm test -- --runInBand`): 266 suites passed, 3 failed, 1 skipped; 3,497 tests passed, 55 failed, 18 skipped. Failures are in `fmSetupAcceptAndDocumentRules`, `fmReassessmentSourceRules` and `fmAdministrationSourceOptionsRules`; those suites load sibling `m6-reference` JSON and the shared `RuleExecutor`, not either changed monitoring module. They exercise FM setup/reassessment reference rules outside this change; no baseline rerun or unrelated rule edits were performed. The throwaway smoke script was removed. No permanent test files, README changes, commit or push were added.

## DEV and PRD reset-field PRs — 2026-11-19

Published the requested reset-field change as two isolated, target-based PRs:

- [DEV PR 111939](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111939): `fix/retained-monitoring-reset-dev-20261119` → `dev`; commit `cbbd6995625e707846a25d4c13cc3fc1a8b03298`, baseline `1909f455b061ad8978c7e4399eda6784bfcaf0be`.
- [PRD PR 111940](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111940): `fix/retained-monitoring-reset-prd-20261119` → `prd`; commit `b673740af476663e1579d3864b67354c808ae7a4`, baseline `fa6e27fb943c441fa25b9f943d80f82dd1ee764d`.

API read-back confirms both Active, non-draft, correct targets and exactly two changed files: `src/constants/financialAccounting.js` and `src/utils/internal/apfsAefsUtil.js`. Each branch contains only the reset delta, not unrelated DEV features. The original checkout and its uncommitted changes remain untouched.

Latest target-based full suites passed: DEV 3,579 tests / 18 skipped, PRD 3,112 / 18 skipped, no failures. These runs used the existing `.worktrees/m6-reference` fixture (linked to `m6-reference-dev-notification`), not the original checkout's sibling fixture implicated in the earlier 55 failures. No reference files or shared fixture links were changed. Each target also passed 16 actual-source in-memory smoke scenarios, scoped ESLint and Prettier. Commits/pushes completed without bypass flags.

No README or permanent test files added. No auto-merge, merge, deployment, backfill, live reset or Temporal operation performed. Code revert cannot restore fields removed by a future reset; review/back up selected data before invoking cleanup.

## Production recurrence investigation, 2026-12-02

The user reports that Keep monitoring item still deletes the production item. Do not attribute this recurrence to the November missing-backport defect without new evidence. Azure DevOps now confirms PR111274 completed on November16 and PR111940 completed on November19.

Latest listed PRD backend build [458002](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=458002) pins `78b6faae11952df6dd75ac6a9c9e97de1c67f4f9`. Its deployment log ends with `Deployment Succeeded`. ARM deployment metadata reports active deployment `8d52409f-38bd-4dcb-8988-5cabe309f1c1`, received November30 at07:51:56UTC. This links the release evidence, not an authenticated read of a running host's files. Direct deployment-storage reads are blocked by network rules.

Downloaded the actual build artifact, opened `drop/458002.zip`, and executed its unchanged `utils.js` handler, `apfsAefsUtil.js` helpers and financial-accounting constants in Node-compatible VM contexts with in-memory Cosmos, Redis, authentication and Temporal boundaries. Eight APFS/AEFS scenarios pass. Boolean true retains M1, its identity/due date and monitoring audit, clears the13 configured fields, deletes related reviews and leaves sibling M2. False or omitted deletes M1. String `"true"` returns400 without deletion. This does not reproduce the reported checked-mode production failure.

App Insights traces show production `cleanAefsMonitoringItem` at `2026-12-02T04:42:07.2421083Z`,11:42:07Vietnam, operation `ebc310c59c86dda362e1a8b4a9504701`. Its function execution succeeded in2081ms. No request body or result text appears in the operation traces. A dependency query returned no rows. The request-URL query returned no rows despite the matching function trace, so that query is not evidence of absence.

The current utility form maps the native checkbox value `on` to boolean true, then serializes `keepMonitoringItems`. No demonstrated code defect justifies a speculative change. The affected project/item, actual submitted flag, returned result and persisted record/audit remain unknown. Direct Cosmos audit read returned403 due to the production firewall. The browser relay extension is disconnected; the mounted DevTools browser exposes only `about:blank`, not the user's existing utility session.

Next evidence needed is the affected project number and monitoring ID, plus the saved request payload/result if available, with credentials removed. Do not rerun destructive cleanup to capture it. No application source, permanent test, PR, deployment, business data or Temporal execution was changed. See [[M6 Operations and Testing]] and [[M6 Browser Authenticated API Debugging]].

## PRD-only source review after scope correction

The user restricts this check to `prd` code and confirms that Cosmos cannot be accessed. Do not make further Cosmos or production probes for this request. The earlier incident-evidence request is not a prerequisite for completing the source review.

Remote `refs/heads/prd` resolves to `78b6faae11952df6dd75ac6a9c9e97de1c67f4f9`. Reviewed the complete Git source pinned to that revision. The repository-file tool shortened the two large utils files, so their missing sections were read from the same exact local Git commit rather than treated as absent.

The PRD form checkbox has name `resetMonItemKeepMonitoringItems` and native value `on`. The route action reads that value, the adapter serializes boolean `keepMonitoringItems`, and the API forwards the flag as the fourth cleanup argument. APFS lines87–92 and AEFS lines475–480 call reset/upsert for true and delete only in the else branch. Their monitoring-audit cleanup and Delete audit events are also disabled for retained items.

Executed four additional isolated checks using the actual PRD TypeScript route action and request adapter, selected with the TypeScript parser. Multipart checked APFS/AEFS forms produce `keepMonitoringItems: true`; unchecked forms produce false. All four pass with no network calls. Exact PRD handler/helper source equals the package source used in the earlier eight cleanup checks.

No checked-mode deletion defect was established in this PRD source. The concrete data-loss risk is unchanged: missing or false flags select hard deletion instead of rejecting an ambiguous request. That risk is not proof of what caused the reported incident. No application source change was made.

## DEV versus PRD comparison, 2026-12-02

Pinned remote DEV `85be503a25c92a9d7826635e46ed7dc414ca6f25` and PRD `78b6faae11952df6dd75ac6a9c9e97de1c67f4f9`. Compared committed source, not local working changes. No Cosmos or production request was made.

The complete `reset-monitoring-item.tsx`, shared HTTP helpers, `apfsAefsUtil.js` and financial-accounting constants are byte-identical. `runDeleteMonitoringItem` is also identical inside the otherwise different route file. AST-selected API validation and the three monitoring-cleanup dispatch branches are identical across branches. There is no missing DEV preservation fix to backport.

One relevant access difference exists in `src/functions/internal-dev/utils.js`. DEV returns the developer-allowlist denial for every utility. PRD exempts the two item-cleanup endpoints from a403 developer denial, while retaining other authentication failures. Four isolated actual-handler/helper scenarios confirm developer-allowed callers keep the AEFS item on both branches. A developer-denied caller receives403 without cleanup on DEV, but200 with item retained and reviews removed on PRD. This access difference does not change `keepMonitoringItems` semantics.

Other route differences add PC-tagging migration and SharePoint multipart handling on DEV. Cosmos utility changes include formatting and PATCH ETag handling; keep-mode reset uses upsert, not that PATCH path. Both branches retain the same missing/false-flag deletion default. No source edits or live operation were performed. See [[M6 SharePoint File Utility Ticket 1554923]] for the separate multipart regression.
