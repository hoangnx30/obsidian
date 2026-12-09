# M6 Mohammod Chowdhury Production App Roles

## Verified snapshot — 2026-10-23

Read-only Azure CLI / Microsoft Graph lookup confirmed Mohammod R. Chowdhury (`mrchowdhury@adb.org`), object ID `9a4865e9-f3f0-4fc0-a18c-ff0d52e267e4`.

Production application: `app-sovops-m6-ui-prd`, app ID `ffed7781-8b48-4a36-b0eb-577682789585`, service principal ID `f20f911b-36ac-4232-ae38-2027112ac344`.

| App role | Assigned through |
| --- | --- |
| viewers | PFFM |
| readers | PFFM; SovOps Readers (Staff) |

No reviewers or module-admin app role assignment was returned for this application. The response had no next page. This snapshot covers Entra app roles, not all project/task-specific authorization. No roles were modified.

## Verification and related notes

Verified with `az ad user list`, `az ad sp show` for current role-ID mapping, and Microsoft Graph GET `/users/{id}/appRoleAssignments`, filtered to the production service principal.

Related: [[M6 SZM Production App Roles]], [[M6 Khurshid Narmatov Production App Roles]], [[M6 Browser Authenticated API Debugging]].
