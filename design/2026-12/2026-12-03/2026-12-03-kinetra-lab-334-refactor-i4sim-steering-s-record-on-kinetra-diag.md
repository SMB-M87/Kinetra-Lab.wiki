# refactor(i4sim): steering's record on kinetra::DiagnosticRecord and RefillDiagnostics

*Pull request [SMB-M87/Kinetra-Lab#334](https://github.com/SMB-M87/Kinetra-Lab/pull/334), merged 2026-12-03 from `refactor/i4sim-diagnostic-record`.*

Second of two pull requests for #322, Lab's half of SMB-M87/Kinetra#150, after #332 (Demo, merged); `main` merged in.

## Problem
i4sim kept its own copy of the mechanism that is now Kinetra's (#320, #322): `i4sim::AidedMovers`, and in `MoverSteering` the choice and filled-choice bookkeeping (`diagnose_forces_`, `aided_`, `aided_mover_`, `aids_`, `filled_diagnosis_`, `filled_aids_`, `filled_mover_`), with a refill (`MoverSteering::refill()` through `MotionStep::refill_steering()`) that was no named step.

Goals: i4sim on `kinetra::DiagnosticRecord` and `kinetra::RefillDiagnostics` by the steps of SMB-M87/Kinetra#150 (*Lab's adoption*), keeping opt-in, with no golden line, recording or capture changed and no cost in the benchmark while keeping is off. Non-goals: Dotio (records always), navigation and `recover_route` (follow the Navigation change).

## Decisions
| Decision | Choice | Why |
| --- | --- | --- |
| The record | `MoverSteering::Record = kinetra::DiagnosticRecord<MoverAids, kinetra::NoForces, std::size_t>`, keyed by fleet index | i4sim writes its forces into `Mover::forces`, which the motion reads; the record holds the aids and the choice of diagnostic forces |
| `AidedMovers` | `kinetra::AidedBodies`, same values; `record_aids(movers, selected)` keeps its shape | One enum |
| Begin | `begin(iota(0, movers), keep_steering ? kept : dropped)` in `begin_tick()` | Keeping stays opt-in (Kinetra's rule 3, 4 % in the large benchmark); with nothing chosen, a dropped begin only clears |
| Refill step | `MotionStep` holds `kinetra::RefillDiagnostics<ReplaySteering>`; `refill_steering(fleet)`, still called by `Simulation::advance` after the ticks, runs it on a `SteeringReplay` (the steering, the fleet, the surroundings); `ReplaySteering::run` calls `MoverSteering::replay()` (was `refill()`) | The refill is Kinetra's named step; the replay from the kept bodies stays i4sim's |

## Test plan
| Goal or scenario | Check | Level |
| --- | --- | --- |
| No tick computes anything else | 12 golden lines; `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` (release) | Targeted, release |
| No capture changes | `kinetra_capture` against `main`'s, `diff -r` | Release |
| Paused aids and forces follow a new choice | #320's `simulation_tests` and `controller_tests` cases | Targeted |
| No cost while keeping is off | `kinetra_i4sim_motion_benchmark --ticks 50000 --seed 42`, alternating with `main` | Release |

## What and why
- `i4sim::AidedMovers` is `kinetra::AidedBodies`; `MoverSteering`'s choice, aids and filled-choice bookkeeping are one `DiagnosticRecord`.
- `begin_tick()` begins the record with the fleet, kept under `keep_steering()`; the refill step is `RefillDiagnostics<ReplaySteering>`, run by `MotionStep::refill_steering()` from `Simulation::advance`.
- i4sim's README: the AIDS paragraph (with why keeping is opt-in) and `MoverSteering`'s row.

Closes #322.

## Verification
- `cmake --build --preset dev --target kinetra_i4sim_tests kinetra_i4sim_golden_tests kinetra_i4sim_pressure_tests kinetra_i4sim_contact_tests kinetra_i4sim_controller_tests kinetra_i4sim kinetra_i4sim_motion_benchmark kinetra_i4sim_sweep kinetra_i4sim_sweep_tests`: no warnings.
- `ctest --preset dev -R '^kinetra_i4sim' -LE soak`: 100 % of 270 passed, the golden lines among them.
- Failure evidence: with `MoverSteering::replay()` replaying nothing, `kinetra_i4sim:while paused, the aids and forces follow the movers and the layers chosen now` and `kinetra_i4sim_controller:while paused, the aids follow the layers and the selected mover at once` fail.
- Release sweep: `Every run equals the recording` (80 s of a 150 s budget).
- Captures: `kinetra_capture` (release) of `main` and of this branch, `diff -r`: identical.
- Benchmark, six alternating runs each: 8640x4800 `main` 30.9–33.0k, branch 30.5–32.9k ticks/s; 3840x2400 `main` 309–336k, branch 280–334k (one outlier at 280k, the rest 320–334k): within noise.
- Graphics: `ctest --test-dir build-graphics -R 'kinetra_i4sim_graphics|kinetra_smoke:i4sim'`: 17 of 17 passed.
- `check_docs.py`, `check_math.py --base origin/main`, `clang-format --dry-run`: clean.
- CI on Ubuntu and Windows: on this pull request.

## Review notes
- As Kinetra#150 notes, two differences that change no value a view reads: turning diagnosis off and on while paused refills once more (the old code kept "filled" on after switching off); after `keep_steering(true)` following a tick that kept nothing, the record stays that tick's until the next tick instead of dropping its aids. The controller turns keeping on before the first tick, so no run reaches the second.
- A third of the same kind: `keep_steering(false)` after a kept tick no longer stops a refill until the next tick; the kept inputs are still that tick's, so a refill is still bit for bit. No caller switches keeping off.
- Merge order: after #332, which merged. After merging `main` (#332 and a Kinetra pointer that only moves GIFs): `ctest --preset dev -R '^kinetra_i4sim|^kinetra_demo(:|_characterization)' -LE soak` 380 of 380 passed, the release sweep again `Every run equals the recording`.

---
_Generated by [Claude Code](https://claude.ai/code)_
