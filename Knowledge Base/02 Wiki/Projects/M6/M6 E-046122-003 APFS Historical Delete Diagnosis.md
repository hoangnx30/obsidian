# M6 E-046122-003 APFS Historical Delete Diagnosis

## Subsequent requirement change — 2026-10-22

The diagnosis below records the earlier empty-data rule. The user subsequently replaced that rule: historical records may be deleted when either persisted submissionStatus is not-yet-submitted or reviewedStatus is not-yet-reviewed, initially even when dates/opinions existed. A later instruction restored a higher-priority guard for actualSubmissionDate, acceptanceDate, rejectionDate and auditor opinion across all years. The observed persisted dates/opinions therefore block these rows again. See [[M6 APFS AEFS Monitoring Delete Action]] for the current evidence-guard plus status-OR policy. The UI mapping observation below remains valid.


## Actual submission display correction — 2026-10-22

The historical date mapping issue is now corrected for records explicitly marked migrated: missing workflow reference-document dates fall back to the persisted date and render as DD-MMM-YYYY. Native M6 records retain reference-document-only semantics. See [[M6 Monitoring Actual Submission Date Formatting]]. The earlier diagnosis below remains a record of the pre-fix behavior; opinion/review mapping was not changed.

## Finding — 2026-10-22

On local project `E-046122-003`, APFS Monitoring with user `MOQ`, older Ministry of Tourism and Environment rows display Not Yet Submitted with blank submission/review values, but do not offer Delete. The 2026 row offers Delete, demonstrating that FM Team visibility and completed data loading are not the blocking conditions.

Targeted temporary diagnostic logging captured these persisted values after related data finished loading:

| Fiscal year | Monitoring ID | Persisted evidence | Displayed values |
| --- | --- | --- | --- |
| 2015, first row | `767c806d-3a66-47f9-bd9e-35656dfcbb43` | `actualSubmissionDate: 2016-08-25` | Actual Submission Date empty |
| 2024 | `b356de83-4dd8-48da-83b8-7ca36837a4a5` | `actualSubmissionDate: 2025-06-30`, `auditorOpinionApfs: apfs-review-response:unqualified` | Actual Submission Date empty, Auditor's Opinion `—` |
| 2026, control | `dac55c12-c4d4-4287-a3db-2b1abb61b243` | No values among the inspected submission/review fields | Delete visible by the 2026+ policy |

Both inspected historical rows had raw `submission-status:not-yet-submitted` and `reviewed-status:not-yet-reviewed`. Runtime `deletionDataLoaded` was true, `deletionAllowed` false, `isMigratedProject` true, `hasWorkflowTask` true, `isRejected` false and `useDirectFields` false.

## Why the screen looks empty

`ApfsMonitoringComponent` uses persisted eOps fields only when the project is migrated and no workflow task is present (and the row is not rejected). Once workflow data loads for these historical rows, `useDirectFields` becomes false. Actual submission date is then taken from APFS/deferment reference-document dates, with an empty-string fallback rather than the persisted monitoring date. Auditor opinion is taken from review/workflow-derived values rather than the persisted migrated opinion. The inspected derived values were empty even while the persisted evidence remained.

`isMonitoringItemDeletable(record, columns)` intentionally checks both the persisted record and the displayed columns. A populated persisted actualSubmissionDate or auditor opinion therefore blocks historical deletion under Rule 2, even when the rendered columns look empty. The observed missing Delete icons are explained by existing data protection; a separate display mapping inconsistency is what makes the outcome confusing. No eligibility or stored-data change was made during this diagnosis.

## Verification and cleanup

The browser repro found zero FY2015 delete buttons and one FY2026 delete button. Targeted logs confirmed the persisted-versus-displayed mismatch after loading completed. Temporary logs tagged `[DEBUG-APFS-DELETE-E046122]` were completely removed and the monitoring component returned to its prior tracked state. The user's separate local edits to `monitoring-deletion.utils.ts` were preserved. No deletion, reset, database update, commit or PR update was performed for this diagnosis.

## Related

- [[M6 APFS AEFS Monitoring Delete Action]]
- [[M6 APFS Submission Status Display]]
- [[M6 Operations and Testing]]
