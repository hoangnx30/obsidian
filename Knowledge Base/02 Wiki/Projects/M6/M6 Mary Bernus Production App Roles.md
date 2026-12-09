# M6 Mary Bernus Production App Roles

## Verified snapshot — 2026-10-30

Read-only Azure CLI / Microsoft Graph lookup confirmed Mary Margareth M. Bernus (`mbernus@adb.org`), object ID `670de386-1ad3-439c-be7a-3310a63c344e`.

Production application: `app-sovops-m6-ui-prd`, app ID `ffed7781-8b48-4a36-b0eb-577682789585`, service principal ID `f20f911b-36ac-4232-ae38-2027112ac344`.

| App role | Assigned through |
| --- | --- |
| viewers | PFFM |
| readers | PFFM; SovOps Project Viewers (Contingent Staff); SovOps Readers (Staff) |
| reviewers | SovOps M6 Reviewer |

No module-admin app role assignment was returned. The response had no next page. Despite its name, SovOps Project Viewers (Contingent Staff) grants the readers app role in this result. This snapshot covers Entra app roles, not all project/task-specific authorization. No roles were modified.

## Verification and related notes

Verified with `az ad user list`, `az ad sp show` for current role-ID mapping, and Microsoft Graph GET `/users/{id}/appRoleAssignments`, filtered to the production service principal.

Related: [[M6 Khurshid Narmatov Production App Roles]], [[M6 Raushania Sibagatulina Production App Roles]], [[M6 Browser Authenticated API Debugging]].
