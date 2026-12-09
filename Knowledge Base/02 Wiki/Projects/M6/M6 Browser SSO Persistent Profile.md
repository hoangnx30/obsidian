# M6 Browser SSO Persistent Profile

## Findings — 2026-12-07

The initial Chrome DevTools navigation to https://fm.sovops.adb.org/projects redirected to Microsoft Entra authorize for the ADB tenant. The later successful-login observation below verifies same-context reuse, not browser restart persistence.

The global Codex Chrome DevTools MCP config and workspace .mcp.json specify `--isolated`. This uses temporary browser data discarded on browser close. M6 configures MSAL with LocalStorage caching in `m6/src/app/app.config.ts`. Losing the browser profile therefore loses the app cache and SSO browser state.

## Change

Added a workspace-specific Chrome DevTools override in `.codex/config.toml`, pinned to the existing 1.7.0 version, with `--userDataDir=/Users/hoangnguyen/.cache/chrome-devtools-mcp/m6-sso-profile` and no `--isolated`. TOML parses and argument assertions pass. The currently running MCP still uses its original configuration; reload is required to use the override. `.mcp.json` and global Codex settings remain unchanged.

## Validation still required

Use the persistent profile, sign in interactively once, then reopen and verify access to projects. Only then test headless using the same profile with the visible browser closed. Entra sign-in frequency, session revocation and Conditional Access can still require user authentication. Alternative MFA availability is not yet observed. Do not assume password or OTP is enabled for this account.

## References

- https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/configuration.md
- https://playwright.dev/docs/auth
- [[M6 Operations and Testing]]
- [[M6 Architecture Overview]]

## Observed QR polling

Browser inspection on 2026-12-07 shows ADB Modern Authentication on federationad.adb.org. XHR starts with GET `/mga/sps/apiauthsvc?PolicyId=urn:ibm:security:authentication:asf:qrcode_initiate`, followed by repeated PUT requests to `/mga/sps/apiauthsvc?StateId=...`, returning HTTP 200. State identifiers are omitted here. The UI displays a QR expiry countdown and links for offline/OTP login and user+password login; these alternatives have not been exercised or verified for the user's account.

The endpoint and policy match IBM Verify Access QR authentication. IBM documents the initiate/response mechanism: browser polls the pending authentication policy while a registered mobile authenticator completes the companion response flow. Polling itself is only a status check and cannot authenticate the user. The exact cryptographic algorithm and polling interval have not been established from this observation. Microsoft Entra remains the outer application identity flow; observed MSAL authorization uses authorization code with PKCE S256.

Source: https://www.ibm.com/docs/en/sva/11.0.1?topic=authentication-configuring-qr-code-mechanism

## Successful login observation — 2026-12-07

User completed the interactive login while network was monitored. An intermediate Microsoft page asked whether the user trusts adb.org. Subsequent observations confirmed POSTs to the Entra v2 token endpoint returning 200 and M6 loading `/projects`; authenticated Graph, M6 reference/metadata/ruleset and M3 merged API requests returned 200. No credential values were recorded.

A second tab opened to the same projects URL in the same browser context loaded the M6 application, rendered table rows and called authenticated backend APIs successfully without returning to QR or the Microsoft login page. This verifies same-context session reuse only. Browser restart persistence and headless reuse remain unverified. The active browser was launched before the persistent profile override was added and still uses the original isolated configuration.

Both navigations recorded an initial document 404 for `/projects` while the SPA nevertheless rendered and backend requests succeeded. This is a separate hosting/fallback observation, not evidence of failed authentication.

## Parallel feature development

One fixed user-data directory is insufficient for independent concurrent browser processes: Chromium locks the directory. Tabs in one context also share cookies and origin-scoped storage, and independent agents may interfere with selected-page state on a shared MCP server.

Recommended design, not yet implemented: perform interactive sign-in in a dedicated bootstrap browser, then initialize separate Playwright browser contexts for each feature from an authenticated storage-state snapshot. Each context has independent cookies/storage after initialization. Each worker should also have its own browser-control session/server and worktree/dev-server port. Browser isolation does not isolate writes to the same backend data; use distinct test records or test accounts for conflicting mutations.

Storage-state portability for this ADB/MSAL setup, origin changes from production to localhost, and headless reuse remain unverified. MSAL LocalStorage is origin-scoped; production state must not be assumed to authenticate localhost. Treat the state snapshot as a credential and keep it outside version control. Existing single-profile workspace override remains unchanged and only addresses sequential reuse.

References: https://playwright.dev/docs/auth ; https://playwright.dev/docs/browser-contexts ; https://playwright.dev/docs/api/class-browsertype#browser-type-launch-persistent-context

## OMP configuration correction on 2026-12-07

The workspace `.mcp.json` still used `chrome-devtools-mcp@latest --isolated`, although `.codex/config.toml` already selected the persistent profile. Updated only the Chrome DevTools argument in `.mcp.json` to `--userDataDir=/Users/hoangnguyen/.cache/chrome-devtools-mcp/m6-sso-profile`, retaining the existing package version selector. Both clients now select the same profile path on their next server startup.

JSON parsing and an executable assertion confirmed that `.mcp.json` has no isolated flag and matches the Codex profile path. An actual MCP stdio initialization and `list_pages` call using the updated configuration reached the browser launcher, which reported that the profile was already in use. Process inspection confirmed another Chrome DevTools server owned that browser. The other process was not stopped.

The mounted MCP still returned its preexisting blank page; editing the file does not establish that an already-running MCP has reloaded it. Restart authentication persistence remains unverified. Reload the Chrome DevTools MCP after the current profile owner has released the browser, then reuse the existing profile. Ask the user to authenticate only if the application actually requires it.

For sequential M6 checks, prefer the persistent-profile Chrome DevTools browser over an unrelated OMP managed browser. OMP headed/headless browsers have separate profiles. The Chrome relay was also probed but its extension was not connected, so relay reuse was unavailable in this session.

Do not use `--isolated` as a workaround for profile-lock errors. Reuse the owning browser-control session or wait for its owner to release it. Do not close another session's browser, clear authentication storage, export tokens, or weaken MFA to avoid a QR prompt. Authentication state stays outside the repository. Entra and ADB policies can still require reauthentication.
