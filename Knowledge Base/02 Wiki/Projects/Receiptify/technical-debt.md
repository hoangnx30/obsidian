---
project: Receiptify
type: technical-debt
status: user-deferred
created: 2026-09-28
updated: 2026-09-28
tags: [receiptify, technical-debt, operations]
---
# Technical debt

The user deferred concerns 3 (storage growth) and 6 (backup/restore) on 2026-09-28 and will select solutions later. These do not block v1 planning. No implementation is claimed.

## TD-001 — Long-term storage growth management

Deferred: Capacity monitoring/alerts, storage-full UX, archiving/export and capacity expansion strategy. Risk: compressed images, Trash and pending originals accumulate and may eventually prevent uploads despite daily review.

Keep existing retention: no automatic expiry for pending originals or soft-deleted records/restorable images; successful confirmation still replaces/deletes originals safely. No automatic data deletion or paid upgrade. Basic quota-error handling must preserve existing data and remains required.

Revisit when the user chooses a strategy or capacity becomes constrained. Future verification covers capacity indicators, quota failures and authorized archive/removal/expansion.

## TD-002 — Database and image backup/restore

Deferred: Destination, schedule, versions, database-plus-image export, restore tooling and recovery tests. Risk: no project-defined verified disaster-recovery procedure; accidental deletion/infrastructure loss may be unrecoverable. Do not assume provider coverage.

App soft-delete/restore and audit are still required, but are not disaster-recovery backups. Future backups must preserve private/shared isolation; test restoring records and images, reconnecting references and enforcing permissions.

## Sources and related pages

User deferral 2026-09-28; repository `docs/tech-debt.md` and `docs/spec.md` sections 2, 8, 16. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/open-questions|Open questions]] · [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]] · [[02 Wiki/Projects/Receiptify/security-and-access|Security]].
