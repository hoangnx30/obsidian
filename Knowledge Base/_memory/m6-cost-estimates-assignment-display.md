---
name: m6-cost-estimates-assignment-display
description: Resolve the saved RF for Cost assignment portraits without rewriting the initiator
type: project
modified: 2026-12-08
---

Bug1566976's full assignment text and24-hour date were already fixed by merged worker113962/reference113963/UI113964. The remaining frontend correction uses saved `from.inputs.regionalFocalId` for the Cost Task Assigned display persona. **Why:** `from.user` can correctly be the FMS/system initiator even when the message identifies the RF assigner. **How to apply:** share `getNotificationDisplayActorId` between photo hydration and portrait/name presentation. Keep `from.user`, recipients, permissions, audit identity, stored previews, and other notification kinds unchanged. Missing RF metadata keeps the existing sender fallback; unresolved RF photos never fall back to another person's cached portrait.

Frontend [DEV PR114539](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114539), source `98fb9906535805af03514feed76ca083fa06b343`, merged as `9a255cfef7c00654c4fac407be6ccce1a1738b75` on 2026-12-07. Its five-file RF portrait/tooltip fix preserves FMS/system initiators. Historical 71 frontend checks, actual-worker producer probe and 11 rendered checks passed; tenant deployment/SSO acceptance remains unverified.

Browser proof used the main-page fixture API after native click delivery timed out. Independent cross-workflow cases need distinct notification IDs: reusing a Cost ID retains prior icon fields through the intentional feed merge, even if the new raw object omits them.

See [[M6 Cost Estimates Assignment Notification Actor 1566976]] and [[M6 Cost Estimates Requirements Review 1560863]].

Ticket revision 16/comment20429775 on 2026-12-08 reports a separate styling difference from FMA/Prelim, with the correct RF avatar visible. `.cost-estimates-notification` overrides caused entity weight350 versus700, timestamp12px versus14px and missing dividers. **How to apply:** all Cost notifications now use the existing shared styles. Keep `isCostEstimates` for version/icon/badge behavior; do not remove that logic or rewrite notification data.

Follow-up [DEV PR114603](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114603) at `c755f66105003ed1c94f24545aa3ad0a9fa95662` deletes only the HTML class binding and CSS override block, two files/39 deletions, from DEV61ff697. Actual Angular computed-style parity failed before and passed after;11 rendered behavior/layout checks, production build and scoped HTML lint pass. Active/non-draft, successful merge preview, auto-complete off and screenshot upload/download bytes verified. No merge/deploy, CI-green, ticket mutation or authenticated REG acceptance claim. Source/config fixture and preview services were removed; rerunnable evidence remains under `local://cost-notification-style-1566976/`.
