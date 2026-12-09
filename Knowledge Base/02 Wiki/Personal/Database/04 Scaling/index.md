---
type: index
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - scaling
  - postgresql
---

# Scaling and Data Distribution

This section explains how to scale a PostgreSQL system and how to choose between local and distributed techniques.

| Page | Focus |
|---|---|
| [[Partitioning in PostgreSQL|Partitioning]] | Splitting one logical table into partitions, pruning, maintenance, and limits. |
| [[Replication in PostgreSQL|Replication]] | Copies of data, read scaling, failover, and consistency boundaries. |
| [[Sharding in PostgreSQL|Sharding]] | Shard keys, routing, cross-shard operations, rebalancing, and operations. |
| [[Partitioning vs Replication vs Sharding|Comparison]] | Choosing the least complex solution that solves the measured bottleneck. |

## Related sections

- [[../02 Index Access Methods/index|Index Access Methods]]
- [[../03 Transactions and Concurrency/index|Transactions and Concurrency]]
