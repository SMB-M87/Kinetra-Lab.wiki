# feat(control): the labs under the agent channel, with --control-port and headless Demo and Dotio

*Pull request [SMB-M87/Kinetra-Lab#1046](https://github.com/SMB-M87/Kinetra-Lab/pull/1046), merged 2026-12-18 from `feat/425-agent-channel`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Run under `--control-port` | Headless, no window, starting paused; the run prints `Control port: <n>` and serves the socket once per frame | An agent drives a run without a display; paused at the start, nothing runs before the first command |
| Per-lab glue | A `ControlledRun` in each lab's `<lab>/control.h` builds the lab's `ControlTarget` (debug-menu rows, time, tick, inspect, input, log, quit) and its frame | Game rules stay in the lab; the shared `kinetra_lab/control.h` only parses the flag and runs the loop |
| `--inspect` syntax | One object syntax per lab, shared by `--inspect` and the channel's `inspect` (Demo: the agent's home `X,Y`; Dotio: `SLOT-GENERATION`; i4sim: mover id or index) | The same words work in a trace and in a session |
| Headless builds | Demo and Dotio build `kinetra_demo` and `kinetra_dotio` without the runtime, as i4sim and Evo do; their runtime parts sit under `DEMO_RUNTIME` / `DOTIO_RUNTIME` | The headless preset builds and tests the channel |
| Run-to in i4sim | The blueprint session keeps its simulation running while `TimeControl::running_to()` | It paused the simulation whenever the clock was paused, so a run-to never ended |

## What and why

Step 4 of the plan in SMB-M87/Kinetra#422: the labs under the agent channel of SMB-M87/Kinetra#470. Demo, Dotio and i4sim take `--control-port <port>` and run headless under it, answering the channel's commands (`list`, `get`, `set`, `do`, `pause`, `resume`, `step N`, `run-to`, `inspect`, `input`, `log-level`, `quit`) with one JSON line each. Each windowed and headless frame now passes `TimeControl::limit()` to its clock and `ran()` the ticks it ran, so `step N` and `run-to` work in every lab, Evo included. `external/Kinetra` moves to the agent channel (SMB-M87/Kinetra#470).

Closes SMB-M87/Kinetra#425

## Verification

Risk level: Full (`tools/verify/verify_impact.py`: rows of more than one area)

- `cmake --build --preset dev`: warning-free.
- `ctest --preset dev-fast -j8`: 1649 passed.
- `ctest --preset dev-fast -j8 -R 'control|arguments|inspector_trace|inspect'`: 258 passed, with the tester's tests (f94f84f), on Kinetra 76fa21a.
- `cmake --build --preset headless` and `ctest --preset headless -R 'control|arguments|inspect'`: 227 passed.
- `cmake --build --preset graphics` and `ctest --preset graphics -R 'demo|dotio|i4sim|control|launcher'`: warning-free; 1013 passed.
- A scripted session per lab in CTest (`kinetra_demo_control_tests`, `kinetra_dotio_control_tests`, `kinetra_i4sim_control_tests`) pauses, steps, sets, inspects and gets the expected answers through the C++ API, in process; `kinetra_lab_control_tests` drives the flag and the shared loop over a real socket.
- Each executable under the flag, over its socket: `kinetra_demo_control_session`, `kinetra_dotio_control_session`, `kinetra_i4sim_control_session` (`labs/shared/tests/control_session.py`) start it with `--control-port 0`, read `Control port: N`, send `step 1` and `quit`, and check both answers and exit 0 (dev and headless presets: passed; Linux and macOS only, like Lab's other Python tests). `ctest --preset dev-fast -R 'control_session|control-port'`: 12 passed.
- clang-format `--dry-run --Werror` on the changed files; `cmake --preset tidy` + `python3 tools/tidy/tidy_changed.py --base origin/main`: 12 runs clean.
- `python3 tools/math_check/check_math.py --base origin/main`, `python3 external/Kinetra/tools/check_docs.py`, `python3 external/Kinetra/tools/check_copies.py --base origin/main`: clean. `pytest tools/verify/tests`: 32 passed.
- Not run here: the Windows build (CI's job).

## Review notes

- Merge after SMB-M87/Kinetra#470; `external/Kinetra` points at Kinetra's main at the merge of SMB-M87/Kinetra#470 (6249196); origin/main merged in (a4435d3), full `ctest --preset dev-fast -j8`: 1683 passed.
- `default_agent_count` moved from `demo/presentation/session.h` to `demo/scenario.h`, so the headless build has it.

### For the next worker

- `--control-port` runs only headless: a windowed run under the channel (serving the socket from the app's frame) is not built, and so has no graphics test. A follow-up if an agent must see the window.
- Dotio's headless run takes no `input`: its `read_commands` lives in the presentation layer. Demo's does.
- Evo has no inspector and no `--control-port` yet; it is step 7 (SMB-M87/Kinetra-Lab#993). Its frame already passes `limit()` and `ran()`.
- `snapshot` is left out for step 5 (SMB-M87/Kinetra#426).
- A loop that calls only `TimeControl::mode()` never ends a run-to: pass `limit()` to the clock and the ticks it ran to `ran()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm9YWT4T4pSnDKca7K) · [tester](https://claude.ai/code/session_01PNJvEmJ5TyLUzPe3MxVsA6) · [orchestrator](https://claude.ai/code/session_01PNJvEoTChtJyKwaVJ92ho4)

Effort: 194.8k tokens written (≈ 300 pages) · 65.9M read · $20.78 at 2026-12 prices, 18:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm9YWT4T4pSnDKca7K","role":"worker","written":194843,"read":65850790,"usd":20.7778907,"model":"opus","at":"2026-12-18T18:59:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
