---
name: m6-ado-pr-associations
description: Verify durable PR links and use the documented artifact and validation APIs.
type: project
modified: 2026-12-07T09:43:19.488Z
---

During Cost Estimates production publication, three successful concurrent PR creations all supplied `workItems: '1560863 1563393'`, but durable Azure relations and PR workItemRefs linked only reference PR113622. Frontend113624 and Functions113623 were missing both associations. **Why:** accepted create arguments are not evidence that every requested link persisted; concurrency as the cause is inferred, not proven. **How to apply:** read PR workItemRefs and the actual work-item ArtifactLink relations after creation. For missing links, use `link_to_pull_request` sequentially per shared work item, with explicit work-item and PR project IDs for the worker's cross-project repository. Normalize VSTFS URI percent-encoding for idempotent comparison, retain existing relations, and re-read durable relations before claiming association. Four missing links were repaired and verified on story revision47/correction revision11.

Related [[m6-cost-estimates-dev-prs]] and [[m6-worker-production-target]].

## PR attachments and validation

PR attachments use `POST` with `Content-Type: application/octet-stream` on the Git attachment URL at API7.1. `PUT` returned405 during PR114502 publication. PNG succeeded and exact download-byte comparison verified the upload. **How to apply:** use the [documented attachment create method](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-request-attachments/create?view=azure-devops-rest-7.1), then verify stored bytes before linking the image.

When filtering the builds MCP by `repositoryId`, also supply `repositoryType: 'TfsGit'`. Omitting it returned “Repository type is missing/invalid.” Empty successful build lists are not a CI-green result.

Policy evaluation listing requires `api-version=7.1-preview.1`; plain7.1 returned400. Use the documented `vstfs:///CodeReview/CodeReviewId/{projectId}/{pullRequestId}` artifact string, encoded as the query value. See [policy evaluation list](https://learn.microsoft.com/en-us/rest/api/azure/devops/policy/evaluations/list?view=azure-devops-rest-7.1). PR114502 then returned an empty evaluation list successfully.
