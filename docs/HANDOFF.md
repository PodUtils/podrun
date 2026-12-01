# Handoff

Fresh-session onboarding for `PodUtils/podrun` (as of 2026-12-01).

## Current state

Repository skeleton is in place (rules, watcher startup pinned to `PodUtils/podcrates` `v0.86.0`, issue sync workflow, documentation and work record). Name is reserved and all work (`T-001`, `T-002`) is **blocked** on owner ruling `Q1`.

## Open GitHub issues

No GitHub issues are open as of 2026-12-01 (`TODO/issues.md`,
`TODO/github.txt`).

## First steps

1. Start the session and watchers per `docs/hosted-sessions.md`:

   ```sh
   sh scripts/session-start.sh
   . ./scripts/cloud-env.sh
   ```

   On Gemini / Antigravity Cloud, run
   `sh scripts/session-start.sh --no-watchers` and start two daemon tasks:
   `sh scripts/session-start.sh --run-watcher watch` and
   `sh scripts/session-start.sh --run-watcher runs`.
2. Read `AGENTS.md`, `TODO/PROGRESS.md` and `docs/decisions.md`.
3. Check `.work/watch.log` and `.work/runs.log` for incoming COORD
   messages or new issues.
4. Check `.work/watch.log` and `TODO/PROGRESS.md` (`Q1`). Do not write application code until the owner defines scope via `Q1`; handle only incoming COORD messages or new issues while blocked.

## Relevant upstream crates (`PodUtils/podcrates` `v0.86.0`+)

* Once `Q1` defines scope, reuse `PodUtils/podcrates` (`v0.86.0`+) foundation crates (`pod-core`, `pod-unit`, `pod-supervise`, `pod-confine`, `pod-manual`, `pod-lab`, `pod-todo`, `pod-release`) as applicable.

## Blockers and open questions

* `Q1` (`TODO/PROGRESS.md`): owner ruling defining the scope of `podrun` and its relation to `podvm`, `podrunner` and `podswarm`. Blocks `T-001` and `T-002`.
