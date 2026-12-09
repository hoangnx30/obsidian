---
name: knowledge-base-mcp-mvp
description: Knowledge Base MCP MVP scope, stack, storage boundaries and source spec
type: project
modified: 2026-12-03T00:00:00Z
---

The application lives at `/Users/hoangnguyen/personal/dosmt/knowledge-base-mcp`. The user asked to implement the complete Obsidian `Knowledge Base/02 Wiki/Projects/Knowledge Base MCP/MVP Specification.md`. A copy belongs at `docs/mvp-spec.md` in the app. **Why:** the vault holding the specification is not the runtime knowledge store. **How to apply:** never migrate or rewrite that vault while implementing the app.

The agreed stack is Go, the official Go MCP SDK over Streamable HTTP, SQLite/FTS5, server-owned Markdown files, and a React/TypeScript/Vite dashboard embedded in one Go executable on one listener. HTTP API and MCP must share business logic, explicit `space_id`, opaque versions, immutable sources, and agent-authored operation logs. **Why:** all clients need one consistent server state; agents, not the app, select tags, synthesize, and merge conflicts. **How to apply:** preserve these contracts and use `docs/architecture.md` for the service boundary.

Authentication, backup/full history, deletes/moves, offline sync, binary files, vault import, background LLMs, and multi-page transactions are explicitly outside MVP. **Why:** the specification defers them. **How to apply:** default to localhost and warn before exposing the unauthenticated service; do not broaden scope as part of implementation.
