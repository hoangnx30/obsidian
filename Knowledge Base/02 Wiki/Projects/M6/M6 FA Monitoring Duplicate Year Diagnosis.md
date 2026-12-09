# M6 FA Monitoring Duplicate Year Diagnosis

## Finding — 2026-09-04

The supplied E-057307-001 fixture has 14 records: one per agency for each year 2025–2031. Agencies are 19563_2051807 and 20839_2051807. No duplicate exists within agencyId + projectNumber + fiscalYearEnded in this fixture. Migrated 2025 and 2026 records already cover both agencies; matching covAccountId values across agencies do not participate in monitoring identity.

## Current implementation

In sovops-m6-default/src/activities/fa-monitoring-creation.ts, getMonitoringKey uses agencyId:projectNumber:fiscalYearEnded within each APFS/AEFS container. Every financial-accounting row whose relevant Required flag is true generates missing years from effectivity through closing inclusive. Existing migrated monitoring only covers its own key/year; it does not suppress future years. fiscalYearEnd format and properties.migrated do not participate in duplicate matching.

The creation query does not exclude deleted FA rows or resolve latest-per-agency setup records. Newly queued keys are not added to existingRecordsByKey, so duplicate FA inputs for one agency can enqueue duplicate new records. Concurrent invocations can both read a missing key and enqueue it; there is no atomic business-key guard in this activity. These are separate risks, not demonstrated causes of the supplied fixture.

## Verification and limits

Ran node /tmp/m6-monitoring-repro.cjs against the actual function transpiled in a VM, with mocked Cosmos/Redis. Four migrated records plus two synthetic required FA agencies produce the same 14 agency/year keys; a sequential rerun stays at 14. An assertion requiring one record per project/year fails for 2027 (actual 2). Duplicate FA rows and overlapping invocations each enqueue two records for the same agency/year. Persistence assigns mock IDs; this is not a live Cosmos test. Actual financial-accounting inputs and production workflow history were not supplied, so the production trigger and whether both agencies should be required remain unconfirmed. No application code or live data was changed.

## Next evidence

Inspect core/financial-accounting for this project, including agencyId, apfsRequired, aefsRequired, deleted, fiscalYearEnd and timestamps. Confirm whether the business rule is one monitoring per agency/year or per project/year before changing identity or removing records.

## Related

- [[M6 FA Setup Monitoring Reconciliation Proposal]]
- [[M6 APFS AEFS Duplicate Fiscal Year Export Utility]]
- [[M6 APFS AEFS Monitoring Due Dates]]

## Confirmed setup and business identity — 2026-09-04

The user supplied both financial-accounting rows: b2094590-c3d1-4610-9e1e-453d49bb2fae (agencyId 20839_2051807) and f1f39842-533d-4949-af94-d52c4b4e2cf5 (agencyId 19563_2051807). Both have apfsRequired=true, aefsRequired=false and loanGrantNumbers G9253/G1075. The user confirmed these represent the same real agency in executing and implementing roles; which ID belongs to which role was not specified.

This confirms the supplied two-per-year pattern is a business-identity duplication: the activity treats the two role-specific IDs as distinct agencies and creates APFS per role/year. It is not evidence of duplicate FA rows sharing the same stored agencyId or concurrent execution. Fiscal-year strings differ (12-31 versus 2026-12-31), but matching ignores fiscalYearEnd and this difference is not the cause of duplicate creation.

A correction needs canonical agency identity across role-specific agency-partner records, while preserving distinctions between genuinely different agencies. Do not deduplicate solely by project/year or shared loan/grant numbers. The canonical mapping and choice of surviving monitoring record still require inspection; no code or data was changed. The prior statement that actual setup inputs were unavailable is superseded by these supplied records.
