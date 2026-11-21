---
name: auto-correct
description: Use when Dylint lints or lint libraries have been upgraded with `cargo dylint upgrade` and may have broken Rust or Clippy API uses.
metadata:
  version: "0.1.0"
  license: "MIT OR Apache-2.0"
  compatibility:
    requires:
      - shell access
      - cargo and git
---

# Correct lints after upgrading

## Overview

Repair upgrade-related Rust and Clippy API uses using diagnostics, upstream history, and tests. A successful upgrade command does not establish that the lints build.

## Scope

Confirm the checkout with `git rev-parse --show-toplevel` and `git status -sb`. Locate the upgrade in the working tree or branch history. Resolve any mismatch with the paths and toolchains in the supplied diagnostics before editing or reporting success.

- **Named lint:** check that lint.
- **Named library:** check all its lints.
- **No name:** check every lint recursively under the current directory, including nested workspaces. A failure in one library does not narrow the scope.

Inventory manifests, lint declarations, and Dylint metadata. Root `cargo metadata` can miss nested workspaces. Preserve existing edits and the upgraded toolchain.

## Quick reference and common mistakes

| Observation or shortcut               | Action                                                                                                                                               |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Upgrade succeeds or root check passes | Check nested workspaces; run lint/UI tests and configured CI lint checks, including `cargo clippy`; confirm tests ran and inspect warnings.          |
| Clippy fixture or dependency fails    | Find a later fix; change the selected `clippy_utils` revision only if it uses the intended nightly and passes the affected test; explain the choice. |
| UI snapshot differs                   | Compare warning counts, messages, and primary and note spans; identify upstream versus lint cause before updating.                                   |

## Diagnose

Inspect each workspace's manifests, toolchain, and upgrade diff. Record both the nightly and the `clippy_utils` revision before and after the upgrade, including `[workspace.dependencies]`. If the old nightly is unavailable, broaden the history search using diagnostics.

If `DYLINT_CLIPPY_REPO` is set, verify that the driver can reach the upgraded nightly's Clippy revision from the clone's HEAD. A dangling commit is insufficient. For duplicate symbol panics, rerun with a fresh temporary `DYLINT_HOME` to isolate the cached driver. If the checkout is stale, point `DYLINT_CLIPPY_REPO` at a separate matching checkout and rebuild with another fresh `DYLINT_HOME`. Preserve the original clone and cache.

Run `cargo check --message-format=json` for every lint, grouping by workspace when useful, and compile test targets (`cargo test --no-run -p <package>`). Check exit statuses, Cargo manifest warnings, primary and secondary spans, and related notes. Even failures without usable spans count; continue across lints.

## Find and apply migrations

Search Clippy commits between old and upgraded `clippy_utils` revisions; if the old revision is unknown, search from the upgraded revision through the old nightly's date. Use explicit midnight and timezone (`--since='2026-08-20 00:00:00 +0000'`); bare dates may omit same-day commits. Narrow with `git log -S` or `-G`; inspect candidates, parents, and uses at the upgraded revision. Read an existing clone without moving its checkout, or use a temporary clone.

If Clippy history is insufficient, inspect Rust source and commit history for the target toolchain, plus open and closed issues and PRs in `rust-lang/rust` and `rust-lang/rust-clippy`. Confirm proposed migrations apply to the upgraded toolchain.

### Newly triggered warnings

Identify whether the toolchain's bundled Clippy or the project's pinned Clippy emitted the warning. Compare the original input on both toolchains when available. If the lint implementation is unchanged, trace macro expansion, attribute handling, and diagnostic spans. Keep reductions that reproduce the difference. For example, preserve repeated `#[test]` text in macro documentation when testing span ambiguity. A single occurrence can warn on both versions without explaining the new warning.

### API changes

Make small edits backed by evidence and pre-upgrade comparison. Preserve diagnostics; check surrounding types, imports, signatures, and call sites. For structural HIR changes, inspect lowering and visitor behavior and preserve cases and spans unless the API necessitates change. Extract old logic verbatim first when that clarifies adaptation. Resolve conflicting migrations with further evidence, not symbol matches.

For example, `inconsistent_qualification` encountered a change from `ItemKind::Use(path, kind)` to `ItemKind::Use(tree)` with `UseKind::Nested`. Extracting its old matching logic into `match_use_tree` made adaptation reviewable; recursive matching then carried prefixes into grouped imports. A UI case with `use std::env::{split_paths, var};` checked that the warning remained and its note pointed to the matching `split_paths` leaf.

When API terminology changes, audit affected names and comments. Fix new mismatches with the migration; keep preexisting cleanup separate. After each coherent edit, rerun the check and test-target compilation. Mark a lint unresolved only after applicable Clippy, Rust, and discussion leads are exhausted; continue with other lints.

### Cargo flag overrides

Before adding feature attributes across crates, inspect effective rustc arguments with `cargo build -vv` and reproduce the failing test's overrides. If a test sets `RUSTFLAGS`, it replaces configured flags. When a test needs to extend shared flags, follow these steps.

1. Put the shared array in `[build]` under `rustflags`. Matching target rustflags take precedence and can hide this array.
2. Replace the test's `RUSTFLAGS` with `CARGO_BUILD_RUSTFLAGS`. Check for an inherited `CARGO_ENCODED_RUSTFLAGS` or `RUSTFLAGS` override.
3. Verify both sets of flags reach rustc. Check helper crates and build scripts for unused features with warnings denied.

## Verify and report

Run affected lint and UI tests and the configured CI lint checks. In the Dylint repository, check the affected configurations and packaged template.

- After example Cargo config changes: `cargo test -p dylint_examples --lib examples_have_equivalent_cargo_configs`.
- After template changes: `cargo test -p dylint_internal --all-features --lib check_template_tar`.

Check formatting and the final diff. If commits are requested, group fixes by API or warning, separating verbatim extraction and preexisting cleanup.

Include these details in the report.

- **Coverage:** checkout, toolchain, and every lint checked.
- **Changes:** repairs and supporting upstream commits or discussions.
- **Verification:** commands, outcomes, and remaining errors. Separate unrelated failures. Distinguish passing tests, build-only checks, and suites blocked before assertions. If a filter selects zero tests, correct it and rerun.
