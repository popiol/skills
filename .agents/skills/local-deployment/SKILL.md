---
name: local-deployment
description: "Run local deployments and hybrid backend validation for Python/Angular services. Use for local UI startup and blank-page troubleshooting, Microsoft SSO against development Firebase, Firebase emulator workflows, and agent timing-log validation."
---

# Local Deployment

Use this workflow for local deployment and hybrid backend validation.
Do not edit source files while deploying unless the task requests a fix.

## Environment

Use one Linux-compatible environment for Docker, the backend, and health checks.

Confirm the repository root and required tools before starting:

```bash
cd <repository-root>
pwd
docker ps
uv --version
python3.12 --version
```

Ensure the Docker daemon is running before continuing.

Use absolute paths when commands run in different terminals.
Read a file before overwriting it, especially `.env` or configuration files.

## Deploying From a Sibling Worktree

Deploy from the main worktree.

If the change is in a sibling worktree:

1. Record its branch name with `git branch --show-current`.
2. Check the main worktree with `git -C <main-worktree> status`.
3. If it has uncommitted changes, ask the user what to do.
4. If it is clean, remove the sibling worktree.
5. Check out the change branch in the main worktree.
6. Run deployment commands from the main worktree.

## Remote Deployment

Remote mode is the default.

It runs the frontend and backend locally.
Firebase Auth, Firestore, and GCP services use the real development project.
Use this mode for Microsoft SSO and real development Firestore data.

The user-facing SSO URL is always `http://localhost:4200`.
Do not report the UI ready until that URL responds successfully.

1. Confirm application credentials and project configuration:

   ```bash
   gcloud config set project ipsos-bht-pgmagent-dev
   gcloud auth application-default print-access-token >/dev/null
   ```

2. If credentials are absent, authenticate interactively:

   ```bash
   gcloud auth application-default login --no-launch-browser
   ```

3. Ensure frontend dependencies match the current runtime and lockfile:

   ```bash
   cd <repository-root>/frontend
   npm ci --no-audit --no-fund
   ```

4. Start the stack:

   ```bash
   cd <repository-root>
   make remote
   ```

5. Verify readiness from another terminal:

   ```bash
   curl --retry 10 --retry-connrefused --retry-delay 1 --fail --silent --show-error http://127.0.0.1:8080/api/health
   curl --retry 30 --retry-connrefused --retry-delay 1 --fail --silent --show-error http://localhost:4200/ | head -c 120
   ```

Expected health output includes `"status":"ok"` and `"ai_provider":"gcp"`.

Log in at `http://localhost:4200` with Microsoft SSO.

Stop the stack with `Ctrl+C` in the `make remote` terminal.

## Hybrid Backend Validation

Hybrid mode runs Firebase Auth and Firestore in a local emulator.
Other services use the development GCP project.

Microsoft SSO does not work in this mode.
Use the seeded emulator accounts from the repository README.

1. Confirm application credentials and project configuration.
2. Create the environment file:

   ```bash
   cd <repository-root>
   make backend-hybrid-env
   ```

3. Start and seed the emulator:

   ```bash
   make backend-hybrid-seed
   ```

4. Start the backend:

   ```bash
   make backend-hybrid
   ```

5. Verify readiness:

   ```bash
   curl --retry 10 --retry-connrefused --retry-delay 1 --fail --silent --show-error http://127.0.0.1:8080/api/health
   ```

## Blank Page After a Rebuild

An open browser tab can retain stale JavaScript after a rebuild.

1. Set Angular `outputHashing` to `"all"`.
2. Disable caching for the SPA, JavaScript, and CSS.
3. Rebuild and restart the frontend.
4. Open a fresh page or hard-refresh once.
5. Confirm no failed requests or runtime errors.

## Timing Log Validation

After a successful request, inspect backend logs for applicable `duration_ms` records:

```text
Agent step completed: step=document_ranking duration_ms=...
LLM execution completed: method=ainvoke model=... duration_ms=...
Agent step completed: step=resolve_output_schema duration_ms=...
Agent step completed: step=prompt_loading duration_ms=...
Agent step completed: step=answer_generation_graph duration_ms=...
Agent step completed: step=retrieval_augmented_pipeline duration_ms=...
```

Report the HTTP outcome, response flags, and observed timing boundaries.
Do not expose tokens or full answer content.

## Cleanup

Stop the backend with `Ctrl+C`.
Stop emulator containers with:

```bash
cd <repository-root>
make down
```
