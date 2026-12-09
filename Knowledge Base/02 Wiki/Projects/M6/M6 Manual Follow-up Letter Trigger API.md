# M6 Manual Follow-up Letter Trigger API

## Purpose

DEV exposes two different follow-up-letter operations for [[M6 APFS AEFS Scheduled Jobs|APFS/AEFS]]:

- The activity endpoint signals an existing Temporal workflow to generate a DOCX, upload it to SharePoint, update the monitoring record's `followUpLetterUrl`, and notify the M6 client.
- The anonymous overdue test endpoint creates or activates the `follow-up-letter-review` workflow task when the monitoring submission is eligible and overdue.

These operations are not interchangeable.

## Generate and upload a letter

Use one of these function-key-protected endpoints:

- `POST /api/apfs/activity/start/{projectNumber}` with `apfsMonitoringId`, `letterType: apfs-follow-up-letter`, and the document-generation `requestBody`.
- `POST /api/aefs/activity/start/{projectNumber}` with `aefsMonitoringId`, `letterType: aefs-follow-up-letter`, and the document-generation `requestBody`.

The project number alone is insufficient because each project may have multiple monitoring records by type, agency, and fiscal year. The request must identify the intended monitoring row. The Functions handler returns `success: true` after attempting the Temporal signal, but logs Temporal signal failure as non-critical; therefore the response alone does not prove that the document was generated. Verify `followUpLetterUrl` on the monitoring record or the worker logs.

## Create the overdue follow-up task

Use the non-production anonymous test endpoints:

- `POST /api/apfs/follow-up/activate-overdue/test`
- `POST /api/aefs/follow-up/activate-overdue/test`

Narrow the request with the type-specific monitoring id and preferably `workflowInstanceId`. Omitting the instance id makes the processor scan every unfinished workflow instance of that type, so it should not be used for a one-project manual operation.

The linked Documents Upload task must be `In Progress`, its display status must also be `In Progress`, document upload must not be completed, and the monitoring due date plus one day must be reached. `mockedTodayDate` can be supplied in DEV to evaluate the rule against a controlled date.

## Source anchors

- `m6-functions/src/functions/apfs/apfsActivity.js`
- `m6-functions/src/functions/aefs/aefsActivity.js`
- `m6-functions/src/functions/job/timerSendApfsNotification.js`
- `m6-functions/src/functions/aefs/timerSendAefsNotification.js`
- `m6-functions/src/services/workflow/overdueTaskSpawnService.js`
- `m6-reference/workflow/definition/apfs.json`
- `m6-reference/workflow/definition/aefs.json`

## Related

- [[M6 APFS Historical Follow-up Spawn Diagnosis]]
- [[M6 APFS AEFS Follow-up Notification Dedupe]]
- [[M6 Project Workflows]]
