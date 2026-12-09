# M6 UCSR Monitoring Due Date Rule

UCSR Monitoring uses different due-date rules depending on how the monitoring workflow is created.

## Rule

- The first UCSR Monitoring workflow, triggered immediately after completed [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows|UCSR Setup]] for an Administration project, is due on December 31 of the current calendar year.
- Scheduled annual UCSR Monitoring workflows remain due on April 30 of the monitoring year.
- The editable window remains December 31 for both first and annual monitoring periods.

## Implementation

The backend split lives in `m6-functions/src/services/workflow/ucsrMonitoringWorkflowService.js`.

- `getFirstMonitoringPeriod()` is used by `startUcsrMonitoringIfEligible()` after setup completion and builds a current-year period with December 31 as `dueDate`.
- `getMonitoringPeriod(year)` is used by scheduled annual creation and rollover paths, preserving April 30 as `dueDate`.

Focused coverage lives in `m6-functions/__test__/services/workflow/ucsrMonitoringWorkflowService.test.js`, with timer-path coverage in `m6-functions/__test__/functions/timerProcessFmSetupDeadlines.test.js`.

## REG Diagnosis Update

Project 10014973-000 showed why a first-year UCSR Monitoring workflow can still display April 30 after the December 31 rule exists in code. The daily FM setup deadline job calls ensureUcsrAnnualMonitoringForCurrentYear(), which creates current-year Administration/Active monitoring through the annual path and therefore uses getMonitoringPeriod(year) with April 30. If that annual creation starts project:use-of-country-systems-reporting-monitoring:year before the setup-completion trigger calls startUcsrMonitoringIfEligible(), the later first-run path hits Temporal REJECT_DUPLICATE / already-started and does not patch the existing task due date to December 31.

The practical distinction is: December 31 applies when setup completion is the creator of the current-year monitoring workflow; April 30 applies to succeeding annual monitoring years. Browser/Temporal verification for project `10014973-000` showed the live `2026` Monitoring workflow was started by the UCSR Setup parent workflow on August 21, 2026, not directly by the Functions annual backfill. The direct defect was therefore in the worker-side first-monitoring context: `getFirstUcsrMonitoringContext` reused the annual April 30 period. The worker now returns a current-year December 31 period for setup-completion first monitoring, while the Functions guard also protects the daily backfill from creating a first workflow with April 30. Existing already-created workflow/task records still need explicit data correction; redeploying the guard alone will not mutate an already-started workflow.

## Related Pages

- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Monitoring Storage Metadata]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Agency Selection and Reopen Plan]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
