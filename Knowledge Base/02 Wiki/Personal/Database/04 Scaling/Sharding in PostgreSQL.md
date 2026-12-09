---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - scaling
  - sharding
  - postgresql
---

# Sharding in PostgreSQL

## What sharding is

Sharding splits one logical dataset into independent subsets called shards. Each shard owns part of the data, often on a separate PostgreSQL node.

The goal is to exceed the practical limits of one node: storage, write throughput, I/O, CPU, or lock contention. Sharding adds distributed-systems complexity and should follow measurement, not anticipation.

## Before using sharding

Confirm all of the following:

1. The bottleneck is measured and cannot be solved by query tuning, indexes, vertical scaling, partitioning, or replication.
2. The domain has a stable ownership key such as `tenant_id`.
3. Most important requests can be routed to one shard.
4. Cross-shard joins, aggregates, uniqueness, and transactions have explicit semantics.
5. The team has a migration, rebalancing, backup, restore, monitoring, and incident-response plan.

If these answers are unclear, sharding is likely to create more risk than capacity.

## Shard keys

The shard key decides where a row lives. In a SaaS application, `tenant_id` is often a strong candidate:

```text
tenant_id -> shard_id -> PostgreSQL connection
```

A good key appears in important queries, distributes data and traffic, remains stable, allows single-shard routing, and matches the ownership boundary.

## Routing and query locality

The ideal query includes the shard key:

```sql
SELECT * FROM orders
WHERE tenant_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

A query without it may require scatter-gather: send the query to many shards, merge results, and handle partial failures. Cross-shard joins, aggregates, and global uniqueness are harder to implement and operate.

## Transactions across shards

A normal PostgreSQL transaction is atomic within one database, not across two independent shards. Use single-shard ownership, an outbox/eventual-consistency design, a saga, or a distributed transaction only when its failure semantics are understood and tested.

## Rebalancing

Rebalancing moves data while accepting new reads and writes. It requires a versioned shard map, a dual-read or migration protocol, duplicate/missing-row detection, pause/rollback behavior, and careful recreation of indexes and permissions.

Hashing may distribute rows well, but changing the shard count can require moving many rows. Directory-based tenant mapping makes individual moves easier but creates another critical service.

## Common mistakes and why they happen

- **Choosing `created_at` as the only key**: new writes concentrate on the newest shard, creating a hot shard.
- **Choosing a key absent from normal queries**: requests cannot route directly and become scatter-gather.
- **Ignoring large tenants/hot keys**: average distribution can look healthy while one tenant saturates a shard.
- **Assuming cross-shard transactions are ordinary transactions**: failure can leave partial success unless a distributed protocol or compensation exists.
- **Sharding before optimizing queries**: distributed complexity can hide a fixable index or query-plan problem.
- **Ignoring migration and backup**: the system may scale writes but become impossible to move, restore, or audit safely.

## When to use it

Consider sharding only after vertical scaling, indexing, query tuning, partitioning, and replication have been evaluated against measured bottlenecks. The domain must have a stable ownership key, acceptable cross-owner semantics, and an operations team ready for distributed data management.

## Related

- [[Partitioning in PostgreSQL|Partitioning]]
- [[Replication in PostgreSQL|Replication]]
- [[Partitioning vs Replication vs Sharding|Comparison]]
- [[../../Algorithms/Hash Tables and Hash Indexing|Hashing mechanics]]
- [[../03 Transactions and Concurrency/Database Transactions and ACID Deep Dive|Transactions and ACID]]

## Evidence

- PostgreSQL Documentation, **Table Partitioning**: <https://www.postgresql.org/docs/current/ddl-partitioning.html>.
- Citus Documentation, **Distributed PostgreSQL**: <https://docs.citusdata.com/en/stable/>.
