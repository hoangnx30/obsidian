# M6 Configurable APFS AEFS Due Months

## Feature contract

Work item [1513289](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1513289/) adds two agency-specific fields to `core/financial-accounting`: `apfsMonthsDueAfterFiscalYear` and `aefsMonthsDueAfterFiscalYear`. APFS defaults to 6 months and AEFS to 12. Configured values must be whole numbers from 6 through 12. A value is mandatory when the corresponding statement is required. Existing setup edit gating remains authoritative.

The Angular setup table places each numeric column immediately after its Required checkbox. The requested tooltip is “The range will be from 6 to 12 month only.” Rule-backed field metadata resides in `m6-reference/master/field` and `m6-reference/rule/field`; the reporting/auditing section registers both fields. Defaults apply only to missing fields, preserving existing configured values and surfacing invalid values for correction. Saving and completion reject invalid configured values. Setup completion waits for pending per-agency saves and persists loaded legacy defaults first.

## Date consumers and Temporal compatibility

Worker activity `fa-monitoring-creation.ts`, backend APFS creation in `m3ProjectDataService.js`, and AEFS creation in `aefsService.js` resolve each agency’s offset from its financial-accounting record. They preserve existing month-end clamping. Existing monitoring rows and tasks retain their persisted due dates; this change does not recalculate historical deadlines.

A worker service validates financial-accounting fields before successful setup completion is persisted. This runs within the existing activity boundary, without adding Temporal workflow commands or changing workflow orchestration. HTTP completion validation also covers legacy and V2 callers.

## Manual backfill

`m6-functions/src/utils/patchFinancialAccountingDueMonths.js` patches only nondeleted records belonging to projects whose `fa-reporting-auditing-setup` instance successfully reached `complete`. Cancelled or unfinished workflows are excluded. Only absent fields are added; existing configured values are preserved. The script defaults to dry run, supports project-number filtering, uses optimistic concurrency, and invalidates the affected cache after a write.

From `m6-functions` with existing Cosmos configuration:

```sh
node src/utils/patchFinancialAccountingDueMonths.js --project-number=PROJECT_NUMBER
node src/utils/patchFinancialAccountingDueMonths.js --project-number=PROJECT_NUMBER --apply
```

No live database migration is performed during implementation. Deployment must include the frontend, backend, worker, and reference metadata. Review dry-run output before manually applying the backfill.

## Related pages

- [[M6 Project Workflows]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 FA Setup Edit Gating]]
- [[M6 Temporal Running Workflow Code Changes]]

## Verification and leap-year review

Frontend production build, TypeScript/lint checks, and 58 focused logic/service and existing component regressions passed. Worker build and full suite passed: 109 suites, 1,000 tests; two suites and six tests remain skipped by existing configuration. Reference JSON, conditional required rules, defaults, column registration and range expressions were checked. Backend API validation and backfill tests use mocked clients; no live database writes occurred. Browser verification reached the local app but redirected to ADB sign-in, so the actual setup screen still needs visual review in an authenticated test session.

Cross-project review found that calculating subsequent annual backend deadlines by adding one year to a previously clamped date loses February 29. The shared backend monitoring helper now independently calculates each fiscal-year end plus the configured offset using `src/utils/date.js`. Example: June 30 FY2022 plus eight months is February 28, 2023; FY2023 plus eight months is February 29, 2024. A regression test covers this case and keeps backend and worker calculations aligned.

## Readonly cell colors — 2026-10-14

Local browser verification identified that shared `field-number` set a manual `.disabled` class on its form field and only made its input readonly. This produced a darker layered background than adjacent controls. The final fix removes that manual class and binds `[disabled]="!editable()"` on the numeric input, matching the existing shared `field-text` and `field-select` conventions. The theme now owns disabled styling. The earlier feature-scoped APFS/AEFS CSS workaround was removed entirely. Noneditable number fields now also report their disabled state through native input semantics.

## Persisted values overwritten in readonly table — 2026-10-14

On localhost project E-054272-001 with user FRL, the financial-accounting API returned APFS offsets 8/10 and AEFS offsets 10/7, while the table displayed 6/6 and 12/12. The rule-backed field default effect can write the default onto the field model and entity after initialization, even for noneditable controls. The month columns now set `settings.defaultsEnabled: () => false`, using the existing shared-table option. `FinancialAccountingSetupService` remains the sole owner of defaults for missing values and preserves explicit API values. This avoids changing the global rule engine or other field defaults.

The browser comparison failed before the fix and passed afterward, including a fresh page reload: APFS 8/10, AEFS 10/7. Focused service/utility tests passed 24/24; app TypeScript, scoped ESLint and diff checks passed. Diagnosis used read-only API GETs; no live record changes were performed.

## E2E utility integration — 2026-10-16

The e2e-app now offers **Utils → Patch Financial Accounting Due Months**. It defaults to Dry run, supports an optional Project Number (blank scans all eligible projects), and switches the submit button to Apply when Dry run is cleared. Applying uses the existing confirmation convention and only an explicit boolean `apply: true` triggers writes. Results display scanned/planned/patched counts and record-level planned changes.

