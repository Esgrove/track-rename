# Agent instructions

## Project Overview

CLI tool for formatting and renaming audio files (MP3, AIF/AIFF).
Formats artist and title ID3 tags using extensive text-normalization rules,
and renames filenames to match the formatted tags.
Falls back to parsing artist and title from the filename when tag data is missing.

### Binaries

- **`trackrename`** — Main binary. Formats tags, renames files, optionally converts failed files via ffmpeg.
- **`trackprint`** — Prints ID3 tag data (including Serato tags) for audio files.
- **`crateprint`** — Reads and prints Serato `.crate` files.

## Planning

When Plan Mode is active or when creating or adjusting an implementation plan,
read and follow `.agents/skills/plan-workflow/SKILL.md`.

## Agent Commands and Rules

Reusable command prompts live in [`.agents/commands/`](.agents/commands/)
and scoped rules live in [`.agents/rules/`](.agents/rules/).
`.claude/commands`, `.cursor/commands`, and `.opencode/commands` link to `.agents/commands/`.
Each `.agents/skills/<name>/SKILL.md` links to `.agents/commands/<name>.md`,
so agents that discover slash commands as skills can use them.
`.claude/rules` links to `.agents/rules/`,
the `.mdc` files in `.cursor/rules/` link to its files because Cursor reads only `.mdc` rules there,
and `opencode.json` loads them as opencode instructions.
`CLAUDE.md` is a symlink to `AGENTS.md`.
Edit only the canonical files in `.agents/` and `AGENTS.md`.

- `/all-checks [check-only] [coverage] [bench]` runs the applicable verification suite
  and fixes found issues by default. Add `check-only` to report without applying fixes.
- `/code-review [changes|base=<ref>] [focus]` reviews current project code without editing.
- `/guidelines-review [changes|path] [check-only]` applies small,
  behavior-preserving organization and style fixes.
- `/plan-workflow [goal or plan to adjust]` creates or adjusts an implementation plan.
  The plan includes commit, test, guideline, and verification steps.
- `/update-deps [dependency|all] [version] [check-only]` updates dependencies
  and adapts the code to their release notes.
- `/commit` splits completed work into logical commits using
  [`.agents/rules/commit-messages.md`](.agents/rules/commit-messages.md).

## Build and Test Commands

After making code changes, always run:

```shell
cargo clippy --fix --allow-dirty --all-targets
cargo fmt
cargo test
```

Hooks in `.pre-commit-config.yaml` run with `prek` (`prek run --all-files`).
They run the generic file checks, `cargo fmt`, `cargo clippy`,
and `shfmt` and `shellcheck -x` for shell scripts.

### Other commands

```shell
# Build all binaries
cargo build

# Build a specific binary
cargo build --bin <name>

# Run a specific binary
cargo run --bin <name> -- [args]

# Format code
cargo fmt

# Run tests
cargo test

# Run tests with coverage report (text output)
cargo llvm-cov nextest

# Run all benchmarks (Criterion, release profile)
cargo bench

# Run one benchmark target, optionally filtered by name
cargo bench --bench formatting -- format_tags

# Save a baseline and compare later changes against it
cargo bench -- --save-baseline before
cargo bench -- --baseline before
```

## Project Structure

```
src/
├── main.rs              # CLI entry point for trackrename (clap args + run)
├── lib.rs               # Library root, re-exports all public modules
├── completion.rs        # Shell completion script generation
├── config.rs            # Config struct merging CLI flags with user config file
├── file_format.rs       # FileFormat enum (Mp3 / Aif)
├── formatting.rs        # Text normalization for artist, title, and filename strings
├── genre.rs             # Genre normalization with lookup tables and regex
├── output.rs            # Colored terminal output functions and macros (print_error!, etc.)
├── state.rs             # SQLite persistence for tracking processed files
├── statistics.rs        # Statistics counters for processed/renamed/failed tracks
├── tags.rs              # TrackTags struct, ID3 tag reading/repair, print_tag_data
├── track.rs             # Track struct representing a single audio file
├── track_renamer.rs     # TrackRenamer orchestrator (gather files, process, rename)
├── utils.rs             # Helpers: file collection, path utilities, confirm, normalize_str
├── bin/
│   ├── trackprint.rs    # CLI binary for printing audio file tag data
│   └── crateprint.rs    # CLI binary for reading Serato .crate files
└── serato/
    ├── mod.rs           # SeratoData aggregate and SeratoTag enum, GEOB frame parsing
    ├── analysis.rs      # Serato Analysis tag parser
    ├── autotags.rs      # Serato Autotags parser (BPM, gain)
    ├── beatgrid.rs      # Serato BeatGrid tag parser
    ├── markers.rs       # Serato Markers2 tag parser (cues, loops, color, BPM lock)
    ├── overview.rs      # Serato Overview tag parser (waveform display)
    └── serato_crate.rs  # Serato .crate file reader/writer (UTF-16BE TLV format)
tests/
├── test_formatting.rs   # Rust integration tests for text formatting
├── test_tag_read_write.rs # Tag read/write roundtrip tests for every fixture and format
├── test_tag_roundtrip.rs# Rust integration tests for tag read/write
├── files/               # Test audio files
benches/
├── formatting.rs        # Criterion benchmarks for tag, album, genre and filename formatting
├── io.rs                # Tag read/write, file collection, state database and read+format pipeline
├── serato.rs            # Serato tag parsing and crate file encoding
track-rename.toml        # Example user config (placed at ~/.config/track-rename.toml)
```

