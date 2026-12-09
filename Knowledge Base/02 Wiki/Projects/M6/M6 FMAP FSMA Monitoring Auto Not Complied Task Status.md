# M6 FMAP FSMA Monitoring Auto Not Complied Task Status

## Summary

Azure work item `1476612` reported that [[FMAP]]/[[FSMA]] Monitoring rows in My Tasks and All Tasks kept showing `Not Started` after the monitored item was automatically set to `status:not-complied`.

The root cause is that PAP status and workflow task status are separate sources of truth. Auto-tagging a `core/pap` record as `status:not-complied` does not automatically update or complete the linked `workflow/task` row for `fmap-monitoring`.

## Implementation Rule

When a newly completed FM setup creates an FMAP/FSMA PAP record that is immediately auto-tagged `status:not-complied`, do not start a new `fmap-monitoring` workflow for that PAP.

When the scheduled PAP overdue job later auto-tags an existing FMAP/FSMA PAP record as `status:not-complied`, complete the linked active `fmap-monitoring` task by calling `updateTaskResponseV2` / `taskReplyUpdate`. The transition must run through Temporal and the workflow definition rather than patching workflow rows directly or cancelling the Temporal execution from the service.

## Related

- [[M6 Project Workflows]]
- [[M6 FMAP FSMA Setup Notification Links]]
- [[M6 APFS AEFS Monitoring Due Dates]]
