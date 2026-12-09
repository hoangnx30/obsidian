---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - postgresql
  - indexes
---

# PostgreSQL Index Types — B-tree, GIN, GiST, BRIN, and Hash

## How to choose an access method

Choose an index type from the operators and data shape of real queries, not from the column type alone. Start with `EXPLAIN (ANALYZE, BUFFERS)`, representative data, and the write cost.

## Before using an index type

Answer these questions first:

1. What exact query and operator must be accelerated: equality, range, ordering, containment, text search, or spatial search?
2. How selective is the predicate, and how many rows will the query actually return?
3. Is the data physically ordered in a way that makes BRIN useful?
4. How frequently are the indexed columns written?
5. Does `EXPLAIN (ANALYZE, BUFFERS)` show that the index reduces real execution cost?

An index type is a workload decision. A technically valid index can still be harmful when it increases write cost without improving the important query.

## Common mistakes and why

- **Choosing an index from the column type alone**: the correct access method depends on query operators, selectivity, data distribution, and physical order—not only whether a column is text, JSON, an array, or a timestamp.
- **Creating an index without checking the query plan**: PostgreSQL may correctly ignore it when a sequential scan is cheaper, so the index can add write cost without improving latency.
- **Using B-tree for every workload**: B-tree is a strong default, but containment, multi-value, spatial, and physically ordered workloads may need GIN, GiST/SP-GiST, or BRIN.
- **Using GIN without considering write cost**: one row can create many index entries, so write-heavy tables may experience higher maintenance cost.
- **Using BRIN on randomly ordered data**: BRIN relies on correlation between physical block order and column values; without that correlation, its summaries are too broad to narrow the scan effectively.
- **Adding overlapping indexes**: similar indexes consume storage, cache, and write bandwidth while offering little additional benefit.
- **Benchmarking with unrealistic data**: a plan that works on a small or uniform dataset may fail when production data is skewed or much larger.

For general index design, see [[../../Database Indexes — How They Work and When to Use Them|Database Indexes — How They Work and When to Use Them]].

| Type | Best fit | Main limitation |
|---|---|---|
| B-tree | Equality, ranges, sorting, uniqueness | Can be large and expensive to maintain. |
| Hash | Equality only | No range or ordering support. |
| GIN | `jsonb`, arrays, multi-value containment, text search | Larger writes and pending-list/maintenance considerations. |
| GiST | Extensible operator classes, geometric/range similarity | Behavior depends heavily on operator class. |
| SP-GiST | Partitioned search structures such as tries or non-balanced spaces | Specialized data distributions. |
| BRIN | Huge physically ordered tables | Lossy summaries; rows still need rechecking. |

## B-tree

B-tree stores ordered keys in balanced, high-fanout pages. It supports `=`, ranges, ordering, and many uniqueness constraints. It is the default starting point for most scalar columns.

```sql
CREATE INDEX idx_orders_customer_created_at
ON orders (customer_id, created_at DESC);
```

Read [[../../Algorithms/B-Tree Data Structure|B-tree Data Structure]] for the algorithm itself.

## Hash

Hash indexes map equality keys to hash buckets. They can be appropriate for equality-only workloads, but B-tree is usually more flexible and often already fast enough.

```sql
CREATE INDEX idx_users_external_id_hash
ON users USING hash (external_id);
```

Read [[../../Algorithms/Hash Tables and Hash Indexing|Hash Tables and Hash Indexing]] for collision and bucket mechanics.

## GIN

GIN, or Generalized Inverted Index, maps many values inside one row to the rows containing them. It is useful for arrays and `jsonb` containment:

```sql
CREATE INDEX idx_documents_metadata
ON documents USING gin (metadata);

SELECT * FROM documents
WHERE metadata @> '{"language":"en"}';
```

GIN is powerful for containment but can have higher write cost because one row can create many index entries.

## GiST and SP-GiST

GiST is a framework for balanced search structures with operator classes for ranges, geometric types, and similarity-like operations. SP-GiST supports partitioned, often non-balanced structures such as tries and certain spatial partitioning strategies.

The key lesson is that the access method and operator class work together. Read the operator-class documentation for the data type and query operators rather than assuming every GiST index behaves the same way.

## BRIN

BRIN stores summaries for ranges of physically adjacent table blocks. It is small and useful when the column value correlates with physical order, for example an append-only event table whose timestamps increase with insertion order.

```sql
CREATE INDEX idx_events_created_at_brin
ON events USING brin (created_at);
```

BRIN is lossy: it identifies block ranges that may contain matches, and PostgreSQL rechecks rows. It is not a replacement for B-tree on a small, randomly ordered table.

## Decision process

1. Write the query and identify its operators.
2. Check the data shape and physical correlation.
3. Choose a candidate access method.
4. Load representative data.
5. Compare plans, latency, buffer reads, index size, and write throughput.
6. Recheck behavior after data distribution changes.

## Related

- [[../../Algorithms/B-Tree Data Structure|B-tree internals]]
- [[../../Algorithms/Hash Tables and Hash Indexing|Hash internals]]
- [[../../Database Indexes — How They Work and When to Use Them|Index design]]
- [[../02 Index Access Methods/index|Index Access Methods]]

## Evidence

- PostgreSQL Documentation, **Index Types**: <https://www.postgresql.org/docs/current/indexes-types.html>.
- PostgreSQL Documentation, **GIN**: <https://www.postgresql.org/docs/current/gin.html>.
- PostgreSQL Documentation, **GiST**: <https://www.postgresql.org/docs/current/gist.html>.
- PostgreSQL Documentation, **BRIN**: <https://www.postgresql.org/docs/current/brin.html>.
