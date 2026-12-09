# UCSR Setup Lock Due Date Drift

## Summary

UCSR Setup locking is controlled by workflow task state, not by the visible project effectivity date field in the Angular page. The page becomes locked when the active workflow instance has a current unlock task at `regional-focal-unlock` or `pffm-director-unlock`.

## Key Flow

- [[Use of Country System Reporting]] starts its setup workflow with `dueDate` and `initialDueDate` copied from the workflow input.
- The expected setup deadline is effectivity + 30 days.
- The overdue processor uses `task.from.inputs.initialDueDate` as the trigger source:
  - Regional Focal unlock: `initialDueDate + 1 day`
  - PFFM unlock: `initialDueDate + 6 days`
- The Functions due date cache can patch open tasks when the M3 effectivity milestone changes, but it patches `task.dueDate` and `task.from.inputs.dueDate`, not `task.from.inputs.initialDueDate`.

## Debug Implication

If the UI is locked while the currently displayed effectivity date is recent enough that effectivity + 30 is still in the future, inspect the workflow task document. A stale or wrong `from.inputs.initialDueDate` can cause the daily processor to create an unlock task even though the visible/current effectivity date no longer supports that lock.

## Confirmation Query Targets

Check the active `use-of-country-systems-reporting` workflow instance and its tasks for the project:

- `instance.currentTasks`
- `qa-review` task `dueDate`
- `qa-review` task `from.inputs.dueDate`
- `qa-review` task `from.inputs.initialDueDate`
- any current `regional-focal-unlock` or `pffm-director-unlock` task

## Related

- [[M6 Workflow Architecture]]
- [[Temporal Workflows]]
- [[Use of Country System Reporting]]
