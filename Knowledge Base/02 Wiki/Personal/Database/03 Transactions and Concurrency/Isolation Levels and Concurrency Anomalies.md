---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - concurrency
  - isolation
  - postgresql
---

# Isolation Levels and Concurrency Anomalies

## What isolation controls

Isolation defines what one transaction can observe while other transactions read and write. Stronger isolation gives stronger guarantees but may increase blocking, aborts, and retries.

## PostgreSQL levels

| Level | Meaning and use |
|---|---|
| Read Committed | Default. Each statement gets its own snapshot. Good for ordinary OLTP when constraints and locks protect important decisions. |
| Repeatable Read | The transaction uses a stable snapshot. Good for multi-step reads that must be consistent and can retry conflicts. |
| Serializable | The result is equivalent to some serial order. Good for strong cross-row invariants when retries are acceptable. |

PostgreSQL's Read Uncommitted behaves like Read Committed because dirty reads are not permitted.

## Anomalies

- **Dirty read**: seeing uncommitted data. PostgreSQL prevents ordinary dirty reads.
- **Non-repeatable read**: the same row returns a different committed value later in the transaction.
- **Phantom read**: a predicate query returns a changed set of rows.
- **Lost update**: a later write overwrites a concurrent write based on stale data.
- **Write skew**: separate updates jointly violate a cross-row invariant.

## Choosing a defense

Use the smallest mechanism that protects the invariant:

- unique constraint for uniqueness;
- check constraint for a row-local rule;
- foreign key for referential integrity;
- atomic `UPDATE ... WHERE` for conditional state changes;
- `FOR UPDATE` for a read-modify-write on an existing row;
- Repeatable Read for a stable snapshot;
- Serializable for a strong cross-row invariant with retry handling.

Raising isolation is not a generic performance fix. First reproduce the anomaly with two sessions and identify the exact invariant.

## Common mistakes and why

- **Choosing an isolation level by habit**: the correct level depends on the invariant; stronger isolation can add aborts and latency without fixing the actual problem.
- **Retrying only the failed statement**: a serialization failure invalidates the transaction's whole decision, so retry the complete transaction.
- **Assuming Read Committed means one transaction-wide snapshot**: PostgreSQL normally creates a snapshot per statement at this level.
- **Using locks without identifying the protected invariant**: a lock may serialize one row while a related-row or predicate anomaly remains possible.

## Retry semantics

At Repeatable Read or Serializable, a transaction can abort because its snapshot or dependency graph can no longer produce a safe result. Retry the entire transaction, not just the failed statement, using bounded backoff and idempotent inputs.

## Practice

1. Reproduce a non-repeatable read under Read Committed.
2. Reproduce a lost update and fix it with `FOR UPDATE`.
3. Construct a write-skew example involving two doctors on call.
4. Run it under Serializable and implement a complete transaction retry.

## Related

- [[Database Transactions and ACID Deep Dive|Transactions and ACID]]
- [[Locking Mechanisms in PostgreSQL|Locking mechanisms]]
- [[MVCC in PostgreSQL|MVCC]]

## Evidence

- PostgreSQL Documentation, **Transaction Isolation**: <https://www.postgresql.org/docs/current/transaction-iso.html>.
