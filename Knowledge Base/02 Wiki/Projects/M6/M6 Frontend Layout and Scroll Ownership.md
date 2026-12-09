---
type: synthesis
status: active
created: 2026-11-24
updated: 2026-11-24
tags:
  - m6/frontend
  - m6/architecture
---

# M6 Frontend Layout and Scroll Ownership

## Contract

The application shell and page header stay outside the main scrolling region. Rule-backed `page` screens and ordinary routes share a bounded flex chain with `min-height: 0` and `min-width: 0`. The outer Angular Material drawer content does not scroll. `.content-body-container` owns the main content scroll; a long table or side panel may retain its own independent scroll.

`content-body` and `m6-content-body` both supply the standard **32px content inset**. Do not nest either inside a second `.content-body-container` / `.content-body`; this doubles the inset and can create redundant scrolling. Intermediate wrappers should propagate available flex space rather than calculate a guessed header height.

Quick Navigation measures the actual body position using `ResizeObserver`. Its fixed top and available height follow header expansion/collapse. Legacy navigation scrolls the local body using bounding-rectangle differences, not a target's unrelated `offsetTop`.

## Local changes

- `m6/src/app/app.component.css`: dynamic viewport height, bounded shell, non-scrolling outer drawer content.
- `m6/src/styles/_adb-theme-layout.scss`: shared routed-host flex chain and a single content scroll owner; inner form drawer content flows without nested vertical scrolling.
- `m6/src/styles/_m6-override.scss`: removed the global guessed `100vh - 306px` body height.
- `m6/src/app/shared/components/page/page.component.css`: rule-backed host/root section propagate remaining space like ordinary routes; host `height: 100%` also supports block parents with an allocated height.
- Both `m6/src/app/layout/*content-body/` variants: consistent flex sizing and actual-body navigation placement; M6 quick-nav links remain scrollable in constrained space.
- Project Detail: uniform child wrapper for all pages; removed Financial Accounting-only layout branch and Preliminary-only padded scroll wrapper.
- Tasks: removed task-specific viewport-height overrides.
- FM Team Nomination: removed redundant body wrappers, Bootstrap `d-block` on `page`, and the `75vh` content limit.
- Project Covenants: bounded column flex passes remaining height through the three tab hosts and `m6-common-action-plan`, replacing the guessed viewport-minus-header body height.
- Country Detail: header owns only the header; a non-scrolling `.country-route-viewport` hosts Overview, assessments, CAP and projects. Each route propagates flex height and owns its one body/inset. CAP detail/create reuse the form's existing body.
- Accounting sub-tabs now use the same 32px outer inset as Project Covenants. APFS/AEFS remove generic drawer top padding so the visible Quick Navigation header aligns with the first monitoring card.
- Reports: the shared report-detail host uses remaining flex height, one 32px outer inset and a 24px content/Filters gutter. Replaced fixed viewport drawers and the public `topGap` input with a locally bounded drawer; all 21 report callers migrated, dead viewport CSS/stylesheets removed. Filters has its own bounded scrollport and opens over the content at handset/tablet breakpoints.
- FMAP/FSMA list components: bounded nested hosts restore clipped tables; removed the scoped card's extra 8px margin rather than adding a second page inset. FM PPR, legacy/new Reassessment and UCSR no longer wrap a shared body in another padded body/scroll container.
- Shared header: breadcrumbs/actions wrap; project save metadata wraps within its column. Root Project/Country list pages no longer carry fixed viewport-height overrides.

## Browser evidence

Authenticated localhost checks used built-in query-parameter impersonation with **MKL** and **ANB**, without changing business fields or submitting workflow actions.

