---
type: diagnosis
status: fixed-in-source
created: 2026-10-13
tags: [m6, apfs, resubmission, browser-debugging]
---

# M6 APFS Resubmission Review Completion Header Diagnosis

## Work item and browser evidence

[Azure Boards bug 1517411](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1517411/) reports a blank FM Review Complete header after a completed APFS resubmission review. Diagnosis used the user's existing Chrome ADB session on 2026-10-13; no production records or work item fields were changed.

Project: `E-038349-031`. Current completed resubmission monitoring ID: `21b93727-0959-4943-a8ee-105efe204272`. Previous returned monitoring ID: `beee3b5b-5ad8-48d8-9460-c77ab42a1725`.

- Current review header: `FM Review Complete: —`.
- Current submission monitoring: `FM Review Completed: 23-Sep-2026` and Audited Financial Statements Review task `Completed`, last update `23-Sep-2026 12:21:54`.
- Current audit letter review and sent tasks also completed.
- Previous submission: Audited Financial Statements Review task `Cancelled`, last update `21-Sep-2026 12:49:03`, and FM Review Completed blank.
- The aggregate APFS monitoring table shows the current FY2025 entry with 23-Sep-2026 and the previous entry marked For Resubmission.

## Source defect

`apfs-review.component.ts:604` loads every task in the correlated workflow instance, without a monitoring-ID filter. `headerFmReviewComplete` at line 656 selects the first task matching `audited-financial-statements-review` using `.find()`, without checking which submission owns it.

In contrast, `apfs-submission-review-monitoring.service.ts:743` queries tasks using both `workflowInstanceId` and `from.inputs.apfsMonitoringId` equal to the current monitoring record ID.

`deriveFmReviewCompletedDate` delegates to `deriveCompletedTaskDate`; a Cancelled task yields the empty fallback, which the shared header renders as an em dash. Workflow correlation to the root remains appropriate for the shared chain, but individual review dates must be scoped to the current submission. See [[M6 APFS Resubmission Monitoring Id]].

## Isolated verification

A Node harness extracted the actual `headerFmReviewComplete` initializer and date helper functions from TypeScript source using the TypeScript AST, then executed them with controlled task inputs. No replacement implementation was tested.

| Scenario | Actual | Verdict |
| --- | --- | --- |
| Old Cancelled review before completed child review | Empty string | FAIL |
| Same source with only current child task | Completion timestamp formatted | PASS |
| Completed child task before old task | Completion timestamp formatted | PASS |

This confirms the source defect and its dependence on task order. Browser evidence confirms both submission states and the exact visible symptom; the raw PROD API task-array order was not inspected, so the identity/order of the particular task selected at runtime remains inferred from source and the matching symptom.

## Fix boundary and remaining validation

Angular should retain root-ID workflow lookup but scope header task selection to the current monitoring ID, mirroring the existing monitoring service query. If multiple tasks remain for the same stage and submission, use an explicit deterministic selection rule appropriate to workflow history. Do not simply select the newest completed task across the entire chain, since that could display another submission's completion date.

The two disbursement reconciliation components use a similar unscoped stage `.find()` and deserve a focused check; runtime impact there was not reproduced. See [[M6 APFS Disbursement Reconciliation Header Agency]].

Diagnosis only: no implementation change, commit, PR, or deployment. Regression coverage should model old Cancelled and current Completed tasks with distinct monitoring IDs and verify the child's date regardless of array order; also check original-only, unfinished current submission, and historical submission views.

## Related

- [[M6 Project Workflows]]
- [[M6 APFS Resubmission Monitoring Id]]
- [[M6 APFS Disbursement Reconciliation Header Agency]]


## APFS and AEFS implementation — 2026-10-13

The user requested the fix for both APFS and AEFS. Commit `c050532e` in `m6`, branch `fix/1517411-apfs-aefs-review-completion`, adds shared `getLatestMonitoringStageTask` in `src/app/shared/utils/workflow.ts` and uses it in APFS Review, AEFS Review, and both APFS Disbursement Reconciliation components. No backend or workflow correlation query was changed.

