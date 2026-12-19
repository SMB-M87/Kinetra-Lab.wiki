# feat(labs): --record and --replay with a recorded run per lab

*Pull request [SMB-M87/Kinetra-Lab#1114](https://github.com/SMB-M87/Kinetra-Lab/pull/1114), merged 2026-12-19 from `feat/427-run-record`.*

## Problem

Lab's part of SMB-M87/Kinetra#427 (step 6 of the workbench plan, SMB-M87/Kinetra#422, decision D6). The plan and its decisions R1 to R9 are in SMB-M87/Kinetra#580, which this pull request builds on: Kinetra's `RunRecord`, `RunRecorder` and `replay()`. Here, the flags, the helpers in `labs/shared`, and a recorded run per lab in its tests.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the flags work (R7) | `--record FILE` with `--control-port` in Demo, Dotio and i4sim; `--replay FILE [--to TICK]` without a window or port, taking seed and configuration from the record; `--replay IN --record OUT` records afresh: same commands, new fingerprints, exit 0 even on a divergence | The controlled run is where an agent sees a bug; re-recording is how a committed record follows an intended change of behaviour |
| The shared part | `labs/shared/include/kinetra_lab/record.h`: the flags, `check_record_options`, `read_record` (kind and version), `RecordFile`, and templates over a `RecordedRun` (`target`, `time`, `frame`, `ticks`, `fingerprint`, `quit_flag`): `control_and_record` and `replay_and_report`. Each lab's `ControlledRun` gains `time()`, `ticks()` and `fingerprint()`. `control_and_record` binds the port before it opens the record, so a port that is taken leaves an old record as it was | Each main adds only how its run is built from the record's `config` lines |
| i4sim's ticks | `ControlledRun::ticks()` counts the run's ticks and only rises: a restart (`input tap r`, a showcase that repeats) builds a new simulation at tick 0, and the count adds its ticks on top. `run-to` still reads the simulation's own tick. The frame that ends the run because no blueprint is loaded records nothing | The recorder refuses a tick that goes back (review of `3b81ee49`) |
| Configuration (R9) | Demo `scenario` (its lowercase name, new `scenario_name`), Dotio `difficulty` (new `difficulty_word`), i4sim `blueprint` (the path as given) and `ups` | The words the flags already take, so a record reads like the command line that made it |
| The CTest helper (R6) | `kinetra_lab_add_replay(<name> <target> <record> <tick>)` in `labs/CMakeLists.txt`, run from the source root, passing on exit code 0, which only a passed replay gives (a crash after the JSON line fails); `kinetra_lab_add_record_session` runs `labs/shared/tests/record_session.py` | Accepted by the orchestrator: the flags are Lab's (D8), a deviation from #422's text, which put the helper in Kinetra |
| Test names | `kinetra_<lab>_control_replay:<record>` and `kinetra_<lab>_control_record_session` | They fall under the patterns of the control and lab rows of `tools/verify/impact.md` that already exist, so no catch-all row changes what `verify_impact.py` selects for other paths |
| Evo (R8) | No flags; a C++ recorded run (`kinetra_evo_record_tests`). The orchestrator's answer: as proposed; step 7 (SMB-M87/Kinetra-Lab#993) settles the flag's name first, [comment there](https://github.com/SMB-M87/Kinetra-Lab/issues/993#issuecomment-7872645263) | `--record FILE.gif` is Evo's GIF capture today |
| Records | `labs/demo/tests/records/terrain-7.run` (305 frame lines of 309 frames), `labs/dotio/tests/records/hard-11.run` (252 of 255), `labs/i4sim/tests/records/1680x960-5.run` (255 of 256), recorded over the socket and recorded again with the same commands when frame lines took the run's frame numbers: every tick and fingerprint is unchanged; `text eol=lf` in `.gitattributes` | A few hundred frames each, the orchestrator's bound. The same file must pass on Linux and Windows CI |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| In each lab, a replay to tick N gives the recorded fingerprint (done when) | `kinetra_demo_control_replay:terrain-7` to 250, `kinetra_dotio_control_replay:hard-11` to 200, `kinetra_i4sim_control_replay:1680x960-5` to 200; `kinetra_evo_record` to 240 | Lab |
| A run recorded over the socket replays in the same build, to a tick and to its end | `kinetra_<lab>_control_record_session` (Linux, like the control session) | Lab |
| A run at a UPS below the frame rate replays: the frames left out still move the tick clock | `kinetra_demo_control_record_session:slow` and `kinetra_dotio_control_record_session:slow` (`set <lab>.simulation.ups 30`), `kinetra_i4sim_control_record_session:slow-restart` (`input tap q`) | Lab |
| An i4sim run that restarts keeps recording and replays | `kinetra_i4sim_control_record_session:slow-restart` (`input tap r` while paused, on a blueprint without a scenario so the restart stays paused) | Lab |
| The helpers record, replay, re-record; a changed run fails and re-records; wrong lab, version, seed or config refused | `kinetra_lab_record_tests` | Lab |
| The flags refuse what cannot run | `kinetra_demo_arguments:` `to-without-replay`, `replay-control-port`, `record-without-run`, `replay-missing`, `replay-seed`; Dotio's and i4sim's `replay-missing` and `replay-difficulty`/`replay-blueprint`; i4sim's `replay-elsewhere` (a relative blueprint read from another directory names where it was looked for); `kinetra_lab_record` | Lab |
| An Evo replay that runs one tick too many at tick 50 names frame 49 and reason `tick` | `kinetra_evo_record` | Lab |

## What and why

Part of SMB-M87/Kinetra#427 (closed by SMB-M87/Kinetra#580).

An agent that drives Demo, Dotio or i4sim over the control port can now keep the run with `--record FILE` and play it again to the tick where it went wrong with `--replay FILE --to TICK`; the answer is one JSON line that names the first divergent frame and tick. `--to TICK` counts the run's ticks, which in i4sim keep rising across a restart, while `run-to` and the channel's answers count the simulation's own tick, which a restart sets back to 0. A record committed under `labs/<lab>/tests/records/` and a `kinetra_lab_add_replay` line make that run a test. Kinetra points at `feat/427-run-record`; this merges after SMB-M87/Kinetra#580, and the pointer then records Kinetra `main`'s merge commit.

Tried by hand: a Demo record replays whole and to tick 160, is short past its end (exit 1), finds a fingerprint changed by hand at its frame 200, and `--replay bad --record new` writes a record that replays and equals the original. Demo's first paused frame changes the fingerprint without a tick, and the recorder keeps it (R1).

## Verification

Risk level: Full (`verify_impact.py`: shared and every lab's `main.cpp`, and the pointer; a change across both repositories). On `c2e1c5e9` (pointer at Kinetra `db51f94c`):

- `cmake --build build-dev` (preset `dev`), every target: no warnings. `ctest -LE graphics`: 1 825 passed.
- The six `kinetra_<lab>_control_record_session` tests and three `control_replay` tests, 15 times over in parallel: passed.
- clang-format 23.1.5 on the changed `.h` and `.cpp`; `tools/tidy/tidy_changed.py --base origin/main`: 7 runs clean.
- `check_math.py --base origin/main`: nothing new; Kinetra's `check_comments.py --root . --base origin/main`: clean. `tools/verify/tests`: 33 OK.
- Kinetra (`code`, SMB-M87/Kinetra#580): 1 624 passed, `kinetra_record` 31 cases.
- Windows: CI's `windows` job replays the same three records.

## Review notes

### For the next worker

- A record test's name must fall under an existing row's pattern (`kinetra_<lab>_control…`), or a new row of `labs/<lab>/**` changes what `verify_impact.py` selects and its own tests fail.
- A session that sends `resume` before `run-to N` races the run past N: drive a recorded session with `step` and `run-to` only.
- A recorded session that restarts i4sim needs a blueprint without a scenario: a showcase restarts running, and the ticks before the next command depend on timing.
- To follow an intended change of a lab's behaviour: `kinetra_<lab> --replay labs/<lab>/tests/records/X.run --record new.run`, then replace the file.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm9EREAG7DsdsRmnhH) · [tester](https://claude.ai/code/session_01PNJvEnAXpU68MN9H1uhTYx) · [orchestrator](https://claude.ai/code/session_01PNJvEpQR3r2sdmt4QKKZ4H)

Effort: 219.7k tokens written (≈ 338 pages) · 74.8M read · $23.26 at 2026-12 prices, 20:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm9EREAG7DsdsRmnhH","role":"worker","written":219739,"read":74787700,"usd":23.26,"model":"opus","at":"2026-12-19T20:46:41Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
