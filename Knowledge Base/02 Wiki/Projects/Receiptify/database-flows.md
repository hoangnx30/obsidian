---
project: Receiptify
type: workflow
status: implementation-documented
created: 2026-09-28
updated: 2026-09-28
tags: [receiptify, database, flows]
---
# Main flows through the tables

Detailed diagrams/read-write matrix: repository docs/main-flows.md. Table columns and permissions: docs/database.md. These describe implemented source without asserting that live providers are configured.

| Flow | Table interaction |
| --- | --- |
| Sign-in/workspace selection | Auth identity → active access_grants → personal workspaces or group memberships |
| Manual Save/edit | Authorized/revision-checked save_transaction writes transactions and audit snapshots atomically |
| Trash/restore | set_transaction_deleted changes marker/revision and audit; records/files are retained |
| Monthly/tag/item reports | Read authorized transactions; frontend expands JSON items/tags and calculates reports; no report table/materialized view |
| Household settings | Admin-checked workspace rename plus audit snapshot |
| Discord linking | Auth-derived code hash in discord_codes; signed redemption writes discord_links/used marker |
| Web upload | Quota → private Storage bytes → draft transaction/original metadata/queued job |
| Discord ingress | Signature/link/route/grant/membership → quota → draft and queued attachment job; worker downloads bytes later |
| Extract | Claim job/lease → durable original metadata/archive → Gemini validation → extraction_runs, revised draft and needs_review |
| Confirm | Verified compressed upload → active/replaced metadata, confirmed transaction, cleanup job and audit in one DB publication |
| Cleanup | Select proved replaced target → remove Storage bytes → record attempt/completion; never delete financial row or Discord message |

## State separation

Transaction draft/confirmed controls reporting. deleted_at controls Trash independently. Extraction job queued/processing/needs_review/failed controls worker execution. needs_review is not changed to a financial confirmed state on publication. Cleanup completion is separate again.

Only PostgreSQL changes share the DB transaction. Storage upload/deletion and Discord posts have separate failure windows. Publish active data before original removal; persist original metadata before archive/AI failure; never infer safe deletion from age. Leases/idempotency/revisions protect replay and stale work.

## Current evidence and limits

Manual/local-auth/report flows and synthetic receipt confirmation have local checks. Provider scheduling, Gemini accuracy and real Discord archive/deadline remain live gates. Development sample data is persisted normally, not a mock response; it does not prove live AI processing. No schema/data changed during this documentation task.

## Sources and related pages

User request 2026-09-28; repository docs/main-flows.md, final migration functions, Edge handlers, src/lib/data.ts, shared/accounting.ts and local seed. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/database-schema|Tables]] · [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]] · [[02 Wiki/Projects/Receiptify/security-and-access|Access rules]].
