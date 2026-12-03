# perform-task plugin contract

`perform-task` (and the `refactor` / `verifier` / `pull-request` agents) are
stack-agnostic. Run `/spec-init` in a repo to scaffold the files below from the
templates and fill them in; or create them by hand. A repo opts in with these
files under its own `.claude/`:

| File | Role | Template |
| --- | --- | --- |
| `.claude/perform-task.md` | config: commands, branch, PR, architecture doc, spec tool | `templates/project.md` |
| `.claude/agents/engineer.md` | the repo's engineer agent — what "implement" means here | `templates/engineer.md` |

## How the pieces read the contract

- **perform-task** loads `.claude/perform-task.md`, derives the change name and
  branch, runs the proposal step (plain or OpenSpec per `spec_tool`), then runs
  the `engineer` agent named in the config, followed by `refactor`, `verifier`
  and `pull-request`. Each gate must hold before the next step.
- **engineer** is the plugin: the only agent that is project-defined. Swap it
  and the same pipeline produces a different kind of project.
- **refactor / verifier / pull-request** are generic. They read the same
  config for `build` / `test` / `lint` / `lint_fix` / `run` / `branch` / `pr`
  and the `architecture` doc, so they check and ship without knowing the stack.

## Fields

See `templates/project.md` for the full annotated list. Minimum to fill in:
`engineer`, `architecture`, `build`, `test`, `lint`, `branch`, `capture_dir`.
`lint_fix`, `run`, `pr`, `spec_tool` and the whole `issue_tracker` block have
sensible defaults (tracker defaults to `none`).

## Issue tracker

The optional `issue_tracker` block lets `perform-task` take a ticket ID
(`PROJ-123`, `AB#1234`, `#12`) as the spec. The agent reaches the tracker via a
connected **MCP server**, **browser sign-in**, or a **CLI** (`access:`). If
access isn't ready at run time, the workflow stops and asks the user to connect
the MCP server or authorise in the browser — nothing is hardcoded. The
pull-request agent links the PR back to the ticket when `link_back` is true.

## Shared log

All agents append to `handoff.md` in the change dir (`openspec/changes/<name>/`
under OpenSpec, else `<capture_dir>/perform-task/<name>/`). The orchestrator
reads it after each agent and routes a failed gate back to the owning agent.
