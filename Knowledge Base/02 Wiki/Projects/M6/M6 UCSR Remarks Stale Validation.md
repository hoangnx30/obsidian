# M6 UCSR Remarks Stale Validation

## Summary

Ticket 1475515 reported `Use of Country System Reporting Setup` for project `10014867-000`, where `Skills Development Fund / Financial Reporting` showed `Remarks (Planned Extent of Use)` as required even after `Planned Extent of Use` was `Fully Used`.

Browser inspection on 2026-08-24 showed the current production tab no longer reproduced the error: all three `Financial Reporting` rows were `Country Systems = Yes`, `Planned Extent = Fully Used`, `Remarks` blank, and the page showed `Required Fields Completed`.

## Diagnosis

The rule for `country-system:remarks` only requires remarks when `country-system:planned-extent-of-use` is present and not `planned-extent-of-use:full`.

The ticket screenshot showed a stale inline field error: the right-side required-fields panel already showed completed status, while the inline `Remarks` control still displayed `Field is required`. This points to client-side validation state not clearing immediately after a dependent field changed, not a [[Temporal]] or workflow-transition issue.

## Current Safeguard

The shared Angular `<field>` component listens for `ENTITY_EVENTS.ITEM_PROPERTY_UPDATED` on sibling fields in the same row and calls `updateValueAndValidity` on the current control. That should clear conditional required errors after fields such as `Planned Extent of Use` change.

Focused validation:

- `npm run test:single -- src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/use-of-country-system-reporting.component.spec.ts`
- Result: `51 SUCCESS`

## Related

- [[M6 Country and Reporting Flows]]
- [[M6 UCSR Agency Selection and Reopen Plan]]
