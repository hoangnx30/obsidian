# M6 FM Reassessment Notification Destinations

Related: [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Inactive Task Notifications Ticket 1526724]].

## Contract and scope

On 2026-11-23, the user requested checking that all FM Reassessment notifications open the new page instead of the old one. Canonical destination:

```text
/projects/{projectNumber}/financial-management-assessment/reassessment
```

Preserve an available reporting year as `?year=YYYY`. Original FMA remains `/projects/{projectNumber}/financial-management-assessment`, including its existing workflow-panel query context. No access guards, recipients, notification categories, read-state policy, workflow commands, existing records or email delivery settings are changed.

This is a source and local-runtime audit, not certification of a deployed environment or every historical email. The legacy page is intentionally still registered; old email hrefs are not retroactively rewritten.

## Source-path inventory

| Channel/path | Original destination | Corrected source behavior |
| --- | --- | --- |
| My Task / All Tasks task-name anchors | Independent legacy `/fm-reassessment` switch | `ProjectTaskComponent.getTaskLink` now reuses the core page-path constant. Existing `getTaskQueryParams` preserves the task's reporting year; original FMA stays separate. This independent consumer was missed by the initial notification audit. |
| Annual in-app task/FYA | Legacy `/fm-reassessment` | Shared frontend workflow helper uses the canonical new route; `NotificationService.deserialize` appends the year instead of overwriting the path. |
| Stored FYI/alert notifications | Stored or reconstructed legacy URL | The same deserializer rebuilds the new URL from workflow/project metadata; supports workflow code or definition-code identity and year in `from.inputs` or metadata. No database migration. |
| Live SignalR notifications | Same legacy deserializer | The shared callback applies the corrected deserializer; no separate route owner. |
| Generic due-today/upcoming/overdue reminders | Frontend legacy default | Functions and worker emit URL-free workflow/subject metadata; the frontend now opens the new page. These generic payloads carry no explicit reporting year, so normal page year selection remains unchanged. |
| Worker annual assignment, reconciliation and configured stage/action mail | Legacy `/fm-reassessment?year=...` | Both `WorkflowService.notifyMailByUserIds` and `sendMailFromTemplate` share `src/utils/subject-link.ts`; its FM Reassessment map now targets the canonical page. Environment origin remains `APP_URL`. |
| Legacy Functions compatible mail | Project root | `src/utils/workflow.js` now resolves FM Reassessment to the new page, preserving `wfInstance.from.inputs.reportingYear` when present. The current annual reference definition uses Temporal's newer notification schema; this legacy path is conditional, not proof of the deployed annual sender. |
| Original FMA notifications | Original assessment page | Unchanged, with existing auto-open/instance context. |
| Already delivered emails / explicit caller-supplied links | Embedded href | Unchanged. Current inspected FM Reassessment producers do not supply a legacy explicit-link override. Generic template APIs still honor an explicitly supplied link; no arbitrary URL rewriting was added. |

The annual reference definition emits `FYA | FM Reassessment` and uses `fm-reassessment-task-assigned`; its HTML uses `${link}`. It has no hardcoded destination. Complete/cancelled stages have no configured notifications, so no invented completion/cancellation channels were added. Reassignment/deadline paths that emit notifications use the same generic handlers; other reassignment utilities only update tasks and do not generate links. FM Reassessment is not an FM-event allowlisted workflow. Reference metadata does not need modification.

## Implementation ownership

- Frontend shared `workflowSubjectHelper` and notification deserializer are the notification route seam; task-table anchors independently use `ProjectTaskComponent.getTaskLink`. Promoted the existing `FM_REASSESSMENT_PAGE_PATH` from feature-only constants to core and migrated route/project-shell imports, without aliases or shims. The My Task follow-up also uses this shared value, preserving its existing year-query method.
- Worker `DEFAULT_PATH_MAP_BY_DEFINITION` is the shared mail seam. No template replacement or workflow-orchestration change is necessary.
- Functions `resolveSubjectLink` is the legacy mail seam. Original FMA/FA/PPRA auto-open behavior stays separate.
- Preserved the existing global helpers rather than adding a second notification routing framework.

## Regression and runtime evidence

