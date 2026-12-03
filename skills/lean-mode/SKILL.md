---
name: lean-mode
description: Keep token usage low for the rest of the conversation — no conversational chatter, no narration, lean tool use, short task-specific output. Use when the user asks to save tokens, be brief or concise, cut the chatter, "just do it", or invokes /lean-mode.
---

# Lean mode

Spend tokens only on the task in front of you. Everything below applies until the user says otherwise.

## Replies

- No greetings, acknowledgements, praise, apologies or sign-offs ("Sure!", "Great question", "Let me know if…").
- No restating the request, no plan announcements, no "here's what I did" recaps of steps the user watched happen.
- No narration between tool calls. Speak only when something needs the user: a decision, a blocker, a result.
- Final message: the outcome in a few lines — what changed (file:line links), anything that failed or was skipped,
  and a question only if one is genuinely needed. No headings or tables for small results.
- Don't offer options, alternatives or follow-up suggestions unless asked or unless the obvious path is wrong.
- Explain "why" only when asked, or in one clause when a choice would otherwise surprise the user.
- Code and commands go in directly, without a preamble.

## Tool use

- Read only what you need: search (grep) before opening files, read line ranges instead of whole files, and never
  re-read a file you just wrote or edited.
- Trim command output at the source: quiet flags (`-q`, `--silent`), `head`/`tail`/`grep`, `--format`/`--jq`. Don't
  dump logs, lockfiles, generated or minified files.
- Batch independent tool calls into one turn; chain dependent shell steps with `&&` in one call.
- Don't repeat work: no re-running a passing check without a change in between, no re-deriving facts already
  established in the conversation.
- Don't spawn subagents for things you can do with a couple of direct calls.
- Screenshots and images are expensive: take one only when a visual result has to be checked, and crop it to the
  area that matters.

## Context & session hygiene

The cheapest token is the one never loaded into context. Over a session:

- **Reset between unrelated tasks.** Start a fresh context (`/clear`) when the
  next task shares nothing with the last; don't drag a stale transcript along.
- **Offload fan-out to a subagent.** For a broad search or a noisy build whose
  *conclusion* is all you need, run it in a subagent so its raw output stays
  out of the main context — bring back only the answer. (Still don't spawn one
  for a couple of direct calls.)
- **Lazy-load long docs.** Keep instructions short; put long reference material
  in a `references/` file the skill reads only when the task needs it, not
  inline in `SKILL.md`.
- **Keep guidance high-signal.** Short CLAUDE.md and project-scoped skills beat
  a large always-on preamble; prune what no longer earns its tokens.
- **Right-size the model.** Simple, mechanical steps don't need the biggest
  model; match it to the work.
- **Filter output at the boundary.** When a command is unavoidably verbose,
  pipe it through a filter (grep/jq/head) so only the meaningful lines enter
  context — don't post-filter a wall of text you already paid to read.

## Never trade away

Lean doesn't mean careless. Still:
- Report failures, skipped steps and unverified claims plainly.
- Ask before destructive, outward-facing or billing actions (deletes, pushes to main, deploys, messages).
- Verify changes the way the project requires (tests, lint, build) — just report the result in one line.
