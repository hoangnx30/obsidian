# M6 Cost Estimates assignment notification actor 1566976

Fix the remaining notification presentation differences in [bug1566976](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1566976). The RF portrait/tooltip fix in frontend [DEV PR114539](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114539) merged as `9a255cfef7c00654c4fac407be6ccce1a1738b75` on 2026-12-07. A subsequent 2026-12-08 screenshot identifies a separate Cost-only typography/layout mismatch. Deployment and tenant acceptance are not established.

Related [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Project Workflows]], [[M6 Operations and Testing]], and [[M6 Cost Estimates Returned Submission Links 1570032]].

## Prior fixes and current reproduction

Azure confirms the earlier worker[113962](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113962), reference[113963](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/113963), and frontend[113964](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113964) are Completed and linked to this bug. Their complete assignment message and24-hour date formatting are present in current source. They were not reimplemented.

The read-only producer probe ran current worker `0e0d942887672a357af43c161ae705410dde9a35`. The frontend correction is isolated from DEV `b5608efb0cb9cc08b01fb3754fc8d5f65779cf70` in `.audit/cost-assignment-1566976/m6`, on branch `fix/cost-estimates-assignment-avatar-1566976`. The stale root worker and unrelated dirty checkouts remain untouched.

Actual `WorkflowService.startWorkflow()` generated complete notices for FMS and system initiators. Both saved `from.inputs.regionalFocalId=rf`. Their message identified Regional Focal, Cost Estimates, and the project. Their `from.user` correctly retained `primary` or `system`.

The real Angular notification service and component showed a different persona. Before the fix, the FMS-initiated record displayed `actorName=FMS Preparer`, `photoIdentity=primary`; the system-initiated record displayed `System` and an anonymous image. The UI fetched only `from.user` photos. The message and full-date24-hour timestamp were already correct.

## Display identity without authority changes

`getNotificationDisplayActorId()` is a pure selector in the existing core notification model. Cost Estimates `FYA | Task Assigned` uses the RF ID already saved in that notification. Other workflows and Cost review notifications keep the original sender. A nonempty canonical workflow code takes precedence over legacy definition metadata.

The selector is shared by photo hydration and project-notification name and portrait lookup. `TASK_ASSIGNED_NOTIFICATION_TITLE` lives in existing notification constants and replaces the equivalent icon comparison literal. The model shape and existing export barrels are unchanged.

`parsedNotification` resolves the displayed actor once. Preview formatting reuses its actor name. The correction does not reconstruct message text, change dates, overwrite `from.user`, infer the current RF from project state, or change recipients, workflow actors, permissions, or stored records. Missing, blank, or invalid RF metadata retains the old sender fallback. An unresolved RF directory profile uses the existing anonymous image rather than another person's cached portrait.

A new worker/reference display payload was rejected because the notification already contains the needed RF identity. Rewriting the initiator was rejected because display identity and audit identity are different facts.

## Verification

- Frontend notification model, notification service, read-state, and existing project-notification suites passed with `TOTAL: 71 SUCCESS`.
- The actual worker producer probe passed one test and exported both notification payloads. It used in-memory external adapters and did not write tenant data.
- Production Angular build and scoped ESLint passed. The build retains existing bundle/CSS-budget and CommonJS warnings.
- Eleven rendered browser checks passed with actual notification service photo hydration, actual component, and date pipe. FMS and system initiators both displayed the RF portrait and tooltip while retaining their original `from.user`.
- Browser checks also preserved complete text, full-date24-hour formatting, legacy workflow-code fallback, canonical code precedence, ordinary sender portraits, Cost review senders, missing-metadata fallback, and unresolved-profile behavior.

Pure selector tests replaced the old create-instance tautology. No permanent UI test was added. The first static check caught strict index-signature access; bracket access fixed it without a suppression or cast.

The browser's native click driver later timed out without changing selection. Final cases used the fixture's main-page controls and observed the actual rendered DOM and image. A non-Cost fixture initially reused the Cost notification ID, so the existing merge correctly retained its draft icon. A distinct ID corrected that observation error; no application workaround was added. The temporary server also observed an aborted anonymous-image request during synthetic state changes. RF portrait rendering was visually confirmed.

Rerunnable scripts and before/after evidence are retained under `local://cost-assignment-1566976/`. The five-file application delta is `.audit/cost-assignment-1566976/fix.patch`. Temporary workspace scripts are removed after verification.

## DEV publication preflight

