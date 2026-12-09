# M6 Reassessment Sources and Frozen Action Tables 1554921 1556152

Related: [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Project Workflows]], [[M6 Operations and Testing]].

## Scope verified 2026-11-20

- [Ticket 1554921](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1554921), revision 5 and both comments: add **Financial Management Review Report** to Source when creating a reassessment mitigation action. Ticket project E-056073-001; the screenshot illustrates the shared creation form, not a request to change project data.
- [Ticket 1556152](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1556152), revision 5 and its comment: freeze reassessment column headings and FMAP/FSMA setup/monitoring headings plus identity columns. Although the wording says “1–2 rows,” the marked screenshot encloses **EA/IA and Mitigation Action columns**, not the first two data rows.
- Three Azure DevOps screenshots were downloaded and inspected. No SharePoint utility, backend mutation, Temporal change, or production repair belongs to these tickets.

## Source option ownership

The creation/detail form uses rule-backed `fm-reassessment:source`. Raw options come from the shared `fm-setup-source` master list, and field rules filter them by stage/type/provenance; do not hardcode an Angular-only option.

Reference-data changes:

- New `master/value/fm-setup-source:financial-management-review-report.json`, active, exact display name **Financial Management Review Report**.
- Add that ID to `master/value-list/fm-setup-source.json`.
- Include it in all three `rule/field/fm-reassessment:source.json` FMAP branches.
- Include it in the four applicable FMAP branches of `rule/field/fm-setup:source.json`, so newly created actions retain an editable/displayable source in FMAP.
- Keep Project Administration Manual restrictions and FSMA/FC/FMC option branches unchanged. This source is not the separate document-type value `document-type:fm-review-mission-report`.

Deploy the master value, master list, and both field rules together; refresh application reference data afterward. No Functions/worker change is needed.

## Frozen table implementation

Frontend changes:

- `shared/components/table/table.component.ts`: opt-in `stickyColumns` readonly-array input, default empty.
- `table.component.html`: pass membership to Angular Material `matColumnDef` sticky support, using measured CDK offsets rather than hardcoded left offsets.
- `table.component.css`: keep sticky positioning above the existing relative body-cell class; frozen header intersections use z-index 102 versus other header cells at 101. Bounded sticky containers use inline-size containment.
- Both branches of `components/fmap-action-plan/fmap-action-plan.component.html` and `components/fsma-action-plan/fsma-action-plan.component.html`: enable sticky headers and bind the first two visible attributes in the selected personalized order. The 2026-11-23 QA correction replaces the original retained-ID binding. Required retained IDs still govern checkbox deselection, not frozen-column membership. FMAP uses `mitigationDetails`; FSMA uses `agreedMitigationAction`; Country remains selectable/retained according to the regional layout.
- New reassessment `control-risk-assessment/reassessment-control-risk.component.css`: agency table maximum height 50vh, sticky column headings at top 0; category controls retain their horizontal positioning.
- At table-container widths **600px or less**, horizontal pinning is released while vertical heading pinning remains. Otherwise two identity columns can consume the entire viewport and hide remaining fields. This is container-based, not just viewport-based.
- User subsequently requested no README changes. Both repository READMEs are now unchanged by these ticket fixes; navigation/deployment notes remain in the PRs and this page. No worker README changes.

## Verification

