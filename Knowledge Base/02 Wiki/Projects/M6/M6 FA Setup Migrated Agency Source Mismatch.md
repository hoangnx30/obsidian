# M6 FA Setup Migrated Agency Source Mismatch

## Summary

The Financial Accounting, Reporting and Auditing setup table renders rows from the M3 agency list, then overlays matching `core/financial-accounting` records.

For migrated project `E-040253-036`, runtime debugging showed `core/financial-accounting` returns three migrated records, but `M3ApiService.getAgenciesWithBusinessEntities(projectId)` returns an empty agency list from `core/agency-partner`. Because `FinancialAccountingSetupComponent.tableData()` maps `agencies()` first, the table receives no items and displays `No record to show`.

## Observed Runtime Data

- URL: `http://localhost:4200/projects/E-040253-036/fm-setup/financial-accounting-reporting-and-auditing`
- `projectNumber`: `E-040253-036`
- `projectId`: `675093`
- `financialAccountingsCount`: `3`
- `agenciesCount`: `0`
- `tableDataCount`: `0`
- M3 merged agency-partner request: `project eq '675093' and businessEntityType eq 'business-entity-type:agency' and (deleted ne true or empty(deleted))`
- M3 merged agency-partner response: `{"0":[]}`

## Code Path

- `FinancialAccountingSetupService.loadData()` loads agencies from `M3ApiService.getAgenciesWithBusinessEntities(projectId)` and separately loads `financial-accounting`.
- `FinancialAccountingSetupComponent.tableData()` renders `agencies.map(...)` and only looks up the matching financial-accounting record inside each agency row.

## Implication

This is not a missing financial-accounting API response. It is an agency source mismatch for migrated data: migrated financial-accounting records exist, but the page's row source is empty.

## Related

- [[M6 Project Workflows]]
- [[M6 FA Setup Monitoring Tab Gating]]
- [[M6 FA Setup Edit Gating]]
