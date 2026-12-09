# M6 Project Analyst Workflow Authorization

## Summary

A project analyst who has no M6 Entra/AD application role can still receive workflow `read` and `update` permission in the Angular application when they are listed as an active project analyst for the currently loaded project.

This is not unrestricted workflow access:

- Angular action guards that provide `assigneeId` still require the current user to match that assignee.
- Guards that provide `assigneeRoles` require `project-analyst` to be one of the accepted roles for the action.
- An explicitly empty `assigneeRoles` array denies access.
- The Temporal V2 task-response endpoint independently falls back from the token role check to `reference:team` membership for `team-role:project-analyst` and `team-role:project-team-leader`.
- The backend fallback is currently not project-scoped; the source records this as a TODO.
- V2 `unlock` and FA reporting/auditing setup `complete` additionally require the caller to be the task's direct assignee.
- The legacy `updateTaskResponse` endpoint's task-assignee authorization block is currently commented out, so frontend visibility must not be treated as a backend security boundary for legacy workflows.

## Frontend flow

`AuthService.getUserRoles()` always appends the viewer role, so a user with no M6 group still begins with a defined `workflow_actions` permission array. In `checkModulePermissions()`, matching the user against the current project's analyst list merges reviewer workflow permissions (`read`, `update`).

The project analyst list is loaded from active project team records and mapped through `reference:user`, then stored in `AuthService` by `ProjectApiService`.

## Backend flow

`updateTaskResponseV2` accepts the reviewer role. If the standard application-role check fails, `hasRequiredRoleWithReviewerTeamFallback()` queries `reference:team` and accepts either `team-role:project-analyst` or `team-role:project-team-leader`.

Related: [[M6 Project Workflows]], [[M6 Architecture Overview]]
