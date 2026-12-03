# refactor(i4sim): the names of step 4: operator_held, goal_source, acceleration_limit, PerTickSettings and the recoveries

*Pull request [SMB-M87/Kinetra-Lab#339](https://github.com/SMB-M87/Kinetra-Lab/pull/339), merged 2026-12-03 from `refactor/i4sim-names`.*

## What and why

Refs #241 (it stays open for the adoption of SMB-M87/Kinetra#152, which waits for the user's approval). Step 4 of the i4sim lane, second and last part ([design, i4sim](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim), [cosmetic](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#cosmetic-proposed-and-accepted-by-silence)): the names. #336 split `FactoryController` and merged; this branch was prepared on it and has `origin/main` merged in (`aa2efb5`, which brings only #336's merge and the pointer move of #335). This pull request renames what the design and #241 list. **Renames only: no recorded result, data format, menu row, message or capture changes.** The adoption of SMB-M87/Kinetra#152 in `recover_route`, which waits for the user's approval, stays out; `recover_route` keeps its name, which already says route.

| Before | After | Why |
| --- | --- | --- |
| `Mover::held` | `Mover::operator_held` | It is the operator's hold (`Simulation::toggle_mover`, the concept *Hold, block*), and it shared its name with `Input::held`: `check_test_input.py` read `mover.held = …` as filling an `Input`, so #330 set it through the helper `hold()` in `simulation_tests.cpp`. The helper goes; the five places are plain assignments |
| `Mover::goal` | `Mover::goal_source` | The field holds who chose the goal (`GoalKind`); the goal is `Mover::destination` |
| `MotionSettings::force`, `StepMotion::force`, `force_per_step()` | `acceleration_limit`, `acceleration_limit_per_step()` | The setting is the steering's acceleration limit in mm/s². The scenario and sweep field `force` and the FORCE row stay: they are a data format and the operator's label |
| `StepMotion`, `step_motion()`, `step_motion.{h,cpp}` | `PerTickSettings`, `per_tick_settings()`, `per_tick_settings.{h,cpp}` | The design's name: the motion settings in the units of one tick |
| `MotionSettings::recovery`, `recovery_attempts`, `recovery_backoff`, `recovery_backoff_seconds`, `recovery_backoff_limit` | `route_recovery`, `route_recovery_attempts`, `route_recovery_backoff`, `route_recovery_backoff_seconds`, `route_recovery_backoff_limit` | Route recovery (RECOVERY), one of the meanings of "recovery". The scenario field `recovery` and the RECOVERY row stay |
| `Traffic::cancel_recovery`, `recovering()` and the private `release_`, `start_`, `steer_recovery` | `cancel_corridor_recovery`, `corridor_recoveries()`, `release_`, `start_`, `steer_corridor_recovery` | Corridor recovery, the second meaning; `CorridorRecovery` already had its name |
| The `kinetra::Steering` settings in `mover_steering.cpp`, a local named `recovery` | `steer_settings` | The third meaning was no recovery at all: the settings of `kinetra::steer()`, Improved's steering and Reciprocal's seek |

The fourth meaning, Kinetra's `overlap_recovery` (the push that takes overlapping bodies apart), is Kinetra's name and stays. i4sim's README now names the two recoveries in *Concepts*, with `operator_held` and `goal_source`.

Commits, each one rename:

- `refactor(i4sim): Mover::held becomes Mover::operator_held` (`ff41d8e`)
- `refactor(i4sim): Mover::goal becomes Mover::goal_source` (`cd03493`)
- `refactor(i4sim): MotionSettings::force becomes acceleration_limit` (`643438f`)
- `refactor(i4sim): StepMotion becomes PerTickSettings` (`28bfba4`; git sees the file renames)
- `refactor(i4sim): route recovery's names say route` (`85c50b6`)
- `refactor(i4sim): corridor recovery and the steering settings get names of their own` (`3627eb6`)
- `docs(i4sim): the concepts name operator_held, goal_source and the two recoveries` (`1f9ca09`)
- the merge of `origin/main` (`aa2efb5`)

Each commit updates the `///` contracts and the docs that name what it renames.

## Recording

Nothing recorded changes.

- **The 12 golden lines** and the pressure lines pass; the recorded strings are untouched (the golden file's diff is three `motion.recovery` → `motion.route_recovery` lines).
- **Standard sweep** (Release): `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` ends with **`Every run equals the recording`**; `events/` and `recording.csv` byte-identical to the same run on `4122698` (before #336), `runs.csv` equal but for `elapsed_ms` and `ticks_per_second`.
- **Captures.** `xvfb-run -a kinetra_capture DIR` for all twelve i4sim scenes from `main` (`8228059`, Kinetra `d6f9170`) and from the head after the merge: `diff -r` finds no difference (1778 files).
- **Per-frame hashes through the controller**, #336's harness with the four renamed fields read under their new names: 12 scripts × 4000 frames, byte-identical to `main` before #336, to `main` now (`8228059`) and to the head (sha256 `50fd5cee22884673…` for all three).

## Verification

Ubuntu 24.04, GCC 13. The pointer is `main`'s (`d6f9170`, from #335); this branch does not change it. Level: Full (i4sim logic and presentation, build).

- After each rename commit: `cmake --build --preset graphics` (no errors), `ctest --preset graphics -R '^kinetra_i4sim|^kinetra_capture:' -LE 'soak|graphics'` **264/264** after the first two, **300/300** after the others.
- On the head (after the merge), `graphics` preset (Release): `cmake --build --preset graphics`, no warnings; `ctest --preset graphics -LE 'soak|graphics' -j3` **567/567 passed**; `xvfb-run -a ctest --preset graphics -L graphics -j2` **60/60 passed**; the sweep, the captures and the harness as above.
- `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on, Debug): **no warnings**; `ctest --preset dev -R '^kinetra_i4sim|kinetra_verify_impact|kinetra_math_check|^kinetra_capture' -LE soak -j3`: **311/311 passed**.
- `clang-format` 23.1.5 `--dry-run --Werror` on every changed C++ file: clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 66 allowlisted lines. `check_test_input.py` over every test directory: no test makes an `Input` itself.
- `check_docs.py`: all links resolve; `check_copies.py`: no place names a removed name; `git grep --recurse-submodules` for every old name: none left outside the renamed identifiers.
- Not run locally: the soak cases and the Windows builds (CI).

## Review notes

- **Type-checked renames.** Every field rename was a regular expression over member access (`.held`, `.goal`, `.force`, `.recovery`) in `labs/i4sim`; a hit on another type would not compile, and two that were not i4sim's were excluded by hand: `steering.force` in `world_view.cpp` (a local arrow's vector) and `ZoneState::recovery` in `traffic.cpp` (corridor recovery's own state, already inside `CorridorRecovery`'s owner). The capture tool's `now.held` is `Input::held` and was not touched.
- **What stays on purpose:** the JSON fields `force` and `recovery`, the menu rows FORCE and RECOVERY, the inspector's labels (HELD, FORCE LIMIT), the HUD's RETREAT, the refusal messages, the showcase scene `corridor-recovery.json` and its capture, `GoalKind`, `MoverStatus::held`, `GoalRejection::held`, and `recover_route` (its body is the pending Kinetra#152 adoption).
- **Not in this pull request:** the steering profiles as a `std::variant`, in the same cosmetic list of the design, is a structural change rather than a name.

---
_Generated by [Claude Code](https://claude.ai/code)_
