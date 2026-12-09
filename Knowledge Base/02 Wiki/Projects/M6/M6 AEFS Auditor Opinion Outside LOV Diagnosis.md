# M6 AEFS Auditor Opinion Outside LOV Diagnosis

## Scope

Read-only browser diagnosis on 2026-10-13 for [bug 1515736](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1515736/). Related: [[M6 Project Workflows]], [[M6 APFS Submission Status Display]], [[M6 Architecture Overview]]. No application source or deployed business data was changed.

## Browser evidence

DEV project E-058396-001, agency Maharashtra State Electricity Distribution Co Ltd, FY2026, monitoring ID `407068b4-71eb-44f5-8543-3cb208a50d41`: review completed 05-Oct-2026, Submitted/Reviewed/Complied, Auditor Opinion = `Modified with Emphasis of Matter paragraph`. The sibling resubmission row shows Unqualified. The same invalid opinion appears on Submission and Review Monitoring. In the completed review checklist, C.3 Type of auditor opinion is a blank disabled dropdown. Its comment describes an unqualified opinion with emphasis-of-matter paragraphs and says the opinion is not modified. This is browser checklist content, not independent verification of the PDF.

The browser row assertion was run twice and detected the exact invalid displayed string. Production for this project currently shows unsubmitted/unreviewed rows, so the supplied DEV reproduction must not be confused with production data.

## Confirmed code behavior

- `m6-functions/src/services/aefs/aefsService.js:202`: Audit Genie ingestion uses exact label mapping, then falls back to raw `q.answer`; `response` receives that value at line 217. The C.3 clearing helper only handles some no-opinion cases without evidence, not a complete opinion allowlist.
- `m6-reference/rule/field/aefs-review:response.json`: C.3 dropdown allows unqualified, qualified, disclaimer and adverse canonical IDs.
- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/aefs-monitoring/aefs-monitoring.component.ts:236`: workflow-backed opinions come from completed C.3 review records. `getReviewResponse` at line 569 falls back to the raw response when master lookup misses. `formatAuditOpinionDisplay` returns any nonempty value unchanged.
- `m6/src/app/features/project/project-detail/aefs/aefs-submission-review-monitoring/aefs-submission-review-monitoring.component.ts:653`: the detail page also reads C.3, then formats arbitrary text rather than validating membership.

## Diagnosis and evidence limit

There is a concrete missing validation boundary: unmapped Audit Genie answers can be stored as free text, and monitoring displays unknown responses verbatim. Browser symptoms strongly fit this path. The exact original persisted API response / Audit Genie payload for this record was not captured, so AI provenance for this historical row remains an inference. Native DevTools inspection was inconclusive; no tokens or credentials were extracted.

## Proposed repair

Validate and normalize the C.3 answer to canonical AEFS opinion IDs at ingestion, leaving ambiguous outputs for reviewer correction. Add an explicit opinion allowlist at display boundaries so invalid data cannot appear as an allowed opinion. Review and repair existing affected records with verified source evidence; do not map every emphasis-of-matter phrase automatically to Unqualified. Add a logic regression test using this unmapped answer in `m6-functions/__test__/services/aefsService.test.js`. Also inspect the separate AEFS letter path: it calls shared `deriveAuditorOpinion`, which currently looks for APFS C.3.i rather than AEFS C.3; this was observed statically and is not established as the cause of bug 1515736.
