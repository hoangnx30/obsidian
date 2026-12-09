---
type: note
status: implemented
created: 2026-08-17
updated: 2026-08-24
tags:
  - m6
  - ucsr
  - workflow
  - planning
---

# M6 UCSR Agency Selection and Reopen Plan

Azure work item `1468422` asks [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows|UCSR Setup]] and Monitoring to show agencies based on the clarified FMA/FA selected-agency hierarchy and to reopen setup when a new eligible agency is added after setup completion on or before the setup due date.

## Current Finding

The current Angular UCSR path loads base M3 agencies through `M3ApiService.getAgenciesWithBusinessEntities(...)` and overlays FA `natureOfAgency` from `core/agency` records. That means raw M3 agencies can appear even when they were not selected in either [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows|FMA or FA]].

The clarified business direction is that UCSR should now depend on agencies selected in FMA and/or FA. The old broad behavior is being replaced, but FA > Financial Nature marked as private entity remains a prevailing exclusion rule.

## Planned Shape

- Build a tested UCSR agency projection using the FMA/FA hierarchy.
- Show agencies selected in FMA and/or FA as unique values unless FA marks the agency private entity.
- If FA > Financial Nature of the Agency marks an agency private entity, exclude it from UCSR even when selected in FMA.
- Dedupe by agency ID.
- Enrich selected IDs from M3 metadata and FA agency attributes.
- Exclude M3-only agencies from the visible UCSR setup rows.
- Apply the same visible agency scope to UCSR Monitoring and required-field validation surfaces.
- Apply the lifecycle editability matrix: Setup fields are enabled before Administration Active, while Monitoring fields are enabled only at Administration Active.
- Exclude M3 core agency-partner agencies whose endDate is before project effectivity; backend must read these rows through M3 merge API, not direct Cosmos core agency-partner.
- Apply FA private-entity exclusion as an override across the combined selected set.
- Preserve existing `country-system` rows for agencies that are no longer selected; do not delete historical data as a side effect of display filtering.

## Implementation Update

New-agency reopen now keeps the existing Cosmos workflow instance instead of creating a replacement instance. The backend patches the completed UCSR setup instance and source task back to In Progress, clears completion dates, stores a string-only temporalIds history, sets activeTemporalId to the newly started Temporal execution, and starts that Temporal execution with instanceId pointing at the old Cosmos instance. updateTaskResponseV2 signals activeTemporalId when present while preserving workflowInstanceId as the stable Cosmos instance ID for UI/task references. The Temporal definition-driven worker accepts an optional instanceId so a new Temporal execution can hydrate and continue an existing workflow instance.


The backend reopen reconciler in m6-functions loads agency-partner rows through callM3APIM merged POST with the core agency-partner container and project partition. Date comparisons intentionally use plain new Date normalized to the Azure Function runtime day; no Manila-specific date helper is used for the UCSR reopen due-date or agency end-date rule.

Playwright MCP retest found that the Monitoring column was still rendered for Administration Signed because the component checked only project stage. The frontend PR now uses the same Administration Active project-state rule for showing Monitoring fields and enabling Monitoring edits.

Reference test follow-up on 2026-08-21: `m6-reference` commit `264f2c6` changed most UCSR setup field metadata back to always editable. The rule unit test now preserves that contract for `country-system-used`, `planned-extent-of-use`, remarks, future-use fields, and accounting software fields after setup completion, while keeping `country-system:system-used` read-only when `completeSetup` is true. This reconciles the reference rules with the completed-setup test suite.

2026-08-23 live-browser diagnosis for work item `1475760`: project `10014865-000` was already `Administration / Active`, but the new-agency reopen reconciler only gated on the original setup due date. Temporal Cloud confirmed a running reopen execution, `10014865-000:use-of-country-systems-reporting:1787376750846:ucsr-reopen:9c1558fdabe9`, started on 2026-08-23 at 16:11:57 GMT+8 with input pointing back to setup instance `10014865-000:use-of-country-systems-reporting:1787376750846`. The corrected backend rule in [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows|UCSR Setup]] now reads `core:project` and only reopens/notifies when the project is exactly `Processing / Processing`. Administration projects and Processing-stage projects with any non-Processing status skip with `project-not-processing`, so the setup task is not changed back to `In Progress` and `FYA | New Agency Added` is not sent.

Follow-up clarification on 2026-08-23: agencies added while the project is already `Administration / Active` still belong in UCSR Monitoring for the active reporting year, but not in the locked Setup snapshot. The frontend now renders Setup only for rows that already have a persisted setup snapshot, while Monitoring continues to include current eligible agencies. This preserves the final Processing-stage Setup agency list and lets Administration-added agencies receive/edit actual-use monitoring values without reopening UCSR Setup.

## Lifecycle Editability

| Project stage | Project status | UCSR Setup fields | UCSR Monitoring fields |
| --- | --- | --- | --- |
| Processing | Processing | Enabled | Disabled |
| Processing | Submitted for Approval | Enabled | Disabled |
| Processing | Approval | Enabled | Disabled |
| Administration | Signed | Enabled | Disabled |
| Administration | Active | Mostly enabled; `country-system:system-used` locks after setup completion | Enabled |

## Workflow Concerns

The request to change a completed UCSR setup task back to `In Progress` is sensitive because workflow audit trails generally expect completed tasks to remain immutable. A safer implementation should use an explicit reopen/replacement transition that keeps audit history understandable.

Existing UCSR reset helpers can clear setup completion and recreate setup workflows, but they are wired as non-production retest utilities. Production reopen behavior should be implemented as an explicit service or workflow transition, not by calling test endpoints.

The reopen window is on or before Project Effectivity Date + 30 calendar days, so an agency added exactly on the due date should still reopen UCSR. After-due-date new-agency scenarios are out of this implementation and should remain for backlog/roadmap discussion.

When UCSR is reopened, users may edit all agencies, not only the newly added agency rows. The same escalation process should continue to apply after reopen.

Field enablement should follow project stage/status in addition to workflow state. This reduces the earlier Monitoring ambiguity: Monitoring fields are not editable before Administration Active, and Setup fields are not editable once Administration Active is reached.

## Recreated Task Plan

The active spec is saved in `SPEC.md`. The active plan is saved in `tasks/plan.md` with the companion checklist in `tasks/todo.md`. The recreated task slices are:

- Lock the eligibility contract and source fields.
- Implement the selected-agency projection for UCSR Setup.
- Apply the same agency scope and lifecycle editability to Monitoring, rows, and validation.
- Detect newly eligible agencies after completed setup on or before due date.
- Reopen setup safely while preserving due date, escalation, editability, and audit history.
- Send the `FYA | New Agency Added` notification idempotently.
- Add regression tests for agency selection, exact-due-date reopen, after-due-date no-op, and duplicate-run behavior.

## Related Files

- `m6/src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/use-of-country-systems.service.ts`
- `m6/src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/use-of-country-system-reporting.component.ts`
- `m6/src/app/features/project/project-detail/financial-management-assessment/financial-management-assessment.service.ts`
- `m6/src/app/features/project/project-detail/financial-analysis/financial-analysis.service.ts`
- `m6-functions/src/functions/assessment/completeCountrySystemAssessment.js`
- `m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js`
- `m6-reference/workflow/definition/use-of-country-system-reporting.json`
- `sovops-m6-default/src/workflows/use-of-country-systems-reporting.ts`

## Related Notes

- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Planned Extent Default]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Required Fields Panel Scroll]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 FA Setup Due Reminder Notifications]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
