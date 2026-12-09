---
type: system
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/system
---

# Conventions

## Frontmatter

Use this minimum frontmatter for wiki pages:

```yaml
---
type: concept
status: seed
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags:
  - knowledge-base/concept
---
```

Recommended `type` values:

- `source-summary`
- `concept`
- `entity`
- `personal-topic`
- `project`
- `question`
- `synthesis`
- `index`
- `workflow`
- `lint-report`

Recommended `status` values:

- `seed`: starter note that needs development.
- `active`: useful current page.
- `draft`: incomplete and not yet reliable.
- `needs-review`: requires user review.
- `superseded`: preserved but no longer current.

## Links

- Use Obsidian wikilinks for internal links, for example a page title or a folder-qualified page path.
- Add a `Related` section when a page has meaningful neighbors.
- Link repeated concepts the second or third time they matter, not every single mention.

## Evidence Sections

Pages that make claims should include an `Evidence` section with source links, source notes, or user-provided context.

## Contradictions

Use a `Contradictions` section when sources disagree or when a new source changes an older claim.

```markdown
## Contradictions

- Source A says X; Source B says Y. Current working interpretation: ...
```

## Index Rows

Indexes should use tables with a link, one-line summary, and status whenever possible.