## Code Organization

Organize Rust source files in this order:

1. Module-level constants and statics
2. Structs (public before private)
3. Enums (public before private)
4. Trait implementations and impl blocks (in the order the types are defined)
5. Public functions
6. Private functions
7. Root-level test modules

Within implementation blocks:

- Methods creating a new instance of `Self` come first,
  `new` always first when there is one, then `default`,
  and similar methods such as `from_*` and builder-style `with_*` after that
- Then order by visibility first, then by receiver:
  public instance methods, public associated functions,
  private instance methods, and private associated functions

### Module size and boundaries

- Review a source file when its non-test code exceeds roughly 1000 lines.
  This is a signal to look for separate concerns, not a hard limit.
  Long test sections or one tightly coupled implementation do not require splitting.
- Split along independent concerns when doing so makes ownership clearer.
  Give each new Rust file module-level `//!` documentation describing its purpose.
- Keep helpers specific to one binary in that binary's modules
  (`src/main.rs` with `config.rs`, `statistics.rs` and `track_renamer.rs`, or `src/bin/*.rs`).
  Put reusable helpers in the shared `track_rename` library (modules exported from `src/lib.rs`)
  rather than copying them across binaries.
- Use the narrowest practical visibility.
  Prefer `pub(crate)` or `pub(super)` when only sibling modules need an item.
- Keep test modules at the root of their source module and avoid nesting test modules.

## Code Style and Conventions

- Uses Rust 2024 edition
- Clippy is configured with pedantic and nursery lints enabled
- Do not use plain unwrap. Use proper error handling or `.expect()` in constants and test cases.
- Use `anyhow` for error handling with `Result<T>` return types
- Use `clap` with derive macros for CLI argument parsing
- Use `colored` crate for terminal output coloring
- Common output helpers and macros like `print_error!` and `print_yellow!` are defined in `src/output.rs`
- Use descriptive variable and function names. No single character variables.
- Prefer full names over abbreviations. For example: `directories` instead of `dirs`.
- Create docstrings for structs and functions.
- Avoid trailing comments.
- All `use` imports must be at the top of the file. Never import inside functions.

## Testing

- **NEVER use nested modules inside test modules** - all test modules must be separate root-level `#[cfg(test)]` modules
- Do NOT wrap test modules in a single parent `mod tests` module
- Group related tests sensibly — avoid one-test modules, but also avoid 1000+ line mega-modules
- For files with only a few tests, a single test module is fine even if the tests cover different functions
- For files with many tests, group by logical area (e.g. `test_insert`, `test_clean`, `test_queries`)
  rather than one module per function or scenario
- Each module should ideally have at least 3–5 tests; merge smaller modules into a nearby related one

### Test module structure example

```rust
// Small file: single module is fine
#[cfg(test)]
mod test_file_format {
    use super::*;

    #[test]
    fn parses_mp3() { ... }

    #[test]
    fn parses_aif() { ... }

    #[test]
    fn display_format() { ... }
}

// Larger file: group by logical area
#[cfg(test)]
mod test_insert {
    use super::*;

    #[test]
    fn roundtrip() { ... }

    #[test]
    fn returns_false_for_new() { ... }

    #[test]
    fn boundary_values() { ... }
}

#[cfg(test)]
mod test_clean {
    use super::*;

    #[test]
    fn removes_wrong_version() { ... }

    #[test]
    fn retains_valid_entries() { ... }
}
```

## Git Commands

**NEVER run destructive git commands** including but not limited to:

- `git checkout -- <file>` (discards working directory changes)
- `git restore --staged <file>` (unstages changes)
- `git restore <file>` (discards changes)
- `git reset --hard`
- `git clean`
- `git stash drop`

These commands can permanently destroy uncommitted work.
If you need to undo changes, ask the user to do it manually.

## Updating CLI Usage

After changing CLI arguments, flags, or subcommands in any binary (`trackrename`, `trackprint`, `crateprint`):

1. Run the binary with `-h` to get the short help output: `cargo run --bin <name> -- -h`
2. Update the corresponding `README.md` usage sections with the new output
3. Also update subcommand help sections by running `cargo run --bin <name> -- <subcommand> -h`

Use the short help flag (`-h`), not the long help flag (`--help`).
Replace the `.exe` suffix with the plain binary name in the pasted output.

## Configuration

User configuration is read from `~/.config/track-rename.toml`.
See `track-rename.toml` in the repo root for an example.
Remember to update the example config file when adding new config options.
