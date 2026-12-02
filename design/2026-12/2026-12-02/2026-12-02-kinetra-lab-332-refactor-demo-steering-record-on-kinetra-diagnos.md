# refactor(demo): steering record on kinetra::DiagnosticRecord and RefillDiagnostics

*Pull request [SMB-M87/Kinetra-Lab#332](https://github.com/SMB-M87/Kinetra-Lab/pull/332), merged 2026-12-02 from `refactor/demo-diagnostic-record`.*

First of two pull requests for #322, Lab's half of SMB-M87/Kinetra#150: Demo here, i4sim next, on `main` after this merges.

## Problem
Demo kept its own copy of a rule-free mechanism that is now Kinetra's (#320, #322): `demo::AidedBodies`, the filled-choice bookkeeping of `SteeringRecord` (`current()`, `restart()`, `filled_forces_`, `filled_aids_`), a refill (`Simulation::refresh_record()`) that ran beside the tick's pipeline rather than as a named step, and `SteeringScope`, a second context beside `TickContext` only so that `local_acceleration` could run again.

Goals: Demo on `kinetra::DiagnosticRecord` and `kinetra::RefillDiagnostics` by the steps of SMB-M87/Kinetra#150 (*Lab's adoption*), with no recorded result or capture changed. Non-goals: i4sim (next pull request), Dotio (records always, by Kinetra's rule), streaming's `forget()` (open point of the README, unchanged).

## Decisions
| Decision | Choice | Why |
| --- | --- | --- |
| The record | `using SteeringRecord = kinetra::DiagnosticRecord<MotionAids, kinetra::SteerForces>` in `motion_aids.h`; `steering_record.h/.cpp` go | The name stays for callers and docs (`record().forces()`, `aids()`, `records_forces()`, `aided_bodies()` keep their names); the forces' meaning per avoidance model is documented at the alias |
| `AidedBodies` | `kinetra::AidedBodies`, same values and order | One enum; the scene characterization's `size_t(aided_bodies())` stays the same |
| Limited agents | A counter in `TickContext` (`avoidance_limited`), which `SteerAgents` counts and `Simulation::avoidance_limited()` keeps | It is the tick's, not the diagnostic record's; the replay counts nothing, as before |
| Begin | `record_.select(selected_body())`, then `begin(movers, DiagnosticInputs::kept)` | Demo keeps always (Kinetra's rule 2): the tick's snapshot is moved, not copied; the record keeps only the movers' handles |
| Refill step | `Simulation::refill_record()` (was `refresh_record()`), called once per frame by `Application::advance` after the ticks: selects the selected agent and runs `kinetra::RefillDiagnostics<ReplaySteering>` on a `TickContext` that holds the kept inputs | The refill is Kinetra's named step; the replay (`ReplaySteering`, in `tick.h`) is Demo's |
| `SteeringScope` | Folded into `TickContext`: `local_acceleration(TickContext &, const SteeredBody &)` | One context for tick and replay: the replay moves the kept snapshot and steered bodies into a tick's context and back |

## Test plan
| Goal or scenario | Check | Level |
| --- | --- | --- |
| No tick computes anything else | The 23 scene and 4 crowd characterization lines, unchanged | Targeted |
| No capture changes | `kinetra_capture` against `main`'s, `diff -r` | Release build |
| Paused AIDS and FORCES follow a new choice bit for bit | #320's `application_tests` cases | Targeted |
| The counter and the replay on their own | New `world_classes_tests` case: a tick counts its limited agents the same under any choice; a replay of the kept inputs records forces and aids as a tick under the new choice, moves nothing, counts nothing, and refills nothing while the choice stays. Replaces the two `SteeringRecord` cases, whose bookkeeping Kinetra's `kinetra_diagnostic_record` suite now covers | Targeted |

## What and why
- `SteeringRecord` is Kinetra's `DiagnosticRecord`; `demo::AidedBodies` is `kinetra::AidedBodies`.
- `Simulation::update` selects and begins the record with the tick's movers kept; `refill_record()` is the frame's `RefillDiagnostics` step with `ReplaySteering`.
- `SteeringScope` goes; `local_acceleration` reads the `TickContext`.
- Limited agents: `TickContext::avoidance_limited`, `Simulation::avoidance_limited()` (the renderer's AVOID LIMIT and the characterizations read it there).
- Demo's README: the AIDS layer, the file table, the tick and the tests.

Part of #322 (i4sim follows).

## Verification
- `cmake --build --preset dev --target kinetra_demo_tests kinetra_demo_terrain_tests kinetra_demo_crowd_tests kinetra_demo_crowd_characterization_tests kinetra_demo_characterization_tests kinetra_demo_passing_tests kinetra_demo`: no warnings.
- `ctest --preset dev -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_inspector_trace)'`: 100 % of 162 passed, the 23 scene and 4 crowd characterization lines unchanged.
- Failure evidence: with `ReplaySteering::run` replaying nothing, the new case and #320's *while paused, AIDS and FORCES show the last tick for the agent and the layers chosen now* fail.
- Graphics: `cmake --build --preset graphics --target kinetra_demo_presentation_tests kinetra_demo`, `ctest --test-dir build-graphics -R 'kinetra_demo_graphics|kinetra_smoke:demo'`: 10 of 10 passed.
- Captures: `kinetra_capture` (release) of `main` and of this branch, `diff -r`: identical.
- `python3 external/Kinetra/tools/check_docs.py`, `python3 tools/math_check/check_math.py --base origin/main`, `clang-format --dry-run` on the changed files: clean.
- CI on Ubuntu and Windows: on this pull request.

## Review notes
- After streaming forgets the record, a new choice no longer restarts an empty record from empty inputs: the record is not replayable until the next tick (Kinetra#150's note). Either way nothing is recorded until then.
- The refill step builds a `TickContext` every frame and moves the kept snapshot in and out; with an unchanged choice `RefillDiagnostics` only compares the choices.
- `tools/capture` reads `record().aids()`, which keeps its name and type of result: unchanged.
- Merge order: this first; the i4sim pull request starts on `main` after it.

https://claude.ai/code/session_01PNJvEpirow7LMusRBEaL4H

---
_Generated by [Claude Code](https://claude.ai/code)_
