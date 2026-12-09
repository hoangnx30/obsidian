# M6 Angular Route Layout Audit

Date:2026-11-24. Implemented directly in the existing local m6 working copy without a worktree; later committed and published to dev at the user's request. No merge or deployment. See [[M6 Frontend Layout and Scroll Ownership]] and [[M6 Architecture Overview]].

## Inventory

TypeScript AST traversal of all10 Angular route files resolves nested/spread route arrays and FM_REASSESSMENT_PAGE_PATH:86 route entries,79 component entries (6 container entries),73 leaf screens =71 concrete patterns +2 wildcard fallbacks;7 redirects. Counts are an inventory, not a claim that every permission/data state passed.

## Corrections and runtime checks

- Reports: all21 detail URLs plus index inspected. One32px outer inset,24px content/Filters gap, local bounded drawer. The final gap is outside the actual `#scrollable` pane so wide content cannot paint over it; `mat-sidenav-content` is a non-scrolling frame. Final Country Risk proof: main800px/filter452.5px independently, frame/shell0, header y64; settled gap24.406px. Project Risk proof: main600px, frame/shell0. Mobile390px overlay has583px body, no residual gutter and document width390.
- Report index:24px grid gaps,32px group spacing and outer inset, equal-height cards per row; desktop1440 and handset390 checked.
- FMAP/FSMA lists: nested0px hosts restored; exact E049 lists legitimately empty, E053 FMAP19 records populated. FM PPR: removed duplicate body and padding, four populated agencies; rating89 in normal Today variant.
- Reassessment (old/new), UCSR and APFS/AEFS page templates no longer duplicate the shared body. Intermediate sidebar/evidence wrappers propagate bounded height.
- Seven standalone action/covenant form routes verified at1100×800 and1440×1000; overflow-beyond-viewport and FC/FMC sidebar growth corrected.
- Responsive project header at1024: scrollWidth1181→964px for964px width; no document/shell scrolling.
- Bare APFS/AEFS redirects were broken; now redirect to the corresponding FM Setup monitoring list, preserving query impersonation. Existing parameterized detail paths remain intact.

## Route-by-route coverage

Parameters below are route patterns; samples use existing UI-discovered IDs. Missing IDs and access guards are explicitly not counted as UI passes. Data-empty surfaces do not certify populated behavior.

