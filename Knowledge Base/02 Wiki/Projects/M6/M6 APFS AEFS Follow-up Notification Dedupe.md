---
type: fix-note
status: active
created: 2026-08-18
updated: 2026-08-18
tags:
  - m6
  - m6-functions
  - notifications
  - apfs
  - aefs
---

# M6 APFS AEFS Follow-up Notification Dedupe

## Context

The M6 notification drawer showed duplicate `FYA | AEFS Submission Follow-up Letter to EA/IA` entries for the same project, monitoring record, date, and recipient.

The related scheduled notification processors live in `m6-functions`:

- `src/services/aefs/aefsNotificationService.js`
- `src/services/apfs/apfsNotificationService.js`

Both services already queried Cosmos for existing notification rows by monitoring id, task stage, recipient, and notification event. That protects against duplicates from previous runs, but not against duplicate task rows returned inside the same timer invocation before the newly-created notification is visible to later duplicate checks.

## Decision

APFS and AEFS scheduled reminder processing now keeps an in-memory per-run notification key:

`monitoringId + stage + recipient + notificationEvent`

Recipients already seen in the current batch are skipped before mail, M3, SignalR, or M6 notification creation. Existing Cosmos duplicate checks remain in place for duplicates created by earlier runs.

## Validation

Focused tests cover duplicate task rows for both [[M6 APFS Task Actor Mapping|APFS]] and AEFS follow-up reminder batches, asserting one persisted notification and one Cosmos duplicate-check query for the duplicated logical event.

Related pages: [[M6 Project Workflows]], [[M6 Functions Production Pipeline Branch]], [[M6 AEFS Audit Genie Retry]], [[M6 APFS Audit Genie Retry]].
