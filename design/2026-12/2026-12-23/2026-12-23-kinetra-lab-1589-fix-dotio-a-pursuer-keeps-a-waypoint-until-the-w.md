# fix(dotio): a pursuer keeps a waypoint until the way on is clear

*Pull request [SMB-M87/Kinetra-Lab#1589](https://github.com/SMB-M87/Kinetra-Lab/pull/1589), merged 2026-12-23 from `fix/1561-dotio-keeps-needed-waypoint`.*

## What and why

Closes #1561

It records `3ee2150a`, the merge of SMB-M87/Kinetra#890 on Kinetra `main`. Its base is the train; step 8b (#1569), on which it was built, has merged there.

An enemy beside a wall no longer loses the waypoint that leads around it. `FollowRoute` passes Kinetra's pursuit the same clear test the smoothing uses (`clear_way`: the grid's `navigation().clear` with the enemy's radius), so a waypoint goes only when the way on is clear. When it is not, the waypoint moves to the nearest point of the route within the look-ahead that the enemy can reach (the rule and its limits stand in SMB-M87/Kinetra#890). `FollowRoute` cannot be built for pursuit without a clear test: leaving it out does not compile, an empty one throws.

## What the standstills in the issue's table are

Seeds 1–200, 90 s around a standing player, every smoothed episode traced, on `b29458c8`. The engine's two later fixes change nothing here: with its own settings Dotio plays equal, bit for bit, in 120 of 120 runs (seeds 1–30, four difficulties).


| Cause | Hard, before | Hard, now | Easy, before | Easy, now |
| --- | --- | --- | --- | --- |
| A pursuer lost its waypoint and pushes against a wall (**this issue**) | 2 | 0 | 1 | 0 |
| A recovering enemy near the player looks for a shelter again at every decision and swings between two of them | 91 | 103 | 1 | 3 |
| Enemies hold each other up: nearly always recovering ones on one shelter cell, a few times a jam in a corridor | 25 | 26 | 0 | 0 |
| Episodes (runs) | 118 (62) | 129 (56) | 2 (2) | 3 (2) |

**The total does not go down**, because this issue's cause was 3 of 120 episodes. The two others also occur on the cell-by-cell routes (99 and 26 of 125 on Hard), so smoothing does not cause them; they are #1590 and #1591. On 800 more Hard seeds (10001–10800) the lost waypoint gives 5 episodes before and none now. What is left there are 27 episodes of pursuers in 18 runs, against 14 in 10 before the repair. The reviewer counted 1,600 more seeds (20001–21600): 39 before and 30 now, so 53 against 57 together, and the rise is chance. Pursuers that stand still without a neighbour touching them all the time go from 14 to 1. All 27 were traced: 26 are jams with recovering enemies that come the other way (#1591), and cell-by-cell routes give 16 episodes in 14 runs on the same seeds. With seeds 10801–13200 added the two are close, 64 against 56 episodes in 3,200 runs. One has a fourth cause: its speed and a neighbour carried the pursuer off its line just after planning, and nothing plans again while the player stays in his cell (seed 10408, update 3554). That is #1626; two more on the added seeds look the same, and none of the 56 does, so smoothing still contributes there, for about 2 s each time.

**The issue's finding test is changed, not only turned on.** On seed 5 the repaired run goes another way and later has two enemies on one shelter cell for 3 s, so the old check, over every moving enemy, still fails there. It now counts pursuers only, on five seeds on which the old rule fails; a second new test plays the issue's situation at one wall. Both fail with the old rule. The tester added three: the situation from every side, the drop rule for every state with a route, and 200 trips per state that all arrive.

**The look-ahead point** does cut corners: in about 2 % of the updates on a route the straight line to it touches a wall. No standstill came from it, so it stays as it is.

## What it changes in the records

- `replay_version` is 3. The kept replay plays equal and only gets the new number.
- Recorded again: the seeded fingerprints on smoothed routes, the standard recording and the agent's table (15 of 17 episodes; 6 deaths before and after). The cell-by-cell fingerprints and Evo's exam figure (0.0261) are unchanged.
- The engine's later fixes (`43015ed9` and `e8782b81`) changed no recording.
- **The engine pointer alone changes no recording.** On Kinetra main `7d9b383c` without this repair, 1,398 of 1,400 Dotio, Demo and Evo tests passed; the two failures were 8b's own findings, since repaired there.
- `verdict-routes.json` and `verdict-routes-band.json` take the seeds 7001–7200, gates unchanged. Their one run, [51360211126](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51360211126), passes every gate, so Dotio's default stays smoothed. It judged this branch's Dotio with Kinetra `e8782b81`; what came in since touches no simulation code.

Six scenarios on seeds 1–60, smoothed routes before → now: turning per cell 0.308 → 0.307, peak curvature 1.593 → 1.602, path length 1.126 → 1.123, stuck episodes per run 0.142 → 0.119, updates per second 35,426 → 35,840 (one run, not under the speed lock). The verdict's gates pass on those seeds; they are no verdict.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/optimisation-paths-tuning`).

**On the head, `34995ce6`** (Kinetra `3ee2150a`, Lab `main` `0f8d05cb`), Debug:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, then `ctest --preset dev -R '<verify_impact.py's selection>\|^kinetra_demo\|^kinetra_dotio\|^kinetra_bench_standard'` | 3,851 of 3,852 passed. The one failure is `kinetra_capture_release_stream`, known as #1627: it finds 4 creatures and needs 5. The train with `main`, without this branch, fails it too (1 creature); `main` alone passes |
| Kinetra's tests that `verify_impact.py` names, `dev` | 852 selected: 845 passed, the 7 Mosquitto tests skipped (not installed) |
| Recordings | none changed: the four `kinetra_bench_standard` and the full standard experiments of Dotio and Evo |
| `clang-tidy -p build-tidy` on the seven changed `.cpp` files of Dotio | 7 of 7 clean |
| `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_math`, clang-format on the Dotio files | nothing found |

Not run on this head: the `graphics` presets, the web build, the sanitizers, Release and Windows.

**Before that, on `5ccdb987`** with Kinetra `e8782b81`, the train with `main` `4bdc2b8e` taken in:

| Check | Result |
| --- | --- |
| `verify_impact.py`'s Lab tests, `dev` | 432 of 432 (`main`'s merge into the train made the selection smaller) |
| All of Dotio, Demo and Bench, headless, `dev`, without soak | 1,043 of 1,043 |
| All of Evo, headless, `dev`, without soak | 1,045 of 1,045 |
| Every headless test of Kinetra, `dev`; two suites under `asan`; the engine's `graphics` tests | 2,961 selected: 2,954 passed, the 7 Mosquitto tests skipped (not installed); 53 of 53; 401 of 401 |
| `graphics`: `kinetra_dotio_graphics\|kinetra_smoke:dotio` | 180 of 180 |
| `kinetra_dotio_bench_soak`, `kinetra_dotio_bench_standard`, Release | passed; every run equals the recording |
| `kinetra_dotio_strength_speed`, Release, alone on the machine | passed: levels 2, 3 and 4 add 24.4, 41.5 and 49.2 %, limits 35, 70 and 95 % |
| `asan`: Dotio's tests on routes, pursuit, paths and shelters | 43 of 43 |
| Dotio with the engine of `bc232399` against the new rule, before `main` was taken in: 120 runs of 180 s with its own settings, 120 with the five other smoothings | 240 of 240 equal bit for bit |
| clang-tidy, `tidy_changed.py` | 9 runs clean |
| `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_math`, clang-format 23.1.5 | nothing found |

