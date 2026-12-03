<!--
  perform-task plugin config.  Copy to `<your-repo>/.claude/perform-task.md`
  and fill in the values for this repo.  The generic Claude-specs skills and
  agents (perform-task, verify, refactor, verifier, pull-request) read this
  file to learn how to build, test, lint, run, branch and open a PR here — so
  one workflow works on any stack.  Keep values as literal shell commands.
-->

# perform-task config

## Engineer

- **engineer:** `engineer`
  <!-- The project's engineer agent (what "implement" means here). Lives at
       .claude/agents/<engineer>.md. Scaffold from plugin/templates/engineer.md. -->
- **architecture:** `AGENTS.md`
  <!-- Path to the doc holding this repo's module/boundary/convention/test
       rules. Passed to the engineer, refactor and verifier agents. -->

## Commands

- **build:** `# e.g. ./gradlew assembleDebug   |   npm run build   |   go build ./...`
- **test:** `# e.g. ./gradlew test             |   npm test        |   pytest`
- **lint:** `# e.g. ./gradlew lintKotlin --continue | npm run lint | ruff check . && black --check .`
- **lint_fix:** `# e.g. ./gradlew ktlintFormat |   npm run lint:fix | ruff check --fix . && black .`  (optional)
- **run:** `# e.g. install+launch the app, or `npm run dev` / `go run .`  (optional; verifier uses it)`

## Workflow

- **branch:** `<user>/<snake_case>`
  <!-- Branch naming pattern. `<name>` = kebab change name, `<snake_case>` =
       underscored. Branch from the default branch; never a claude/... branch. -->
- **pr:** `gh pr create --title "<title>" --body-file <summary.md> --base main`
  <!-- Default is `gh pr create`. Override with the repo's own PR mechanism
       (e.g. a build-system task) if it has one. `--draft` is added for drafts. -->
- **spec_tool:** `none`
  <!-- `none` = proposal is a plain proposal.md/tasks.md in capture_dir.
       `openspec` = use the OpenSpec CLI (openspec/ must be gitignored). -->
- **capture_dir:** `~/claude-specs-artifacts/<repo-name>`
  <!-- Where the verifier saves screenshots/recordings and where scratch
       specs/handoff.md live. Must be OUTSIDE the repo; never committed. -->
