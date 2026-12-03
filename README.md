# Claude-specs

My reusable Claude Code **skills** and **workflows**, kept generic so they work
across any project. The centrepiece is `perform-task`: a fixed pipeline —
**propose → engineer → refactor → verify → pull request** — where everything
stack-specific is supplied by each repo as a small **plugin**. The engineer
(what "implement" means) is defined per repo; the rest of the pipeline is
shared.

## Layout

```
skills/
  perform-task/     orchestrates the pipeline (stack-agnostic)
  verify/           runs a project's lint/format + tests and fixes findings
  lean-mode/        low-token working style; perform-task and every agent use it
agents/
  refactor.md       reviews & fixes a change before verification
  verifier.md       proves it works (build, tests, run + captures)
  pull-request.md   raises the PR
plugin/
  templates/
    engineer.md     template for a repo's own engineer agent
    project.md      template for a repo's perform-task config
examples/
  android/          worked plugin (Gradle + OpenSpec), from AndroidAiAutomator
```

## Install globally

These are meant to live in `~/.claude/` so every project can use them. Symlink
(so edits here take effect everywhere):

```sh
ln -s "$PWD/skills/perform-task" ~/.claude/skills/perform-task
ln -s "$PWD/skills/verify"       ~/.claude/skills/verify
ln -s "$PWD/skills/lean-mode"    ~/.claude/skills/lean-mode
ln -s "$PWD/agents/refactor.md"     ~/.claude/agents/refactor.md
ln -s "$PWD/agents/verifier.md"     ~/.claude/agents/verifier.md
ln -s "$PWD/agents/pull-request.md" ~/.claude/agents/pull-request.md
```

## Use it in a repo (the plugin)

The global skills/agents carry the *workflow*; each repo supplies the *how*:

1. **Config** — copy `plugin/templates/project.md` to the repo's
   `.claude/perform-task.md` and fill in the build/test/lint/run commands,
   branch pattern, PR mechanism, architecture-doc path and spec tool.
2. **Engineer** — copy `plugin/templates/engineer.md` to the repo's
   `.claude/agents/engineer.md` and write its stack/architecture rules (or
   point at the architecture doc). This is the pluggable part: swap the
   engineer and the same pipeline builds a different kind of project.

Then run `/perform-task <spec file | description> [--draft]` in that repo.

The generic `refactor`, `verifier` and `pull-request` agents read
`.claude/perform-task.md` for the project's commands, so they never need to
hardcode a toolchain.

See `examples/android/` for a complete filled-in plugin.

## Notes

- `spec_tool: openspec` uses the [OpenSpec](https://github.com/fission-ai/openspec)
  CLI for the proposal step; `none` (default) writes a plain proposal/tasks
  checklist in an out-of-repo scratch dir. OpenSpec also installs `openspec-*`
  helper skills into a repo — those are CLI-generated and not vendored here.
