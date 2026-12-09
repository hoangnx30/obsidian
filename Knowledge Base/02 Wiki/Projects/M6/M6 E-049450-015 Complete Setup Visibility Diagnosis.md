# M6 E-049450-015 Complete Setup Visibility Diagnosis

## Observation — 2026-10-12

The authenticated DEV browser tab for project E-049450-015 with `?user=SZM` shows two agencies, editable setup fields, and no Complete Setup action. An exact DOM text lookup returned `completeSetupButtons: 0`; this confirms absence from rendered DOM. The header identifies Musaddiq I. Shaikh as Project FM Team Member. No workflow instance/task response was obtained, so the precise failing lifecycle predicate remains unconfirmed.

## Source conditions

`FinancialAccountingSetupComponent.showCompleteSetupAction` requires `lifecycle.canComplete()` and at least one agency. Shared lifecycle completion requires an unfinished instance, no active unlock task, an active `qa-review` task identified through instance `currentTasks`, and an eligible recipient. FA adds task-persisted FM alternates to direct assignees. Missing required fields disable the rendered button rather than hide it.

Editable fields and two rendered agency rows narrow the investigation toward a missing/current-task mismatch or recipient mismatch; this is an inference, not verified instance data. Do not reset or reassign the workflow on this evidence alone. Next verification should inspect the DEV instance `currentTasks`, task `stage`/`to`, and persisted `from.inputs.fmTeamMemberAlternateIds`, plus API load failure handling.

## Related

[[M6 FA Setup Complete Alternate Eligibility]]
[[M6 FA Setup Edit Gating]]
[[M6 Project Workflows]]

## Limits

The dedicated DevTools browser redirected to ADB login. The existing authenticated browser allowed rendered UI inspection, but its network responses were not accessible through the available tab API. No application code or project data was changed.

## Confirmed Network diagnosis — 2026-10-12

Read directly from the authenticated Chrome Network Response UI:

- FA instance `E-049450-015:fa-reporting-auditing-setup:1791793286214` is unfinished (`completed: false`, `Not Started`), with current task `349e7241-0ec7-4903-9fe9-444c5bac69bd`.
- That task has stage `qa-review`, status `Not Started`, and `to`/`recipient` `208115f1-3580-4485-8349-ca4cdad9b82d`. Its persisted `fmTeamMemberId` and `qaId` use the same ID.
- Persisted alternate IDs are `76fa5c2b-aa27-44ef-9e35-f7c2ff9539a2` and `bf04a0ad-3029-475e-ab9c-2b29c756bee9`.
- DEV `/api/reference/user` identifies Musaddiq I. Shaikh / SZM as `e183295d-2e25-44c6-a0f3-e2f135654b88`.

Thus the active task recipient/alternate snapshot excludes SZM even though the current project header identifies him as the FM team member. `canCompleteSetupTask` fails recipient matching, which hides Complete Setup. The previous uncertainty about the failing condition is resolved. The local user fixture maps the assigned ID to Benito R. Veramu / BTI; that name mapping is local fixture evidence, not a current DEV reference-user observation.

The appropriate repair is to align persisted FA workflow task assignment and relevant FM inputs with the authoritative current project FM team using the supported reassignment/sync path. No reset, reassignment, code edit, or data mutation was performed during diagnosis. The source of the stale assignment at workflow creation still needs separate tracing.

## Production form validation observation — 2026-10-14

Read-only inspection of the user’s authenticated production Chrome tab at `https://m6.sovops.adb.org/projects/E-049450-015/fm-setup/financial-accounting-reporting-and-auditing` shows two agencies: Tuvalu Electricity Corporation (31-Dec, no loan/grant selections) and Ministry of Finance and Economic Development (30-Jun, seven grant selections). APFS Required and AEFS Required are unchecked for both rows. Remarks and Link to the Legal Agreement are empty and disabled. Complete Setup is absent from the rendered DOM.

Local source `financial-accounting-setup.component.ts` requires a valid non-submission form whenever every agency has APFS Required unchecked. The legal agreement link has required and HTTP(S) URL validators; Remarks has no validators. Therefore the observed form does not satisfy the current local completion validation: it lacks `nonSubmissionLegalAgreementLink`. The Open Legal Agreements folder shortcut does not populate that field. Empty loan/grant and standards values are not completion blockers when neither APFS nor AEFS is required.

Button absence is separate from validation: `showCompleteSetupAction` depends on lifecycle eligibility and at least one agency; validation errors disable a displayed button. Current production workflow state and user assignment were not inspected, so the earlier DEV assignment diagnosis must not be treated as a confirmed production cause. No form submission, field update, or code change was performed.

Related: [[M6 FA Setup AEFS Loan Grant Completion Guard]], [[M6 FA Setup Complete Alternate Eligibility]], [[M6 FA Setup Edit Gating]].

## Current local prd comparison — 2026-10-14

Follow-up inspection finds the local m6 checkout on branch `prd`, HEAD `3b90a2e7` (Merged PR 106404: rel-09-Oct-2026-v1). The required non-submission legal agreement link validation is unchanged. However, this current checkout uses `isTaskAssignee(currentSetupTask())` directly in `FmSetupLifecycleService.canComplete`; `FaSetupLifecycleService` has no alternate override. Completion eligibility therefore matches task `to` recipients only (with reference-user alias resolution), not persisted FM alternate inputs. Earlier alternate-support source observations describe a different checkout state and must not be applied to this prd checkout. Production deployed-bundle equivalence is not verified.
