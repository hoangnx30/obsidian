# M6 Monitoring Actual Submission Date Formatting

## Display and date source — 2026-10-22

APFS and AEFS Monitoring use the shared `formatDateTime` formatter with `M6_DATE_FORMAT` (`DD-MMM-YYYY`). The existing formatter already handles ISO date-only strings without shifting the calendar date: `2025-06-30` becomes `30-Jun-2025`.

The missing migrated dates were caused by mapping, not formatting. When a workflow exists but has no submission reference-document date, `resolveMonitoringActualSubmissionDate` now falls back to the persisted monitoring actualSubmissionDate only when the record has `properties.migrated === true`. A project-level migration flag alone is insufficient because migrated projects can contain native M6 records. Reference-document dates remain preferred; native records with removed reference documents still display an empty date. The existing direct-field path for migrated records without a workflow is unchanged. Numeric timestamps remain supported.

Resolved dates also feed submission delay/timeliness calculations. Review, auditor-opinion and submission-status mappings are unchanged. Deletion continues to use its independent persisted-evidence guard; see [[M6 APFS AEFS Monitoring Delete Action]].

## Validation

- 134 focused date utility and APFS/AEFS component mapping tests passed; Angular development build passed.
- Live localhost APFS project E-046122-003 displayed 22-Jun-2017 for FY2016 and 30-Jun-2025 for FY2024.
- Tests cover migrated fallback, document precedence, missing dates, numeric timestamps and native records inside migrated projects.

## Related

- [[M6 E-046122-003 APFS Historical Delete Diagnosis]]
- [[M6 APFS Submission Status Display]]
