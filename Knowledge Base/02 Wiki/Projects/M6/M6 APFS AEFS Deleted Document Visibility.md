---
type: note
status: published-prs
created: 2026-11-11
updated: 2026-11-11
tags:
  - m6
  - apfs
  - aefs
  - documents
---

# M6 APFS AEFS Deleted Document Visibility

## Contract

The APFS and AEFS Documents panels share `RefDocMonitoringService` in `m6/src/app/features/project/project-detail/apfs/components/ref-doc-monitoring/`.

`loadRefDocs` now requests all `ref-doc` metadata, including soft-deleted records. The request retains `projectNumber`, `type`, and the optional family-specific monitoring id. It no longer adds `(deleted ne true or empty(deleted))`.

The Angular service filters `deleted === true` before sorting and setting `refDocs`, returning the same active-only list to subscribers. Documents with `deleted: false` or no deletion flag remain visible. Deleted metadata is fetched but not retained in frontend list state. Existing table, upload eligibility, single-document-type checks, submission details and AI consumers therefore keep receiving only active documents without caller changes.

The change does not alter backend authorization, SharePoint files, workflow execution or the separate PDF-source queries in the review services. Monitoring-id scoping remains as documented in [[M6 APFS Resubmission Monitoring Id]].

## Verification

- Two focused regression tests failed before the implementation and passed afterward: mixed active/deleted/legacy rows and an AEFS response containing only deleted rows.
- Full Angular suite: 2,516 passed, 17 skipped; command exited successfully. After test-only cleanup removed redundant baseline operations and an incidental assertion, both final focused tests passed again; production code was unchanged.
- Production build passed with bundle-size and CommonJS warnings; final changed-file ESLint and Prettier checks passed.
- Disposable Node smoke runner imported the actual Angular service and shared utilities with an API boundary stub. It checked exact project/type/monitoring filters for APFS and AEFS, active-only returned/state lists, deletion from local state, unscoped query behavior and unchanged deleted input metadata. Runner removed after use.
- An isolated browser opened the local frontend and reached ADB authentication. No authenticated Documents rendering or real API transport verification is claimed.
- Published in completed dev [PR110653](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110653), commit `411f6cd34`; clean isolated dev full suite2,327passed/17skipped and build/hooks pass. Ported unchanged into active PRD [PR110791](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110791), tip `c58db1e1f`; PRD full frontend suite2,216passed/21skipped, build and lint pass. Both link1540300. No PRD merge/deployment executed.

## Related

- [[M6 Project Workflows]]
- [[M6 APFS Resubmission Monitoring Id]]
- [[M6 APFS AEFS Upload Completion Actions]]
- [[M6 Incident 1540300 ML Section C Reprocessing]]
