# FA Setup Lock Due Date Drift

[[Financial Accounting, Reporting and Auditing Setup]] can become locked, escalated, or cancelled from stale workflow `initialDueDate` even when the current project Effectivity Date makes the setup deadline appear safely in the future.

## Confirmed Case

Project `10014966-000` displayed Effectivity Date `17-Aug-2026` in REG. The project API confirmed `loan-grant-declared-effective.actualCompletionDate = 2026-08-17`, so the visible FA setup due date should be `2026-09-16`.

The FA setup workflow instance `10014966-000:fa-reporting-auditing-setup:1787045770363` showed:

- `context.inputs.dueDate = 2026-09-16`
- `context.inputs.initialDueDate = 2026-08-01`
- `qa-review.from.inputs.dueDate = 2026-09-16`
- `qa-review.from.inputs.initialDueDate = 2026-08-01`
- Regional Focal unlock due date = `2026-08-06`
- PFFM unlock due date = `2026-08-11`
- workflow status = `Cancelled`

This confirms that the current task due date was refreshed after the effectivity update, but the workflow's original escalation anchor stayed at the stale `initialDueDate`.

## Code Path

- `sovops-m6-default/src/workflows/fm-team-nomination.ts` starts FA setup after FM Team Nomination and passes `getFaSetupDueDate`.
- `sovops-m6-default/src/workflows/fa-reporting-auditing-setup.ts` copies workflow input `dueDate` into both `dueDate` and `initialDueDate` at workflow start.
- `m6-reference/workflow/definition/fa-reporting-auditing-setup.json` triggers overdue unlocks from `task.from.inputs.initialDueDate`.
- `m6-functions/src/services/taskDueDateCacheService.js` recomputes effectivity-based `dueDate` for open tasks when milestones change, but it does not rewrite `initialDueDate`.

## Debug Rule

When FA setup appears locked or cancelled while the displayed Effectivity Date is recent, inspect both current and initial dates:

- project `milestone.loan-grant-declared-effective.actualCompletionDate`
- FA setup instance `context.inputs.dueDate`
- FA setup instance `context.inputs.initialDueDate`
- `qa-review.dueDate`
- `qa-review.from.inputs.dueDate`
- `qa-review.from.inputs.initialDueDate`
- unlock tasks and terminal expiry status

If `dueDate` matches the current effectivity + 30 but `initialDueDate` is older, the overdue processor is using the stale anchor.

## Fix Note

PR `m6-functions#98426` realigns setup source-task `initialDueDate` whenever `taskDueDateCacheService` recomputes an effectivity-based setup due date for FA/UCSR `qa-review` tasks. This covers both tasks where `dueDate` changes and tasks where `dueDate` was already refreshed while `initialDueDate` remained stale.

## Related

- [[UCSR Setup Lock Due Date Drift]]
- [[Temporal Workflows]]
- [[M6 Workflow Architecture]]
