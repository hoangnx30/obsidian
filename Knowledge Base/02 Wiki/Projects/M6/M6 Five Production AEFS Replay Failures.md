# M6 Five Production AEFS Replay Failures

## Finding

Authenticated read-only Temporal Cloud inspection on 2026-10-12 confirms all five supplied executions share the exact same reverse activity mismatch: history expects `upsertAefsMonitoring`, replay code schedules `getFmTeamMemberIdByProjectNumber`. All executions remain Running on `sovops-m6-prd.hbbat`, task queue `default`, with zero pending activities.

All five contain a successful Documents Upload `taskReply` with `action=complete`, `inputs.stage=documents-upload`, followed by monitoring upsert, task due-date calculation and actor lookup. None records `aefs-documents-upload-complete-handler-v1` at that decision. All record the earlier `aefs-documents-upload-due-date-v2` marker. The four E-055063-001 histories also record `aefs-generate-audit-letter-on-verify`, and show completed letter generation and review-processing activities before their October 9 submit signal.

This corroborates [[M6 E-059111-001 AEFS Reverse Replay Mismatch]] and the intermediate-history gap in [[M6 AEFS Documents Upload Temporal Replay Patch]]. Current `aefs.ts:997` selects legacy actor lookup when the handler marker is absent, despite these histories already containing the handler's activities. Exact deployed commit remains unverified; source behavior matches the observed mismatch.

## Per-run evidence

Times below are GMT+7. Failure timestamps are the visible committed Workflow Task Failed event from 2026-10-09, not necessarily the latest retry time.

### E-059111-001 / 87d06d97-a6b5-44ff-8697-7229bd59624f

