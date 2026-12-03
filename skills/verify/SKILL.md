---
name: verify
description: Run a project's lint/format and test checks, fix what they report, and confirm the build still passes. Reads the commands from the per-repo plugin so it works on any stack. Use when asked to verify, check or fix lint, style, formatting or static-analysis findings, and before opening a PR.
---

# Verify (lint + tests)

This skill runs the project's own checks — it never re-implements them, so the
build stays the source of truth. It reads the commands from the per-repo
plugin at `./.claude/perform-task.md` (template: `plugin/templates/project.md`
in the Claude-specs repo):

| Field | Meaning |
| --- | --- |
| `lint` | the check command (linter + formatter + static analysis) |
| `lint_fix` | the auto-fix command, if the toolchain has one |
| `test` | the test command |
| `build` | the build/compile command |

If `.claude/perform-task.md` is missing, ask the user for the lint/test/build
commands (or fall back to obvious ones for the stack: `eslint`+`prettier` /
`ruff`+`pytest` / `golangci-lint`+`go test` / `./gradlew lint test`, etc.) and
offer to record them in the config.

## Where to run

If a command needs a toolchain/SDK that isn't on this machine (e.g. an Android
SDK, a specific runtime), and it fails with a "not found"/"SDK location not
found"/unresolvable-plugin error, run the steps on the machine that has it
(e.g. the user's machine via a Remote Control session), on the same branch.

## Steps

1. **Check.** Run `lint` (add the toolchain's "report every module/file, don't
   stop at the first failure" flag when it has one). If it passes, skip to 5.
2. **Auto-fix.** If `lint_fix` is set, run it, then repeat step 1. Most
   formatters fix their own findings (indentation, imports, spacing, ordering).
3. **Read what's left.** Open the tool's report output; each finding has a
   file, line, rule id and message.
4. **Fix by hand** — the smallest change that satisfies the rule and keeps
   behaviour. Re-run step 1 until it passes.

   Do **not**, without asking the user first:
   - add inline suppressions (`@Suppress`, `// eslint-disable`, `# noqa`, …)
   - add or update a baseline/ignore file
   - change the lint/format/analysis config

   If a finding looks like a false positive or a rule that doesn't fit the
   project, stop and ask, quoting the rule id, file:line and why.
5. **Confirm nothing broke.** Run `build` and `test`. Lint fixes can change
   code, so these must pass too.

## Report

Reply with:
- Result: `lint` pass/fail and `build`/`test` pass/fail.
- Fixed: count per tool, then each file with the rule ids fixed (say which
  were auto-formatted).
- Left over: anything not fixed, with the reason and what you need from the user.
- The tail of the final `lint` output as evidence.
