---
type: project-note
status: active
created: 2026-08-14
updated: 2026-08-14
tags:
  - m6
  - angular
  - fm-setup
---

# M6 FM Setup Test Controls

FA setup and UCSR setup expose manual test controls for escalation, cancellation, reset, and monitoring-workflow creation. These controls can alter workflow state and task ownership, so they should be visible only to [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows|M6 workflow]] development testers.

The frontend guard uses two conditions:

- `environment.name !== 'prd'`
- `AuthService.isM6DevelopmentTeam()`

`AuthService.isM6DevelopmentTeam()` already returns false in production and checks `environment.m6Testers` against the signed-in user's immutable ID. This matches existing APFS and AEFS monitoring behavior and keeps the visible testing surface limited to configured development-team users.

Related code:

- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.ts`
- `m6/src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/use-of-country-system-reporting.component.ts`
