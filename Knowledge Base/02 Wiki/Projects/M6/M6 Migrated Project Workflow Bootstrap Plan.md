---
type: implementation-plan
status: proposed
created: 2026-08-20
updated: 2026-08-23
tags:
  - m6
  - migration
  - temporal
---

# M6 Migrated Project Workflow Bootstrap Plan

> Implementation attempted on 20 August 2026 was fully rolled back at the user's request. The specification and plan remain proposals; no implementation is active.

## Summary

The proposed migration extends the existing authorized `migration/{op}` HTTP dispatcher to scan `core/project` records explicitly marked `properties.migrated = true` and bootstrap workflow tasks according to project stage/status.

The review-ready repository specification is `SPEC.md`; the previous UCSR agency-selection specification is preserved under `tasks/archive/ucsr-agency-selection.previous-spec.md`.

A consolidated Vietnamese requirements summary is available at `REQUIREMENTS-SUMMARY.md` in the workspace root.

FA Reporting/Auditing Setup and [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows|UCSR Setup]] are planned for their eligible stage/status pairs. UCSR Monitoring can be bootstrapped for migrated Administration/Active projects with an explicit `monitoringYear`; it creates the year snapshot and uses December 31 of that year as the task due date. [[Knowledge Base/02 Wiki/Projects/M6/M6 FM Reassessment Confirm Button State|FM Reassessment]] is planned only for Administration/Active, with April 30 of the current year as its task due date. APFS and AEFS are not direct migration starts: after FA Setup creates monitoring records, migrated-project records due on/before August 31, 2026 skip child workflow start, while later dates start normally.

## Safety Model

- Preview and apply share a pure decision matrix.
- Every created lifecycle carries a migration run marker and is recorded in a durable run manifest.
- Business-created existing instances are skipped and never claimed by a migration run.
- Retry uses deterministic identities and existing-instance checks.
- Cleanup requires an exact run ID, stops only the Temporal executions recorded for that run, then deletes the run-created workflow notifications, tasks, and instances.
- Imported source and unrelated workflow records are preserved.
- Temporal execution history and the run manifest remain as test evidence.
- The manifest reserves deterministic direct and indirect workflow IDs before Temporal start, uses an immutable request fingerprint/state machine, and reconciles partial starts.
- Rollback atomically blocks new child reservations, force-terminates parents before descendants, confirms terminal status, and repeats discovery until stable before deletion.

## Important Findings

- Implementation update on 2026-08-23 allows [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows|UCSR Monitoring]] bootstrap for migrated Administration/Active projects by adding `administration-active` to the `use-of-country-systems-reporting-monitoring` migration matrix row. The migration uses the existing annual monitoring snapshot/start logic through a migration-specific entry point, and `monitoringYear` can be passed to the internal-dev request to make the one-time migration run explicit.
- The internal e2e `start-fm-workflows` screen now exposes `UCSR Monitoring Year`, passes it as `monitoringYear`, and groups `use-of-country-systems-reporting-monitoring` under the per-year workflow section.
- Implementation update on 2026-08-21 removed dueDate from migrated FA/UCSR setup starts so new setup instances do not seed initialDueDate. Migration plumbing now includes fm-reassessment for Administration/Active projects with a current-year annual task due April 30 and idempotent project/year workflow identity.

- The requested setup workflow code is `fa-reporting-auditing-setup`, not the separate `financial-accounting-setup` code.
- Implementation update on 2026-08-23 added the missing `fmReassessment` Temporal worker wrapper in `sovops-m6-default`. `m6-functions` already mapped workflow code `fm-reassessment` to Temporal type `fmReassessment`; the worker now exports that type and forwards `fmTeamMemberId`, `reportingYear`, `dueDate`, and `properties` into the definition-driven engine for `fm-reassessment`. Worker PR `98856` targets `main`.
- APFS/AEFS monitoring records are created after FA Setup completion by `createApfsAefsMonitoring`, which immediately starts child workflows from returned current-year IDs. The cutoff belongs between record creation and child start and uses each persisted monitoring `dueDate`.
- “Relax due date” is confirmed to mean no date: migration-created FA/UCSR setup inputs and tasks omit both `dueDate` and `initialDueDate` so deadline escalation/expiry paths do not apply.
- The updated matrix confirms the third pair is Processing/Approved. UCSR Setup starts only for Processing/Processing and Processing/Submitted for Approval, while FA Setup covers all five pairs and FM Reassessment covers only Administration/Active.
- Migration-tagged tasks must send no email. Suppression must cover both the worker's initial mail path and scheduled due-soon/due-today/overdue reminder paths; app notifications remain enabled.
- Requirement headings are stage/status pairs. The repeated Processing/Processing heading is treated as the same condition rather than an inferred Approval status.
- Rollback must stop Temporal before deletion, verify each linked record has the exact run marker, then delete notifications, tasks, and the instance in that order.
- The new post-setup eligibility activity/command path requires Temporal patching and replay coverage because `createApfsAefsMonitoring` is already deployed.
- APFS/AEFS due exactly August 31, 2026 are confirmed skipped; only dates from September 1 onward start child workflows for migrated projects.
- Fresh-context safety review found and corrected indirect-child ownership, start/manifest race, unobservable termination, notification-marker, run-reuse, and cross-repository commit-boundary gaps before build approval.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]
