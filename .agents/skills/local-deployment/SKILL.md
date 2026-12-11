---
name: local-deployment
description: "Run local deployments (remote mode by default, plus hybrid backend validation) for gcp-ipsos-bht-pgmagent or similar Python/Angular services. Use for WSL2 Docker deployments, Angular local UI startup and blank-page troubleshooting, Microsoft SSO against dev Firebase, Firebase emulator workflows, and agent timing-log validation."
---

# Local Deployment

Use this workflow for local deployment and hybrid backend validation. Do not edit source files while setting up or running the deployment unless the task explicitly asks for a fix.

## Environment

Run Docker and the backend inside WSL2 Ubuntu. Do not use Docker Desktop.

In the editor, use the WSL2 Ubuntu terminal environment directly for deployment,
verification, and log-inspection commands. Do not prefix commands with
`wsl.exe bash -lc` when the active terminal is already WSL, and do not run
Docker, `make`, or Linux health checks from Windows PowerShell or Git Bash.

Confirm the terminal is using the WSL project path before starting:

```bash
cd /mnt/c/Users/Piotr.Opiola/proj/gcp-ipsos-bht-pgmagent
pwd
docker ps
```

If an existing WSL terminal is unavailable, use `wsl.exe bash -lc` only as a
fallback to open a WSL command context. Git and GitHub commands may continue
to run from the Windows Git Bash terminal.

The project is available at:

```bash
/mnt/c/Users/Piotr.Opiola/proj/gcp-ipsos-bht-pgmagent
```

Required WSL tools:

```bash
export PATH="$HOME/.local/bin:$HOME/tools/google-cloud-sdk/bin:$PATH"
docker ps
uv --version
python3.12 --version
```

If Docker is installed but the daemon is stopped, start it with:

```bash
sudo service docker start
```

If `docker ps` reports socket permission denied after adding the user to the `docker` group, start a new WSL login shell.

## Shell State Across Tools

- Bash, PowerShell, and WSL track separate working directories; use absolute paths across tools.
- Read a file before overwriting it, especially `.env` or config files.

## Deploying From a Sibling Worktree

Always deploy from the main worktree
(`/mnt/c/Users/Piotr.Opiola/proj/gcp-ipsos-bht-pgmagent` in WSL,
`C:\Users\Piotr.Opiola\proj\gcp-ipsos-bht-pgmagent` in Windows). If the change
to deploy currently lives in a sibling worktree, move it into the main
worktree first, before any other deployment step:

1. From the sibling worktree, note its branch name (`git branch
   --show-current`).
2. Check the main worktree for uncommitted changes (`git -C
   C:\Users\Piotr.Opiola\proj\gcp-ipsos-bht-pgmagent status`).
   - If it has uncommitted changes, stop and ask the user what to do with
     them (stash, commit, or discard) before touching the sibling worktree.
     Do not stash, commit, or discard on their behalf.
   - If it is clean, remove the sibling worktree (`git worktree remove
     <sibling-path>`), then check out the branch with the current changes in
     the main worktree (`git -C
     C:\Users\Piotr.Opiola\proj\gcp-ipsos-bht-pgmagent checkout <branch>`).
3. Run every deployment command below from the main worktree.

## Remote Deployment (Default)

Remote mode is the default deployment mode. It runs the frontend and backend
on the host, with Firebase (Auth + Firestore) and GCP (Discovery Engine,
BigQuery, config-drive) all pointing at the real dev project. It supports
Microsoft SSO, reflects real dev data, and uses no Docker and no seeded
accounts — use this mode unless the task specifically calls for the local
Firebase emulator (see Hybrid Backend Validation below).

### Non-negotiable SSO URL invariant

The browser URL and the Angular bind address are different values:

- **User-facing SSO URL:** always `http://localhost:4200`.
- **Allowed Angular bind address:** `127.0.0.1` or `0.0.0.0`.
- Never give the user `http://127.0.0.1:4200`; Firebase SSO authorizes
  `localhost`, not that loopback hostname.
- Before reporting the UI as ready, verify from WSL with a successful request
  to `http://localhost:4200/`. A completed Angular build is not sufficient.

1. Confirm application default credentials and project configuration:

```bash
export PATH="$HOME/.local/bin:$HOME/tools/google-cloud-sdk/bin:$PATH"
gcloud config set project ipsos-bht-pgmagent-dev
gcloud auth application-default print-access-token >/dev/null
```

If ADC is absent, authenticate interactively:

```bash
gcloud auth application-default login --no-launch-browser
```

2. Ensure the frontend dependencies are installed for Linux. A `Cannot find
   native binding` error means `node_modules` was installed for another
   platform; reinstall it from WSL with the lockfile:

```bash
export PATH="$HOME/bin/node-v22.22.3-linux-x64/bin:$HOME/.local/bin:$HOME/tools/google-cloud-sdk/bin:$PATH"
cd /mnt/c/Users/Piotr.Opiola/proj/gcp-ipsos-bht-pgmagent/frontend
rm -rf node_modules
npm ci --no-audit --no-fund
```

