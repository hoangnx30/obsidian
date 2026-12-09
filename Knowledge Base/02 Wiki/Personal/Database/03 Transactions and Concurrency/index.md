---
type: index
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - concurrency
  - postgresql
---

# Transactions and Concurrency

This section explains how a database preserves correctness while requests run concurrently.

| Page                                         | Focus                   |                                                                                      |
| -------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------ |
| [[Database Transactions and ACID Deep Dive   | Transactions and ACID]] | Transaction boundaries, invariants, constraints, retries, and external side effects. |
| [[Locking Mechanisms in PostgreSQL           | Locking mechanisms]]    | Row/table/advisory/predicate locks, compatibility, deadlocks, and lock choice.       |
| [[Isolation Levels and Concurrency Anomalies | Isolation levels]]      | Read Committed, Repeatable Read, Serializable, and anomalies.                        |
| [[MVCC in PostgreSQL                         | MVCC]]                  | Tuple versions, snapshots, visibility, vacuum, and bloat.                            |

## Related sections

- [[../../Algorithms/index|Algorithms and Data Structures]]
- [[../04 Scaling/index|Scaling and Data Distribution]]
