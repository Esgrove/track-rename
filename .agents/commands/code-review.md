---
name: code-review
description: Review track-rename correctness, safety, architecture, and tests.
argument-hint: "[changes|base=<ref>] [path] [focus]"
---

# Review the project

Perform an evidence-based code review.
Do not modify code unless the user explicitly requests fixes.
Arguments: $ARGUMENTS
Treat arguments or instructions appended to this command as review target and focus.
If the arguments line still shows a literal `$ARGUMENTS` placeholder, use the text the user wrote after the command.

## Select target

Default to reviewing the current first-party code across the whole crate, not just the latest diff.
Do not infer a narrower scope from an open file, current directory, or recent conversation about one area.
Read callers, consumers, and tests as needed to establish behavior.
Exclude build outputs in `target/` and the binary audio fixtures in `tests/files/` from routine review.
Review `Cargo.toml`, including the `id3` git dependency, and the CI workflow when relevant.

An explicit file or directory narrows the review.
`changes` selects staged, unstaged, and non-ignored untracked changes relative to `HEAD`.
`base=<ref>` selects branch changes from the merge base of that ref and `HEAD`, plus local changes.
Resolve the named ref without changing branches or fetching unless permitted.
If an explicitly requested ref is missing, ask rather than guessing a different comparison.
For either diff mode, read the full affected functions and callers and report issues introduced by the selected changes.
A clean diff is an empty change review, not permission to silently switch to a whole-project audit.
Do not interpolate arbitrary command arguments into shell commands.

## Load project guidance

1. Read `AGENTS.md` and `README.md`, and record `git status --short`.
2. Read the applicable `.agents/rules/` files (`code-organization.md`, `comments.md`),
   and `docs/` when reviewing Serato parsing or tag library choices.
3. When a skill exists for a framework or domain in the selected code, load it before judging that code.

Use repository instructions as the authority, not personal style preferences.
A focused style-and-organization cleanup belongs in `.agents/commands/guidelines-review.md`.
Do not invoke specialized Bugbot or security-review agents unless the user explicitly requests that kind of review.

## Review workflow

1. State the interpreted target and any requested focus before investigating.
   Map the modules and their tests so a default whole-project review does not become a diff-only review.
2. Inspect implementation, call sites, ownership, invariants, error paths, and the tests that establish the contract.
   Prioritize risky boundaries over mechanically reading repetitive code such as normalization tables.
3. Where useful, split independent modules among read-only reviewers with explicit scope and shared contracts.
   Reconcile findings centrally.
   Do not duplicate reports or let reviewers edit the working tree.
4. Validate each candidate finding against the actual API, platform behavior, and existing tests.
   Look for a concrete triggering input or sequence, then trace it to an observable failure.
   Run a focused existing test or a safe scratch reproduction on copied fixtures where practical.
   Distinguish confirmed defects from hypotheses.
   Drop speculative findings instead of padding the report.
5. Run only checks needed to substantiate findings, using non-autofixing modes and the test targets.
   Read `.agents/commands/all-checks.md` for verification commands, but do not run the complete suite by default.
   Missing tools or unavailable platform coverage must be reported as limits, not converted into code defects.

### Project-specific checklist

- **Filesystem safety**: renames that overwrite or collide, case-only renames on case-insensitive filesystems,
  `--overwrite`, `--print` dry runs that must not modify anything, confirmation prompts and `--force`,
  trash versus delete, and staging tag writes before replacing audio.
- **Tag reading and writing**: ID3v2 versions, AIFF and FLAC containers, preserving unrelated frames
  and Serato data, partial failures, and skipping renames when tag updates fail or are declined.
- **Text normalization**: idempotent formatting, Unicode normalization, titlecase and regex edge cases,
  feat and remix handling, filename-safe characters, and fallbacks when tags are missing.
- **Serato parsing**: bounds checks on untrusted binary data, base64 and GEOB framing, UTF-16BE `.crate` encoding,
  and round trips that do not corrupt the file.
- **State database**: skip logic tied to version and modification time, path normalization,
  schema changes, and tests never touching the real `state.db`.
- **CLI and config**: argument handling, exit codes, `~/.config/track-rename.toml` merging,
  `README.md` usage staying in sync, and ffmpeg conversion when ffmpeg is missing.
- **Errors and panics**: no plain `unwrap`, indexing, string slicing, or `panic!` in production code,
  and no silently ignored `Result` values.
- **Concurrency**: `rayon` parallel processing with shared counters, output ordering, and duplicate tracking.
- **Architecture and guideline violations**:
  report violations when they create a concrete maintenance, safety, or dependency problem.
  Keep cosmetic preferences and broad speculative refactors out of the defect list.

## Report

Put actionable findings first, ordered by severity.
For each finding, give a concise title, repository-relative file and precise line range,
the triggering conditions, the observable consequence, and the evidence or reproduction.
Use priorities consistently: P0 for a release-blocking critical failure, P1 for a high-impact defect,
P2 for a normal defect, and P3 for a low-impact actionable issue.
Do not assign a high priority without explaining the impact and reach.

Then summarize the areas inspected, checks actually run, and remaining coverage gaps or open questions.
If there are no confirmed findings, say so explicitly and still state the review limits.
Do not imply the crate is bug-free, every platform was tested, or the whole crate was reviewed
when only a subset was inspected.
Verify that the review left existing work unchanged.
