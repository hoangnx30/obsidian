# M6 AEFS Legacy Replay Versus Business Data Correctness

Related: [[M6 Temporal Replay and AEFS Patch Timeline]], [[M6 AEFS Running Replay Population Audit]], [[M6 AEFS Instance and Task Due Dates]], [[M6 AEFS Replay Repair Deployment Checklist]].

## Corrected full-flow explanation

The actor-only legacy flow described previously applies specifically to hidden `documents-upload + complete`. Original `complete-aefs` had already run upsertAefsMonitoring and calculated the review deadline. All three decoded legacy controls have signal35 → upsert39 completed41 → calculate45 completed47 → applyTaskResponse63 completed65, then hidden signal87 → actor lookup91 → applyTaskResponse103 completed105. The review task's from.inputs.dueDate inherits the recorded calculation.

Thus hidden completion lacking another upsert/calculate is not proof those operations were omitted globally. Upsert completion only proves that the call returned; its implementation returns void for zero matching rows. Current monitoring persistence needs direct read-only verification.

## Historical data discrepancy

All three legacy snapshots show the visible complete-aefs action overwriting the Documents Upload task's deadline with the review deadline. E-046453-002 original2026-06-30 → task2026-11-16; E-056210-001 original2026-12-31 → task2026-11-11; E-052026-001 original2026-06-30 → task2026-11-09. Hidden completion preserved the already-contaminated upload task snapshot while handing the review date to the new review task.

This is separate from nondeterminism. Original hidden completion did not need to calculate again to create the observed review deadline, but transporting that date on the preceding non-transition action changed the upload task's metadata. Commit8fac8ca removes the review-date transport from complete-aefs under markerD and supplies it during hidden transition instead. Review rootdueDate is absent in these exports, but from.inputs.dueDate is present; UI fallback means absence of the root field alone is not proof of a missing deadline.

Historical snapshots are not current DB reads. External repairs since export are unknown, and three controls cannot establish every legacy record is wrong. The newer handler also re-upserts actualSubmissionDate at processing time; delays across calendar dates can shift review deadline, so the authoritative submission-time rule needs business evidence.

## Replay and forward behavior

The compatibility guard preserves historical command sequences and completed Activity results. It cannot retroactively repair incorrect business data in those results. During new, non-replaying actions, patched returns true (installed SDK usePatch = !isReplaying || knownPresentPatches.has(id)), so old-started executions can use the new handler on future hidden completions. They are not permanently locked to actor-only logic.

Do not insert missing Activities into an already-recorded legacy replay position. Do not use a replay-only/live-only unsafe flag to perform business writes. Repair data through separately audited reconciliation or a properly versioned future business step, using historical submission/deadline evidence rather than deployment Date.now. Avoid reset/resubmit for data backfill.

## Release gate update

24/24 replay PASS establishes recorded-command compatibility, not full business-data correctness. The earlier code/replay GO remains scoped to compatibility; full legacy data readiness is unresolved. Add a read-only audit of current monitoring and task dates, dry-run before/expected/source proof, and idempotent conditional repair with audit/cache refresh if the owner authorizes later writes.

Workspace report: `artifacts/aefs-legacy-data-findings-2026-10-13.md`. Deployment checklist now contains an explicit legacy data gate. No production mutations or live DB queries occurred in this offline evidence review.

## Action naming and APFS comparison

[[M6 APFS AEFS Upload Completion Actions]] distinguishes visible complete-apfs/complete-aefs from hidden complete. APFS currently separates the handlers; AEFS shares an upload handler and legacy timing must be read from its own histories.
