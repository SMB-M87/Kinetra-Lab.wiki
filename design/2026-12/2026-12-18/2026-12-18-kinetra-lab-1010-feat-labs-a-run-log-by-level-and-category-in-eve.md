# feat(labs): a run log by level and category in every lab (#402)

*Pull request [SMB-M87/Kinetra-Lab#1010](https://github.com/SMB-M87/Kinetra-Lab/pull/1010), merged 2026-12-18 from `feat/402-run-log-lab`.*

## What and why

Part of SMB-M87/Kinetra#402

Step 1b of the plan in SMB-M87/Kinetra#422 ("Step 1: a run log by level and category"), the Lab part: every Lab executable keeps a log of its run over Kinetra's `kinetra::Log` (merged in SMB-M87/Kinetra#442), so a bug hunt starts from a log instead of a print statement.

- **`labs/shared`:** `kinetra_lab/run_log.h` (in `kinetra_lab_storage`): `log_argument()` reads `--log DIR|data` and `--log-level [CATEGORY=]LEVEL` the same way in every executable; `RunLog` owns the run's log, a file per run (`<lab>-<seed>-<YYYYMMDD-HHMMSS>.jsonl`, `-2`, `-3` on a clash; `--log data` is `<data folder>/logs`) with JSON lines at the given levels, and warnings and errors on stderr as before. It writes `<lab>.run` `started` with the seed and the file.
- **Every executable** (`kinetra`, `kinetra_demo`, `kinetra_dotio`, `kinetra_i4sim`, `kinetra_evo`) takes the flags, writes `<lab>.run` `configuration` (and `ended` headless), passes the log to `kinetra::Runtime` (its warnings land in it) and to `launcher::Options::log`, so every lab session a window starts writes `<lab>.session` `started` with its configuration and seed.
- **A lab's own events:** i4sim's event log goes to `i4sim.events` in `--ticks` runs (`i4sim::log_entry()`, recording turned on only when the category takes `info`); Evo's observatory writes each chronicle event to `evo.observatory` as well as to `events.jsonl` (its files stay), each observation at `debug`, and the rift's opening to `evo.world`; Demo's and Dotio's `--inspect` runs log the agent's or enemy's coming and going.
- **D7:** `kinetra_bench run ... --log DIR` gives each run of a lab whose adapter takes a log (i4sim, through `MotionRunOptions::log`) its own log file; measured below.
- **The Kinetra pointer:** main already records Kinetra de20a16 and later (26356c7, through the pointer pull request #1006), merged in.

## Decisions

From the plan: D4 (levels, categories `<lab>.<topic>`, the tick on every line, JSON lines per run in a folder plus readable lines on stderr), D7 (off until `--log`, cost measured), D8 (flags, file names and folders in `labs/shared`; the mechanism stays Kinetra's).

| Decision | Choice | Why |
| --- | --- | --- |
| Without `--log` | No file; stderr keeps warnings and errors, at `warn` as the runtime's own log did | D7: off until a flag turns it on; nothing changes for a person's run |
| `--log data` | `<data folder>/logs`, as `--data memory` names a store; `./data` names a folder | The plan's `<data>/logs` without a second flag |
| A record's tick | The tick a headless run is in, equal to the tick its events carry (i4sim after its tick, Evo before), checked by tests; 0 in the windowed session | The engine's launcher loop does not hand ticks to the log; following them is for a later step |
| i4sim's windowed session | Logs its start and configuration, not its events yet | Its session owns the simulation; plumbing the log into every session is wider than this step. Agents run `--ticks` |
| The bench | `--log DIR`, taken only by an adapter whose `run` accepts a `kinetra::Log *` (i4sim); another lab refuses it | Measures the cost where events flow, without changing Dotio's and Demo's adapters |

## Verification

Kinetra-Lab (`lab`):

- `python3 tools/verify/verify_impact.py`'s dev targets built; `ctest --preset dev-fast -j8 -R <its regex plus ^kinetra_lab_run_log:>`: 1172 tests, all passed after one fix of my own new i4sim test (a floor without events); then the changed ones again after merging main: 28 passed.
- `cmake --build --preset graphics` of the impact table's graphics targets and `ctest --preset graphics -L graphics -R <its regex>`: 145 passed. By hand: `kinetra --variant dotio --frames 30 --log DIR` and `kinetra_dotio --frames 30 --log DIR` write `started`, `configuration` and `dotio.session started`.
- clang-format 23.1.5 on every changed `*.h` and `*.cpp`; `cmake --preset tidy` and `tidy_changed.py --base origin/main`: 15 files clean; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the 13 changed sources: clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`, `unittest` of `tools/verify/tests`: pass.

**D7, the cost in `kinetra_bench`** (release build, `labs/i4sim/experiments/standard.json --seed 1 --jobs 4`, 40 runs, alternated, best of five):

| Log | Wall time | Written |
| --- | --- | --- |
| off (no `--log`) | 13.2 s | — |
| on (`--log DIR`, JSON lines at `info`, every event) | 13.2 s | 13,995 lines, 1.9 MB |

The difference is below the run-to-run spread (13.2 to 13.5 s on both sides).

**Tests:** `kinetra_lab_run_log_tests` (options, the file name, JSON lines and levels, a file per run, stderr). i4sim: a run with its log at `trace` gives the same result columns and events, and one record per event at the event's tick. Evo: an observatory with a log at `trace` writes the same files and the same world, and each line of `events.jsonl` as a record at its tick. Demo and Dotio pass no log into their simulations, so their fingerprints cannot change through it.

## Review notes

- `launcher::Options` gained `log`; the wrap that logs a session's start sits beside the MY DATA wrap in `applications()`.
- Evo's special modes (`--speed-table`, `--tournament`, `--hold-school`, ...) return before the run log is made; their strict argument counts refuse `--log`.
- Not done: Kinetra's `docs/workbench.md` is unchanged; Lab's usage lives in `labs/README.md#run-log`.

### For the next worker

- Categories so far: `<lab>.run` (`started`, `configuration`, `ended`), `<lab>.session` (`started`), `i4sim.events`, `evo.observatory`, `evo.world`, `demo.inspect`, `dotio.inspect`, `launcher.run`; the engine's `runtime.window`, `runtime.pacer`.
- A run's file: `<folder>/<lab>-<seed>-<YYYYMMDD-HHMMSS>.jsonl` (`kinetra_lab::log_file_name()`); the program owns its `RunLog` and passes `kinetra::Log &` down.
- The windowed sessions do not set the log's tick or log their events yet: the place for that is where a session ticks its simulation.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpxb4is9ZwEbcNh3xw) · [manager](https://claude.ai/code/session_01PNJvEkKci9rwyVzQF4SpbU)

Effort: 94.2k tokens written (≈ 145 pages) · 51.9M read · $14.38 at 2026-12 prices, 13:07 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpxb4is9ZwEbcNh3xw","role":"worker","written":94175,"read":51859100,"usd":14.3786753,"at":"2026-12-18T13:07:41Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
