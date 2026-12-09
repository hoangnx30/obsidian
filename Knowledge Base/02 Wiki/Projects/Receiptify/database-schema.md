---
project: Receiptify
type: database
status: implementation-documented
created: 2026-09-28
updated: 2026-09-28
tags: [receiptify, database, schema]
---
# Implemented database schema

Repository docs/database.md is the detailed column/constraint/permission reference, verified against migrations 0001–0014 and read-only local PostgreSQL metadata. This wiki page is a synthesis, not a duplicate SQL dump.

## Physical model

There are 14 app-owned tables: seven public and seven private. Supabase separately manages Auth identities and Storage bucket/object metadata. Editable item/tag/merchant facts live in transactions.data JSONB; there are no separate items, tags, merchants or receipts tables. Gross/net/discount report components are calculated, not dedicated net/total-discount columns. See retrospective docs/decisions/002-transaction-jsonb.md for trade-offs.

| Table | Responsibility |
| --- | --- |
| public.access_grants | Active application access for a verified Auth identity |
| public.workspaces | Personal owner or shared group isolation boundary |
| public.memberships | Group member/Admin association |
| public.transactions | One financial row per manual entry/import; JSON facts, scalar reporting fields, revision/state/image reference |
| public.audit_events | Scoped server-authored action/revision and before/after snapshots |
| public.receipt_images | Workspace/transaction-linked private file metadata and lifecycle |
| public.discord_links | Unique Auth-user ↔ Discord-user mapping |
| private.extraction_jobs | Idempotent durable queue, attempts, leases, source attachment and archive IDs |
| private.extraction_runs | Validated extraction result/model/usage before user edits |
| private.extraction_errors | Private per-failure history: job/request/attempt, bounded safe diagnostics and timestamp; current-lease controlled append |
| private.cleanup_jobs | Retryable removal of proved replaced originals |
| private.receipt_quotas | Per-user daily import/explicit-retry counter |
| private.discord_codes | Hashed one-use expiring linking codes |
| private.discord_routes | Operator-controlled guild/channel → household mapping |

## Boundaries and gotchas

Browser reads use workspace RLS; writes use granted RPCs. Service-only functions remain restricted even when named in public. Group Admin never overrides another Personal owner. Private tables are not directly exposed to the browser API.

Image metadata has a composite transaction/workspace FK. Jobs have separate FKs and rely on controlled writers to keep their association consistent; audit transaction_id is currently a logical reference rather than a FK. Scalar/JSON reporting mirrors must be maintained together by controlled writers.

Extraction result means validated JSON before human edits, not byte-for-byte provider output. Audit before is the last audited snapshot, not a guarantee that every internal worker transition was recorded. Image path metadata can remain after replaced bytes are cleaned up. Quota current_date uses DB session date, not an explicit Vietnam reporting-day setting.

## Local storage

Migration 0014 also adds extraction_jobs.error_details for the latest failure snapshot. New private history excludes raw Gemini bodies, receipt content, secret values and arbitrary provider text. The failure RPC accepts a validated optional details argument (older callers still work), appends only for the current processing lease and cannot duplicate history on stale/replayed calls. Authenticated clients cannot access history or call the failure writer; service role can read history but cannot directly INSERT. See repository docs/local-logs.md and [[02 Wiki/Projects/Receiptify/real-integration-setup|Local diagnostic viewing]]. Successful extraction JSON remains in extraction_runs, separate from errors.

Real local PostgreSQL uses Docker volume supabase_db_receiptify mounted at /var/lib/postgresql/data. Private receipt bytes use volume supabase_storage_receiptify mounted at /mnt; storage.objects is metadata. Volume source paths shown by Docker are inside its Linux environment on this macOS setup, not project JSON files.

## Sources and related pages

User database-documentation request 2026-09-28; repository docs/database.md, docs/local-data.md, migrations and read-only schema/volume inspection. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/database-flows|Table interactions]] · [[02 Wiki/Projects/Receiptify/data-and-reporting|Accounting]] · [[02 Wiki/Projects/Receiptify/local-development|Sample data]].
