# feat(i4sim): live disruptions, a chip to break a mover or stop a producer (#493)

*Pull request [SMB-M87/Kinetra-Lab#1166](https://github.com/SMB-M87/Kinetra-Lab/pull/1166), merged 2026-12-20 from `feat/493-i4sim-live-disruptions`.*

## Problem

A run of i4sim follows its workload undisturbed. The user wants to break something while it runs and watch the factory recover. In the v0.3.0 video (M3), a mover fails in the middle of a run and the floor recovers. A disruption must be an input like any other: applied at a tick boundary, recorded, and repeatable to the same fingerprint, from the window and from the bench as a scripted scenario. The user chose sketch **A, a chip on the thing itself** ([web](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/493-disruption-controls/sketches/493/sketch-a-web.png), [phone](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/493-disruption-controls/sketches/493/sketch-a-phone.png)). They also asked for an interface as ergonomic as possible, with no loose buttons.

What exists today: a right-click on a mover sets `operator_held`, and a right-click on a producer calls `toggle_producer`. Both take effect straight away and neither is recorded. A held mover already acts as a failed one: routing treats it as an obstacle (`routing.cpp`, `traffic.cpp`), production gives it no goals (`production.cpp`), the stall detector skips it, and the floor draws it in the alert colour. Runs are recorded through Kinetra's control interpreter (`.run` files of commands), and its `ControlTarget::commands` takes app-specific commands, as Dotio's replay does.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Disruptions in this PR | **Mover failure** and **producer stop**, each with a repair. Blocked aisle and rush order go to #1169 (v0.3.0, label `next`, built after this pull request). Sketch A showed a "SHIFT B  BLOCK AISLE" chip, which this pull request leaves out. | Both have a working mechanism today that only needs to be recorded. The video needs only the mover. Closing a corridor means changing grid weights and replanning routes while movers stand inside it, and a rush order has nothing to tap in sketch A. Either one would double the risk of this PR. |
| Failed mover state | The existing `operator_held` is the failed state, with no new state. It is set and cleared only through a disruption. | It already is an obstacle, gets no work, is skipped by the stall detector, and is drawn in the alert colour. SAFETY STOP is a motion guard for live movers, not a failure. A second state would duplicate every check. |
| Where a disruption enters | `Simulation::disrupt(Disruption)`, called only between ticks, so it takes effect at a tick boundary. It is kept as `AppliedDisruption{disruption, tick, delayed}`, where `tick` is the first tick that runs with it. A scheduled one is applied at the boundary where the run's time reaches it. Both lists are in the snapshot (state version 3 → 4) and, once there is any, in the fingerprint, so runs without disruptions keep their fingerprints and goldens. Not in the event log: its events are mover events with mover pairs, and the applied list, the report and `summary.json` already carry them. | One entrance for the window, the control port, the scenario and later MQTT (#484). |
| Right-click | Stays as the mouse shortcut, but goes through `disrupt`, so it is recorded too. | One mechanism, not two. Removing it would break a habit the settings panel already documents. |
| Recorded runs | A control command `disrupt <mover\|producer> <id or index> [repair]` in `ControlledRun::target().commands`. A `.run` record replays it like `input tap space`. The record version stays 1, so old records replay unchanged. | A semantic command, not a click at a pixel: it replays at any window size and reads well in a record. |
| Scripted scenario | The blueprint's `scenario` section gets `disruptions: [{"seconds": 20, "mover": "4220_1"}, {"seconds": 50, "mover": "4220_1", "repair": true}]` (or `"producer": "<id>"`). `load_scenario` checks names and kinds, and the simulation applies each one at the first tick at or after its time. `--ticks` already applies the scenario, and the bench adapter passes only the scenario's disruptions to `run_motion`. | One format for the window, headless runs and the bench. Done-when: "A scripted scenario in the bench applies a disruption." |
| Fixture and experiment | `labs/i4sim/tests/disruption-environment.json` (test floor with a scripted failure and repair) and `labs/i4sim/experiments/disruption-smoke.json`. No new showcase. | A showcase card would add a launcher still, and stills are refreshed only when the user asks. |
| Recovery measure (headless, one source) | `recoveries(simulation)` in `simulation/run_report` gives one `Recovery` per disruption: **throughput %** = finished products per minute over the trailing window ÷ the rate over the same window before the disruption. The window is 60 s, or the time before the disruption when that is shorter (at least 5 s). **Back after** = time from the disruption until the trailing rate is ≥ 90 % of the earlier rate, or "not yet". It is never shorter than the window, so when it equals the window the panel and the end report say **back within** that window. Nothing finished before: the panel says so and claims no return. **Delayed** = products on the failed mover or waiting at the stopped producer when it struck. No "lost": i4sim never drops a product. | One source for the panel, the end report (P / REPORT) and `summary.json`, as the worker task asks. |
| Run report | `RunReport` gets `disruptions` (kind, target id, start, end, earlier rate, back after, delayed); `summary.json` writes them, and the end report adds one "DISRUPTIONS" section when there are any. | Builds on #494 / #1140. |
| Where every control sits | **Chip:** one text button beside the selected mover or producer ("B  BREAK" / "B  REPAIR", "B  STOP" / "B  START"; on a touch screen without the key). Of four sides (right, left, above, below), it takes the one that covers the fewest other movers and producers and none of where the selected mover is heading (velocity, destination, retreat target). It stays inside the viewport, off the toolbar, the HUD lines and the recovery panel, and shows only while something is selected and neither the settings panel nor the report screen is open. **B key:** acts on the selection and is listed in the settings panel's controls ("B  BREAK / REPAIR SELECTED"). **Tap (web build on a phone):** a tap selects, a tap on the chip breaks, and the chip takes the press so the world under it does not. **Right-click:** unchanged, now recorded. **Recovery panel:** read-only, theme colours only, at the top right under the toolbar (full width on a phone held upright), shown from the first disruption. **No other button.** | The user's choice (A) and their ask for no loose buttons. |
| Picking and the chip under a finger | Picking uses Kinetra's tap targets (`touch_hit`): on a touch screen the finger size from `touch_minimum(device, density)`, by mouse 12 pixels. The chip is at least that finger size high on a touch screen. | Movers are a few pixels wide in portrait. Kinetra's density work (SMB-M87/Kinetra#599, #602, #608) sets the finger size. |
| The key is B | `Key::b` came with SMB-M87/Kinetra#613 (Lab main 8f7f22b1, merged in here). C was used first and is gone: it is COMPARE in #495 (Kinetra-Lab#1165); H is Kinetra's help. | The sketch the user chose showed "B  BREAK". |
| Colours | No new coloured text: the panel uses the theme's text colours; a failed mover keeps the existing alert colour. | The user finds yellow and red text on screen disturbing. |
| Files, to stay clear of #495 (split view, PR #1165) | Logic in new `simulation/disruptions.cpp`. Chip and panel in new `presentation/disruption_view.cpp`. `session.cpp` +48 −1 (calls and the chip's input), `controller.h/.cpp` (picking by tap target, `disrupt`, the B key), `cards.h` generated, `hud.cpp` untouched. | Small conflict surface. |
| Linux and Windows | Plain C++20 with no platform calls; input goes through Kinetra like every other control. Both the `linux` and `windows` CI jobs gate the merge, and graphics tests run headless on Linux here. | The user's standing note: Linux counts as much as Windows. |

Follow-ups: #1169 (blocked aisle and rush order, v0.3.0, after this one).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A disruption is applied at a tick boundary and recorded | Unit: `disrupt` between ticks N and N+1 sets `operator_held` at the start of tick N+1. The applied list holds `{failure, mover, N+1}`. Repair clears it. | dev |
| The same run with the same disruption repeats to the same fingerprint | Two simulations, same seed and same disruption at the same tick, give equal fingerprints after 2000 ticks; without it the fingerprint differs; a snapshot store/restore keeps the applied list | dev |
| Runs without disruptions are unchanged | The existing golden and metamorphic tests pass with their fingerprints unchanged | dev |
| A recorded `.run` with `disrupt` replays | A `ControlledRun` driven by `disrupt mover 4220_1` and `run-to` reaches the recorded fingerprint. Unknown id, unknown kind and a bad index are rejected with a message. | dev |
| Scripted scenario in the bench | `load_scenario` parses `disruptions` and rejects bad entries (fuzz corpus still loads). `kinetra_bench run disruption-smoke.json` completes, and its run applies two disruptions. | dev |
| A failed mover behaves as failed | It gets no new goal, others route around it, the stall detector skips it, and after the repair it takes work again | dev |
| Recovery is measured | `recovery()` on synthetic finish ticks: earlier rate, %, back after, "not yet"; `run_report` and `summary.json` hold the same numbers | dev |
| The window offers it by mouse, keyboard and tap | Graphics tests (headless): select a mover, then a click on the chip, the B key and a touch tap on the chip each break it; the chip takes the pointer; the chip is inside the viewport at 1280×800 and 390×844; its explain card is registered | graphics |
| The recovery panel and end report | Graphics: the panel shows the same text as `recovery()`; the end report has the DISRUPTIONS section only when there are any | graphics |
| Linux and Windows | CI `linux` and `windows`, and the web build's smoke test | CI |

## What and why

Closes #493

Lets the user break a mover or stop a producer while i4sim runs, through a chip beside the selected thing (click, B or tap). The disruption is recorded at a tick boundary so the run repeats exactly, it can be scripted in a scenario for the bench, and the factory's recovery is measured and shown.

## Release video

- **Title card:** A mover breaks down, and the factory works around it
- **Plain narration:** In the middle of a run we tap a mover and break it. The others route around it, throughput drops, and the panel counts how long the floor takes to get back to its old pace.
- **Programmer narration:** A disruption is an input applied at a tick boundary and kept in the simulation's state, so the run with it replays to the same fingerprint. The recovery numbers on screen come from the same function as the end report and `summary.json`.
- Seed 5 on `3840x2400.json`: break `APM4220_1` at about 90 s (at 20 s nothing has finished yet, so there is nothing to compare with), repair it at about 120 s, and film until the panel says "BACK WITHIN 0:01:00" at 150 s; probed headless: 13 finished per minute before, 18 after.

## Verification

Risk level: Full (`verify_impact.py`: `labs/i4sim/CMakeLists.txt` and the presentation files). Last full local run on 17c0137 (after merging main 8f7f22b1): verify with graphics, tidy, check_math, clang-format all pass; CI green on 17c0137.

| Check | Result |
| --- | --- |
| `python3 tools/verify/verify_impact.py --run --graphics --fuzz` (check_docs, check_copies, check_comments; dev build and `ctest -R '(^kinetra_(i4sim\|bench))\|(^kinetra_i4sim_explain:)'`, 440 tests; graphics build and `ctest -L graphics -R 'kinetra_i4sim_graphics\|kinetra_smoke:i4sim'`; the blueprint fuzz target) | passed (the fuzz preset after installing `libclang-rt-18-dev`, which this container lacked; CI fuzzes only on `main`) |
| `python3 tools/math_check/check_math.py --base origin/main` | passed, nothing new (a percentage first used `std::lround`; now `snprintf`) |
| `cmake --preset tidy` and `python3 tools/tidy/tidy_changed.py --base origin/main` | 28 files, 21 runs, clean |
| `clang-format --dry-run -Werror` on every changed C++ file | clean |

New tests: 9 in `simulation_tests.cpp` (tick boundary, right-click and producer toggle recorded, fingerprint repeat and difference, a failed mover stands still and takes no work, scheduled at the first boundary at or after its time, scenario parsing, recovery numbers, a disruption too early to compare) and one for a summary without a `disruptions` key, with the recovery test also checking that `summary.json` writes the same numbers; 4 in `snapshot_tests.cpp` (store/restore keeps both lists, bad lines rejected, several disruptions at one tick boundary, ticks that go back rejected), 2 in `control_tests.cpp` (`disrupt` replays to the same fingerprint, bad arguments rejected), 1 in `bench_adapter_tests.cpp` (the `disruption-environment` floor applies both scripted disruptions), 6 graphics tests in `presentation_tests.cpp` (chip by click, by B, by a tap on a 390×844 phone with the chip ≥ 44 px, inside the viewport and off the panel; labels; recovery panel and end report with "back within"; nothing finished before). The tester added 5 (e4eac0b): schedule order and ties, a time exactly on a tick boundary, recovery against a brute-force evaluation of its definition, the stranded product finishing after the repair, and a snapshot between scheduled disruptions. No existing fingerprint or golden changed. The snapshot heading went from `i4sim-state 3` to `4`; the one test that spells it out follows.

## Review notes

- **Done-when:** recorded and repeating → `simulation_tests` and `control_tests`; bench scenario → `bench_adapter_tests` and `experiments/disruption-smoke.json`; mouse and touch → the graphics tests; recovery visible and measured → panel, end report and `summary.json` from one `recoveries()`.
- **Key prefix on touch:** the chip shows "B  " only when the pointer is not a finger (`Actions.device != Device::touch`).
- **Not in the event log:** a deviation from the plan, see Decisions.
- **A failed mover no longer leaves its shuttle:** the old right-click kept a held mover where it was, and the H-crossing test relies on that; the disruption keeps it the same.
- The chip is placed in both `advance` and `render` through one function, so headless session tests see the same chip as the screen.

- **Tester findings:** (1) the video break moves to 90 s, and the fixture's 20 s break now stands for the "nothing finished before" case, with the producer stop as the case that comes back; (2) "back within" when the return falls in the first window. Both fixed in 7dfe5e0.
- **Reviewer:** blocking, a snapshot refused several disruptions at one tick boundary (a count bound of `ticks + 1`). Fixed in daaabdf, with a store/restore test for three scheduled at 0 s and taps while paused, and one for ticks that go back. The per-frame nit is taken in 6bedf30: the panel carries its lines.

### For the next worker

- `operator_held` is already the failed state. Search for it before adding another.
- `ControlTarget::commands` (Kinetra's `control/interpreter.h`) is how an app adds a recorded command; `control.h` here and Dotio's `replay.cpp` are examples.
- The bench adapter does not apply a floor's `scenario` today. Only its disruptions are passed on, so no experiment changes.
- A key Kinetra lacks is added there first (B came with SMB-M87/Kinetra#613).

Sessions: [worker](https://claude.ai/code/session_01PNJvEq1zhGJGRH7yXQYoAt) · [tester](https://claude.ai/code/session_01PNJvEo5w33xiFNqho74Ppn) · [reviewer](https://claude.ai/code/session_01PNJvEnZi6pRbm9KqphwnZ6) · [orchestrator](https://claude.ai/code/session_01PNJvEooFTC1HSPDcoht783)

Effort: 233.9k tokens written (≈ 357 pages) · 89.6M read · $27.95 at 2026-12 prices, 16:20 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEq1zhGJGRH7yXQYoAt","role":"worker","model":"opus","written":233922,"read":89630748,"usd":27.9455623,"at":"2026-12-20T16:20:00Z","with":["tester","reviewer"],"found":3} -->

https://claude.ai/code/session_01PNJvEq1zhGJGRH7yXQYoAt


---
_Generated by [Claude Code](https://claude.ai/code)_
