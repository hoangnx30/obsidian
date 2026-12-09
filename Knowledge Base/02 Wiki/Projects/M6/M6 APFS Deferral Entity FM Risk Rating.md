# M6 APFS Deferral Entity FM Risk Rating

## Source and lookup

Verified on 2026-10-16 in `m6-worktrees/apfs-aefs-required-agencies`.

`DeferralAssessmentComponent.entityFmRiskRatingCode` observes `monitorData()` and calls `ActiveProjectDataService.getEntityFmRiskRating(projectNumber, agencyId)`.

The service reads `core/agency`, selecting `controlRiskRating`, with all filters:

- `projectNumber` equals the current project number.
- `type` equals `fma`.
- `createdFrom` equals `fm-reassessment`.
- `agencyId` equals the monitoring agency.
- No `year` query filter after ticket #1510980; fiscal-year arguments, parsing and guards are also removed from the service and component.

It uses the first returned record without explicit sorting or fallback to another year. Missing required inputs or an empty rating produce no rating. The component maps the code to the monitoring service master-value label, displaying `N/A` if unresolved.

## Ticket 1510980

On 2026-10-16, removed the year filter and unused truncated-year local on branch `fix/1510980-entity-fm-risk-rating` (commit `f190e182`). Existing project/agency/type/createdFrom predicates and first-record selection remain unchanged. Updated regression expectations failed before the fix; 43 service/component tests passed with coverage after it, as did ESLint and diff checks. This change only addresses Entity FM Risk Rating, not the separate Deferment of Submission label in the ticket.

PR into dev: [107373](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/107373).

## Source anchors

- `m6-worktrees/apfs-aefs-required-agencies/src/app/features/project/project-detail/apfs/components/deferral-assessment/deferral-assessment.component.ts:53`
- `m6-worktrees/apfs-aefs-required-agencies/src/app/features/project/project-detail/services/active-project-data.service.ts:49`
- [[M6 APFS Deferment Memo Generation]]
- [[M6 Project Workflows]]

## Fiscal-year dependency cleanup

Follow-up commit `bf2188ef` removes `fiscalYearEnded` from the risk-rating method and component call, including parsedFiscalYear validation and the component guard. The lookup now works with only projectNumber and agencyId. Updated service tests and added a component logic regression for missing fiscalYearEnded; 44 tests with coverage, ESLint and diff checks pass. PR 107373 was updated.

## PR into prd

On 2026-10-22, cherry-picked the two original commits onto `origin/prd` (`6c7d88e3e`) as `153e6a955` and `8561343f7` on `fix/1510980-entity-fm-risk-rating-prd`. No conflicts; four-file diff. Service and component regression suites re-run on this branch: 44 passing tests; ESLint and diff checks passed. Created [PR 108273](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108273) targeting prd and linked ticket #1510980. PR creation does not merge or deploy the fix.
