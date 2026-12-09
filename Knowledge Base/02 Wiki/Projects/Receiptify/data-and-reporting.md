---
project: Receiptify
type: domain
status: implemented-local-verified
created: 2026-09-28
updated: 2026-10-09
tags: [receiptify, data, reporting]
---
# Data and reporting

The logical model includes access grants, workspaces/memberships, transactions, receipts/items/merchants/tags, images, Discord mappings, extraction jobs/runs and audit. Implemented SQL stores validated ordered items, merchant facts and workspace tag labels inside transaction JSON, with relational image/job/linking/audit entities. No primary category or global taxonomy is added; nested facts inherit the transaction workspace. Actual SQL/RPC/RLS tests have local evidence.

## Proposed managed catalogs

On 2026-09-29 the user approved the managed-list specification; its implementation plan and hybrid relational/JSONB design now await review. Tags use multi-select autocomplete; merchants use single-select autocomplete; and an optional branch is selected from the chosen merchant's managed branches. Missing values may be created inline through validated Save. Gemini may propose missing merchants, branches and tags as pending, visibly AI-created values that become active only after user confirmation. For example, AEON remains one canonical merchant while full printed values such as AEON Mipec, AEON - Xuan Thuy and AEON MALL Ha Dong can be separate AEON branches. Merchant reporting groups by the canonical merchant and may expose branch as a secondary breakdown.

The proposed model remains workspace-scoped. Active catalog values can be selected; inactive values stay attached to history but are excluded from new selection. Original printed merchant text is retained separately from canonical merchant/branch identity. An explicit user correction may approve a printed merchant/branch alias to an existing canonical value, so later extraction learns the mapping without editing prompt source. Rename/merge/deactivate preserve canonical reports, receipt evidence and audit history; referenced values are not hard-deleted. The user authorized disregarding current local transaction test data rather than designing a compatibility backfill, but no reset is authorized before the later implementation phase and no hosted data is included.

## Invariants

Detailed implemented columns and table/RPC interactions are documented in [[02 Wiki/Projects/Receiptify/database-schema|Database schema]] and [[02 Wiki/Projects/Receiptify/database-flows|Database flows]], with canonical repository docs/database.md and docs/main-flows.md. Current reports expand workspace-authorized transaction JSON in the frontend; report components are derived rather than separate stored net/discount columns.

- Each transaction belongs to one workspace; child entities, tags and files must match that workspace.
- A receipt is one expense; items do not generate additional expenses. Creator is not payer.
- Money uses exact numeric/integer representations; quantities support decimals; null is distinct from zero.
- Preserve raw merchant/item names, printed totals, item/receipt discounts, and taxes/fees where present.
- For readable receipt items, suggest a supported broad-to-specific hierarchy rather than only one broad label. Grocery examples include `meat` → `pork` → `pork-belly`, `fruit` → `apple`, and `fruit` → `jackfruit`; fruit must not be mislabeled as `vegetable`. A broad tag does not replace an identifiable product tag; existing workspace labels are reused exactly and new proposals remain subject to review.
- AI must not fabricate numbers to reconcile totals. Unreadable fields are null with warnings; reconciliation requires an explicit rounding policy.
- Reconcile after known discounts/taxes/fees. Remaining mismatches can be confirmed only after explicit warning acknowledgment, enforced by backend for the current revision. Record actor, time and discrepancy; changes to reconciliation inputs invalidate acknowledgment.
- Overall spending uses the user-confirmed receipt total. While a mismatch persists, item/tag breakdowns remain flagged as potentially incomplete; confirmation is not reconciliation. Never fabricate an adjustment to balance totals.
- Retain raw extraction with model/schema/usage and edited data. Editing does not require another AI call.
- Job states are separate from transaction states; only confirmed, non-deleted transactions enter reports.
- Support soft deletion/restoration, revision checks for concurrent edits and authorized history.

## Discount model

Store printed item discount amounts and additional transaction-level discount/voucher amounts separately. Each item retains before-discount line amount, line discount and after-item-discount amount. Transactions retain before-discount amount, item-discount subtotal, additional transaction discount, total discount, calculated after-discount amount and user-confirmed payable total. Printed aggregate discount summaries are evidence, not extra deductions.

