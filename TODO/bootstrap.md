Owner scope ruling and conditional workspace bootstrap for podrun.

# T-001: Obtain owner ruling defining podrun scope and relation to podvm, podrunner and podswarm

**Source:** Repository skeleton (2026-12-01)
**Category:** docs
**Milestone:** M0
**Priority:** P1
**Effort:** S
**Status:** blocked

## Problem

`PodUtils/podrun` is reserved with no scope specification or GitHub issues. Its boundary with `PodUtils/podvm`, `PodUtils/podrunner` and `PodUtils/podswarm` must be defined by the owner before design or implementation starts.

## Premise

`PodUtils/podrun` has 0 GitHub issues and no source code as of 2026-12-01. Execution sibling repositories `podvm`, `podrunner` and `podswarm` already exist under `PodUtils`.

## Approach

Wait for the owner's ruling on `Q1` in `TODO/PROGRESS.md`. Record the ruling in `docs/decisions.md`, write the M0 design entries, and unblock `T-002` (or retire the reservation if ruled).

## Prove

```sh
pod-todo check --root .
```

## Blocker

Owner ruling on `Q1` (`TODO/PROGRESS.md`): define the scope of `podrun` and its relation to `podvm`, `podrunner` and `podswarm`.

# T-002: Bootstrap Rust workspace, CI, podrun-todo, pod-manual, installer and publish.yml (after Q1)

**Source:** Repository skeleton (2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P2
**Effort:** M
**Status:** blocked

## Problem

Once `Q1` defines `podrun` scope and approves code, bootstrap the Rust edition 2024 workspace, `podrun-todo`, `pod-manual`, static musl CI, POSIX installer and `publish.yml` (`crates-io = false`).

## Premise

Depends on `T-001` and owner ruling `Q1`. No workspace exists as of 2026-12-01.

## Approach

Create the Cargo workspace matching `PodUtils/podcrates` (`v0.86.0`+), wire `podrun-todo` and static musl CI, and record the architecture in docs/design.md.

## Prove

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
```

## Blocker

Owner ruling on `Q1` (`TODO/PROGRESS.md`) and completion of `T-001`.
