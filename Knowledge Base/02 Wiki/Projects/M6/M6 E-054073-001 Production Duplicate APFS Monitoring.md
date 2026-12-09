# M6 E-054073-001 Production Duplicate APFS Monitoring

## Scope and conclusion — 2026-10-29

Read-only investigation of production project E-054073-001 (M3 project 1318536), Transport Sector Projects Preparatory Financing. No application source or live data changed. Fetched origin/prd without switching any working branch. Inspected worker commit 4ae579024ea080b0bd17f133339f016dfe93038a, Functions commit 8bd12ef8cebd1dcbc3c870898a8f11291609f2da, and current frontend origin/prd.

Production contains actual duplicate project/agency/fiscal-year keys, combining native setup-created records with migrated historical records. This is different from [[M6 E-052298-003 Duplicate Monitoring Investigation]], where raw partner IDs were different.

## Live browser evidence

Read existing project-scoped HTTP 200 Network response bodies in authenticated Chrome DevTools. Credentials were not read. All 13 APFS records share agencyId 16525_1318536 (Ministry of Finance & Economic Management) and projectNumber E-054073-001.

| FY | Native records | Migrated records | Total |
| --- | --- | --- | --- |
| 2021 | 1 | 1 | 2 |
| 2022 | 1 | 1 | 2 |
| 2023 | 1 | 2 | 3 |
| 2024 | 1 | 1 | 2 |
| 2025 | 1 | 1 | 2 |
| 2026 | 1 | 0 | 1 |
| 2027 | 1 | 0 | 1 |

Native records use fiscalYearEnd string 2026-12-31; migrated records use object {month:12,day:31}. The worker uniqueness key uses fiscalYearEnded, not fiscalYearEnd, so this representation difference alone does not bypass its guard.

Example FY2025 pair: native e913ca96-1078-4052-b3b9-f47b64789187; migrated 17a9db83-65d7-4d15-a103-13a7a7a9c82a with covAccountId 31722. Native FY2021 2d8a1ae8-8f32-4802-8e4e-dbdd467a350e, FY2022 bef28bc1-386b-4f19-a6ab-6ca73db270bd, FY2023 f62556e7-0730-428d-9e2c-44c5cbcf2d6f, FY2024 033cb4dd-7d90-4ef6-87bd-14f9f44b2c6b, FY2026 00c45714-f947-4611-8f60-ab1a38ba5494, FY2027 f7d10848-6785-4c7f-b892-dd796bf6d2c6.

Migrated FY2023 records are 6e8ba259-6030-4a9e-8ba2-de2360d4ea23 (covAccountId 29124, submission 2024-10-18) and 9fe90541-c406-4bfd-9114-aec17b768442 (covAccountId 34120, submission 2025-04-24). These represent different historical source entries and cannot safely be discarded merely because the year matches. FY2024 migrated record ef332726-f436-4c41-9c58-858e7f8170f0 has actual submission 2025-11-04 and Reviewed status. FY2021/2022 migrated entries are Deferred.

The project financial-accounting response also contains two records with agencyId 16525_1318536 and apfsRequired true: native 3b314d96-8d4f-445f-ae4c-7221bb96974f and migrated ee9b5fcd-093b-4f86-95aa-f427bc91958c. A third record for agencyId 16526_1318536 has apfsRequired false.

The inspected FA task response has one complete trail action at epoch 1790024103 = 22-Sep-2026 03:55:03 GMT+7, workflow instance E-054073-001:fa-reporting-auditing-setup:1788231142693. Native FY2021–2025 and FY2027 records have _ts 1790024106, three seconds after completion. Migrated monitoring _ts is 1793261008–1793261009 = 29-Oct-2026 15:03:28–29 GMT+7; migrated financial-accounting _ts is 1793260982. Cosmos _ts is LAST WRITE, not creation time. These timestamps support migration overlap but do not independently prove when the migrated records were initially inserted or identify the exact deployed importer.

## Source mechanism and reproduced behavior

