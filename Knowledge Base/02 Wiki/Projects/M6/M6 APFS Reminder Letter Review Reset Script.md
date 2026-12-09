# M6 APFS Reminder Letter Review Reset Script

## Purpose

`scripts/reset-uncompleted-apfs-reminder-letter-review-workflows.js` resets [[M6 Project Workflows|APFS]] workflow instances that have an unfinished `Reminder Letter Review` task, then starts one replacement APFS workflow per project and `apfsMonitoringId` at the `documents-upload` stage.

## Selection and restart contract

The script queries workflow tasks by the exact `Reminder Letter Review` title and treats `Completed`, `status:completed`, or `completed: true` as complete. It resolves the linked workflow instance through `workflowInstanceId` or legacy `instanceId`, then keeps only APFS instances. Restart input is reconstructed from the instance context and task `from.inputs`, including legacy fallbacks from `projectTeamLeaderId`, `fmTeamMemberId`, and `from.user` when `qaId` or `initiatedBy` is absent.

Duplicate selected instances for the same project and monitoring record are all cleaned, but only one replacement workflow is started for that project and `apfsMonitoringId`.

## Safety and operation order

Dry-run is the default; `--execute` is required for mutations. Execute uses this order:

1. request force-termination through `cancelTemporalWorkflow` for each selected Temporal execution;
2. reload and hard-delete all notifications linked to successfully accepted instance IDs;
3. reload and hard-delete all tasks linked to those instances;
4. hard-delete the old workflow instances;
5. call `workflowV2/start?code=apfs&wait=true` with `startStage: documents-upload`.

Every hard-delete response is checked record by record. A monitoring workflow is not restarted unless every selected old instance in its group was stopped and deleted. Restart failures are reported with a non-zero process exit code.

The existing `cancelTemporalWorkflow` endpoint force-terminates rather than gracefully cancels, but it does not expose its internal terminate result. Therefore an HTTP success confirms that the endpoint accepted and completed the request, not an independently observed Temporal execution state.

## Usage

From the M6 workspace root:

```bash
node scripts/reset-uncompleted-apfs-reminder-letter-review-workflows.js
node scripts/reset-uncompleted-apfs-reminder-letter-review-workflows.js --execute
```

Dry-run requires `API_BASE_URL`, `WORKFLOW_API_KEY`, and `ACCESS_TOKEN`. Execute additionally requires `HARD_DELETE_API_KEY` and `UTILS_API_KEY` in `scripts/.env`.

## Verification

On 2026-09-08, syntax validation passed and a production read-only dry-run selected 28 APFS instances, 28 unfinished reminder-review tasks, zero linked notifications, and 28 unique restart targets. No production data was changed and no unit test was added, as requested.

## Related

- [[M6 Future APFS AEFS Workflow Cleanup Script]]
- [[M6 APFS Monitoring Developer Actions]]
- [[M6 FA Monitoring Workflow Start Selection]]
