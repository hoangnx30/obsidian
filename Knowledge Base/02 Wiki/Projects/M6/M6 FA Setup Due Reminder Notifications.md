---
type: fix-note
status: active
created: 2026-08-16
updated: 2026-08-16
tags:
  - m6
  - m6-functions
  - notifications
  - fm-setup
---

# M6 FA Setup Due Reminder Notifications

Azure work item `1468431` reported that after Financial Accounting, Reporting and Auditing setup is unlocked, FM Team Members can receive misleading due-soon notifications such as `FYA | Qa Review Due Soon`.

## Rule

For [[M6 Project Workflows|FM setup]] workflow due reminders, notification copy should be setup-workflow oriented, not stage oriented:

- Title: `FYA | Financial Accounting, Reporting and Auditing Setup Due Soon`
- Due-soon body: `Financial Accounting, Reporting and Auditing Setup is due in x calendar days. Please review and complete it on time.`
- Due-today body: `Financial Accounting, Reporting and Auditing Setup is due today. Please complete it before the end of the day.`

The `x calendar days` value should match the inclusive calendar-day countdown shown by the Angular setup page. A task due tomorrow should display `2 calendar days`, not `1 days`.

## Implementation

The backend reminder path is `m6-functions/src/services/workflow/fmTaskDueReminderService.js`, called by `m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js` for `fa-reporting-auditing-setup` and UCSR setup workflows.

APFS and AEFS reminders remain stage-oriented because their task reminders name operational stages such as audit letter review.
