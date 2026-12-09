---
type: note
status: fixed
created: 2026-08-22
updated: 2026-08-22
tags:
  - knowledge-base/projects/m6
  - angular
  - layout
---

# M6 Project Task Content Body Padding

## Summary

On `/tasks/project-tasks?user=MKL`, the `.content-body` bottom padding is applied by the global layout rule in [[M6 Architecture Overview]], but the page can make it look clipped because the route-specific scroll container uses a fixed viewport calculation.

## Evidence

Runtime inspection in Chrome showed:

- `.content-body` computed `padding-bottom: 32px` and `margin-bottom: 32px`.
- `.content-body-container` computed `height: calc(100vh - 190px)` from `m6/src/app/features/task/project-task/project-task.component.css`.
- The container started at `top: 229px` in the rendered page, so `100vh - 190px` made the container extend about 39px below the visible parent.
- Ancestor `mat-sidenav-content` uses `overflow: hidden`, so the excess lower area is clipped.

## Implication

The problem is not that `.content-body` lacks bottom padding. The more likely cause is the fixed-height override on `.content-body-container`, combined with nested page/header/banner height and hidden overflow on the Material sidenav content.

## Related

- [[M6 Architecture Overview]]
- [[M6 Project Workflows]]

## Fix

The task page CSS now sizes the task shell with flex layout instead of viewport subtraction:

- `m6/src/app/features/task/task.component.css` makes the task route host/page/content a full-height flex column.
- `m6/src/app/features/task/project-task/project-task.component.css` makes the routed project-task host and `.content-body-container` flex to the remaining height.
- `m6/src/app/features/task/country-task/country-task.component.css` applies the same fix to the parallel country-task tab.

The route-specific `height: calc(100vh - 190px) !important` and parent `height: calc(100vh - 64px) !important` overrides were removed from the task feature. Runtime verification showed `.content-body-container` bottom aligned with `mat-sidenav-content` bottom, and scrolling to the bottom preserved the visible bottom gap from `.content-body` padding/margin.
