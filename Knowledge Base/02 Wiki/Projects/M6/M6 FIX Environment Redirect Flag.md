---
type: technical-spec
status: active
created: 2026-08-15
updated: 2026-08-15
tags:
  - knowledge-base/project
  - m6/feature-flags
  - m6/go-live
---

# M6 FIX Environment Redirect Flag

The Angular frontend supports a go-live transition flag that shows a production go-live banner and redirects eligible users to the FIX environment.

## Configuration

- Environment property: `enableFixEnvironmentRedirect`
- Deployment token: `__enable_fix_environment_redirect__`
- Enabled value: the exact string `true`
- Local development default: `false`
- FIX URL: `https://fix.m6.sovops.adb.org/`
- Redirect delay: 20 seconds

## Frontend Behavior

When enabled, `HeaderComponent` replaces the normal `maintenanceMessage` text with the August 2026 go-live message and displays the FIX URL as the fallback link below the message.

`AppComponent` schedules the redirect only after a MSAL `LOGIN_SUCCESS` event and only when the current logged-in user can be matched against `reference/user`.

Matching is defensive because the app uses multiple user identifiers in different flows. The current user can match a reference user by Graph/local id, immutable/on-premise id, sAMAccountName, staff network id, or email.

The redirect is skipped when the current environment is already `fix`, when the flag is not exactly `true`, or when `reference/user` has not been loaded.

## Code Anchors

- `m6/src/environments/environment.ts`
- `m6/src/environments/environment.development.ts`
- `m6/src/app/app.component.ts`
- `m6/src/app/layout/header/header.component.ts`
- `m6/src/app/layout/header/header.component.html`

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 FM Team Nomination View-Only Flag]]
