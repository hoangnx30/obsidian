# M6 AEFS Running Replay Population Audit

Related: [[M6 Five Production AEFS Replay Failures]], [[M6 E-059111-001 AEFS Reverse Replay Mismatch]], [[M6 AEFS Documents Upload Temporal Replay Patch]].

## Snapshot and diagnosis

Read-only production audit of namespace `sovops-m6-prd.hbbat`, 2026-10-12 around 20:58 GMT+7: 594 Running AEFS executions. Seventeen have `aefs-documents-upload-due-date-v2` but lack `aefs-documents-upload-complete-handler-v1`; full event tables show the older marker precedes a hidden upload completion upsert. Five already report reverse TMPRL1100; twelve have the incompatible sequence without that failure recorded. Four have the newer marker.

`8fac8ca` shipped the hidden completion handler with the older marker in the preceding `complete-aefs` handler. Later `dfef6c3` protected original legacy executions using a new marker, but misclassified intermediate histories as legacy. The general repair evaluates the newer marker first, then falls back to the older marker; neither marker retains the actor-only legacy path. No Run ID allowlist remains.

## Evidence and boundaries

Current SDK evidence: 24 decoded production histories pass the fixed guard (17 intermediate, 4 modern, 3 legacy); the original guard fails all seventeen intermediate histories and passes seven controls. Focused AEFS tests: 23 pass. Worker suite: 108 suites / 973 tests pass, two suites / six existing tests skipped. Production build succeeds; focused lint has no errors and eleven pre-existing warnings outside the modified guard. No production deployment or workflow mutation performed.

Full Running population event-table audit checks signals and workflow updates, verifies counts and Run ID identity, and distinguishes overdue-only histories. Absence of a visibility marker alone is not enough to prove compatibility. Two suspected no-marker upsert counterexamples were disproved by actual signal payloads: event87 is original `documents-upload + complete` (actor-only), event314 is `audit-letter-review + complete` (upsert acceptance date and follow-up due date). Do not confuse that upsert with hidden upload completion.

The workspace artifact `artifacts/aefs-running-replay-audit-2026-10-12.md` is the per-run source of truth for current coverage. Local SDK replay does not execute activities. Audit is a snapshot, not a guarantee for future events or every theoretically possible history. Retain both patch markers while supported executions remain open.

## Completed coverage

All 594 unique Running AEFS histories in the snapshot have full event-table coverage with signal/update classification. No additional missing-marker hidden-upload upsert cohort was found. This is history inspection of 594 executions and actual SDK replay of 24 exports, not SDK replay of all 594. All audit Chrome tabs were closed after use.

## Residual risks before deployment

No new actionable guard issue was found in the audited snapshot, but this is not zero-risk certification. The earlier missing-history replay gap is resolved by the 24-history batch. Release commit/artifact verification and downstream runtime behavior remain gates. New signal interleavings after the snapshot are not covered by history inspection.

Incompatible old workers on the same task queue can keep processing affected histories with the original failing guard; rollout must route or drain them appropriately. Recovery may expose subsequent activity failures (database, document or notification services) that read-only/local replay cannot validate. Completed activities are not executed by local history replay; pending/new activities after recovery are business work and need observation. Do not reset or resend existing business actions merely to apply this compatibility repair.

