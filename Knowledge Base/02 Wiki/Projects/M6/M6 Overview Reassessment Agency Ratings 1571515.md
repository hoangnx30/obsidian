# M6 Overview Reassessment Agency Ratings 1571515

## Goal and confirmed scope

[Incident 1571515](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1571515), ITN1018593, reports missing per-pillar risk ratings on project E-045371-007. Eden's comment 20438976 version 2 requires Administration-stage Overview fields to map to FM Reassessment. The attached annotated screenshot identifies the per-agency entity control rating and six pillar ratings, not the other Overview fields.

## Current delivery scope

The user confirmed production-only scope because DEV is revamping its schema. DEV PR115038 was abandoned on 10-Dec-2026. PRD115044 was subsequently completed before the separate Reassessment correction branch was created.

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

[PRD PR 115044](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/115044) targeted `prd` from `fix/1571515-overview-reassessment-prd`, head `8fc0b9443ec1a66a5b6badfc08fc1d646efc2142`, and is now Completed. It contains exactly three Overview service/component/spec files, only the regression and production-schema correction, not DEV's Cost Estimates assertion cleanup. Its screenshot is real-publication local replay. DEV PR115038 links the production companion and warns against directly backporting DEV's category schema.

## FIX reporting-year leak on E-054293-001

Read-only investigation of [FIX Reassessment](https://fix.m6.sovops.adb.org/projects/E-054293-001/fm-reassessment) after the user's display report. Authentication completed before inspection. Reporting Year is 2026 and Show All initially checked.

For Ministry of Health, `core/control-risk` returns exactly two reassessment records: Internal Controls & Internal Audit has year 2026 and published Moderate; Planning and Budgeting has year 2027 and published Substantial. There are no reassessment `core/fma` or `core/agency` records. Therefore missing entity/overall/project ratings are consistent with the API, not proof of another mapping failure.

With Show All on, Reassessment displays both published ratings under 2026. Its agency/FMA/control-risk filters omit `year`. With Show All off, the requests include `year eq 2026`; Planning becomes No Data and Internal Controls remains Moderate. A browser assertion verified those values. The same project's FIX Overview also shows Planning No Data and Internal Controls Moderate. Its queries use reassessment sources. Do not make Overview display the future-year publication merely to match the leaking Reassessment display.

**FIX-YEAR-LEAK-01, verified display defect.** The PRD source's `buildFmReassessmentFilter` in `fm-reassessment.service.ts:184-195` returns its base without the reporting-year condition whenever `showAllMitigationActions` is true. `loadPageDataWhenReady` uses it for all three assessment containers. The rating projection at427-428 and the shared control-risk map key include agency/category but not year. Show All consequently expands rating years as well as mitigation actions.

**Write-path risk, source-derived inference, not executed.** `confirmFMAControlRiskReassessment` and `updateFMAControlRiskReassessment` at1238-1284 also select the first agency/category record from that mixed-year map. If those editing controls are available, a current-year action can target a different year's record. No Save/Confirm was attempted and no backend write-path exploit is claimed.

Recommended correction is to isolate selected-year ratings and their edit/confirm targets from the all-years mitigation-action list. Keep Show All working for actions; do not blindly year-filter all action sources. This is a separate Reassessment defect, not a reason to undo the Overview source fix. No application code, ticket, PR, data repair or deployment changes were made. Restored the original Show All state after the probe.

## Production-only Reassessment correction

The user authorized the separate fix after the read-only investigation. Branch `fix/reassessment-year-isolation-prd` starts from production `7320168e777724a131ed772c23be640320c45ab1`. Annual FMA, entity and category selectors match project number and selected year for publication, draft, verification and mutation targets. Raw source queries retain their existing Show All scope for action tables and audit identities. No DEV revamp, schema, backend or data migration changes.

Annual assessment availability belongs to category page data before action-plan deduplication, not to the year of the displayed representative or to accordion metadata. The actual parent must bind `pageData().agencies[i].categories[j].hasSelectedYearAssessment`. A loaded-context marker distinguishes a genuinely missing assessment from an unfinished year/project load and disables mutations until ready. Asynchronous FMA source reads capture the requested year before awaiting; discarded completed writes must invalidate stale loaded-context knowledge before that year becomes editable again.

The initial service regression failed with Planning Substantial instead of No Data. A later delayed-source regression reproduced creation under 2025 instead of the requested 2026. Native Chromium replay compiled the actual production parent, expansion component and service against captured FIX risk/action-plan payloads, substituting only external boundaries. It rendered 2026 Planning No Data and Internal Controls Moderate while retaining both actions. Native edit and Confirm persisted only the 2026 Internal Controls record locally and left the 2027 publication unchanged. A synthetic later-year representative of the same action plan retained valid annual controls and still confirmed the 2026 record. These were local intercepted writes, not tenant writes or deployed acceptance.

[PRD PR115137](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/115137) is Active/non-draft from `fix/reassessment-year-isolation-prd` to `prd`, head `dcf329bd4b0032091a49d944adb77427820be520`. Server readback confirms six FM Reassessment files and successful merge computation against `7320168e777724a131ed772c23be640320c45ab1`. Regression commit `daaf412a44a288190757abfae99b5fde79825751` precedes the correction commit.

Final full production suite passes 2,418 tests with 24 existing skips. All 13 reporting-year regressions pass, including persisted draft/publication transitions, unavailable contexts, delayed source creation and returning to a context whose newly created identity has not reloaded. The last navigation regression failed before invalidation with two creates instead of one. Production build and scoped ESLint pass; bundle-budget and CommonJS warnings remain. Independent source review found no remaining production mutation-target defect; the retained prototype fixture was corrected to initialize its loaded-context signal, and a separate regression review accepted the final evidence.

A final compiled-service scenario held the source GET, requested a 2026 creation, changed selection to 2025, then released the response. The local persisted record retained year 2026 and project E-054293-001. Temporary source/data/config files were removed and owned browser/server closed. No tenant writes, ticket mutations, merge, data repair or deployment were performed.

**FIX-AGENCY-CREATE-RACE-02, unchanged source-derived risk.** The existing agency-create branch has no per-agency in-flight lock or immediate cached identity before reload. Rapid repeated selections could submit duplicate same-year agency creations. This was not introduced by PR115137 and was not exercised against tenant data. It remains separate from the verified annual-display/targeting defect; no external ticket was created without permission.


## Related knowledge

- [[M6 Project Workflows]]
- [[M6 FM Reassessment Revamp Ticket 1535931]]
- [[M6 Browser SSO Persistent Profile]]
