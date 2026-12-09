# M6 APFS AEFS Scheduled Jobs

## Source inventory — 2026-09-04

This inventory reflects timer registrations in local m6-functions source, not verified deployed execution or enabled status. Times are schedule clock times; deployment timezone settings were not verified.

| Timer | Schedule | Behavior |
| --- | --- | --- |
| timerSendApfsNotification | Daily 00:01 | APFS reminder-letter review, documents-upload and follow-up reminders; Regional Focal/PFFM Director escalations; finally activates overdue APFS follow-up task spawns. |
| timerSendAefsNotification | Daily 00:01 | AEFS documents-upload and follow-up reminders, escalation; finally activates overdue AEFS follow-up task spawns. |
| dailyNotification | Daily 00:15 | Generic in-app FYA reminders for active tasks due today, including eligible APFS/AEFS tasks. |
| dailyUpcomingDueNotification | Daily 00:20 | Generic active-task reminders from seven to one day before due date. |
| dailyOverdueNotification | Daily 00:25 | Generic overdue reminders; selected APFS/AEFS stages are excluded because they have dedicated escalation. |
| timerSyncFmPprAnalytics | Every 12 hours, 00:00 and 12:00 | Reads APFS/AEFS monitoring/review data for FM PPR analytics. |
| timerStartApfsAefsWorkflowsForNewYear | January 1, 00:00 annually | Starts eligible workflows for existing monitoring records for the year; separate from generation of annual monitoring records on FA completion. |

The dedicated notification timer handlers currently comment out sendFmTaskDueReminders. Their final follow-up calls delegate to processOverdueTaskSpawns with apfs-follow-up/aefs-follow-up spawn codes. These create/activate follow-up task behavior, not the annual monitoring-generation loop.

## PFFM Director escalation matrix - 2026-09-10

Both APFS and AEFS Director escalation families run inside their daily 00:01 timer. These are notification/email escalations to the `pffm-director` role; they do not reassign the underlying workflow task or create a Director approval task.

### APFS

| Event | Anchor | Runs when |
| --- | --- | --- |
| Document Upload Pending | `documents-upload.from.inputs.dueDate` | The Documents Upload task is still Not Started/In Progress exactly one calendar month after its due date. |
| Reminder Letter Sent to EA/IA Not Yet Sent | `reminder-letter-review.completedDate` | Reminder Letter Review completed exactly one calendar month ago and the matching `send-reminder-letter` task for the same workflow instance and APFS monitoring id remains Not Started/In Progress. |
| Follow-up Letter Sent to EA/IA Not Yet Sent | `follow-up-letter-review.completedDate` | Follow-up Letter Review completed exactly one calendar month ago and matching `follow-up-letter-sent-ea-ia` remains Not Started/In Progress. |
| Acceptance/Rejection Letter Sent to EA/IA Not Yet Sent | `audit-letter-review.completedDate` | Audit Letter Review completed exactly one calendar month ago and matching `send-audit-letter` remains Not Started/In Progress. |
| Response Letter Sent to EA/IA Not Yet Sent | `response-letter-review.completedDate` | Response Letter Review completed exactly one calendar month ago and matching `response-letter-sent-ea-ia` remains Not Started/In Progress. |

### AEFS

| Event | Anchor | Runs when |
| --- | --- | --- |
| Document Upload Pending | `documents-upload.from.inputs.dueDate` | The Documents Upload task is still Not Started/In Progress exactly one calendar month after its due date. |
| Follow-up Letter Sent to EA/IA Not Yet Sent | `follow-up-letter-review.completedDate` | Follow-up Letter Review completed exactly one calendar month ago and matching `follow-up-letter-sent-ea-ia` remains Not Started/In Progress. |
| Acceptance/Rejection Letter Sent to EA/IA Not Yet Sent | `audit-letter-review.completedDate` | Audit Letter Review completed exactly one calendar month ago and matching `send-audit-letter` remains Not Started/In Progress. |

APFS additionally has Reminder Letter and deferment Response Letter phases; AEFS does not register those two Director escalation events.

### Shared execution details

- Regional Focal escalation for each corresponding event runs at exactly three weeks; the PFFM Director event follows at exactly one month.
- The date calculation subtracts one calendar month from the timer's current day and queries a single start-of-day/end-of-day window. If the scheduled run for that exact day is missed, later daily runs do not catch up automatically.
- Approval-anchored events require the source review task to be `Completed` in that exact window and the matching target sent/proof task to be `Not Started` or `In Progress` for the same workflow instance and monitoring id.
- Configured delivery is M6 notification, M3 notification, and email. M6 notification dedupe uses monitoring id, target task stage, recipient, and event name. Mail is sent before the M6 duplicate check, so rerunning the same event manually on the matching date can resend email even when M6 persistence is deduped.
- Recipient resolution prefers `pffmDirectorId`, then `fmDirectorId`, then the PFFM Director resolved from the project's reference country. Current M6 recipient resolution can fall back to the config's `to` expression (the task preparer) if no Director is resolved, while the Director email resolution logs the missing recipient and sends no Director email.
- The AEFS config text for Document Upload currently says “1 month after PTL approved the AEFS Follow-up letter review”, but executable service code anchors this event to the Documents Upload due date. Treat the service code as authoritative.

## Historical workflow bulk-mail risk - 2026-09-10

Starting many historical APFS/AEFS workflows does not by itself send all overdue reminder and Director escalation emails. The current start stages have no effective stage-level mail notification: APFS Documents Upload has no stage notify, APFS Reminder Letter Review has an empty notify array, and AEFS Documents Upload has no stage notify.

Scheduled reminders and escalations also do not catch up every date in the past. They select a single exact-day window derived from the current timer date. A historical task whose due/completion anchor is older than the requested offset is not selected merely because it is overdue.

Bulk email remains possible in narrower cases:

- many monitoring rows share a due date that matches one of today's exact reminder/escalation offsets;
- many review tasks are completed together, causing their three-week Regional Focal and one-month PFFM Director anchors to align later;
- the same scheduled event is manually rerun on its matching day, because configured mail is sent before the M6 persisted-notification duplicate check;
- historical workflows are started without the `skipOverdueTaskSpawns` protection, allowing the overdue processor to create many follow-up tasks. The follow-up stage itself currently has no stage-level notify, but those new active tasks can participate in later workflow and notification processing.

With the suppression added in [[M6 APFS Historical Follow-up Spawn Diagnosis]], historical starts through the normal ID utility and legacy batch carry the type-specific follow-up skip, and the Functions fallback honors it. Existing historical workflows or already-created follow-up tasks are not retroactively repaired by that change.

## Source anchors

- m6-functions/src/functions/job/timerSendApfsNotification.js
- m6-functions/src/functions/aefs/timerSendAefsNotification.js
- m6-functions/src/functions/job/daily-notification.js
- m6-functions/src/functions/job/timerSyncFmPprAnalytics.js
- m6-functions/src/functions/job/timerStartApfsAefsWorkflowsForNewYear.js
- m6-functions/src/services/workflow/apfsAefsNewYearWorkflowService.js

## Related

- [[M6 FA Monitoring Duplicate Year Diagnosis]]
- [[M6 APFS AEFS Follow-up Notification Dedupe]]
- [[M6 Project Workflows]]
