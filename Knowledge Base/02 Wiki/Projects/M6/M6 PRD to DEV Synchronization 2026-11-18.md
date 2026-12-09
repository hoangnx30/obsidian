# M6 PRD to DEV Synchronization 2026-11-18

Related: [[M6 Sovereign Operations Management]], [[M6 Operations and Testing]], [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Inactive Task Notifications Ticket 1526724]], [[M6 SharePoint File Utility Ticket 1554923]].

## Contract and pull requests

User requested exact branch `merge/prd` from latest fetched `origin/dev`, merge `origin/prd`, resolve conflicts and open a PR targeting `dev` in all four repositories. No PR completion, autocomplete, deployment or production data change was requested or performed.

| Repository | PR into dev | Merge tip | Net content |
|---|---|---|---|
| m6 | [111844](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111844) | `c32c6d348` | 3 files; Primary Region project-list support |
| m6-functions | [111845](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111845) | `43d7e5d1` | 13 files; production cache/migration improvements and related tests |
| m6-reference | [111840](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/111840) | `fee6911` | No file changes; ancestry-only merge |
| sovops-m6-default | [111846](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111846) | `13c07bf` | 2 regression-test files; no runtime delta |

All four branches were pushed. Create responses report Active, non-draft PRs with source `refs/heads/merge/prd` and target `refs/heads/dev`. Git ancestry commands succeeded for both fetched tips after each merge. Preserve this ancestry by completing with a merge commit, not squash/rebase.

## Base and incoming revisions

| Repository | DEV base | PRD merged |
|---|---|---|
| m6 | `05309ebffaeec2aefa53d6a608848e72ffd1df01` | `4e877d8c0217b349020cb0394407f6f94ae70eca` |
| m6-functions | `797e50060ae425417237f6b31593210cdc9cecd1` | `ade3df8c25e8a2063a3f4f26acc9b6d62d2009c3` |
| m6-reference | `b68ad85745b6f2bb4f7c0acccec0f375a9b41560` | `906860ee50ca9b86388a76e969c66af101529c45` |
| sovops-m6-default | `661e68a3f6631bef31b38071ee5eb8584ff01c93` | `cc2a86daff75fe95a6d9042e18149157dab949f0` |

## Merge decisions

- Frontend: resolve 15 conflicting files without reverting annual reassessment/ETag/concurrent-save behavior, APFS due-date sidebar/history, accessible navigation or historical selected-option display. Remove automatically duplicated country-preload effect and obsolete reassessment mutation state. Net runtime addition is Primary Region support.
- Functions: existing original checkout was already on `merge/prd`, based exactly on current DEV, with an in-progress merge of older PRD `6f12c7ae`. Complete it as `9f99bbd6`, then merge latest PRD as `43d7e5d1`. Preserve preexisting resolved work; original checkout now remains on completed `merge/prd`. Other repo original checkouts were preserved via separate worktrees.
- Functions semantic auto-merge failure: an unconditional FA due-date synchronization was inserted before lifecycle verification, duplicating guarded DEV paths. Existing eight lifecycle cases failed (zero expected but one call, or one expected but two calls). Remove only the duplicate block; focused suites then pass.
- Functions: retain reassessment document persistence, notification-aware workflow persistence imports, split lifecycle/name resolution, APFS `preserveAuditProcesses`, and SharePoint utility label behavior. Drop obsolete mock-forwarding assertion rather than pinning implementation wiring.
- Worker: resolve nine conflict files, retaining current DEV runtime. Do not restore PRD QA preassignment explicitly reverted on DEV. Preserve UTC/month-end helpers, applicability-aware children, internal workflows, notification lifecycle guards and existing patch markers. Imported production Reset regression must seed the stateful Cosmos mock before patching; otherwise it fails with Cosmos404. Assert persisted split/legacy run rebinding rather than mocked patch forwarding.
- Reference: automatic merge has identical DEV tree; merge commit is necessary solely to record production ancestry.

## Verification

| Surface | Exercised result |
|---|---|
| Frontend | Production build passes; ChromeHeadless 3,066 passed / 17 skipped |
| Functions | Four focused conflict suites:137 passed; full exact-index export paired with merged reference:269 suites,3,552 passed /18 skipped |
| Reference | All1,678 tracked JSON files parse;17 suites,8,157 passed |
| Worker | Build passes;122 suites,1,264 passed /12 skipped |
| Commit gates | Normal ESLint/Prettier hooks pass; Functions related-test hooks pass; no hook bypass |
| Internal React utility | Typecheck and production build pass; real Chromium selects SharePoint upload/delete and due-months Dry run/Apply, no browser errors; no form submitted |
| Temporal | Isolated loopback server; generated FA setup/nomination histories from PRD baseline, flag-era enabled/disabled and current code replay in waiting/completed states; pending nomination policy activity also passes |

Functions initially reported55 rule-test failures because hardcoded sibling paths loaded the original `m6-reference` checkout on an older feature branch. Exporting the exact staged merge index to a disposable directory with the synchronized reference as sibling made the complete suite pass without source/test-assertion changes. Export removed afterward.

## Limits and retained local state

- Real frontend `/projects` smoke reaches ADB Modern Authentication. Authenticated grid/Primary Region visual behavior is not verified.
- React Router warns Node22.14 is below required >22.22 despite passing local typecheck/build; existing environment issue, not changed in this sync.
- Generated Temporal replay does not establish live production-history compatibility or business-data correctness. No production Temporal operation was performed.
- Dedicated smoke browser tabs/services were closed. Three `merge/prd` worktrees remain under `.worktrees/*-merge-prd-20261118`; Functions uses its preexisting original checkout.
- PR policy/CI completion is not claimed; local checks and remote mergeability/readback are separate evidence.