The selector matches the stage and current route monitoring ID, using `from.inputs.apfsMonitoringId` / `from.inputs.aefsMonitoringId`, with legacy `inputs` fallback. It reuses `sortByDate` to select the latest matching task by createdDate, with _ts fallback, without mutating the original array. It does not require Completed status during selection: an unfinished current task remains selected, and the existing completion-date formatter leaves the header blank. Tasks belonging to another submission, or lacking ownership, cannot supply the date.

Two focused component regressions failed before implementation (72 passed, 2 failed), then passed after the fix. The completed-task mocks now include their submission identity.

Validation:

- Focused shared utility, APFS Review, AEFS Review, and legacy Disbursement Reconciliation suites: 111 passed.
- Full Angular suite with coverage: 2,054 passed, 17 pre-existing skipped. Coverage: statements 46.70%, branches 34.36%, functions 41.29%, lines 47.51%.
- Production build passed, with bundle/CSS budget and moment/moment-timezone CommonJS warnings.
- ESLint on all changed files and git diff whitespace checks passed; commit hooks also passed.

Angular build/test processes aborted inside the sandbox. Running the same Angular checks outside the sandbox with Node 22 and two build workers succeeded. Verification exercises the header computations in ChromeHeadless; the updated application has not been deployed or verified against the live PROD record after deployment. Commit is local, not pushed, and no PR was created.

Related AEFS context: [[M6 AEFS Review Completion Project Id]], [[M6 Project Workflows]].


## Management Letter Review follow-up — 2026-10-13

The user requested the same check and fix for Management Letter Review. APFS Management Letter Review uses the shared review header, which renders FM Review Complete, but its template previously omitted the `fmReviewComplete` binding and its component did not load the completion date. This was an independent always-blank-header defect, in addition to the unscoped task selection fixed above.

The component now binds `headerFmReviewComplete` to `ManagementLetterReviewService.fmReviewCompletedDate`. The service loads the workflow correlated by root APFS monitoring ID, then uses the existing `getLatestMonitoringStageTask` helper with the current route monitoring ID and Audited Financial Statements Review stage. The existing `deriveFmReviewCompletedDate` formatter supplies the date. This header uses the APFS Review completion date, not the timestamp of Verify & Complete Management Letter Review. The SignalR refresh path already calls loadWorkflowData, so it also reloads the new date.

AEFS has only submission-review-monitoring and review routes in `aefs.routes.ts`; there is no separate AEFS Management Letter Review route/component to change.

Regression evidence: the new component loading test failed before implementation because the date loader was never called. After the fix, 49 focused tests passed, including service checks for resubmission, unfinished current review, missing workflow, missing context, and API failure. The full suite with coverage passed 2,060 tests with 17 existing skips. Production build and changed-file ESLint passed, with the same bundle/CSS budget and CommonJS build warnings.

Follow-up local commit: `5a9bf0b5`, on `fix/1517411-apfs-aefs-review-completion`. No push, PR, or deployment.

Source anchors: `apfs/management-letter-review/management-letter-review.component.html`, `.component.ts`, `.service.ts`, and corresponding logic specs.


## Pull request — 2026-10-14

Created active [m6 PR 106937](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/106937) targeting `dev`, linked to work item 1517411. Source branch `fix/1517411-apfs-aefs-review-completion` contains only commits c050532e and 5a9bf0b5 relative to the refreshed origin/dev; the previous FSMA change is already in dev. PR description is Markdown and records 2,060 passing tests, build/lint results, and pending post-deployment browser verification. Azure DevOps produced a successful merge preview; PR remains active, without autocomplete or deployment. The Codex artifact attachment tool rejected the Azure DevOps PR URL; use the direct link.


## Production branch PR — 2026-10-19

Dev PR 106937 was completed on 2026-10-14 with merge commit eff1f70ea. Created active [prd PR 107671](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/107671), linked to 1517411, from `fix/1517411-apfs-aefs-review-completion-prd` to `prd`. Cherry-picked c050532e and 5a9bf0b5 onto origin/prd 62dea396a as 260145e40 and abe281139, without conflicts; aggregate patch IDs match. This isolates the fix from unrelated dev changes. Used a temporary worktree because the primary checkout has unrelated uncommitted changes.

Validation on the prd base: 135 focused tests passed in ChromeHeadless, production build passed with budget/CommonJS warnings, and diff whitespace checks passed. Azure DevOps reports a successful merge preview, with the work item association confirmed. PR remains active; no merge, autocomplete, or deployment was performed.