The server-side React Router action calls `POST /api/utils/patch-financial-accounting-due-months` using the selected environment and existing access-token/function-key helpers. The internal-dev endpoint inherits the shared authorization guard, validates parameter types, and delegates to `patchFinancialAccountingDueMonths`; no migration logic is duplicated. Existing saved values and historical monitoring due dates remain unchanged.

Validation: 13 endpoint/script tests and five adapter tests passed with mocked clients, along with e2e-app production build, typecheck, scoped backend ESLint and diff checks. Browser verification confirmed the initial checked Dry run and the Apply transition. No live patch was executed. See [[M6 Project Workflows]] and [[M6 Operations and Testing]].

## Feature branches and DEV pull requests — 2026-10-16

Created `feature/1513289-configurable-apfs-aefs-due-months` from the latest `origin/dev` in each repository. All four PRs are active, target `dev`, link work item 1513289, cross-link their companion PRs, and report a successful merge calculation without conflicts. No merge or database migration was performed.

| Repository | Pull request | Commit |
| --- | --- | --- |
| m6 | [PR 107354](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/107354) | `82e4da47` |
| m6-functions | [PR 107351](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/107351) | `25fb9c41` |
| sovops-m6-default | [PR 107352](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/107352) | `4dad15d` |
| m6-reference | [PR 107353](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/107353) | `6930f13` |

Validation on the DEV-based branches: Angular production build and 58 focused tests passed; backend nine focused suites passed 225 tests (6 existing skipped), service regression rerun passed 74 tests; worker full suite passed 1,006 tests across 109 suites (2 suites/6 tests skipped) and build; e2e-app build, typecheck and five adapter tests passed; reference metadata order/default/range checks passed. Repository commit hooks completed normally. Screenshot assets and screenshot sections in the frontend/backend PRs were subsequently removed at the user’s request.

An e2e-app submit-label conflict with a newer DEV utility was resolved by preserving both tool branches. Unrelated local UCSR/ref-doc/environment changes and original working checkouts were preserved; the feature was published from temporary isolated worktrees.

## Test-folder cleanup — 2026-10-21

Backend tests `financialAccountingDueMonths.test.js`, `financialAccountingDueMonths.integration.test.js`, and `patchFinancialAccountingDueMonths.test.js` now live in `m6-functions/__test__/utils`, with imports/mocks pointing to `../../src/utils` and `../../src/constants`. All 21 tests pass. [PR107984](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/107984) uses the original feature branch and changes test locations only. The separate closing-calendar-year cap proposal was reverted at user request; see [[M6 APFS AEFS Monitoring Due Dates]].

## Merged-work cleanup — 2026-10-21

Before cleanup, Azure DevOps confirmed PRs 107354, 107351, 107352, 107353 and 107984 completed into DEV; withdrawn PR107969 remains abandoned. Local feature files were byte-compared against their published commits, and those commits were verified as ancestors of current origin/dev. The two separate local APFS resubmission-review files also exactly matched origin/dev.

At user request, remaining duplicate local feature changes were removed and all four primary checkouts switched to DEV and fast-forwarded to origin/dev. Functions, worker and reference now have clean working trees. Frontend retains only the user's development environment configuration and separate ref-doc test, restored byte-for-byte from backup. The three backend due-month tests exist only in __test__/utils after synchronization.

Removed the clean, fully merged checkout m6-worktrees/apfs-aefs-required-agencies and pruned 18 worktree registrations whose directories no longer existed (6 frontend, 10 Functions, 2 worker). Each repository now has only its primary worktree. All original feature branch references were retained for production deployment. No remote branches, commits, live database records, or unmerged user work were deleted.

A recoverable local snapshot of pre-cleanup tracked diffs, local files and branch/HEAD metadata is kept at /private/tmp/m6-local-cleanup-20261021. No new tests were needed for this cleanup; final verification checked origin/dev equality, working-tree status, test locations and retained feature branches.

## Clear months when Required is unchecked — 2026-10-26

Bug1534973 changes the original toggle contract: unchecked statements now clear their due-month value; rechecking applies APFS 6 / AEFS 12. This supersedes retaining a custom value across checkbox toggles. The service clears the model and emits PATCH remove for existing stored values; new records omit inactive monthly properties. Selected statement values remain unchanged. See [[M6 FA Setup Clear Due Months on Required Toggle]] for the diagnosis and 63-test/build verification.

### Bug1534973 DEV PR — 2026-10-26

[PR108545](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108545) publishes the unchecked-month clearing fix in commit `8ce022cd5`. It reuses `feature/1513289-configurable-apfs-aefs-due-months`, retaining previous feature history for later production deployment. Only the setup service and its logic tests changed; 63 tests/build and commit hooks passed on synchronized DEV. See [[M6 FA Setup Clear Due Months on Required Toggle]].

## Future deadline reconciliation status — 2026-10-26

Bug1535819 is separate from the Required-checkbox clearing fix. Latest worker DEV still skips existing monitoring keys and does not recalculate unsubmitted future-year APFS/AEFS deadlines after setup reset and offset changes. See [[M6 FA Setup Future Due Dates After Reset]]. No code changes were made during this status check.
