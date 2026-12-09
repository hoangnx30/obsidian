---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - transactions
  - acid
  - postgresql
---

# Database Transactions and ACID — Deep Dive

## Transaction model

A transaction groups database operations into one logical state transition. The boundary should include every write required to preserve one invariant, but exclude slow external calls.

## Before using a transaction

Define these things explicitly:

1. Which business invariant must remain true?
2. Which reads and writes must succeed or fail together?
3. What is inside the database transaction boundary?
4. What happens if the client disconnects after commit?
5. Which operations need idempotency or retry handling?
6. Which external effects must be delivered through an outbox or compensating workflow?

The important question is not “can I wrap this code in `BEGIN` and `COMMIT`?” It is “what correctness guarantee does this boundary provide, and what happens outside it?”

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100000
WHERE id = 1 AND balance >= 100000;

-- The application checks the affected-row count.

UPDATE accounts
SET balance = balance + 100000
WHERE id = 2;

COMMIT;
```

## ACID in practice

- **Atomicity** protects the database transaction, not email, HTTP, storage, or payment side effects.
- **Consistency** means committed data satisfies database-enforced constraints and the transaction's explicit invariants.
- **Isolation** controls what concurrent transactions can see; it is implemented through snapshots, locks, and conflict detection.
- **Durability** depends on WAL, storage, synchronous settings, replication, backups, and recovery testing.

## Constraints are part of correctness

Application checks can race. Put final invariants in constraints where possible:

```sql
ALTER TABLE orders
ADD CONSTRAINT orders_total_non_negative CHECK (total_cents >= 0);

CREATE UNIQUE INDEX one_order_per_request
ON orders (tenant_id, idempotency_key);
```

The application should treat a constraint conflict as a valid result to handle.

## Commit boundaries and external effects

Do not hold a database transaction open while waiting for a remote API. Instead:

1. write the durable business state and an outbox record in one transaction;
2. commit;
3. let a worker deliver the external event;
4. retry delivery with an idempotency key;
5. record success or a durable failure state.

This creates an explicit boundary between database atomicity and distributed side effects.

## Retry design

Retries are required for some deadlocks and serialization failures. A retry is safe only if the operation is idempotent or can detect that it already completed. Use request IDs, unique keys, version checks, deterministic transitions, and bounded backoff.

## When to use a transaction

Use one when multiple changes must preserve one invariant: order plus items, inventory reservation, balance plus audit, workflow state plus outbox, or a unique replacement operation.

## Related

- [[Locking Mechanisms in PostgreSQL|Locking mechanisms]]
- [[Isolation Levels and Concurrency Anomalies|Isolation levels]]
- [[MVCC in PostgreSQL|MVCC]]
- [[../../Database Transactions and ACID|Transaction summary]]

## Evidence

- PostgreSQL Documentation, **Transactions**: <https://www.postgresql.org/docs/current/tutorial-transactions.html>.
- PostgreSQL Documentation, **Constraints**: <https://www.postgresql.org/docs/current/ddl-constraints.html>.
