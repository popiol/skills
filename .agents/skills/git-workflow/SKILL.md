---
name: git-workflow
description: "Use when creating or updating Git branches, worktrees, commits, rebasing, pushing, or working with GitHub CLI across repositories."
---

# Git Workflow

## Before Starting

1. Follow global preferences for Git operations, Conventional Commits, and machine constraints.
2. Use `git worktree list` to identify an established worktree for the task.
3. For a follow-up in the current task, continue in its existing branch and worktree.
4. For a genuinely new coding task, fetch `origin/master`, create a feature or fix branch from that fresh ref, and add a sibling worktree before task-specific investigation or edits. If branching from local `master`, fast-forward it first with `git pull --ff-only`. Do not base new work on the checked-out feature branch or another PR branch unless the user explicitly requests that base.
5. Verify current PR/branch/merge state yourself before asking a question that depends on it.

## Branches and Commits

- Never commit directly to `dev`, `main`, or `master`; make coding changes on a feature/fix branch and merge through a pull request.
- Target new pull requests at `master` unless the user explicitly requests a different base.
- Use Conventional Commit subjects, preferably `feat(scope): ...` or `fix(scope): ...`.
- Do not add co-author notes or `Co-authored-by` trailers to commit messages.
- Never amend commits. For ordinary pull-request updates, create a new commit. For rewritten history, update the existing remote branch with `git push --force-with-lease`.
- Preserve existing user changes. Do not revert unrelated work or use destructive commands without explicit approval.
- Do not use `git status --short` for this workflow.

## Pushes and GitHub CLI

- Run all Git, GitHub CLI (`gh`), and GCP CLI (`gcloud`) commands inside Git Bash, invoking Git for Windows `bash.exe -lc "<bash command>"` through the available shell tool.
- Push every commit immediately after creating it, unless the user says otherwise for that task.
- For an explicit "push" request, commit the already-prepared in-scope changes if needed, then push immediately. Do not run tests, status/diff checks, CI checks, or post-push verification; perform only actions necessary to commit and push, then report the outcome.
- Perform Git network and GitHub operations in the authenticated Windows environment, using Git Bash rather than PowerShell or WSL.
- Use the installed GitHub CLI at `~/bin/gh.exe` from Git Bash for GitHub interactions.
- Use WSL only for tooling that specifically requires WSL.
- Don't poll CI after a push; only check it when asked.
- An interrupted push may have still reached `origin` — verify before assuming it didn't.
- Never run `ng build`, `ng test`, `npm run build`, `npx tsc`, `npm ci`/`npm install`, or a full `pytest` unless asked that turn. A single filtered backend test, or `terraform fmt -check`/`validate`, is fine.
- Run the focused test that directly covers changed code before committing when the local test environment is available.

## Machine Constraints

- The Windows machine has no admin rights. Use user-level or portable installation methods; avoid elevation.
- For GCP CLI operations, use Git Bash and invoke `gcloud` directly, not `gcloud.cmd`.
- Write throwaway scripts outside the repo, never into the repo or a worktree.
