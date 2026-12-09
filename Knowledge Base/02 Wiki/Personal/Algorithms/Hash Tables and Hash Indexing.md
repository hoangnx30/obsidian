---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - algorithms
  - data-structures
  - database
  - hashing
---

# Hash Tables and Hash Indexing

## What problem does hashing solve?

Hashing maps a key to a bucket so an equality lookup can go directly to a small candidate set:

```text
hash(key) -> bucket number -> candidate entries
```

With a good distribution, lookup is approximately `O(1)` on average in memory. It is not naturally ordered, so it does not support efficient range traversal or sorted output.

## Hash table mechanics

Different keys can collide. Implementations handle collisions with chaining or open addressing, and resize when the load factor grows. A poor hash function creates hot buckets and approaches linear search.

## PostgreSQL hash index

A hash index organizes entries by hash value and is designed for equality predicates:

```sql
CREATE INDEX idx_users_external_id_hash
ON users USING hash (external_id);

SELECT * FROM users WHERE external_id = 'abc-123';
```

It does not provide the ordered structure needed for `<`, `>`, `ORDER BY`, or efficient range scans.

## Hash versus B-tree

| Question | Hash | B-tree |
|---|---|---|
| Equality lookup | Good | Good |
| Range lookup | Not suitable | Good |
| Ordered results | Not suitable | Good |
| General default | Rarely | Usually |

B-tree is often better even for equality because it supports more query shapes and uniqueness semantics. Choose hash only when equality dominates and measurements justify it.

## Hash index versus hash sharding

Do not confuse a hash index with hash-based sharding. A hash index chooses a bucket inside one index. Hash sharding chooses a database node:

```text
hash(tenant_id) -> shard_id
```

They use similar mathematics but solve different problems and have different failure and rebalancing behavior.

## Common mistakes and why

- **Using hash for range queries**: hashing destroys order, so nearby values are scattered across buckets.
- **Assuming average `O(1)` is a guarantee**: collisions, skew, cache misses, and I/O can make lookup slower.
- **Ignoring resizing**: changing bucket capacity can require rehashing or migration work.
- **Confusing hash indexes with sharding**: one optimizes lookup inside a node; the other distributes ownership across nodes.

## Practice

1. Implement chaining and open addressing.
2. Measure collision rate as load factor changes.
3. Compare PostgreSQL B-tree and Hash indexes for equality lookup.
4. Simulate hash-based tenant routing and observe what happens when shard count changes.

## Related

- [[B-Tree Data Structure|B-tree]]
- [[../Database/02 Index Access Methods/PostgreSQL Index Types — B-tree, GIN, GiST, BRIN, and Hash|PostgreSQL index types]]
- [[../Database/04 Scaling/Sharding in PostgreSQL|Database sharding]]
- [[index|Algorithms and Data Structures]]

## Evidence

- PostgreSQL Documentation, **Index Types**: <https://www.postgresql.org/docs/current/indexes-types.html>.
