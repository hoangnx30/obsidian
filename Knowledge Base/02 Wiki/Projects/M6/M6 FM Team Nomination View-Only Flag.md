---
type: technical-spec
status: pr-open
created: 2026-08-14
updated: 2026-08-14
tags:
  - knowledge-base/project
  - m6/fm-team-nomination
  - m6/feature-flags
---

# M6 FM Team Nomination View-Only Flag

The Angular frontend supports an environment-controlled view-only mode for the FM Team Nomination page.

## Configuration

- Environment property: `enableFmTeamNominationViewOnly`
- Deployment token: `__enable_fm_team_nomination_view_only__`
- Enabled value: the exact string `true`
- Local development default: `false`

Any other value, including an unreplaced deployment token, leaves the existing editable behavior enabled.

## Frontend Behavior

When enabled, `FmTeamNominationService.isViewOnly` is the shared frontend gate. It:

- makes the table fields non-editable through `canEditTeamSetup`;
- keeps the add button visible but disabled;
- keeps delete buttons visible but disabled for rows where deletion would normally apply;
- disables `Nominate` / `Submit Updates` through `canNominateFMTeam`;
- guards add, change, delete, and nominate handlers so direct frontend calls are no-ops.

Search, filters, pagination behavior, and data loading remain available.

Rows imported from M3, already nominated, or locked continue to omit the delete action because deletion is not applicable to those rows, independently of view-only mode.

## Security Boundary

This is a presentation and client-behavior flag, not an authorization control. Backend APIs are unchanged and must enforce permissions separately if server-side protection is later required.

## Delivery

- Azure DevOps PR: [97024](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/97024)
- Source branch: `feature/fm-team-nomination-view-only`
- Target branch: `dev`
- Azure merge evaluation: succeeded

## Code Anchors

- `m6/src/environments/environment.ts`
- `m6/src/environments/environment.development.ts`
- `m6/src/app/features/project/project-detail/fm-team-nomination/fm-team-nomination.component.ts`
- `m6/src/app/features/project/project-detail/fm-team-nomination/fm-team-nomination.service.ts`

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]
