# docs(wiki): i4sim's pages reviewed and redrawn (Lab#1003 step 5)

*Pull request [SMB-M87/Kinetra-Lab#1096](https://github.com/SMB-M87/Kinetra-Lab/pull/1096), merged 2026-12-19 from `docs/1003-step5-i4sim`.*

## What and why

Part of SMB-M87/Kinetra-Lab#1003, step 5 (i4sim) of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/1003#issuecomment-7868432133). Built on `wiki` after #1095; the text that #1082 and its writer #1091 gave i4sim's pages (pointer-only controls, drags and taps on panels) is kept as it is.

- **I4sim**: the motion-tick diagram (13 nodes, the baseline's `I4sim: diagram-size`) is split in two: the six systems of `MotionPipeline` and the eight steps of `MoverPipeline`. *Structure* gains `ControlledRun`, the agent channel, as `main.cpp`'s third mode, with `control.h` in the folder table. *Concepts*: positions in a blueprint (a mover's top-left corner is its parking place, a producer's center, its processing corner) and the per-step units inside. *A frame of the session*: load aside, replay and close rules, the fit and the RUN button. *Run*: `--seed` seeds every mode, and what `summary.json` holds (both from the newcomer check).
- **I4sim-architecture**: the ownership diagram named a "Loadscreen" that no longer exists and only priority steering; it now shows the session, the loader and the Kinetra mechanisms i4sim calls (steering, coordinators, Navigation, time of impact). The component diagram gains `Shuttle` (MAKE WAY does not move a shuttling mover) and `MotionStep` → `Production`. *The tick* gains the product's state diagram and how a producer and a mover are chosen. New lookup table *Rules in seconds* (`simulation_constants.h`) and section *Stall diagnosis* (the detector's reasons and thresholds). A duplicated half sentence in *Routing and departures* is gone.
- **One place per concept**: the suites and their commands only on `I4sim-tests`; *Tests* on `I4sim` now points there.
- **I4sim-tests**: the missing suites `control_tests.cpp` (`kinetra_i4sim_control`), `kinetra_i4sim_control_session` and `run_log.cmake` (`kinetra_i4sim_arguments:run-log`); the CMake row lists every argument check. *Running* built ten named targets and missed the control and explain suites: it now builds everything, and names the graphics and fuzz workflows. The contact suite's row says what it guards (the case at 400 steps per second, the sweep that found contacts before SAFETY STOP) and its time, about a minute in Release, as the suite describes itself.
- **Raw covered** (not deleted, step 8): `raw/comments/lab/labs/i4sim/**` (108 files: source, headers and CMake 1,430 blocks; tests 751). Test comments: only the suites' invariants went to *Tests*. Raw that the code has since changed (the move stick, WASD panning, the touch pause button) was not carried over.

## Verification

From a Lab `main` checkout at `c63a123c` with `external/Kinetra` at `ace5a24f`, Kinetra's `wiki` (`4123a8f3`) archived to `<kinetra-wiki>`:

- `python3 -B external/Kinetra/tools/check_docs.py --wiki ../wt-1003-5 --other-pages <kinetra-wiki> .` → `All links resolve in 88 wiki pages`, exit 0 (with `I4sim: diagram-size` removed from `.docs-baseline`)
- `python3 -B external/Kinetra/tools/check_docs.py --pages ../wt-1003-5 --other-pages <kinetra-wiki> .` → `All links resolve in 19 Markdown files`, exit 0
- Diagrams: both motion-tick diagrams against `MotionPipeline` and `MoverPipeline` in `motion_step.h`; *Structure* against `src/main.cpp` (`ControlledRun`, `Simulation`, `create_session`) and the classes of `controller.h`, `control/` and `presentation/`; the ownership diagram against the components' Kinetra calls; the component diagram against the `#include`s of `include/i4sim/simulation/detail/` (two edges were missing); the product state diagram against `ProductState` and `src/simulation/production.cpp`; the mover, junction and corridor-recovery state diagrams against `MoverLifecycle` and `src/simulation/traffic.cpp`, unchanged. The rules table against `simulation_constants.h`, the stall thresholds against `src/simulation/stall_detector.cpp`, `summary.json` against `Simulation::dump`.
- The commands of *Running* were checked against `labs/i4sim/CMakeLists.txt`, the presets and `kinetra_add_doctest`'s `PREFIX` names, not run.
- Newcomer check (a fresh session on this branch reading only the three pages, 4 turns, 1.2k tokens written, 0.26M read, $0.30): (1) i4sim is a C++20 port of a C# Industry 4.0 factory: movers carry products between producers on a JSON blueprint's grid floor, to compare steering profiles and traffic policies by throughput, contacts and waiting; (2) fixed ticks of 200 steps per second, UPS only the pace; graphical (RUN, `--run`, `--ups`, R, Space/T/V), batch (`--ticks`, `--seed`, default 42, `--output`) or `--control-port`; the seeded workload is the only randomness; (3) i4sim owns the loader, production, parking and traffic policies, their timing and values, the session and HUD; Kinetra the grid and A*, steering, reciprocal avoidance, contacts, the traffic gate, route following, stall detection, Navigation and the launcher. Unclear: how a graphical session is seeded, and what `summary.json` holds; both fixed in the last commit.

Risk level: Docs (wiki branch only, no code)

## Review notes

### For the next worker

- `labs/i4sim` raw read as compacted files (source 280 kB, tests 133 kB), with the boilerplate state-text lines filtered out; the tests were skimmed by their file-level comments and the CMake targets. The raw is older than #1082 in places (move stick, WASD): check a raw claim against the code before it goes on a page.
- The newcomer session ended its turn with the answer as told (no `send_message`): read it with `list_events` kinds `["assistant","result"]`.
- Rename candidates: none; `I4sim-blueprints` and `I4sim-docs-cards` are `main` pages. Missing pictures: no still of the RUN button over a fitted floor, the SYSTEMS rows with a system off, or a corridor recovery's mauve retreat arrow.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkwppE77hdegJrNnPo) · [orchestrator](https://claude.ai/code/session_01PNJvEmMS8jDYtFKgn3Knyj) · [newcomer](https://claude.ai/code/session_01PNJvEopNRYzpLwopNoRuox)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