- Full frontend suite: **3,052 passed**, 17 existing skipped; clean exit. This run preceded the final CSS-only narrow-table adjustment; that adjustment was verified in the real browser and final production build.
- Full reference suite: **8,172 passed across 17 suites**, no failures.
- Final Angular production build passed. Existing warnings: initial bundle budget, unrelated APFS disbursement stylesheet budget, Moment/Moment-Timezone CommonJS use.
- Scoped ESLint and template/CSS Prettier passed. Normal frontend commit hooks also passed ESLint/Prettier; their formatter normalized the existing multiline type assertion in `table.component.ts:canShowExpandIcon` without a behavior change.
- An isolated Angular CLI host rendered the actual shared table, reassessment component, Source select, and actual `RuleV2Service.getFieldOptions`/condition evaluator. External project data/context were local fixtures; reference metadata came from the changed reference checkout. No production service or business save was exercised.
- Before the fix: both header types computed `position: static`; reassessment had no maximum scroll height.
- Actual Source dropdown contained the exact new label; choosing it emitted `fm-setup-source:financial-management-review-report`.
- Eight real-rule stage/provenance/field combinations include the new source; original PAM availability restrictions remain unchanged.
- FMAP Setup/Monitoring and FSMA Setup/Monitoring: after two-axis scrolling, EA/IA and Mitigation Action header/body left offsets remain 0/150px in the fixture, headings remain at the scroll-container top. Reordering optional columns does not change those offsets.
- Reassessment after horizontal 700px/vertical 300px scroll: heading top offset 1px and category-control left offset 1px, matching the table border.
- At 320px viewport, table width 272px versus frozen identity widths 390px established the narrow-layout risk. After the container-query adjustment, horizontal scroll reaches the rightmost Status cells while the heading stays frozen and document width remains 320px.
- 768px and 1024px viewport checks retain frozen offsets 0/150px and heading offset 0. Browser verification is component-level with local fixtures, not authenticated project-page or deployed-system sign-off.

## Delivery boundary

- Frontend worktree: `.worktrees/m6-reassessment-1554921-1556152`, branch `fix/1554921-1556152-reassessment-ui`, based on fetched `origin/dev` at `fb987a2`.
- Reference worktree: `.worktrees/reference-1554921`, branch `fix/1554921-reassessment-review-report-source`, based on fetched `origin/dev` at `fc85221`.
- Both DEV PRs were subsequently completed by external/user action. The requested README-free fixes now also reside in the existing PRD promotion PRs below. No target-branch PR merge, deployment, ticket status change or production data write was performed by this assistant.
- The original frontend checkout's unrelated RRP component/spec modifications were left untouched.

## Final evidence and cleanup

Structured exercised evidence is retained at `output/1554921-1556152-ui-evidence.json`. The final 1440px check also retained identity offsets 0/150px and heading offset 0; final component browser console had zero errors and warnings.

Both owned verification tabs were released, the owned port4397 Angular host was stopped, and `.smoke-1554921-1556152/` (including its reference-data symlink) was removed. Source worktrees and the three downloaded ticket screenshots remain; no user runtime was stopped.

## Published dev PRs — 2026-11-20

- Frontend [PR112174](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112174), ticket1556152, is now **Completed** at `4c541b8d5d69fba82e25815c706e2577e5bd8564`: six code/template/style files, no README. The original `038ab58e5` README addition was removed before completion. Closed informational thread640180 corrects the original seven-file description, which cannot be edited after completion. Original RRP working-tree edits remain excluded.
- Reference [PR112175](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/112175), ticket1554921, is now **Completed**, source `cd38c11ffa9e70f752cc21e74cb90d51f6853367`: four master/rule files, no README. Deploy those four metadata files together; retain the master value if records later reference its ID.

Both were read back Active, non-draft, target `refs/heads/dev`, correct ticket associations, mergeStatus3, and no auto-complete. Markdown bodies cross-link the companion PR and retain prior test/browser limits. No test/build rerun was claimed for this publication-only step; the only source adjustment after earlier verification was the normal hook's type-assertion formatting. No force push, skipped hooks, merge, deployment, or production data mutation.

Exact remote file lists, commits and screenshot attachment URLs are retained in `output/1554921-1556152-pr-publication.json`.

## README removal and existing PRD follow-up — 2026-11-20

User explicitly requested removing README edits and adding both ticket commits to the already-open PRD promotions, not creating new PRs. Used isolated worktrees `.worktrees/m6-1556152-prd-followup` and `.worktrees/reference-1554921-prd-followup`, starting from each live `release/1535931-fm-reassessment-prd` source head.

- Frontend [existing PR111833](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111833): ticket fix `374ff46d879f9d874a28e639fb590f2c37bf3e74` transfers the six non-README code files. Source head is now integration merge `08314f26215fabf2de4dbec38bd52d82fe1a06c1`.
- Reference [existing PR111832](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/111832): `a70740c6e1ece63e5f573b81a070639e376a344d` backports the four reference-data files from DEV112175. No README edits.

