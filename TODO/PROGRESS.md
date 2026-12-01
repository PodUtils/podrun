# Progress

`TODO/INDEX.md` holds 2 entries: 0 open, 0 partial, 2 blocked, 0 done.

## State

- Skeleton initialized on 2026-12-01 with `AGENTS.md`, pinned watchers (`PodUtils/podcrates` `v0.86.0`), `.github/workflows/issue-sync.yml`, documentation and work record.
- Name reserved; all work (`T-001`, `T-002`) is blocked on owner ruling `Q1`.
- No GitHub issues are open as of 2026-12-01.

## Work order

All entries are blocked on `Q1`:

1. `T-001` (blocked on `Q1`) — Obtain owner ruling defining `podrun` scope.
2. `T-002` (blocked on `Q1`) — Bootstrap workspace and CI once `Q1` defines scope.

## Questions for the owner

- **Q1** (blocks `T-001`, `T-002`): What is the scope of `PodUtils/podrun`, and how does it relate to `PodUtils/podvm`, `PodUtils/podrunner` and `PodUtils/podswarm`? **Recommendation:** keep `PodUtils/podrun` reserved without code until the owner rules whether a standalone launcher distinct from `podvm`, `podrunner` and `podswarm` is needed.