Official reference: [Temporal TypeScript workflow versioning](https://github.com/temporalio/documentation/blob/main/docs/develop/typescript/workflows/versioning.mdx).

## Full SDK validation completed before deploy

The earlier nine-history SDK limit and eight-intermediate replay gap are now resolved. Final batch `sdk-replay-2026-10-12T16-32-23-051Z-54287` covers 24 distinct production exports / 5,529 events: all seventeen intermediate histories, all four modern-marker histories in the Running snapshot, and three original-legacy controls. Fixed guard: 24/24 PASS. Original guard: all seventeen intermediate histories FAIL with the exact TMPRL1100 upsert-history/actor-command mismatch; all seven modern/legacy controls PASS.

The harness validates exact Run ID sets and cardinality for each SDK mode, 17/4/3 cohort counts, continuous event IDs from one, audited minimum history lengths, decoded payload encoding and source/dist/export hashes. Conflicting duplicate history prefixes are quarantined. An encrypted variant is explicitly rejected while its decoded counterpart is replayed. Initial nine-history evidence is preserved separately. Independent agent review identified and closed early-iterator termination and unequal-length duplicate validation gaps before the final run.

SDK replay uses an isolated replay worker with undefined connection and empty activity implementations. No production signal/update/reset/start/termination/deployment, browser permission or security-setting changes were made. All download tabs were closed. Download-dialog dismissal was not accepted as file proof; actual files and Run IDs were verified after Finder copy into temporary storage.

The remaining risk boundary is subsequent real business activities and future histories not represented by the exports, plus rollout of incompatible old workers. These tests establish recorded-command compatibility and do not certify database, email or document-generation services in production. See [[M6 AEFS Documents Upload Temporal Replay Patch]].

## Deployment and observation plan

See [[M6 AEFS Replay Repair Deployment Checklist]] for conditional GO, pipeline/worker confirmation, positive recovery evidence for the five blocked actions, legitimate idle handling for twelve waiting runs, and compatible fallback boundaries. No post-deploy success is claimed before observing a deployed artifact and new successful tasks.

## Legacy business-data clarification — 2026-10-13

See [[M6 AEFS Legacy Replay Versus Business Data Correctness]]. The original complete-aefs already ran upsert/calculate before hidden completion, while three legacy history snapshots show the upload deadline replaced by the review deadline. Current records remain unverified; replay compatibility does not repair historical task metadata, so full data-readiness requires a separate read-only audit and reconciliation plan.

## Fresh comprehensive recheck — 2026-10-13

Using the user's signed-in Chrome ADB profile, the live visibility list at about12:52GMT+7 contained605unique AEFS Running Run IDs/Workflow IDs. Four agents read all605fresh event tables sequentially, selecting1000/page where needed. Consolidation verifies exact605identities, no duplicate/missing runs, all eventIDs1..N, and event1 start timestamps equal the live-list start for605/605. All605start timestamps are unique, ruling out stale adjacent-run table contamination. Total29,111events and8historical WorkflowTaskFailed rows; failure-row count is not the count of currently blocked workflows.

Current groups:528startup/no-interaction,53overdue-spawn-only,16intermediate old-upload-marker/no-handler-marker,4modern new-handler-marker,4legacy task-interacting/no-upload-marker. Delta:593retained,+12new,-1old E059run01a0f185-cafb. The replacement new run01a133b9-ae4e is startup-only and does not inherit the old run certificate. No new no-marker hidden-upload-upsert or old-marker actor-only counterexample was found in this inspected population.

Fresh current-code native SDK recheck at clean2a1f57ed9cbd80c4b8afa64540129660a61915bd passes24/24 exported histories; H-only baseline fails17intermediates and passes7controls. Current source hash42611cf70ee5592af5917ad82225e6f3b5a81b1a836fb11f19caf7152b0bd330. Of those24export IDs,20have matching full live lengths,3have newly appended suffixes,1is the removed old E059. The3are modern544b139→263, intermediatec741-9309394→398, legacyd9df388→428. Whole current suffixes/unexported histories were not SDK-replayed. This is605UI inspections and24actual SDK export replays, not605SDK replays.

The user's exact failing run94d1d482/01a0ccc8-1a5e remains265events and passes native replay with fixed code. Separate loopback/mock intermediate209→fresh-workerapproval261→anotherfresh-workersend-submit299 passes; no historical upserts execute again. See [[M6 AEFS Replay Across Audit Letter Actions]].

Evidence-quality correction: the earlier594report's counts/labels were inconsistent; actual old table records classify516/53/25, but one old snapshot labelled E056124 actually contained E049028 event hrefs. Thus old identity-bound table evidence is593/594 plus an invalid labelled snapshot, not594validated histories. The fresh605capture repairs that record; do not describe its31→34 difference as actual growth. This defect does not affect the independently identity-validated24decoded SDK exports.

Review found current source's comment-free compiled program, deterministic utilities and lockfile match the previously tested artifact. The patch changes only hidden documents-upload COMPLETE routing; no future-stage handlers or activities changed. Correct routing survives repeated reconstruction with fixed workers; old incompatible workers on the same queue can still fail. Real activity failures/data consistency/permissions and future unrelated code changes are outside replay proof. No deploy, production signal/update/reset/cancel/termination or database write was performed. Audit-created browser tabs were closed; user-owned tabs preserved.

Reports: artifacts/aefs-predeploy-verification-2026-10-13.md (current605catalogue), artifacts/aefs-population-recheck-2026-10-13.md (source corrections), artifacts/aefs-sdk-replay-recheck-2026-10-13.md, artifacts/aefs-forward-action-recheck-2026-10-13.md. Raw UI/history payloads remain temporary; reports contain metadata only.
