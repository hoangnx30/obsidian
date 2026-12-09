---
type: note
status: active
created: 2026-08-22
updated: 2026-11-26
tags:
  - knowledge-base/projects/m6
  - angular
  - layout
---

# M6 Frontend Layout Contract

## Summary

M6 frontend pages should avoid route-specific `height: calc(100vh - ...)` page-shell rules. The app shell already provides a fixed-height viewport through `.layout`, `.layout-main`, `.layout-content`, and `mat-sidenav-content`; feature pages should participate in that height using flex.

## Contract

- Route component hosts should use `display: flex`, `flex: 1 1 auto`, `height: 100%`, and `min-height: 0` when they are direct routed pages.
- `.content` should be a full-height flex column.
- `.content-body-container` should be the scroll container for the remaining page body: `flex: 1 1 auto`, `height: auto`, `min-height: 0`, `overflow-y: auto`.
- Shared layout hosts such as `page`, `content-body`, `m6-content-body`, and report detail layout should flex into the remaining height instead of taking `height: 100%` after a header.
- Inner panels such as quick navs, drawers, and required-field panels may keep `max-height` constraints; those are panel limits, not page-shell height calculations.

## Applied Refactor

The August 22, 2026 layout cleanup removed page-shell `height: calc(100vh - ...)` overrides from list pages, task pages, report detail pages, action-plan/covenant setup pages, and shared content-body wrappers. Project detail now has explicit `project-detail-body-container` and `project-detail-body` wrappers so routed child pages can flex cleanly under the project header.

Browser verification covered representative routes: Tasks, Projects, Countries, Reports, Workload Report, Project Overview, UCSR, Financial Accounting setup, and Project Covenants. The goal was for the page body container to align with `mat-sidenav-content` bottom while preserving internal scrolling.

## Related

- [[M6 Project Task Content Body Padding]]
- [[M6 Architecture Overview]]
- [[M6 Project Workflows]]

## List Page Width And Scrollbar Contract

Project and country list pages use [[M6 Angular UI]] table cards inside `.content-body`. The route host and direct `.content` child must both participate in the shell flex layout with `width: 100%`, `min-width: 0`, and `min-height: 0`; otherwise a route such as `m6-country-list` can let `.content` shrink to intrinsic table width, leaving the page scrollbar/table edge inset from the right side of `mat-sidenav-content`.

For list table cards, keep the scrollable `.list-table-wrapper` constrained by the card and remove right-side table-container padding when the scrollbar must sit flush to the card edge. Avoid restoring fixed `height: calc(...) !important` on `.content-body-container`; it conflicts with the shared shell/body flex contract.

## Table List Bottom Spacing

For M6 list/table screens, bottom spacing should come from the outer `.content-body` padding only. Do not let `.content-body` bottom padding, `mat-card.list-container` margin, `.table-container` bottom padding, and `.list-table-wrapper` bottom padding compound into a larger visual gap. On task list screens with many rows, the card should be a full-height flex column and the table wrapper should own the internal scroll, with paginator kept as a fixed-height flex item.

## M6ContentBody Quick Navigation

`m6-content-body` measures the content body's top edge and exposes it through `--m6-quick-nav-top`. For the fixed `mat-sidenav.form-nav` quick navigation, both `top` and `height` should respect that measured value: `height: calc(100vh - var(--m6-quick-nav-top, 320px))`. In nested Angular Material drawer layouts, leaving the sidenav at `height: auto` can make the visual top follow the bottom/auto-height layout instead of the configured `top`, causing project pages such as [[M6 Preliminary Field Edit State]] to overlap the project header.

For tabbed wrappers such as Project Covenants/FMC/FC, keep the wrapper's outer inset as the single horizontal alignment source. If the child content uses the shared `content-body`, reset the child `.content-body` padding with enough specificity so the global 32px body padding does not add a second inset and move the table card away from the tab baseline.

APFS/AEFS review pages project `page` content through evidence previewer drawer containers. The previewer host and Material drawer content must remain flex-constrained to the routed page viewport, with the actual vertical scroll owned by `m6-content-body mat-sidenav-content.form-container`. If the previewer host or drawer content is allowed to size to `auto`, the page can grow beyond the app shell while shell ancestors keep `overflow: hidden`, making long review checklists appear non-scrollable.

