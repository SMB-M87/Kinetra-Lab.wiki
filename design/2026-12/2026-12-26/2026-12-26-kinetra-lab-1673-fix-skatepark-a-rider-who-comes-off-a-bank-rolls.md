# fix(skatepark): a rider who comes off a bank rolls back from a ledge right after it

*Pull request [SMB-M87/Kinetra-Lab#1673](https://github.com/SMB-M87/Kinetra-Lab/pull/1673), merged 2026-12-26 from `ext/1523-bank-before-ledge`.*

## Problem

A rider rolls off a bank and meets a ledge right after it. At the foot of the bank the board still points down and the rear wheels hang free, so the rule that rolls a rider back from an edge does not count: it asks for four wheels on the ground. It also looks along the board, and so into the ground instead of at the ledge.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| When the rule counts | Also when both leading wheels stand on level ground (`push_flatness`), besides all four wheels | This is how a rider leaves a bank. Counting any wheel rolls short pops back off the ledge they just reached, and turns "A rider who pops too late against a ledge…" and "A rider pops from the ground onto a ledge…" red |
| Where it looks | Along that ground instead of along the board | The board still points down there, so the ledge stayed unseen |
| A rider in the air | Still not caught | Tried in the diagnosis: it breaks the test on a pop that comes too late |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A rider who coasts off a bank meets a ledge right after it and stays on the board | The two new bank cases in `first_minute_tests.cpp`, 27 starts each, red without the change | Quick |
| A short pop that puts only the front wheels on an edge is not rolled back | The new pop case in `first_minute_tests.cpp`, green before and after | Quick |
| Pops, grinds, thin lips and the first minute ride as before | The rest of `kinetra_skatepark`, `_play`, `_watch`, `_riders` and `_holes` | Targeted |
| A recorded ride stays the same | `kinetra_skatepark_control_replay:first-ride`, without a new recording | Targeted |

## What and why

Closes #1523

A rider who coasts off a bank and meets a ledge right after it now rolls back from the ledge and stays on the board. Part of #262. It changes `labs/skatepark/src/rider.cpp` and its tests only.

This is the bottom of a stack: #1485, then #1533, follow on top. The three interact: the leg tuck planned for #1485 **without** this change raises the coasting falls here from 96 to 161 of 280 (measured in the diagnosis, on `main` 0f8d05cb), so this one lands first.

### Falls before and after

Release build, base 300d8b0a. Each ride starts 1 m up the bank with the speed that gives the named speed at its foot, lasts 4 s, and counts as a fall when `falls` is above 0 at the end. Nothing is random, so there are no seeds. The ledge is 0.4 m high.

| Starts | Controls | Before | After |
| --- | --- | --- | --- |
| The tests' 54: 15, 20, 25° × 0.6, 0.95, 1.3 m of flat ground × 3.3, 3.6, 3.9 m/s × forward and backwards | None | 18 | **0** |
| The same 54 | Up held | 14 | 14 |
| Dense, 280: 15 to 25° by 2.5° × 0.6 to 1.3 m by 0.1 m × 3.3 to 3.9 m/s by 0.1 m/s, forward | None | 96 | **0** |
| The same 280 | Up held | 97 | 93 |

To repeat them: `roll_down_the_last_metre` and `bank_before_a_ledge` in `first_minute_tests.cpp` set up each start. The 54 starts of the tester of #1518 (16 falls there) are not recorded in that pull request, so this is an even grid in the ranges of the issue.

Also 0 falls, coasting: ledges of 0.2 and 0.4 m, met straight and with the board turned 0.2 and 0.5 rad, forward and backwards (3780 rides; 1262 fell before).

## Verification

Risk level: Targeted (verify_impact.py)

**Train step, on head 3a98b178** (26 December): `main` accc6d41 and the rider train with #1737 are merged in, without a conflict; the Kinetra pointer is main's, 3e601035. The pull request's base is now `integration/262-skatepark-riders`, and its own change is the same two files as on the reviewed head 7e082504 (the same patch id). Local runs in the train manager's container (4 cores), on 9efe7738, which is this head without #1773's ten files of CI and tools:

| Command | Result |
| --- | --- |
| `python3 tools/verify/verify_impact.py --base <train with main>` | Level: Targeted; docs, copies, comments, logic io and test input passed; `check_math.py` nothing new; clang-format 23.1.5 clean on the two files |
| `cmake --build --preset dev` and `--preset release`, the printed targets | Built, 0 warnings |
| `ctest --preset dev -j4 -R '<the printed expression>'`, soak and slow included | 834 of 834 passed, 62 minutes |
| The same with `--preset release` | 834 of 834 passed, 5 m 6 s |
| "Nobody falls or touches in the built parks: <park>", seed 1, with its check that every computer rider crosses a part within 120 s | 10 of 10, **the yard included**, which was red on 78689fa4 |
| "Every rider rides a part in 120 s, five times over: <park>", seeds 1 to 5 | 10 of 10 |
| "Eight riders ride the reference park for ten minutes and use every kind of part", seed 1 | Passed |
| The first-minute tests, the five new ones of this change included, and `first-ride` | Passed |
| `ctest --preset graphics -j4 -R skatepark` | 916 of 916 passed |
| `tidy_changed.py --base <train with main>` | 2 runs, clean |
| Web and Windows (MinGW-w64) compile of the four Skatepark app targets | Built, no warnings from Kinetra or Lab code; not run |

Not repeated on this head: the count of falls over 54 and 280 starts (0 of 54 and 0 of 280 coasting on 78689fa4). The two bank tests, which ride the 54 starts, pass.

**History, on 78689fa4** (with `main` 1fb4ee04): 717 of 718, red was `kinetra_skatepark_watch_soak:Nobody falls or touches in the built parks: the yard` at `CHECK( over_parts > 0 )` (computer rider 0 crossed no part in 120 s at seed 1). That was the planner's chance, fixed on the train by #1737; this change did not touch it. Falls on that engine, coasting: 0 of 54 and 0 of 280 (18 and 96 without this change); with up held 14 of 54 and 93 of 280 (14 and 97 without).

The table below is of the first head, 41ee6f4f; the check subagent ran 699 of 699 on 7e082504.

| Check | Result |
| --- | --- |
| The two new bank tests on the unchanged rule | Fail, 9 of 27 falls each |
| `cmake --build --preset dev` with the targets `verify_impact.py` names | Passed, no warnings |
| `ctest --preset dev -j4 -R` with the expression `verify_impact.py` names, long, slow and soak included | 697 of 697 passed |
| … by suite | `kinetra_skatepark` 287, `_play` 245, `_watch` 78, `_park_file` 68, `_riders` 7, `_holes` 5, `_watch_soak` 3, `_arguments` 1, `_control_session` 1, `_control_record_session` 1, `_control_replay` 1 |
| … of which soak | 10 of 10 passed |
| … of which `kinetra_skatepark_control_replay:first-ride` | Passed, without a new recording |
| `ctest --preset graphics -L graphics -R 'kinetra_skatepark_graphics\|kinetra_smoke:skatepark\|GIF'` | 58 of 58 passed (software rendering) |
| New tests in a release build, `ctest -j4` | 0.30, 0.30 and 0.05 s, within the quick budget of 0.4 s |
| `cmake --preset web`, target `kinetra_skatepark` | Built; compiled only, not run in a browser |
| Windows: MinGW GCC, `-fsyntax-only` over `labs/skatepark` | 79 files, 0 with errors; not linked or run |
| `tidy_changed.py`, clang-format 23.1.5 | Clean |
| `check_math.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `check_logic_io.py` | Clean |

The runs are on 300d8b0a. The train has since gained changes in `labs/evo`, `labs/i4sim` and `tools/quick` only.

## Review notes

### Resume notes

- **No longer waits:** the fix for computer riders that ride no part (#1737) is on the train, the train holds main (#1776), and this branch has both merged in (head 3a98b178). It lands as a train step; #1689 and #1690 follow on it.
- **What was found:** the train fails the same check at other seeds. Over seeds 1 to 21 in ten built parks (210 runs of 120 s, release), riders that cross no part: 46 of 1470 on the train, 45 with this change. Parts crossed: 12054 and 12170. No falls or touches. In the red run a rehearsal beside the ledge's upright face takes another number of thinking steps, and the planner's later random draws shift.
- **Done on 3a98b178:** the full Skatepark set with soak and `first-ride`, graphics, tidy, web and Windows (the table under *Verification*). `rider.cpp` did not change since the check on 7e082504, so no second check ran. The 54 and 280 starts were not counted again.

- **With up held riders still fall** in part of these starts: 14 of 54 and 93 of 280, almost as before. The cause is another one: at the foot of the bank the pump stretches the legs and the rider hops into the ledge. That is #1667.
- **A ledge of 0.8 m** is outside the issue and only partly better. Coasting forward and straight, 27 of 315 rides fall (50 before). In the ride I traced, the middle of the board was still 0.3 m from the ledge just before the fall; the rider leans ahead of the board there, so I think the body meets the edge first, which I did not check further. With up held 295 of 315 fall (309 before).
- **Short pops:** "A rider whose short pop puts only the front wheels on an edge rolls on over it, not back" passes before and after, and fails when any wheel counts. Over 1281 pops at edges of 0.4, 0.5 and 0.6 m followed for 600 ticks after the pop, the same number ends on top (490), and 329 fall instead of 339.

### For the next worker

- Count 4 s of riding: many falls come at the second meeting with the ledge, after the rider rolled back up the bank. After 2 s only 10 of the 54 starts had fallen.
- The bank tests are two cases, forward and backwards, because one case of 54 rides goes over the quick budget.

Sessions: [manager](https://claude.ai/code/session_01X7aQDGkTcRjCuLxFnQZo5k) · [train manager](https://claude.ai/code/session_01PNJvEnEuFf7ALs1oWXdFzH) · check: subagent of the manager · [orchestrator](https://claude.ai/code/session_01X7aQDGKLWQZu3DDYv7BcwW)

Effort: 357.2k tokens written (≈ 550 pages) · 52.6M read · $80.94 at 2026-12 prices, 13:44 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnEuFf7ALs1oWXdFzH","role":"manager","written":357198,"read":52554572,"usd":80.94,"model":"fable","at":"2026-12-26T13:44:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
