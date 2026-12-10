# M6 PRD to DEV Synchronization 2026-12-10

Related [[M6 PRD to DEV Synchronization 2026-11-18]], [[M6 Operations and Testing]], [[M6 Sovereign Operations Management]].

## Goal and scope

Synchronize `prd` into `dev` through reviewed PRs without changing production branches or unrelated local work. Isolated worktrees use `sync/prd-to-dev-20261210` under `.worktrees/prd-to-dev-20261210/`.

Fresh fetch shows production-only ancestry in `m6`, `m6-functions` and `m6-reference`. `sovops-m6-default` has zero commits in `origin/dev..origin/prd`, so no worker PR is needed. `ops-fm-doc` has `develop`, not `dev`; it is outside this synchronization.

Frontend direct PR [115028](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/115028) already exists from `prd` to `dev` and reports conflicts. A separate integration branch avoids importing DEV commits into PRD merely to resolve that PR.

## Reference resolution

The only reference conflict is three explicit `FYA` categories in `apfs-pre-closing-monitoring.json`. Preserve DEV categories. The resulting staged reference tree is identical to DEV. A merge commit is still required to record the incoming production ancestry.

Native validation parses all 1,745 tracked JSON files and checks pre-closing notification categories and stage-transition targets. All pass.

## Semantic resolutions

- Frontend resolves 33 conflicting files while retaining DEV notification retention and ownership, UTC/concurrent reassessment saves, Cost Estimates, activity editing locks, and SharePoint availability. Production audit filtering now retains deleted monitoring history and scoped legacy history. Keep the DEV disabled fieldset and activity alert. Drop unused `.financial-accounting-layout` production CSS because neither branch binds the class.
- Backend resolves 32 conflicting files. Retain production Temporal deletion identity resolution with the saved run ID, Redis reconnect/readiness and credential-age replacement, Cosmos ETag handling, multipart authorization regressions, and `common-api-ts` 0.0.21. Preserve newer DEV ref-doc guard scope, notification repair/retention, Cost Estimates, reassessment, and strict administrative authorization.
- Fix the imported Redis fake-timer deadlock with concurrent timer advancement and rejection assertion. Assert approved-request preservation unconditionally for both terminal-cycle cases.
- Original checkouts and dirty worker changes remain untouched. Compatible existing dependency stores are linked into the isolated worktrees; the backend store matches 0.0.21 rather than the original checkout's installed 0.0.20.

## Delivery

| Repository | PR into dev | Source commit | Net files |
|---|---|---|---|
| m6 | [115035](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/115035) | `f23ebd52b5b729f62a3fe862902516561ac7ec18` | 9 |
| m6-functions | [115036](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115036) | `e8e5e48c1c783bf239ee068952dbb5d680ae8727` | 15 |
| m6-reference | [115032](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/115032) | `706fe5dab8b87ab5189faa9e8a205d984d4cf44c` | 0 |

Remote readback verifies all three are Active, non-draft, target `dev`, source `sync/prd-to-dev-20261210`, successful merge computation (`mergeStatus: 3`), and autocomplete off. Changed-file counts match the local merge scopes. Direct frontend PR115028 is Abandoned with a link to its replacement115035.

Both fetched DEV and PRD tips are ancestors of each integration source. Complete with a merge commit, not squash/rebase, to preserve production ancestry and avoid repeated conflict resolution. No PR completion, deployment, or production branch/data write occurred.

## Verification and limits

| Check | Observed result |
|---|---|
| Frontend full ChromeHeadless suite | 3,477 pass, 16 skipped |
| Frontend production build and actual Angular lint CLI | Pass; bundle/style budget and CommonJS warnings remain |
| Backend full Jest with valid loopback `COSMOS_ENDPOINT` | 285 suites, 4,206 pass, 18 skipped |
| Redis/pre-closing focused Jest | 63 pass |
| Backend changed JavaScript lint and syntax | No errors; two existing unused-disable warnings; all 11 changed JS files parse |
| Reference full Jest | 19 suites, 8,567 pass |
| Reference native checks | All 1,745 tracked JSON parse; categories/transition targets and 12 pre-closing action-gate scenarios pass |
| Audit filter native smoke | Actual merged method, shared filter helpers and common-api parser preserve deleted/known legacy history and exclude foreign projects/containers; deleted history remains when current IDs are empty |
| Redis native smoke | Disposable Redis8.2; concurrent sharing, actual socket-drop recovery, closed-client recreation and credential-age replacement retain stored data; container removed |

The first backend full run exposed the inherited fake-timer deadlock and missing local Cosmos endpoint configuration. The corrected full invocation passes without changing production configuration or weakening assertions. Global backend lint reports errors outside the net merge scope; changed-file lint passes. The first wrapper-based frontend lint command failed in the wrapper; direct `ng lint` passes.

Authenticated SSO UI, visual covenant-layout acceptance, live Cosmos/Temporal execution and PR CI completion are not certified. Worktrees remain available under `.worktrees/prd-to-dev-20261210/`.