Quick navigation drawer internals must be flex-constrained. Angular Material wraps `mat-sidenav` content in `.mat-drawer-inner-container`; both legacy `content-body` and `m6-content-body` should force that inner container to `display: flex`, `flex-direction: column`, and `align-items: stretch`. The `.form-nav__header` must stay `flex: 0 0 auto`, while `#link-container` takes the remaining space and owns vertical overflow. Without this, the header can grow to fill much of the quick-nav panel and center the "Quick Navigation" label vertically.

The quick-nav link list should not grow just to fill available panel height. Use `#link-container { flex: 0 1 auto; max-height: 100%; overflow-y: auto; }` so short navigation lists do not show a long blank area before `[quickNavExtras]`, while long lists can still shrink and scroll.

`m6-content-body` external panels such as the UCSR required-fields panel share the same `mat-sidenav.form-nav` element as quick navigation, but they must not share the fixed quick-nav top/height/margin rule. Scope quick-nav fixed positioning to `mat-sidenav.form-nav:not(.form-nav--external)`, then give `.form-nav--external` its own full-height fixed overlay. On tablet/mobile breakpoints where the panel mode is `over`, `.external-panel-active` content should keep full width; only side-mode desktop panels should reserve the 432px panel width.

Nested monitoring and reassessment pages such as UCSR, FM Reassessment, APFS Submission Review Monitoring, and AEFS Submission Review Monitoring must preserve the flex chain through their local `.content-body-container`, `.content-body`, `m6-content-body`, `.m6-content-body-container`, and `mat-sidenav-container` wrappers. Set those wrappers to flex with `min-height: 0` and full width so quick navigation measures the same top edge as the visible content and the Material sidenav does not fall back to intrinsic height.

Financial Accounting, Reporting and Auditing hosts Setup, APFS Monitoring, and AEFS Monitoring inside a toggle `m6-tab-group`. The current monitoring projection is `page > .content > page-section.root-section > m6-project-workflow-sidebar > m6-content-body`; the shared `.m6-content-body-container` owns vertical scrolling. Keep the accounting wrapper's32px top/horizontal inset but no bottom padding outside that scrollport. Padding on this parent shrinks the viewport itself; agency-card margins inside the scrollport are a separate concern. Do not hide the monitoring scrollport or remove card spacing to compensate. Related: [[M6 APFS AEFS Monitoring Display Source]] and [[M6 Angular Route Layout Audit]].

APFS/AEFS review pages add an evidence previewer drawer between `page` and `m6-content-body`, so their review component styles must also override the global `.content-body-container > .content-body` rule with enough specificity. Keep the outer content-body wrappers non-scrolling and viewport-constrained, let `m6-content-body mat-sidenav-content.form-container` own the review checklist scroll, and pass `quickNavTrigger` from the async accordion section config so the quick navigation list refreshes after sections are rebuilt.

## Notification Item Interaction Contract

Notification rows rendered with Angular Material `mat-list-item` inherit the global M6 list hover treatment: primary-muted hover background and a 3px `--color-stroke-primary-bold` left accent. A notification variant rendered with a custom wrapper such as `.item-container.new-version` does not inherit that rule and must reproduce the same hover/background/border contract in its component stylesheet. Target both `:host:hover .new-version` and `.new-version:hover`, because the custom component host owns the full flex-list row. Use the actual theme token `--color-bg-primary-muted-idle`; the legacy global alias `--background-primary-muted-idle` is not defined in the current theme and only works through its hard-coded fallback. Keep the host block-level, the idle border transparent to prevent layout shift, and the title/supporting copy on `--text-body-sm`, with the same 12px row gap and vertical padding used by APFS/AEFS notifications. Related: [[M6 Angular UI]].

Implementation commit `7aff14015` is published on `fix/project-notification-hover` in [m6 PR 101637](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/101637) targeting `dev`. The Angular production build and diff checks passed; the local-only development environment configuration was deliberately excluded.

## Project notification style parity

The2026-11-26 local follow-up aligns both Project notification variants with the APFS/AEFS card convention:14px titles/body,40px avatar/icon boxes,8px unread indicators, and a1rem timestamp margin matching the reference's `mt-3`. Unread indicators belong inside each title row, not absolutely positioned over long titles. Keep long project names/messages wrappable and action buttons visible on narrow screens.