| Route pattern | Status | Sample URL path | Evidence / limit |
|---|---|---|---|
| `/tasks` | UI layout checked | `/tasks` | Task UI visible; route defaults follow existing saved preference. Existing long tables retain their internal scroll. |
| `/tasks/country-tasks` | UI layout checked | `/tasks/country-tasks` | Direct load follows existing saved-tab preference; native Country FM Tasks selection observed at exact country route with21 rows and808px body. |
| `/tasks/project-tasks` | UI layout checked | `/tasks/project-tasks` | Task UI visible; route defaults follow existing saved preference. Existing long tables retain their internal scroll. |
| `/projects` | UI layout checked | `/projects` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/apfs/submission-review-monitoring/:monitoringId` | UI layout checked | `/projects/E-049423-005/apfs/submission-review-monitoring/065fb153-2e47-4cde-ae85-ad3d594e848b` | Real monitoring link; one32px body,726px submission /680px review viewport; applicable internal wheel scroll with shell0. Evidence-folder Graph/SharePoint access may fail403/400 independently. |
| `/projects/:projectNumber/apfs/review/:monitoringId` | UI layout checked | `/projects/E-049423-005/apfs/review/065fb153-2e47-4cde-ae85-ad3d594e848b` | Real monitoring link; one32px body,726px submission /680px review viewport; applicable internal wheel scroll with shell0. Evidence-folder Graph/SharePoint access may fail403/400 independently. |
| `/projects/:projectNumber/apfs/management-letter-review/:monitoringId` | UI layout checked | `/projects/E-049423-005/apfs/management-letter-review/065fb153-2e47-4cde-ae85-ad3d594e848b` | Real monitoring link; one32px body,726px submission /680px review viewport; applicable internal wheel scroll with shell0. Evidence-folder Graph/SharePoint access may fail403/400 independently. |
| `/projects/:projectNumber/apfs/disbursement-reconciliation/:monitoringId` | UI layout checked | `/projects/E-049423-005/apfs/disbursement-reconciliation/065fb153-2e47-4cde-ae85-ad3d594e848b` | Real monitoring link; one32px body,726px submission /680px review viewport; applicable internal wheel scroll with shell0. Evidence-folder Graph/SharePoint access may fail403/400 independently. |
| `/projects/:projectNumber/apfs/disbursement-demo` | Existing empty-state UI checked | `/projects/E-049423-005/apfs/disbursement-demo` | Positive680px body; persisted disbursement data absent in E049 and E053, so populated-results behavior not verified. |
| `/projects/:projectNumber/apfs/disbursement-recon/:monitoringId` | Existing empty-state UI checked | `/projects/E-049423-005/apfs/disbursement-recon/065fb153-2e47-4cde-ae85-ad3d594e848b` | Positive680px body; persisted disbursement data absent in E049 and E053, so populated-results behavior not verified. |
| `/projects/:projectNumber/aefs/submission-review-monitoring/:monitoringId` | UI layout checked | `/projects/E-049423-005/aefs/submission-review-monitoring/acd3b4c4-0fdb-4a68-9ce3-8854d7c36aa7` | Real monitoring link; one32px body,726px submission /680px review viewport; applicable internal wheel scroll with shell0. Evidence-folder Graph/SharePoint access may fail403/400 independently. |
| `/projects/:projectNumber/aefs/review/:monitoringId` | UI layout checked | `/projects/E-049423-005/aefs/review/acd3b4c4-0fdb-4a68-9ce3-8854d7c36aa7` | Real monitoring link; one32px body,726px submission /680px review viewport; applicable internal wheel scroll with shell0. Evidence-folder Graph/SharePoint access may fail403/400 independently. |
| `/projects/:projectNumber/action-plans/fsma/creation` | UI layout checked | `/projects/E-053260-001/action-plans/fsma/creation` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/action-plans/fmap/setup/:actionPlanId` | UI layout checked | `/projects/E-053260-001/action-plans/fmap/setup/d4ed999b-d5f6-4bb8-91e9-cb57f9cfbe12` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/action-plans/fmap/monitoring/:actionPlanId` | UI layout checked | `/projects/E-053260-001/action-plans/fmap/monitoring/a82e9fcc-41a2-4125-8aa6-6f14349f7ed3` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/action-plans/fsma/setup/:actionPlanId` | No real record ID found — not a UI pass | — | E049/E053/E055 samples empty; migrated FMSetup global summary4812 records contains no FSMA, but does not establish absence of non-migrated FSMA. |
| `/projects/:projectNumber/action-plans/fsma/monitoring/:actionPlanId` | No real record ID found — not a UI pass | — | E049/E053/E055 samples empty; migrated FMSetup global summary4812 records contains no FSMA, but does not establish absence of non-migrated FSMA. |
| `/projects/:projectNumber/fm-setup/fc/setup/:actionPlanId` | UI layout checked | `/projects/E-049423-005/fm-setup/fc/setup/ff087d4a-4ae4-4af8-bb44-285f753261e9` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/fc/monitoring/:actionPlanId` | UI layout checked | `/projects/E-049423-005/fm-setup/fc/monitoring/1b051254-f845-43e1-87df-c3779824099c` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/fmc/setup/:actionPlanId` | UI layout checked | `/projects/E-049423-005/fm-setup/fmc/setup/b4f004fc-a3c4-417f-8c4d-cc800bbdcb82` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/fmc/monitoring/:actionPlanId` | UI layout checked | `/projects/E-049423-005/fm-setup/fmc/monitoring/fb26b89e-dc2a-485a-8fd8-d4fa59e88245` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-reassessment/creation` | UI layout checked | `/projects/E-049423-005/fm-reassessment/creation` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-reassessment/:fmReassessmentId` | No real copy ID found — not a UI pass | — | Normal old Reassessment UI responses for E049/E053 yielded no eligible createdFrom=fm-reassessment control-risk copy IDs. No fake-ID form opened. |
| `/projects/:projectNumber/overview` | UI layout checked | `/projects/E-049423-005/overview` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/preliminary` | UI layout checked | `/projects/E-049423-005/preliminary` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/financial-management-assessment/reassessment` | UI layout checked | `/projects/E-049423-005/financial-management-assessment/reassessment` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/financial-management-assessment` | UI layout checked | `/projects/E-049423-005/financial-management-assessment` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/financial-analysis` | UI layout checked | `/projects/E-049423-005/financial-analysis` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-readiness` | UI layout checked | `/projects/E-049423-005/fm-readiness` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-team-member-nomination` | UI layout checked | `/projects/E-049423-005/fm-team-member-nomination` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-reassessment` | UI layout checked | `/projects/E-049423-005/fm-reassessment` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-ppr` | UI layout checked | `/projects/E-049423-005/fm-ppr` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/action-plans/fmap` | UI layout checked | `/projects/E-049423-005/action-plans/fmap` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/action-plans/fsma` | UI layout checked | `/projects/E-049423-005/action-plans/fsma` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/financial-accounting-reporting-and-auditing` | UI layout checked | `/projects/E-049423-005/fm-setup/financial-accounting-reporting-and-auditing` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/apfs-monitoring` | UI layout checked | `/projects/E-049423-005/fm-setup/apfs-monitoring` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/aefs-monitoring` | UI layout checked | `/projects/E-049423-005/fm-setup/aefs-monitoring` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/project-covenants` | UI layout checked | `/projects/E-049423-005/fm-setup/project-covenants` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/fmc` | UI layout checked | `/projects/E-049423-005/fm-setup/fmc` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/fc` | UI layout checked | `/projects/E-049423-005/fm-setup/fc` | Bounded visible body; shell remains stationary. |
| `/projects/:projectNumber/fm-setup/use-of-country-system-reporting` | Layout checked; agency content unavailable | `/projects/E-049423-005/fm-setup/use-of-country-system-reporting` | One673px body on E049,651px on E053. Master areas return8, country-system records/agency selections empty; grouped agency cards remain0. No business-data/eligibility change. |
| `/projects/:projectNumber/**` | Existing fallback behavior checked | `/projects/E-049423-005/layout-audit-unknown` | Unknown project subpath renders existing “This page is under construction” fallback; no feature scaffold added. |
| `/countries` | UI layout checked | `/countries` | Bounded visible body; shell remains stationary. |
| `/countries/:countryId/overview` | UI layout checked | `/countries/BAN/overview` | Bounded visible body; shell remains stationary. |
| `/countries/:countryId/country-fm-assessment` | UI layout checked | `/countries/BAN/country-fm-assessment` | Bounded visible body; shell remains stationary. |
| `/countries/:countryId/sector-fm-assessment` | UI layout checked | `/countries/BAN/sector-fm-assessment` | Bounded visible body; shell remains stationary. |
| `/countries/:countryId/country-fm-action-plan` | UI layout checked | `/countries/BAN/country-fm-action-plan` | Bounded visible body; shell remains stationary. |
| `/countries/:countryId/country-fm-action-plan/:actionPlanId` | UI layout checked | `/countries/BAN/country-fm-action-plan/1235ab38-feac-4f30-a876-f675e1b23a02` | Bounded visible body; shell remains stationary. |
| `/countries/:countryId/projects` | UI layout checked | `/countries/BAN/projects` | Bounded visible body; shell remains stationary. |
| `/settings` | UI layout checked as T0A | `/settings?user=T0A` | All four tabs verified with 14px table/header text, one 32px inset and bounded tab-body scrolling. MKL/ANB/default guard redirects remain unchanged; user supplied T0A, no bypass. |
| `/reports` | UI layout checked | `/reports` | Index checked at1440 and390px:32px inset,24px grid gaps, equal72px card heights per desktop row, no document overflow. |
| `/reports/country-fm-risk-register` | UI layout checked | `/reports/country-fm-risk-register` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/preliminary-risk-assessment` | UI layout checked | `/reports/preliminary-risk-assessment` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/project-risk-register` | UI layout checked | `/reports/project-risk-register` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/workload-report` | UI layout checked | `/reports/workload-report` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/country-sector-risk-sustainability` | UI layout checked | `/reports/country-sector-risk-sustainability` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/country-pfm-systems-risk` | UI layout checked | `/reports/country-pfm-systems-risk` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/country-fm-asset-system` | UI layout checked | `/reports/country-fm-asset-system` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/country-sustainability-report` | UI layout checked | `/reports/country-sustainability-report` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/country-sustainability-env-audit` | UI layout checked | `/reports/country-sustainability-env-audit` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/fm-ppr-simulation` | UI layout checked | `/reports/fm-ppr-simulation` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/project-data-validation` | UI layout checked | `/reports/project-data-validation` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/project-covenants-tagging` | UI layout checked | `/reports/project-covenants-tagging` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/fmap-validation` | UI layout checked | `/reports/fmap-validation` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/fc-setup` | UI layout checked | `/reports/fc-setup` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/financial-accounting` | UI layout checked | `/reports/financial-accounting` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/fm-setup` | UI layout checked | `/reports/fm-setup` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/fma` | UI layout checked | `/reports/fma` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/agency-control-risk` | UI layout checked | `/reports/agency-control-risk` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/agency-partner` | UI layout checked | `/reports/agency-partner` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/m3-projects` | UI layout checked | `/reports/m3-projects` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/reports/audit-trail` | UI layout checked | `/reports/audit-trail` | Opened with ANB at1440×1000; visible report surface,32px inset. Shared final gutter/scroll behavior additionally exercised on Country FM Risk Register and Project Risk Register. |
| `/**` | Existing fallback behavior checked | `/layout-audit-unknown` | Unknown root URL resolves to saved/default page (observed BAN Overview). |

## Redirect coverage

| Entry | Correct target | Result |
|---|---|---|
| `/projects/:projectNumber/apfs` | `:projectNumber/fm-setup/apfs-monitoring` | Fixed; requested E049 URL lands on monitoring list with559px visible body and `?user=MKL` preserved. |
| `/projects/:projectNumber/aefs` | `:projectNumber/fm-setup/aefs-monitoring` | Fixed; requested E049 URL lands on monitoring list with559px visible body and `?user=MKL` preserved. |
| `/projects/:projectNumber` | `overview` | Navigated; expected target screen observed. Existing activity-setup fragment handling was not changed. |
| `/projects/:projectNumber/fm-activity-setup` | `fm-team-member-nomination#fm-activity-setup` | Navigated; expected target screen observed. Existing activity-setup fragment handling was not changed. |
| `/projects/:projectNumber/action-plans` | `fmap` | Navigated; expected target screen observed. Existing activity-setup fragment handling was not changed. |
| `/projects/:projectNumber/fm-setup` | `use-of-country-system-reporting` | Navigated; expected target screen observed. Existing activity-setup fragment handling was not changed. |
| `/countries/:countryId` | `overview` | Navigated; expected target screen observed. Existing activity-setup fragment handling was not changed. |

## Settings authorized follow-up

User supplied `T0A`; `/settings?user=T0A` passes the existing guard. Settings is no longer an inaccessible audit case. Regional Focals, Country Focals, Sectors and Assessment Module were checked by native tab navigation with the tab's associated content panel, not an outgoing animation panel.

- Removed the guessed viewport height and redundant outer scroll owners. One 32px outer inset, 16px tab-to-content gap, 24px card padding; Bootstrap wrapper gutters removed in all four tabs. Material tab styles are now scoped to Settings.
- Table/header/column-label text measured 12px before; all four tabs now measure 14px using the existing small-text token. Role descriptions changed from 8px to12px; title sizes and selected values remain unchanged.
- At1440×1000, selected panel body762px, card left inset32px and shell scroll0. Regional table has5 rows, Country/Sector paginate10 rows per page; Assessment exposes7 panels.
- At1024×768, selected panel wheel reaches600px while app header stays y64, tab strip y158, outer bodies/shell scroll0.
- At390×844, Country tab is keyboard-reachable, body606px, document width390px and table horizontal wheel reaches1314.5px without moving pane/document/shell horizontally.
- Captured no configuration-write requests while navigating tabs/expanding an assessment panel. No field selection, save or business action performed.
- After leaving Settings, Project Risk Register still has tab-body padding0, a759px report body and shell scroll0; the Settings tab CSS no longer applies outside its host.
- Follow-up build and changed-template ESLint pass. Existing Settings save-service suite:6 passed; no new UI tests.

## Verification and limits

- Final Angular production build passes; existing initial4.17MB warning budget, disbursement stylesheet and moment/CommonJS warnings remain.
- Post-hook committed-code verification: existing focused Reports/report-layout/FM PPR/FMAP/FSMA, Country/ContentBody and Settings save suites together pass **271 tests, with 1 existing skip**. No new UI unit tests.
- ESLint on changed layout/header/root-list templates/TypeScript and three modified route definitions passes.
- Three concrete screens still have no runtime UI pass: FSMA Setup/Monitoring detail IDs unavailable; old Reassessment copy-detail ID unavailable. Settings was subsequently verified with the user-provided T0A identity. No authorization bypass, fabricated IDs, seeding or business actions.
- UCSR agency groups remain unavailable on sampled data despite a positive body and8 area master records. Disbursement demo/recon only exercised existing preparation/empty states; evidence-folder access remains integration-limited.
- Route tab transitions involving slow data loads were observed only after content settled. Some automation waits timed out before later visible state; these are not recorded as successful transitions unless the state was subsequently observed.

## Publication

- [PR112778 — fix(layout): unify page scrolling and content spacing](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112778), source `fix/unify-page-layout-scroll` → `dev`, commit `8b94ed7a7917a77c107602a8e76ac85a77015bc5`.
- Dev PR112778 subsequently completed with merge commit `9a0f0703c3bb8caa19405f3bc507c1bd7410f303`, source `acdf4ddfc`. This was read back on2026-11-26. Production promotion does not imply a production merge or deployment.
- Both scoped pre-publication reviews approved with no required changes. Pre-commit ESLint and Prettier completed normally; the production build and combined 271-test run passed after the hooks.
- Committed-code browser smoke: T0A Settings table text14px with shell scroll0; MKL Country Risk report body759px, content/Filters gap24.40625px, non-scrolling frame and shell scroll0.
- PR includes uploaded Settings before/after and final report gutter screenshots. Uploaded bytes were downloaded and SHA-256 checked against the local originals.
- User-requested README exclusion: follow-up commit `acdf4ddfc1450f2b380ccfbfa127f3ec52728968` restores `README.md` exactly to its pre-PR content. Pushed to the same PR; the remote change inventory now contains138 files and no README. Layout code is unchanged; no tests/builds rerun for this documentation-only correction.

## Production backport compatibility

Production base `0805e5b757b2389e6aaadf3b10850202e1a70d89` differs from the original dev base. Promote only the layout merge `9a0f0703c3bb8caa19405f3bc507c1bd7410f303` relative to its first parent, not the feature branch's unrelated dev ancestors. The user requested a separate PR to `prd` and no README changes.

- Preserve production workflow conditions and controls while removing duplicate wrappers. Production has no annual Reassessment page or Project Risk Register component; do not add these dev-only features as layout dependencies.
- Production `M6ContentBody` lacks the generic `content-body-container` and `content-body` classes present on dev before the original layout PR. Add the generic theme classes to the existing component-specific classes so the global bounded-body rules and single32px inset apply. Keep component-specific classes used by production Disbursement CSS.
- Prepare the backport in an ordinary temporary clone, not a worktree, so the user's existing local dev checkout and preview remain unchanged.

### Production PR

- [PR113101 — fix(layout): backport unified page scrolling to prd](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113101), `release/prd-unify-page-layout` → `prd`, head `a3f22d02ea8d23626b4dd6e5cf17c97bea5ab0fa`.
- Exactly one commit above production base `0805e5b757b2389e6aaadf3b10850202e1a70d89`. Remote inventory confirms132 frontend files, no README, dependency/environment changes or absent dev-only components. Existing production controls and conditions remain; Angular AST comparison preserves business bindings across the five conflict-resolved templates.
- Pre-commit ESLint/Prettier and production build passed. Focused production suites passed245 tests with5 existing skips. Bundle/style-budget and moment/CommonJS warnings remain.
- A temporary Angular host rendered the actual production-base ContentBody, M6ContentBody and ReportDetailLayout components with real global styles. Both body variants had32px insets and936px bodies; wheel scrolling reached600px with header/document0. Report body872px, gutter24.40625px and hidden outer frame. At390px, Filters opens as an overlay, main width remains326px and document width390px.
- The smoke host must use the real `.content` ancestor because the shared theme's body rules are scoped there. The first fixture omitted that parent and measured0px inset; correcting the fixture, not the production code, produced the passing results.
- No fresh authenticated route audit was possible: the previous CDP session expired, the relay was disconnected and the available browser reached ADB federation login. The isolated host used labeled fixture rows, not fake business responses or authentication. Original dev screenshot evidence remains linked in both PRs; it is not a production-data UI pass.
- Read back Active/non-draft, successful merge preview and auto-complete off. Main working copy remains clean on `dev`; no worktree was created. Owned temporary clone, smoke host and browser/server were removed or stopped. No production merge, deployment or branch-policy bypass.


## Notification and viewport follow-up, 2026-11-26

User reported a bottom gap on APFS Monitoring and then prioritized Project notification CSS parity with APFS/AEFS notifications. Three existing frontend files changed directly on local `dev`: the accounting wrapper CSS and Project notification CSS/template. No TypeScript/business logic or README changes. Subsequently published to dev at the user's request.

- Accounting replay before correction: wrapper bottom1000px, scrollport bottom968px, parent bottom padding32px. Changing only that parent padding produced bottom gap0 and body854px instead of822px; scrollport top146px/left32px and agency margin21px remained unchanged. The fix is `padding: var(--financial-accounting-page-inset) var(--financial-accounting-page-inset) 0`.
- Rebuilt-source replay passes long/short APFS content, the shared AEFS layout,1440px/1024px/390px viewports. Long content scrolls600px while header/document stay0. Short content still fills the854px body without an outer bottom gap. The replay uses the actual accounting CSS, M6TabGroup and M6ContentBody, plus projected layout shells/fixture rows instead of authenticated Page/sidebar services.
- Both Project variants now measure the reference's14px title size,40px avatar/icon width,8px unread indicator and1rem timestamp margin. Indicators sit in the title header; long words and action buttons wrap. Native fixture events are `see:legacy`, `see:v2`, `see:v2`, `respond:actions:accept`, with no duplicate card activation from the action button. At390px, all Project cards and the document stay390px wide.
- Targeted template ESLint, formatting and production build pass. Existing Project/APFS-AEFS notification and APFS Monitoring suites pass172 tests. Existing bundle/style-budget and moment/CommonJS warnings remain. No new UI unit tests.
- The actual authenticated route reached federation login, so neither a signed-in APFS-page pass nor live notification-data verification is claimed. Owned temporary host/browser/server/screenshots were cleaned. See [[M6 Frontend Layout Contract]].

### Follow-up dev PR

- [PR113158 — fix(layout): align project notifications and APFS viewport](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113158), `fix/notification-card-parity-apfs-bottom-gap` → `dev`, commit `961701a8f95099715468e0e0a7c962267721cc18`.
- Remote file inventory matches exactly the three intended files, with no README or unrelated changes. Pre-commit ESLint/Prettier pass. Committed Git file objects match the source previously covered by the production build,172 focused tests and native component/layout smoke; those unchanged checks were not rerun just for publication.
- Rebuilt the actual committed notification components for labeled desktop/mobile screenshots. Legacy title14px, avatar40px and unread8px remain correct; mobile document width390px. Both uploaded attachments were downloaded and SHA-256 checked against local originals; the published description links the verified attachments and retains the authentication/replay limits.
- Read back Active/non-draft, correct dev target/head, successful merge preview and auto-complete off. No worktree, force-push, policy bypass, merge or deployment. Local checkout remains on the new feature branch with the same UI content. Owned screenshot fixture/browser/server/files were cleaned. Production PR113101 is unchanged.

### Follow-up production PR

- [PR113170 — fix(layout): align production notifications and APFS viewport](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113170), `release/prd-notification-parity-apfs-bottom-gap` → `prd`, final head `903ced7b896b9f7799e44d3e0165f15d322deadd`.
- PR113101 and DEV PR113158 were observed Completed before this publication; the earlier Active statuses above are their publication-time records. PR113101 merged as `6b1d5ac56`.
- Target advanced concurrently to `28691bffd` through notification PR112875. The source incorporates that target without force-push, preserves its newer legacy/current card business behavior and all45 non-layout template bindings/conditions, and applies presentation changes only. Production TypeScript, action guards and timestamp selection remain unchanged.
- After resolution, production build,53 existing focused notification/monitoring tests and lint/format hooks pass. Actual component fixtures prove desktop/390px typography, avatar/unread dimensions, no horizontal overflow and exact native click/Enter/Space/Accept/Return callbacks. Source APFS layout replay remains in DEV PR113158; no fresh signed-in production data-page pass is claimed.
- Merge hooks initially reformatted two inherited audit files. A corrective commit restores their exact target objects with hooks still enabled; a temporary local formatter ignore limited that restoration and was removed, not shipped. Remote inventory confirms exactly three CSS/template files and no README, tests, TypeScript or configuration changes.
- Read back Active/non-draft, successful merge preview, correct source/target/final head and auto-complete off. Final production-synced desktop/mobile screenshot attachments were downloaded and SHA-256 verified; the description links these replacements rather than the earlier base's fixtures. No merge to prd, deployment or branch-policy bypass.
- Used an ordinary temporary clone, not a worktree. Owned clone, fixture server/browser and screenshot files were removed. Main local checkout and working content were not switched or edited by this publication. See [[M6 Frontend Layout Contract]].

## Release APFS scroll regression, 2026-11-26

- Compared release `release/prd-26-nov-v1` at `360ec5ace0748daf02e507ab8c230179fb6d9af1` with dev `5e9f21e343f96d190622d7b43f158a2467bea39c`. Global styles, shared Page/Section/Tab and APFS/AEFS leaf CSS match. Complete stylesheet inventory has12 dev-only files under Reassessment/FM Activity Setup/Reports and five modified existing files; do not promote those unrelated changes just to fix APFS scrolling.
- The Accounting parent omitted the intermediate workflow-sidebar host from its bounded layout. Replay before correction has694px available, but sidebar/body grow3587px, body scrollHeight equals clientHeight, wheel stays0 and the root section clips content.
- Local correction reuses the existing Accounting flex rule for both `m6-project-workflow-sidebar` and its direct `.project-workflow-sidebar-container`, scoped to APFS/AEFS. Host-only correction passed long-content scrolling but failed short-content fill; constraining the drawer too resolves both. Nine selector lines, one CSS file; no TS/README/API/data changes.
- Final source-built replay uses actual M6TabGroup/M6ContentBody and source Page/Section/sidebar styles with labeled projection shells/rows. APFS/AEFS cases pass1440px/1024px/390px: native wheel700px, final marker reachable, one main body scroll owner, header/document0, no document horizontal overflow. Short content fills694px/594px/557px respectively without adding a scroll range.
- Final production build and targeted formatting check pass; existing bundle/style-budget and moment/CommonJS warnings remain. No new permanent UI tests. The available relay is disconnected and the browser reaches federation login, so full authenticated project data-page verification is not claimed.
- Switched the initially clean main checkout directly to the requested release branch, with the correction left uncommitted for local inspection. No worktree, commit, push or new PR. Owned replay scaffolding/server/browser/screenshots removed. See [[M6 Frontend Layout Contract]].

## Covenant scrollbar and handset tab check, 2026-11-26

- The APFS correction's Accounting-page prefix does not match Project Covenants. Covenant CSS is identical on the inspected release/dev branches and has an independent pre-existing clipping defect.
- Baseline source-layout replay uses actual legacy ContentBody/M6TabGroup, Material cards/drawers and source projection styles. Wheel works, but the scroll container's right expansion lies outside hidden Page/Section/ContentBody ancestors. This reproduces a missing scrollbar edge, not APFS's zero-overflow-range mechanism.
- Move the existing negative margin/right-width expansion from the inner body container to the direct PC/FMC/FC tab host, before the clipped chain. Desktop probes preserve PC table width1102px and FMC/FC1360px; no shared overflow behavior or quick-navigation gutter changes.
- Bound the header tab host with `min-width: 0` and prevent toggle buttons shrinking with a sufficiently specific scoped selector. Native handset tab clicks previously scrolled the hidden whole page horizontally; a scroll-only check then missed overlapping labels, which screenshot inspection caught. Final checks assert both page scrollLeft0 and label scrollWidth fitting clientWidth.
- Final source replay passes all three Covenant projection paths at1440px/1024px/390px, long/short content, native wheel/final row, unclipped scrollbar edge, no document/header movement, and readable tab labels. APFS/AEFS replay regression passes six viewport cases with full-height short bodies.
- Final production build and formatting check pass with existing budget/CommonJS warnings. No new UI unit tests or business/data checks are claimed. Available real-session verification remains unavailable; screenshots/replays are clearly labeled fixtures, not signed-in project data.
- Left two intended local CSS changes on `release/prd-26-nov-v1`, including the preceding Accounting fix. No README/TS/API/config change, commit, push, PR or worktree. Owned Covenant probe/browser/server/screenshots cleaned. See [[M6 Frontend Layout Contract]].

## Signed-in scrollbar and History verification, 2026-11-26

- The user completed ADB login in visible managed tab `m6-live-layout`. Subsequent read-only live checks used E-049423-005 URLs carrying `?user=MKL`; a separate `m6-live-check` tab avoided competing with navigation in the user's tab. These are real application pages/data, not the earlier fixture replay.
- Accounting previously left the scrollport inside the page's right padding. Moving that inset into the body container, with a matching tab-header inset, exposes the right scrollbar while preserving the first APFS agency-card width1320px and Accounting Setup content width1572px. Header/card/quick-navigation spacing remains.
- All Covenant tabs already reached the right edge. The user's additional bottom-margin report came from the parent32px bottom padding; removing only that outside padding extends the body to the layout bottom without stripping card margins.

| Live surface | Scrollport right | Scrollport bottom | Layout right | Layout bottom |
| --- | --- | --- | --- | --- |
| APFS Monitoring |1696|913|1696|913|
| AEFS Monitoring |1696|913|1696|913|
| Project Covenants |1696|913|1696|913|
| Financial Management Covenants |1696|913|1696|913|
| Financial Covenants |1696|913|1696|913|

- History had an existing blank `link-due-date-change-history` entry: its section supplies `data-nav-title`, but release M6ContentBody only read `title`. Reused dev's metadata-label precedence without importing unrelated grouping/manual-scroll behavior. Real clicks now select History and fully show its header; existing agency links still align their headings with the body top. History currently has no records on this project; no due-date workflow actions were exercised.
- Existing navigation regression was red with `Expected 'Browser tooltip' to be 'History navigation'`; after the one-line reader fix all seven focused M6ContentBody tests pass. The replacement for the old bare creation test also preserves title-only navigation. Production build, targeted ESLint and formatting pass with existing budget/CommonJS warnings.
- Native FC and AEFS wheel scrolling reaches their ends; the base header stays at64px and document scrollTop remains0. FMC has short/empty content and fills its bounded body. The final real History header is visible and its entry active. This updates the earlier authentication limits only for these covered desktop routes; prior handset evidence remains layout replay.
- Committed directly on `release/prd-26-nov-v1` as `da0ffc6df`, `fix(layout): restore monitoring scroll and history navigation`, at the user's request. The four intended files include the two parent CSS corrections and shared metadata-reader/spec correction. Commit hooks passed ESLint and Prettier. No APFS business-logic, README, API or environment changes, push or new PR. The user's original authenticated browser remains open. See [[M6 Frontend Layout Contract]].

