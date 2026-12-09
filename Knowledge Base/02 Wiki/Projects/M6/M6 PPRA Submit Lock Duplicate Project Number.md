---
type: diagnosis
status: active
created: 2026-08-22
updated: 2026-08-22
tags:
  - m6
  - ppra
  - workflow
  - frontend
---

# M6 PPRA Submit Lock Duplicate Project Number

## Summary

`Submit for Review` on the [[M6 Project Workflows|Preliminary Project FM Risk Assessment]] can be disabled even when required PPRA fields are complete and the current workflow task is assigned to the impersonated FM team member.

The observed cause is duplicate `reference:project` rows with the same project number. `DueDiligenceLockService` queries by `number` and uses the first returned record, which can belong to a different core project id than the page route.

## Evidence

Live production diagnosis for project `E-058169-002` on `2026-08-22`:

- Page route subject/project id: `421547fe-3e66-4287-adb8-6b2b69cf7673`.
- PPRA workflow task `0d1055c7-7830-4d91-a43f-b9db84798a98` is `In Progress`, assigned to `eace0d7f-5979-4c9d-91ef-fe7798ecdfdf`, matching `?user=JKJ`.
- Browser console logged `requiredFieldsFilled: true`, `activeSubmissionsCount: 0`, and `canResubmit: true`.
- The same console state logged `dueDiligenceLocked: true`, so `canSubmitNewTask()` returned false.
- `reference/project?$filter=number eq 'E-058169-002'` returned two rows:
  - `ddbaddd4-cacb-4ef4-95f6-76aff6c52ec9`: `stage:processing`, `status:approved`, `concept-approved.actualCompletionDate=2026-08-13`.
  - `421547fe-3e66-4287-adb8-6b2b69cf7673`: `stage:processing`, `status:processing`, no actual `concept-approved` completion date.

## Mechanism

The PPRA header action is bound as:

```typescript
[disabled]="!canSubmitWorkflow()"
```

`canSubmitWorkflow()` delegates to `PPRAStrategy.canSubmitNewTask()`, which requires:

```typescript
(hasNoSubmissions || canResubmit) &&
requiredFieldsFilled &&
!dueDiligenceLockService.isLocked(CORE_MILESTONE.CONCEPT_APPROVED)
```

`DueDiligenceLockService` loads `reference:project` with only a `number` filter and sets:

```typescript
const record = Array.isArray(response) ? (response[0] ?? null) : response
```

Because the first duplicate row is `status:approved` and has a past `concept-approved.actualCompletionDate`, the service locks PPRA even though the route project id is the second row.

## Fix Direction

Prefer resolving the lock source by the current project id when available, or filter the `reference:project` query by both `number` and the route/core project id. A fallback by number is risky whenever migrated or additional-financing projects share the same number in reference data.

Related pages: [[M6 Project Workflows]], [[M6 Architecture Overview]].