Check the Angular CLI's current Node requirement before starting. Use any
installed runtime that satisfies it; if the available runtime is too old, use
or install a user-local portable Node version that satisfies the current
requirement. Do not assume a fixed patch version.

3. Start the full stack and keep this terminal open:

```bash
export PATH="$HOME/bin/node-v22.22.3-linux-x64/bin:$HOME/.local/bin:$HOME/tools/google-cloud-sdk/bin:$PATH"
cd /mnt/c/Users/Piotr.Opiola/proj/gcp-ipsos-bht-pgmagent
make remote
```

This generates `.env.remote` from `.env.remote.example` on first run and
regenerates `frontend/public/env-config.js` to point the frontend at the
local backend and real dev Firebase, before starting the backend (port 8080)
and frontend (port 4200) together. If `.env.remote` or `scripts/run-remote.sh`
report a CRLF-related error (the project lives on a Windows-mounted volume),
normalize line endings once:

```bash
sed -i 's/\r$//' .env.remote scripts/run-remote.sh
```

4. Verify readiness from a second WSL terminal:

```bash
curl --retry 10 --retry-connrefused --retry-delay 1 --fail --silent --show-error http://127.0.0.1:8080/api/health
curl --retry 30 --retry-connrefused --retry-delay 1 --fail --silent --show-error \
  http://localhost:4200/ | head -c 120
```

Expected health response includes `"status":"ok"` and `"ai_provider":"gcp"`.

5. Log in at `http://localhost:4200` with Microsoft SSO.

Cleanup: press `Ctrl+C` in the `make remote` terminal — this mode runs no
Docker containers, so there is nothing else to stop.

## Hybrid Backend Validation

Hybrid mode runs Firebase locally in WSL Docker (both Auth and Firestore are
forced to the local emulator regardless of the env file's own values) and
calls dev GCP services for everything else. Microsoft SSO never works in this
mode, since Auth is always the local emulator here — use Remote Deployment
above for SSO or for real dev Firestore data.

1. Confirm application default credentials and project configuration:

```bash
export PATH="$HOME/.local/bin:$HOME/tools/google-cloud-sdk/bin:$PATH"
gcloud config set project ipsos-bht-pgmagent-dev
gcloud auth application-default print-access-token >/dev/null
```

If ADC is absent, authenticate interactively:

```bash
gcloud auth application-default login --no-launch-browser
```

2. Create and normalize the environment file. The project lives on a Windows-mounted volume, so normalize CRLF before sourcing it from WSL:

```bash
cd /mnt/c/Users/Piotr.Opiola/proj/gcp-ipsos-bht-pgmagent
make backend-hybrid-env
sed -i 's/\r$//' .env.backend.hybrid
```

3. Start and seed the Firebase emulator:

```bash
make backend-hybrid-seed
```

4. Start the backend and keep this terminal open:

```bash
make backend-hybrid
```

5. Verify readiness from a second WSL terminal:

```bash
curl --retry 10 --retry-connrefused --retry-delay 1 --fail --silent --show-error http://127.0.0.1:8080/api/health
```

Expected response includes `"status":"ok"` and `"ai_provider":"gcp"`.

Log in with the seeded email/password accounts (see this repo's README) — not Microsoft SSO.

## Troubleshooting a Blank Page After Rebuild

If the Angular UI becomes blank after a Docker/Nginx rebuild, check the browser
console and network requests for a lazy chunk that the server no longer has.
An already-open tab may still hold an old, non-hashed `main.js` that points to
the deleted chunk.

1. Set Angular `outputHashing: "all"` so rebuilt bundles use new filenames.
2. Serve the SPA, JavaScript, and CSS with `Cache-Control:
   no-store, no-cache, must-revalidate`.
3. Rebuild and restart the frontend container.
4. Open a fresh navigation or hard-refresh an already-open tab once.
5. Confirm the local build succeeds and a fresh browser load has no failed
   requests or runtime errors.

## Timing Log Validation

Inspect the running backend terminal after a successful request. Confirm the relevant execution path emits `duration_ms` records, including applicable entries such as:

```text
Agent step completed: step=document_ranking duration_ms=...
LLM execution completed: method=ainvoke model=... duration_ms=...
Agent step completed: step=resolve_output_schema duration_ms=...
Agent step completed: step=prompt_loading duration_ms=...
Agent step completed: step=answer_generation_graph duration_ms=...
Agent step completed: step=retrieval_augmented_pipeline duration_ms=...
```

A verbatim response with no documents can legitimately omit retrieval-generation timings. Report the HTTP outcome, response flags, and observed timing boundaries without exposing tokens or full answer content.

## Cleanup

Stop the backend with `Ctrl+C` in its terminal. To stop emulator containers:

```bash
cd /mnt/c/Users/Piotr.Opiola/proj/gcp-ipsos-bht-pgmagent
make down
```