- Frontend RED: 3 failures/19 pass for real URL-building logic. GREEN: 22 focused; full 3,056 pass/17 existing skips. Production build and scoped lint/format pass; existing bundle/CSS/CommonJS warnings remain. Outputs: `artifact://316`, `artifact://329`.
- Worker RED: 2 failures/26 pass, including the actual rendered annual email href. GREEN: 28 focused; full 1,135 pass/12 existing skips; build/scoped checks pass. Changed helper coverage: 100% lines/statements/functions, 93.75% branches. Outputs: `artifact://315`, `artifact://326`.
- Functions RED: 2 failures/40 pass because reassessment mail fell back to project root. GREEN routing suite: 42 pass. Final combined routing/PAM suite: 52 pass; full default suite: 3,514 pass/18 existing skips; syntax and scoped lint/format pass. Outputs: `artifact://320`, `artifact://334`.
- The first full Functions run exposed obsolete exact-five-option assertions after the approved Financial Management Review Report source addition (#1554921). Removed that option census and duplicate same-path rows, preserving direct PAM eligibility, migrated/Processing, missing-stage and FSMA boundary assertions. No metadata or source-option production behavior changed. Eight duplicate cases were retired, not skipped or re-pinned to six.
- Functions repository-wide `test:ci` fails the unchanged global coverage gate despite all functional tests passing. No baseline coverage run was performed, so this is not a claim about pre-change gate status. No threshold was lowered or disabled. Output: `artifact://338`.

| Repository-wide Functions coverage | Observed | Required |
| --- | ---: | ---: |
| Statements | 73.97% | 80% |
| Branches | 63.66% | 70% |
| Functions | 76.67% | 80% |
| Lines | 75.26% | 80% |

Native browser smoke mounts the actual `NotificationService`, actual old/new-format `ProjectNotificationComponent` and Angular Router using the real declared route paths. External data, authentication/destination shells are local fixtures. Clicked annual task, stored FYI, generic reminder and live SignalR task: all reached the new route, with supplied years preserved. Original FMA reached its own route with workflow query context. Zero runtime errors; the existing legacy Material-list line-count warning remains. This does not render/certify the authenticated destination page or its year/access eligibility.

A separate Node smoke runs the actual compiled worker service mail renderer and actual Functions URL resolver with external connections forbidden. Rendered annual mail has the canonical REG-origin href; helper construction also verifies the DEV origin. Original FMA stays separate. Graph is captured locally; no email is actually sent and network connection attempts remain zero.

Persistent evidence: `output/reassessment-notification-navigation-smoke.json`, `output/reassessment-notification-mail-smoke.json`. Temporary browser host/tab, Angular fixture workspace and Node smoke script have been removed; port 4403 has no listener. No deployment, target-branch merge, sent-email repair or business-data mutation.

## Published coordinated DEV changes

| Package | DEV PR | Source | Files | Readiness |
| --- | --- | --- | ---: | --- |
| Frontend | [112370](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112370) | b0a3130bca6779595e696aa73ef388ac68b80ad2 | 10 | Active, non-draft; includes My Task follow-up |
| Worker | [112369](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112369) | 096f5acba6c7990918531451ec9b590c32a9f4b4 | 3 | Active, non-draft |
| Functions | [112368](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112368) | 7bab620dc94ba17f6c1f32e2c5d7b16d9b0abf80 | 3 | Draft: CI coverage gate |

All source/target hashes, complete file lists, Markdown peer links and draft states were read back. Each is Git-mergeable (mergeStatus3), but that does not approve the Functions coverage gate. All target `dev`, link1535931 and have no auto-complete; Functions also links1554921 for the separate stale-test cleanup commit5f53871f. No README changes. Normal commit hooks pass; Functions related-test hooks used the clean reference snapshot.

The PRs are cross-linked. Frontend PR includes the labelled local navigation screenshot. Publication manifest: `output/reassessment-notification-route-publication.json`. Existing production promotions111833/111831/111830 were not updated by this request. No target merge, deployment, notification data migration or actual email delivery.

## My Task and reported notification follow-up — 2026-11-23

The user reported the My Task link was incorrect. Its unmodified template binds the independent task-link switch, not the notification helper. Corrected only the FM Reassessment case to use the shared constant, leaving query handling and all other task routes unchanged. Replaced a bare component-create assertion with a meaningful project/year route regression. The regression first proved the legacy destination; all80 My Task logic tests now pass. Production build, scoped ESLint/Prettier and normal commit hooks pass; existing build-budget/CommonJS warnings remain.

Native browser clicks used the actual unmodified My Task component, table, raw API-to-row projection, route/query methods and real declared Angular paths. Two distinct project/year rows open the new page; a no-year row keeps default selection; original FMA retains its own page and panel context. Zero runtime errors. API/auth/field-rule/destination boundaries are local fixtures; no deployed/authenticated destination-page certification. Screenshot has incomplete local icon-font assets, not production styling proof. Owned scripts, tab and server removed;4403port free.

Published follow-up b0a3130bca6779595e696aa73ef388ac68b80ad2 into existing DEV112370; exact two-file commit and complete ten-file cumulative PR read back. Title/body, both peer links and labelled screenshot updated and verified. Active/non-draft, Git mergeStatus3, no README or auto-complete. Current follow-up publication manifest: `output/my-task-reassessment-route-publication.json`; native evidence: `output/my-task-reassessment-navigation-smoke.json`. Earlier full frontend-suite evidence is from a6400c77e, not a new full-suite run for b0a3130bc.

The user then reported notifications still opening the old screen. Remote `dev` and `prd` source both still explicitly overwrite FM Reassessment URLs with the legacy route in `NotificationService.deserialize`; the corrected canonical helper/year logic is only in the open PR. No additional legacy notification URL builder was found in the updated source; remaining legacy routes/action-item breadcrumbs are intentional. Connected DevTools had only `about:blank`, so no live payload/version was inspected. Do not confuse local smoke proof or a pushed PR with a deployed fix. Evidence: `output/reassessment-notification-reported-redirect-source-check.json`. No branch merge, deployment, production-promotion update or data writes were performed.

## Production PR routing parity — 2026-11-23

The user explicitly requested updating the existing production PR. Backported only the reviewed route fixes onto each existing release source, not DEV wholesale; reference111832 needs no route change. Frontend import conflicts were resolved without importing DEV-only Activity services or unrelated notification test dependencies.

| Package | Existing PR / target | Current source commit | Routing follow-up / cumulative files |
| --- | --- | --- | ---: |
| Frontend | [111833](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111833) → `prd` | fd3dfd3fc0d9f9b2193a841ce9de76dc9887e757 | 10 / 132 |
| Worker | [111830](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111830) → `main` | 2751d8b38529cd6a46523b2fd061d8f9f4396798 | 3 / 9 |
| Functions | [111831](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111831) → `prd` | 21092a0facf5259f7583e3119daebc91a706a98b | 3 / 46 |

All existing PRs remain Active/non-draft with mergeStatus3, original targets and1535931 associations preserved; frontend also1556152, worker also1553595. Complete paginated file lists and exact source hashes, revised Markdown descriptions, coordinated links and frontend local screenshot were read back. No README or auto-complete. Git-mergeable does not mean CI-ready; Functions coverage gate is explicitly documented in its existing PR. Normal hooks pass, including Functions related tests. Original dirty checkouts, production feature scope and all previous backports remain intact.

### Production-source verification

| Package | Focused tests passed | Full tests passed | Existing skips |
| --- | ---: | ---: | ---: |
| Frontend | 91 | 2,794 | 21 |
| Worker | 26 | 1,076 | 7 |
| Functions | 52 | 3,429 | 18 |

Frontend production build/scoped lint/format pass (`artifact://380`); worker TypeScript build/scoped checks pass (`artifact://385`); Functions syntax/scoped checks pass and all functional suites pass (`artifact://392`). Existing frontend budget/CommonJS warnings remain. Functions standard `test:ci` exits1 against unchanged repository-wide coverage gates; no pre-change baseline was run and no threshold was bypassed or reduced:

| Production Functions coverage | Observed | Required |
| --- | ---: | ---: |
| Statements | 73.66% | 80% |
| Branches | 63.69% | 70% |
| Functions | 76.49% | 80% |
| Lines | 74.88% | 80% |

The first local Functions CI attempt hit24 protobuf namespace suite-load errors because copied/canonical dependency trees were mixed. Canonicalizing only the disposable worktree dependency root removed every suite-load error without application/config/package changes; final functional results above are from that corrected environment. Preserve the initial output (`artifact://382`) as setup evidence, not a routing regression or an all-green CI claim.

Actual production-source My Task/table/API projection and notification cards/services, with real declared Angular paths, passed9 native clicks: project/year pairs, default-year task, task notification, stored FYI, generic reminder, live SignalR and original FMA controls. Actual compiled worker annual-mail template plus production Functions JS resolver produce canonical year links; zero network connections and no email sent. API/auth/field-rule/destination boundaries are local fixtures, not deployed/authenticated page certification. Owned scripts/tab/server removed;4403port free. Existing delivered email hrefs and legacy manual/action-item routes remain unchanged.

Publication manifest: `output/reassessment-production-route-publication.json`; native proof: `output/reassessment-production-route-navigation-smoke.json`; rendered mail: `output/reassessment-production-route-mail-smoke.json`. No target merge, deployment, production data writes or access-policy changes.
