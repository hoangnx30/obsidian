# M6 Dong Yan Production App Roles

## Verified snapshot — 2026-10-20

Read-only Azure CLI / Microsoft Graph lookup confirmed Dong Yan (`yandong@adb.org`), object ID `6d993317-a1b6-4136-80bf-2b2d24314628`. The production M3 reference user maps this identity to `YD1`.

Production application: `app-sovops-m6-ui-prd`, app ID `ffed7781-8b48-4a36-b0eb-577682789585`, service principal ID `f20f911b-36ac-4232-ae38-2027112ac344`.

| App role | Assigned through |
| --- | --- |
| readers | SovOps Readers (Staff) |

No viewers, reviewers or module-admin app role assignment was returned for this application. The Graph response had no next page. No assignments were modified.

## Project-specific authorization

The production investigation of E-053055-001 confirmed an active primary Project Analyst assignment for YD1 since 2023-07-18. App-role membership alone does not determine APFS editing rights: AuthService.checkModulePermissions augments workflow_actions with reviewer read/update permissions for an active matching Project Analyst. Therefore absence of the Entra reviewers role alone does not explain Complete Upload being disabled.

The APFS investigation separately identified that none of the three uploaded documents is classified as DOCUMENT_TYPE.APFS, which makes hasApfsDocument false and disables Complete Upload. Runtime identity hydration in an actual YD1 session was not captured.

## Verification

Used az ad user list, az ad sp show for current role-ID mapping, and Graph GET /users/{id}/appRoleAssignments filtered to the production service principal.

Related: [[M6 E-053055-001 APFS Complete Upload Missing Document Type]], [[M6 Project Analyst Workflow Authorization]], [[M6 Sohib Akramov Production App Roles]].
