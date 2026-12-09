---
name: m6-browser-sso-profile
description: Reuse the M6 persistent browser profile to avoid unnecessary QR authentication.
type: project
modified: 2026-12-07
---

For M6 browser checks, prefer the Chrome DevTools MCP persistent profile at `/Users/hoangnguyen/.cache/chrome-devtools-mcp/m6-sso-profile`. Workspace `.mcp.json` and `.codex/config.toml` now select that same directory without `--isolated`. **Why:** isolated browser profiles discard SSO state when closed; the application already uses MSAL LocalStorage. The user wants fewer manual QR scans during assistant testing.

**How to apply:** reuse an existing authenticated browser-control session before requesting login. Do not switch to unrelated OMP headed/headless profiles, clear auth storage, or restore isolated mode to escape a profile lock. Only one browser process may own this directory. Never kill another session's browser. Existing MCP servers require a reload to pick up changed launch arguments. Ask the user to log in only when the app actually requires authentication; never automate MFA approval or weaken tenant policy.

Observed on 2026-12-07: configuration assertions passed. An actual MCP initialization/list_pages with the new arguments reached a profile-lock error because another server owned the browser. Historical same-context new-tab authentication reuse is verified; browser restart/headless reuse is not. Chrome relay extension was not connected. Do not claim that QR prompts have been eliminated.

See [[M6 Browser SSO Persistent Profile]] in the M6 wiki.