**Never run:** Windows, and the sanitizers on the other suites.

## Review notes

`mover.heading` in `ai/passing.cpp` points at the route's first waypoint. That one can now lie beside or behind the enemy a little longer: the heading is more than 60° off the steering in 5.4 % of those updates, against 4.0 % before (#1587).

### For the next worker

The tester's and the reviewer's findings are processed, and the verdict has passed. The command `verify_impact.py` prints for `ctest` can hold too many groups and then select no test (#1583): check the count with `-N`.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkbonht58W5q25EkGX) · [tester](https://claude.ai/code/session_01PNJvEoA6K8Ug267E2PpcRb) · [reviewer](https://claude.ai/code/session_01PNJvEmGj7qF63M9Tca6DP5) · [manager](https://claude.ai/code/session_01PNJvEnT7xg5CywpPYRkZrG) · [manager](https://claude.ai/code/session_01PNJvEnYWfkdaq8QwAm6uYp)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEkbonht58W5q25EkGX

Effort: 123.5k tokens written (≈ 190 pages) · 36.3M read · $18.99 at 2026-12 prices, 08:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkbonht58W5q25EkGX","role":"manager","model":"opus","step_model":"opus","written":123533,"read":36268610,"usd":18.99203464,"at":"2026-12-23T08:50:10Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
