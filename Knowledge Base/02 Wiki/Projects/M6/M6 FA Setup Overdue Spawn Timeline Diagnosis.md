# M6 FA Setup Overdue Spawn Timeline Diagnosis

## Summary

The REG Temporal workflow `1005248-000:fa-reporting-auditing-setup:1784613484130` showed many `processOverdueTaskSpawn` entries in Temporal Cloud, but the inspected execution was completed rather than stuck.

Live Temporal Cloud facts from September 18, 2026:

- Namespace: `sovops-m6-reg.hbbat`
- Workflow type: `faReportingAuditingSetup`
- Run ID: `019f8340-b89c-78f1-abe9-49254e6bf866`
- Status: Completed
- Start: July 21, 2026 12:58:04 GMT+7
- End: September 16, 2026 07:05:22 GMT+7
- Event History: 1,141 events
- Pending Activities: 0
- Billable Actions estimate: 232

## Interpretation

Repeated timeline entries can be expected because the daily FM setup deadline timer sends `processOverdueTaskSpawn` signals while the workflow remains active and eligible for deadline checks. The fix to validate is not "no signal ever appears again"; it is that repeated signals become idempotent and do not create duplicate unlock tasks or resend notifications once the spawn was already processed.

The current worker guard in [[M6 Project Workflows]] checks existing tasks by stage before creating spawned tasks. If the target unlock stage already exists, no new task is created and repeated processing returns `already-processed`.

The Functions timer still signals Temporal instances before the worker evaluates whether the spawn is already processed. Therefore a later `processOverdueTaskSpawn` event in Temporal history is not, by itself, evidence of a duplicate-spawn regression. The regression evidence would be a new duplicated task/notification/mail after that signal, or a worker result showing a persisted change instead of a no-op/`already-processed`.

## Cost Reduction Change

On September 18, 2026, the Functions overdue-spawn service was updated so Temporal instances are preflighted before signaling:

- The trigger date must resolve from the configured `trigger.source`; missing due dates are skipped before any Temporal client is opened.
- The resolved trigger date must fall within the current UTC calendar-day window, not merely be older than or equal to today.
- Reset rules are also limited to their own one-day threshold window so later lifecycle resets can still run on the intended day without reopening old spawn windows.
- If the preflight returns `changed: false`, the service does not call `signalWorkflow` or `executeWorkflowUpdate`.

The broad active-instance query remains the first lookup because trigger dates can live on workflow tasks or external context records rather than the instance document. The one-day filter is applied before Temporal signaling, which is the cost-sensitive boundary.

## Fix Date

The generic duplicate-spawn guard was introduced with the overdue-spawn engine:

- Worker commit: `7a682916` (`feat(workflow): support APFS AEFS follow-up tasks`), authored June 25, 2026 and committed June 26, 2026 02:09 GMT+7.
- REG deployment tag containing that commit: `reg.369166-20260626-01`, tagged June 25, 2026 19:13 UTC, which is June 26, 2026 02:13 GMT+7.

Later FA/UCSR/Project Covenants changes extended lifecycle behavior, due dates, retirement, and notifications, but the "do not create the spawned task again if the stage already exists" guard was already present in the generic engine from that June 26 REG deployment.

## Code Evidence

- `sovops-m6-default/src/workflows/definition-driven.ts` registers `processOverdueTaskSpawn` and `processOverdueTaskSpawnUpdate` for definition-driven workflows such as FA setup.
- `sovops-m6-default/src/services/workflow-service.ts` loads existing tasks by stage, skips creation when the target spawned stage already exists, and returns `already-processed` when there is nothing left to persist.
- `m6-reference/workflow/definition/fa-reporting-auditing-setup.json` defines two overdue spawns:
  - `fa-setup-regional-focal-unlock` at initial due date + 1 day.
  - `fa-setup-pffm-unlock` at initial due date + 6 days, retiring the Regional Focal unlock task when escalation advances.

## Cross-Workflow Evidence

The same engine applies to every definition with `overdueTaskSpawns`, not only FA setup. Current reference definitions using the mechanism include:

- `apfs`
- `aefs`
- `fa-reporting-auditing-setup`
- `use-of-country-systems-reporting`
- `project-covenants-unlock`
- `fc`
- `fmc`

Focused tests cover repeated processing and `already-processed` behavior across multiple workflow families:

- AEFS follow-up retry does not duplicate spawned tasks and does not upsert records again.
- UCSR RF unlock retry returns `already-processed` and does not upsert/patch again.
- UCSR PFFM retry returns `already-processed` after the PFFM stage exists.
- Project Covenants RF-to-PFFM escalation uses the same retire/spawn mechanism.
- FA RF/PFFM notification retry creates no duplicate task, app notification, SignalR payload, or email.

## Validation

Focused validation passed on September 18, 2026:

- `m6-functions`: `npm test -- --runInBand __test__/services/workflow/overdueTaskSpawnService.test.js __test__/functions/timerProcessFmSetupDeadlines.test.js`
  - 2 suites passed, 78 tests passed after the one-day preflight change.
- `sovops-m6-default`: `npm test -- --runInBand src/__tests__/services/workflow-service.test.ts`
  - 1 suite passed, 55 tests passed.

Related assertions cover FA RF/PFFM escalation timing, Temporal update routing, and retry idempotency with no duplicate task, SignalR, or mail emission on retry.

## Related

- [[M6 FA UCSR Setup Lapse Due Date Guard]]
- [[M6 FM Setup Deadline Timer Performance Diagnosis]]
- [[M6 Project Workflows]]
