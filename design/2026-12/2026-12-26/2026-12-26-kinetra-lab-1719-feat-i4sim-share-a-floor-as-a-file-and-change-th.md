# feat(i4sim): share a floor as a file, and change the floor of a run (train of #492)

*Pull request [SMB-M87/Kinetra-Lab#1719](https://github.com/SMB-M87/Kinetra-Lab/pull/1719), merged 2026-12-26 from `integration/i4sim-blueprint-editor`.*

## Problem

A player can draw a floor in i4sim, but cannot give it to someone else. And a run that is paused cannot go on after a change of its floor: moving, turning or deleting a piece was refused, and nothing told the editor which edits a paused run allows.

## Decisions

The design choices of each step are under *Decisions* in its own pull request. These belong to the train:

| Decision | Choice | Why |
| --- | --- | --- |
| Where OPEN A FILE sits | The second card, right after NEW FLOOR | Decided by the orchestrator on 2026-12-25, with the user's leave of that day |
| The picture tests of #1638, which expected only NEW FLOOR before the shipped floors | They follow the card: positions move by one, and three of them also look at the next page. Every comparison of a picture stays | The same decision. `floor_share_tests.cpp` demands OPEN A FILE in that place, so no code satisfied both |
| Four slow tests of the train | `test_suite("long")`, as the slow tests of `main` have | The same decision. They keep running in CI's full suites |
| A fifth slow test, `kinetra_i4sim_floor_change:the order of moves, turns and deletes does not matter` | `test_suite("long")` too; two threads for its two runs were refused, because that hides the cost | It takes 0.46 s, over the limit of 0.4 s for quick tests, because it compares two runs tick by tick. CI's job `linux (build)` still runs every case and assertion on each pull request, and the limit does not move. Decided by orchestrator 28 on 2026-12-25, with the user's leave of that day |
| The scheduler of a changed run (#1639) with the grouping by area (#1676) | An order tries the next station also when a cut-off one has no mover in its area (22224b9a) | Without it orders waited while another station was in reach |
| Choosing a floor on the start screen | Closes a message only when one is shown (278eff16) | A test of `main` expects no action there |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A floor saved as a file opens again and gives the same floor | `floor_share_tests.cpp` | Headless |
| A run goes on after any edit of its floor, without a lost order | `floor_change*_tests.cpp`, `kinetra_i4sim_floor_change_soak` | Headless |
| What a paused run allows, and the forecast of a deletion | `floor_paused_tests.cpp` | Headless |
| A run without a change of its floor stays as it is on `main` | Golden, snapshot and contact tests | Headless |
| The cards and pictures of the start screen | `floor_editor_view_tests.cpp` | Graphics |

## What and why

Part of #492: a player draws a factory floor inside i4sim and runs it at once. The [plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1472) and the first steps are on `main`. This train brings what came after:

| Step | Pull request | What | Visible |
| --- | --- | --- | --- |
| Start screen | #1612 | The start screen uses the engine's panel, long names and pixel canvas | Yes |
| 5 | #1594 | Save a floor as a file and open one | Yes |
| 6.2 | #1639 | Move, turn and delete pieces and shrink the floor of a run | No |
| 6.3 | #1650 | What may change on the floor of a paused run | No |

Step 6.4, the screen of a paused run, is not built. `main` works without it, because 6.2 and 6.3 have no screen.

## Release video

- **Title card:** Share your floor
- **Plain narration:** "Built a floor you like? Save it as a file and send it to a friend. They drop it on the start screen, and it runs." Film: MY FLOOR 1, SAVE AS FILE, then in an empty i4sim drop the file on the start screen and press RUN, seed 42.
- **Programmer narration:** "The file is the same JSON that the shipped floors use, and a test saves and opens every one of them again without a difference."

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/main`)

e2d46a01 differs from d072c511 in two lines of one test file, `floor_editor_view_tests.cpp`.

| Check | Ran on | Result |
| --- | --- | --- |
| `graphics`: `kinetra_i4sim_graphics` and i4sim's smoke tests | e2d46a01 | Passed, 137 |
| `dev`: i4sim, bench, menu, launcher, `verify_impact` and quick, both soak suites included | d072c511 | Passed, 1201 |
| `graphics`, all that `verify_impact.py` names | d072c511 | Passed, 220 |
| `ci` preset (Release), everything | d072c511 | Passed, 5439 |
| `tools/quick` | d072c511 | 3618 quick tests, none over 0.4 s |
| `tidy_changed.py`, clang-format 23.1.5 and the checks in Python | d072c511 | Passed |
| `dev` tests that `verify_impact.py` names, with the long ones and i4sim's soak suites | e2cd712a | Passed, 1240 |
| `graphics` tests that `verify_impact.py` names | e2cd712a | Passed, 208 |
| `tidy_changed.py`, clang-format 23.1.5 and the checks in Python | e2cd712a | Passed |
| Tick by tick, the station search of 13727b86 and f57d18bd against the code before it: 2,338 runs with 7,475 changes, 3.26 million ticks, 11,546 restored snapshots and 21,468 forecasts, all 11 shipped floors among them | e2cd712a | Equal. The program was not committed |
| Broken by hand: the orders of a changed run each search again | e2cd712a's tests | The new test in `floor_change_tests.cpp` fails |
| `asan` preset (address and undefined behaviour), `^kinetra_i4sim_floor(_change)?:` | e2cd712a | Passed, 253 |
| GitHub's full CI, Windows and the web included | e2d46a01 and d65283d7 | Passed |
| GitHub's full CI | e2cd712a | Red in `linux (build)`: all 5,444 tests passed, two quick tests took 0.45 and 0.44 s against 0.4 s |
| `dev` 1245, `graphics` 208, and the `ci` preset's explain and floor change tests 381 | 4821f52e | Passed |
| Old and new reading of a floor's file (4fc3ee09) on 322,576 texts: the shipped floors, fuzz seeds, mutated and random ones | 4821f52e | Equal. The program was not committed |
| Broken by hand in five ways in `production.cpp`: the tests that 4821f52e splits, before and after | 4821f52e | Each old test and its halves fail on the same breaks |
| The checks in Python | 629d5b7e | Passed |
| `dev` 1245 with the long ones and i4sim's soak suites, `graphics` 208, `tidy_changed.py` 48 runs, with Kinetra de0c3f64 | 629d5b7e | Passed |
| `dev` 1254 with the long ones and i4sim's soak suites, `graphics` 208, `tidy_changed.py` 51 runs, the checks in Python | b83b91f4 | Passed |
| Tick by tick against 1f45b9eb, 1,412 invocations with floor changes | b83b91f4 | 1,410 equal; in two a carried order goes to a station that it has a route to |
| The memory check (`asan`): floor, floor change and controller tests, 381 | b83b91f4 | Passed |
| The 173 floor change tests in `dev`; 121 C++ files of i4sim and of the change with Clang and the shared warnings | 2f325ab6 | Passed |
| Tick by tick, 1320 changed runs against the train before the merge (44d9c032) and 1320 unchanged runs against `main` (d65bb27c), planning off included; restored snapshots | 6b4e7a1d; later changes to the simulation have their own rows | Equal. Without 22224b9a, 131 changed runs differ. The program was not committed |
| Broken by hand: each card shows the next one's picture; pictures painted before the first draw | d072c511's tests | Five of the six moved tests fail on the first, the sixth on the second |

Time per tick, Release, median of three alternating runs, one mover deleted on `walled_floor`:

| Movers / stations | Unchanged run | Changed run before | Changed run now |
| --- | --- | --- | --- |
| 200 / 135 | 0.024 ms | 0.157 ms | 0.025 ms |
| 500 / 337 | 0.061 ms | 0.88 ms | 0.064 ms |
| 1,000 / 700 | 0.13 ms | 3.62 ms | 0.14 ms |
| 4,000 / 2,700 | 0.92 ms | 49.1 ms | 1.14 ms |

**Not run:** `ci-slow`, the fuzz target, and a try by hand of the whole. GitHub's CI passed on 629d5b7e and on the head, 2f325ab6. On ed9c2107 `windows (CLANG64)` was red on a name in a test, fixed in 2f325ab6; its other jobs passed. After the last merge of `main` (Evo and the launcher only) no build ran locally. f57d18bd has no test of its own: only the equal runs and the timing back it.

**Known on `main`:** `kinetra_capture_release_stream` fails on `main` alone and passed on the train before the merge (#1627; CI leaves its label out). The fault in `simulation_tests.cpp:4208` on Windows CLANG64 (#1728) is fixed on `main` and merged in here.

## Review notes

- Each step had its own review; #1639 three rounds, #1650 two. New since then are the merges of `main` (7ae81f6e, 6b4e7a1d, 128c9ca9) and the commits 22224b9a, 278eff16, fadbf0d8, d072c511 and e2d46a01.
- Start with `Production::join_in_reach`, `allocate_mover` and `group_movers` in `production.cpp`: there #1639 and #1676 meet.
- After the tester: the merge of `main` (3fe7d3e6), and 13727b86, f57d18bd and e2cd712a in `production.cpp`, `production.h` and `floor_change_tests.cpp`, for its point about cost. `none_in_reach_at_` holds for one tick and is not in the snapshot.
- After that round: 4fc3ee09 reads a floor's file into memory once, where `take_in` built three trees of it (its slowest test goes from 0.41 to 0.17 s). 4821f52e splits four tests near the limit into their cases, with every assertion kept. 12a6befc gives the fifth slow test its label. 629d5b7e merges `main` 1e120b0c with Kinetra de0c3f64.
- After the first review of the whole (629d5b7e, two points): 97ca164d for COMPARE; 1791a112, f3c90838, 7d9f3c74 and b83b91f4 for an order that waited forever. 1f45b9eb and ed9c2107 merge `main`. What was done is in the two threads. The second look asked for one more test, in 2f325ab6.
- 7ae81f6e also changes two calls in `floor_editor_view_tests.cpp`, because `open_floor` takes the floor's file here.
- The train of the plan #1428, `integration/optimisation-geometry-planning`, changes i4sim too. Whichever lands second merges the other.

### For the next worker

- Step 6.4: all its choices are decided, in *Decisions* of #1472; its notes are in #1650.
- With route planning off, an order can wait for a mover that a wall keeps from its station: #1724.
- With many carried orders, the first tick after a change that cuts stations off takes seconds: #1755.

Sessions: [manager after the limit](https://claude.ai/code/session_01X7aQDFwdHey8vXbcyLpDdH) · [manager 11](https://claude.ai/code/session_01PNJvEmYpjzoVzm4Mj4i18A) · [manager 16](https://claude.ai/code/session_01PNJvEnFRFzALGL8xTbLvWG) · [tester](https://claude.ai/code/session_01PNJvEnHciV4oRN1icJTxoR) · [reviewer](https://claude.ai/code/session_01PNJvEnRj8E7WhXYZL2Z9W9) · [reviewer 2](https://claude.ai/code/session_01PNJvEkUiuAYsezmxVBGen4) · [orchestrator 27](https://claude.ai/code/session_01PNJvEnnxKnJkYqFyjmXJRU) · [orchestrator 28](https://claude.ai/code/session_01PNJvEnSzXAjvR9guKdMwUY)

Effort: 308.8k tokens written (≈ 475 pages) · 55.6M read · $48.65 at 2026-12 prices, 00:28 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnFRFzALGL8xTbLvWG","role":"manager","written":308806,"read":55645815,"usd":48.65,"model":"opus","at":"2026-12-26T00:28:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
