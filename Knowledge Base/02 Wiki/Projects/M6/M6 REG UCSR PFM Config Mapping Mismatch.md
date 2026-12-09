# M6 REG UCSR PFM Config Mapping Mismatch

## Summary
On REG, project `1005458-000` can load UCSR and FA setup APIs, but direct Angular deep links still return HTTP `404` at the document request. Separately, APFS auditing standard defaulting fails because the REG reference config label does not match the frontend constant.

## Evidence
- UCSR route: `/projects/1005458-000/fm-setup/use-of-country-system-reporting?user=NVF` renders after login, but the document request status is `404` with Azure Storage `WebContentNotFound` behavior.
- FA setup route: `/projects/1005458-000/fm-setup/financial-accounting-reporting-and-auditing?user=NVF` renders the table after login, but the document request also returns `404`.
- UCSR data for PRC exists for `year eq 2026`.
- REG `reference/config` has a `pfm_subsection` named `External Audit Standard` with id `df36f389-f954-4acf-a579-8cf694cf4c1d`.
- Frontend code looks for `PFM_LABELS.EXTERNAL_AUDIT_STANDARDS`, whose value is `External Audit Standards`.
- The PFM response stores the external audit standard under the dynamic key `df36f389-f954-4acf-a579-8cf694cf4c1d` with value `National Standards Sufficiently Aligned with ISA/ISSAI`.
- FA setup UI defaulted APFS Accounting Standard to `National Standards (Accrual) Sufficiently Aligned with IAS`, but APFS Auditing Standard remained blank.

## Root Cause
The External Audit PFM subsection setting in REG is singular (`External Audit Standard`) while the Angular code requires plural (`External Audit Standards`). Because the config id is not found, the client never reads the dynamic PFM field for external audit, so APFS/AEFS auditing standard defaults cannot be mapped.

## Recommended Fix
Fix the REG reference config data so the `pfm_subsection` name is exactly `External Audit Standards`, or make the frontend lookup more robust by matching by field id/name or accepting the singular legacy label.

The hosting `404` deep-link issue is separate: Azure Static Website serving `index.html` as `errorDocument_404Path` still returns HTTP 404. A Front Door/CDN/app gateway rewrite to `/index.html` with status 200 is needed for clean Angular deep links.

## Related
- [[M6 FA Setup Country FM Standard Defaults]]
- [[M6 Country and Reporting Flows]]
- [[M6 Frontend Layout Contract]]

## 2026-08-30 Fix Applied
Updated REG Assessment Module > PFM Specific Sections record `df36f389-f954-4acf-a579-8cf694cf4c1d` from `External Audit Standard` to `External Audit Standards` via the settings UI. The PATCH request set only `/name` and returned HTTP 200. Reloading FA setup for project `1005458-000` showed APFS Auditing Standard defaulting to `National Standards sufficiently Aligned with ISA/ISSAI` for the three PRC agencies.
