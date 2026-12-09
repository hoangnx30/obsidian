---
name: m6-audit-query-uri-identities
description: Audit filters must URI-encode at the client and never decode already parsed query values again.
type: project
modified: 2026-11-26T00:50:28.070Z
---

Current-dev Cost Estimates PR smoke found stored audit records invisible through itemId filters containing literal percent escapes. Task1563165 tracks it under story1560863. The Functions audit handler calls decodeURIComponent on HttpRequest.query.get('$filter'), which URLSearchParams has already decoded; ApiService.getAudit interpolates filters without encoding them. **Why:** stored Cost Estimates IDs legitimately contain percent-escaped lifecycle segments; decoding their data changes identity, and a literal malformed percent can raise URIError. **How to apply:** preserve opaque IDs, encode the raw filter once into the client URL and parse the server query value directly, without data migration or re-encoding stored IDs. Cover exact stored-record retrieval with a real URLSearchParams/real parser regression and same-surface UI/API smoke. See [[M6 Cost Estimates Requirements Review 1560863]] and [[m6-cost-estimates-dev-prs]].