- Populated My Tasks: two vertical scroll owners (body and long table), both below the Tasks header; shell `scrollTop` remains zero.
- Tasks checked at 1401×1110, 1024×768, 768×1024 and 390×844.
- E-053260-001 Overview and rule-backed FMA: main scroll begins below the actual header; FMA Quick Navigation reaches the final section while the shell remains stationary.
- E-053260-001 non-rule Reassessment: main body and Quick Navigation align below the header; final-section navigation leaves shell `scrollTop` at zero. Its existing long action tables keep their internal scrolling.
- E-049423-005 Financial Accounting Setup: initial flex-only `page` host collapsed to **0px**, clipping a fully rendered six-agency table. Adding host `height: 100%` restored **668px** at the tested viewport. Screenshot confirms visible rows; wheel scroll reaches lower rows without moving the header or shell. Both exact URL without impersonation and MKL URL were exercised. Earlier DOM-text checks alone did not detect this visual regression.
- E-055002-001 Nomination, Financial Analysis and Preliminary: exactly one body container each; measured left inset **32px** and body-to-header gap **0px**. Nomination and Preliminary previously had two 32px padding layers, totaling 64px.
- E-055002-001 read-only Preliminary: wheel scrolling works without moving the header. Quick-nav buttons are inside the existing disabled activity fieldset when the activity is Not Required; this authorization behavior was not changed.
- E-049423-005 APFS/AEFS Monitoring: their zero inner padding left only a 1px gutter to the fixed Quick Navigation drawer. Shared accounting-wrapper CSS now reserves its existing 32px inset on `.form-container.sidenav-active:not(.external-panel-active)`; measured card-to-nav gap is 33px, including the existing 1px separation. Closing the drawer returns padding and margin to 0px. Financial Analysis/Nomination retain their previous 18px navigation gap and 32px outer inset.
- E-049423-005 Project Covenants: UI navigation through Project Covenants, Financial Management Covenants and Financial Covenants now shows visible tables; initial inline/block hosts had zero height or clipped the body to 50px. Verified body height 639px at the original tested viewport, shell scroll zero.
- Project Covenants navigation gutter: the PC child resets body padding to zero, so cards extended 14px into the fixed drawer's area despite the outer wrapper inset. After visual feedback, reduced the initial 32px gutter to 24px, separate from the unchanged 32px outer inset. Active main-form padding reserves `24px + 1rem` to include the fixed drawer's `me-3` margin. Browser measures 24px at 1440×1000 and 1024×768; closing navigation clears extra padding. Other covenant tabs without navigation are unchanged.
- BAN Country FM Assessment and Sector FM Assessment: UI navigation between the tabs succeeds, each has one 32px-padded body beginning at the actual header bottom. At 1440×1000 the body is approximately 740px high; country renders 18 nested panels and sector renders 10 top-level panels. Sector's outer Bootstrap gutters were removed; Governance Indicators retain reachable horizontal scrolling.
- BAN Country FM Action Plan and Projects: visible data rows 15 and 25; one main body, 32px padding, 740px body height. Body scrolling reaches offsets 353.5px and 206.5px without moving the header (`y=64`) or shell. Existing sticky-table scrolling is preserved.
- BAN CAP detail `1235ab38-feac-4f30-a876-f675e1b23a02`: page/form/body now bounded at 834px, content extent 1244px, visible fields restored; body scrolls 409.5px while header and shell stay fixed. No data edits/submissions.
- BAN Overview: added its missing main body and one 32px inset; summary/charts visible, lower content reachable by wheel scrolling, header stays fixed.
- APFS/AEFS visible navigation-header top equals the first monitoring-card top at 1440×1000 and 1024×768. After scrolling each body 1000px, navigation follows the current body/header boundary and shell remains at zero. Accounting Setup/APFS/AEFS and Covenants tab strips all measure exactly 32px top/left inset.
- All 21 report detail routes opened with ANB at 1440×1000 and render visible report surfaces (populated or legitimate empty tables): main body 759px, actual header-to-layout gap 0px, outer inset 32px, content/Filters gap approximately 24px, shell/document scroll zero. Country Asset and Preliminary report loading required longer settling; final visible tables contain 42 rows each.
- Country FM Risk Register wheel proof: main scroll 0→900 while Filters stayed at 0; then Filters 0→452.5 while main stayed at 900. Header stays y=64 and shell/document at 0. Closing/reopening Filters clears/restores only the active gutter.
- FMAP/FSMA Setup on E-049423-005: nested host/Page/body previously 0px despite rendered controls. At 1440×700 they now fill the 373px space below the project header, with 32px inset. API returns HTTP200 empty arrays for this project's Setup/Monitoring, so “No record to show” is genuine data, not a layout failure. Populated FMAP on E-053260-001 shows 19 records and a working sticky-table scroll.
- FM PPR E-049423-005: Today variant renders four populated agency panels and rating89; body wheel 0→1000 with fixed project header and shell/document0. At1024×768, agency-table horizontal wheel reaches232px without moving the outer body horizontally. Migrated 2026Q2 variant has a genuine “No migrated agency PPR data” state; no fake data added.
- Project header at1024px: before width964px/scrollWidth1181px; after wrapping, width964px/scrollWidth964px and visible body364px. No shell scroll.
- APFS/AEFS parameterized pages: eight registered screens exercised with real FM Setup monitoring IDs. Bounded APFS route/sidebar/evidence hosts restore 0px bodies; seven templates no longer duplicate body wrappers. At1440×1000, submission bodies are726px and review/reconciliation bodies680px; applicable wheel scrolls reach600px with shell/document0. Both disbursement demo/recon screens show existing empty preparation states because two sampled projects have no persisted disbursement results.
- Evidence availability is separate from layout: APFS/AEFS evidence-folder requests can return Microsoft Graph/SharePoint403/400 while checklists remain visible. No upload, permission bypass or response suppression was performed.
- Final Filters spacing correction: the 24px gutter belongs to a non-scrolling `mat-sidenav-content` frame; `#scrollable` is the bounded inner main scrollport. This prevents wide report content painting into the gap. Settled Country Risk measurement: gap24.406px, body759px, main800px/filter452.5px independently, frame/shell0 and header y64. Handset390px overlay retains583px main body with padding0 and no document-width overflow.
- Settings follow-up with user-provided T0A: all four tabs verified. Removed fixed viewport height, extra 16px horizontal tab padding and Bootstrap gutters; only the selected tab body scrolls. Measured table/header text14px (previously12px), role descriptions12px (previously8px), outer inset32px. At1024px, panel scroll600px leaves header y64, tab strip y158 and outer/shell scroll0. At390px, document width390px and table-only horizontal scroll1314.5px. Configuration writes captured:0. After navigating to Project Risk Register, its tab padding remains0 and body759px. Build/lint and6 existing save-service tests pass.

