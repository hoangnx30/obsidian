# M6 AEFS Review Risk Item Audit Trail

## Finding

Work item 1495593 reported that AEFS Review checklist Audit Trail did not show records after a user added a risk item from `V. Conclusion and Follow-On Actions`.

The save path stores risk items inside the AEFS Review E.5 checklist row as `core:aefs-review.actionPlans`. `AefsReviewService.updateE5ActionPlans()` calls the generic `PATCH /core/aefs-review/{id}` route, so the backend writes an `audit:core-aefs-review` update record with `changes: [{ path: "/actionPlans", ... }]`.

The missing display was in the Angular audit transformation layer: `ReviewChecklistAuditTrailProcessor` intentionally allowed only `response`, `textResponse`, `comment`, and `evidence`, so `/actionPlans` audit records were filtered out as non-displayable checklist structure.

## Implemented Contract

The review checklist audit processor now includes `actionPlans` and labels it `Risk Items`.

Risk item audit values are formatted as a count plus readable fields on each nested action-plan object. Technical storage keys `id`, `createdAt`, `type`, and `createdFrom` are intentionally hidden. Known business keys are ordered as `projectNumber`, `active`, `responsible`, `agencyIds`, `source`, `category`, `riskRating`, `riskDescription`, `mitigationDetails`, `mitigationType`, `frequencyType`, `timeFrame`, and `section`, followed by any extra non-excluded keys in alphabetical order. Boolean values display as Yes/No, arrays are comma-separated, blank values display as No Data, and coded values such as `risk-rating:substantial` use the same readable suffix fallback as review response values.

The `responsible` and `agencyIds` fields are resolved to agency names. The processor first uses `projectNumber` to load project agencies from M3 and builds the standard agency lookup map across `id`, `agencyId`, `agencyCode`, and `partnerIds`; unresolved values fall back to a core agency lookup and then to the raw ID.

This applies to the shared review checklist processor registered for APFS Review, AEFS Review, Management Letter Review, and Management Letter Review Output. The functional issue was observed on AEFS Review, where the E.6 UI persists nested items on the E.5 row.

## Validation

- Focused Angular spec: `npm run test:single -- src/app/shared/components/dialogs/audit-trail-table/processors/review-checklist.processor.spec.ts` passed with 3 specs.
- Angular production build: `npm run build` passed with existing budget/CommonJS warnings.
- Browser verification on the local AEFS Review route showed the `Risk Items` audit row rendering the saved item with technical keys hidden and `11596_761089` displayed as `Armenian Territorial Development Fund`.

Related: [[M6 Audit Genie Review Audit Trail]], [[M6 Project Workflows]], [[M6 APFS AEFS Workflow Start Utility]].
