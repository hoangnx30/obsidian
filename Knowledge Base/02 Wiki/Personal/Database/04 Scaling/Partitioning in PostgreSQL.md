---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - scaling
  - partitioning
  - postgresql
---

# Partitioning in PostgreSQL

## What partitioning is

Partitioning splits one logical table into smaller physical tables called partitions. The application still queries the parent table, while PostgreSQL routes rows to partitions according to a partition key.

Partitioning is usually a single-cluster technique. It can improve manageability and query pruning, but it does not automatically provide multiple-node write scaling.

## Partitioning strategies

- **Range**: time periods or numeric intervals; common for event and audit tables.
- **List**: explicit groups such as region or status.
- **Hash**: distribute rows across a fixed number of partitions.

Example:

```sql
CREATE TABLE events (
  id bigint,
  created_at timestamptz NOT NULL,
  payload jsonb
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2026_11
PARTITION OF events
FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
```

## Partition pruning

When a query includes a predicate on the partition key, PostgreSQL can skip partitions that cannot contain matching rows. This reduces the amount of data scanned.

```sql
SELECT * FROM events
WHERE created_at >= '2026-11-01'
  AND created_at < '2026-12-01';
```

Pruning is not guaranteed if the query hides the key behind an incompatible expression, lacks a useful predicate, or the planner cannot prove which partitions are relevant.

## Operational benefits

- drop or detach old time partitions quickly;
- vacuum and index smaller physical tables;
- isolate maintenance and retention operations;
- reduce scans when partition pruning works;
- distribute hot data across partitions with hash/list schemes.

## Limits

Partitioning does not fix a bad query, remove the need for indexes, or make cross-partition joins free. Too many partitions can increase planning time and operational overhead. A partition key that does not match query patterns may add complexity without reducing work.

## Common mistakes and why they happen

- **Partitioning every table**: partitioning has routing, planning, and maintenance overhead; small tables rarely benefit.
- **Choosing a key that queries do not filter on**: no pruning occurs, so the query still touches many partitions.
- **Creating too many tiny partitions**: the planner and maintenance system must manage many objects, increasing planning and operational cost.
- **Forgetting the default/future partition path**: new rows can fail to insert when no partition accepts the key.
- **Assuming partitioning replaces indexes**: pruning removes whole partitions, but indexes may still be needed inside each selected partition.

## When to use it

Use partitioning for very large tables with natural lifecycle boundaries, predictable retention, or queries that filter strongly on a partition key. Start with a measured reason such as maintenance time, scan volume, or retention cost.

## Related

- [[Replication in PostgreSQL|Replication]]
- [[Sharding in PostgreSQL|Sharding]]
- [[Partitioning vs Replication vs Sharding|Comparison]]
- [[../02 Index Access Methods/index|Index Access Methods]]

## Evidence

- PostgreSQL Documentation, **Table Partitioning**: <https://www.postgresql.org/docs/current/ddl-partitioning.html>.
