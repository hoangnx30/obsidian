---
type: fix-note
status: active
created: 2026-08-27
updated: 2026-08-28
tags:
  - m6
  - m6-functions
  - sovops-m6-default
  - notifications
  - fm-setup
  - ucsr
---

# M6 FA UCSR Setup Lapse Due Date Guard

FA Setup and UCSR Setup 30-day/35-day lapse escalation notifications must not be sent when the setup source task has no due date.

## Rule

For [[M6 FA Setup Due Reminder Notifications|FA setup]] and [[M6 Country and Reporting Flows|UCSR setup]], the escalation source is the setup source task's due date snapshot, normally `from.inputs.initialDueDate`, falling back to `task.dueDate` or `from.inputs.dueDate` only for older data.

If no positive due date can be resolved, skip the lapse escalation and do not create unlock tasks, app notifications, SignalR notifications, or mail.

## Implementation Notes

- `m6-functions/src/services/workflow/financialAccountingSetupEscalationService.js` now checks the active source task due date before signalling the legacy FA escalation workflow.
- `m6-functions/src/services/workflow/overdueTaskSpawnService.js` and `sovops-m6-default/src/services/workflow-service.ts` already treat a missing trigger source as `not-due`; regression tests now cover the no-mail/no-task behavior.
- `timerProcessFmSetupDeadlines.js` calls definition-driven overdue spawns directly; those spawns resolve `task.from.inputs.initialDueDate` and return `not-due` when it is absent.
- Manual test/retest helpers can derive a fallback due date from M3/reference milestones for simulation, but UCSR test endpoints return `no-due-date` when no persisted or derivable date exists.
- `taskDueDateCacheService.js` may backfill open setup task due dates from effectivity milestones, but it skips null computed due dates instead of writing a synthetic value.
