---
type: fix-note
status: pr-open
created: 2026-08-15
updated: 2026-08-15
tags:
  - m6/functions
  - m6/fm-ppr
  - eops
---

# M6 eOps FM PPR Ratings

## Context

`m6-functions/src/functions/getFmPpr.js` computes or returns cached FM Project Performance Rating (PPR) records for the frontend FM PPR page and project-list rating enrichment.

Migrated eOps projects use project numbers with an `E-0*` prefix, for example `E-052083-001`. The frontend already treats these as migrated projects and reads their historical FM PPR through `M3ApiService.merged(...)`, using an M3 merged query with `db: 'core'` and `container: 'ppr'`.

## Key Mapping

For migrated eOps projects, the PPR records returned by the M3 merged `core/ppr` query use `project` to reference the core project `id`, not the human-readable project `number`.

Example:

- `reference:project.number`: `E-052083-001`
- `reference:project.id`: `1083408`
- `core:ppr.project`: `1083408`

This mirrors the frontend logic in `m6/src/app/core/services/project-api.service.ts`, where eOps FM PPR is fetched via `M3ApiService`, keyed by project id, and only applied to project numbers starting with `E-0`.

## Backend Fix

`getFmPpr` now loads reference project metadata before returning filtered cached or live responses, so it can map `E-0*` project numbers to core project ids.

For eOps projects, `getFmPpr` now calls M3 via `callM3APIM('merged', 'POST', [query])` with the same logical source as the frontend:

- `db: 'core'`
- `container: 'ppr'`
- `filter: (project eq '<core-project-id>') and year eq <year> and quarter eq <quarter>`
- `select: 'id,project,fmRating,fmRatingPct,year,quarter'`

For matching M3 PPR rows:

- `fmRatingPct` becomes `pprPercentage`.
- `fmRatingPct` plus any local `fmAdjustment` becomes the final bounded `pprScore`.
- `fmRating` is humanized from `ppr-status:*` when no adjustment changes the score.
- Local `fm-ppr` metadata such as `fmAdjustment`, `remarks`, and `completed` is preserved.
- `agencies` remains empty because historical eOps PPR is already an aggregate rating, not recalculated from M6 APFS/AEFS agency records.

The fallback applies to both cached mode (`live=false`, used by the frontend rating population path) and live mode (`live=true`).

## Environment Caveat

Some Functions Cosmos environments, including the observed dev account, do not have a local `core/ppr` container. A direct Functions Cosmos `getContainer(core, 'ppr')` raises Cosmos `NotFound` with `Resource Not Found`.

The backend should not direct-read local Cosmos `core/ppr` for eOps PPR. It should use the M3 merged API, matching the frontend source path.

## Validation

- Added `m6-functions/__test__/functions/getFmPpr.test.js`.
- Covered cached eOps overlay from M3 merged `core/ppr`.
- Covered live eOps response avoiding the empty-agency/null-score path.
- Covered local adjustment preservation.
- Covered unchanged cached behavior when the request has no `all` or `projectNumbers` filter.
- Covered that backend no longer opens the local Cosmos `core/ppr` container.

## PR

Azure DevOps PR `97259`: `fix/eops-fm-ppr` into `dev`. Follow-up commit `8cc56b1` changes the backend migrated PPR lookup to call M3 merged instead of direct Cosmos `core/ppr`.

## Frontend Detail Usage

Project list FM Risk Rating comes from `CoreProjectApiService.getProjects()`. For migrated eOps projects, `getProjects()` derives `fmRiskRating` from the M3 PPR status using:

- `ppr-status:on-track` -> `Low`
- `ppr-status:for-attention` -> `Moderate`
- `ppr-status:at-risk` -> `High`

Project detail uses `CoreProjectApiService.getProjectDetail()`, which originally did not apply the same migrated PPR enrichment. The detail path should also query M3 `core/ppr` for `E-0*` projects and attach `project.fmRiskRating`/`project.fmPprRating` before child project-detail components consume the `project` input.

`InherentProjectAssessmentAccordionComponent` displays the project-specific inherent risk field from project assessment `overall-value`. For migrated eOps projects, the initial display value should prefer enriched `project.fmRiskRating.value`, matching the project-list FM Risk Rating source. The value is not persisted back to assessment unless the user edits the field.

### Inherent Entity Agency Projects

`InherentEntityAssessmentAccordionComponent` loads related agency projects directly through `M3ApiService.mergedProjects(...)`, then calls `FmPprService.populatePprRatings(...)` for the flattened related project set.

The alignment fix moves the eOps FM Risk Rating derivation into `FmPprService.populatePprRatings(...)`: when a related project number starts with `E-0`, populated FM PPR labels are mapped to FM Risk Rating using `On Track -> Low`, `For Attention -> Moderate`, and `At Risk -> High`. After population, the accordion refreshes each agency project array reference so the OnPush agency table receives the updated `fmRiskRating`.

### Frontend PR

Azure DevOps PR `97261`: `fix/eops-project-detail-fm-risk-rating` into `dev`. Commit `c3e00871` aligns project-detail eOps FM Risk Rating behavior with project-list by sharing PPR risk mapping constants, enriching migrated projects through `FmPprService.populatePprRatings(...)`, and refreshing inherent entity agency project table references after rating population.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Sovereign Operations Management]]
