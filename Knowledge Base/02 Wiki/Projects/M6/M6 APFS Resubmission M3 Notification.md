# M6 APFS Resubmission M3 Notification

Azure work item `1479833` reports that the PTL did not receive the M3 notification after APFS **Audited Financial Statements Review > Return > Resubmission**.

## Finding

The APFS notification requirement says this path should notify the PTL in M3 with the title `APFS Resubmission Requested`. The local requirement source is `Notifications for APFS and AEFS screens(APFS).csv`.

The implementation is partially wired:

- `sovops-m6-default/src/workflows/apfs.ts` always calls `sendApfsNotificationToM3` after an APFS task response and falls back to the `apfs` M3 template when `actionNotifications.m3` is absent.
- `sovops-m6-default/src/templates/m3/notification.apfs.json` has an entry for `audited-financial-statements-review.return`.
- `m6-reference/workflow/definition/apfs.json` does not declare `notify.m3` on `audited-financial-statements-review.return`, unlike the AEFS definition.
- The APFS M3 template type for this row is `APFS_AUDITED_FINANCIAL_STATEMENTS_SENT_EA_IA_RETURNED`, while AEFS uses the more explicit `AEFS_AUDITED_FINANCIAL_STATEMENTS_REVIEW_RESUBMISSION_REQUESTED`.

## Risk

The code can attempt to publish an M3 event, but M3 can still miss or hide the notification if the event type is not the type M3 expects for APFS resubmission. This makes the bug plausible even though the worker has a fallback path.

Other possible skip points are missing `projectId`, no active PTL in M3 project-team data, or Service Bus/M3 processing failure.

## Follow-Up

Align APFS with AEFS and the requirement:

- add `notify.m3.template = "apfs"` to APFS `audited-financial-statements-review.return`;
- consider renaming the M3 type to `APFS_AUDITED_FINANCIAL_STATEMENTS_REVIEW_RESUBMISSION_REQUESTED`;
- add tests for APFS `audited-financial-statements-review.return` notification payload and recipient resolution.

## Fix

On 2026-08-28, APFS was aligned with the requirement:

- `m6-reference/workflow/definition/apfs.json` now declares `notify.m3.template = "apfs"` for `audited-financial-statements-review.return`.
- `sovops-m6-default/src/templates/m3/notification.apfs.json` now uses `APFS_AUDITED_FINANCIAL_STATEMENTS_REVIEW_RESUBMISSION_REQUESTED` for the resubmission notification type.
- `sovops-m6-default/src/__tests__/templates/apfs-notification-config.test.ts` covers both the template type and workflow-definition notification metadata.

The worker unit test was later made self-contained because the `sovops-m6-default` CI checkout does not include sibling repo `m6-reference`. The worker test now guards only the worker-owned APFS M3 template; the APFS workflow definition change remains in the separate `m6-reference` PR.

Related pages: [[M6 APFS Resubmission Monitoring Id]], [[M6 APFS AEFS Resubmission Audit Letter Plan]], [[M6 Project Workflows]].
