# M6 Khurshid Narmatov Production App Roles

## Verified snapshot — 2026-10-21

Read-only Azure CLI / Microsoft Graph lookup confirmed Khurshid I. Narmatov (`knarmatov@adb.org`), object ID `fc2815c4-ce8a-4dff-9c1b-97205a423787`.

Production application: `app-sovops-m6-ui-prd`, app ID `ffed7781-8b48-4a36-b0eb-577682789585`, service principal ID `f20f911b-36ac-4232-ae38-2027112ac344`.

| App role | Assigned through |
| --- | --- |
| viewers | PFFM |
| readers | PFFM; SovOps Readers (Staff) |
| reviewers | SovOps M6 Reviewer |

No module-admin app role assignment was returned for this application. The response had no next page. This snapshot covers Entra app roles, not all project/task-specific authorization. No roles were modified.

## Verification and related notes

Verified with `az ad user list`, `az ad sp show` for current role-ID mapping, and Microsoft Graph GET `/users/{id}/appRoleAssignments`, filtered to the production service principal.

Related: [[M6 Raushania Sibagatulina Production App Roles]], [[M6 Elbek Yusupov Production App Roles]], [[M6 Browser Authenticated API Debugging]].
