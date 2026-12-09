---
type: project-note
status: active
created: 2026-08-14
updated: 2026-08-14
tags:
  - m6
  - country-fm-assessment
  - bugfix
---

# M6 Country FM Assessment Pillar Order

## Context

Azure work item 1465450 reported that [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows|Country FM Assessment]] displayed PFM pillars in FIX/PRE-PROD in a different order than Production after production data was moved to the fix environment.

## Diagnosis

The Country FM Assessment UI consumed `reference/config` records in the raw order returned by `getReference`. The Azure Function query for reference data does not specify an `ORDER BY`, so Cosmos physical return order is not a reliable display contract. After migration/deployment, that raw order can differ from Production even when the same PFM pillar records exist.

The affected frontend surfaces were:

- `country-tab/components/pfm/pfm.component.ts` for the editable PFM accordion display.
- `country-tab/country-tab.component.ts` for PFM accordion state initialization.
- `overview/overview.component.ts` for the Use of Country Systems overview card.

## Decision

PFM pillar display order is now encoded as a small domain helper in `src/app/shared/utils/country-assessment.ts` instead of relying on reference query order. The expected order is:

1. Planning and Budgeting
2. Funds Flow & Treasury Management
3. Internal Controls & Internal Audits
4. Accounting - Staffing, Policies & Information Systems
5. Financial Reporting
6. External Audit
7. Other Findings, which remains the static final UI item

The regression spec uses the exact incorrect FIX order from the work item and asserts the Production order.

## Validation Notes

`ng test` and `ng build` currently abort during Angular/esbuild startup with an esbuild service deadlock before test results are emitted. A lighter `npx tsc --noEmit --project tsconfig.json` reaches TypeScript diagnostics and only reports an existing unrelated `CanComponentDeactivate` re-export conflict in `unsaved-changes-dialog/services/index.ts`.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]
