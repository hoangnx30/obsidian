# PPRA FMA FA Decline Action Visibility

## Summary

The [[Project Workflows]] PPRA, FMA, and FA review flows must show the `Decline` action to both the [[FM Review Manager]] and the assigned [[FM QA Reviewer]] when the review task exposes a decline-capable action set. The UI must not rely only on display status labels because a second submission after an FM Reviewer reassign can auto-assign the QA Reviewer while the row status is still `Not Started`.

## Implementation Notes

- The `project-preliminary-risk`, `financial-management-assessment`, and `financial-analysis` workflow definitions allow `decline` when the task status is `Not Started`, `For QA Review`, or `Reassigned`.
- Existing tasks may have persisted actions before this definition change, so the Angular project-detail workflow strategy adds a `Decline` action for review rows that already expose `Accept` but are missing `Decline`.
- `review-progress-gating` authorizes `Decline` for either the workflow reviewer or the FM Review Manager, independent of status label.
- The legacy Functions task-response validator permits definition actions whose current condition evaluates to true, avoiding stale persisted action snapshots rejecting the action.

## Related

- [[Project Workflows]]
- [[Temporal Workflow Patterns]]
