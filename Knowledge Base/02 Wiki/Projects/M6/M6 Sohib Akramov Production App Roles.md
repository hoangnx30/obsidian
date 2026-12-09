# M6 Sohib Akramov Production App Roles

## Verified snapshot — 2026-10-20

Read-only Azure CLI / Microsoft Graph lookup confirmed Sohib T. Akramov (`sakramov@adb.org`), object ID `e05415ba-7a4e-4036-90b1-09baf5850df0`.

Production application: `app-sovops-m6-ui-prd`, app ID `ffed7781-8b48-4a36-b0eb-577682789585`, service principal ID `f20f911b-36ac-4232-ae38-2027112ac344`.

| App role | Assigned through |
| --- | --- |
| readers | SovOps Readers (Staff) |

No viewers, reviewers or module-admin app role assignment was returned for this application. The response had no next page. This is an Entra app-role snapshot; runtime defaults and project/task-specific permissions may differ. No roles were modified.

## Verification and related notes

Verified using `az ad user list`, `az ad sp show` for current role-ID mapping, and Microsoft Graph GET `/users/{id}/appRoleAssignments`, filtered to the production service principal.

Related: [[M6 SZM Production App Roles]], [[M6 Elbek Yusupov Production App Roles]], [[M6 Browser Authenticated API Debugging]].
