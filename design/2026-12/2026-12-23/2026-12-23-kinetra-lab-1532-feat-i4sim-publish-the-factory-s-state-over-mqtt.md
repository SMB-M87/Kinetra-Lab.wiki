# feat(i4sim): publish the factory's state over MQTT

*Pull request [SMB-M87/Kinetra-Lab#1532](https://github.com/SMB-M87/Kinetra-Lab/pull/1532), merged 2026-12-23 from `feat/484-mqtt-publish`.*

## Problem

i4sim cannot be followed from outside. Step L3 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1494) sends its state to an MQTT broker (a program that passes messages on); nothing comes in yet.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where it lives | A target `kinetra_i4sim_network` with `StatePublisher` (the simulation to messages, through `kinetra::mqtt::Messenger`) and `MqttLink` (the client, the clock, the log, leaving). Only `main.cpp` links it | Logic, controller and presentation stay without a network, and tests use the messenger in memory |
| The window | The session shows its floor to an observer after each frame, also on the blueprint screen and while paused; `launcher::Options` carries the observer to a session opened later | The session needs no network, and the connection stays alive on every screen of i4sim |
| Speed without a window | With `--mqtt`, `--ticks` and `--control-port` run at `--ups` ticks per second. A slow tick is made up for, a pause longer than 0.1 s is not. Slow motion on the control port is slow in real time too | The plan's *Speed* decision |
| `publish` returns false | The message is not queued. Its topic stays marked, and the next update sends that topic's newest state. The status goes first; the others continue where the broker stopped taking | Old positions have no value, nothing piles up, and no topic starves |
| A mover, station or order that ends | Its retained message is cleared with an empty message. A completed order is told once more, not retained, before that | Otherwise a broker shows every order ever made |
| A clearing lost with its connection | Sent again after a reconnect when it is less than a minute old | QoS 0 confirms nothing; the client notices a dead connection within about 20 seconds |
| A clean exit | "gone" first, then the clearings, then the goodbye, for at most a second. What does not fit is tried again within that second. When not all of it got through, no goodbye is sent, so the last will says it. Ctrl-C or a request to end (SIGINT, SIGTERM) stops a run without a window after its tick and leaves in the same way; its exit code is 128 plus the signal, and `--output` writes no summary. A second signal does not cut the goodbye off, because `timeout` and other wrappers send two at once; a third one ends the program at once | The status never stays "online", and Ctrl-C is the usual way to end such a run |
| `--mqtt-name` | 1 to 64 bytes, `main` when not given. In topics `/ + # %`, control characters and the code points Unicode sets aside (noncharacters) are escaped, as in `%2F`; a name with the last two kinds is refused, because Mosquitto closes the connection on them | One name is one i4sim: the client identifier follows from the name, escaped in the same way because access rules in a broker can name it, so a restart ends the old connection before its last will can overwrite the new status |
| `--replay` | Refuses `--mqtt` | A replay takes everything from its record |

### Messages

All under `kinetra/i4sim/<name>/`, all retained, all with `"v": 1`.

| Topic | Fields | Sent |
| --- | --- | --- |
| `status` | `state` (`online` or `gone`), `floor`, `seed`, `steps_per_second`; the last three are null on the blueprint screen and absent in `gone` | On change, and as the last will |
| `mover/<id>/state` | `position` (x and y in mm), `status` (`held`, `corridor_retreat`, `passing_detour`, `unreachable`, `allocated`, `available`), `order` (number or null) | On change, at most twice per second |
| `station/<id>/state` | `queue` (order numbers, the one being worked on included), `stopped` | On change, at most twice per second |
| `order/<n>/state` | `state` (`waiting`, `transporting`, `queued`, `processing`, `completed`), `step` (steps finished), `mover` (id or null) | On change |
| `totals` | `made`, `per_hour` (whole number), `waiting` (orders in `waiting`) | On change, at most once per second |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The run stays the same | Fingerprints per tick, `summary.json` with and without `--mqtt`, a recording made with `--mqtt` and replayed without | `kinetra_i4sim_network`, `kinetra_i4sim_arguments:output`, `kinetra_i4sim_control_record_session:mqtt` |
| Valid JSON with these fields | Every message of 9000 ticks, and the last ones against the simulation | `kinetra_i4sim_network` |
| On change, reconnect, clearing, leaving, a broker that takes little | The messenger in memory and a narrow one | `kinetra_i4sim_network` |
| A silent broker | A socket that never answers | `kinetra_i4sim_network` |
| Ctrl-C | The program against a small broker, with `--ticks` and with `--control-port`; not on Windows | `kinetra_i4sim_interrupted` |
| Wrong address, port or name | Refused at the start | `kinetra_i4sim_arguments:mqtt-*` |

## What and why

Part of #484

`kinetra_i4sim --mqtt ADDRESS[:PORT] [--mqtt-name NAME]` sends the floor's state to a broker. Off by default. The web build refuses it with the client's text; there is no new screen, menu row or control.

What the wiki must teach a reader: how to start a broker and follow a floor with `mosquitto_sub -t 'kinetra/i4sim/#'`; the table of messages above; that an empty message means "gone from the floor"; that a consumer reads `status` first; that a run without a window goes at real time with `--mqtt`; and that one name belongs to one i4sim. After a crash the last will changes only `status`, so the other topics keep their last state until an i4sim with that name and floor runs again; a different floor under that name does not clear them. A window that a signal ends leaves cleanly, like one that is closed. Status `gone` says that they are old.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/i4sim-mqtt`)

| Check | Result |
| --- | --- |
| `cmake --build --preset dev` and `ctest --preset dev -R` with the targets and expression that `verify_impact.py` prints | Passed, 956 tests |
| The same for `--preset graphics` (offscreen, software Mesa) | Passed, 176 tests |
| The same in `external/Kinetra`, `--preset dev` | Passed, 199 tests |
| `tools/tidy/tidy_changed.py`, `clang-format --dry-run --Werror` on the changed files | Clean |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_math.py`, `check_logic_io.py` | Clean, no new allowlist line |

