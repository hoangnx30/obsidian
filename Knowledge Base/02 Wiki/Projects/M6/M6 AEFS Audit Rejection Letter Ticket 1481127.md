# M6 AEFS Audit Rejection Letter Ticket 1481127

## Summary

Azure work item 1481127 identified formatting and source-data issues in the [[M6 Project Workflows|AEFS]] audit rejection letter generated from the AEFS submission/review monitoring flow.

## Correct Letter Contract

- The paragraph fiscal year end must be present as `DD-MMM-YYYY`, sourced from Financial Accounting setup / AEFS monitoring fiscal year end plus the monitoring fiscal year.
- The AEFS received date must use the monitoring actual submission date, not the audit-letter approval/rejection date, and render as `DD-MMM-YYYY`.
- The rejection response date is `Acceptance/Rejection Date + 60 days`, rendered as `DD-MMM-YYYY`.
- Timeliness wording renders either `within the time` for on-time submissions or `delayed by XX months beyond the time` for late submissions.
- Covenant clause text should come from [[M6 Project Workflows|Project Covenants]]: legal agreement covenants render as `Section X of the loan agreement`, project agreement covenants render as `Section X of the project agreement`, and both are joined with ` / ` when both exist. The DOCX template must not append an extra `of the loan agreement`.
- The future-submission reminder line appears only for delayed submissions and includes the management-letter phrase only when a management letter was uploaded.

## Implementation Notes

- Angular AEFS review payload now sends `agency.fiscalYearEnd` via `formatFiscalYearEndDate(...)` and uses the real `actualSubmissionDate` from the monitoring record.
- The Temporal AEFS activity resolves missing `covenantClause` before calling doc-gen, using `core/project` then `core/m3-covenant` because the workflow activity is the right server-side boundary for Cosmos lookups.
- `ops-fm-doc` normalizes AEFS audit-letter dates in a shared utility and keeps the DOCX templates focused on display placeholders.

## Related

- [[M6 AEFS Acceptance Letter Ticket 1423280]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 APFS AEFS Resubmission Audit Letter Plan]]
