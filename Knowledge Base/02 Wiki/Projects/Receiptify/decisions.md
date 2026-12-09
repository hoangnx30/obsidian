---
project: Receiptify
type: decisions
status: confirmed-local-implementation-live-pending
created: 2026-09-28
updated: 2026-09-29
tags: [receiptify, decisions]
---
# Receiptify decisions

These choices were agreed in conversation. The user subsequently authorized incremental-implementation auto; local source and tests exist. This page is not evidence of deployment or completed live integrations. See [[02 Wiki/Projects/Receiptify/implementation-status|Verification status]].

| Current decision | Reason/tradeoff |
| --- | --- |
| Couple-only v1; multi-workspace/group model | Smaller UI scope with room to expand |
| Personal and household spaces | Group Admin cannot read private data; shared spending is not counted as personal |
| Google login; no custom CAPTCHA | Fewer steps; explicit access grants/rate limits still required |
| English application/system UI | User changed the language; preserve original receipt/user facts and VND/Vietnam reporting |
| Guarded real local development sign-in | Synthetic admin/member accounts use local Auth/RLS; dev flag/build/loopback required; production remains Google-only |
| Household Discord slash command | No Gateway daemon; private uploads use web |
| Gemini free tier, image → JSON | No local model/paid fallback; human review and accuracy measurement required |
| Supabase Postgres/Auth/private Storage/Functions | Centralized data and permissions |
| Browser compression during review | Avoid Edge CPU/memory constraints; originals remain until review |
| Discord message link plus compressed Storage copy | Trace source without depending on expiring attachment URLs |
| React SPA/Vite/Tailwind/shadcn | Custom design system and static frontend |
| Biome | Single lint/format tool |
| React Hook Form + Zod | Form state and validation, with server revalidation |
| Zustand + TanStack React Query | Separate shared client state from server data; no duplicate cache |
| Creator, not payer | No household split settlement needed in v1 |
| Soft delete and audit | Recovery and change tracking |
| No automatic expiry for pending originals or soft-deleted records/restorable images | Personal-use retention; originals are still safely replaced/deleted after successful confirmation |
| Defer budgets and refunds beyond v1 | Focus on transaction and item/tag reporting |
| Defer storage growth management and backup/restore | User will select solutions later; tracked as [[02 Wiki/Projects/Receiptify/technical-debt|TD-001/TD-002]], without waiving safe image handling or permissions |
| Keep family Discord receipt messages; app never deletes them | Preserve source references; real message/image archival still requires an integration test |
| Mandatory direct API/RLS/Storage security verification in v1 | Private data remains inaccessible to the other user, including group Admin; security is not deferred |
| Confirm manual entries on explicit valid save | No AI review for manually entered data; extracted receipts still require review |
| VND only; Asia/Ho_Chi_Minh calendar months | Confirmed money and reporting-date conventions |
| Multiple tags per item, no primary category | Flexible classification; tag breakdowns overlap and cannot be summed as overall spending |
| Transaction-level tags also supported | Manual entries without items can be tagged; same-tag cross-level amounts must not be double-counted |
| Clarified tag units during implementation | No-item market transactions add to matching tagged receipt items; itemized receipts never count a whole basket via transaction tags |
| Overall spending in monthly summaries; individual amounts for tags | No combined all-tags spending total because tags overlap |
| Separate printed item discounts and additional transaction vouchers | Preserve receipt evidence; no duplicate subtraction of printed aggregate discount summaries |
| Before/after amounts and total discount in reports | Item net excludes transaction vouchers; no voucher allocation to items in v1; fees/taxes remain distinct |
| Confirm unresolved total mismatches after explicit acknowledgment | Use the user-confirmed receipt total for spending; item/tag reports retain incompleteness warnings; no fabricated balancing adjustment |
| Managed workspace merchant/branch/tag catalogs | Autocomplete uses stable canonical identities; both household transaction managers manage the shared catalog |
| Gemini creates pending catalog candidates with AI provenance | New stores/tags remain flexible without entering unrelated autocomplete before human confirmation |
| User-approved merchant/branch aliases | Corrections teach future extraction as workspace data; prompt source is not edited per merchant |
| Relational classification identity; financial/items remain JSONB | Enables constraints and safe rename/merge without expanding this change into full receipt normalization |
| Packaged Markdown Gemini prompt with dynamic workspace context | Stable instructions stay reviewable; active catalogs/aliases remain data and are isolated per workspace |

## Superseded or narrowed directions

- Parent/Child and public invitations: replaced with Admin/Member for couple-only v1.
- Shared transactions automatically counted as uploader's personal expenses: replaced with separate workspaces.
- Large-image compression directly in Edge Functions: replaced with browser compression.
- Local AI: excluded by the cloud-only preference.
- Gemini 1.5: not selected; the specific replacement model remains open.
- Proposed primary-category allocation: rejected in favor of tags only. Previously proposed VND/time-zone defaults are now confirmed.

## Sources and related pages

Conversation 2026-09-27–29; `docs/spec.md` section 2 and repository ADR-004 (managed-catalog product decision approved; implementation design proposed). [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/catalog-system-design|Catalog system design]] · [[02 Wiki/Projects/Receiptify/product-scope|Scope]] · [[02 Wiki/Projects/Receiptify/open-questions|Open questions]].
