# test(i4sim): golden scenarios without SAFETY STOP and under the relief policies, and the recorded standard sweep

*Pull request [SMB-M87/Kinetra-Lab#283](https://github.com/SMB-M87/Kinetra-Lab/pull/283), merged 2026-12-01 from `test/i4sim-safety-net`.*

Step 0 of the i4sim lane of the [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim): the safety net. Part of #241; the issue stays open for the next steps.

## Problem

`SimulationCore`, `MotionStep` and `FactoryController` are about to be split, and contacts and events move to `ContactTracker` and `EventLog`. The split may change no recorded result, and today's recordings do not cover these parts of it:

- No golden scenario runs with SAFETY STOP off, so none has a contact: all ten lines read `collisions=0 contact_ticks=0`. The contact pass of `MotionStep`, its sorted contact list and its `contact` events are pinned by nothing.
- No golden scenario turns on RIGHT OF WAY or MAKE WAY, and no golden line holds the event log.
- The standard sweep with `--events` covers both over 400 runs, but only against the output of an earlier sweep on the same machine, which no later session has.

Goals: a recorded line for movers that touch and one for the relief policies, each failing when its part changes; and the standard sweep with its event logs recorded on `main`, so that every step of the split compares with it byte for byte. Non-goals: any change to i4sim's logic, and the split itself.

## Decisions

The design settled the scope with the user on 2026-11-30: *two more golden scenarios, SAFETY STOP off (with contacts) and the relief policies (RIGHT OF WAY and MAKE WAY), and the standard sweep with `--events` recorded on `main` and compared byte for byte after every step; chosen over also recording a fingerprint in the contact suite*. The choices below fill that in.

| Decision | Choice | Why |
| --- | --- | --- |
| The scenario without SAFETY STOP | `3840x2400`, seed 9, the defaults with `safety_stop` off, 16,000 ticks | Found in the sweep's logs, mode `improved-no-stop`: 16 contacts over 46 ticks, the first at tick 13,555. `test-environment` and `1680x960+` have none in 20,000 ticks under any of the ten seeds |
| The scenario under the relief policies | `4320x2400`, seed 7, the sweep's mode `reciprocal-relief` (Reciprocal, recovery, MAKE WAY, RIGHT OF WAY), 12,000 ticks | MAKE WAY trips are rare: 7 in the 50 runs of that mode. This run has one from tick 9478 to 9915, and eight grants of the right of way before tick 12,000 |
| What the two lines add | After the usual summary: the number of events of each kind the scenario is about, the number of all events, and a fingerprint of every field of every event (`event_log_fingerprint` in `recorder.h`) | The split moves events to `EventLog` and contacts to `ContactTracker`; a moved, changed or reordered event must show where the trajectory stays the same. The ten existing lines keep their format |
| Required before the line compares | Contacts at least five and counted alike by the simulation and the log, no safety stop; at least five grants and ends, at least one MAKE WAY trip started and ended, no contact | A line cannot pin a run in which its subject never occurred (as in #216 and #274) |
| **The form of the sweep's recording, not settled by the design** | A committed digest, `labs/i4sim/sweeps/standard.recording.csv` (400 lines, 41 kB): per run the columns `--compare` compares, the number of events and a 64-bit FNV-1a fingerprint of the event log's bytes. `kinetra_i4sim_sweep --events` writes it as `recording.csv`, and `--recorded FILE` compares a sweep with one | The sweep's raw output is 8.3 MB in 403 files, and an output kept outside the repository does not reach the next session, each of which starts from a fresh clone. The digest names the run that changed; its replay command writes the log. The alternatives are committing the raw logs, or recording nothing and running the sweep on `main` again before every step |

The last row is the one choice the design leaves open. It is additive and reversible: without the file, `--compare` works as before.

The lane's steps after this one, each its own pull request: 1. `model.h` and the component views, `SimulationCore` gone. 2. `MotionStep` into its systems on `Pipeline`, contacts through `ContactTracker` and `EventLog`. 3. The rule-free mechanisms to Kinetra with parameters. 4. `FactoryController` and the names.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The two lines pin their subject and repeat | Both cases fail against an empty line, then pass in a Release and a Debug build with the same line | Targeted |
| A line fails when its part changes, where the ten existing lines do not | Five temporary mutations of the logic against the golden suite | Targeted |
| The recording repeats | The standard sweep four times in Release (four threads and three) and once in Debug, each against the first | Targeted |
| The recording fails on a change | The same five mutations against a part of the sweep with `--recorded` | Targeted |
| `recording.csv` and `--recorded` do what they say | Cases in `kinetra_i4sim_sweep` and the end-to-end script | Targeted, then CI |

## What and why

- `labs/i4sim/tests/golden_tests.cpp`: two cases, `a factory without SAFETY STOP reproduces its recorded summary, contacts included` and `a factory under the relief policies reproduces its recorded summary`; the suite `kinetra_i4sim_golden` has 12.
- `recorder.h`: `event_log_fingerprint()`, over every field of every event, the stall diagnosis and the MAKE WAY outcome included. The pressure suite keeps its own, narrower one, so its 20 lines are untouched.
- `sweep.h`, `sweep.cpp`, `sweep_main.cpp`: `sweep_recording()`, `compare_sweep_recording()`, the file `recording.csv` with `--events`, and `--recorded FILE` (exit 1 on a difference, as `--compare`). `compare_sweep_runs()` and the new comparison share one function; a line may end in a carriage return, and the fingerprint leaves carriage returns out, so a checkout or a log on Windows gives the same recording.
- `labs/i4sim/sweeps/standard.recording.csv`: the standard sweep on `main` at `4e6adbc`, Kinetra at `1bd5404` (#276): 400 runs, 163,474 events.
- `sweep_tests.cpp` and `sweep_end_to_end.cmake`: the recording of a sweep, a changed log, Windows line ends, one run against the whole recording, wrong input; the committed recording has a line per run of `standard.json`, in order; the program reports a changed recording with exit 1 and a missing one with 2.
- i4sim's README and tests README: the two scenarios, `recording.csv`, `--recorded`, and the command every step of the split runs.

The logic does not change: the diff touches no file under `labs/i4sim/src` or `labs/i4sim/include`. `tools/verify/impact.md` needs no row: no suite or executable was added.

## Verification

- `ctest --preset dev -R '^kinetra_i4sim|^kinetra_verify_impact$' -j4`: 265 of 265 pass, the nine soak cases included; the ten existing golden lines and the 20 pressure lines are unchanged.
- Both new cases failed against an empty expected line before their line was recorded; the lines are the same in the Release and the Debug build.
- The standard sweep with `--events`: recorded in Release on four threads with Kinetra at `1bd5404`; a second run compared with `--compare` (`Every run equals the earlier sweep's`); then with `--recorded` on three threads in Release, on four in the Debug build (990 s) and once more in Release after `main` with #276 was taken in: each `Every run equals the recording`. 114 s on four threads against the budget of 150. After `main` at `d541504` was merged in, which moves Kinetra to `825154b` (`RouteFollower`, a new header nothing in i4sim includes yet), the Release sweep again equals the recording and the 265 cases pass again. The same after `main` at `9eb85b3` (Kinetra `976980d`, `SyntheticInput`): the 12 golden cases pass and the Release sweep equals the recording.
- Mutation check, each change made temporarily and reverted; the sweep is the part `--mode reciprocal-relief --mode improved-no-stop --floor 4320x2400 --floor 3840x2400` (40 runs) with `--recorded`:

  | Mutation | Golden cases that fail (of 12) | Differences from the recording |
  | --- | --- | --- |
  | `right_of_way_seconds` 4 to 5 stall windows | 1: relief policies | 137 |
  | `make_way_timeout_seconds` 10 to 1 stall window | 1: relief policies | 23 |
  | `make_way_retry_seconds` 0.15 to 0.3 | none | 16 |
  | The movers of a `contact` event swapped | 1: without SAFETY STOP, by the log's fingerprint alone | 14 |
  | Every tick of a contact counted as a new contact | 1: without SAFETY STOP | 27 |

- `check_docs.py`, `check_copies.py --base origin/main`, `check_math.py --base origin/main`, `clang-format --dry-run` and `git diff --check` are clean.
- Pending: the pull request's CI, which is the Full level (the `.cmake` script counts as a build change) and runs the two lines on Windows with GCC and Clang.

## Review notes

- The retry wait of MAKE WAY is not pinned by the golden case: its run has one trip and one refusal, and no blocker is asked twice. The sweep's recording catches it, which is why every step of the split runs both.
- The two new lines have not run on Windows yet. The ten existing lines hold there, and these use the same recorder; if CI differs, that is a finding about the event log on Windows, not a reason to skip the cases.
- The sweep is not a CTest case (two minutes in Release, sixteen in Debug). Each step of the split runs `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` in a Release build and reports its last line.
- A Kinetra pointer that changes a result on purpose changes the recording too; it is then recorded again in that pull request, as the golden lines are.
- Nothing in this change touches the work of the other lanes (`labs/dotio`, `kinetra::SyntheticInput`).

https://claude.ai/code/session_01X7aQDDuNKHXwRKr3a9NM2v

---
_Generated by [Claude Code](https://claude.ai/code)_
