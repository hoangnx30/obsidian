# M6 E-059111-001 AEFS Reverse Replay Mismatch

## Confirmed production evidence — 2026-10-12

Read-only inspection of authenticated Chrome Temporal Cloud and the AEFS monitoring page.

- Namespace: `sovops-m6-prd.hbbat`; workflow: `E-059111-001:aefs:87d06d97-a6b5-44ff-8697-7229bd59624f`; run: `01a0f185-cafb-7ac6-861f-60199c594d63`.
- Execution remains Running; UI observed pending Workflow Task attempt 536. No pending activities.
- Event 89 (2026-10-02 10:51:34 GMT+7): `taskReply`, `action=complete`, `inputs.stage=documents-upload`.
- Event 93 schedules `upsertAefsMonitoring`; event 95 completes it. Event 99 schedules `calculateAefsTaskDueDate`; event 105 schedules `getFmTeamMemberIdByProjectNumber`.
- Event 51 records `aefs-documents-upload-due-date-v2`. The upload-complete-handler marker is absent at the event-89 handler decision before event 93.
- Event 138 (2026-10-09 11:28:46 GMT+7) delivers `verify-aefs-review` for the financial statements review.
- Event 141 fails with `[TMPRL1100] Nondeterminism error: Activity type of scheduled event 'upsertAefsMonitoring' does not match activity type of activity command 'getFmTeamMemberIdByProjectNumber'`.
- AEFS page shows processing, Review Checklist Under Review, review task In Progress, no acceptance/rejection date.

## Diagnosis

This is the reverse mismatch of [[M6 AEFS Documents Upload Temporal Replay Patch]]. The recorded history already contains the new upload-complete handler activities, but predates its compatibility marker. Current source `sovops-m6-default/src/workflows/aefs.ts:997` skips this handler when `patched('aefs-documents-upload-complete-handler-v1')` is false, then reaches actor lookup. That reproduces the observed command mismatch.

Commit `8fac8ca` (2026-09-18) added the unguarded handler; `dfef6c3` (2026-10-05) added the guard. The source patch protects histories from before the handler but does not distinguish the intermediate histories that ran the handler without recording its marker. Deployed commit identity was not independently verified, so attribution to that exact deployed commit remains an inference supported by matching source behavior.

## Recovery requirements

Compatibility must cover three populations: original legacy histories, intermediate unmarked histories containing the upsert, and marker-bearing histories. Export this exact history and replay a candidate workflow bundle with `Worker.runReplayHistory`, plus representative histories from the other populations. No replay test was run during this read-only diagnosis.

Deploy a verified compatible worker to the same namespace/task queue and confirm a subsequent Workflow Task completes and the review action advances. Redeploying only the current marker guard is insufficient for this history. Reset/terminate/restart were not performed; any reset requires separate assessment of replayed side effects and Cosmos state.

Related: [[M6 Temporal Running Workflow Code Changes]], [[M6 Project Workflows]].

## Proposed scoped compatibility repair

Recommendation discussed on 2026-10-12, not implemented or replay-verified: retain the existing patch call, and also select the upload-complete handler for a static set of exact Run IDs whose histories have been verified to contain the intermediate unmarked handler sequence. The affected run is a candidate for this set. This gives a deterministic explicit compatibility branch without guessing from workflow start date or adding a network activity during replay. Evaluate the patch call before combining its result with the Run ID branch so marker-bearing histories remain supported.

Replay the full affected history and representative original-legacy and marker-bearing histories before deployment. A Run ID exception is a temporary repair, not a general substitute for versioning. Scan other active AEFS histories for the same population; do not assume one affected run is the entire population. Adding another patch marker alone cannot retrospectively distinguish the two already-unmarked populations.

Official reference: https://typescript.temporal.io/api/namespaces/workflow (patched API semantics).
