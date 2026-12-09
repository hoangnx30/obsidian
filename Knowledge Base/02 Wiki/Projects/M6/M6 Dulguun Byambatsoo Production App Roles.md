# M6 Dulguun Byambatsoo Production App Roles

## Verified snapshot — 2026-10-19

Read-only Azure CLI / Microsoft Graph lookup confirmed Dulguun Byambatsoo (`dbyambatsoo@adb.org`), object ID `caf2d38e-ff68-4771-a985-0d3f78c6ffe5`.

Production application: `app-sovops-m6-ui-prd`, app ID `ffed7781-8b48-4a36-b0eb-577682789585`, service principal ID `f20f911b-36ac-4232-ae38-2027112ac344`.

| App role | Assigned through |
| --- | --- |
| viewers | PFFM |
| readers | PFFM; SovOps Readers (Staff) |
| reviewers | SovOps M6 Reviewer |

No module-admin app role assignment was returned for this application. The user appRoleAssignments response had no next page. Role IDs were mapped against the current service principal appRoles. This snapshot covers Entra app roles, not all project/task-specific authorization. No roles were modified.

## Verification and related notes

Verified with `az ad user list`, `az ad sp show`, and Microsoft Graph GET `/users/{id}/appRoleAssignments`, filtered to the production service principal.

Related: [[M6 Elbek Yusupov Production App Roles]], [[M6 SZM Production App Roles]], [[M6 Browser Authenticated API Debugging]].
