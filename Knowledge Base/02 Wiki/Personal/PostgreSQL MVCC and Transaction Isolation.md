---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - database/concurrency
  - postgresql
---

# PostgreSQL MVCC and Transaction Isolation

## Why concurrency control exists

Multiple sessions may read and write the same rows at the same time. Without concurrency control, one request could read uncommitted data, overwrite another request's update, or make a decision based on a snapshot that is no longer valid.

PostgreSQL combines MVCC, snapshots, locks, and isolation levels to define what each transaction can see and how conflicts are handled.

## Before choosing an isolation or locking strategy

Write down the invariant and the concurrency anomaly you are preventing. Then decide whether a constraint, atomic update, row lock, stable snapshot, or Serializable isolation is the smallest sufficient mechanism. Stronger isolation is not automatically safer for the whole application: it can increase aborts and require complete transaction retries.

## MVCC in one model

MVCC means **Multi-Version Concurrency Control**. Instead of exposing every physical update immediately to every session, PostgreSQL maintains row versions and transaction metadata. A statement decides which versions are visible in its snapshot.

This lets readers usually proceed without blocking writers and writers proceed without blocking ordinary readers. Old row versions eventually need cleanup by vacuum.

Practical consequences include long-running transactions delaying cleanup, table and index bloat, and the difference between a row existing physically and being visible to a particular transaction.

## Isolation levels

### Read Committed

Read Committed is PostgreSQL's default. Each statement gets a snapshot of data committed before that statement began. Two `SELECT` statements in one transaction can see different committed data if another transaction commits between them.

Use it when each statement can make progress with its own current committed view and the transaction logic does not require one stable snapshot.

### Repeatable Read

Repeatable Read gives a transaction a more stable snapshot. Repeated reads see a consistent view, but concurrent conflicts may cause the transaction to abort.

Use it when a multi-step read decision must use one consistent snapshot. The application must retry conflicts.

### Serializable

Serializable provides the strongest standard isolation guarantee: the committed result should be equivalent to some serial order of transactions. PostgreSQL may abort a transaction with a serialization failure, so applications need bounded, safe retries.

Serializable is not “no concurrency.” It is concurrent execution with conflict detection.

## Concurrency anomalies

- **Dirty read**: reading uncommitted data. PostgreSQL does not allow ordinary dirty reads.
- **Non-repeatable read**: reading a row twice and seeing different committed values.
- **Phantom read**: a repeated predicate query returns a different set of rows.
- **Lost update**: two requests read the same old value and one overwrites the other.
- **Write skew**: two transactions update different rows and together violate a cross-row invariant.

Do not only memorize the names. Use two SQL sessions to reproduce them and then test the chosen protection mechanism.

## Row locks

For a read-modify-write operation:

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100000
WHERE id = 1;

COMMIT;
```

`FOR UPDATE` makes concurrent transactions wait before modifying the locked row. Use the narrowest lock and shortest transaction that protect the invariant.

## Snapshot versus business truth

A snapshot answers “what was committed and visible at this point?” It does not answer every business question. “Are there enough seats left?” may require locking or a constraint, not just reading a count.

```text
consistent read != safe business decision
```

The decision is safe only when the read, protection mechanism, and write preserve the invariant together.

## Vacuum and long-running transactions

Updates and deletes can leave obsolete row versions. Vacuum reclaims or marks space for reuse and maintains visibility information. A long-running transaction may prevent PostgreSQL from removing versions it could still need.

Watch for idle open transactions, long-running reports, table/index bloat, vacuum lag, and increasing storage usage.

## When to choose each level

| Level | Suitable starting point |
|---|---|
| Read Committed | Independent statements and ordinary OLTP workflows with explicit constraints/locks where needed. |
| Repeatable Read | Multi-step reads that need a stable snapshot and can retry conflicts. |
| Serializable | Strong cross-row invariants where correctness is more important than avoiding retries. |

Do not raise the isolation level as a generic fix. First identify the anomaly and select the smallest mechanism that prevents it.

## Common mistakes and why

- **Treating MVCC as a solution to every race**: snapshots control visibility, but they do not make a read-modify-write decision safe; use a lock, constraint, atomic update, or stronger isolation.
- **Choosing Serializable without retry logic**: PostgreSQL may abort conflicting transactions to preserve serializability; without retries, correct workloads appear to fail randomly.
- **Leaving transactions open while idle**: old snapshots can prevent cleanup of obsolete row versions, increasing bloat and vacuum lag.
- **Using the strongest isolation everywhere**: stronger conflict detection can increase aborts and latency; use the smallest level that protects the invariant.
- **Assuming a consistent snapshot is current truth**: a snapshot is a visibility boundary, not a guarantee that the business condition remains true after the read.

## Practice

1. Reproduce a non-repeatable read with two `psql` sessions.
2. Reproduce a lost update, then fix it with `FOR UPDATE`.
3. Create a write-skew example involving two doctors on call.
4. Run the example under Serializable and implement a retry loop.
5. Leave a transaction open and observe its effect on vacuum and visibility.

## Evidence

- PostgreSQL Documentation, **Transaction Isolation**: <https://www.postgresql.org/docs/current/transaction-iso.html>.
- PostgreSQL Documentation, **MVCC**: <https://www.postgresql.org/docs/current/mvcc.html>.
- PostgreSQL Documentation, **Explicit Locking**: <https://www.postgresql.org/docs/current/explicit-locking.html>.
- PostgreSQL Documentation, **Routine Vacuuming**: <https://www.postgresql.org/docs/current/routine-vacuuming.html>.

## Related

- [[Database Fundamentals - Index Transactions and Sharding|Database Fundamentals Learning Map]]
- [[Database Transactions and ACID]]
- [[Database Sharding with PostgreSQL]]
