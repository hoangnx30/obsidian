---
type: fix-note
status: implemented
created: 2026-08-22
updated: 2026-08-22
tags:
  - m6/frontend
  - m6/project-list
  - fm-risk-rating
work_item: 1455886
---

# M6 Project List Pre-Mitigation FM Risk Rating

## Context

Azure work item 1455886 reported that the Project List `Pre-Mitigation FM Risk Rating` column was not displaying consistently with the project Overview summary.

## Decision

Project List now selects the FMA source using the same Administration/Active boundary as [[M6 Project Workflows]] and the Overview summary:

- Administration + Active projects use the FM Reassessment FMA record, scoped to `createdFrom = fm-reassessment`.
- Processing projects use the current project FMA record instead of the reassessment record.

## Implementation Notes

The selection lives in `m6/src/app/core/services/project-api.service.ts`. `CoreProjectApiService` loads both reassessment FMA records and the broader current FMA map, then chooses the map per project before building `preMitigationFMRiskRating` for `m6/src/app/features/project/project-list/project-table/`.

Focused tests in `m6/src/app/core/services/project-api.service.spec.ts` cover both Processing and Administration/Active behavior.

## Validation

- `npm run test:single -- src/app/core/services/project-api.service.spec.ts`
- `npm run build`
