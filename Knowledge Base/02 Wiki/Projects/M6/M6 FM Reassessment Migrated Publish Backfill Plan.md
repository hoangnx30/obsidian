---
type: note
status: implemented
created: 2026-08-22
updated: 2026-08-22
tags:
  - m6
  - migration
  - fm-reassessment
---

# M6 FM Reassessment Migrated Publish Backfill Plan

## Summary

Implemented a focused migration operation for migrated FM reassessment records. The operation targets `core:fma` and `core:agency` records where `properties.migrated = true`, then backfills `publish` and `confirmedReassessment` from top-level reassessment fields.

## Scope

- `core:fma`
  - `preMitigationRiskRating`
  - `overallControlRiskRating`
- `core:agency`
  - `controlRiskRating`

For each field that exists on the top-level record, the operation should set `publish.<field>` to the same value and `confirmedReassessment.<field>` to `true`.

## Implementation Direction

Use the existing `/migration/{op}` dispatcher in `m6-functions/src/functions/internal-dev/migration/migration.js` and expose the operation in `m6-functions/internal/e2e-app/app/routes/migration.tsx`.

There is already related code in `m6-functions/src/functions/internal-dev/backfillFmReassessmentPublish.js`, but the new migration operation should stay narrower than that standalone route: migrated records only, `core:fma` and `core:agency` only, no `core:control-risk`, and no audit-history reconstruction.

## Implementation Notes

- Operation id: `backfill-fm-reassessment-publish`.
- Service: `m6-functions/src/services/prd-migration/backfillFmReassessmentPublish.js`.
- E2E UI defaults to dry-run for this operation and exposes project number, year, page size, max items, and continuation token controls.
- Focused Jest coverage verifies migrated-only query construction, patch creation, null-field skipping, merge preservation, and idempotency.

## Missing FMA Reassessment Snapshot Gap

The implemented publish backfill only updates reassessment records that already exist. Its candidate query requires `properties.migrated = true` and `createdFrom = "fm-reassessment"`, so it cannot create a missing annual `core/fma` reassessment snapshot from a migrated source FMA row.

The migrated FM workflow harness also does not fill this gap. Selecting `fm-reassessment` starts the annual Temporal workflow/task for an eligible Administration/Active project, but the worker only forwards workflow inputs and does not create domain rows in `core/fma`.

There is an older per-project `initiateFmReassessment` service and internal demo route that clone FMA, agency, and control-risk data. It should not be used as a bulk migration backfill without hardening because its FMA query selects every row for the project, including existing reassessment rows; it has no project/year existence guard and always uses the current year. A rerun can therefore create duplicates or clone a reassessment from another reassessment.

A safe migration operation should:

- use the canonical marker `createdFrom: "fm-reassessment"` (`"fmr-reassessment"` is not used in the codebase);
- select only migrated, non-deleted source `core/fma` rows whose `createdFrom` is absent or differs from `fm-reassessment`;
- detect existence by `projectNumber + reporting year + createdFrom` before creating anything;
- choose one deterministic source row per project (normally the latest non-reassessment source);
- copy the source ratings into both the top-level fields and `publish`, set both `confirmedReassessment` flags to `true`, preserve `properties.migrated`, and write cache plus `audit/core-fma` Create history;
- support dry-run, project/year filters, bounded batches, samples, and idempotent reruns;
- remain separate from workflow creation, while reporting whether a corresponding annual workflow instance exists.

## Related

- [[M6 FM Reassessment Confirm Button State]]
- [[M6 Migrated Project Workflow Bootstrap Plan]]
- [[M6 Migrated FM Workflow Batch Optimization]]