Refreshing the frontend PR exposed a conflict with current prd in `processors/fm-reassessment/fma.processor.ts`, outside the six UI files. Merged current prd into the promotion source branch, preserving granular partial-confirmation replay and the production timestamp contract `resolveTimestamp(record) + 1`. This retains `createdAt ?? _ts ?? 0` chronology and the existing synthetic confirmation offset, not the obsolete whole-object confirmation branch. Related contract: [[M6 Audit Trail Creation Timestamps]]. One meaningful combined regression was added; existing confirmation-state checks no longer identify events by incidental `_ts` values.

Verification before target integration: frontend2,776pass/21existing skips plus build; reference8,067pass/17suites. Audit regression proof:9pass/1fail with raw Cosmos timestamps900/800 instead of createdAt-based301/201. After resolution: focused10pass, final full frontend**2,790pass/21existing skips**, production build, scoped lint/format and normal47-file merge hooks pass. Actual merged Angular/audit runtime emits both granular Yes→No changes at301/201, preserves desktop frozen offsets and320px access to the rightmost Status field; zero final browser errors/warnings. All external data/context were local fixtures, not production records.

Final remote readback: both PRD PRs **Active/non-draft**, target`refs/heads/prd`, mergeStatus3, correct source hashes and linked new tickets1556152/1554921 alongside1535931, no auto-complete. Complete paged file lists are README-free:123frontend files and40reference files for the overall existing promotions, not just these follow-ups. Existing release warnings/dependencies remain in the Markdown bodies.

Evidence: `output/1554921-1556152-prd-smoke.json`, `output/1554921-1556152-prd-integration-smoke.json`, and `output/1554921-1556152-prd-publication.json`. Owned4399 hosts/tabs and disposable smoke workspace were removed. No new PR, force push, skipped hooks, target PR merge, deployment or production data write.

## Column Settings reorder regression — 2026-11-23

Ticket1556152 revision15, QA comment20331512 and attachment42827ea4-cac8-440a-a7db-3788fab22c21 report that the first two columns stop freezing after reordering. The user explicitly confirmed the screenshot is **FMAP**, not the reassessment agency table. The pictured chosen order begins **Category, Active, EA/IA, Mitigation Action**.

Root cause: the initial implementation bound `shared-table.stickyColumns` to the retained required-column IDs. The Column Settings service correctly applies and persists the new order, but the frozen flags remain on EA/IA/Mitigation Action rather than the first two chosen columns. This is a membership problem, not an offset/cache failure.

Correction: each action-plan component computes frozen IDs from `tableAttributes()`, removes `show === false`, takes the first two and maps IDs. Both Setup/Monitoring branches bind that computed list. Exactly four frontend source/template files; the shared table API, personalization persistence, required-column rules, reassessment headings, services, dependencies and READMEs are unchanged. FSMA shares the same original defect and receives the identical correction.

Native reproduction mounts the real FMAP/FSMA classes and original templates, real personalization service, Column Settings dialog, CDK mouse drag/drop, localStorage and Material table. Only remote-data/layout/filter shells use local fixtures; no authenticated project-page or deployed environment verification is claimed. Before: Category/Active have no frozen flags and scroll away, while EA/IA/Mitigation Action remain marked frozen. After: Category/Active headings and body cells stay at0/180px after horizontal and vertical scroll. Apply, saved-order reload, Cancel, Reset, hiding the leading optional column, separate Setup/Monitoring order, FSMA and regional Country paths were exercised. The existing320px narrow-container release keeps Status reachable and the header pinned.

DEV verification on `fix/1556152-column-settings-freeze`: focused11pass, full3,052pass/17existing skips, production build, scoped ESLint/Prettier pass. Existing initial-bundle/APFS stylesheet budgets and Moment CommonJS warnings remain. No permanent UI test was added, following the repository rule; the disposable browser harness supplies the regression proof.

### Published Column Settings fix

