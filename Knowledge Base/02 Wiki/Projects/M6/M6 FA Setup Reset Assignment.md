# M6 FA Setup Reset Assignment

## Source inspection — 2026-10-19

`POST /api/fa-setup/reset/test` is handled by `runFaResetTest` in `m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js`.

Both fresh and replacement paths set `initiatedBy` to the current Regional Focal, falling back to the persisted Regional Focal ID. This is the initiator (`from.user`), not the task recipient.

The repository FA definition (`m6-reference/workflow/definition/fa-reporting-auditing-setup.json`, version 15) starts at `qa-review`. That stage has no explicit `to`; its `notify.to` references `from.inputs.fmTeamMemberId`. Worker `resolveStageTasks` uses `stage.to ?? stageNotify.to`, so the initial recipient is the FM team member. `qaId` does not select the initial recipient in this definition.

Before the 2026-11-05 local correction, replacement resets preserved the existing instance primary `fmTeamMemberId`; fresh starts used the latest completed nomination task primary. Only migrated fresh starts without completed nomination looked up the active primary FM member directly. Alternates were already refreshed from current published assignments.

## Why Regional Focal may appear

- The Regional Focal is always the reset initiator.
- A separate `regional-focal-unlock` task is assigned to Regional Focal at initial deadline +1 day; `pffm-director-unlock` supersedes it at +6 days, and terminal expiry is +11 days.
- Reset does not reset the deadline to today +30 days. Ordinary replacement prefers the M3 effectivity milestone +30 days and otherwise uses the persisted original deadline. Therefore a daily deadline job (or manual escalation test) can escalate a newly reset workflow whose deadline is already past.
- Migrated resets omit the deadline. Administration/Active migrated resets also set `internal: true`; this suppresses notifications rather than changing initial assignment.

These are code-level findings. No live environment, specific project instance, persisted task, or deployed Cosmos definition was inspected, so the reported intermittent Regional Focal observation is not yet attributed to one cause. Confirm environment/project, task stage, recipient/to, from.user, initialDueDate, and deployed definition before concluding.

## Validation

The existing Functions timer/reset suite passed: 75 tests. No live workflow was reset and no production source was changed.

## Local correction — 2026-11-05

FA Reset now resolves the current published active nominated primary through `getFMReviewByProjectNumber` on both replacement and fresh-start paths, including projects with completed nomination. Both `fmTeamMemberId` and `qaId` use that current primary; missing historical primary IDs no longer block a reset. Current-primary lookup failures or empty IDs reject reset before terminating/deleting the old lifecycle. No fallback to old primary or QA IDs.

UCSR assignment, Regional Focal behavior, nomination prerequisites, and date rules are unchanged. Focused suite: 85/85 pass; full Functions suite: 239 passed suites, 2,855 passed tests, 18 existing skips. Local HTTP smoke used the registered reset handler and real FM team resolver against in-memory Cosmos/Temporal adapters; replacement chose SZM over stale BTI, a later fresh start picked a newly published primary over old nomination, and missing primary retained the original workflow with HTTP400. No deployment or live reset. See [[M6 E-049450-015 FA Setup Stale Assignment]].


## Related

[[M6 FA Setup Reset Alternate Resolution]]
[[M6 Migrated FA Setup Reset Concerns]]
[[M6 FA Setup Overdue Spawn Timeline Diagnosis]]
[[M6 FM Setup Test Controls]]
