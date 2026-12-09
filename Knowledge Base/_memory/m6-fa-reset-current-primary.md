---
name: m6-fa-reset-current-primary
description: FA Reset refreshes the current published primary in both modes
type: project
modified: 2026-11-05
---

FA Setup Reset must resolve the current published, active, nominated primary FM team member on every replacement or fresh start, setting both `fmTeamMemberId` and `qaId`; do not reuse old instance/nomination actors. **Why:** DEV project E-049450-015 retained inactive BTI although published primary was SZM, and replacement Reset perpetuated stale inputs. **How to apply:** reuse `getFMReviewByProjectNumber`; fail before Temporal termination/lifecycle deletion when current lookup fails or is blank. UCSR and deadline behavior remain unchanged. DEV PR109982 and PRD PR109988 contain only implementation/tests, with no README addition. PRD promotion starts from prd rather than importing unrelated DEV split-identity work; it discloses an unrelated FC/FMC fake-timer timeout reproduced on untouched prd. See [[M6 E-049450-015 FA Setup Stale Assignment]].
