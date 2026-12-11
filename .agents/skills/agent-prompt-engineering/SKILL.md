---
name: agent-prompt-engineering
description: "Use when writing or reviewing a system prompt for the production agent or an LLM-judge/evaluator in this project — rules for what not to bake into generated instruction text."
---

# Agent Prompt Engineering

- Never hardcode an eval dataset's own coverage (destination/country counts) into the production agent's prompt.
- Don't name concrete example categories inside an LLM instruction for open-ended output; the model anchors on them.
