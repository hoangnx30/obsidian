---
type: concept
status: active
created: 2026-11-22
updated: 2026-11-22
tags:
  - knowledge-base/personal
  - database
  - scaling
  - replication
  - postgresql
---

# Replication in PostgreSQL

## What replication is

Replication copies database changes from a primary to one or more standby or read-replica nodes. It can improve availability, disaster recovery, and read capacity.

Replication is not sharding: replicas contain copies of the same logical data rather than different ownership ranges.

## What it helps with

- failover and standby recovery;
- read-heavy workloads routed to replicas;
- backups and disaster recovery workflows;
- isolating analytics or reporting reads from the primary.

Replication does not automatically scale writes. All writes still have an authority/ordering path, usually the primary.

## Consistency boundary

Asynchronous replicas can lag. A read immediately after a write may go to a replica that has not replayed the write yet. Applications must choose whether a read requires:

- the latest primary state;
- bounded staleness;
- read-your-writes routing;
- eventual consistency.

Synchronous replication reduces some durability risk but can increase write latency and availability sensitivity.

## Common mistakes and why they happen

- **Treating a replica as automatically current**: asynchronous replay creates a visible lag window.
- **Sending every read to replicas**: read-after-write flows may show stale data and confuse users.
- **Calling replication a write-scaling solution**: copies do not divide write ownership.
- **Ignoring failover semantics**: promotion can create a new write authority, while clients may still use stale connections.
- **Assuming replication replaces backups**: replicated deletion or corruption can propagate; backups provide a separate recovery boundary.

## When to use it

Use replication for availability, read scaling, recovery objectives, and workload isolation. Define lag tolerance, failover procedures, promotion behavior, and backup strategy before relying on it in production.

## Related

- [[Partitioning in PostgreSQL|Partitioning]]
- [[Sharding in PostgreSQL|Sharding]]
- [[Partitioning vs Replication vs Sharding|Comparison]]
- [[../03 Transactions and Concurrency/MVCC in PostgreSQL|MVCC]]

## Evidence

- PostgreSQL Documentation, **High Availability, Load Balancing, and Replication**: <https://www.postgresql.org/docs/current/high-availability.html>.
- PostgreSQL Documentation, **Streaming Replication**: <https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION>.