For known values: item net = item gross minus line discount; total discount = item discounts plus additional transaction voucher; transaction net = transaction gross minus total discount. Add only explicitly additive fees/taxes to calculate payable; included taxes are informational. Whole-line discounts must not be multiplied by quantity again. Already-net printed lines must not be discounted twice; unreadable values remain unknown and flagged.

A common retail layout prints the discounted line net first and the original amount/reduction on a following promotion line. For `69,000` plus `@99,000 -30,000`, store item gross `99,000` and item discount `30,000`; `69,000` is the net arithmetic check, not a second gross basis. The pre-discount unit price is retained when explicitly identified. Ambiguous promotion scope stays nullable with a warning.

AEON item rows with an attached `KHUYẾN MÃI` or `MM DISC` row use the main-row amount as the already-discounted line net; the following promotion row is explanatory evidence and must not be deducted again. An `@original-price -discount` annotation is normally per unit, so both values must be converted to whole-line gross and discount using quantity. A promotion amount without an original per-unit price may instead be a whole-line discount when the printed arithmetic supports it. If no pre-discount unit price is printed, keep `unit_price` unknown rather than fabricating one.

| Example | VND |
| --- | ---: |
| Items before discounts | 300,000 |
| Item discounts | 20,000 |
| After item discounts | 280,000 |
| Additional transaction voucher | 30,000 |
| Total discount | 50,000 |
| Final expense, no fees | 250,000 |

Monthly reports and transaction details show before discount, total discount and after discount, with fees/taxes and confirmed payable distinguished. Transaction tags use transaction discount metrics; item tags use item metrics labelled “after item discounts, before transaction voucher.” No transaction-voucher allocation to items in v1. Do not fabricate balancing discounts/gross values after a mismatch acknowledgment; unknown report components stay incomplete.

## Report presentation

Confirmed presentation: overall spending appears in monthly summaries; tag reports show independent amounts without an all-tags sum. User clarified that a no-item market transaction contributes its tagged amount alongside matching tagged receipt items. An itemized receipt contributes item units only; a transaction tag must not count the whole basket or add its amount again. Implemented mixed rows disclose transaction/item basis and the item exclusion of transaction vouchers. Exact VND arithmetic has no hidden tolerance: remaining differences require the agreed acknowledgment.

Filter by workspace, month, income/expense, net balance, merchant, item, tag and creator. Income minus expense is not a bank balance. Multiple tags can overlap; do not sum their totals as total spending or present them as additive slices of one spending-total pie chart. Calculate overall spending from transactions.

VND-only transactions and calendar months in Asia/Ho_Chi_Minh are confirmed, as is tags-only classification with multiple item tags and transaction-level tags. Primary-category allocation was explicitly rejected. Transaction vouchers remain at transaction level without allocation to items in v1. Budgets and refunds are deferred beyond v1. Manual transactions may have no image or items and can receive transaction-level tags. Soft-deleted transactions and their restorable images do not expire automatically.

## Overview monthly tag report — 2026-10-09

Overview now embeds the same report as By tag for the selected month. Only confirmed, non-deleted expenses contribute tag rows; income-only and other-month tags are omitted. Non-itemized entries contribute transaction metrics; itemized entries contribute matching item metrics without adding basket-level tags. Each tag shows gross, discount, net and amount basis, with a warning when a contributing transaction has unresolved/unknown totals. Overlap remains explicit and no all-tags total is displayed.

Evidence: user request 2026-10-09; `docs/spec.md` section 9; `overview.test.tsx`, `tag-report.tsx`, existing `shared/accounting.ts`. `npm run check` passed with 47 tests. The form controls are documented in [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend and design system]]. This is local implementation evidence, not live release verification.

## Sources and related pages

Conversation 2026-09-27–29 and 2026-10-03; `docs/spec.md` sections 3, 5–6, 16; packaged extraction prompt and regression tests. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]] · [[02 Wiki/Projects/Receiptify/open-questions|Open questions]].
