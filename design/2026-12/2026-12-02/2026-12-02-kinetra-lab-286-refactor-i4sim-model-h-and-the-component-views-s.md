# refactor(i4sim): model.h and the component views, SimulationCore gone

*Pull request [SMB-M87/Kinetra-Lab#286](https://github.com/SMB-M87/Kinetra-Lab/pull/286), merged 2026-12-02 from `refactor/i4sim-model-views`.*

## What and why

Refs #241. The first step of i4sim's class split ([design, i4sim](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes)): one layer instead of a facade over a pimpl.

- **`model.h`**: the data model moves out of `simulation.h`: `SteeringProfile`, `MotionSettings` and its step conversions, the product, mover and producer types, `Coordination`, `GoalResult`, and `PassingDetails` (no longer nested in `Simulation`). Its free functions (`profile_name`, `mover_status`, `recipe`) are in `model.cpp`. The component headers in `detail/` include `model.h` instead of the facade.
- **`SimulationCore` gone**: `Simulation` holds its components (`FloorPlan`, `Traffic`, `PredictivePassing`, `EventLog`, `Fleet`, `Production`, `MotionStep`, `Shuttle`, `StallDetector`, `MakeWay`) as values and runs the tick itself; `detail/simulation_core.{h,cpp}` are deleted. Copy and move are the defaulted member-wise ones, so a copy stays deep as before.
- **Component views**: the 32 forwarding queries go. Callers read through `sim.fleet()`, `sim.floor_plan()`, `sim.production()`, `sim.traffic()`, `sim.passing()`, `sim.motion()`, `sim.stalls()`, `sim.event_log()` and `sim.shuttle()`, each a const reference with the component's own queries. `Simulation` keeps its own state (`blueprint`, `ticks`, `time`, `state`, `running`, `interpolation`, `updates_per_second`, `workload`, `seed`, `motion_settings`, `stalled`, `dump`) and the narrow command API (`configure_motion`, `record_events`, `diagnose_forces`, `record_aids`, `single_step`, `run`, `pause`, `set_workload`, `advance`, `tick`, `updates_per_second(rate)`, `add_product`, `toggle_mover`, `toggle_producer`, `move_to`, `shuttle`).
- Queries that combined data move to the component that owns it: the waiting counts (`parking_waiting`, `junction_waiting`, `exit_waiting`, `corridor_waiting`) to `Fleet`; `junction_center` and `corridor_bounds` to `FloorPlan`; `junction_exit_reservation` and `corridor_exit_reservation` to `Traffic` (which now keeps the junction count). Each keeps its `std::out_of_range` check.
- Every caller follows: the controller, the presentation, `main.cpp`, `scenario.cpp`, `flow_metrics.cpp`, `inspector.cpp`, every i4sim test, and two capture scenes. Mechanical: `sim.movers()` became `sim.fleet().movers`, `sim.events()` `sim.event_log().events()`, and so on.
- Docs: the module README (structure, file tables, a new invariant "views read, commands change", a row in *Changing this module*), the simulation structure in `docs/factory-simulation-architecture.md`, and the `///` contracts that named removed queries. The mathematics allowlist follows `finishing_tick` from `simulation_core.cpp` to `simulation.cpp` (same count, nothing new).

No recorded result changes: the 12 golden lines and the standard sweep's recording are identical after every step.

## Decisions

The design settles the structure; three smaller choices it leaves open, each taken as the option closest to it:

| Decision | Choice | Why |
| --- | --- | --- |
| Where the component headers live | They stay in `detail/` and namespace `i4sim::detail`; `simulation.h` includes them and its views return `const detail::X &` | The design keeps "the detail headers" and has them include `model.h`. Moving them out would rename every include and test for no behavior gain; the later steps (MotionStep's systems, the mechanisms to Kinetra) reshape them anyway. Callers use the views and never build a component; only the component tests do, as before |
| Names of the views | `fleet()`, `traffic()`, `production()` as the design writes, and `floor_plan()`, `passing()`, `motion()`, `stalls()`, `event_log()`, `shuttle()` for the others | `floor()` and `log()` would read as `std::floor` and `std::log` inside the class. `shuttle()` (the view) overloads the command `shuttle(index, destination)`, like `updates_per_second()` and `updates_per_second(rate)` already do. `MakeWay` has no query, so no view |
| An unknown mover index on a view | `traffic().retreat_target(i)`, `passing().target(i)`, `passing().details(i)` and `shuttle().contains(i)` answer nothing/false instead of throwing `std::out_of_range` | The components hold no fleet size, and the queries already answered "none" for a mover without a recovery, plan or shuttle membership. The junction and corridor queries and `stalls().details(i)` still throw, since their component knows its size. One test changed accordingly: `CHECK_THROWS_AS(s.shuttling(2), …)` became `CHECK_FALSE(s.shuttle().contains(2))`. No simulation result depends on it |

`stalled(mover)` stays on `Simulation`: it combines the fleet's progress with the step's stall threshold, so it is no forward.

## Verification

Level: Full (rows of more than one area, `python3 tools/verify/verify_impact.py`). Before the first commit, on `main` b0c1fe5, and after the last commit, on 2b2f63a:

- `cmake --preset headless && cmake --build --preset headless --target kinetra_i4sim_sweep`, then `./build-headless/kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` (Release): **`Every run equals the recording`** (400 runs, wall time 97.5 s of a budget of 150 s). Also run after the second and third commits, each with `Every run equals the recording`. Repeated independently on 2b2f63a by the coordinating session: `Every run equals the recording` (wall time 78.2 s)
- `cmake --build --preset dev --target kinetra_i4sim_tests kinetra_i4sim_golden_tests kinetra_i4sim_pressure_tests kinetra_i4sim_contact_tests kinetra_i4sim_controller_tests kinetra_i4sim kinetra_i4sim_motion_benchmark kinetra_i4sim_sweep kinetra_i4sim_sweep_tests kinetra_capture_tests kinetra_capture kinetra kinetra_menu_tests`: builds with no warnings (`-Werror` in i4sim's logic).
- `ctest --preset dev -R '^kinetra_i4sim|^kinetra_capture|^kinetra_menu|^kinetra_launcher:' -j4`: 316 of 316 passed, the 12 golden scenarios and the soak cases included. Run after every commit (309 cases without the launcher's). Headless Release `ctest -R i4sim` by the coordinating session: 264 of 264 passed
- `ctest --preset dev -R '^kinetra_math_check$'`: passed. `python3 tools/math_check/check_math.py --base origin/main`: 70 allowlisted lines, nothing new.
- `cmake --build --preset graphics --target kinetra_i4sim_presentation_tests kinetra_i4sim kinetra_capture` and `ctest --preset graphics -L graphics -R '(kinetra_i4sim_graphics|kinetra_smoke:i4sim)|(kinetra_capture_smoke)'`: 18 of 18 passed (offscreen SDL, software Mesa); earlier with the launcher's graphics and smoke cases too, 34 of 34.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places name a removed name. `git grep --recurse-submodules -i 'simulationcore\|simulation_core'`: only dated design documents. `clang-format --dry-run` on every changed file: clean. `git diff --check`: clean.
- Not run locally: the `ci` and Windows presets; this pull request's CI covers them.

## Review notes

- Read the three refactor commits one by one: `ab34cc6` only moves text into `model.h`; `7e31e9a` inlines the core (the forwards still exist, now reading the members); `7dfbb8a` is the API change, mostly a mechanical rewrite of callers by a script, with the new component queries in `fleet.h`, `floor_plan.{h,cpp}` and `traffic.{h,cpp}`.
- `simulation.h` now includes every component header, so a change to a component header recompiles the callers of `Simulation`, which the pimpl used to spare. That is the cost the design accepted when it dropped the pimpl.
- `Fleet` gains a private helper template; it stays an aggregate (no private data), so the tests that assemble a `detail::Fleet` are unchanged.
- No behavior change and no new test: the safety net from #283 covers it, and no recorded result moved.

---
_Generated by [Claude Code](https://claude.ai/code)_
