# feat: a full-state snapshot in Evo and i4sim, and a fault dump

*Pull request [SMB-M87/Kinetra-Lab#1045](https://github.com/SMB-M87/Kinetra-Lab/pull/1045), merged 2026-12-18 from `feat/426-fingerprint-snapshot`.*

## Problem

Step 5 of the plan in SMB-M87/Kinetra#422: every lab gets a fingerprint and a snapshot of its whole state that it can store and restore, and a headless run that throws leaves its last log records and a snapshot behind. Evo's evidence also set its seed after the observed runs (a leftover of #1029). This first pair covers the engine contracts, Evo and i4sim; Demo and Dotio follow in a second pair.

Part of SMB-M87/Kinetra#426. Closes #1052: the release's Windows package check now allows `ws2_32.dll`, the Winsock DLL the agent channel's socket imports.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A full store, never a replay (D5) | Each lab stores its whole state; a restore builds from the recipe (blueprint, seed, settings) and then reads back what each part changes while running | The user's choice in D5; replay to a tick is #427, and a snapshot that replayed would depend on it. A first version of this pair journaled and replayed i4sim, Demo and Dotio; the orchestrator redirected it |
| Split | This pair: Kinetra's contracts and mechanism states, Evo and i4sim (`Part of #426`); Demo and Dotio with what they need in a second pair (`Closes`) | Keeps each pair reviewable |
| Evo | `World::store`, under the header kind `evo` | Evo already stores its world field by field |
| i4sim | `Simulation::store()`: `i4sim-state 1`, seed, blueprint, motion settings, then `store_state` of every part in `src/simulation/state.cpp` (movers, traffic, passing, production with its `std::mt19937`, motion systems and their switches, shuttle, stalls, waiting, make-way, the clock, the heatmap) | Each part writes only what construction from the blueprint does not give back |
| Not stored | The event log, the kept steering inputs, the force diagnosis and aids, and what each tick refills before it reads it; of a mover's steering forces only the acceleration is stored, which the next tick's move reads | They only show or diagnose; a run goes on the same without them, which the tests check. A restored simulation's forces view shows the diagnosis again from its next tick |
| Restore checks | Every mover index and queue length a state names is checked against the fleet; the blueprint goes through `check_blueprint()` (the loader's limits) and the motion through `configure_motion()`'s; all refusals are `std::runtime_error` | `restored()`'s contract: a damaged state is refused, never undefined behaviour on the next tick. The per-mover lists inside Kinetra's `RightOfWay`, `MakeWay` and `StallDetector` are resized to the fleet on every step and their lookups check bounds; their counts are not checked at restore (follow-up in Kinetra, below) |
| Exact numbers and state text | Kinetra's `exact_text.h` and `state_text.h` | Logic may include only `input.h` and `debug.h` from `kinetra_lab` |
| Fault dump | `RunLog` keeps a ring of 1000 records; `guarded_tick` writes `<stem>.fault.jsonl` and `<stem>.snapshot.txt` when a tick throws, then rethrows | Wired in Evo's and i4sim's headless runs; Demo's and Dotio's with their pair, once #425's headless runs are in |
| Evo's seed nit | Set before the observed runs | The leftover of #1029 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Evo stores, restores and keeps its fingerprint after more ticks | `kinetra_evo` world state tests | Targeted |
| i4sim, driven through every command, restores and goes on with the same fingerprints for 600 ticks, and the same whole state every 100 | `kinetra_i4sim` snapshot tests | Targeted |
| A snapshot every 40 ticks of five showcase scenes and the bundled `1680x960+` factory with producers, right of way, route recovery and the departure check, restored and run 40 ticks, equals the run's state (catches a corridor recovery, a passing plan or a make-way trip that is not restored) | `kinetra_i4sim` snapshot tests; checked by dropping a restored part, the random engine, a progress field, a producer's `remaining` and the recipe steps' `unavailable_at`: each fails | Targeted |
| A mover waiting on the departure check, restored halfway, departs at the same tick | `kinetra_i4sim` (`simulation_tests.cpp`); dropping the stored wait fails it | Targeted |
| Another kind, version, mover count, a wrong tag, a truncated state, a blueprint the loader refuses, invalid motion or a shuttle mover beyond the fleet is refused | `kinetra_i4sim` snapshot tests | Targeted |
| A throwing tick writes the fault files and rethrows | `kinetra_lab_run_log` | Targeted |
| Every golden fingerprint stays the same with Kinetra's `Fingerprint` | every lab's golden tests | Full |

## What and why

Part of SMB-M87/Kinetra#426

Records `external/Kinetra` at 3a5ecb9, the merge of SMB-M87/Kinetra#472 on Kinetra `main`. Replaces Lab's test `Fingerprint` by Kinetra's, gives Evo and i4sim a full-state snapshot, and gives `RunLog` a fault dump.

## Verification

- #1052: the `Release` workflow dispatched on this branch at 8c560fe (builds only, publishes nothing): [run 50390346084](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/50390346084), `package` green; its import check lists `kinetra_demo.exe`, `kinetra_dotio.exe` and `kinetra_i4sim.exe` with `kernel32 msvcrt sdl2 shell32 ws2_32`, `kinetra.exe` and `kinetra_evo.exe` without `ws2_32`.
- After the review's fixes: `ctest --preset dev-fast -R '^kinetra_(i4sim|bench)'`: 395/395 passed; `cmake --build --preset graphics --target kinetra_i4sim kinetra_i4sim_presentation_tests` builds; clang-format clean; `tidy_changed.py`: 37 runs clean; `check_math.py`: nothing new; `check_docs.py`: clean.
- After merging main: `cmake --build --preset dev`, `ctest --preset dev-fast -j8`: 1670/1670 passed; `cmake --build --preset graphics`, `ctest --preset graphics -j8`: 1868/1868 passed.
- clang-format `--dry-run --Werror`: clean. `tools/tidy/tidy_changed.py --base origin/main`: 35 runs clean.
- `tools/math_check/check_math.py --base origin/main`: nothing new. Kinetra's `check_docs.py` and `check_copies.py --base origin/main`: clean.

## Review notes

The `snapshot` command is left out, as the plan says; the interpreter of #425 adds it.

Out of scope: a test through `kinetra_i4sim --ticks` and `kinetra_evo --seconds` that makes a tick throw. `guarded_tick` and `RunLog::write_fault` are tested on their own; reaching the two `main.cpp` would need a hook that makes a simulation tick throw, which neither simulation has. The Demo and Dotio pair, which wraps its runs too, is the place to add one hook for all four.

### For the next worker

The Demo and Dotio pair (`Closes SMB-M87/Kinetra#426`) starts from here.

- **Header:** every snapshot starts `kinetra-snapshot 1 <kind> <version> tick <tick> fingerprint <16 hex>` (`kinetra::write_snapshot_header()`, `read_snapshot_header()`, `check_restored()`); `kinetra::snapshot_header_version` is the first `1`, the lab's own `snapshot_version` (in each lab's `snapshot.h`) the second. Kinds so far: `evo` 1 (`World::store` with its own version line) and `i4sim` 1 (`i4sim-state 1` … `end`). Use `demo` and `dotio`. An immovable state (Dotio's and Demo's `Application`) restores behind `std::unique_ptr`; the `kinetra::Snapshot` concept allows both forms.
- **State text** (`kinetra/simulation/state_text.h`): `StateWriter::line(tag) << values`, one tagged line of exact words (floats and doubles as hex bits, `exact_text.h`); `list(tag, vector)` writes tag, count and every value on one line; `count(tag, n)` before n lines of their own. `StateReader` checks each tag, `choice(last)` an enumerator, `count(tag, most)` a size; a reader of a whole state ends with `end_line()`. Tags carry the owner's prefix (`passing.`, `stall.`, `row.`).
- **Kinetra mechanisms with `store_state(StateWriter &) const` / `restore_state(StateReader &)`** (14): `ContactTracker`, `PassingCoordinator`, `MakeWay`, `RightOfWay`, `StallDetector`, `ProgressWindows`, `RouteFollower`, `TrafficGate`, `WeightedGrid`, `FixedClock`, `TickClock`, `RunClock`; free `store_state`/`restore_state` for `Body` and `SteeringForces`. All in `src/simulation/state.cpp`, which includes `state_text.h` first (the impact-table test takes a `.cpp`'s first include as its header). Not stored, on purpose: `BoundsCache`, `OverlapSweep` (caches), `RefillDiagnostics`, `EventLog`.
- **What Demo and Dotio hold that has no store yet** (a count of `kinetra::` names in their sources): `kinetra::World` (the physics world with its bodies, handles and sleep; the largest), `Navigation`, `PathSmoothing`, `DistanceField`, `ChunkCache`, `SpatialGrid` (check which are caches rebuilt each tick), `PursuitGame`/`PursuitState`, `Slowdown`, `TimeControl` and `TickBudget` (#425), and `PassingCoordinator` and `RouteFollower`, which have one. Each new one gets its store in Kinetra first, with a round trip in `kinetra_state` (drive, store, restore into a fresh and a used object, drive on, compare outputs and store text), and its test target in `tools/verify/impact.md`'s rows (`python3 -B -m unittest discover -s tools/tests` names them).
- **The test that catches a missed member:** a snapshot every N ticks of a few scenes, restored, run N ticks beside the original, compared by the whole store text, not by fingerprint alone (`labs/i4sim/tests/snapshot_tests.cpp`, "taken at any tick"). Mutate one restored field away and see it fail before trusting it. A fixed snapshot at one tick missed a corridor recovery that was not active then.
- **Pitfalls:** `std::mt19937`'s stream form is 625 words in libstdc++ and 624 in libc++ (Windows CLANG64): store it as a list with its count. A struct with a `RouteFollower` member trips clang-tidy's `bugprone-exception-escape` on its default construction in a `restore_state`; build it as the code that makes it does (aggregate, then assign). `std::optional::emplace()` of such a nested aggregate does not compile under Clang. Run tests with workload or randomness on before the snapshot, or a lost random engine goes unseen.
- **Fault dump:** wrap Demo's and Dotio's headless ticks (#425's runs) in `kinetra_lab::guarded_tick` with a `RunLog`, as Evo's and i4sim's `main.cpp` do. A second fault in a run overwrites the first's files (documented).
- The `snapshot` command of #425's channel is still to come.
- **Follow-up in Kinetra:** `RightOfWay`, `MakeWay`, `StallDetector` and `ProgressWindows` restore any per-mover count; `MakeWay::step` finishes trips past the fleet with their index. A `restore_state(in, agents)` that refuses another count, or a check by the owner, closes it.
- **A restore checks every index it reads** against the container it indexes, and a blueprint read back goes through `i4sim::check_blueprint()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpRdENkm5TCKbdNtGU) · [tester](https://claude.ai/code/session_01PNJvEkULqbnEwe1GiCgPnN) (first scope, stopped) · [tester](https://claude.ai/code/session_01PNJvEoxMQGgJ9AnTeTyxpN) · [reviewer](https://claude.ai/code/session_01PNJvEmV3mmtDAZ2AmvyX6u) · [orchestrator](https://claude.ai/code/session_01PNJvEoTChtJyKwaVJ92ho4)

Effort: 352.1k tokens written (≈ 542 pages) · 138.5M read · $41.52 at 2026-12 prices, 21:57 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpRdENkm5TCKbdNtGU","role":"worker","written":352124,"read":138464111,"usd":41.51974072,"model":"opus","at":"2026-12-18T21:57:30Z"} -->

https://claude.ai/code/session_01PNJvEpRdENkm5TCKbdNtGU

---
_Generated by [Claude Code](https://claude.ai/code)_
