<!-- Worked example: the perform-task plugin config for AndroidAiAutomator.
     Copy to that repo's .claude/perform-task.md. Shows how the generic
     workflow maps onto a Gradle + OpenSpec Android project. -->

# perform-task config

## Engineer

- **engineer:** `engineer`          <!-- examples/android/engineer.md -->
- **architecture:** `AGENTS.md`

## Commands

- **build:** `./gradlew assembleDebug`
- **test:** `./gradlew assembleDebug test`
- **lint:** `./gradlew -p build-system lint`        <!-- module boundaries + ktlint + detekt -->
- **lint_fix:** `./gradlew ktlintFormat`
- **run:** `./gradlew installDebug`                 <!-- then launch on a device/emulator -->

## Workflow

- **branch:** `thefallendev69/<snake_case>`
- **pr:** `./gradlew -p build-system raisePullRequest -PprTitle="<title>" -PprSummary=<summary.md> -PprVerificationNotes=<verification.md> -PprAttachments=<capture paths> -PprReady=true`
  <!-- drop -PprReady=true for a draft; drop any option with nothing to pass -->
- **spec_tool:** `openspec`                          <!-- OPENSPEC_TELEMETRY=0; openspec/ is gitignored -->
- **capture_dir:** `~/claude-specs-artifacts/AndroidAiAutomator`
