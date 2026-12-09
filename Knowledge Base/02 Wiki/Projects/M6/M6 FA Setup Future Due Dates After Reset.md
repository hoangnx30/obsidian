# M6 FA Setup Future Due Dates After Reset

## Status check — 2026-10-26

[Bug1535819](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535819/) remains New. Its requirement is to recalculate APFS and AEFS monitoring due dates for applicable future fiscal years that have not yet been submitted after setup is reset, a configured month offset changes, and setup is completed again. The report uses project E-051137-003 and APFS offset 6 → 7 as an example.

The latest fetched worker origin/dev still does not implement this requirement. Financial Accounting Setup completion starts createApfsAefsMonitoring, which calls createFaMonitoringRecords. In src/activities/fa-monitoring-creation.ts, the year loop calculates a candidate date, then skips a key already in existingMonitoringKeys. Only new items are passed to upsertMany, so existing future-year rows retain their old deadlines. This shared activity covers both APFS and AEFS.

A separate AEFS helper in m6-functions can update some existing dates, but that does not replace the Temporal setup-completion activity's skip-existing behavior or establish that this reset scenario is fixed.

Bug1534973 and frontend PR108545 address clearing Months Due when Required is unticked. They do not implement future monitoring due-date reconciliation after reset. Original feature1513289 intentionally preserved existing monitoring deadlines.

No code or live data was changed during this status check. A dedicated fix is still needed for1535819.

## Related

- [[M6 Configurable APFS AEFS Due Months]]
- [[M6 FA Setup Clear Due Months on Required Toggle]]
- [[M6 APFS AEFS Monitoring Due Dates]]

## Expanded ticket requirements — 2026-10-26

A newly supplied requirement changes eligibility to FY2025 onward with Not Yet Submitted status, retains Document Upload task identities, and requires task/notification synchronization after configuration changes. New ticket ID was not supplied. See [[M6 APFS AEFS Due Date Reconfiguration Concerns]] for open business decisions and code-backed concerns; no implementation has been started.
