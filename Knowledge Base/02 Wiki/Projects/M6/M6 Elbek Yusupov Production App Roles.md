# M6 Elbek Yusupov Production App Roles

## Verified snapshot — 2026-10-16

Read-only Azure CLI / Microsoft Graph lookup identified Elbek Yusupov (`eyusupov@adb.org`), object ID `909c456c-90fe-40a4-87e5-9658967974c4`.

Production application: `app-sovops-m6-ui-prd`, app ID `ffed7781-8b48-4a36-b0eb-577682789585`, service principal ID `f20f911b-36ac-4232-ae38-2027112ac344`.

| App role | Assigned through |
| --- | --- |
| viewers | PFFM |
| readers | PFFM; SovOps Readers (Staff) |
| reviewers | SovOps M6 Reviewer |

No module-admin app role assignment was returned for this application. The user appRoleAssignments response had no next page. Role IDs were mapped against the current service principal appRoles. This snapshot covers Entra app roles, not all project/task-specific authorization. No roles were changed.

## Sources and related notes

Verified with `az ad user list`, `az ad sp show`, and Microsoft Graph GET `/users/{id}/appRoleAssignments`, filtered to the production service principal.

Related: [[M6 SZM Production App Roles]], [[M6 Project Analyst Workflow Authorization]], [[M6 Browser Authenticated API Debugging]].
