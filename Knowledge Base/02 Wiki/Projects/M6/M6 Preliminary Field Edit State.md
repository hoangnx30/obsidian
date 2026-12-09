---
type: note
status: active
created: 2026-08-22
updated: 2026-08-22
tags:
  - m6
  - frontend
  - ppra
---

# M6 Preliminary Field Edit State

## Summary

On the [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows|PPRA / Preliminary Project FM Risk Assessment]] page, several editable fields can appear locked even after edit permission becomes available. The affected areas include [[Knowledge Base/02 Wiki/Projects/M6/M6 Preliminary Field Edit State|Preliminary FM Risk]] and Input to PCN fields that use local ReactiveForms controls plus the shared edit-button model.

## Root Cause

Some preliminary child components created `FormControl` instances with `disabled: !canEdit()` only once. `canEdit()` depends on async project/workflow/milestone state, so the controls could be constructed while permission was temporarily false and then remain disabled even after `[readonly]` and edit-button state allowed editing.

`InherentProjectAssessmentAccordionComponent` already had the correct pattern: after a control exists, call `disable({ emitEvent: false })` or `enable({ emitEvent: false })` based on the current `canEdit()` value.

## Fix Pattern

Mirror the sibling pattern in any preliminary component that caches controls:

- Create the `FormControl` once and subscribe once.
- Every `getControl*()` call syncs disabled state from current `canEdit()`.
- Use `{ emitEvent: false }` so enabling/disabling controls does not trigger autosave.

Implemented for:

- `project-preliminary/preliminary-fm-risk-accordion`
- `project-preliminary/input-to-pcn-accordion`

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 PPRA Submit Lock Duplicate Project Number]]

## Production Diagnosis 10014862-000

Live browser debugging on `/projects/10014862-000/preliminary?user=NVF` showed all preliminary controls rendered with `disabled=true` and `readonly=true`. Console diagnostics from `PPRAStrategy.canSubmitNewTask()` reported `dueDiligenceLocked: true`, while the visible workflow row was `Not Started` and the header showed Processing/Processing.

The lock came from [[M6 PPRA Submit Lock Duplicate Project Number|DueDiligenceLockService]] querying `reference:project` by `number eq 10014862-000` and taking the first returned record. The durable fix is to query by the current route/core project id when available, falling back to project number only before the id has loaded.
