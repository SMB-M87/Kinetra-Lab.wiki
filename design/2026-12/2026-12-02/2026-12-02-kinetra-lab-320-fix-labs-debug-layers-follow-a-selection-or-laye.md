# fix(labs): debug layers follow a selection or layer change made while paused

*Pull request [SMB-M87/Kinetra-Lab#320](https://github.com/SMB-M87/Kinetra-Lab/pull/320), merged 2026-12-02 from `ccr-ca0b3026-cg9ub1`.*

## Problem

The debug layers that explain steering were filled only inside a simulation tick, for the bodies chosen at that tick. A paused simulation runs no tick, so a choice made while paused did not show until the world ran again:

- **Demo**: selecting another agent kept the old agent's AIDS drawn and showed none for the new one (`SteeringRecord::begin_tick` in `Simulation::update`). Turning FORCES, AIDS or ALL BODIES on showed nothing, and turning ALL BODIES off kept every body's aids.
- **i4sim**: the same for AIDS (`MoverSteering::begin_tick`/`run`). Deselecting kept the old mover's aids, because `draw_aids_under` draws whatever was recorded. SEEK and PREDICTIVE stayed zero when Debug Mode was turned on, or a first mover selected, while paused (layer and inspector).
- **Dotio**: the old enemy was hidden correctly, but a newly aided enemy showed no WANTED or SENSING until the next update (`Enemy::update` recorded them only while `aided`).

Goal: every (de)selection and layer change shows at once while paused, with exactly what the last tick computed. Non-goals: trails, which are history by nature, and the forget-on-streaming limit in Demo (README, *Known limits*).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a paused simulation shows a new choice | Replay the last tick's steering from what it read, without moving anything | Bit for bit what that tick would have recorded under the new choice. Re-running the tick is impossible, because it mutates the world. Recording everything always would not cover a layer turned on while paused (chosen by the user) |
| Scope | Demo, i4sim and Dotio in one pull request | Chosen by the user |
| Dotio | Record the aids of every enemy every update instead of replaying | An update moves the enemy and its neighbours, so it cannot be replayed. Its aids are a vector, the contacts and one bounding box (the cells are listed from it on request), so recording them always costs next to nothing, and every choice then shows at once |
| i4sim cost | Keeping is opt-in (`Simulation::keep_steering`), and the controller turns it on | The kept bodies cost about 4 % ticks/s in the large factory benchmark. Off, headless runs and sweeps copy nothing and run as before |

How it works:

- **Demo**: the tick lists every body it steered with its target (`SteeredBody`). After the tick the simulation keeps that list with the snapshot (`SteeringInputs`). `local_acceleration` now reads a `SteeringScope`, so `record_steering()` can run it again on the kept inputs. `SteeringRecord::current()` says whether the record holds the layers and selection chosen now, and `Simulation::refresh_record()`, called by `Application::advance` after the ticks, refills it through `restart()` when not. The count of limited agents moves to `SteerAgents`, so a refill does not count again.
- **i4sim**: `NeighborQuery` keeps one surroundings list per mover, so the last tick's lists stay without a copy. Under `keep_inputs`, `MoverSteering` keeps each steered mover's bodies, target and the tick's `StepMotion`. `Simulation::advance` ends with `refill_steering`, which steers the steered movers again for the diagnosis and aids chosen now. It writes their forces (diagnostic parts included) and aids, leaves the acceleration bit-identical and leaves `avoidance_limited()` unchanged.
- **Dotio**: `Enemy::update` always records `wanted_`, `contacts_` and the searched bounds, and `sensed_cells()` lists the cells from those bounds. `aided` now only says what the AIDS layer draws. `reset()` also clears the last life's aids.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Demo: paused, select A then B, then FORCES, ALL BODIES on/off, then clear the selection; both avoidance models | `application_tests.cpp` "while paused, AIDS and FORCES show the last tick…": compares with a copy that recorded everything in the same tick. Fails before the fix | Targeted |
| Demo: the record knows when it needs a refill; a restart keeps the limited count | `world_classes_tests.cpp` "a steering record knows when another choice…" | Targeted |
| i4sim: paused, select A, B, none, ALL BODIES, then diagnosis; every profile; bit-equal to a copy that recorded everything; nothing moved | `simulation_tests.cpp` "while paused, the aids and forces follow…". Fails before the fix | Targeted |
| i4sim: the same through the controller (AIDS on while paused, select, reselect, deselect) | `controller_tests.cpp` "while paused, the aids follow the layers…". Fails before the fix | Targeted |
| Dotio: paused, select A then B, then ALL BODIES, and the world does not move | `dotio_tests.cpp` "while paused, AIDS shows the last update…". Fails before the fix | Targeted |
| Dotio: being aided changes neither motion nor record | `passing_tests.cpp` "every enemy records what it wanted…" | Targeted |
| No run changes | i4sim golden, pressure and sweep tests; Demo characterization; Dotio fingerprints | Full |

## What and why

Bug fix: in Demo, i4sim and Dotio the AIDS layer (and in Demo and i4sim FORCES) now follows a selection or layer change made while the simulation is paused at once, with exactly what the last tick computed for it.

## Verification

- `cmake --preset dev -DKINETRA_LAB_BUILD_RUNTIME=OFF && cmake --build --preset dev && ctest --preset dev -j4`: 100 % of 516 tests passed.
- Runtime build with `KINETRA_TEST_GRAPHICS=ON`, run with `SDL_VIDEODRIVER=offscreen LIBGL_ALWAYS_SOFTWARE=1 ctest -L graphics`: 60 of 60 passed.
- Each new case failed before its fix (Demo `aided_count() == 0`, i4sim `aids(mover) != nullptr`, controller `steered.size() >= 2` = 0, Dotio `sensed_cells().empty()`).
- i4sim release benchmark (`kinetra_i4sim_motion_benchmark --ticks 50000 --seed 42`, alternating runs): keeping off is within noise of `main` (8640x4800: 31.5–33.0k vs 31.7–33.5k ticks/s). The first version, which always kept the inputs, was about 4 % slower, hence the opt-in.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- Pending: CI on Ubuntu and Windows.

## Review notes

- i4sim: a refill rewrites `Mover::forces` of the movers it steers again. The acceleration and the parts a tick moves by come out bit-identical, and the paused-then-resumed run in the test stays equal to the reference. Switching diagnosis off leaves the diagnostic parts, which no view then reads, as before.
- i4sim: `NeighborQuery` now holds one `Surroundings` per mover instead of one shared one. That uses more memory, but no allocation per tick after warm-up.
- Demo: after streaming changes the movers, the kept inputs are dropped with the record (`forget`), so a choice made then shows nothing until the next tick. This is the existing limit in *Known limits*.
- Dotio: `Enemy::sensed_cells()` now returns a `std::vector` that it builds on request, instead of a span over a member.

---
_Generated by [Claude Code](https://claude.ai/code)_