- [DEV PR112349](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112349): `f74fe0b670a005d95710d5907c875f6bdfd4f519`, target `dev`, exactly four source/template files, no README.
- [Existing PRD PR111833](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111833): backport `ea6877753f230d5c54b8705e888bb9d0167b2085`, pushed normally to `release/1535931-fm-reassessment-prd`. This adds the four-file fix to the original promotion, not a new PRD PR. Complete paged scope is now125files for the overall promotion; no README.
- PRD verification: focused11pass, full2,790pass/21existing skips, production build and scoped lint/format pass. Native original feature templates/dialog/drag-drop/table pass in all four FMAP/FSMA modes plus saved-order reload; both headers and body cells stay frozen at0/180px. Final native fixtures have zero runtime errors. The existing common-ui-ng matBadge/aria-hidden warning is unrelated and unchanged.
- Final remote readback: both PRs Active, non-draft, mergeStatus3/Succeeded, correct targets, ticket1556152 linked and no auto-complete. Existing PRD release warnings remain. QA discussion updated with comment20332326 and a clearly labelled local FMAP screenshot.
- Evidence: `output/1556152-column-settings-smoke.json`, `output/1556152-column-settings-prd-smoke.json`, `output/1556152-column-settings-publication.json`; DEV command output `artifact://262`, PRD `artifact://278`. Normal DEV commit hooks pass. Owned native tabs, both4401servers and both disposable harness directories were removed; port4401has no listener. Original user RRP edits remain outside these changes. No target merge, deployment, reference/backend/worker change or production data write.

## Small-height and zoomed viewport headings — 2026-11-24

Ticket1556152 revision23 and QA comment20341125 clarify that horizontal freezing works, but headings disappear during vertical scrolling at110%,125% and150% zoom. The screenshot concerns FMAP/FSMA, not a request to freeze data rows.

The existing shared-table heading already uses `position: sticky`. Its `70vh` scrollport can exceed the space below the project header. When the surrounding content-body scrolls, the inner scrollport and its sticky headings move behind the outer clipping boundary. Raising z-index or enabling Material row stickiness alone cannot fix that scroll-ancestor mismatch.

The correction is explicitly opt-in on all four FMAP/FSMA Setup/Monitoring table hosts:

- `ViewportStickyHeaderDirective` beside shared-table measures the highest outer vertical clipping edge and offsets the existing heading row within its own scrollport. The offset is bounded by the scrollport's height so the header cannot float past the table.
- Passive ancestor/window scroll listeners and resize observation schedule one animation-frame update outside Angular; unchanged offsets are not rewritten. All listeners, observers and pending frames are released on destruction.
- Shared-table declares its own zero offset, preventing inheritance into nested non-opt-in tables. Other consumers keep their original behavior. Existing personalized leading-column membership, CDK horizontal offsets and the≤600px horizontal-release rule remain unchanged.
- Six production files; no README, dependencies, backend, reference metadata, Temporal logic or project-data change.

Verification: native FMAP/FSMA classes and original templates, shared-table, Material cards/sidenav/tabs and project layout theme with local read-only fixtures. Remote-data, rule, page/filter and personalization dependencies are fixture-backed; this is not authenticated QA-project verification. All four modes pass at1440×900,960×600 and320×568 with zero final runtime errors. Last-row headings remain at the outer clipping edge; wide pinned offsets remain0/180px, while Status stays reachable on narrow tables. Native mouse-wheel scroll chaining, Enter-driven Setup→Monitoring, returning to Setup, reordered attributes, resize and nested offset isolation were exercised. The original `top:0` rule reproduces a heading at−46px behind the200px clipping edge; the correction places it at200px.

Existing regressions:11focused pass;3,071full-suite pass with17existing skips. Final production build and scoped ESLint/Prettier pass. Existing initial-bundle/APFS style-budget and Moment CommonJS warnings remain. Additional shared-table cases cover short/tablet viewports and CSS-viewport equivalents of110%,125%,150% zoom; actual browser chrome zoom was not driven.

Evidence: `output/1556152-small-screen-header-evidence.json`, labelled synthetic FMAP/FSMA screenshots `output/1556152-{fmap,fsma}-sticky-header-small.webp`, full suite/build `artifact://3187`, final build `artifact://3202`. Work is isolated on `fix/1556152-small-screen-header` from current `origin/dev` (`e799363c9`), leaving the original checkout's APFS/RRP edits untouched. No remote push, PR, deployment or production data write was requested or performed.

