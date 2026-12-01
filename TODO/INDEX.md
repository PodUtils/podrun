# Index

Each entry of the work record for podrun, one row each, sorted by id.
The entry is in the area file that its row links. It closes there, with
its Prove run and the result written.

`TODO/PROGRESS.md` has the only work order. `TODO/RULES.md` gives the
rules of the record. `TODO/issues.md` maps each GitHub issue to its
entries.

`cargo todo set` and `cargo todo counts` derive the counts from the rows.
`cargo todo check` makes sure that the counts, the rows and the entries
agree.

## Values

**Priority.**

- **P0**: correctness fails, data is lost, or the process stops.
- **P1**: core design, workspace bootstrap, release gate, or a rule requirement.
- **P2**: worth doing; nothing is wrong without it.
- **P3**: worth recording, so that nobody must find it again.

**Effort.** S is less than one day. M is some days. L is one week. There
is no XL: make two entries.

**Status.** `open`, `partial`, `blocked` or `done` (`TODO/RULES.md`).

**Milestone.** `M0` to `M3`, as in `TODO/ROADMAP.md`: M0 Scope ruling and bootstrap, M1 Core implementation (after Q1), M2 Sibling integration (after Q1), M3 QA and release (after Q1).

**Category.** `defect`, `feature`, `measurement`, `release`, `chore`,
`research` or `docs`.

## Entries

**2 entries: 0 open, 0 partial, 2 blocked, 0 done.**

| Priority | open | partial | blocked | done | total |
| --- | --- | --- | --- | --- | --- |
| P0 | 0 | 0 | 0 | 0 | 0 |
| P1 | 0 | 0 | 1 | 0 | 1 |
| P2 | 0 | 0 | 1 | 0 | 1 |
| P3 | 0 | 0 | 0 | 0 | 0 |
| **All** | 0 | 0 | 2 | 0 | 2 |

| ID | Priority | Effort | Milestone | Category | Status | Item |
| --- | --- | --- | --- | --- | --- | --- |
| [T-001](bootstrap.md) | P1 | S | M0 | docs | blocked | Obtain owner ruling defining podrun scope and relation to podvm, podrunner and podswarm |
| [T-002](bootstrap.md) | P2 | M | M0 | chore | blocked | Bootstrap Rust workspace, CI, podrun-todo, pod-manual, installer and publish.yml (after Q1) |
