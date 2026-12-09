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
  - b-tree
---

# B-tree Data Structure

## What problem does it solve?

A database needs ordered lookup over data much larger than memory. A plain binary search tree can become unbalanced, while a linked list requires scanning many values. A B-tree keeps keys ordered while keeping its height small and its nodes large enough to match storage pages.

The result is efficient equality lookup, range lookup, and ordered traversal with approximately `O(log_B N)` page accesses, where `B` is the branching factor.

## Shape

Each node contains sorted keys and pointers to child nodes:

```text
                 [40 | 80]
                /    |     \
          [10|20] [50|60] [90|100]
```

All leaves are at the same depth. Real database nodes contain many keys, not just two, so the tree stays shallow.

## Search

To find key `60`, search the root, follow the child range between `40` and `80`, search the leaf, and follow the row pointer or tuple identifier.

Each page eliminates many possible branches, so page reads grow slowly as the table grows.

## Insert, split, and delete

Insertion descends to a leaf, inserts the key, and splits a full page. A separator key is promoted to the parent; a root split can create a new root. Splits preserve balance but cause page writes and possible fragmentation.

Deletion removes a key or replaces an internal separator. A sparse node may borrow from a sibling or merge. Database implementations use practical cleanup strategies rather than eager textbook rebalancing for every operation.

## Why B-trees fit databases

- high fan-out keeps height low;
- nodes align with disk or memory pages;
- sorted leaves support range scans and `ORDER BY`;
- sequential leaf traversal is efficient for ranges;
- updates affect a bounded path rather than the whole table.

## PostgreSQL connection

PostgreSQL's default index access method is B-tree:

```sql
CREATE INDEX idx_orders_customer_created_at
ON orders (customer_id, created_at DESC);
```

This explains why PostgreSQL can find one customer's newest orders without scanning every order when the query shape matches the key order.

## Common mistakes and why

- **Treating B-tree as a universal index**: B-tree is not ideal for every operator, such as multi-value containment or some spatial searches; choose by query operator.
- **Ignoring key order**: a composite index can be ineffective when the query does not constrain its leading columns.
- **Assuming `O(log N)` means always fast**: real cost is page I/O, cache state, row fetching, and selectivity, not only comparisons.
- **Ignoring splits and write cost**: frequent random inserts and updates can create page work and bloat.

## Practice

1. Implement a small in-memory B-tree and log every split.
2. Measure height as branching factor changes.
3. Compare a binary search tree, B-tree, and sorted array.
4. Run PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` for equality and range queries.

## Related

- [[../Database/02 Index Access Methods/PostgreSQL Index Types — B-tree, GIN, GiST, BRIN, and Hash|PostgreSQL index types]]
- [[Hash Tables and Hash Indexing|Hash tables]]
- [[../Database/02 Index Access Methods/index|Index Access Methods]]

## Evidence

- PostgreSQL Documentation, **Indexes**: <https://www.postgresql.org/docs/current/indexes.html>.
- PostgreSQL Documentation, **Index Types**: <https://www.postgresql.org/docs/current/indexes-types.html>.
