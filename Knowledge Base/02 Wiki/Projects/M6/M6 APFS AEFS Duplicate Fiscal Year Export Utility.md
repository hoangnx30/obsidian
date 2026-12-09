# M6 APFS AEFS Duplicate Fiscal Year Export Utility

## Purpose

The internal Utils API can export duplicate active records from either `core:apfs-monitoring` or
`core:aefs-monitoring` for investigation. It is read-only and does not delete or modify monitoring
data.

## Duplicate identity

Records are grouped by `agencyId` and `projectNumber`. Within each group, a
`fiscalYearEnded` value is duplicated when it occurs on more than one record. Every record in a
duplicated set is included in the CSV, while the same fiscal year on another agency or project is
not considered part of that set.

Records missing `agencyId`, `projectNumber`, or `fiscalYearEnded` are not classified as duplicate
fiscal-year records. Soft-deleted records are excluded.

## Migrated-project scope

The export resolves projects through the shared migrated-project rule: either
`properties.migrated === true` or a project number beginning with `E-0`. Monitoring data for
non-migrated projects is never queried into the report.

## API contract

Call `POST /api/utils/export-duplicate-monitoring-fiscal-years` with either:

```json
{ "container": "apfs-monitoring" }
```

or:

```json
{ "container": "aefs-monitoring" }
```

Callers may also pass `requireNotYetSubmitted: true`. When enabled, a duplicate group is exported
only when at least one record in that group has
`submissionStatus = submission-status:not-yet-submitted`. The CSV still includes every record in
the qualifying group, including records already submitted. Omitting the option or passing `false`
preserves the unrestricted duplicate export.

The response is a gzipped CSV attachment. Identifying fields are ordered first as `agencyId`,
`projectNumber`, `fiscalYearEnded`, and `id`; all other fields present on matched records are also
included, with nested values encoded as JSON cells.

## E2E app

The `internal/e2e-app` Utils screen includes **Export Duplicate APFS/AEFS Years**. The tester picks
the APFS or AEFS monitoring container and can check **Only include duplicate groups containing at
least one submission-status:not-yet-submitted record** before clicking **Download CSV**. The React
Router server action keeps the environment's Functions key server-side, converts the response to
base64 for the route result, and the browser starts the download automatically. A **Download
again** button remains available if the browser blocks the automatic download.

## Related

- [[M6 Project Workflows]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 Legacy APFS AEFS Workflow Backfill Utility]]
