# fix(skatepark): a computer rider tries a line whatever way it points

*Pull request [SMB-M87/Kinetra-Lab#1708](https://github.com/SMB-M87/Kinetra-Lab/pull/1708), merged 2026-12-25 from `ext/1663-riders-stand-still`.*

## Problem

In WATCH, some computer riders roll around for two minutes and never ride a part of the park. In the ten built parks of the tests that is 31 of 1050 riders, in the reference park with 16 riders 16 of 48.

**Cause.** A line is the straight way over a part, with a run-up of 2 to 8 m in front of it. `Riders::plan_lined_up` in `labs/skatepark/src/riders.cpp` let a rider at a run-up try the line only when the rider already pointed along it: the cosine of the angle between the two, in either direction, had to be at least 0.8 (at most 37 degrees off). Many riders reach the run-up with another heading. They may not try the line, and a new leg to the place where they already are is refused because it moves them less than a metre. So they wander off, and the trip was for nothing.

The condition did not pay for itself. In 2171 traced tries over parts that need a hop, a try succeeds as often at any heading: 10% for a cosine of 0 to 0.2, 8% for 0.8 to 1. A try is a rehearsal: a rider who cannot make the turn finds that out in the rehearsal, and nobody sees it.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The limit on the heading | 0, so the condition goes away | The fewest riders without a part in all three sets of parks, and one rule and one number less. See the table below |
| The riders who still ride no part | Left as they are, counted by a test per park | They have other causes: parts without lines, and lines lost to other riders' bookings |
| The standing still of #1663 | Not in this pull request | Another cause, which its own pull request handles |

Riders without a part, and in brackets the runs in which a rider stands within one metre for more than 5 s:

| Limit | Ten built parks, seeds 1 to 15, 120 s | Reference park, 16 riders, seeds 1 to 3, 120 s | Random parks, seeds 131 to 170 and 201 to 240, 60 s |
| --- | --- | --- | --- |
| 0.8 (before) | 31 of 1050 (2) | 16 of 48 (0) | 136 of 633 (1) |
| 0.5 | 22 (1) | 7 (0) | 87 (2) |
| 0.3 | 26 (1) | 5 (0) | 77 (3) |
| **0 (now)** | **14** (1) | **4** (0) | **57** (0) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A rider at a run-up who points across the line gets to ride the part | "A rider who stands at a run-up and points across the line soon rides the part" | Unit, long |
| Every rider rides a part in the seven built parks where that holds | "Every rider rides a part in 120 s, five times over", one case per park | Soak |
| In the yard, the bowl and the park with quarters all around, the number of riders without a part does not grow | "Riders without a part may only become fewer, few parts here have lines", one case per park | Soak |
| Nobody falls or touches | The existing soak cases, unchanged | Soak |

## What and why

Part of #1526
Part of #1663

A computer rider at a run-up now tries the line whatever way the rider points. More riders ride a part, and riders ride parts more often. The change is one condition in `labs/skatepark/src/riders.cpp`; the rest is tests.

### Before and after

Release build with GCC 13, Kinetra 2c171376, Lab 0c97bdcf without and with this change. Nobody falls, touches another rider or rolls onto the grass in any of these runs.

| Park | Runs | Riders without a part | Parts ridden | Longest stay within one metre |
| --- | --- | --- | --- | --- |
| Yard | Seeds 1 to 15, 120 s | 3 → 2 of 120 | 430 → 573 | 5.25 → 4.14 s |
| Long line | Same | 0 → 0 of 120 | 969 → 1320 | 4.06 → 3.98 s |
| Plaza | Same | 0 → 0 of 120 | 1386 → 1550 | 3.91 → 3.81 s |
| Quarters all around | Same | 7 → 3 of 120 | 488 → 585 | 3.92 → 3.98 s |
| Everything aslant | Same | 0 → 0 of 120 | 1162 → 1715 | 4.05 → 3.97 s |
| Two yards | Same | 0 → 0 of 120 | 769 → 946 | 4.03 → **5.65 s** |
| Bowl | Same | 20 → 9 of 120 | 230 → 349 | 3.98 → 4.68 s |
| Standard park with holes | Same | 1 → 0 of 120 | 1251 → 1451 | 3.97 → 3.92 s |
| Crowded square | Same | 0 → 0 of 60 | 1330 → 1272 | 3.93 → 3.98 s |
| As big as it gets | Same | 0 → 0 of 30 | 627 → 597 | 4.00 → 4.16 s |
| **Ten built parks** | 150 | **31 → 14 of 1050** | 8642 → 10358 | 5.25 → 5.65 s |
| Reference park, 16 riders | Seeds 1 to 3, 120 s | 16 → 4 of 48 | 76 → 142 | 4.78 → 4.78 s |
| Random parks | Seeds 131 to 170 and 201 to 240, 60 s | 136 → 57 of 633 | 1849 → 2120 | 6.05 → 4.58 s |

To repeat them: the measuring program `measure.cpp` is in [this comment on #1663](https://github.com/SMB-M87/Kinetra-Lab/issues/1663#issuecomment-8013746078). Its arguments are a set of parks with the first and last seed: `built 1 15 ref16 1 3 random 131 170 random 201 240`. The two soak tests above print the count and the ride's fingerprint for each seed 1 to 5.

### Not solved

- **14 of 1050 riders still ride no part.** In the bowl park (9) only the ledge has lines: the bowl's sides and three sides of the quarter are higher than a rider can hop, and the quarter's foot has no level run-up. Eight riders share one ledge. In the park with quarters all around (3) no quarter has a line, only the two speed bumps. In the yard (2) both parts have lines; the riders traced there and among the quarters tried 11 to 46 lines each and lost most of them to places that other riders had booked.
- **Two yards, seed 9, now has a stay of 5.65 s**; before, no stay in that park was over 5 s. The rider's restarts to its own start are refused 107 times, because others have booked a path over that start. That is the cause of #1663, which its own pull request handles.
- **Riders turn more just before a part**, see "For the user's judgement".
- **Frame time was not measured.**

## Verification

Risk level: Targeted (verify_impact.py)

The pull request goes into a train (`integration/262-skatepark-riders`, which starts at `main` d34f6f92), so its CI runs only the light checks; the runs here are the build evidence.

On the head f8e15800, which has `main` d34f6f92 merged in, Kinetra 2c171376, GCC 13:

| Check | Result |
| --- | --- |
| `ctest --test-dir build-release -R kinetra_skatepark -j4 --timeout 2400`, all soak tests and camera flights included | 753 of 753, 318 s |
| `ctest --preset dev-fast -j4 -R` with the pattern of `verify_impact.py` (Debug, warnings as errors; without the `soak` and `slow` tests, which ran in Release) | 703 of 703, 542 s |
| `ctest --preset graphics -R kinetra_skatepark_graphics`, `SDL_VIDEODRIVER=offscreen` | 47 of 47, 69 s |
| `cmake --preset tidy`, `tidy_changed.py --base origin/integration/262-skatepark-riders` | Clean |
| `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_copies.py` with this base; `check_docs.py`, `check_test_input.py`; clang-format 23.1.5 on the changed files | Clean |

An earlier local run of the merged branch failed in the dev build, on a sign conversion in a test helper. That was fixed before the push, and every row above ran again on the fixed commit.

What the new tests prove, measured on 75ab2d84 by the session that wrote the change:

| Check | Build | Result |
| --- | --- | --- |
| The rule's test without the change | Release, GCC | **Fails**: 2 of 16 riders ride the part within 4 s, the test asks for 6 (3.7 s) |
| The rule's test with the change | Release, GCC / dev (Debug) | Passes: 11 of 16 (3.0 s / 26.4 s) |
| The ten new soak cases without the change | Release, GCC, `ctest -j4` | **4 fail**: bowl 8 (limit 3), quarters 3 (2), yard 2 (1), standard park with holes 1 (0). The other six pass, as they count 0 there too |
| The ten new soak cases with the change | Release, GCC, `ctest -j4` | 10 of 10 pass: bowl 3, quarters 2, yard 1, the others 0 |
| The ten existing soak cases of the built parks (seed 1, unchanged) and the replay of the first ride | Release, GCC, `ctest -j4` | 11 of 11 pass, 37 s together |

Time per new soak case, Release, four at once: plaza 52.9 s, aslant 53.0 s, long line 56.4 s, two yards 56.1 s, standard park with holes 48.1 s, crowded square 49.7 s, biggest park 47.6 s, yard 57.8 s, quarters 52.8 s, bowl 55.7 s. CI runs the soak tests in the `ci` preset, also a Release build; that preset itself was not timed. On four cores the ten add about 2.5 minutes to a run of `main`.

**Not run**

- Windows and Web builds. A train step's CI does not build them; the train's own pull request into `main` does.

## Review notes

Check: Targeted, 169k tokens (Agent total), 3 findings, none blocking: [**approve**](https://github.com/SMB-M87/Kinetra-Lab/pull/1708#issuecomment-8067345242). It added two tests, and checks for falls, touches and grass in the ten new soak cases. The user's go for this check is recorded in [the handover of 25 December](https://github.com/SMB-M87/Kinetra-Lab/issues/699#issuecomment-8065200959), section 2.

### For the user's judgement

Nobody has looked at the picture yet. Two things to judge in WATCH:

Riders who ride no part in 120 s, seeds 1 to 15:

| Park | Before | Now |
| --- | --- | --- |
| Bowl | 20 of 120 | 9 of 120 |
| Quarters all around | 7 of 120 | 3 of 120 |
| Yard | 3 of 120 | 2 of 120 |
| Standard park with holes | 1 of 120 | 0 of 120 |
| The other six | 0 of 570 | 0 of 570 |
| **Together** | **31 of 1050** | **14 of 1050** |

How fast riders turn in the last 2.5 m before a part, in degrees per second over all ticks in the built parks:

| | Median | 99th percentile | Largest |
| --- | --- | --- | --- |
| Before | 3 | 207 | 812 |
| Now | 15 | 252 | 983 |

Over the whole ride the median and the 99th percentile hardly change: 13 and 377 before, 12 and 369 now.

### Where the new soak cases run, and why a limit equal to the count is safe

CI runs the soak tests on `main` and on manual runs only, in three jobs: Linux with GCC, Windows with GCC (UCRT64) and Windows with Clang (CLANG64). The web job runs no tests. A pull request's CI therefore does **not** run them.

The rides are bit-identical in everything that could be tried here. All 50 fingerprints are the same with GCC 13, with Clang 18, with Clang 18 and libc++, and with GCC when the results of `sin`, `cos`, `asin`, `atan2`, `exp` and `hypot` are moved by one unit in the last place in half of the calls (calls that GCC joins into `sincos` were not moved). Windows itself was not run.

### For the next worker

- On seeds 6 to 25, 16 of 1400 riders ride no part (bowl 12, yard 3, quarters 1). Seeds 21 to 25 alone give bowl 4 and yard 2, above the limits for seeds 1 to 5. So a later change of the ride can turn these cases red without being worse on average; the answer is the cause (#1691), not the limit.
- One new stay for #1712: a floor of 18 by 18 m with one speed bump and six riders, 60 s, seed 12, stands for 5.53 s. The cause was not traced.
- A change of the ride shifts these counts, #1485 in particular. Without this change, the ten built parks went from 45 to 73 riders without a part of 1470 with #1485 on top (seeds 1 to 21). Count again when it joins the train: the limits of 1 (yard), 2 (quarters) and 3 (bowl) are the exact counts of seeds 1 to 5 on this commit.
- The seven "Every rider" cases hold for seeds 1 to 5. Six of them passed before this change too; the standard park with holes did not.
- Tried without effect on the riders without a part: counting only a wish's own legs as its tries, resetting the tries after a leg that went well, and escaping towards the wished run-up.
- Tried with effect, left out: a rider without any ride always tries a line first. The reference park with 16 riders then goes from 12 to 4 of 96, but one seed gets a stay of 6.12 s.

Sessions: [manager](https://claude.ai/code/session_01X7aQDD5BsnhHdnWxzmt4hF) · [worker](https://claude.ai/code/session_01PNJvEoaNoY8qBYvkPvjgJ1) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01X7aQDGWKJpN5LGYcuUrtDc)

Effort: 60.3k tokens written (≈ 93 pages) · 10.3M read · $7.74 at 2026-12 prices, 14:54 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoaNoY8qBYvkPvjgJ1","role":"worker","written":60264,"read":10287276,"usd":7.74,"model":"opus","at":"2026-12-25T14:54:35Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
