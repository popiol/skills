---
name: pr-review-preferences
description: "Use when reviewing a GitHub pull request, code diff, or PR review comments to apply the user's cross-repository review and comment-handling preferences."
---

# Personal PR Review Preferences

Use alongside any repository-specific review instructions.

## Scope and Evidence

- Keep reviews read-only. Do not modify code unless the user explicitly asks.
- Do not run tests or other local validation commands during a PR review unless the user explicitly requests execution.
- Review the actual diff, not just its summary or stated purpose. Read every changed file and the nearest code that directly computes, mutates, validates, or controls the changed behavior.
- Trace relevant contracts end to end through callers, dependencies, configuration, persistence, external APIs, and user-visible outputs as applicable.
- Do not inspect CI or PR checks unless the user explicitly asks.

## PR Review Comments

- When asked to check PR review comments, list each comment with its author, whether it is automated or human-authored, and a concrete recommendation. Do not change code before the user confirms.
- Immediately after listing the comments and recommendations, simply ask the user to confirm with a single "yes" to apply the recommendations. Do not provide a menu or list of choices/options.
- A standalone "yes" after the recommendation list means apply all recommendations from that list to the code.
- Treat the user's "yes" (or explicit confirmation) as authorization to commit and push the resulting changes to the existing PR branch. Do not ask separately for permission to push.
- After pushing approved changes, reply to and resolve each handled automated-review thread with a concise explanation of how its recommendation was addressed. Do not ask separately for permission to reply or resolve.
- Never reply to or resolve human-authored review comments. A "yes" authorizes code changes only for those comments.
- Determine reviewer type from the author's GitHub account identity/type, not the comment wording. If it is ambiguous, do not reply to or resolve the thread.
- After approval, complete the authorized work end-to-end: apply changes, run focused validation when available, commit and push, then reply to and resolve addressed automated-review threads.
- Ask again only when a new material ambiguity, unexpected risk, conflict, or scope expansion requires a user decision.

## Analysis

- Analyze best coding practices, repository and module standards, architecture design, efficiency, clarity, and maintainability.
- Verify findings against PR-head code, schemas, contracts, tests, query and index behavior, and relevant edge cases.
- Form at least one concrete failure hypothesis and test it against the implementation, neighboring patterns, and changed assertions before concluding there are no findings.
- Check normal, empty, invalid, boundary, authorization, retry, fallback, and partial-failure paths when relevant.
- Look for incorrect ownership of business rules, duplicated abstractions, unsafe defaults, data leaks, silent filtering, resource mismatches, unnecessary I/O, weak error handling, and missing observability.
- Review tests as production code: verify what behavior each test protects, assertion strength, mock boundaries, side effects, and whether the test can pass falsely.
- Separate conclusions from static inspection from runtime verification. Do not imply tests prove implementation correctness.

## Findings

- Report only concrete, actionable findings supported by a relevant execution path, contract, repository convention, or missing test.
- Order findings by severity and confidence. For each, explain the failure mode and impact, cite the exact file and line, and suggest a focused fix.
- Do not report speculative concerns as findings; label unresolved concerns as residual risk or open questions.
