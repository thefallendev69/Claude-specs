# perform-task plugin contract

`perform-task` (and the `refactor` / `verifier` / `pull-request` agents) are
stack-agnostic. A repo opts in by providing two files under its own `.claude/`:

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
`lint_fix`, `run`, `pr` and `spec_tool` have sensible defaults.

## Shared log

All agents append to `handoff.md` in the change dir (`openspec/changes/<name>/`
under OpenSpec, else `<capture_dir>/perform-task/<name>/`). The orchestrator
reads it after each agent and routes a failed gate back to the owning agent.
