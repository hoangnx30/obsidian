---
type: implementation-note
status: current
created: 2026-08-24
updated: 2026-08-24
tags:
  - m6
  - ucsr
  - angular
  - workflow
---

# M6 UCSR Monitoring Confirm Editability

## Rule

After a UCSR Monitoring user clicks Confirm, the annual monitoring workflow task can become Completed, but the active reporting period must remain editable until its persisted `editableUntil` cutoff.

The UI should still require the project to be `Administration / Active`, the monitoring workflow to be non-cancelled, and the user to have Project Setup update access. It should not require `isCurrentTaskAssignee` once the monitoring lifecycle is completed, because completed workflows may no longer expose an assignable current task after reload.

## Implementation

`UseOfCountrySystemReportingComponent.canEditMonitoring` keeps the active task assignee gate only while the monitoring lifecycle is unfinished. Once `UcsrMonitoringLifecycleService.completed()` is true, editability is governed by the project state, cancellation state, `editableUntil`, and module permission.

Regression coverage lives in `use-of-country-system-reporting.component.spec.ts` with a completed `2027` monitoring instance, no current task, and `isCurrentTaskAssignee` false.

## Related

- [[M6 Country and Reporting Flows]]
- [[M6 UCSR Monitoring Section Gating]]
- [[M6 UCSR Monitoring Due Date Rule]]
