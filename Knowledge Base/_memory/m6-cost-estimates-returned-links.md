---
name: m6-cost-estimates-returned-links
description: Cost batch selection persists while canonical wf fields request one-shot opening
type: project
modified: 2026-12-07T09:43:19.488Z
---

Cost Estimates notification/task clicks keep `instanceId` and add the existing `wfAutoOpen=1` plus `wfInstanceId` for the same workflow instance. **Why:** bug1570032 selected the returned batch and loaded reviewer comments but never opened Submission Details. **How to apply:** reuse the shared workflow-auto-open helper, wait for a view whose project matches the route, and remove only the two wf fields with merged replaceUrl navigation. Retain the persistent batch and actor query fields. Do not add a local instanceId tracker or automatically start a task.

Local root proof on2026-12-07 passed112 focused checks. At the user's subsequent request, isolated DEV PR[114502](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114502) publishes481a4311801127c0e83430c651829d5c5fdfd8b1 from b371d6ac08050de7f816936ab003d150d904f5e9. Its exact five-file scope passed106 checks, build, lint,12 native UI checks and independent correctness review. Readback verified Active/non-draft, auto-complete off, successful merge preview, durable bug1570032 association and PNG bytes. No CI builds/policies/statuses were present. Tenant SSO, merge and deployment were not exercised. Earlier document PRs114485/114486 are unchanged.

Native isolated source components with signal inputs need Angular's official `angularJitApplicationTransform`; raw esbuild JIT did not bind the real panel's title/opened/content inputs. Correct that driver before trusting rendered proof.

See [[M6 Cost Estimates Returned Submission Links 1570032]] and [[M6 Cost Estimates Requirements Review 1560863]].
