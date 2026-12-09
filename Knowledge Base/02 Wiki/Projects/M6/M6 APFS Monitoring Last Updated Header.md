---
type: fix-note
status: active
created: 2026-08-18
updated: 2026-08-18
tags:
  - m6
  - apfs
  - fm-setup
---

# M6 APFS Monitoring Last Updated Header

## Summary

Direct navigation to `/fm-setup/apfs-monitoring` displayed the project-detail header label `Last updated:` without a value.

The shared [[M6 Project Workflows]] header computed Financial Accounting Reporting and Auditing timestamps only when the current URL included `/financial-accounting-reporting-and-auditing`. The direct APFS and AEFS monitoring route aliases render the same FM setup section, but did not match that route map.

## Fix

`ProjectDetailComponent.lastUpdated` now maps both `/apfs-monitoring` and `/aefs-monitoring` to `getFinancialAccountingReportingAuditingLastUpdated()`, reusing the existing timestamp source from `FinancialAccountingSetupService.lastUpdated()` and `project.nonApfs.updatedAt`.

Focused tests cover the direct APFS and AEFS monitoring URLs.

## Source Anchors

- `m6/src/app/features/project/project-detail/project-detail.component.ts`
- `m6/src/app/features/project/project-detail/project-detail.component.spec.ts`

