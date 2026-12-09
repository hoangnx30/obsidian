# M6 Historical Monitoring Automation Policy

## Status

Proposal only as of 2026-09-10. No source code or live data was changed. This refines [[M6 APFS Historical Follow-up Spawn Diagnosis]] and [[M6 APFS AEFS Scheduled Jobs]].

## Business intent

APFS/AEFS workflows started for monitoring years before the fixed migration boundary 2026 exist only to let users enter historical data ad hoc. They should not participate in scheduled operational automation: no overdue follow-up task spawning, reminder campaigns, Regional Focal escalation, or PFFM Director escalation.

User-driven workflow actions and their transactional confirmations are a separate policy decision. The recommended default is to suppress scheduled automation only, preserving workflow behavior needed for data entry.

## Recommended design

Use an explicit workflow policy as the source of truth and enforce it centrally in scheduled jobs:

- Add a small workflow/task input such as `scheduledAutomation: 'enabled' | 'disabled'`, or an equivalent boolean with an unambiguous name.
- Every historical adhoc start path writes `scheduledAutomation: 'disabled'` into the APFS/AEFS workflow input. Definition-driven task creation carries the instance inputs into task `from.inputs`, allowing timer selection to inspect the policy without a separate instance query.
- A shared notification guard, used by both APFS and AEFS notification modules, rejects every scheduled reminder/escalation event when automation is disabled.
- The overdue task-spawn processor uses the same policy before spawning follow-up tasks. Existing `skipOverdueTaskSpawns` can remain as backward-compatible event-level control, but the new policy becomes the higher-level invariant for adhoc workflows.

A suggested interface is conceptually:

```text
shouldRunScheduledMonitoringAutomation({ task, eventName, fiscalYearEnded })
```

It returns a decision plus a reason such as `scheduled-automation-disabled` or `legacy-historical-fallback`, giving callers one shared seam and producing useful operational counters.

## Compatibility for existing historical workflows

Existing workflow instances and tasks do not have the new policy. Use a fixed legacy fallback in the shared guard:

- when the explicit policy is present, obey it;
- when it is absent and `fiscalYearEnded < 2026`, treat the workflow as historical adhoc and suppress scheduled automation;
- do not use the runtime current year as the boundary, because 2026 is the fixed migration boundary and should not silently become historical in 2027.

This fallback can remain permanently for legacy data or be removed after a controlled instance/task backfill. A dry-run report should count affected tasks by workflow type, fiscal year, event, and suppression reason before deployment.

## Why not only add a fiscal-year condition inside each job

A direct `fiscalYearEnded < 2026` check in both APFS and AEFS jobs is a useful emergency defense, but it is a shallow interface duplicated across callers. It does not express why automation is disabled, can miss future scheduled event paths, and cannot distinguish a deliberately normal historical workflow from an adhoc migration workflow.

The hybrid design keeps the user's proposed job guard while making intent explicit: policy first, fixed-year fallback second, one shared enforcement seam.

## Accepted constrained alternative: job-only guard

If changing workflow inputs is operationally difficult, a job-only implementation is viable because the business rule is currently absolute: every APFS/AEFS monitoring year below the fixed 2026 migration boundary is adhoc historical data.

Both APFS and AEFS dedicated notification modules funnel scheduled reminders and escalations through their private `getNotificationDataForTask` path. That path already resolves `fiscalYearEnded` from the linked monitoring record before selecting recipients or sending mail. The smallest implementation is therefore a shared fixed-boundary predicate, evaluated immediately after that lookup and before `sendConfiguredMail`, M3 publishing, or M6 notification persistence.

Recommended behavior:

- valid four-digit `fiscalYearEnded < 2026`: return a historical-suppressed decision and create/send nothing;
- `fiscalYearEnded >= 2026`: retain current behavior;
- missing/invalid year: log and retain current behavior rather than silently suppressing a potentially current workflow;
- use one shared constant/helper in `m6-functions/src/constants/` or `src/utils/`, not separate hardcoded `2026` checks in APFS and AEFS modules.

Because `getNotificationDataForTask` is used by both due-date-anchored and approval-completion-anchored scheduled events, placing the guard there suppresses Documents Upload reminders, follow-up reminders, Regional Focal escalations, and PFFM Director escalations without changing action-driven workflow notifications.

This guard does not by itself prevent overdue follow-up task creation because that uses the separate overdue-task-spawn path. PR 102060 covers new historical starts and the Functions fallback with the existing `skipOverdueTaskSpawns` contract. Existing workflows without that input require either the same fixed-year check in the overdue processor or a cleanup/backfill decision.

## Recommended scope

For `scheduledAutomation: 'disabled'`, suppress:

- APFS/AEFS overdue follow-up task spawning;
- Documents Upload reminders;
- Follow-up reminder offsets;
- Regional Focal escalations;
- PFFM Director escalations;
- generic scheduled due/upcoming/overdue notifications if those jobs can include the historical tasks.

Do not automatically suppress action-driven notifications such as submission, return, approval, or document-processing results unless the business separately chooses a fully silent mode. If complete silence is required, model that as a distinct policy such as `notificationPolicy: 'silent'` rather than overloading scheduled automation.

## Rollout

1. Add shared policy parsing/decision helper and focused unit tests.
2. Apply it to APFS/AEFS dedicated notification services and both Temporal/Functions overdue-spawn paths.
3. Add the policy to all historical start paths, including setup completion, completed-FA backfill, legacy batch, and monitoring-ID utilities.
4. Add fixed pre-2026 fallback coverage for existing instances/tasks.
5. Dry-run against DEV and report candidates/suppression reasons without sending mail or mutating workflow data.
6. Verify one historical and one 2026 workflow through the daily timer test endpoints.

## Related

- [[M6 APFS Historical Follow-up Spawn Diagnosis]]
- [[M6 APFS AEFS Scheduled Jobs]]
- [[M6 FA Monitoring Workflow Start Selection]]
- [[M6 Legacy APFS AEFS Workflow Backfill Utility]]
