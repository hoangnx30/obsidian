---
type: synthesis
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - postgresql
  - learning
---

# Database Fundamentals — Learning Map

This is the entry point for a structured study of database internals and scaling. The detailed curriculum now lives under [[Database/index|Database Study Area]], organized by algorithms, index access methods, concurrency, and scaling.

## Core topics

| Topic | Focus |
|---|---|
| [[Database Indexes — How They Work and When to Use Them]] | Search structures, query planning, index design, and read/write trade-offs. |
| [[Database Transactions and ACID]] | Atomicity, consistency, isolation, durability, transaction boundaries, and failure handling. |
| [[PostgreSQL MVCC and Transaction Isolation]] | Snapshots, tuple versions, locks, concurrency anomalies, and isolation levels in PostgreSQL. |
| [[Database Sharding with PostgreSQL]] | Shard keys, routing, cross-shard operations, rebalancing, and operational trade-offs. |

## Deep-dive curriculum

- [[Algorithms/index|Algorithms and Data Structures]]
- [[Database/02 Index Access Methods/index|Index Access Methods]]
- [[Database/03 Transactions and Concurrency/index|Transactions and Concurrency]]
- [[Database/04 Scaling/index|Scaling and Data Distribution]]

## How the topics connect

For any database use case, reason through this chain:

```text
Business invariant
  -> transaction boundary
  -> isolation and locking
  -> query shape
  -> index and query plan
  -> partition or shard key
  -> failure, retry, and observability
```

Indexes optimize how data is found. Transactions protect how data changes. MVCC and isolation define what concurrent transactions can see. Sharding determines where data lives when one database node is no longer enough.

## Suggested learning order

1. [[Database Indexes — How They Work and When to Use Them]]
2. [[Database Transactions and ACID]]
3. [[PostgreSQL MVCC and Transaction Isolation]]
4. [[Database Sharding with PostgreSQL]]

## Practical project

Build a small order service in PostgreSQL:

- add one million orders and inspect query plans;
- design indexes for customer history and open orders;
- create an atomic order-and-outbox transaction;
- reproduce a lost update, deadlock, and serialization failure;
- partition events by month;
- simulate `tenant_id -> shard` routing with two local databases.

## Evidence

- PostgreSQL Documentation: <https://www.postgresql.org/docs/current/> (accessed 2026-11-22).
- User-provided context: this learning map was requested for personal study.

## Related

- [[02 Wiki/Personal/Personal Knowledge Map|Personal Knowledge Map]]
- [[02 Wiki/Projects/Receiptify/database-schema|Receiptify database schema]]
- [[02 Wiki/Projects/Receiptify/database-flows|Receiptify database flows]]
