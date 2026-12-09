---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - database/indexes
  - postgresql
---

# Database Indexes — How They Work and When to Use Them

## What is an index?

An index is a separate data structure that helps a database locate rows without inspecting every row in a table. It is similar to a book index: the database finds candidate row locations from a key, then fetches the table rows.

An index is not a free performance improvement. It adds storage, memory pressure, and write work. Every insert, delete, or update that changes an indexed value may also update the index.

## How an index works

For this query:

```sql
SELECT * FROM orders WHERE customer_id = 42;
```

without a useful index, PostgreSQL may perform a sequential scan. With an index on `customer_id`, it can navigate the index, find matching row locations, fetch the table rows, apply remaining filters, and return the result.

The index is most useful when it reduces the amount of data that must be inspected. If a query returns a large percentage of the table, a sequential scan may be cheaper.

## B-tree and composite indexes

PostgreSQL's default B-tree supports equality, ranges, and ordering:

```sql
CREATE INDEX idx_orders_customer_created_at
ON orders (customer_id, created_at DESC);
```

This is a good candidate for:

```sql
SELECT *
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

Column order matters. With `(customer_id, created_at)`, the leading `customer_id` narrows the search first, while `created_at` can support ordering or a range within that customer. A query filtering only on `created_at` may not benefit as much.

A useful starting heuristic is equality columns first, followed by range and sort columns. Always verify with the actual plan because workload, selectivity, and data distribution matter.

## Important index types

- **B-tree**: equality, ranges, and sorting; the default choice.
- **Hash**: equality-only use cases; less commonly the best choice.
- **GIN**: arrays, `jsonb`, and full-text-like multi-value searches.
- **GiST/SP-GiST**: specialized operator classes, geometric and search structures.
- **BRIN**: huge tables where values correlate with physical row order, such as append-only time-series data.

## Partial, expression, and covering indexes

A partial index indexes only rows matching a predicate:

```sql
CREATE INDEX idx_open_orders_customer
ON orders (customer_id, created_at DESC)
WHERE status = 'open';
```

Use it when queries repeatedly target a stable subset and include the predicate.

An expression index indexes a computed expression:

```sql
CREATE INDEX idx_users_lower_email
ON users (lower(email));
```

The query must use a matching expression:

```sql
SELECT * FROM users WHERE lower(email) = lower('A@EXAMPLE.COM');
```

An index with `INCLUDE` columns can sometimes support an index-only scan, but it is not a free replacement for table storage. Visibility checks and table state still matter.

## How to decide whether an index is needed

Start from a real slow query:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE customer_id = 42;
```

Compare estimated rows with actual rows, sequential versus index scans, execution time, buffer hits/reads, and whether random table access dominates.

An index may not help when the table is small, the predicate matches most rows, statistics are stale, an expression prevents a match, or the real bottleneck is a join, sort, network transfer, or application behavior.

## When to use indexes

Use an index when a query pattern is frequent and selective enough to justify maintenance cost. Common candidates include primary keys, unique business identifiers, foreign keys used in joins, tenant/time filters, status queues, and stable pagination columns.

Do not create an index merely because a column exists. Measure before and after, and remove unused indexes carefully after observing production-like traffic.

## Common mistakes and why

- **Indexing every column**: every write must maintain more structures, so write latency, storage, vacuum work, and cache pressure increase even when most indexes are rarely used.
- **Indexing a low-selectivity column alone**: if a predicate matches a large fraction of the table, fetching rows through the index can cost more than one sequential scan.
- **Ignoring write amplification**: an index speeds reads by doing work ahead of time; that work is paid again on every relevant insert, update, and delete.
- **Creating overlapping composite indexes**: similar indexes consume space and write time while providing little additional plan choice; measure usage before keeping both.
- **Trusting estimates without representative data**: the planner chooses from statistics, so skewed or stale data can make a plan look good in development and fail in production.
- **Using deep offset pagination**: the database still walks and discards earlier rows; keyset pagination can seek from the last seen key instead.

## Practice

1. Generate one million `orders` rows.
2. Compare a customer-history query before and after a composite index.
3. Create an index for open orders only and compare its size with a full index.
4. Change the data distribution, run `ANALYZE`, and observe the plan.
5. Compare offset pagination with keyset pagination using `(created_at, id)`.

## Evidence

- PostgreSQL Documentation, **Indexes**: <https://www.postgresql.org/docs/current/indexes.html>.
- PostgreSQL Documentation, **Index Types**: <https://www.postgresql.org/docs/current/indexes-types.html>.
- PostgreSQL Documentation, **Using EXPLAIN**: <https://www.postgresql.org/docs/current/using-explain.html>.

## Related

- [[Database Fundamentals - Index Transactions and Sharding|Database Fundamentals Learning Map]]
- [[Database Transactions and ACID]]
- [[Database Sharding with PostgreSQL]]
