---
name: omp-browser-compositor-viewport
description: DOM visibility can exceed the browser window captured by CDP.
type: reference
modified: 2026-11-25T10:16:02.307Z
---

OMP-managed Chromium can expose an emulated DOM viewport larger than its actual browser window. In the M6 proof, DOM1250×900 and screen800×600 ran inside a1365×768 window; CDP `Page.captureScreenshot` with `fromSurface:false` produced a black lower area even though DOM bounds reported the target visible. **Why:** DOM visibility alone did not prove visual evidence. **How to apply:** compare `Browser.getWindowForTarget`, `Page.getLayoutMetrics` and `innerHeight` before changing application code. Keep the emulated viewport within the capturable window, scroll the target into view, save the PNG, then inspect that actual image. Here1200×500 exposed the target without changing application CSS. These dimensions are an observed fixture, not a universal setting.

Related [[M6 Container App Native Runtime and Exceptions]].