Preserve the existing primary-muted hover background and3px left accent. The APFS/AEFS card inherits these from the global Material list theme even though its component CSS alone declares a neutral hover. Do not replace the Project hover treatment based only on that leaf stylesheet. Remove obsolete avatar-wrapper/action/delete styles only when they have no template consumer.

Actual Project and APFS/AEFS notification components were rendered side by side using labeled fixtures, with native click, Enter/Space and action-button checks. At390px, Project cards have no horizontal overflow. The accounting-layout replay isolates the real wrapper CSS and shared tab/body components; it is not a signed-in APFS data-page pass. The authenticated localhost route currently redirects the available browser to ADB federation login. Published separately as [DEV PR113158](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113158), `fix/notification-card-parity-apfs-bottom-gap` → `dev`, commit `961701a8f`. This follow-up has no README and does not modify production PR113101.

### Production notification compatibility

The production base after PR113101 still renders legacy Project notifications as `mat-list-item` with direct `handler().see`, existing hover action/delete controls and `_ts` date bindings. It does not expose dev's `visibleActions` or `openNotification` APIs. A visual backport must preserve those controls/bindings instead of copying the newer dev template.

Production-native layout needs fit-content card height, wrapping title text, and room for the existing40px delete hit area beside the unread marker. The initial port overlapped the8px marker with that button and retained Material's `white-space: nowrap`; actual component smoke identified both before publication. Reserve title-row action space and allow wrapping without changing the handlers or internal-action exclusions.

During publication of [PR113170](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113170), `prd` advanced to `28691bffd` through notification PR112875. That merge replaced the Material legacy variant and introduced the newer notification APIs. The final resolution preserves this newly merged production behavior instead of restoring the obsolete controls. It moves only unread markers into title rows and aligns CSS. All45 non-layout template bindings/conditions match the current production target. Build,53 existing focused tests, and desktop/390px native component smoke pass. The earlier Material-specific adaptation above records the initial base, not the final delivered template.

Published production follow-up [PR113170](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113170), `release/prd-notification-parity-apfs-bottom-gap` → `prd`, final head `903ced7b896b9f7799e44d3e0165f15d322deadd`. Remote read-back confirms exactly the three intended CSS/template files, no README/TypeScript/tests/config changes, Active/non-draft, successful merge preview and auto-complete off. Production-synced desktop/mobile screenshot attachments were downloaded and byte-verified. Publication does not claim a full signed-in data-page pass. The ordinary temporary clone and owned fixture/browser/server/screenshots were removed; the main local working content was not switched or edited.

## Release APFS/AEFS sidebar height constraint

The2026-11-26 comparison pins `release/prd-26-nov-v1` at `360ec5ace` and `dev` at `5e9f21e34`. Global styles, Page/Section/Tab styles and APFS/AEFS leaf CSS match. Across all CSS/SCSS,12 files exist only on dev under Reassessment, FM Activity Setup and Reports; five existing files differ: Accounting wrapper, Project Detail, FM Team Nomination, M6ContentBody and Upload URL Widget. A stylesheet difference alone is not permission to promote unrelated feature code.

The release Accounting wrapper omits the intermediate `m6-project-workflow-sidebar` from its bounded-flex rules. A replay of its source CSS, actual TabGroup/M6ContentBody and Material drawer structure reproduces the failure: the page has694px available, but the sidebar and inner scrollport grow to3587px. The scrollport has no overflow range, native wheel leaves scrollTop0, and the root section clips the remainder.

Constrain both the sidebar host and its direct `.project-workflow-sidebar-container` with the existing scoped flex rule. Constraining only the host fixes long-content scrolling but lets short content shrink the inner drawer to207px inside a557px body. The direct drawer must also flex to fill the remaining height. Keep `.m6-content-body-container` as the single main vertical scroll owner; do not force scrolling onto the project header or copy dev's whole Accounting stylesheet.

