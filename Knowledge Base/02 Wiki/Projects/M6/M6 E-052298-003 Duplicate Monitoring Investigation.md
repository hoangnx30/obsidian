# M6 E-052298-003 Duplicate Monitoring Investigation

## Observed on DEV — 2026-10-06

Project E-052298-003, M3 ID 2072808, Maharashtra Roads Connectivity for Inclusive Growth Program. Browser inspection confirms distinct monitoring IDs for duplicated 2026 rows. Initial browser evidence showed distinct monitoring records within each displayed agency/year. Subsequent raw Network responses proved these records use different agency-partner IDs for the same real agency; there are no duplicate raw agencyId/year keys. See confirmed diagnosis below.

| Container | Agency | Duplicated fiscal years |
| --- | --- | --- |
| APFS | 19489_2072808 Public Works Department | 2026, 2027, 2028 |
| APFS | 20163_2072808 Maharashtra Rural Road Development Association | 2026, 2027, 2028 |
| AEFS | 19489_2072808 Public Works Department | 2026 |
| AEFS | 20163_2072808 Maharashtra Rural Road Development Association | 2026, 2027, 2028, 2029 |

Public Works AEFS 2027–2029 each appears once. Ministry of Finance agency 21941_2072808 has one AEFS 2026 historical eOps record; it is not a duplicate group.

APFS Public Works 2026 IDs: eb7d57bb-6880-46ac-9c82-a9c70d5fc71a and 249bbc4a-cabe-424f-a27f-1b0b1e77b8c1. APFS Rural Road 2026 IDs: d6d66729-8a97-496a-9011-b6fffef94d8d and 50758fef-fe46-45da-909b-427bff131afc.

AEFS Public Works 2026 IDs: 5d45960a-3c1a-4afd-9a53-e0841fb4b9d5 and e1a23c57-56de-469c-8258-400bf7c3dc1a. AEFS Rural Road 2026 IDs: 614d315b-af21-4c05-a9cf-fe140fb8868f and b6ff02d8-85c3-433b-995e-fd739770e28a.

## Current setup visible in browser

Setup last updated 09-Sep-2026 06:10 PM (UI display). Public Works: APFS Required true, AEFS Required false. Rural Road: both true. Ministry of Finance: both false. UI shows one setup row per agency; hidden historical/deleted records cannot be ruled out from this view.

## Verified code risk; project trigger unconfirmed

The actual current createFaMonitoringRecords activity was transpiled and executed in a VM with mocked Cosmos, Redis, M3, and identity dependencies. One required agency, March 31 fiscal year end, effectivity 2026-03-20 and closing 2028-06-30 produce 2026–2029 records. Two sequential calls produce one record per agency/year; two concurrent calls produce two per agency/year in both containers. Invocation: node /tmp/m6-monitoring-concurrency-repro.cjs (temporary reproduction artifact).

The worker activity queries existing keys and uses an in-memory newMonitoringKeys set, so it prevents duplicates within one invocation but provides no atomic uniqueness guard across invocations. It preserves pre-existing duplicate records. The legacy Functions AEFS creation path also omits adding queued new keys to existingRecordsByKey, allowing duplicate FA inputs within one invocation to enqueue duplicate records. Current Functions APFS does add queued keys. Neither observation proves which path created this project's records.

Current source is not proof of deployed DEV source. Metadata timestamps, migrated flags, raw financial-accounting rows including deleted/history, FA setup instances and Temporal activity histories are required to distinguish concurrent execution, historical setup input duplication and migration overlap. Current worker fiscal-year range extends through the fiscal year containing closing (2029 here); APFS visible rows stop at 2028, further limiting attribution to the current worker.

## Access limitation and scope

DEV core API GET requests for only this project returned HTTP 401 using the existing scripts token. Local Cosmos read failed EPERM. No live records or application source were modified. Requested a valid DEV token or raw project-scoped JSON to complete causal attribution. Do not delete records based only on display order: 2026 duplicate records already have distinct submission-review links and may have linked workflow instances/tasks.

## Related

- [[M6 FA Monitoring Duplicate Year Diagnosis]]
- [[M6 APFS AEFS Duplicate Fiscal Year Export Utility]]
- [[M6 APFS AEFS Workflow Cleanup by Monitoring ID]]
- [[M6 APFS AEFS Monitoring Due Dates]]

## Temporal browser follow-up — 2026-10-06

User explicitly authorized inspecting only E-052298-003 workflows in DEV namespace sovops-m6-dev.hbbat. A previously open Temporal tab was rejected by auto-review because it belonged to another project; investigation proceeded after authorization with a project-scoped new tab.

Two inspected completed setup instances each accepted exactly one taskReplyUpdate (excluding getInstance), scheduled one applyTaskResponse and started one createApfsAefsMonitoring child:

- E-052298-003:fa-reporting-auditing-setup:1791262942399, run 01a10f97-6506-77dc-b46d-0dd311eab98f: action complete accepted at 12:02:53.87 PM GMT+7; child started 12:02:54.94, ended 12:02:57.03.
- E-052298-003:fa-reporting-auditing-setup:1791263735233, run 01a10fa3-7dce-75ea-8e2c-dbf12fb02bf2: taskReplyUpdate accepted at 12:17:11.60 PM GMT+7; child started 12:17:12.88, ended 12:17:14.53.

