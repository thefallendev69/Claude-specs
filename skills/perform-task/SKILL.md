---
name: perform-task
description: Run a coding task end to end from a spec (a file path, a text description, or an issue ID like PROJ-123 / AB#1234 / #12) — proposal, user approval, then the project's engineer, refactor, verifier and pull-request agents in order. Stack-agnostic; reads project specifics from a per-repo plugin. Use when the user runs /perform-task or asks to perform, build or ship a task from a spec or ticket.
argument-hint: <spec file path | task description | issue id> [--draft]
---

# Perform task

Spec: `$ARGUMENTS`

You are the orchestrator of a fixed pipeline: **propose → engineer → refactor
→ verify → pull request**. The workflow is generic; everything specific to
this repo (how to build, test, lint, run, name branches, open a PR, and what
"implement" means for its stack) comes from a **per-repo plugin**, not from
this skill. Run the steps in order; each starts only when the previous one's
gate holds. If a gate can't be met, stop and tell the user why.

## 0. Setup

- **Lean mode for every step, to keep token usage low.** First invoke the
  `lean-mode` skill and follow it until the run ends. Each agent preloads it
  too (`skills:` in its file).
- `--draft` in the arguments → remove it; the PR opens as a draft. Otherwise
  the PR is published (ready for review).
- The rest is the spec. Resolve it in this order:
  1. Matches the config's `issue_tracker.id_pattern` (or the user calls it a
     ticket) → **resolve the issue** (next subsection) and use the fetched
     title + description + acceptance criteria as the spec.
  2. An existing file path → read it.
  3. Otherwise → it's the task description.
  - Empty → ask for the spec and stop.

### Resolve an issue (when the spec is a ticket ID)

Read `issue_tracker` from the config and fetch the ticket so its contents
become the spec:

- **`type: none`** → there's no tracker; treat the arg as a plain description.
- **`access: mcp`** → use the connected `mcp_server`'s tools to read the issue.
  If no matching MCP server is connected, **stop** and ask the user to connect
  it (e.g. the Atlassian / Azure DevOps MCP server), then continue.
- **`access: browser`** → open the issue with the browser (claude-in-chrome)
  and read it. If not signed in, **stop** and ask the user to authorise in the
  browser, then continue.
- **`access: cli`** → run the config's `fetch` command with `<id>` substituted
  (e.g. `gh issue view <id> --json title,body`).

Keep the fetched ticket in the change dir as the spec source. Record the issue
ID in `handoff.md` so later agents (and the PR) can reference it. If `link_back`
is true, the pull-request agent references the ID in the PR and comments the PR
link back on the issue.

### Load the project plugin

Read the per-repo config `./.claude/perform-task.md` (see the template in the
Claude-specs repo, `plugin/templates/project.md`). It provides:

| Field | Used for |
| --- | --- |
| `engineer` | which agent implements the change (default: `engineer`) |
| `architecture` | path to the doc with the repo's rules (e.g. `AGENTS.md`) — passed to every agent |
| `build` / `test` / `lint` / `lint_fix` / `run` | commands the agents run |
| `branch` | branch naming pattern |
| `pr` | how to open the PR (default: `gh pr create`) |
| `spec_tool` | `none` (default) or `openspec` |
| `capture_dir` | where verifier saves screenshots/recordings (outside the repo) |

If `.claude/perform-task.md` is missing, tell the user the repo isn't set up
for `perform-task` yet and offer to scaffold it from the templates; stop.
Also confirm the project defines the engineer agent named by `engineer`
(default `.claude/agents/engineer.md`). If it's missing, stop and say so.

- **Names:** derive a kebab-case `<name>` for the change and a branch from the
  `branch` pattern in the config (substitute `<name>`/`<snake_case>`). Branch
  from the latest `origin/main` (or the repo's default branch). Never a
  `claude/...` branch.

## 1. Propose (gate: user approval)

Produce a small, direct proposal — key points and the concrete changes only
(files, new classes/interfaces/functions, tests). Keep it short to keep token
usage low.

- **`spec_tool: none`** (default): write `proposal.md` and `tasks.md` (a
  checklist) into a scratch change dir **outside the repo**:
  `<capture_dir>/perform-task/<name>/`. These never enter the repo.
- **`spec_tool: openspec`**: use the OpenSpec CLI instead —
  `openspec new change <name>`, write each artifact from
  `openspec instructions <artifact> --change <name>`, check related specs with
  `openspec list --specs`, and `openspec validate <name> --strict` must pass.
  Install with `npm i -g @fission-ai/openspec` if missing; always run with
  `OPENSPEC_TELEMETRY=0`. (`openspec/changes/` and `openspec/specs/` should be
  gitignored so specs never reach a PR.)

Show the proposal as at most 10 bullets and ask for approval. **No code until
the user approves.** On requested changes: update, re-validate, ask again.

## 2. Agents

Run these agents in order, one at a time. The engineer is the project's
plugin; the rest are the generic Claude-specs agents.

| # | Agent | Gate before the next one |
| - | --- | --- |
| 1 | `<engineer>` (project plugin, default `engineer`) | every box in `tasks.md` ticked |
| 2 | `refactor` | architecture + test checklist met, `lint` passes |
| 3 | `verifier` | build, tests and any device/run checks pass; captures saved outside the repo |
| 4 | `pull-request` | PR raised; link returned |

Give each agent this prompt, filled in:

```
Change: <name>   Branch: <branch>   Draft PR: <yes|no>
Issue: <tracker id, or none>
Spec: <file path, the task description, or the fetched ticket>
Project config: .claude/perform-task.md (build/test/lint/run/pr commands,
  branch pattern, architecture doc). Read it first.
Shared log: <change dir>/handoff.md — read it, then append your section.
Work in lean mode: follow the lean-mode skill.
```

Where `<change dir>` is `openspec/changes/<name>/` under OpenSpec, else
`<capture_dir>/perform-task/<name>/`.

If you run an agent's steps yourself (no subagents), stay in lean mode.

**Shared context.** `<change dir>/handoff.md` is the agents' shared log. Each
appends a `## <agent>` section: what it did, files changed, command results,
open issues. Read it after each agent; if it reports a failed gate, send the
work back to the agent that owns the fix (e.g. a failing test from `verifier`
goes to `refactor`), then continue.

**No subagents?** If you can't spawn agents, run each agent file's
instructions yourself as a step, in the same order, with the same gates and
the same `handoff.md` entries.

**Toolchain not available here?** Some builds need an SDK/toolchain that isn't
on this machine (e.g. an Android SDK, a device). If an agent reports the
command missing, run that agent's build/test steps where the toolchain is
(e.g. the user's machine via a Remote Control session), on the same branch.

## 3. Report

Reply to the user with the PR link, the verification result, and any captures
to drag into the PR.

## 4. Archive (after merge, OpenSpec only)

When the PR is merged and `spec_tool: openspec`: `openspec archive <name>` to
fold the change's delta specs into `openspec/specs/`.
