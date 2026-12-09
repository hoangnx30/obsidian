---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - database/sharding
  - postgresql
---

# Database Sharding with PostgreSQL

## What is sharding?

Sharding splits one logical dataset into multiple independent pieces called shards. Each shard stores only part of the data, usually across different database nodes.

The goal is to scale beyond the practical limits of one node: storage, write throughput, I/O, CPU, or lock contention. Sharding is not a default optimization; it adds a distributed-systems problem to database operations.

## Sharding versus related techniques

- **Partitioning** splits a table into partitions, commonly within one PostgreSQL cluster.
- **Replication** copies data to other nodes for read scaling or availability.
- **Sharding** distributes ownership of different data subsets across independent nodes.

Partitioning is often easier to operate and may be enough. Replication may solve read capacity or failover. Sharding is appropriate only when the single-node architecture is a measured bottleneck and simpler options are insufficient.

## The shard key

The shard key determines where a row lives. In a multi-tenant SaaS application, `tenant_id` is a common candidate:

```text
tenant_id -> shard_id -> database connection
```

A strong shard key usually appears in important queries, distributes data and traffic evenly, remains stable, allows a request to target one shard, and matches the application's ownership boundary.

`created_at` can be a poor key when new writes all arrive on the newest shard. A single very large tenant can also become a hot key even when the overall distribution looks balanced.

## Routing and locality

Application-level routing may look like this:

```text
API request
  -> authenticate tenant
  -> resolve tenant_id
  -> read shard map
  -> connect to the correct PostgreSQL node
  -> include tenant_id in the query predicate
```

The ideal query is single-shard:

```sql
SELECT *
FROM orders
WHERE tenant_id = 42
  AND customer_id = 1001
ORDER BY created_at DESC
LIMIT 20;
```

A query without a shard key may require scatter-gather: query many shards, merge results, and handle partial failures. Such queries are more expensive and harder to reason about.

Design schemas so related data shares the shard key. Cross-shard joins and foreign keys are difficult because the database cannot enforce them with the same local guarantees as a single-node schema.

## Distributed PostgreSQL options

An extension or distributed database layer can provide coordinator and worker behavior. This may simplify some routing and query execution, but it does not remove the need to understand distribution keys, cross-node joins, rebalancing, and operational limits. Citus is one PostgreSQL ecosystem example to study.

## Transactions across shards

A normal PostgreSQL transaction is atomic within one PostgreSQL database. It does not automatically make writes to two shards atomic.

If an operation must write to multiple shards, consider redesigning ownership so it is single-shard, using an outbox and eventual consistency, using a saga or compensating workflow, or adopting a distributed transaction protocol only when its cost is justified.

Do not claim transactional behavior for a multi-shard workflow unless its failure and recovery semantics are explicitly designed and tested.

## Rebalancing

Rebalancing moves data while keeping the system available and consistent. Questions to answer include:

- how is a shard map versioned?
- how are writes routed while data is moving?
- how are duplicates and missed rows detected?
- can a tenant be moved independently?
- how is the operation paused or rolled back?
- how are indexes, constraints, and permissions recreated?

Hashing may distribute rows evenly, but changing the shard count can be expensive. Directory-based mapping makes individual tenant movement easier but requires a strongly managed shard map.

## Operational consequences

Sharding multiplies operational work: migrations run across many nodes, backups and restores become multi-database workflows, connection pools grow, monitoring must identify shard and query fan-out, one hot shard can dominate latency, and incident response must distinguish a shard failure from an application failure.

Every query should make its distribution behavior observable: target shard, number of shards touched, rows scanned, latency, and retry/failure reason.

## When should you use sharding?

Consider sharding only after measuring that vertical scaling is insufficient, indexing and query tuning cannot solve the bottleneck, partitioning cannot contain storage or maintenance costs, replication does not solve the dominant write problem, the domain has a stable ownership key, and the team can operate a distributed data system.

Do not shard because a table might become large someday. The complexity is immediate; the benefit may be far away.

## Practice

1. Run two local PostgreSQL databases as two shards.
2. Build a small `tenant_id -> shard` router.
3. Compare single-shard and scatter-gather queries.
4. Simulate moving one tenant to another shard.
5. Inject a shard outage and document which operations can retry, degrade, or fail.

## Evidence

- PostgreSQL Documentation, **Table Partitioning**: <https://www.postgresql.org/docs/current/ddl-partitioning.html>.
- PostgreSQL Documentation, **High Availability, Load Balancing, and Replication**: <https://www.postgresql.org/docs/current/high-availability.html>.
- Citus Documentation, **Distributed PostgreSQL**: <https://docs.citusdata.com/en/stable/>.

## Related

- [[Database Fundamentals - Index Transactions and Sharding|Database Fundamentals Learning Map]]
- [[Database Indexes — How They Work and When to Use Them]]
- [[Database Transactions and ACID]]
- [[PostgreSQL MVCC and Transaction Isolation]]