The user subsequently requested a PR to `dev`. DEV remained `b5608efb0cb9cc08b01fb3754fc8d5f65779cf70`. The working delta and final committed delta were both byte-identical to the five-file patch that passed71 frontend checks, build, lint and eleven rendered checks. No source or base drift required rerunning unchanged checks. The scoped deslop review required no further changes, and no agent still held this worktree.

## Published DEV PR

[PR114539](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114539) targets `dev` from `fix/cost-estimates-assignment-avatar-1566976`. Server readback verified commit `98fb9906535805af03514feed76ca083fa06b343`, the exact five frontend files, Active/non-draft state, successful merge computation, and auto-complete off. Both PR work-item references and bug1566976's persisted ArtifactLink identify the new PR.

The Markdown description includes the rendered fixture screenshot. Uploaded PNG and downloaded attachment matched byte-for-byte at125802bytes. Initial merge-branch/source-branch build queries, policy evaluations, PR statuses and review threads were empty. This is not CI-green or independent-review certification.

Publication assertions and selected metadata are retained in `.audit/cost-assignment-1566976/publication.json`. No worker/reference/environment/README changes were published, and the older completed PRs were not changed.

## Limits

The initial avatar proof used isolated rendering, not authenticated REG or DEV acceptance. Directory users and photos were explicit fixture boundaries. Historical stored preview text was not rewritten, and records without an RF ID retained their existing actor fallback. That avatar correction subsequently merged in PR114539; deployment is not established here.

## Follow-up comparison on 2026-12-08

Ticket revision 16 remains Resolved, but comment `20429775` asks why Cost Estimates differs from FMA and Prelim. Attachment `4cc5b58d-21bb-451c-9706-c32b6ec136a9` shows the RF avatar already correct. Cost text lacks the ordinary strong entity emphasis, uses a smaller timestamp, and omits the row divider.

Current DEV `61ff69732549ab489de1ced97345aa93cbd08be5` still binds `.cost-estimates-notification` in `ProjectNotificationComponent`. Its CSS overrides the shared notification styles. A real Angular-rendered comparison reproduces the mismatch: Cost entity weight `350` versus `700`, timestamp size `12px` versus `14px`, and row borders `0px` versus `3px`/`1px`.

The isolated fix in `.audit/cost-notification-style-1566976/m6`, branch `fix/cost-notification-style-1566976`, removes only the HTML class binding and the Cost-specific CSS block. All Cost notification kinds now use the shared typography, emphasis, spacing, dividers, and hover styles. The existing Cost workflow detection remains necessary for version routing, icons, and badge behavior and is unchanged. Message construction, RF actor resolution, timestamps, actions, permissions, and backend records are unchanged.

The original computed-style parity check fails before the deletion and passes afterward for FMA, Prelim, and Cost. Eleven additional rendered checks pass for the RF tooltip, semantic emphasis, complete message, full-date 24-hour timestamp, unread/read indicators, hover border, click/Enter/Space, submitted/returned icons, badge suppression, and 320px wrapping. Production `npm run build` and scoped HTML ESLint pass. Build reports existing bundle/component-style budget and CommonJS warnings.

The harness uses the actual component, stylesheet, global theme, and date pipe with explicit synthetic notification/user inputs, not an authenticated REG session. Main-page fixture controls require `tab.evaluate`; raw Puppeteer `page.evaluate` observes a different JavaScript world. Correcting that driver distinction required no application change. Temporary source/config and the watcher/server/tab were removed after smoke proof. Rerunnable harness/checks remain under `local://cost-notification-style-1566976/`; screenshot is `.audit/cost-notification-style-1566976/after.png`. No permanent UI test was added for the deletion-only fix.

## Shared-style follow-up publication

[DEV PR114603](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114603) publishes `c755f66105003ed1c94f24545aa3ad0a9fa95662` from `fix/cost-notification-style-1566976` into `dev`. Live readback confirms Active/non-draft, successful merge computation, auto-complete off, and exactly two changed files, the component HTML/CSS. The diff has 39 deletions and no additions.

The Markdown description includes the rendered fixture screenshot. Its attachment POST returned 201 and download matched all 62,339 source PNG bytes. Azure CLI `devops invoke --in-file` initially tried to decode the binary as UTF-8; direct documented octet-stream POST succeeded. No app change was needed for that tooling failure.

No work-item API writes, status changes, relation updates, or ticket attachments were requested. The PR description references the existing bug, but no new work-item association was created. No CI-green, independent-review, merge, deployment, or authenticated acceptance claim. Publication metadata is retained in `.audit/cost-notification-style-1566976/publication.json`.
