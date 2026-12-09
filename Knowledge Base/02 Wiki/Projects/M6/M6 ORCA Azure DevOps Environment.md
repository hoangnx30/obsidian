# M6 ORCA Azure DevOps Environment

Related: [[M6 Operations and Testing]], [[M6 Sovereign Operations Management]].

## Investigation — 2026-10-30

- Installed desktop ORCA version: 1.4.245, `/Applications/Orca.app`.
- A new interactive login zsh sees `ORCA_AZURE_DEVOPS_TOKEN`. The initial process environments of the running ORCA desktop and terminal host do not contain the supported Azure token variables.
- Shipped Azure integration reads credentials directly from `process.env`: `ORCA_AZURE_DEVOPS_TOKEN` or `ORCA_AZURE_DEVOPS_PAT`, with `ORCA_AZURE_DEVOPS_ACCESS_TOKEN` taking precedence for Bearer authentication.
- Read-only requests using the shell PAT succeeded: M6 Git repository metadata returned HTTP 200; organization connectionData using `7.1-preview` or no API version returned HTTP 200 with an authenticated user. This proves validity and repository-read access, not write/build scopes.
- The connectionData endpoint rejected stable `7.1` with HTTP 400; preview/unversioned requests succeeded. This is separate from shell environment inheritance.

## Recovery

After saving active work, fully quit ORCA with Cmd+Q. From an external Terminal:

```zsh
source ~/.zshrc
/Applications/Orca.app/Contents/MacOS/Orca
```

Launching the executable directly makes shell environment inheritance explicit. Then use Settings → Integrations → Azure DevOps → Re-check. The shipped UI says to restart when environment variables change; an existing desktop process does not inherit later shell exports.

The Git remote already identifies the Azure organization/project/repository. Set `ORCA_AZURE_DEVOPS_API_BASE_URL` only if derivation fails; it is not the first remedy for a missing PAT environment variable.

## Evidence boundary

No credentials were printed, no application configuration was changed, and ORCA was not restarted because active sessions were present. End-to-end reconnection after restart remains unverified. Initial process-environment inspection does not inspect later in-process mutations.
