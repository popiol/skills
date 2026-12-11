---
name: feedback-show-full-list-not-summary
description: "when asked to show a list of items with per-item info, paste every row, never a condensed/grouped/highlights summary"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 70586f05-c689-4cf4-a61e-cc72c48e7b0c
  modified: 2026-12-08T12:21:29.020Z
---

When the user (or a skill) asks to "show a list" of items each with its own recommendation/reasoning (e.g. every worktree/branch with Remove-or-Keep), output every single row as literal text in the reply. Do not substitute a summary: total counts, a "worth your attention" subset, or reasons grouped/collapsed across items. A count can be added *after* the full list, never instead of it. A saved file is a supplement, not a replacement — still paste the full list inline.

**Why:** Did this on [[merged-worktree-cleanup]] after a background agent evaluated ~267 worktrees/branches — relayed only a curated subset of "Keep" items plus totals instead of the full per-row table the user explicitly asked for twice. Got a furious correction both times.

**How to apply:** Any time a task produces a per-item table/list (worktree cleanup, file inventories, review findings, etc.) and the user's ask implies "show me the list" rather than "tell me what to do", default to pasting it in full, even if long. Only summarize when the user explicitly asks for a summary instead of the list.