## Complete route audit

See [[M6 Angular Route Layout Audit]] for all73 leaf entries (71 concrete screen patterns +2 wildcard fallbacks), seven redirects, real sample IDs and per-route results. Settings is now verified using the user-provided T0A identity, without guard changes. Three detail screens still lack a runtime UI pass: FSMA Setup/Monitoring detail and old Reassessment copy detail have no legitimate IDs in the accessible sampled data. UCSR's viewport is restored, but its eligible agency groups remain empty on both sampled projects; eight area master records exist, so do not misdiagnose missing master areas or invent business data. Disbursement results and evidence-folder access have separate data/integration limits.


## Verification and limits

- Integrated `npm run build`: pass after report, action-plan, FM PPR, monitoring/detail-wrapper and responsive-header edits. Existing initial-bundle (4.17MB versus1MB warning budget), disbursement stylesheet and moment/CommonJS warnings remain.
- Committed-code focused Reports/report-layout/FM PPR/FMAP/FSMA, Country/ContentBody and Settings save suites: **271 passed, 1 existing skipped** after pre-commit ESLint/Prettier. Production build also passed after the hooks.
- ESLint on shared report layout, root list TypeScript, Project Detail header and Reassessment/UCSR templates: pass. Earlier Country template lint also passed.
- No new UI unit tests; runtime geometry and scrolling were exercised in the browser.
- UCSR required-fields panel was not exercised: the selected project's route did not expose the trigger. Do not infer external-panel runtime coverage from the shared layout change.
- Changes were made directly in the existing local working copy, without a worktree. Published [PR112778](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112778) from `fix/unify-page-layout-scroll` to `dev`, commit `8b94ed7a7`. Active/non-draft; merge preview succeeded, auto-complete off. Settings before/after and final report gutter screenshots are attached. No merge or deployment.
- README changes were subsequently removed at the user's request by pushed commit `acdf4ddfc`. PR112778 now contains138 changed files, no README; the layout implementation and its existing verification are unchanged. No tests/builds rerun for the README-only correction.
- Production promotion is [PR113101](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113101), `release/prd-unify-page-layout` → `prd`, commit `a3f22d02e`. One commit from the production base,132 frontend files, no README or unrelated dev ancestry. Keep annual Reassessment and Project Risk Register absent on prd. Production business bindings are preserved; the M6 body additionally needs the generic theme classes under its `.content` ancestor. Production build,245 focused tests with5 existing skips, and actual-component desktop/handset smoke pass. Fresh signed-in route verification is blocked by ADB federation login. PR is Active/non-draft, merge preview succeeds and auto-complete is off; no production merge/deployment. See [[M6 Angular Route Layout Audit]] for evidence and limits.

## Related

- [[M6 Architecture Overview]]
- [[M6 Operations and Testing]]
- [[M6 Project Workflows]]
