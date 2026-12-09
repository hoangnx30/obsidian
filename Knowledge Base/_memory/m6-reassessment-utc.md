---
name: m6-reassessment-utc
description: FM Reassessment uses UTC for monitoring date comparisons.
type: project
modified: 2026-12-09T04:19:37.387Z
---

The user confirmed UTC for FM Reassessment monitoring date rules on2026-12-02. Eden20408790v1 establishes the end-of-due-day boundary for Not Complied. Eden **20439518v1** on2026-12-09 explicitly confirms **include today** for monitoring-item selection. **Why:** selection and overdue classification must not depend on browser timezone or be conflated. **How to apply:** compare UTC calendar dates; a Planned Completion Date equal to today is eligible for latest-past selection. An outstanding item becomes overdue on the following UTC day, not merely because it is selected for display today. This concern is resolved. This is not a global M6 timezone change, an instruction to overwrite Complied/Cancelled items, or an implementation claim.

Related: [[M6 FM Reassessment Revamp Ticket 1535931]], [[m6-reassessment-ui-review-boundary]].
