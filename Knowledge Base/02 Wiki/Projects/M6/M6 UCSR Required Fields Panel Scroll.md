---
type: note
status: active
created: 2026-08-14
updated: 2026-08-14
tags:
  - m6
  - angular
  - ucsr
---

# M6 UCSR Required Fields Panel Scroll

Azure work item `1462055` reported that the [[M6 Country and Reporting Flows|UCSR]] Required Fields indicator panel could not scroll down when the screen view was greater than 80%.

The affected UI is `UcsrRequiredFieldsPanelComponent` under `m6/src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/components/ucsr-required-fields-panel/`.

## Fix

The right-panel content should be constrained to the drawer viewport with a definite flex height and the agency list should own vertical scrolling:

- `.ucsr-required-fields-panel` uses `display: flex`, `height: calc(100vh - 195px)`, and `overflow: hidden`.
- `.ucsr-required-fields-panel__content` uses `flex: 1 1 auto`, `min-height: 0`, and `overflow: hidden`.
- `.ucsr-required-fields-panel__agencies` uses `flex: 1 1 auto`, `min-height: 0`, and `overflow-y: auto`.

This keeps the header and hide-completed toggle visible while allowing long agency/area lists to scroll inside the panel.

## Verification

- Focused Angular spec: `npm run test:single -- src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/components/ucsr-required-fields-panel/ucsr-required-fields-panel.component.spec.ts`
- Angular build: `npm run build`
- Browser verification at 1174x700: agency list reported `clientHeight=369`, `scrollHeight=540`, and wheel scrolling changed `scrollTop` from `0` to `171`.
