# M6 Overview Reassessment Agency Ratings 1571515

## Goal and confirmed scope

[Incident 1571515](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1571515), ITN1018593, reports missing per-pillar risk ratings on project E-045371-007. Eden's comment 20438976 version 2 requires Administration-stage Overview fields to map to FM Reassessment. The attached annotated screenshot identifies the per-agency entity control rating and six pillar ratings, not the other Overview fields.

## Root cause and correction

`SummaryComponent.loadAgencies` always called original-FMA `getAgencies` and `getControlRisks`, whose filters explicitly exclude `fm-reassessment`. Annual reassessment stores entity publication in `core/agency.publish.controlRiskRating` and pillar publications in `categoryAssessments[categoryId].publish.riskRating`, not legacy action records.

`ProjectOverviewService.loadAgencyRatings` selects the source by project stage and returns agency-keyed entity/category rating codes. Administration uses published annual agency records, with current-year eligibility and independent latest-publication selection per field. It reuses `buildPublishedCategoryLookup`. Drafts, other projects, deleted records and future years cannot supply official ratings. Processing retains original-FMA reads. Both rendered country layouts share the corrected projection. No backend, workflow, reference, schema or data-write changes.

## Verification observed

The original actual-component regression failed with `entity = null` versus `Moderate` and all six `pillars = null` versus `Low`. After correction, six agency-source regression scenarios plus eight shared selector/publication checks passed, 14 total. Production Angular build and scoped ESLint passed. Build emitted bundle-budget and CommonJS warnings.

A throwaway standalone Angular entry compiled the actual SummaryComponent and ProjectOverviewService, substituting only network/dependency inputs. Chrome rendering verified published entity/six-pillar values in single- and multi-country layouts, unchanged Processing ratings, draft-only No Data, agency separation and expansion. The probe was not an authenticated tenant end-to-end test.

The initial full frontend suite completed with 3,356 passes, 17 skips and one failure in the existing `fm-activity-workflow.service.spec.ts:314`. It expected the pending banner to contain `pending`, while the current message says `Processing update. If the update does not reflect shortly, click Refresh.` Removed only that wording assertion; durable cancellation, actor correlation and refresh assertions remain. The subsequent full suite passed 3,357 tests with 17 skips. Cost Estimates production code is unchanged.

Production navigation requires ADB SSO. The relay is unavailable and the persistent Chrome DevTools profile is already owned by another browser. An agent-opened visible login tab was left for user authentication. Live production acceptance is unverified; no deployment or production-data change occurred.

## Review delivery

[DEV PR 115038](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/115038) is Active/non-draft from `fix/1571515-overview-reassessment` to `dev`, with head `26c4036eb918ddeafb3022c315fde065c8f42a34`. Server readback confirms exactly four frontend files and a successful merge computation. The regression commit precedes the source correction; the stale-wording deletion has its own commit. Final committed focused checks pass 37 tests, production build and scoped ESLint. The PR includes a screenshot labeled as actual-component rendering with synthetic data. No merge, deployment or CI-green verdict is claimed.

## Related knowledge

- [[M6 Project Workflows]]
- [[M6 FM Reassessment Revamp Ticket 1535931]]
- [[M6 Browser SSO Persistent Profile]]