The final local release correction adds only the two missing selectors to the Accounting stylesheet's existing flex rule. The rebuilt-source replay passes APFS/AEFS projection cases at1440px,1024px and390px for long and short content. Native wheel reaches700px and the final row; document/header remain fixed, there is one main body overflow owner, and short bodies fill the remaining viewport. Production build and targeted Prettier check pass with existing budget/CommonJS warnings. No TypeScript, README, API or business-rule changes; no commit, push or new PR. The authenticated localhost route redirects the available browser to ADB federation login, so this is labeled layout-replay evidence, not a signed-in data-page pass. Owned replay files/server/browser/screenshots were cleaned.

## Covenant scrollbar edge and tab-strip containment

The Accounting fix is scoped to `.financial-accounting-reporting-auditing-page` and cannot match Project Covenants. Covenants uses legacy `content-body`; FMC/FC add `m6-common-action-plan`. Their independent scrollbar defect is horizontal clipping, not the APFS missing overflow range: native wheel works in the baseline replay, but the inner scroll container expands32px beyond Page/Section/ContentBody ancestors that hide overflow.

Keep the right-edge expansion and negative margin on the direct Covenant tab host, outside those clipping wrappers, rather than on the nested `.content-body-container`. This preserves the existing table widths and quick-navigation gutter while exposing the scrollbar at the page's right edge. Do not relax overflow on the shared page or header to hide the defect.

The Covenant header's `m6-tab-group` must have `min-width: 0`; its toggle buttons must have `flex-shrink: 0`. Otherwise long handset labels either push hidden horizontal scrolling onto the whole page or shrink into overlapping text. The tab strip, not `.project-covenants-page`, owns any required horizontal tab scrolling. Verify both geometry and label readability after selecting every tab.

The final local Covenant correction passes source-built layout replay for Project Covenants, FMC and FC at1440px/1024px/390px with long and short content. All scrollbar edges stay within clipping ancestors and at the viewport right; native wheel and final-row reachability work, tab transitions leave page scrollLeft0, and labels fit their non-shrinking buttons. The scoped toggle rule must outrank Angular's emulated child styles; the bare `.m6-tab-toggle` override lost to the component's `flex` shorthand, while the `.m6-tab-bar--toggle > button.m6-tab-toggle` rule wins. Actual handset screenshot inspection caught overlapping labels that the initial scroll-only checks missed. APFS/AEFS accounting replay also passes six viewport cases. Final production build/Prettier pass with existing warnings. Changes remain local on the release branch in the Accounting and Covenant parent CSS only, with no README/TS/API changes or publication. Authenticated business-page verification is not claimed; owned replay files/processes were cleaned.

## Signed-in edge alignment and navigation labels

After the user signed in to the visible localhost browser, real `?user=MKL` routes for E-049423-005 became available. This later verification supersedes the earlier replay-only limitation for the covered APFS/AEFS, Accounting Setup and Covenant pages.

Keep Accounting's right inset inside the scroll container, not outside it: retain the32px top/left page inset, reserve32px on the tab header and body-container inline end, and let the scrollport reach the actual content edge. This keeps agency cards, quick navigation and Setup content at their original widths. Covenant tabs already reach the right edge through their outer-host expansion; their outer bottom padding is now zero at the user's request, retaining top/horizontal and card-internal spacing.

M6ContentBody must discover labels with `data-nav-title` before the legacy `title` attribute. APFS History already exposes `data-nav-title`; reading only `title` produced a real blank navigation entry despite a valid section/anchor. Keep the legacy fallback and do not add browser tooltips just to label navigation. The regression checks rendered labels for competing navigation/tooltip text and title-only sections, replacing a bare creation assertion.

Real browser checks cover History selection through smooth-scroll completion, existing agency-anchor alignment, AEFS wheel scrolling to the last card, all three Covenant right/bottom edges, and unchanged Accounting Setup content width. Anchor alignment is measured against the scrollport, not assumed to mean scrollTop0 because cards have an internal inset. Build, targeted lint/format and seven focused tests pass; the label regression fails before the metadata-reader correction and passes after. The user's signed-in browser stays open; the separate verification tab is closed. No README/API/config changes, commit, push or PR.

The user requested a direct commit on the existing release branch. Commit `da0ffc6df`, `fix(layout): restore monitoring scroll and history navigation`, records the four verified CSS/navigation/test files on `release/prd-26-nov-v1`. ESLint and Prettier commit hooks passed. No README change, new branch, push or PR.

