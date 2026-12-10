# M6 Overview Reassessment Agency Ratings 1571515

## Goal and confirmed scope

[Incident 1571515](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1571515), ITN1018593, reports missing per-pillar risk ratings on project E-045371-007. Eden's comment 20438976 version 2 requires Administration-stage Overview fields to map to FM Reassessment. The attached annotated screenshot identifies the per-agency entity control rating and six pillar ratings, not the other Overview fields.

## Current delivery scope

The user confirmed production-only scope because DEV is revamping its schema. DEV PR115038 was abandoned on 10-Dec-2026; PRD115044 remains Active, with application code unchanged.

For Processing projects, Overview retains the original FMA records, excluding `createdFrom: fm-reassessment`. The entity reads top-level `agency.controlRiskRating`; the six pillars read top-level `control-risk.riskRating` for the matching agency/category. These are not `publish` fields, so Processing does not promise published-only values. Missing ratings show No Data. This preserves existing production behavior; the Processing regression passed in the recorded PRD suite.

## Root cause and correction

`SummaryComponent.loadAgencies` always called original-FMA `getAgencies` and `getControlRisks`, whose filters explicitly exclude `fm-reassessment`. Both schemas publish the entity rating in `core/agency.publish.controlRiskRating`. DEV publishes pillars in `agency.categoryAssessments[categoryId].publish.riskRating`; the authenticated production sample still publishes them on annual `core/control-risk.publish.riskRating` records. A direct DEV backport would not restore the production pillars.

`ProjectOverviewService.loadAgencyRatings` selects the source by project stage and returns agency-keyed entity/category rating codes. Each branch uses its existing schema, without a compatibility fallback or migration. The DEV variant reuses `buildPublishedCategoryLookup`; the PRD variant reads published agency/control-risk records. Both select the latest eligible publication independently per field, exclude drafts, other projects, deleted records and future years, and retain original-FMA reads for Processing. Both country layouts share the corrected projection. No backend, workflow, reference or schema changes.

## DEV verification observed

The original actual-component regression failed with `entity = null` versus `Moderate` and all six `pillars = null` versus `Low`. After correction, six agency-source regression scenarios plus eight shared selector/publication checks passed, 14 total. Production Angular build and scoped ESLint passed. Build emitted bundle-budget and CommonJS warnings.

A throwaway standalone Angular entry compiled the actual SummaryComponent and ProjectOverviewService, substituting only network/dependency inputs. Chrome rendering verified published entity/six-pillar values in single- and multi-country layouts, unchanged Processing ratings, draft-only No Data, agency separation and expansion. The probe was not an authenticated tenant end-to-end test.

The initial full frontend suite completed with 3,356 passes, 17 skips and one failure in the existing `fm-activity-workflow.service.spec.ts:314`. It expected the pending banner to contain `pending`, while the current message says `Processing update. If the update does not reflect shortly, click Refresh.` Removed only that wording assertion; durable cancellation, actor correlation and refresh assertions remain. The subsequent full suite passed 3,357 tests with 17 skips. Cost Estimates production code is unchanged.

Authentication subsequently completed in the agent-opened visible browser. Live Overview reproduces No Data for the entity and all six pillars. Live Reassessment shows Moderate for the entity, Substantial for Internal Controls & Internal Audit, and Low for the other five pillars. Its successful agency and control-risk responses confirm reporting year 2026 and the production schema above. Nine control-risk rows include three unpublished draft duplicates; skipping those is necessary to retain the six official publications.

## Production verification

On a separate branch from `origin/prd`, the actual-component regression first reported four failures and two passes, including null versus the published values and draft leakage. The corrected suite passes all six scenarios. The full PRD frontend suite passes 2,407 tests with 24 skips. Production build and scoped ESLint pass with bundle-budget and CommonJS warnings.

A temporary standalone Angular entry compiled the actual PRD SummaryComponent and ProjectOverviewService and replayed only selected fields captured from the authenticated sample-project responses. Both country layouts render entity Moderate and pillars Low, Low, Low, Substantial, Low, Low in the correct category order. This is real-payload local rendering, not a deployed-fix acceptance claim. Temporary entry/config files were removed; no production data repair or deployment occurred.

## Review delivery

[DEV PR 115038](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/115038) was published from `fix/1571515-overview-reassessment` to `dev`, head `26c4036eb918ddeafb3022c315fde065c8f42a34`, then abandoned after the user limited scope to PRD. Its four-file scope and passing 37 focused/3,357 full checks remain historical evidence, not an active DEV delivery. No DEV merge or deployment occurred.

[PRD PR 115044](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/115044) targets `prd` from `fix/1571515-overview-reassessment-prd`, head `8fc0b9443ec1a66a5b6badfc08fc1d646efc2142`. Fresh server readback confirms Active/non-draft, successful merge computation and exactly three Overview service/component/spec files. It contains only the regression and production-schema source correction, not DEV's Cost Estimates assertion cleanup. Its screenshot is real-publication local replay. DEV PR115038 now links the production companion and explicitly warns against directly backporting DEV's category schema.

## Related knowledge

- [[M6 Project Workflows]]
- [[M6 FM Reassessment Revamp Ticket 1535931]]
- [[M6 Browser SSO Persistent Profile]]
