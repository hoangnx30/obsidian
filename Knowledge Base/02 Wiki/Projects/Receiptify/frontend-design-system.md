---
project: Receiptify
type: frontend
status: implemented-local-live-pending
created: 2026-09-28
updated: 2026-10-11
tags: [receiptify, react, design-system]
---
# Frontend and design system

ReactJS SPA + strict TypeScript + Vite. Tailwind CSS and shadcn/ui form the component foundation; project tokens define colors, typography, spacing, radius and semantic states. Shared components cover forms, amount/date fields, tables, workspace selectors and receipt review.

Stack confirmed by the user on 2026-09-28: Biome for lint/format (no parallel ESLint/Prettier configuration); React Hook Form + Zod for forms/validation; Zustand for shared client state; TanStack React Query for server state. Supabase-js remains the Data/Auth/Storage client.

TanStack Query owns server state; supabase-js calls Data/Auth/Storage/Functions. Query keys include user/workspace/filters; throw SDK errors and invalidate relevant data after mutations. Cancel/clear on logout or account changes; cache partitioning does not replace backend authorization. Zustand holds shared client state; React state holds local state. Do not copy server transactions/receipts/reports into Zustand. React Hook Form owns unsaved fields; Zod validates input, but the server validates again. Reset sensitive state on user/workspace changes and do not persist it by default. Axios is not needed at this stage.

## Screens and usability

Receipt review exposes item gross, printed line discount and item net, plus additional transaction voucher and transaction totals. Monthly reports and transaction details show before discount, total discount and after discount, with payable/fees separately identified. Item-tag amounts are labelled after item discounts, before transaction voucher; no automatic voucher allocation to items.

Tag inputs support transaction-level assignments as well as item tags. Monthly summaries show overall spending. Tag views show each tag's own amount without a combined all-tags spending total or additive-share presentation.

Google login/access denied; workspace selector; dashboard; transaction list/detail/create/edit; receipt upload/review; item search; tag management; group settings and trash/restore. No primary-category selector is required. Tag comparisons must indicate overlap rather than imply additive spending shares.

Review shows image beside items on desktop and stacks them on mobile. Clearly label personal and household destinations before saving. The user changed the product UI to English, including validation, warnings and generated system copy, while preserving receipt/user facts. Keyboard navigation, visible focus, accessible forms and empty/loading/error states remain required. Longer labels now wrap on narrow screens; the 320px regression passed. Browser compression must surface failures and retain the original.

Real local development is available via [[02 Wiki/Projects/Receiptify/local-development|Local development]]. The guarded local sign-in uses actual Auth/RLS and synthetic accounts, not a production bypass.

When receipt totals do not reconcile after known adjustments, display the discrepancy and require explicit acknowledgment before confirmation. Allow correcting the data instead; item/tag reports retain visible warnings while the discrepancy persists. Backend enforcement is required, not merely disabling a frontend button.

Dependencies, project tokens/primitives, forms, workspace views and image review/compression are implemented. Biome, types/build, component tests and three Chrome journeys have local evidence. The actual App setup screen is tested without an auth bypass; local synthetic auth tests do not prove live Google OAuth. Supabase browser PKCE persists the auth session under the approved static-SPA model; sensitive fetched-data caches remain unpersisted. See [[02 Wiki/Projects/Receiptify/sessions-and-retry|Sessions and retry]]. See [[02 Wiki/Projects/Receiptify/implementation-status|Verification]].

## Form controls and monthly tag panel — 2026-10-09

The user requested styled Add transaction dropdowns/calendar and a selected-month tag panel on Overview. Native transaction-type select, date input and merchant/branch/tag datalists have been replaced by shared styled controls. Date selection retains date-only strings and existing values; keyboard arrows navigate days/weeks, Page Up/Down navigates months, and Escape restores trigger focus. Autocomplete supports filtered choices, keyboard selection, existing inline text creation and tag removal. React Hook Form still owns unsaved values.

Overview reuses the monthly tag report: independent before-discount/discount/after-discount amounts, item-versus-transaction basis, overlap disclosure and unresolved-total warnings. No aggregate all-tags total is introduced. See [[02 Wiki/Projects/Receiptify/data-and-reporting|Data and reporting]].

Local evidence: `npm run check` passed (47 tests, typecheck, Biome lint/format, build). Chrome isolated synthetic preview verified type/date/merchant/tag keyboard selection, February 29 to March 1 navigation, selected-month empty state, and layouts at 320/768/1024/1440px. No real-stack seed, provider or deployment operation was performed.

Provenance: user conversation 2026-10-09; `docs/spec.md` section 9; `src/components/ui/date-picker.tsx`, `autocomplete.tsx`, `filter-controls.tsx`; `src/features/reports/overview.tsx` and `tag-report.tsx`.

## Modal scroll isolation — 2026-10-11

The user requested a dim backdrop and a frozen background when Add transaction opens. Shared native modal dialogs now lock root/body scrolling while `dialog:modal` exists and contain boundary scrolling inside the dialog. The existing 40% black backdrop remains; a stable scrollbar gutter avoids horizontal layout shifts. Closing/unmounting closes the native dialog and restores trigger focus with `preventScroll`, preserving page position. This also applies to Edit transaction, transaction detail and receipt review through the shared component.

Verified locally: `npm run check` passed (48 tests, types, Biome lint/format and build). The isolated Chrome session regression passed with the actual Add transaction form at 320/768/1024/1440px, internal scrolling, both boundaries, backdrop wheel input, Escape/Close, reopen, restored focus and resumed page scroll. Mobile-width Chrome verification does not establish touch behavior on physical iOS/Android devices. No real-stack seeding, live provider calls, deployment or Git publication occurred.

Provenance: user conversation 2026-10-11; `docs/spec.md` section 9; `src/components/shared/dialog.tsx`; `src/styles/globals.css`; `e2e/session-and-retry.spec.ts`. Related: [[02 Wiki/Projects/Receiptify/index|Index]].

## Sources and related pages

Conversation 2026-09-27–28; `docs/spec.md` sections 4, 9, 12–13 (Draft). [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/security-and-access|Access rules]] · [[02 Wiki/Projects/Receiptify/receipt-pipeline|Image review]].