Local delivery: `73b36eabc` on `fix/1556152-small-screen-header`, retained at `.worktrees/m6-1556152-small-screen-header`. Exactly6files,83insertions/1deletion; normal ESLint/Prettier commit hooks pass. Owned browser/server and temporary fixture directories were removed; `angular.json` is restored byte-for-byte. Evidence JSON records the final delivery. No remote push or PR.

### Published DEV PR — 2026-11-24

Normal-pushed `fix/1556152-small-screen-header` and created [PR112594](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112594) into `dev`, associated with ticket1556152. Azure readback confirms Active/non-draft, source `73b36eabc917047943da9182df8512c53f58d197`, target `refs/heads/dev`, successful merge preview and exactly the six intended frontend files. No README, config, scaffold or unrelated APFS/RRP changes.

The Markdown body includes labelled synthetic FMAP/FSMA screenshots, prior exercised verification, authenticated-QA/zoom limits and a revert-based rollback procedure. Screenshot attachments: FMAP `930d22d3-ef3c-44b0-a53f-428767b98508`; FSMA `aa377f1e-9c3d-46ec-9e5a-3fa3be5f4337`. No source edits or new test run during publication. No auto-complete, target merge or deployment.

## Standalone action-plan production backport — 2026-11-24

User requests a separate PR into `prd` for both action-plan frozen columns and sticky headings. Current `origin/prd` is `65feadeef`: it lacks shared-table `stickyColumns`, the personalized-leading-column computations, all four opt-in table bindings and the viewport directive. Existing broad promotion111833 remains Active and contains the earlier freezing work, but is not a suitable source for a narrow action-plan-only release.

Prepared `fix/1556152-action-plan-freeze-prd` in `.worktrees/m6-1556152-action-plan-freeze-prd` directly from production. Eight frontend files combine only the relevant parts of DEV112174,112349 and112594. No whole-dev merge, new reassessment CRA styling, source-option metadata, audit processor, backend, README or dependency changes. Existing zero-offset/default-empty-column behavior preserves non-opt-in shared-table consumers.

Fresh production-branch verification:

- **11 focused regressions**, scoped ESLint/formatting and production build pass. Existing bundle/APFS style-budget and Moment CommonJS warnings remain.
- **Full suite: 2,237 pass, 1 fail, 21 existing skips.** The sole failure is the unrelated UCSR computed-style assertion at `use-of-country-system-reporting.component.spec.ts:802` (`flow-start` versus `flex-start`). An unchanged detached production baseline reproduces the identical failure: 54 pass/1 fail in that 55-test suite. Do not claim a green production-wide suite; no test was altered/skipped to hide it.
- Native PRD FMAP/FSMA classes/templates, real personalization service, actual Column Settings dialog/CDK mouse drag-drop and Material table pass all four modes at 1440×900, 960×600, 320×568 with zero final runtime errors. Category/Active headings and body cells freeze at 0/180px after real reordering; saved order survives reload. Cancel preserves selection, hiding Category recomputes Active/EAIA offsets to 0/120px, Reset restores EAIA/action offsets 0/180px. Setup/Monitoring settings remain independent. Narrow horizontal access and headings at the outer 200px clipping edge remain correct.
- External data/rule/page/filter/storage-adapter dependencies use isolated synthetic local fixtures. No authenticated production-project or live-data verification is claimed.

Evidence: `output/1556152-prd-freeze-sticky-evidence.json`; labelled PRD-branch screenshots `output/1556152-prd-{fmap,fsma}-freeze-sticky.webp`; focused checks `artifact://3218`, full suite `artifact://3219`, production build `artifact://3224`, unchanged-baseline failure `artifact://3229`. Owned browser/server stopped; temporary build target restored. Original APFS/RRP working edits are untouched.

### Published standalone PRD PR112600

