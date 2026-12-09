---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - concurrency
  - locking
  - postgresql
---

# Locking Mechanisms in PostgreSQL

## Why locks exist

Locks coordinate concurrent operations that could conflict. A lock is not automatically bad; it is a correctness tool. The problem is unnecessary lock duration, excessive lock scope, and inconsistent acquisition order.

## Row-level locks

Use row locks when a read-modify-write decision depends on the current row:

```sql
SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;
```

Common row lock strengths include `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`, and `FOR KEY SHARE`. They differ in which concurrent updates or key changes they conflict with.

Use the narrowest lock that protects the invariant. A row lock does not automatically protect related rows or a predicate that matches rows not yet present.

## Table-level locks

DDL and some maintenance operations acquire table-level locks. Table locks range from weak modes that coexist with ordinary reads to strong modes that block many operations. Understand the lock mode of a migration before running it on a busy table.

## Advisory locks

Advisory locks are application-defined locks identified by a key. PostgreSQL does not know the business meaning; cooperating sessions must use the same key and protocol.

They can coordinate a singleton job, tenant migration, or expensive application operation. They should not replace database constraints, and session-level advisory locks must be released or connection ownership must be controlled carefully.

## Predicate and Serializable protection

At Serializable isolation, PostgreSQL tracks dangerous read/write dependencies and may abort a transaction rather than allow a non-serializable result. This is conflict detection rather than a literal lock on every possible row.

## Deadlocks

A deadlock occurs when transactions wait in a cycle:

```text
Transaction A locks row 1 -> waits for row 2
Transaction B locks row 2 -> waits for row 1
```

Prevent deadlocks by acquiring multiple locks in a consistent order, keeping transactions short, and avoiding unnecessary work while locks are held. Still handle deadlock errors with a retry.

## Inspecting locks

Use PostgreSQL activity and lock views to investigate waits:

```sql
SELECT pid, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE wait_event_type IS NOT NULL;
```

Combine this with transaction age, blocking PID information, and application request IDs.

## When to use each kind

| Mechanism | Use when |
|---|---|
| Row lock | A specific existing row must not change while a decision is made. |
| Table lock | DDL or a table-wide operation explicitly requires it. |
| Advisory lock | A cooperating application operation needs a named coordination key. |
| Serializable conflict detection | A cross-row invariant needs the strongest correctness guarantee and retries are acceptable. |
| Constraint | The rule can be expressed as uniqueness, referential integrity, or a check. Prefer this as the final authority. |

## Common mistakes and why

- **Locking the whole table for a row-level problem**: broad locks block unrelated work and turn a local conflict into system-wide contention.
- **Holding locks during remote calls**: lock duration becomes dependent on network reliability, causing queues and timeouts.
- **Acquiring locks in different orders**: two transactions can form a wait cycle and deadlock even when each is individually correct.
- **Using advisory locks without a protocol**: PostgreSQL cannot enforce their meaning; one code path can forget the lock or use a different key.
- **Replacing constraints with locks**: a lock convention is easier to bypass than a database-enforced unique, foreign-key, or check constraint.

## Related

- [[Database Transactions and ACID Deep Dive|Transactions and ACID]]
- [[Isolation Levels and Concurrency Anomalies|Isolation levels]]
- [[MVCC in PostgreSQL|MVCC]]

## Evidence

- PostgreSQL Documentation, **Explicit Locking**: <https://www.postgresql.org/docs/current/explicit-locking.html>.
- PostgreSQL Documentation, **Deadlocks**: <https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS>.
