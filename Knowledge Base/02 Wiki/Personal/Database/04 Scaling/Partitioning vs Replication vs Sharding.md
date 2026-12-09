---
type: synthesis
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - scaling
---

# Partitioning vs Replication vs Sharding

| Technique | What changes? | Primary benefit | Main cost |
|---|---|---|---|
| Partitioning | One logical table is split inside a cluster. | Manageability, pruning, retention. | Partition planning and maintenance. |
| Replication | Copies of the same data exist on other nodes. | Availability, read scaling, recovery. | Lag, failover, duplicate capacity. |
| Sharding | Different nodes own different data subsets. | Write/storage scale beyond one node. | Routing, cross-shard consistency, rebalancing. |

## Decision sequence

1. Fix the query and schema design first.
2. Add the right indexes and measure plans.
3. Use partitioning for table size, retention, and maintenance boundaries.
4. Use replication for read capacity, failover, or recovery.
5. Use sharding only when one node remains the measured bottleneck and the domain has a stable ownership key.

## Common mistakes and why they happen

- **Using sharding to solve a slow query**: distribution adds network and routing cost; an index or query rewrite may solve the original issue more simply.
- **Using replication to solve write throughput**: replicas copy writes rather than dividing write ownership.
- **Using partitioning without pruning predicates**: the query still scans many partitions, so the complexity does not reduce work.
- **Treating all three as interchangeable**: they change different dimensions of the system and have different consistency behavior.

## Related

- [[Partitioning in PostgreSQL|Partitioning]]
- [[Replication in PostgreSQL|Replication]]
- [[Sharding in PostgreSQL|Sharding]]
- [[../index|Database Study Area]]