Created [PR112600](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112600) from `fix/1556152-action-plan-freeze-prd` into `prd`, associated with1556152. Normal-pushed single commit `a6e0c546701b72b10aff370d7c358023703d7f2a`; normal ESLint/Prettier hooks pass. Azure confirms Active/non-draft, exact source, production target `65feadeef37363119a74a76e2fa575c835b1ee92`, successful merge preview and exactly eight intended files (+124/−4).

The Markdown PR body explicitly flags the unchanged-baseline UCSR failure, distinguishes local synthetic browser proof from authenticated production verification, embeds actual PRD-branch FMAP/FSMA screenshots and provides single-commit rollback. It links the broader111833 promotion and warns about future overlapping table changes. No auto-complete, target merge, deployment, full-dev merge or production data write.

Owned runtime, temporary Angular target, smoke directory and detached baseline worktree are removed; original APFS/RRP edits remain untouched. Publication/evidence records: `output/1556152-prd-freeze-sticky-pr.json` and `output/1556152-prd-freeze-sticky-evidence.json`. Full-suite failure remains visible and unresolved in this narrowly scoped PR.

## Update existing reassessment PRD promotion111833 — 2026-11-24

User next requests updating the existing FM Reassessment production PR, not creating another PR. Read live111833: source `release/1535931-fm-reassessment-prd` at `fd3dfd3fc0d9f9b2193a841ce9de76dc9887e757`, Active/non-draft into `prd`, linked1535931/1556152, auto-complete unset. This source already contains the personalized column-freezing fixes plus a newer notification/My Task routing backport. Preserve both; do not reset to the older `ea6877753`.

Applied only the missing six-file `73b36eabc917047943da9182df8512c53f58d197` sticky-header patch in isolated `.worktrees/m6-1535931-prd-action-table-update`. No whole-dev merge or independent112600 branch merge. Original 3,959-character PR body and source metadata are archived at `output/1535931-prd-action-table-original-pr.json`; existing coordinated PR links, ETag guards and migration/security/rollback warnings must remain intact.

Fresh integrated-release checks: 11 focused pass; full suite 2,793 pass/1 fail/21 skips; the same UCSR spec:802 `flow-start`/`flex-start` failure remains (unchanged production baseline already reproduced at `artifact://3229`). Production build passes with existing budgets/CommonJS warnings. Native current-release FMAP/FSMA classes/templates, real personalization/dialog/CDK/table and synthetic external dependencies pass all four modes at1440×900/960×600/320×568 with zero final runtime errors. Real Category/Active drag/drop + Apply and saved-order reload retain header offsets0/180px and heading top200px under two-axis scrolling. This is local component verification, not authenticated production certification.

Evidence: `output/1535931-prd-action-table-update-evidence.json`, labelled `output/1535931-release-{fmap,fsma}-sticky-header.webp`, tests `artifact://3244`, build `artifact://3247`. Owned runtime stopped and temporary Angular target restored; original APFS/RRP working changes untouched. No target merge, deployment or data write.

### Existing PR111833 updated and verified

Normal-pushed `3d3e8cfc9a76fbb8b7a59f417290e295d49afb77` onto the existing `release/1535931-fm-reassessment-prd` source, preserving parent `fd3dfd3fc` and its routing work. No new PR. Azure readback confirms [PR111833](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111833) Active/non-draft into `prd`, successful merge preview,1535931/1556152 associations and auto-complete unset. Complete two-page file list contains133files for the whole release, with no README/config/dependency/scaffold files; this follow-up itself is six files (+83/−1).

Updated the existing description to3,978characters with current test failure and action-table coverage. Original coordinated PR links, point-loaded ETag guards and the entire Merge Danger/security/data/rollback section are preserved. Informational closed thread642097 contains detailed integrated-release proof, both labelled synthetic screenshots and the overlap with standalone112600, which remains open/unmodified. New screenshot attachments: FMAP `a95f8108-a541-46f2-aac7-32bab614d6b0`; FSMA `2e8d9ec9-002c-49a0-9314-17f432d20dae`.

Publication manifest: `output/1535931-prd-action-table-updated-pr.json`; original description snapshot and exercised verification remain linked above. Owned smoke directory, server/browser and temporary build target are removed/restored. No target merge, deployment, business-data mutation, backend/reference/worker PR change or modification to original APFS/RRP edits.

