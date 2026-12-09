---
type: synthesis
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/project
  - m6/workflows
---

# M6 Project Workflows

The project-detail area in `m6/` is the largest workflow surface in the workspace. It combines workflow state, reviewer/preparer semantics, document upload, resubmission, monitoring pages, and several project-specific business processes.

## Workflow Families

- PPRA / project preliminary risk
- FMA / financial management assessment
- FA / financial analysis
- FM readiness
- FM setup, including reporting/auditing, covenants, and monitoring pages
- APFS and AEFS monitoring and review flows
- FM reassessment
- FM team nomination and follow-on workflow creation

These families are not implemented uniformly. Some use the shared project-detail facade and strategy pattern; others use dedicated services and monitoring components.

## Shared Semantics

- Workflow rows are reconstructed from instance and task trails, not only current status.
- Preparer and reviewer can come from task inputs, trail history, or reassignment history.
- Returned tasks may reuse previous data rather than starting a new workflow instance.
- `Not Started` tasks often represent pre-created work to update rather than replace.
- Task action dialogs may submit a task response or start a new workflow depending on state.

## Frontend Anchors

- `m6/src/app/features/project/project-detail/project-preliminary/`
- `m6/src/app/features/project/project-detail/financial-management-assessment/`
- `m6/src/app/features/project/project-detail/financial-analysis/`
- `m6/src/app/features/project/project-detail/apfs/`
- `m6/src/app/features/project/project-detail/aefs/`
- `m6/src/app/features/project/project-detail/fm-setup/`
- `m6/src/app/features/project/project-detail/fm-team-nomination/`
- `m6/src/app/features/project/project-detail/fm-reassessment/`

## Backend and Temporal Anchors

`m6-functions/src/functions/workflow/` contains workflow APIs including create, start, get, update, task get, and task response operations.

`sovops-m6-default/src/workflows/` contains durable workflow definitions for project preliminary risk, financial management assessment, financial analysis, APFS, AEFS, FM team nomination, UCSR, UCSR monitoring, and FM reassessment.

## Change Risks

- Navigation and page state can determine workflow code selection.
- APFS and AEFS are sensitive to stale task state, SignalR refreshes, review dialogs, and document upload behavior.
- Workflow tests should cover mapping, routing, task ownership, state transitions, and resubmission behavior rather than rendering alone.

## Evidence

- `openwiki/domains/project-workflows.md`
- `openwiki/architecture/overview.md`

## Related

- [[M6 Sovereign Operations Management]]
- [[M6 Architecture Overview]]
- [[M6 Country and Reporting Flows]]
- [[M6 Operations and Testing]]
