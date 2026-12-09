---
type: note
status: active
created: 2026-08-17
updated: 2026-08-18
tags:
  - m6
  - apfs
  - frontend
---

# M6 APFS Complied Field Values

## Summary

The APFS submission-review monitoring `Complied?` row and the APFS Monitoring table `complied` column now share `calculateApfsMonitoringCompliedStatus(...)` from `apfs-date.utils.ts`.

The APFS status constants define four complied statuses:

- `Not Yet Due`
- `Complied`
- `Not Complied`
- `Deferred`

The current APFS monitoring path can produce three visible values for the complied field: `Not Yet Due`, `Complied`, and `Not Complied`.

## Current Logic

- Resubmission-source monitoring records return `Not Complied`.
- Non-resubmission records in `reminder-letter-review`, `send-reminder-letter`, `documents-upload`, or `audited-financial-statements-review` return `Not Yet Due`.
- Once the record has moved past those early stages, completed APFS review response `E.1 = No` returns `Not Complied`.
- Once the record has moved past those early stages, completed APFS review response `E.1 = Yes` returns `Complied`.
- Missing or incomplete `E.1` returns `Not Yet Due`.
- `Deferred` exists in APFS constants, but the current shared helper does not emit it for this field.

## Review Checklist

The `Audited Project Financial Statements Review` checklist row also treats completed APFS review response `E.1 = No` as `Rejected`, even when the APFS review completion flag is completed. Returned/cancelled APFS review tasks continue to show `Rejected`.

## Source Anchors

- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.ts`
- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/apfs-monitoring/apfs-monitoring.component.ts`
- `m6/src/app/features/project/project-detail/apfs/apfs.constants.ts`
- `m6/src/app/features/project/project-detail/apfs/utils/apfs-date.utils.ts`

## Related

- [[M6 Project Workflows]]
- [[M6 APFS Task Actor Mapping]]