A restart of the computer cut the `dev` run off after 947 of its 956 tests, so the rest ran afterwards. In that first run all 21 `kinetra_i4sim_pressure` tests failed on a missing file: with `CCACHE_BASEDIR` set, ccache makes `__FILE__` relative, and these tests look for their floors beside it. Built without ccache, the same tests pass.

After the reviewer's first look, on 45e4bc98, with Lab's `main` and Kinetra's network train f0d1189b merged in:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`; `ctest --preset dev -R` on i4sim's suites, the bench, the launcher, Lab's shared suites and `kinetra_verify_impact` | 910 of 911 passed. `kinetra_bench_guarantee_mutation:demo` fails, as it does on Lab's `main` with Kinetra's `main` and without this change; #1546 describes it, and new seeds are on their way |
| `headless`: `kinetra_i4sim_arguments` and `kinetra_i4sim_interrupted` | Passed, 21 tests |
| `kinetra_i4sim_interrupted` without the handler for Ctrl-C | Fails |
| `tidy_changed.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_math.py`, `check_logic_io.py` | Clean |
| By hand, with Mosquitto: `run-to 600` at `--ups` 200 after 0, 1 and 2 `tap q` | 3.0, 6.0 and 12.0 s |
| By hand: `--ticks 800` at 200 with a stop of 2 s in it | 5.9 s, so the stop is not made up for |

After the reviewer's second look, on c154d1af, which changes only `main.cpp` and `interrupted_run.py`:

| Check | Result |
| --- | --- |
| `dev`: every test that starts the program with `--mqtt`, its arguments, control sessions and replay, and `kinetra_i4sim_network` | Passed, 54 tests |
| By hand, with Mosquitto: 20 runs ended by two SIGTERM at most 1 ms apart, and 40 runs ended by `timeout 0.5` | Each run left only `status`; exit code 143 after two SIGTERM |
| `tidy_changed.py`, `clang-format`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_math.py`, `check_logic_io.py` | Clean |

i4sim's other suites do not link `main.cpp` and were not run again. The graphics preset was not run again on this code; no test covers slow motion in `ShownRun`, which is in `main.cpp`.

After the tester's findings, on ef0a3d9d:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`; `ctest --preset dev -R` on i4sim's suites, the bench, the launcher and `kinetra_verify_impact` | Passed, 641 tests |
| `tidy_changed.py`, `clang-format`, `check_copies.py`, `check_comments.py`, `check_math.py`, `check_logic_io.py` | Clean |
| `check_docs.py` | One problem, not from this branch: `docs/media/README.md` links to a heading that the wiki's page Tools-capture no longer has |
| `run-to` over `--control-port` with a real Mosquitto: `1680x960+.json` at `--ups` 200, 1000 and 5000; `8640x4800.json` at 200 | 202, 1012, 5078 and 202 ticks per second |

The graphics preset did not run again after this fix, which does not touch the window.

By hand against Mosquitto 2.0.18 on this computer, before that fix:

- All topics arrived. After a clean exit only `status` was left, with `gone`.
- `kill -9`: the last will arrived at once. A restart under the same name showed `online`.
- The broker stopped (`SIGSTOP`) for 12 s, then killed and started again 1 s later: 6000 ticks at 200 per second took 30.0 s, i4sim reconnected by itself and left cleanly.
- The broker stopped before the exit: the program ended after its one second, and `gone` arrived when the broker went on.
- `8640x4800.json` at `--ups 2000`: no message was refused.
- A `--control-port` run with a broker, recorded, replayed without it: passed.
- The window (offscreen) for 200 frames on a floor and 60 frames on the blueprint screen: online, state, gone.

Not run: the web build, Windows and macOS builds, the sanitizers, a broker on another computer, and a window on a real desktop. `network_tests.cpp` and `interrupted_run.py` cover `MqttLink`'s connection and goodbye with a small broker that answers; Mosquitto itself was only used by hand. On this train step CI runs only its light checks.

## Review notes

- `presentation_tests.cpp` checks the type of `create_session`, so its new last parameter is added there.
- The first commit records Kinetra's network train (`integration/network`, SMB-M87/Kinetra#222); the pointer returns to Kinetra `main` at the end of the train.

### For the next worker

- L4: `MqttLink::update` drops what `poll` returns; that is the place for bids. Kinetra's own broker can then stand in for the small one in the tests.
- L5: `MqttLink` is made in `main.cpp` and reaches the session as an observer; switching on and off while running needs an owner beside the session. On the launcher's menu, outside i4sim's own screens, nothing polls, so the broker says `gone` after about 20 s.

Sessions: [manager](https://claude.ai/code/session_01PNJvEm3b5pwnZavKqzh9tm), then [its successor](https://claude.ai/code/session_01PNJvEmRgNdN31f2WC5H3bW) · step L3: subagent of the manager · [tester](https://claude.ai/code/session_01PNJvEo8ZY6jdqSyVzrkBqs) · [reviewer](https://claude.ai/code/session_01PNJvEoSJ8ypNBc59JKX6xf) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
