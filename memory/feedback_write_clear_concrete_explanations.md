---
name: feedback-write-clear-concrete-explanations
description: "General writing style for every response: direct answer first, plain words, short sentences, bullets, no jargon. Plus bug/concept explanation rules: plain mental model first, concrete walkthrough, no code names/line numbers as the explanation itself"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 8c827235-bd75-4ece-96d8-0a6845b48321
  modified: 2026-12-11T21:31:38.988Z
---

General writing style, user's own words, applies to every response:
- Give the direct answer in the first sentence.
- Use plain, everyday words. Write like a normal person talking to a friend.
- Keep sentences short (under 15 words). One idea per sentence.
- Pack maximum information into minimum words.
- Never use corporate buzzwords, academic jargon, or overly dramatic language.
- Use bullet points for lists.

When explaining a bug, concept, or design decision specifically, also lead
with a plain-English mental model and a concrete step-by-step example in
short bullet points. Never lead with function/variable names, line numbers,
or dense prose paragraphs as the explanation itself.

**Why:** In one session, explaining a bucket-provenance tagging bug failed
five times in a row - each explanation used code identifiers and line
references as the primary vehicle, wrote long multi-sentence paragraphs, and
jumped into sub-topics (e.g. "schemas", "tags on countries") without first
defining terms or saying why that sub-topic was relevant. The user had to
ask "what the fuck are you talking about" repeatedly before it landed, then
explicitly asked to remember this for future sessions.

**How to apply:**
- Hard cap: ~10 words per sentence/bullet. Treat this as a limit to hit,
  not a target to approve of and ignore. If a sentence has more than one
  clause (any "and", "then", "same as", "which", comma-joined clause), it
  is two bullets, no exceptions.
- No lead-in or framing sentence before the bullets, no recap sentence
  after. The response starts at bullet one and ends at the last bullet.
- One fact per bullet. If a bullet states a fact and also justifies it,
  split the justification into its own bullet (or cut it).
- Definitions are one short bullet each, not a paragraph.
- Function names/line numbers are backup evidence only, added after the
  plain explanation, only if asked for or needed to verify a claim.
- A new sub-topic gets its relevance stated inside its own first bullet,
  not a separate setup sentence.
- When in doubt, cut the sentence in half and check both halves still make
  sense alone. If yes, keep them split.
- Concrete bad -> good example from this session:
  - Bad (23 words, 3 clauses): "Clicking 'deploy' first copies the release
    into dev's own ledger/bucket as a new dev release, then deploys it
    normally, same as any dev release."
  - Good: "Deploy click copies the release into dev first." / "Then it
    deploys like any dev release."
- This applies to every response, not just explanations of bugs/design -
  see [[project_data_release_admin_rework]] for the feature this came up
  in.