Both child histories show createFaMonitoringRecords attempt 1; they do not overlap. The first child's returned AEFS IDs include both Rural Road 2026 records 614d315b-af21-4c05-a9cf-fe140fb8868f and b6ff02d8-85c3-433b-995e-fd739770e28a, confirming duplication existed by that activity result, before the later completion. The second child's result has empty apfsMonitoringIds, aefsMonitoringIds, apfsMonitoringWorkflowStarts and aefsMonitoringWorkflowStarts; it starts no APFS/AEFS children. Empty start selections do not prove that no future monitoring records were persisted: the result contract returns eligible workflow starts, not all new records.

Conclusion: no evidence of a double-click completion in these inspected runs; two separate setup instances completed about 14 minutes apart. The confirmed mocked concurrency vulnerability remains a general code risk, not the established cause of this project's duplicate records. Raw record creation timestamps/migration flags and historical financial-accounting rows are still needed for full causal attribution.

Current source also guards UI completionLoading and derives the monitoring-creation child workflow ID from the FA instance ID, reducing the likelihood that duplicate requests on the same setup instance directly create separate concurrent creation workflows. Those protections do not establish deployed historical behavior.

## Confirmed diagnosis from live browser Network responses — 2026-10-06

This finding supersedes the initial characterization as duplicate raw agency/year keys and resolves the observed row duplication. The initial concurrency reproduction establishes a separate general vulnerability, not this incident's cause.

### Data evidence

Read project-scoped DEV core responses directly in Chrome DevTools Network/Response, without reading credential headers or changing live data. Setup response contains five migrated financial-accounting records while UI displays three real agencies:

| Real agency | Raw partner IDs | Required flags |
| --- | --- | --- |
| Public Works | 19489_2072808, 19490_2072808 | 19489: APFS true, AEFS false; 19490: both true |
| Rural Road | 20163_2072808, 20164_2072808 | both IDs: APFS true, AEFS true |
| Ministry of Finance | 21941_2072808 | both false |

All 12 APFS records and 14 AEFS records were reconstructed from the actual Network response's rendered top/bottom portions and checked by raw agencyId + fiscalYearEnded. Neither container has any duplicate raw key.

APFS 2026 mapping: eb7d57bb-6880-46ac-9c82-a9c70d5fc71a → 19489, 249bbc4a-cabe-424f-a27f-1b0b1e77b8c1 → 19490; d6d66729-8a97-496a-9011-b6fffef94d8d → 20163, 50758fef-fe46-45da-909b-427bff131afc → 20164 (all IDs have project suffix _2072808). Each raw APFS ID has one row for 2026–2028.

AEFS 2026: 5d45960a-3c1a-4afd-9a53-e0841fb4b9d5 is migrated partner 19489; e1a23c57-56de-469c-8258-400bf7c3dc1a is new partner 19490. 614d315b-af21-4c05-a9cf-fe140fb8868f is migrated partner 20163; b6ff02d8-85c3-433b-995e-fd739770e28a is new partner 20164. Migrated Ministry record uses 21941. Future AEFS 2027–2029 each has one row for 19490 and one row each for 20163 and 20164, accounting for the exact displayed duplicate pattern.

Non-migrated AEFS records have _ts 1791262976 (2026-10-06 12:02:56 GMT+7), matching the previously inspected creation activity. APFS records have _ts 1791264168 (12:22:48 GMT+7). These are Cosmos last-write timestamps, not independently verified creation timestamps. No createdDate is present on those monitoring responses.

### Mechanism and source anchors

Worker src/activities/fa-monitoring-creation.ts loads financial-accounting by project, filters Required, then generates records using raw faRecord.agencyId. getMonitoringKey at line 235 uses agencyId:projectNumber:fiscalYearEnded; different partner IDs never conflict.

Frontend shared/utils/agency.utils.ts agencyMatchesId at line 113 treats agency.id and agency.partnerIds as one real agency. APFS component groups monitoring via this helper at line 188; AEFS uses the same helper. M3ApiService deduplicates agencies and retains all partnerIds. Thus creation identity differs from display identity: backend emits one record per role/partner, frontend groups them under the same real agency and retains both rows.

Reproduction command: node /tmp/m6-E-052298-003-alias-repro.cjs. The script transpiles and executes the actual agencyMatchesId helper against the observed four APFS and four AEFS 2026 records and the displayed partner mapping. It passes raw uniqueness assertions and confirms exactly two rows per real agency in both containers. This directly reproduces the observed row grouping without concurrent requests.

### Remediation direction; no implementation yet

Use the same canonical business-entity/agency identity in setup selection and monitoring creation as the frontend uses, with an explicit resolution rule for conflicting Required flags across partner records. Existing migrated monitoring/workflow/document links must be preserved and reviewed before any merge or cleanup. Simply hiding one row would leave duplicate business workflows and inconsistent requirements. Do not deduplicate globally by project/year: Public Works and Rural Road are different agencies. No application source or live records changed during this diagnosis.
