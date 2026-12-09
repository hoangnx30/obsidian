---
type: note
status: active
created: 2026-08-14
updated: 2026-08-23
tags:
  - m6
  - angular
  - fm-setup
  - apfs
  - aefs
---

# M6 FA Setup Monitoring Tab Gating

Azure work item `1455903` reported that APFS/AEFS Monitoring tabs appeared before Financial Accounting, Reporting and Auditing setup was completed.

## Decision

The inner [[M6 Project Workflows|FM Setup]] Financial Accounting, Reporting and Auditing tab group should expose APFS/AEFS monitoring only after the FA setup lifecycle is completed.

The UI now gates the monitoring tabs on `FaSetupLifecycleService.completed()` first, then applies the setup-data rules:

- APFS Monitoring is shown after setup completion only when at least one row has `apfsRequired === true`; blank, missing, null, or false values do not show the tab.
- AEFS Monitoring is shown after setup completion only when at least one row has `aefsRequired === true`; blank, missing, null, or false values do not show the tab.
- Direct navigation to `/fm-setup/apfs-monitoring` or `/fm-setup/aefs-monitoring` preserves the requested tab id but renders Setup while setup is incomplete, then selects the requested monitoring tab once it becomes available.

## Live Diagnosis: `10014862-000`

On `2026-08-23`, the production page `/projects/10014862-000/fm-setup/financial-accounting-reporting-and-auditing?user=NVF` showed the APFS Monitoring toggle beside Setup. The root cause was the old gating rule:

- `10014862-000` is not a migrated project because [[M6 Project Workflows|M6]] treats only project numbers starting with `E-0` as migrated.
- Therefore monitoring tabs require `FaSetupLifecycleService.completed()` to be true for workflow code `fa-reporting-auditing-setup`.
- The visible setup table had four agency rows with APFS Required controls rendered unchecked/blank, but the tab rule hides APFS only when every loaded `financial-accounting` record is explicitly `apfsRequired === false`.
- Blank or missing `apfsRequired` values still satisfy `record.apfsRequired !== false`, so APFS Monitoring remains visible even though the UI checkbox can look unchecked.

The fix changed APFS tab gating to require explicit `apfsRequired === true`, matching AEFS tab behavior and preventing blank setup rows from opening APFS Monitoring.

## Implementation Anchors

- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/financial-accounting-reporting-auditing.component.ts`
- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/financial-accounting-reporting-auditing.component.spec.ts`

## Verification

- Targeted Angular spec: `npm run test:single -- src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/financial-accounting-reporting-auditing.component.spec.ts`
- Angular production build: `npm run build`

## Related

- [[M6 Project Workflows]]
- [[M6 Operations and Testing]]
