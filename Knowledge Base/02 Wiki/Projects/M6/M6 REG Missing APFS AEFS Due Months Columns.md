# M6 REG Missing APFS AEFS Due Months Columns

## Diagnosis — 2026-10-29

REG project E-052282-001 with user DME displays 11 setup columns, omitting APFS Months Due after Fiscal Year and AEFS Months Due after Fiscal Year. DEV displays both columns even when cells are readonly.

The missing columns are caused by a later frontend deployment from prd overwriting REG after the user's dev deployment. This is confirmed by public served bundles and Azure pipeline logs, not inferred from different bundle hashes alone.

## Deployment evidence

- Pipeline m6-frontend, definition 1636, run [439897 / 20261029.2](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=439897) uses refs/heads/dev at fc636bdd6fc51d5a84a88db382cf3e655d49931c, with DEV/TST/REG enabled. Run finished at 15:33:43 Vietnam time.
- Subsequent run [439951 / 20261029.3](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=439951) uses refs/heads/prd at b45cc54d949dea858a1c2d5eb145e76c93f47244, with REG and PRD enabled.
- Run 439951 log 37 builds main-JAJ6TCDC.js and chunk-ZXRZ4CDE.js.
- Its log 53 uploads reg-drop to sam6uiregsea, including those exact files, between 15:43:20 and 15:43:42 Vietnam time.
- A fresh public HTTP read of REG returns main-JAJ6TCDC.js; its FA setup chunk-ZXRZ4CDE.js lacks both due-month headers and goes directly from APFS Required? to Auditor Type.
- DEV serves main-RBOXLXMA.js and FA setup chunk-Y3ARIQ4A.js, containing both headers.

## Code behavior and resolution

FinancialAccountingSetupComponent declares both month columns in TABLE_ATTRIBUTES. tableAttributes only removes countryName for single-country projects; permissions affect editable state. Shared TableComponent includes attributes unless show is false. The observed omission is explained by deployed code without these columns, independently of project data or DME permissions.

Restore the intended dev frontend build to REG, or include the feature in the intended release branch before deployment. Coordinate REG runs because a later prd run with deploy_to_reg enabled can overwrite it again. No deployment, application mutation, or source-code changes were performed during diagnosis.

## Related

- [[M6 Configurable APFS AEFS Due Months]]
- [[M6 Project Workflows]]
- [[M6 Operations and Testing]]

## REG restored — 2026-10-29

At the user's request, queued frontend pipeline 1636 run [440046 / 20261029.4](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=440046) from refs/heads/dev at fc636bdd6fc51d5a84a88db382cf3e655d49931c. Only deploy_to_reg was enabled. Unit tests passed; REG build and deploy_reg succeeded. Snyk policy validation reported an error with its existing warning/continue behavior; no pipeline controls were modified. Run finished at 16:46:48 Vietnam time. Reloading the original REG project/user URL confirmed both APFS and AEFS month headers in the DOM (13 columns); screenshot captured. No application data was edited.