- worker src/workflows/fa-reporting-auditing-setup.ts:55–90 starts monitoring creation after completed setup, with a child ID derived from the FA instance ID.
- worker src/activities/fa-monitoring-creation.ts:85–121 queries existing monitoring and skips existing agencyId:projectNumber:fiscalYearEnded keys. Existing migrated records with the same key are skipped too. It creates all years from effectivityYear to closingYear, inclusive: 2021–2027 for this project.
- Functions src/services/prd-migration/importFinancialStatementMonitoringCsv.js:130–165 resolves financialAccountingId, then upserts the CSV record ID. It does not query existing monitoring by project/agency/year. A migrated record with a different ID can coexist with a native record of the same business key.
- frontend APFS monitoring component:199–201 filters by agency and maps every returned record, exposing the persisted overlap.

Reproduction command: `node /tmp/m6-apfs-duplicate-investigation/repro.cjs`. Uses the actual origin/prd worker activity (transpiled) and actual origin/prd CSV importer/parser with mocked Cosmos/M3/cache only. No remote requests or live writes.

Results:
1. Migrated FY2021–2025 records present before worker execution: worker skips them, ending with one record/year across 2021–2027.
2. Worker creation followed by migration import using distinct IDs: exactly reproduces production counts 2,2,3,2,2,1,1 for FY2021–2027.
3. Separate prd defect: two required setup rows for one agency and an empty monitoring store create two records/year (14 total). The worker does not add newly queued keys to existingKeys at line 114. This is a confirmed general defect but does not explain this incident's one-native-plus-migrated pattern by itself.

The migration-after-creation path is a reproduced mechanism consistent with live records; exact historical execution order still needs import logs or earlier snapshots. There is no evidence here establishing a double-click or two completion requests as the incident trigger. No Temporal execution history was inspected in this pass.

## Remediation direction

Reconcile migration with existing native records before persisting a new ID for an occupied business slot. Define a domain policy for multiple covAccountId values in one fiscal year, preserving legitimate historical submissions and their links. Add queued keys to worker existingKeys to prevent duplicate setup inputs creating duplicates within one activity. Consider atomic identity protection for concurrent creators separately. Existing production cleanup requires review of linked workflows, review documents and historical submissions; no cleanup performed.

Related: [[M6 FA Monitoring Duplicate Year Diagnosis]], [[M6 APFS AEFS Monitoring Delete Action]], [[M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362]].

## Follow-up: duplicate financial-accounting hypothesis — 2026-10-29

User explicitly asked whether two financial-accounting records for the same agency are the cause. Executed the actual origin/prd activity again with the exact production IDs, required flags and fiscalYearEnd values captured above, including the unrelated APFS-not-required agency. Command: `node /tmp/m6-apfs-duplicate-investigation/duplicate-setup-repro.cjs`.

Controlled results:
- One required setup row and no monitoring: 7 native rows, one per FY2021–2027.
- Two required setup rows with the same agency and no monitoring: 14 native rows, two per FY2021–2027. This requires only one activity invocation; no concurrent call or double-click needed.
- Two required setup rows plus the six migrated historical records: historical keys are skipped; FY2026 and FY2027 each receive two native records (10 total).
- Two required setup rows plus the current 13-record live shape: zero new monitoring records; existing duplicates are preserved.

Mechanism: the financial-accounting query selects all project records; the Required filter does not deduplicate agencies. existingKeys is populated once from persisted monitoring. Each setup row queues records for missing keys, but items.push does not add the key back to existingKeys. The second setup row therefore queues a second record for each missing agency/year. Persist happens only after the loop. Both generated rows are native; the activity does not copy the setup row's migrated property.

Conclusion refinement: duplicated financial-accounting inputs are a verified direct trigger for duplicate monitoring creation in the current prd worker. They should be addressed alongside the missing queued-key guard. This alone does not establish the historical origin of the current project's observed native-plus-migrated pairs, because that live shape differs from the two-native-per-missing-year reproduction. The earlier import-after-creation scenario is also a reproduced mechanism, not proof of the historical incident. Determining which operation created the actual duplicate IDs requires the completed activity's historical input/query state or import execution logs. Do not overstate migration order based on _ts.

No production writes and no application source changes performed.
