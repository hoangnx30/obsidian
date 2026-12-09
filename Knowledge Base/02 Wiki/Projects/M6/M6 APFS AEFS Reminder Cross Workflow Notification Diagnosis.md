# M6 APFS AEFS Reminder Cross Workflow Notification Diagnosis

## Summary

APFS/AEFS scheduled reminder jobs can create APFS/AEFS-looking notifications from FMC/FC tasks when their reminder task query matches the shared workflow stage `documents-upload` and due-date window without constraining the workflow code or requiring the APFS/AEFS monitoring id.

The visible symptom is a notification whose title and preview text say APFS or AEFS, but whose `workflowCode`, `workflowInstanceId`, `meta.definition`, and routing type point to [[M6 Project Workflows|FMC/FC monitoring]].

## Source Pattern

The APFS and AEFS reminder services build reminder queries from:

- `stage`
- task status
- `from.inputs.dueDate`
- optional `apfsMonitoringId` or `aefsMonitoringId`

When the scheduled job runs without a specific monitoring id, the query can select unrelated tasks that also use `documents-upload`, including FMC and FC monitoring tasks. The notification builder then renders the APFS/AEFS template selected by the scheduled event, while copying `workflowCode`, `workflowInstanceId`, `from.inputs`, `meta.subject`, and `meta.definition` from the matched task.

## Evidence

- `m6-functions/src/services/aefs/aefsNotificationService.js` uses AEFS config event `followUpLetterReminder2Months1Week`, but its reminder query does not filter to `context.definition.code = 'aefs'` and does not require `from.inputs.aefsMonitoringId` unless an id is passed.
- `m6-functions/src/services/apfs/apfsNotificationService.js` follows the same pattern for APFS.
- `m6-reference/workflow/definition/fmc.json` defines `documents-upload` with `from.inputs.submissionDueDate`, `from.inputs.dueDate`, and `from.inputs.fmcPapId`, so FMC tasks can satisfy the generic APFS/AEFS reminder query window.
- The Angular notification deserializer routes by persisted `workflowCode`; therefore a cross-matched notification with `workflowCode: fmc` opens the FMC notification type/link even if the text says AEFS.

## Recommended Fix

Filter APFS/AEFS scheduled reminder task queries by the owning workflow code and monitoring-id field:

- APFS reminders should require `context.definition.code = 'apfs'` or equivalent workflow-code field and `from.inputs.apfsMonitoringId` to be defined.
- AEFS reminders should require `context.definition.code = 'aefs'` or equivalent workflow-code field and `from.inputs.aefsMonitoringId` to be defined.
- Add regression tests with an FMC/FC `documents-upload` task in the same due-date window and assert no APFS/AEFS notification is created for it.

## 2026-09-24 Local Fix

`m6-functions` now constrains APFS and AEFS scheduled reminder, completed-source, and target-task queries by workflow code and the matching monitoring-id field. Focused Jest coverage asserts the generated APFS/AEFS follow-up reminder queries include those guards even when the scheduled job runs without a specific monitoring id.

## Related

- [[M6 APFS AEFS Scheduled Jobs]]
- [[M6 APFS AEFS Follow-up Notification Dedupe]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 Project Workflows]]
