---
project: Receiptify
type: index
status: local-implemented-live-pending
created: 2026-09-28
updated: 2026-10-11
tags: [receiptify, project, index]
---
# Receiptify

A personal and household income-and-expense application, initially for a married couple, with a data model designed to support more users and groups. The managed merchant/branch/tag core is implemented locally with relational catalogs, autocomplete, AI pending provenance and learned aliases. Month filtering across Transactions/Trash, Purchased items and By tag is fixed and component-verified as of 2026-10-01. The receipt-confirmation branch-alias conflict and cross-draft pending-catalog extraction failure both have locally verified migration/regression fixes as of 2026-10-04; migration 0022 and the exhausted live-job reset are not yet deployed. As of 2026-10-09, Add transaction uses styled dropdown/autocomplete/calendar controls and Overview includes the selected-month tag report, verified locally with synthetic data. As of 2026-10-11, shared modal dialogs freeze background scrolling and contain dialog scrolling; the actual Add transaction form passed isolated Chrome regression at mobile and desktop widths. See the implementation status for evidence and limitations.

## Catalog

- [[02 Wiki/Projects/Receiptify/product-scope|Product scope]] — Users, private/shared workspaces, cost goals and initial release boundaries.
- [[02 Wiki/Projects/Receiptify/architecture|Architecture]] — React/PWA, Supabase, Discord and Gemini free tier on cloud infrastructure.
- [[02 Wiki/Projects/Receiptify/security-and-access|Security and access]] — Workspace permissions, RLS, Storage and Admin boundaries.
- [[02 Wiki/Projects/Receiptify/sessions-and-retry|Sessions and retry UX]] — Static-SPA Supabase browser sessions, accepted XSS/shared-device tradeoff, explicit retry scheduling and verified local handoff.
- [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]] — Extraction, in-memory review, data-only confirmation, cleanup and Discord references.
- [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]] — VND, Vietnam calendar months, tags, separate discount layers, before/after metrics and accounting invariants.
- [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend and design system]] — React SPA/Vite, shared styled dropdown/autocomplete/calendar controls, and verified local UI behavior.
- [[02 Wiki/Projects/Receiptify/decisions|Decisions]] — Current choices and superseded directions.
- [[02 Wiki/Projects/Receiptify/open-questions|Open questions]] — Decisions and experiments required before implementation.
- [[02 Wiki/Projects/Receiptify/technical-debt|Technical debt]] — User-deferred long-term storage management and database/image backup/restore.
- [[02 Wiki/Projects/Receiptify/implementation-plan|Implementation plan]] — Roadmap with 39 tasks and 13 checkpoints, now with local implementation status and live gates.
- [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]] — Actual local verification, fixed regressions, pending external configuration and blocked Git initialization.
- [[02 Wiki/Projects/Receiptify/local-development|Local development]] — Selected clean full local flow plus historical separate sample mode, actual runtime checks and privacy guards.
- [[02 Wiki/Projects/Receiptify/real-integration-setup|Real integration setup]] — One-command local main flow, provider diagnosis, safe logs/private error history and pending external checks.
- [[02 Wiki/Projects/Receiptify/database-schema|Database schema]] — Implemented table inventory, transaction JSON facts, access boundaries and verified persistence locations.
- [[02 Wiki/Projects/Receiptify/database-flows|Database flows]] — Main actions mapped to table/RPC reads and writes, state transitions and service failure boundaries.
- [[02 Wiki/Projects/Receiptify/catalog-system-design|Managed catalog system design]] — Proposed relational catalogs, AI pending candidates, branch aliases, prompt packaging, lifecycle and rollout safety.

## Authoritative sources

- Repository specification: `/Users/hoangnguyen/personal/dosmt/receiptify/docs/spec.md` (original implementation authorized; managed-catalog specification approved and plan pending, updated 2026-09-29).
- Agent contract: `/Users/hoangnguyen/personal/dosmt/receiptify/AGENTS.md`.
- Receiptify design conversation, 2026-09-27–2026-09-29; no conversation ID is assigned without evidence.
- Pattern: [Karpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), read on 2026-09-28 when creating the repository instructions.

The wiki is a synthesis, not specification approval or a replacement for authoritative sources. It contains no actual family transactions, receipt images, tokens or secrets. Wiki documentation and application UI are now English per the user's request; original receipt/user content and VND/Vietnam date rules are preserved.
