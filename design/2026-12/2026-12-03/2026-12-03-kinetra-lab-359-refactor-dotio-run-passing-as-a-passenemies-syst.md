# refactor(dotio): run PASSING as a PassEnemies system of the game tick

*Pull request [SMB-M87/Kinetra-Lab#359](https://github.com/SMB-M87/Kinetra-Lab/pull/359), merged 2026-12-03 from `refactor/dotio-passing-system`.*

Refs #285. The first of two steps of [#285](https://github.com/SMB-M87/Kinetra-Lab/issues/285): PASSING becomes a system of Dotio's game tick of its own, `PassEnemies`, so the program's rule "a setting that switches a behavior is that system's switch" ([the pipeline](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline)) applies to it. The second step, the debug menu's SYSTEMS section, is stacked on this branch. **No recorded result and no capture changes.**

## Problem

PASSING ran inside `Simulation::update_enemies`, which `MoveEnemies` calls: the passing step was hidden in the enemies' movement, so a SYSTEMS row could only switch both off together, and the setting was the switch of half a system. The review notes of #280 left the split open because the suites and the behavior benchmark call `update_enemies` directly.

Goals: the passing step is a pipeline system between the decision and the movement; the PASSING setting stays its switch; every recorded result unchanged.

## Decisions

Settled with the user (issue, 2026-12-02 and 2026-12-03): PASSING as a system of its own; the setting stays its switch; simulation results must not change.

| Decision | Choice | Why |
| --- | --- | --- |
| Where the step lives | `Simulation::pass_enemies()` (forget the last update's events; while PASSING is on, `EnemyPassing::step`), run by the new system `PassEnemies`; `update_enemies` keeps recording, indexing and moving | `EnemyPassing` needs the world's enemies, player, grid, tuning and balance, which `Simulation` holds; the systems of `tick.cpp` are one call each |
| Its place | `Every<3, Decide>`, **`PassEnemies`**, `MoveEnemies` | Where the step ran: first in the old `update_enemies` |
| The setting as switch | `pass_enemies()` checks `passing()` itself; the pipeline's switch for `PassEnemies` stays on | With the setting off the step only clears the event log, as before. Mirroring the setting into `disable()` would make every ordinary run (PASSING is off by default) report a system off once the SYSTEMS line exists |
| The events | Cleared at the start of `pass_enemies()` | They stay "what happened in the last update, or in a `set_passing(false)` since"; with PASSING off nothing else writes them |
| The suites and the benchmark | A test helper `dotio::testing::enemy_update(world, delta, invulnerable)` runs both steps as `GameTick` does; `run()` in `worlds.h`, the passing suite, four cases and the benchmark's cornered enemy use it. The two bolt cases that call `update_enemies(0, …)` only to record start poses keep calling it | One place says what an enemy update is in the suites |

```mermaid
flowchart LR
    subgraph P["GameTick = kinetra::Pipeline (11 systems)"]
        direction LR
        A[MovePlayer] --> B[StreamWindow] --> D[ConstrainPlayer] --> E[ShootBolt] --> F["Every#lt;3, Decide#gt;"] --> G["PassEnemies<br/>(PASSING its switch)"] --> H[MoveEnemies] --> I[MoveCrates] --> J[MoveBolts] --> K[MoveArrows] --> L[ClampPlayer]
    end
```

*Takeaway:* the passing step is its own system before the enemies move; with PASSING off it only forgets the last update's events.

## What and why

- **`refactor(dotio): run PASSING as a PassEnemies system of the game tick`.** Extract Function: `passing_.clear_events()` and the `passing_.step(…)` leave `update_enemies` for `pass_enemies()`. One order changes inside an update: the enemies' positions for the bolts' sweep (`Projectiles::record_enemies`) are now recorded after the passing step instead of before it. The step moves no enemy (it reads bodies, sets `passing_target` and replans routes), so the same positions are recorded. Contracts of `pass_enemies`, `update_enemies`, `set_passing`, `passing_events` and `PassEnemies`; `GameTick`'s summary. Dotio's README: the system list in *A frame and its ticks*, and *Passing* names `PassEnemies` and its switch. The `GameTick` case checks 11 systems and `PassEnemies` at index 5.

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| No recorded result changes | Fingerprint and the characterization with PASSING and path wander (pins routes, passing targets and events, arrows, bolts, crates); the passing suite; the behavior benchmark and `--inspect` traces against `main` | Targeted |
| The order is pinned | Mutation: `PassEnemies` after `MoveEnemies` | Targeted |
| No capture changes | `kinetra_capture` of every scene, `diff -r` against `main` | Full |
| The whole | ctest, graphics preset under xvfb; dev build with Lab warnings; CI | Full |

## Verification

On `da71b2c` (base `main` `31e26f4`, Kinetra `dc119a0`), Ubuntu 24.04, GCC 13.3:

- `cmake --build --preset graphics` and `xvfb-run -a ctest --preset graphics -j4`: 644/644 passed, soak included.
- `cmake --build --preset dev` (Lab and engine warnings on): no warnings; `ctest --preset dev -R dotio -LE 'soak|graphics'`: 87/87 passed.
- **Recordings, bit for bit.** `kinetra_dotio_behavior_benchmark --seeds 6 --ticks 30000 --per-seed`, steering and path wander (every per-seed line and table, timing columns stripped), and `kinetra_dotio --seed S --ticks 4000 --inspect ID` for four seeds and enemies at Easy and Hard: identical to `main`'s binaries (sha256 per file).
- **Captures.** `kinetra_capture <dir>` for every scene from `main` and from this branch: `diff -r` finds no difference.
- Mutation, restored after: `PassEnemies` after `MoveEnemies` in the type list → the characterization fails.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`, `check_test_input.py` (the CI paths): clean. `check_copies.py --term update_enemies`: only `docs/performance.md`'s profile row, which still names a function that exists. `clang-format --dry-run --Werror` on the changed files: clean.

## Review

Self-review of the final diff: the step is moved verbatim; `update_enemies` callers outside the tick are all in the suites and the benchmark; `neighbors.h`'s note (update_enemies indexes the enemies before it moves them) still holds.

## Open points

- None for this step. The SYSTEMS section, the `systems off` line and the test that the setting off and the system off give the same run follow in the stacked pull request.

---
_Generated by [Claude Code](https://claude.ai/code)_
