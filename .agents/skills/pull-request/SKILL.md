---
name: pull-request
description: "Use when creating or editing a GitHub pull request, preparing its title or body, checking its branch scope, or applying repository PR templates."
---

# Pull Request Creation and Updates

## Workflow

1. Follow global preferences for Git operations, Conventional Commits, and machine constraints.
2. Inspect `.github/pull_request_template.md` and `.github/PULL_REQUEST_TEMPLATE/` before drafting or editing the PR body.
3. If a template exists, preserve its headings, comments, checklist items, and ordering. Replace placeholders with accurate, change-specific content; do not substitute a generic body.
4. Compare the PR head against the intended base branch. Target new pull requests at `master` unless the user explicitly requests a different base. Check the commits and diff so unrelated commits or changes are not included. If the branch contains unrelated work, establish a clean PR scope before creating or updating the PR.
5. Run all Git and GitHub CLI commands inside Git Bash, invoking Git for Windows `bash.exe -lc "<bash command>"` through the available shell tool.
6. Use GitHub CLI from Git Bash. Check whether a PR already exists for the branch before creating one, then verify its title, base, head, URL, and body.

## Validation Evidence

- Never run tests locally unless explicitly asked to do so by the user.
- If reporting validation, include each exact command and its actual result. Do not imply that a check ran if it did not.
- If no validation was run, state that clearly.

## PR Body

- Include a concise summary, motivation/context, and relevant dependencies.
- Preserve issue references and template sections accurately; do not invent an issue number.
- Mark checklist items truthfully and retain the template's original ordering.
- Never write an internal PR or ticket number inside the title or body.

## After Creating a PR

- Never run `gh pr merge` or any equivalent.
- Paste the full PR URL in the reply, never just "PR #N".
- For a stage-promotion PR, stop right after `gh pr create` returns the URL.
