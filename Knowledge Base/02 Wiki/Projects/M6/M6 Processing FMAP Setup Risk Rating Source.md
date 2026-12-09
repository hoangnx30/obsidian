# M6 Processing FMAP Setup Risk Rating Source

## Current source behavior — 2026-11-12

For `fm-setup:fmap`, creation and read display have separate ownership, with no Processing/Processing-specific selector:

- Original FMA `ControlRiskAssessmentComponent.addToFmActionPlan` builds the setup from category, responsible agency, description, mitigation, time frame and `createdFrom: fma`; it does not copy `controlRiskItem.riskRating` (`control-risk-assessment.component.ts:669-683`).
- Shared `FmSetupService.createActionPlan` passes the payload through `withoutPersistedFmapRating` before POSTing `core/fm-setup` (`fm-setup.service.ts:1697-1716`). The helper removes root and nested published FMAP ratings; FSMA is unchanged.
- Display uses `withPublishedFmapRating` keyed by projectNumber + responsible (not the multi-value agencyIds) + category. It overrides any old persisted FMAP rating with the official lookup value or undefined.
- `FmCategoryAssessmentService.load` reads only active `core/agency` records with `type: fma`, `createdFrom: fm-reassessment`.
- `buildPublishedCategoryLookup` selects the latest applicable year no later than the current year, per agency/category, and reads only `categoryAssessments[categoryId].publish.riskRating`. Draft roots, agency-overall ratings, original FMA rows and obsolete FMAP/PAP copies are not fallback sources. A conflicting newest publication is unavailable.

Therefore Processing/Processing before a canonical published category exists can create an FMAP setup with no persisted rating, and the read projection has no rating. There is no implemented stage branch that directly takes the current Processing FMA CRA draft. Official-FMA publication seeding exists separately in `m6-functions/src/services/fm-reassessment/fmReassessmentSnapshots.js`; existence of that function alone is not evidence that any particular project's seed has run.

## Verification

Executed the real TypeScript projection/write-filter functions in a disposable Node/transpile harness: a Processing fixture with legacy Substantial and no annual publication yields null display; adding current-year canonical publication High with draft Low yields High; the write filter omits riskRating. No permanent tests or source changes.

Authenticated DEV project `10015033-000` shows Processing/Processing. Its FMAP list requests the same annual-agency-only filter; that response and the project's FMAP setup response both return `[]`. This is API/cache-view evidence and does not claim a live new-item creation or a direct Cosmos absence proof. No business mutations.

Related: [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Project Workflows]], [[M6 FMAP Complete Setup Ticket 1551107]].
