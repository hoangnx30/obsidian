---
type: note
status: active
created: 2026-08-23
updated: 2026-08-23
tags:
  - m6
  - workflows
  - fa-setup
---

# M6 FA Setup Actual Start Date

[[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows|M6 Project Workflows]] include [[Knowledge Base/02 Wiki/Projects/M6/M6 FA Setup Monitoring Tab Gating|Financial Accounting, Reporting and Auditing Setup]] under workflow code `fa-reporting-auditing-setup`.

## Finding

FA setup starts at `qa-review` with workflow status `Not Started` in `m6-reference/workflow/definition/fa-reporting-auditing-setup.json`. `WorkflowService.startWorkflow` only sets instance `actualStartDate` during initial creation when the starting stage status is `In Progress`.

The shared FM setup lifecycle can move the active setup task from `Not Started` to `In Progress`. FA setup includes a status-only action shape such as `in-progress: { status: 'In Progress' }`, so the workflow instance must set `actualStartDate` based on the resulting status, not only on an action literally named `start` and not during the later completion path.

## Implementation Note

`sovops-m6-default/src/services/workflow-service.ts` sets instance `actualStartDate` when a status-only task response moves the workflow state to an actual-start status such as `In Progress`, preserving existing behavior for explicit `start` actions while covering FA setup's `in-progress` action.

A regression test in `sovops-m6-default/src/__tests__/services/workflow-service.test.ts` models `fa-reporting-auditing-setup` moving from `Not Started` to `In Progress` and expects the instance patch to include `/actualStartDate`.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 FA Setup Due Reminder Notifications]]
- [[Knowledge Base/02 Wiki/Projects/M6/Workflows/FA Setup Lock Due Date Drift]]
