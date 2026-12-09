---
type: diagnosis
status: investigated
created: 2026-11-27
updated: 2026-11-27
tags:
  - m6
  - ucsr
  - authorization
---

# M6 REG 1005785-000 UCSR Missing Setup Workflow

## Finding

The REG UCSR page for project `1005785-000`, opened with `?user=DCP`, disables Setup fields because its workflow API returns no UCSR Setup instance. The release frontend requires an actionable Setup task for non-migrated projects. FM team membership alone does not satisfy that requirement.

This investigation is read-only. No project records, assignments, workflow state, or source files were changed.

## Observed evidence

The authenticated browser displayed `Processing / Processing`. Opening Planning and Budgeting exposed disabled Yes/No radios, Planned Extent of Use, and remarks. The page displayed no last-updated timestamp.

- `DCP` resolves to Deewas Khadka, user `1073cda6-ecb2-410b-8faf-1accfb1680e9`.
- Both M6 `core/fm-team` and M3 team data identify DCP as an active, non-alternate FM team member. M6 also marks the member nominated.
- The loaded M3 project has number `1005785-000`, ID `267beace-adca-433c-b055-966c920ab129`, and no `properties.migrated` flag. Its number does not start with `E-0`.
- The GET for definition `use-of-country-systems-reporting` returns HTTP 200 and `[]`.
- The GET for definition `use-of-country-systems-reporting-monitoring` returns HTTP 200 and `[]`.
- The project `core/country-system` GET returns HTTP 200 and `[]`.
- The project FM Team Nomination instance GET returns HTTP 200 and `[]`.
- A broader workflow GET matching the project code or project ID returns an In Progress Financial Management Assessment instance and a Completed FM Readiness Assessment instance. It returns no UCSR Setup instance. This distinguishes the missing UCSR lifecycle from a total workflow API outage.

## Release code

Frontend `release/prd-26-nov-v1` was inspected at `da0ffc6df` in an isolated worktree. The user's active checkout and uncommitted changes were left untouched.

- `src/app/core/utils/project-utils.ts:114-122` classifies migrated projects using `properties.migrated === true` or an `E-0` number prefix.
- `src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/use-of-country-system-reporting.component.ts:437-450` requires Project Setup Update access, no locked/cancelled lifecycle, and `lifecycle.canComplete()` for non-migrated projects.
- `src/app/features/project/project-detail/fm-setup/fm-setup-lifecycle.service.ts:55-63,116-123` requires a current Setup task in `qa-review` and an eligible assignee before `canComplete()` succeeds.
- The same service at `155-178` maps an empty instance response to a null instance and empty tasks. Consequently, `canComplete()` is false without an instance.
- The component template at `219-235,266-268` passes `canEdit()` to Setup field editability. Planned Extent additionally requires `countrySystemUsed`.
- The component at `601-616` loads existing lifecycles on navigation. It does not create a missing Setup workflow.
- The component at `519-552` can render temporary agency-area rows without persisted country-system records. Visible agency cards do not prove that a Setup workflow exists.

Worker `release/prd-26-nov-v1` was inspected at `4038b29`.

- `src/workflows/fm-team-nomination.ts:170-220,251-280` waits for nomination completion and requires the completion input `fmTeamMemberId` before starting child workflows, including UCSR Setup. It passes the primary FM member to the child input. Child-start failures are logged.

This is the expected startup path, not proof of what happened historically to this project's missing instance. The read APIs do not establish whether nomination or UCSR records were never created, removed, or failed during initialization.

## Executed checks

A throwaway in-memory probe transpiled the actual release `canEdit` initializer and shared lifecycle members. It used the browser's project and empty Setup response.

- With Update permission explicitly granted, the observed missing-instance state yields `canComplete=false`, `canEdit=false`, `locked=false`, and `cancelled=false`.
- An isolated current `qa-review` task assigned to DCP yields `canEdit=true`.
- The same isolated task assigned to another user yields `canEdit=false`.

All three scenario assertions passed. Synthetic cases were local only. No live task was created or reassigned. Browser inspection confirmed the disabled controls visually and through their accessibility state. No build or permanent test suite was run for this read-only investigation.

## Recommendation and boundary

Investigate the project's workflow initialization history and restore or initialize the correct UCSR Setup lifecycle through the supported backend process. Do not bypass `canComplete()`, grant broader roles, change the migrated flag, or invoke destructive test/reset actions as a permission workaround.

Temporal history and deployment-to-source identity were not audited. The release source explains the observed browser state; this investigation does not certify the deployed bundle's exact commit.

## Related notes

- [[M6 Country and Reporting Flows]]
- [[M6 UCSR Agency Selection and Reopen Plan]]
- [[M6 Project Workflows]]
- [[M6 FA Setup Edit Gating]]
