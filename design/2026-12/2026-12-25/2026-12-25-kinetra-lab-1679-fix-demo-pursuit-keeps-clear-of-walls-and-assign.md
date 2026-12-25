# fix(demo): pursuit keeps clear of walls and assigned slots are followed; the default stays

*Pull request [SMB-M87/Kinetra-Lab#1679](https://github.com/SMB-M87/Kinetra-Lab/pull/1679), merged 2026-12-25 from `feat/247-demo-default`.*

## Problem

Step 8a of #1430 was to make smoothed routes, followed by pursuit, and assigned slots Demo's default. The verdict on that default was fixed beforehand and ran once, and it missed two gates. On the way, two faults in these selectable paths came up, and one in what Evo learns from Demo.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Demo's default | Stays as today: cell-by-cell routes, the first visible waypoint, fixed slots | The verdict missed on turning and peak curvature; the gates do not change after their result is seen |
| Smoothed routes and pursuit | Stay selectable in `PathSettings` and in an experiment | #247 asks for selectable methods |
| Assigned slots | Stay off | They were judged only together with the routes, so they need a verdict of their own |
| Flow fields | Stay off | Step 3 missed one of its gates; nothing here changes how they steer |
| #1664, an empty route in a narrow corridor | Filed, not repaired here | It also stays after switching to the old routes in the case that was seen, so smoothing does not look like the cause |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Today's game is unchanged | Every pinned recording of Demo and Evo, none recorded again | `dev`, `graphics` |
| Pursuit does not steer through a wall | An agent pressed against a doorway's wall arrives at 60, 120 and 240 ticks per second; Doorway completes 42 legs at 60 and 480 | `dev`, `graphics` |
| An agent follows its assigned slot from the start | One agent far from its slot; Fleet and Swarm hold their slots for 40 s | `dev`, `graphics` |
| A lesson points where the agent steers | The steering point against the next tick, and against the lessons of Maze | `dev`, `graphics` |
| A lesson points where an agent on a flow field steers | The steering point against the next tick in Bottleneck; a snapshot keeps it | `dev`, `graphics` |
| A body beside a wall is clear along and off it, and not into it | A circle, a box with its long side on the wall (gaps 0, 0.2 and 0.35, straight and turned wall) and a triangle; a box is not clear into a wall ahead that its corner or its turn reaches | `dev`, `graphics` |
| Pursuit's clear test costs an agent no allocation per tick | Counted allocations with pursuit on, at most those with it off (11,465 each) | `dev`, `graphics` |

## What and why

Part of #247, step 8a of the plan in #1430. Its base is the train `integration/optimisation-paths-tuning`.

**Demo's default stays as today.** This pull request brings the repairs, their tests and the experiment files, not a new default.

[Bench run 51402481928](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51402481928), one run, no rerun: today's game against smoothed routes, pursuit and assigned slots together, both with today's motion. Seeds 101–130, Rally's legs on 101–220. It ran on `996c45b3` plus one commit with the experiment files, so before the default was put back and before the train was merged in.

| Figure | Change, 95 % interval | Gate | Result |
| --- | --- | --- | --- |
| Turning on routes | −4.7 % [−5.3, −4.0] | better beyond 5 % | **miss** |
| Peak curvature on routes | −10.4 % [−11.5, −9.4] | better beyond 10 % | **miss** |
| Path length | −0.9 % [−1.0, −0.8] | not worse, 1 % | passes |
| Contacts, all scenarios | −16.0 % [−22.4, −9.5] | better beyond 5 % | passes |
| Legs in Rally | −3.3 % [−4.9, −1.8] | not worse, 5 % | passes |
| Legs elsewhere, per scenario | Corridor +25.0 %, Bottleneck +17.6 %, Maze +7.0 %, Chaos −0.7 % [−2.1, +0.7], the rest 0 | not worse, 5 % | passes |
| Distance to the slot | Fleet −21.6 %, Swarm −59.1 % | not worse, 5 % | passes |
| Deep overlaps | 0 | 0 | passes |
| Contacts in Rally | 7.9 → 11.5, +45.7 % [+36.5, +54.4] | none | reported |

**Two repairs, both on paths that are off by default:**

1. **Pursuit steered through a wall.** When avoidance presses an agent against a wall, its route starts with a point off that wall. Pursuit counted that point as passed, because it lies within the look-ahead. Demo now gives Kinetra's pursuit a clear test that sweeps the agent's bounding circle past the terrain. For a box or a polygon that circle can overlap a wall the body only stands beside; such a wall blocks only motion towards it, while a wall the circle does not touch yet blocks with the full circle. The test runs only when pursuit is on, and where no wall is near the way it allocates nothing.
2. **An agent on its way to an assigned slot was not sent after it.** The follow script sent it once and then tracked only agents that already hold their slot. It now sends every agent that does not hold yet, as with fixed slots.

**Evo's lessons from Demo** now take the point the agent steers to, `Simulation::steering_point`, instead of the route's first waypoint. That is Demo's lesson of #1587; its other readers stay open. For an agent on a flow field that is the way the field sent it last. With today's default every pinned recording of Evo still matches.

**Experiments:** the tuning of the motion on these paths and the three verdict files. Their descriptions say what was judged and that it missed.

## Verification

Risk level: Full (`python3 -B tools/verify/verify_impact.py --base origin/integration/optimisation-paths-tuning`: rows of more than one area)

On `1d2204cc`, which holds the merge with the train at `c9376954`. `<targets>` and `<regex>` are the ones that command prints for the rows of Demo and Evo.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev -j3 --target <targets>` | passed, no warnings |
| `ctest --preset dev -j3 -R '<regex>'`, with the `long`, `slow` and `soak` tests | 1,419 of 1,419 passed |
| `cmake --build --preset graphics -j3 --target <targets> kinetra_demo_presentation_tests kinetra_evo_presentation_tests` | passed, no warnings |
| `ctest --preset graphics -j1 -R '<regex>\|kinetra_demo_graphics\|kinetra_smoke:demo\|kinetra_evo_graphics\|kinetra_smoke:evo'` | 1,556 of 1,556 passed, run by the [second review](https://github.com/SMB-M87/Kinetra-Lab/pull/1679#pullrequestreview-6505205397) in two parts: 1,419 without the label `graphics` (`-j3`) and the 137 with it (`-j1`, under `xvfb-run` with `LIBGL_ALWAYS_SOFTWARE=1`) |
| `clang-format --dry-run --Werror` on the changed `*.h` and `*.cpp` | clean |
| `python3 -B tools/tidy/tidy_changed.py --base origin/integration/optimisation-paths-tuning --jobs 1` | clean on `bce3dbad` (15 runs); the files changed since, with `--base bce3dbad --jobs 3` on `1d2204cc` by the second review: 3 runs, clean |
| `python3 -B tools/math_check/check_math.py --base origin/integration/optimisation-paths-tuning` | nothing new |
| `python3 -B tools/logic_io/check_logic_io.py --base origin/integration/optimisation-paths-tuning` | nothing new |
| `python3 -B external/Kinetra/tools/check_docs.py` | all links resolve |
| `python3 -B external/Kinetra/tools/check_copies.py --base origin/integration/optimisation-paths-tuning` | 0 places |
| `python3 -B external/Kinetra/tools/check_comments.py --root . --base origin/integration/optimisation-paths-tuning` | clean |
| Web, emsdk 7.0.3 as in CI: `cmake --preset web`, `cmake --build --preset web -j 2`, all five targets | compiled and linked at `8c42f109`, no warnings. Nothing was run: not CI's node checks, browser smoke, storage checks or frame time |
| Windows, cross-compiled on Linux with the `windows` preset, warnings as errors, by mingw-w64 GCC 13 (msvcrt) and by llvm-mingw clang 21.1.8 (UCRT) | compiled and linked, no warnings: `kinetra_demo` and `kinetra_demo_tests` at `1d2204cc`; the other programs at `8c42f109` (`kinetra_evo`, the other test programs of Demo and Evo, `kinetra_evo_world_check`, `kinetra_bench`, `kinetra`; 25 programs per compiler in all). No test ran on Windows, and CI builds another preset, `windows-native` on MSYS2 UCRT64 and CLANG64 |

`1d2204cc` differs from `8c42f109` in one line of `labs/demo/tests/world_classes_tests.cpp`.

**Cost of `NavigateAgents`**, release build (`headless` preset), seed 1: the train (`c9376954`), before the review's repair (`bce3dbad`) and now. Allocations over 1,200 ticks, per active agent per tick; instructions (callgrind) over 300 ticks:

| Scene, paths | Allocations: train → before → now | Instructions, millions: train → before → now |
| --- | --- | --- |
| Maze, default | 6.918 → 6.918 → 6.918 | 15.82 → 15.87 → 15.89 |
| Rally, default | 1.226 → 1.226 → 1.226 | 31.66 → 31.90 → 31.99 |
| Bottleneck, default | 1.256 → 1.256 → 1.256 | 17.37 → 17.47 → 17.51 |
| Maze, smoothed with pursuit | 4.212 → 4.231 → 4.231 | 14.82 → 15.55 → 15.58 |
| Rally, smoothed with pursuit | 0.394 → 0.400 → 0.400 | 21.44 → 25.96 → 26.17 |
| Bottleneck, smoothed with pursuit | 0.601 → 0.568 → 0.568 | 9.98 → 11.84 → 11.93 |

After 1,200 ticks each scene has the same fingerprint before and after the review's repair, with pursuit too, because the agents of these scenes are circles; on the default paths it is also the train's. With pursuit the train's differs, by the clear test. What pursuit still costs above the train is the clear test itself.

**The default player beside a wall**, smoothed routes with pursuit, no agents, Terrain seeds 1–8, random walks (a scratch program, not in the repository). A held tick is one where a wall that the bounding circle overlaps at the start keeps a passed waypoint:

| Walks | Held ticks: before → now | Walks with one | Longest hold, ticks | Steering point over 90° off, ticks |
| --- | --- | --- | --- | --- |
| 25 per seed, 200 | 36 → 0 | 1 → 0 | 36 → 0 | 0 → 0 |
| 1,000 per seed, 8,000 | 1,405 → 5 | 82 → 2 | 40 → 4 | 25 → 0 |

In the ticks that are left the next waypoint lies towards the wall. No walk ran into the limit of 40 s.

No recording changed. Not run at all: Dotio's own suites, the sanitizers, and any test on Windows or in a browser. CI runs only the light checks on a train step; the full run comes with the train's pull request.

## Review notes

- **Existing tests changed against the train:** only two, both in `bench_adapter_tests.cpp`. The count of bundled experiments goes from 16 to 20, and the test of the motion tuning's parameters now also covers the new tuning file. Everything else in the tests is new: 21 test cases, eight of them the tester's. The tester's scaling case also gave `ScaledModel` in `metamorphic_tests.cpp` a `paths` setting and compares steering points in every scaling case.
- **Tests that changed only while the default was on trial** are back as they were, so read the whole diff, not commits `097afef4` and `996c45b3` by themselves. Among them are the settled group (#911), which had got reciprocal avoidance and a wider corridor, and the clearance shortfall, which had got another seed.
- **The merge with the train** conflicted only in `labs/evo/CMakeLists.txt`: the train's list of sources, without the school run it removed, plus the link to `kinetra_demo_logic` that the new lesson test needs. The changed lines against the train are the branch's own from before the merge. The pointer is the train's, `3ee2150a`.
- **The steering point on a flow field** is the direction of the last tick, so for one tick after a new command it still points along the old way, as an old route does. A snapshot stores that direction only for an agent on a field: a default game's snapshot is unchanged, and an older snapshot taken with agents on a field is refused. The version stays 2, as with the train's earlier changes to the format.
- **A body other than a circle is now tested against a wall** (the review's finding): a box and a triangle, beside a wall and with a wall ahead. The box checks fail on `bce3dbad`. The box and triangle checks also fail when such a wall is ignored, and when it blocks completely.
- **"Overlaps the wall itself" is judged by the body's inner circle**, so that the test needs no pose and no copy of the body. A body whose inner circle is deeper in a wall than the slop is not clear in any direction, as a circle was; one with only a corner in the wall is clear along and off it.
- **A test counts allocations** by replacing `operator new` in `kinetra_demo_tests`, as Kinetra's `solid_scene_tests.cpp` does.
- **`main` is not merged in.** That is a later step of the train.

### For the next worker

- The variant `tuned` in the verdict files holds today's motion; the values of the tuning round were not taken.
- Seeds 1–60, 101–220 and 301–360 are used. A verdict on assigned slots alone needs fresh ones.

Sessions: [manager that finished it](https://claude.ai/code/session_01X7aQDFEYWCgBtmCKUcJcFd) · [manager](https://claude.ai/code/session_01PNJvEkHxk61k8eEipMCSHj) · [orchestrator](https://claude.ai/code/session_01PNJvEoeWMLKER6iKSxocsH)

Effort: 85.0k tokens written (≈ 131 pages) · 14.2M read · $9.95 at 2026-12 prices, 11:47 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkHxk61k8eEipMCSHj","role":"manager","written":84986,"read":14227880,"usd":9.95,"model":"opus","at":"2026-12-25T11:47:43Z"} -->

https://claude.ai/code/session_01PNJvEkHxk61k8eEipMCSHj

---
_Generated by [Claude Code](https://claude.ai/code)_
