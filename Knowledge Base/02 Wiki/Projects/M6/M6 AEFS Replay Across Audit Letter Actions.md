# M6 AEFS Replay Across Audit Letter Actions

Related: [[M6 Five Production AEFS Replay Failures]], [[M6 Temporal Replay and AEFS Patch Timeline]], [[M6 AEFS Running Replay Population Audit]], [[M6 AEFS Audited Workflow Cleanup and Fresh Reset]].

## User hypothesis and exact execution

The user asked whether fixing replay while stalled at Audit Letter Review merely gets past that task once, then the next approval or Audit Letter Sent submit would fail during replay again. Target: E-055063-001:aefs:94d1d482-1deb-40a6-b9c2-b773b056c386, run01a0ccc8-1a5e-7986-aa14-1f408bd63b41. Current tested worker is clean commit2a1f57ed9cbd80c4b8afa64540129660a61915bd.

Actual saved production history265 events passes native SDK replay with the fixed H-first/D-fallback guard. H-only baseline reproduces upsertAefsMonitoring versus getFmTeamMemberIdByProjectNumber nondeterminism. SHA2564be69c0006fe505a1c106b594f12ad66215b25af828c88c5c3b90439d29de6f7. Live Chrome ADB profile still displayed Running/failure265 during inspection. No production actions were sent.

## Separate local future-action experiment

The production history was not imported or extended. A loopback Temporal service with mocked activities generated a synthetic intermediate cohort: visible complete-aefs writes the due-date-v2 marker; hidden documents-upload complete uses the unversioned upload handler without complete-handler-v1. Seed through Audit Letter Submitted has209events and native SDK replay PASS.

A fresh fixed worker performs audit-letter-review complete (UI Approve): history261events, native SDK replay PASS; one new upsert writes acceptance date, with no historical upload upserts reexecuted. Another fresh fixed worker performs send-audit-letter submit (UI Submit Proof of Audit Letter Sent): history299events, replay PASS and zero new upserts. Every step uses taskReplyUpdate, bounded waits and fresh worker instances to force history restoration. All activity implementations are mocked; local address127.0.0.1:63671; server tears down after testing.

Additional local legacy actor-only/history-to-live and startup-to-live scenarios completed the workflow through send submit/return/resubmit/complete and passed full replays326/334events. Existing production exports also contain three Audit Letter complete and one send-letter submit, not merely upload prefixes.

## Conclusion and boundary

The patch repairs selection for each historically recorded upload reply, so future replays reconstruct that same old prefix correctly; it is not a one-time bypass tied to the current Audit Letter stage. A new action has its own recorded stage/action and handler. Current patch changes only documents-upload complete routing; audit-letter-review complete and send submit code is unchanged.

The user's predicted recurrence is not observed on the tested path with the fixed worker. This does not validate real production database contents, role/rule conditions, notification/document APIs or future unrelated code changes. Incompatible older workers polling the same queue can still fail; data-only cleanup does not stop/rewrite this Temporal history.

Evidence: artifacts/aefs-forward-action-recheck-2026-10-13.md; /private/tmp/m6-aefs-forward-proof/intermediate-results.json; artifacts/aefs-sdk-replay-recheck-2026-10-13.md. Separate live census completed605/605 event tables with exact identities/eventIDs; this is UI inspection, not605 SDK replays. A separate report joins current605 with the prior594 snapshot and flags changed prefixes.
