# M6 SZM Production App Roles

## Verified snapshot — 2026-10-15

Read-only Azure CLI / Microsoft Graph checks confirm SZM is Musaddiq I. Shaikh (`mishaikh@adb.org`), object ID `e183295d-2e25-44c6-a0f3-e2f135654b88`.

Production enterprise application: `app-sovops-m6-ui-prd`; app ID `ffed7781-8b48-4a36-b0eb-577682789585`; service principal `f20f911b-36ac-4232-ae38-2027112ac344`.

| App role | Assigned through |
| --- | --- |
| viewers | PFFM |
| readers | PFFM; SovOps Readers (Staff) |

The user appRoleAssignments response contained no reviewers or module-admin assignment for this service principal. This is an Entra application-role snapshot, not a complete determination of project/task-specific permissions.

## Verification method

Use `az ad sp show` to resolve the production application and role-ID mapping; GET `/users/{id}?$select=id,displayName,userPrincipalName,onPremisesSamAccountName` to confirm SZM; GET `/users/{id}/appRoleAssignments` filtered to the production resource ID. Role assignments may change; re-query for future checks. No roles were modified and no credentials were recorded.

Related: [[M6 Browser Authenticated API Debugging]], [[M6 Project Analyst Workflow Authorization]], [[M6 Architecture Overview]].
