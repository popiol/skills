---
name: writing-conventions
description: "Use when writing a SKILL.md, code comment, docstring, PR description, or a docs/decisions design doc — rules for content, framing, and internal references across this project's written material."
---

# Writing Conventions

## Content and Framing

- State what something is and does, not what it isn't or replaces.
- Use the user's exact stated values, never a broader guessed heuristic.
- Never write internal PR or ticket numbers into code, docs, or PR text. Exception: a `*-implementation-plan.md` doc.
- Write shared descriptions for readers without access to the implementation conversation.
- Lead with the concrete problem, resulting behavior, and relevant evidence.
- Describe the final result, not the work process.
- Omit planning labels, agent coordination, execution history, and workflow bookkeeping unless they help readers assess impact or take an action.
- Include implementation details, dependencies, and prior decisions only when they explain behavior, a tradeoff, a limitation, or a review requirement.
- Do not call code, UI, or workflows "legacy." Describe their observed behavior and scope instead.

## Writing a SKILL.md

- State each fact once. No meta-warnings like "never assume" or "always confirm".
- Don't explain the history or internals behind a rule, just state the rule.
- Write runnable instructions the agent executes itself, not a wrapper script.
- Cut any command or detail a capable agent already knows. Keep only non-guessable domain facts: an exact env var, a secret name, a payload shape.
- Grep the repo's real `.env`/config files before writing an env var name.
- Grep/read current source before writing an operational fact; don't trust an old report.

## Design Docs (docs/decisions/*.md)

- Fold a resolved open question into its normal section, don't add a "Resolved" section.
- Turn a deferred fix into a concrete planned task, not a vague note.
