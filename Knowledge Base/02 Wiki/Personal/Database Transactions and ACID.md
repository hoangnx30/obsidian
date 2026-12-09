---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - database/transactions
  - postgresql
---

# Database Transactions and ACID

## What is a transaction?

A transaction is a group of database operations treated as one logical unit. The application intends either all operations to become visible or none of them to become visible.

For a money transfer:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100000
WHERE id = 1 AND balance >= 100000;

-- The application must verify that exactly one row was debited.

UPDATE accounts
SET balance = balance + 100000
WHERE id = 2;

COMMIT;
```

If validation fails or an unexpected error occurs, use `ROLLBACK`.

## ACID explained

- **Atomicity**: the whole transaction succeeds or is rolled back. It does not automatically include email, HTTP calls, file uploads, or external payment providers.
- **Consistency**: after commit, constraints and invariants known to the database remain valid. It does not mean the database understands every business rule automatically.
- **Isolation**: concurrent transactions do not observe intermediate states in a way that violates the chosen isolation level.
- **Durability**: after a successful commit, data remains protected through crashes to the level promised by the configured system.

For external side effects, use an outbox, idempotency keys, durable job state, or compensating actions.

## Transaction boundaries

Choose a transaction boundary around one business invariant or state transition. A good transaction is usually short enough to release locks quickly, complete enough to preserve the invariant, independent of slow external calls, and explicit about retry behavior.

Avoid holding a transaction open while calling an external API. Commit durable intent, publish an outbox event, and let a worker perform the external action with idempotency.

## Constraints versus application checks

This is unsafe by itself:

```text
request A: check that the email is unused
request B: check that the email is unused
request A: insert
request B: insert
```

Both requests can pass the check. A unique constraint is the final authority:

```sql
ALTER TABLE users ADD CONSTRAINT users_email_unique UNIQUE (email);
```

The application should handle the conflict as a normal outcome.

## Locks and deadlocks

To protect an existing row while calculating a change:

```sql
SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;
```

Locks can create contention. Deadlocks occur when transaction A waits for B while B waits for A. Reduce the risk by locking resources in a consistent order, keeping transactions short, avoiding unnecessary locks, and retrying after a detected deadlock.

## Retries and idempotency

Retrying is safe only if repeating the business operation is safe. Use unique idempotency keys, deterministic state transitions, version checks or compare-and-set updates, and an outbox for messages that must be published after commit.

Do not blindly retry a payment charge or another external side effect without an idempotency contract.

## When to use transactions

Use a transaction when multiple changes must preserve one invariant, such as creating an order and its items, reserving inventory, updating a balance and audit record, changing workflow state and appending an outbox event, or replacing a record while preserving a unique identity.

A transaction is not automatically needed for every single read. It becomes important when a read and later write must be based on one consistent decision.

## Common mistakes and why

- **Making the transaction too large**: locks and snapshots live longer, increasing contention, bloat pressure, and deadlock probability.
- **Calling external APIs inside a transaction**: network latency holds database resources and a remote timeout creates a difficult retry decision.
- **Checking an invariant only in application code**: concurrent requests can pass the same check; a constraint or atomic update provides the race-safe boundary.
- **Retrying non-idempotent work blindly**: a client timeout may happen after commit, so retrying can duplicate an order or charge unless an idempotency key exists.
- **Assuming ACID covers the whole workflow**: database atomicity ends at the database boundary; external systems need an outbox, compensation, or their own idempotency protocol.

## Practice

1. Implement a transfer and verify the affected-row count.
2. Add a unique idempotency key and send the same request twice.
3. Reproduce a deadlock with two sessions, then fix lock ordering.
4. Add an outbox row in the same transaction as an order and process it asynchronously.
5. Kill a client after commit and reason about whether retrying could create a duplicate.

## Evidence

- PostgreSQL Documentation, **Transactions**: <https://www.postgresql.org/docs/current/tutorial-transactions.html>.
- PostgreSQL Documentation, **Explicit Locking**: <https://www.postgresql.org/docs/current/explicit-locking.html>.
- PostgreSQL Documentation, **Constraints**: <https://www.postgresql.org/docs/current/ddl-constraints.html>.

## Related

- [[Database Fundamentals - Index Transactions and Sharding|Database Fundamentals Learning Map]]
- [[PostgreSQL MVCC and Transaction Isolation]]
- [[Database Indexes — How They Work and When to Use Them]]
