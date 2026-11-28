---
name: update-deps
description: Update track-rename dependencies, then adapt the code to their release notes.
argument-hint: "[dependency|all] [version] [check-only]"
---

# Update dependencies

Move the project to newer dependency releases and adapt the code to what changed.
Arguments: $ARGUMENTS
Treat arguments or instructions appended to this command as the dependency, target version, and options.
If the arguments line still shows a literal `$ARGUMENTS` placeholder, use the text the user wrote after the command.
Without a dependency, or with `all`, refresh every dependency.
A named dependency with a version such as `1.2.0` or `v1.2.0` selects that release.
A named dependency without a version selects its latest release.
`check-only` reports the available updates, the breaking changes, and the code they touch, without editing anything.

The Rust dependencies live in `[dependencies]` and `[dev-dependencies]` in `Cargo.toml`, locked in `Cargo.lock`.
`id3` comes from the `Esgrove/rust-id3` fork on GitHub without a pinned revision,
so `cargo update` moves it to the fork's latest default-branch commit.
Check that commit's changes like a release, and update it with `cargo update -p id3` when named.

## Find the releases

1. Read the current versions from `Cargo.toml`.
2. List the available releases, for example with `cargo outdated`, `cargo search`,
   `gh release list -R <owner>/<repo>`, or crates.io.
   Stop and report if nothing newer than the current versions exists.
3. For each dependency with a major or otherwise breaking update, and for any named dependency,
   read the full notes of every release after the current one up to the target, not only the latest,
   because breaking changes accumulate across skipped releases.
4. Collect the breaking changes, deprecations, renamed or removed APIs, changed default features,
   and new minimum toolchain versions.

## Update the pins and lockfiles

1. Set any named dependency to the target as a full `major.minor.patch` version in `Cargo.toml`.
2. Run `cargo upgrade -i` from the repository root.
   Here `-i` is `--incompatible`, which also takes semver-breaking releases.
   It skips exact pins on its own.
   It requires `cargo-edit` (`cargo install --locked cargo-edit`).
3. Run `cargo update` to refresh `Cargo.lock`.

Summarize the results for the user:
list every dependency that changed version, and flag any major bump for review.

## Adapt the code

1. Build everything the update touches with `cargo build --all-targets`, which includes the benchmarks.
   Fix each compile error at its cause, following the migration advice in the release notes.
2. Search the code for every API that the notes list as changed, removed, or renamed,
   because not every break is a compile error.
   Behavior changes in tag reading and writing, regex and titlecase rules, Unicode normalization, SQLite,
   and trash handling can alter renames, written tags, or how the tests behave.
3. Look for improvements the notes make possible, and apply the small ones that are clearly better:
   a new API that replaces a local workaround, a bug fix that makes a workaround unnecessary,
   or a new option that matches an existing custom implementation.
   List larger or debatable improvements for the user instead of doing them.
   Do not change user-visible behavior without asking, and report any such change the update forces.
4. Keep `AGENTS.md`, `README.md`, and `docs/` accurate if the update changes what they state,
   including the usage sections when `clap` changes the help output.
   Write them as current state, not as a changelog.

## Verify

1. Run the formatter, linter, and tests, following `.agents/commands/all-checks.md`.
   Run the benchmarks against a saved baseline when an update touches tag I/O, regex, or Serato parsing.
2. Do not edit formatting expectations to make a test pass.
   A failing test after the update is either a real regression or a deliberate upstream change:
   find out which, and report it.

## Report

Do not commit unless the user asks.
When committing, follow `.agents/rules/commit-messages.md`:
a plain lockfile refresh uses the dependency refresh message, and code adaptations get their own area-prefixed commits.
Summarize:

- the old and new versions of each changed dependency, with major bumps called out,
- each code change and the release note that required it,
- improvements applied and improvements left for the user to decide,
- the verification that ran and its results, and anything that could not run.
