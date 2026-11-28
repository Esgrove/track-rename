---
name: all-checks
description: Run the complete applicable track-rename verification suite, fix issues, and report remaining coverage gaps.
argument-hint: "[check-only] [coverage] [bench] [additional instructions]"
---

# Run all checks

Run the project's checks, not just a plan or a list of commands.
Arguments: $ARGUMENTS
Treat arguments or instructions appended to this command as the requested mode, tiers, and constraints.
If the arguments line still shows a literal `$ARGUMENTS` placeholder, use the text the user wrote after the command.
Default to the whole crate, fixing issues found by the checks and rerunning affected validation.
`check-only` runs non-autofixing checks and reports issues
without editing tracked source, configuration, lockfiles, or test expectations.
Do not use autofixing commands in check-only mode.
State the selected opt-in tiers and mode before starting.

## Preparation

Optional tier flags:

- `coverage`: line coverage with `cargo llvm-cov nextest`.
- `bench`: Criterion benchmarks with `cargo bench`.

Read `AGENTS.md`, `README.md`, `.github/workflows/rust.yml`, the shell scripts,
and `.pre-commit-config.yaml` before running commands.
The current scripts and workflow are authoritative if this checklist becomes stale.

1. Record `git status --short`, the host OS and architecture, and the available toolchain versions
   (`rustc`, `cargo`, `cargo-nextest`, `cargo-llvm-cov`, `ffmpeg`, `prek`).
   Preserve existing work.
   Do not stage, commit, or run destructive Git commands.
   Do not clean build directories unless a check requires it.
   Do not silently install global tools, modify `~/.config/track-rename.toml`, or alter toolchain defaults.
2. Make a checklist of every applicable step below.
   Run independent checks separately so one failure does not hide later checks.
   Do not run competing Cargo builds or benchmarks in the same workspace concurrently.
   Preserve exit codes when capturing logs (use `set -o pipefail` when piping).
3. Use the test targets and the fixtures in `tests/files/` only.
   Never run the binaries against a user's music library, and never let a check rename, retag, convert,
   or trash files outside a temporary copy of the fixtures.
   Unit tests use `test_state.db` in the user data directory, never the real `state.db`.
4. `build.sh` moves release binaries into the repository root, and `install.sh` runs `cargo install`
   and installs shell completions with `completions.sh`.
   Do not run `install.sh` or `completions.sh` as checks.

## Formatting and shared tooling

Run from the repository root:

- **Rust formatting**: `cargo fmt --check` (or `cargo fmt` when fixing).
- **Shell scripts**: `shfmt -d *.sh` (check-only) or `shfmt -w *.sh` (fix), and `shellcheck -x *.sh`,
  using the `.editorconfig` settings.
  Report missing tools as blocked.
- Keep semantic line breaks in touched Markdown, and check `.agents/commands/` and `.agents/rules/` as well.
- Do not use autofixing pre-commit hooks in `check-only` mode.
  In fix mode, run `prek run --all-files` as a final check and review any hook edits before finishing.

## Rust

1. `cargo fmt --check`.
2. `cargo clippy --all-targets --locked -- -Dwarnings`.
   In fix mode, `cargo clippy --fix --allow-dirty --all-targets` may apply fixes first.
   Review every Clippy fix.
3. `cargo build --all-targets --locked`, which also compiles the benchmarks.
4. `cargo test --locked --no-fail-fast`.
5. `cargo doc --no-deps` to catch broken intra-doc links.
6. Run each binary with `-h` (`cargo run --bin <name> -- -h` for `trackrename`, `trackprint`, and `crateprint`)
   and compare the output with the usage sections in `README.md`.

CI builds and tests on macOS and Windows.
Report Windows as not validated when only macOS was checked.

## Coverage (when requested)

Run `cargo llvm-cov nextest` and, for a browsable report, `cargo llvm-cov nextest --html`.
Report the HTML path `target/llvm-cov/html/` without opening a browser.
Report a missing `cargo-llvm-cov` or `cargo-nextest` as blocked.

## Benchmarks (when requested)

Run `cargo bench` for the `formatting`, `io`, and `serato` targets,
or `cargo bench -- --quick` for a faster pass.
Use `--save-baseline` and `--baseline` to compare against a previous run when verifying a performance change.
Report the measured changes and their noise, and do not claim improvements within the noise.

## Completion and reporting

Wait for every started check and record its exit status.
Keep passing, failing, blocked, skipped, and diagnostic-only outcomes distinct,
including exact commands and working directories.
Report a check that could not run because of a missing tool, service, or platform as blocked, not passed.
Do not claim validation for another OS or architecture than the one actually checked.

Unless `check-only` was requested, diagnose and fix issues found by the checks with minimal scoped changes.
Use applicable formatters where appropriate, and inspect every autofix carefully.
Rerun failed checks and validation affected by the changes until they pass or a concrete blocker remains.
In `check-only` mode, report findings and suggested fixes without applying them.
Never weaken tests, lints, expectations, or formatting rules to obtain a pass.

Finish with a concise summary of failures first, diagnostic, coverage, and benchmark artifact paths,
validation gaps, the host OS and architecture actually checked,
any generated artifacts that were regenerated or replaced,
and a final `git status --short` comparison identifying any unexpected modifications.
