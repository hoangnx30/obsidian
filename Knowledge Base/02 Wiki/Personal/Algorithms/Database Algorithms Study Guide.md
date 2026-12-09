---
type: synthesis
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - algorithms
  - database
---

# Database Algorithms Study Guide

For every database feature, ask:

1. What problem does the data structure solve?
2. What is its CPU, memory, storage, and page-I/O cost?
3. Which query operators does it support?
4. What happens during insert, update, delete, split, merge, or cleanup?
5. What workload makes it a poor choice?

| Structure | Database use |
|---|---|
| B-tree | Ordered index, equality, range, and sorting. |
| Hash table | Equality lookup and some routing strategies. |
| Heap/page layout | Table storage and tuple placement. |
| Bloom filter | Probabilistic “definitely not present” checks in some engines. |
| LSM tree | Write-optimized storage engines with immutable runs and compaction. |
| Heap | Priority queues, scheduling, and top-N strategies. |

Database complexity is not only Big-O over CPU operations. Ten random page reads can be slower than a sequential scan over more rows. This is why database indexes have page-aware node sizes, caching behavior, and cost-based planners.

## Related

- [[B-Tree Data Structure|B-tree]]
- [[Hash Tables and Hash Indexing|Hash tables]]
- [[../Database/02 Index Access Methods/PostgreSQL Index Types — B-tree, GIN, GiST, BRIN, and Hash|PostgreSQL index types]]
- [[../Database/index|Database Study Area]]
