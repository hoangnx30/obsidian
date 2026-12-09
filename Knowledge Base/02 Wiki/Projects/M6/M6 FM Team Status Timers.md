---
type: note
status: active
created: 2026-08-20
updated: 2026-08-20
tags:
  - knowledge-base/projects
  - m6
  - fm-team
  - operations
---

# M6 FM Team Status Timers

## Summary

M6 has scheduled logic to inactivate `core:fm-team` records. The daily Azure Function `timerUpdateTeamNomination` runs at `0 1 0 * * *` and checks nominated FM team records whose `publish.status` is `status:active` and whose `publish.endDate` is before the current runtime date.

When a member is expired, the timer patches both root `status` and `publish.status` to `status:inactive`, writes audit records, refreshes Redis cache `core:fm-team`, and publishes an FM nomination update event. The same timer also activates future/inactive members when their `startDate` or `publish.startDate` equals the current date.

## Related Logic

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]] covers FM Team Nomination as a project workflow family.
- `m6-functions/src/functions/job/timerUpdateTeamNomination.js` owns daily activation/inactivation.
- `m6-functions/src/functions/job/timerSyncFmTeam.js` is a separate daily M3 sync. It filters M3 team rows down to active team members and upserts active `core:fm-team` records, so it is not the expiry/inactivation job.
- `m6-functions/src/services/prd-migration/populateFmTeamMember.js` can create migrated `core:fm-team` rows as `status:inactive` when the M3 `endDate` is already in the past.

## Evidence

- `timerUpdateTeamNomination` query: `publish.status = 'status:active'`, defined `publish.endDate`, `publish.endDate < @today`, and `nominated = true`.
- Inactivation patch: sets `/status` and `/publish/status` to `status:inactive`.
- Timer schedule: `0 1 0 * * *`.
