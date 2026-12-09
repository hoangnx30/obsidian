---
project: Receiptify
type: system-design
status: core-implemented-followups-pending
created: 2026-09-29
updated: 2026-09-29
tags: [receiptify, architecture, catalogs, ai]
---
# Managed catalog system design

The approved core was implemented locally on 2026-09-29 through migrations 0016–0019: relational catalogs/assignments, merchant-branch autocomplete, multi-tag autocomplete, packaged Markdown prompt, AI pending provenance and learned aliases. Catalog management/merge UI and authenticated browser verification remain incomplete; no hosted deployment is claimed.

## Design boundary

Keep ordered item and financial facts in the protected transaction JSON document. Move managed classification identity to relational workspace-scoped merchants, merchant branches, tags, merchant/branch aliases and transaction/item tag assignments. Transactions hold constrained canonical merchant/branch references while retaining the exact printed merchant text as receipt evidence.

This partially supersedes the JSONB decision only for classification identity. It avoids a full item/money normalization while allowing foreign-key-backed branch ownership, stable rename/merge and canonical reports.

## Lifecycle

- User-created inline values become active only through validated atomic Save.
- Gemini may propose merchants, branches and tags as `pending_review`, visibly marked `Created by AI` and tied to the source draft.
- Pending values stay out of unrelated autocomplete and reports.
- Confirmation activates selected candidates. Replaced unreferenced candidates can be removed without changing printed evidence.
- Explicit correction can approve the printed value as an alias of an existing merchant or branch. AI cannot create aliases.
- Rename changes canonical display; merge redirects references/aliases atomically; deactivate stops future selection. Referenced values are never hard-deleted.

## Example

Gemini reads `AEON HA DONG SUPERMARKET`. It may propose a new AEON branch. During review the user selects existing branch `AEON MALL Ha Dong`. Confirmation retains the printed text, assigns canonical merchant `AEON` and that branch, and stores the normalized printed value as a branch alias. The next extraction can resolve it without changing prompt source.

## Prompt and trust boundary

Stable extraction instructions live in packaged `supabase/functions/extraction-worker/receipt-extraction.md`. Supabase `static_files` bundles it and the worker uses `Deno.readTextFile`; a regression test prevents the unsupported text-import form from returning. The worker injects bounded active catalogs and approved aliases from only the authorized workspace. Backend validation—not the prompt—checks identifiers, lifecycle, branch parent and workspace. Prompt/catalog/alias/receipt contents stay out of diagnostics.

## Authorization

Personal catalogs remain owner-only. Both household transaction managers may manage the household catalog, but household Admin never gains access to another user's personal catalog. Clients receive RLS-filtered reads and controlled RPC mutations; privileged workers recheck source transaction/workspace associations.

## Delivery and safety

The guarded loopback-only reset was executed after migrations applied and retained Auth/workspace/access records. Migrations and startup do not auto-delete data; hosted reset/deployment/provider use remain unauthorized. T40–T55 evidence is recorded in the repository task list, with catalog management/merge and Auth-blocked E2E still open.

## Sources and related pages

Approved conversation 2026-09-29; repository `docs/spec.md`, `docs/catalog-system-design.md`, `docs/decisions/004-managed-catalogs.md`, `tasks/plan.md` and `tasks/todo.md`. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/decisions|Decisions]] · [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]] · [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]] · [[02 Wiki/Projects/Receiptify/implementation-plan|Implementation plan]].