- Run: `01a0f185-cafb-7ac6-861f-60199c594d63`; [Temporal history](https://cloud.temporal.io/namespaces/sovops-m6-prd.hbbat/workflows/E-059111-001%3Aaefs%3A87d06d97-a6b5-44ff-8697-7229bd59624f/01a0f185-cafb-7ac6-861f-60199c594d63/history).
- Upload signal 89: 2026-10-02 10:51:34.15; `documents-upload + complete`.
- Upsert scheduled at event 93, actor lookup at event 105; upsert completes before actor lookup.
- Latest business signal 138: `verify-aefs-review` at `audited-financial-statements-review`.
- Failure event 141: 2026-10-09 11:28:46.57; `TMPRL1100`, upsert versus actor lookup.

### E-055063-001 / 8e8e69b1-c25b-4ac2-8e47-2c957a7ce515

- Run: `01a0ccc8-19ec-7b17-a288-b95536c63cc8`; [Temporal history](https://cloud.temporal.io/namespaces/sovops-m6-prd.hbbat/workflows/E-055063-001%3Aaefs%3A8e8e69b1-c25b-4ac2-8e47-2c957a7ce515/01a0ccc8-19ec-7b17-a288-b95536c63cc8/history).
- Upload signal 86: 2026-09-23 12:57:00.08; `documents-upload + complete`.
- Upsert scheduled at event 90, actor lookup at event 102; upsert completes before actor lookup.
- Latest business signal 262: `submit` at `audit-letter-review`.
- Failure event 265: 2026-10-09 14:01:29.02; `TMPRL1100`, upsert versus actor lookup.

### E-055063-001 / 373a32f6-1b37-4c24-a4c2-0ccb68763b9f

- Run: `01a0ccc8-1a04-7a79-afb5-ebd0e970a4c7`; [Temporal history](https://cloud.temporal.io/namespaces/sovops-m6-prd.hbbat/workflows/E-055063-001%3Aaefs%3A373a32f6-1b37-4c24-a4c2-0ccb68763b9f/01a0ccc8-1a04-7a79-afb5-ebd0e970a4c7/history).
- Upload signal 89: 2026-09-23 13:00:51.60; `documents-upload + complete`.
- Upsert scheduled at event 93, actor lookup at event 105; upsert completes before actor lookup.
- Latest business signal 265: `submit` at `audit-letter-review`.
- Failure event 268: 2026-10-09 13:59:15.62; `TMPRL1100`, upsert versus actor lookup.

### E-055063-001 / 94d1d482-1deb-40a6-b9c2-b773b056c386

- Run: `01a0ccc8-1a5e-7986-aa14-1f408bd63b41`; [Temporal history](https://cloud.temporal.io/namespaces/sovops-m6-prd.hbbat/workflows/E-055063-001%3Aaefs%3A94d1d482-1deb-40a6-b9c2-b773b056c386/01a0ccc8-1a5e-7986-aa14-1f408bd63b41/history).
- Upload signal 89: 2026-09-23 12:49:11.19; `documents-upload + complete`.
- Upsert scheduled at event 93, actor lookup at event 105; upsert completes before actor lookup.
- Latest business signal 262: `submit` at `audit-letter-review`.
- Failure event 265: 2026-10-09 14:00:41.30; `TMPRL1100`, upsert versus actor lookup.

### E-055063-001 / 152281a7-020d-4a3d-8a68-bb4b72ea6959

- Run: `01a0ccc8-1a33-708e-a0fe-39ae4098a3a2`; [Temporal history](https://cloud.temporal.io/namespaces/sovops-m6-prd.hbbat/workflows/E-055063-001%3Aaefs%3A152281a7-020d-4a3d-8a68-bb4b72ea6959/01a0ccc8-1a33-708e-a0fe-39ae4098a3a2/history).
- Upload signal 89: 2026-09-23 12:53:14.65; `documents-upload + complete`.
- Upsert scheduled at event 93, actor lookup at event 105; upsert completes before actor lookup.
- Latest business signal 262: `submit` at `audit-letter-review`.
- Failure event 265: 2026-10-09 13:58:33.17; `TMPRL1100`, upsert versus actor lookup.

## Implication and limits

A common compatibility repair can address the same history pattern across all five; differing business stages do not imply separate root causes. The latest signal triggers replay of an earlier Documents Upload history, where replay becomes incompatible. The audit-letter-review submit handler itself is not established as the fault.

Scope any repair against these exact histories and representative original-legacy and marker-bearing histories. No code edits, deployed worker changes, resets, terminations, repeated signals, or offline Worker.runReplayHistory tests were performed during this diagnosis. The five supplied runs do not establish the total affected population.

Related: [[M6 Temporal Running Workflow Code Changes]], [[M6 Project Workflows]].

## Local code repair — 2026-10-12

Implemented the proposed exact-run compatibility repair in `sovops-m6-default/src/workflows/aefs.ts`, with the five verified Run IDs centralized in `src/utils/constants.ts`. The existing patch is always evaluated first. Marker-absent executions in the verified set retain the upsert/due-date/actor sequence; other marker-absent histories keep the original legacy path. No runtime I/O, date cutoff, workflow-ID-wide override, or history mutation is introduced.

The due-date marker was considered but not used as a generic cohort discriminator: a later task can be processed by a different worker revision during a rollout. Exact history-verified Run IDs are the narrower recovery boundary.

Added five regression cases that failed before the fix (upsert was skipped) and passed after it, plus a test that the exception does not affect Audit Letter Review submit. Existing marker-bearing and legacy tests remain passing. Full worker test suite: 108 suites passed, 975 tests passed; 2 suites / 6 tests already skipped. Focused AEFS suite: 25 tests pass; coverage 79.49% lines / 52.54% branches. Production TypeScript build passes; formatting and diff whitespace checks pass. ESLint has existing warnings outside the changed branch, no errors.

Full production history replay is not complete: browser export did not yield an accessible JSON artifact, and macOS denied access to Downloads even with shell escalation. Local unit tests use SDK mocks, so they do not establish full history replay compatibility or production recovery. Complete that check before deployment.

Changes remain local and uncommitted for user review; no deployment or production mutation. Repository recovery notes: `sovops-m6-default/docs/aefs-replay-recovery.md`.

## E-055063-001 / 94d1d482 replay clarification — 2026-10-13

User revisited run 01a0ccc8-1a5e-7986-aa14-1f408bd63b41 and observed apparent failure on each replay. The saved 2026-10-12 export of exactly that run has 265 events. Marker51 is aefs-documents-upload-due-date-v2; there is no complete-handler-v1 marker. Signal89 is documents-upload + complete, followed by upsertAefsMonitoring93, calculateAefsTaskDueDate99, actor lookups105/106, applyTaskResponse117, SignalR123 and notification129. Later signal262 is submit/audit-letter-review. Failure265 at2026-10-09 14:00:41 GMT+7 reports NON_DETERMINISTIC_ERROR/TMPRL1100: scheduled upsertAefsMonitoring versus commanded getFmTeamMemberIdByProjectNumber.

This is code/history command mismatch while reconstructing earlier upload state, not proof the new audit-letter submit itself has a due-date error. The H-only branch treats absent H as original actor-only logic, skipping recorded upsert/calculation. The current H-first/D-fallback handler selection restores the intermediate sequence. Repeated replay with the same incompatible code/history will repeat the deterministic mismatch; compatible code replays normally without repeating already-completed activity I/O.

Offline batch sdk-replay-2026-10-12T16-32-23-051Z-54287 reports24 available/24 fixedPassed and this run baseline passed:false. These are prior local SDK results, not a new production rollout verification. The supplied live Cloud timeline redirected to login during today's read-only check; current event count/worker build/latest failure were not available. The one newly opened tab was closed after inspection.

Removing application database tasks/notifications/instances or resetting monitoring does not change this Temporal Run ID's stored history or deploy compatible worker code. Recovery of the existing execution must be evaluated separately from the data-only cleanup script. No production mutation or new live replay was performed for this explanation.
