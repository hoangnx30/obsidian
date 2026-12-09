# M6 FA Setup Edit Gating

Azure work item `1475653` reported that [[M6 Project Workflows|Financial Accounting, Reporting and Auditing Setup]] for project `10014866-001` rendered as fully disabled and did not show `Complete Setup` for `?user=DXN`.

## Diagnosis

The edit-state defect was in Angular projection, not in the [[Temporal]] FA setup workflow. `FinancialAccountingSetupComponent.canEdit()` checked `WorkflowService.getLatestInstance()` and disabled the setup table whenever the currently selected project-detail workflow strategy had any unfinished latest instance.

That check was too broad for FA setup because the page already owns a dedicated `FaSetupLifecycleService` for workflow code `fa-reporting-auditing-setup`. An unrelated active project workflow can therefore make the entire FA setup table read-only even when the FA setup lifecycle is neither completed nor locked and the user still has `PROJECT_SETUP.UPDATE` permission.

## Fix

FA setup editability should be gated by:

- explicit host edit mode,
- `PROJECT_SETUP.UPDATE` authorization,
- FA setup lifecycle completion/lock state.

It should not depend on a generic latest workflow instance from `WorkflowService`. The workflow-specific `Complete Setup` button remains gated separately by `FaSetupLifecycleService.canComplete()`, which requires the active `qa-review` setup task and an eligible completion recipient. As of the 2026-10-07 alternate completion change, that recipient may be the direct assignee or an FM Team Member Alternate listed in the persisted task inputs; see [[M6 FA Setup Complete Alternate Eligibility]].

## Implementation

- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.ts`
- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.spec.ts`

Regression coverage keeps FA setup editable when another project workflow is still active, while locked/completed FA setup states still disable editing.

## Deadline Timer Root Cause

A second cause was confirmed from [[Temporal]] for project `10014866-001`: workflow `10014866-001:fa-reporting-auditing-setup:1787381854473` completed on `2026-08-23` after the daily FM setup deadline processor handled overdue spawns. The project header showed Effectivity Date `23-Aug-2026`, so the FA setup E+30 deadline should have been around `22-Sep-2026`, not immediately overdue.

The risky path was `timerProcessFmSetupDeadlines`: overdue spawn rules read `task.from.inputs.initialDueDate`. If an open setup task kept a stale `initialDueDate`, the timer could unlock/escalate/expire the setup before current M3 effectivity was applied.

The backend fix refreshes open FA/UCSR setup source task due dates from current M3 effectivity before calling `processOverdueTaskSpawns`, updating `task.dueDate`, `from.inputs.dueDate`, and `from.inputs.initialDueDate` together. The timer now processes overdue spawns per refreshed workflow instance; if current M3 effectivity cannot be fetched, that instance is skipped instead of using stale persisted setup dates. This keeps definition-driven overdue rules aligned with current effectivity.

