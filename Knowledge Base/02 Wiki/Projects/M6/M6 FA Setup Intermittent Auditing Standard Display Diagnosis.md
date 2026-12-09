# M6 FA Setup Intermittent Auditing Standard Display Diagnosis

## Scope and status

On 2026-10-08 the user reported intermittent blank APFS Auditing Standard and AEFS Auditing Standard cells on production project E-049469-007. Reloading several times restores them. This is a source-based diagnosis, not a confirmed production root cause; no application code or production data was changed.

Three production loads during investigation displayed both auditing standards as `National Standards sufficiently Aligned with ISA/ISSAI`. No console warning/error was captured at the observed stable states. Network response bodies from a failing load were not captured. Workspace HEAD was `33d8b208`; deployed-code parity was not established.

## Production master API check — 2026-10-08

At the user's request, inspected actual production responses captured in Chrome DevTools from `fn-flex-sovops-m6-prd-sea.azurewebsites.net`:

- `GET /api/master/value-list?$filter=  (deleted ne true or empty(deleted))`: HTTP 200; 46 records. Exactly one `auditing-standard` list was present, active, with five ids.
- `GET /api/master/value?$filter=  (deleted ne true or empty(deleted))`: HTTP 200; 283 records. All five referenced auditing ids were present, active, with nonempty names and no deleted property. No auditing id was missing.

Verified ids/names:

| Id suffix (prefix `auditing-standard:`) | Name |
| --- | --- |
| isa | ISA |
| issai | ISSAI |
| national-standards-sufficiently-aligned-with-isa-issai | National Standards sufficiently Aligned with ISA/ISSAI |
| national-standards-not-aligned-with-isa-issai | National Standards not Aligned with ISA/ISSAI |
| not-clearly-identified | Not Clearly Identified |

This rules out missing/mismatched static master options in this captured successful load. It weakens the previous leading hypothesis; the fixture proves empty-cache behavior only, not a production data defect. A failing-load response or runtime observation is still needed to distinguish transient response differences from frontend initialization/async state. The production root cause remains unconfirmed.

Only response JSON was copied for inspection; no credential values were persisted. No API mutation or application-code change was made.

## Slow network distinction — 2026-10-08

Slow responses can delay display and expose an ordering defect, but do not by themselves establish an empty-response/cache defect. Current RuleV2Service.initializePage waits for master warmup via Promise.all before publishing page metadata; FinancialAccountingSetupService waits for page init, then awaits all six field lookups and includes them in loadData's forkJoin. A cached in-flight Promise is not an already-resolved empty option list.

Extended the source-extracted fixture harness with deferred master/value-list and master/value responses. Lookup remained pending until both responses were released, then returned the expected ISA option. This verifies that the shared lookup path handles delayed complete responses in the fixture. It does not verify the complete Angular component lifecycle under throttling or parity of deployed production code.

FieldComponent's options effect is async and assigns _options after await without a request-version/cancellation guard. Overlapping executions are a possible stale-result mechanism requiring a lifecycle repro, not a confirmed diagnosis for these two fields. Timing alone does not prove overlapping executions return different options.

Diagnostic distinction: if values appear after requests finish without reload, delay is plausible; if the fields remain blank after complete valid responses, inspect model/option state, metadata readiness, overlapping effects, and errors. A controlled throttled successful-load versus failing-load comparison is the next experiment if requested.

## Initial hypothesis: shared lookup and empty cache

Both fields use the same master value-list `auditing-standard`. `FieldSelectComponent.getSelectedOptionName()` returns an empty string when no option id matches the stored model value. A blank cell therefore does not prove persisted financial-accounting data is missing.

`RuleV2Service._lookupToAsync()` joins master/value-list ids to master/value records, silently skips missing value definitions, and caches the resulting Promise in `rawFieldOptionsCache`. Empty successful responses remain cached for the page lifecycle. `teardownPage()` clears this cache. A failed request is a separate case: this harness exercised a successful but incomplete response, not an HTTP error.

A temporary harness extracted the actual `_lookupToAsync`, `decorateRuntimeFilter`, and `getSelectedOptionName` methods from current source. With stored `auditing-standard:isa`, a complete list definition but absent value record produced zero options and a blank label. Making the mock data available without clearing cache still returned zero options; clearing cache produced the ISA label. This establishes the mechanism, but does not establish that production master responses are incomplete or why that would occur.

## Alternative: PFM ordering

`FinancialAccountingSetupService.loadPfmData()` queries current-year country PFM entries and overwrites externalAuditStandards for every matching External Audit entry, including undefined values. It selects neither latest entry nor an explicit unique record. Duplicate active entries for the same country/year/section/pillar can therefore make defaults depend on response ordering. Duplicate matching config entries can also affect which subsection id is selected.

A harness extracted actual `loadPfmData()`: [valid, blank] yielded no externalAuditStandards; reversing the order yielded ISA. Production duplicates have not been confirmed. This alternative matters only when persisted APFS/AEFS auditing fields are blank and PFM defaults are needed; defaults preserve existing selections.

## Existing protections and exclusions

Current source waits for `ruleService.page().init` before loading FA lookup maps and includes lookup loading in the loadData forkJoin. Do not assume the earlier metadata-readiness defect still exists locally. See [[M6 FA Setup Country FM Standard Defaults]]. Exact config-label matching is another known issue, but a fixed singular/plural mismatch by itself does not explain intermittent reload recovery; see [[M6 REG UCSR PFM Config Mapping Mismatch]].

## Evidence needed to confirm production cause

Capture a failing load and compare core/financial-accounting apfsAuditingStandard/aefsAuditingStandard ids, metadata for both fields, master/value-list auditing-standard, corresponding master/value options, and console errors. If persisted ids exist but option ids are absent, investigate lookup responses/cache. If persisted fields are blank and lookup is valid, inspect IND current-year PFM entries and reference/config for duplicate/missing External Audit values.

## Reproduction

`node /tmp/m6-auditing-diagnosis.cjs` passed both fixture checks. The temporary script extracts methods via the installed TypeScript parser/transpiler and mocks RxJS API sources; it is not a regression test or an end-to-end production reproduction.

## Related

- [[M6 FA Setup Country FM Standard Defaults]]
- [[M6 REG UCSR PFM Config Mapping Mismatch]]
- [[M6 Project Workflows]]
