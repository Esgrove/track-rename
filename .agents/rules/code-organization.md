---
description: Code organization, module boundaries, and file structure for track-rename
trigger: glob
globs: src/**, tests/**, benches/**, *.sh
paths:
  - "src/**"
  - "tests/**"
  - "benches/**"
  - "*.sh"
alwaysApply: false
---

# Code organization

These rules apply to the first-party Rust sources and shell scripts in track-rename.

## Project and module boundaries

- The crate has a shared `track_rename` library (`src/lib.rs`) and three binaries:
  `trackrename` (`src/main.rs`), `trackprint` (`src/bin/trackprint.rs`), and `crateprint` (`src/bin/crateprint.rs`).
- Keep helpers specific to one binary in that binary's modules
  (`src/main.rs` with `config.rs`, `statistics.rs`, and `track_renamer.rs`, or `src/bin/*.rs`).
  Put reusable helpers in the library, exported from `src/lib.rs`, rather than copying them across binaries.
- Keep each concern in its module, as the project structure in `AGENTS.md` lists:
  text normalization in `formatting.rs` and `genre.rs`, tag handling in `tags.rs`,
  terminal output helpers and macros in `output.rs`, persistence in `state.rs`, and Serato parsers in `src/serato/`.
- Benchmarks in `benches/` import the library API and never duplicate library code.

## Rust declaration order and modules

Keep `use` imports at the top of each file or module, never inside functions.
Place platform- or config-gated imports at file scope behind the same `#[cfg]` gate as the code that uses them.
Order items within a Rust file or module as follows:

1. Module-level constants and statics.
2. Structs (public before private).
3. Enums (public before private).
4. Trait implementations and inherent `impl` blocks, in the order their types are defined.
5. Public functions.
6. Private functions.
7. The `#[cfg(test)]` modules.

Within an `impl` block, put constructors and factories first
(`new`, `default`, `from_*`, and builder-style `with_*` methods that return `Self`).
Order the remaining methods by visibility first, then by receiver:

1. Public instance methods.
2. Public associated functions (no `self` receiver).
3. Private instance methods.
4. Private associated functions.

Declaration sorting is subordinate to correctness and lifetime or initialization dependencies.

- Keep visibility as narrow as possible.
  Prefer `pub(crate)` or `pub(super)` when only sibling modules need an item.
- Prefer small structs with descriptive named fields over tuples in struct fields, return types,
  parameters, and collections, unless the tuple is genuinely trivial or immediately obvious
  (such as a `(start, end)` range or a standard `(key, value)` pair).
- Use named constants instead of repeated or unexplained magic literals.
- Avoid shadowing variables in a way that hides meaning. Rename instead of suppressing the warning.

## Errors and lints

- Use `anyhow` with `Result<T>` return types for error handling.
- Do not use plain `unwrap` in production code.
  Use proper error handling, or `.expect()` with a useful message in constants and tests.
- Respect the lints in `Cargo.toml`: Clippy `pedantic` and `nursery` with warnings denied in CI,
  plus restriction lints such as `unwrap_used`, `indexing_slicing`, `string_slice`, and `panic`.
- Give every `#[allow]` or `#[expect]` a `reason = "..."` and prefer `#[expect]` for intentional exceptions.
- Use `clap` derive macros, and give every CLI argument both a short and a long option.
- Use `colored` and the helpers and macros in `src/output.rs`, such as `print_error!`, for terminal output.

## Tests

- Keep unit tests next to the code they exercise, and integration tests in `tests/`.
- Never nest modules inside test modules.
  Every test module is a separate root-level `#[cfg(test)]` module, and none is wrapped in a parent `mod tests`.
- Group related tests into modules of a sensible size, as `AGENTS.md` describes.
- Tests that write tags work on temporary copies of the `tests/files/` fixtures, never the fixtures themselves.

## File size and cohesion

- Keep substantial reusable types in cohesive files within their owning module.
  Small related helper types and enums may remain together without mechanically demanding one type per file.
- Around 1000 lines of non-test code is a signal to inspect whether a file mixes separate concerns,
  not a hard limit or permission for arbitrary splits or tiny single-helper files.
  When splitting, split along the concerns the file has grown into, and give each new file its own module docs.
- Avoid very small files. Fold tiny helpers into the closest topic file in the same module.

## Shell scripts

- Keep scripts in separate files rather than embedding them in configuration files,
  so they can be syntax-highlighted, formatted with `shfmt`, and linted with `shellcheck -x`.
- Source `common.sh` for logging helpers, `print_usage_and_exit`, and `REPO_ROOT`.
  Use `BASH_PLATFORM` (`mac`, `windows`, or `linux`) from `common.sh` for platform checks
  unless there is a clear reason for something else.
- Never define a `main` function in a shell script.
  Parse command-line arguments at the top level, preferably in a dedicated `parse_args` function,
  before running the script's work.
- Give every option defined by a shell script both a short and a long form, and list both in its `USAGE` text.
  Use `-h` / `--help` for help and `-d` / `--dryrun` for dry runs.
- Always pass `--locked` to `cargo install`, including in setup instructions and error messages.
