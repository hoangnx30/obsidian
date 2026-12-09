---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - concurrency
  - mvcc
  - postgresql
---

# MVCC in PostgreSQL

## What MVCC is

MVCC means **Multi-Version Concurrency Control**. PostgreSQL keeps row-version and transaction metadata so a statement can decide which versions are visible in its snapshot.

The practical goal is to let ordinary readers and writers proceed concurrently without locking the entire table for every operation.

## Visibility model

A row version is visible when its creating transaction is committed and its deleting/updating transaction is not visible as committed for the snapshot. The exact implementation involves transaction IDs and visibility metadata, but the key mental model is:

```text
physical row versions != visible logical rows
```

Two transactions can therefore observe different logical states while reading the same physical table.

## Update creates versions

An update does not behave like a simple in-place overwrite from the reader's perspective. A new version becomes visible to later snapshots, while older snapshots may continue to see the previous version. Index entries and heap storage must be maintained accordingly.

This supports non-blocking reads but creates cleanup work.

## Vacuum

Vacuum removes or marks obsolete row versions when no active transaction can still need them. It also helps maintain visibility information and prevents transaction ID problems.

Long-running transactions can hold old snapshots open, preventing cleanup. Symptoms include table/index bloat, growing storage, slower scans, and vacuum lag.

## MVCC does not solve business races

MVCC can provide a consistent snapshot, but a consistent read is not automatically a safe business decision:

```text
consistent read != safe read-modify-write
```

For “reserve the last seat” or “debit only if balance is enough,” use an atomic conditional update, row lock, constraint, or appropriate isolation level.

## MVCC and isolation

- Read Committed uses a snapshot per statement.
- Repeatable Read uses a stable transaction snapshot.
- Serializable adds conflict detection so the final result is equivalent to a serial order.

The snapshot determines visibility; locks and isolation determine how conflicts are handled.

## When MVCC matters operationally

Understand MVCC when investigating long-running reports, idle transactions, bloat, vacuum behavior, replication lag, high update/delete workloads, or surprising visibility during concurrent operations.

## Practice

1. Open two sessions and compare visibility before and after commit.
2. Leave a transaction open while updating many rows in another session.
3. Observe transaction age and vacuum behavior.
4. Compare a snapshot read with a locked read-modify-write.

## Related

- [[Database Transactions and ACID Deep Dive|Transactions and ACID]]
- [[Locking Mechanisms in PostgreSQL|Locking mechanisms]]
- [[Isolation Levels and Concurrency Anomalies|Isolation levels]]
- [[../02 Index Access Methods/PostgreSQL Index Types — B-tree, GIN, GiST, BRIN, and Hash|Index access methods]]

## Evidence

- PostgreSQL Documentation, **MVCC**: <https://www.postgresql.org/docs/current/mvcc.html>.
- PostgreSQL Documentation, **Routine Vacuuming**: <https://www.postgresql.org/docs/current/routine-vacuuming.html>.
