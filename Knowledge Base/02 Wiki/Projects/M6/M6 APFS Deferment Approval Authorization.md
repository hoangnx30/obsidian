---
type: synthesis
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/projects
  - m6
  - apfs
  - workflow
  - authorization
---

# M6 APFS Deferment Approval Authorization

## Finding

On APFS monitoring item `66165988-5655-4abb-862c-b5d5704315eb`, the current task is `Deferment Request Approval`, its display status is `Submitted`, and its reviewer is Maria Joao P. Kaizeler (`MJK`). When impersonating `MJK`, neither `Return` nor `Approve` is rendered.

The workflow definition is correct for this state: both actions exist for a Submitted task and carry `assigneeRoles: ["fm-director"]`. The Angular template passes those roles to `canAccessAsync`, which removes the button when authorization returns false.

`AuthService.isFMDirector()` currently defines an FM Director as a reference user whose immutable ID matches, division is exactly `PFFM`, and title/job title is exactly `DIRECTOR`. The reference-user record for `MJK` has division `PFFM` but title `Principal Financial Management Specialist`, so the role check returns false even though the workflow task is assigned to `MJK` as its PFFM Director.

## Architectural Implication

PFFM Director is a configured workflow responsibility, not a reliable HR job-title predicate. The authoritative identity is the resolved `pffmDirectorId` used to assign the task (derived from project country or primary region reference data). UI authorization for a director-owned task should align with that configured assignment rather than require the assignee's directory title to equal `DIRECTOR`.

This is an Angular authorization-projection defect, not a Temporal stage-transition defect. Changing the APFS stage or manually advancing the workflow would bypass the symptom without correcting the authorization model.

## Regression Gap

There is no focused `AuthService` regression test covering a configured PFFM Director whose HR title is not literally `DIRECTOR`. A fix should cover impersonation and verify that the assigned director sees `Return` and `Approve`, while an unrelated user does not.

## Evidence

- Browser reproduction on 13 August 2026 showed the Submitted task and no workflow action buttons.
- `m6-reference/workflow/definition/apfs.json` defines `Return` and `Approve` for Submitted deferment approval with `fm-director` authorization.
- `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.html` gates task actions through `canAccessAsync`.
- `m6/src/app/core/services/auth.service.ts` derives `fm-director` from an exact `PFFM` + `DIRECTOR` user-record match.
- `m6-functions/scripts/data.json` records `MJK` as `Principal Financial Management Specialist` in `PFFM`.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 APFS Task Actor Mapping]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]]
