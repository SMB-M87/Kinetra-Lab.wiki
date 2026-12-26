# feat(evo): births, deaths and the ground are seen, and the dead lie in the launcher's worlds (#632, #637)

*Pull request [SMB-M87/Kinetra-Lab#1753](https://github.com/SMB-M87/Kinetra-Lab/pull/1753), merged 2026-12-26 from `integration/632-evo-layers`.*

## Problem

In Evo a child appears at full size and a dead creature is gone within the tick, so a viewer cannot see why creatures come and go. The world's ground, the seasons and the bodies that #632 and #637 gave Evo exist in the program, but the window shows none of them.

This pull request brings the last steps of both plans to `main`: #1519 (step 4 of #632, the ground seen) and #1577 (step 2 of #637, births and deaths seen, carcasses switched on). Each was tested and reviewed on the train `integration/632-evo-layers`. The earlier steps are on `main` already.

## Decisions

The plans' decisions stand in #1519 and #1577. The ones a reader of this merge needs:

| Decision | Choice | Why |
| --- | --- | --- |
| What is switched on | Carcasses in the launcher's four worlds, and in the program with `--one-founder --habitat regions` | They meet the plan's bar on seeds 1 to 8 and 9 to 16; growth misses it, so a child only looks small |
| What stays off | The ground, the seasons and growth, unless asked for | The same bar |
| Recorded values | Four lives of the launcher's worlds are recorded anew in 389c8a460, old and new listed in #1577 | Only because carcasses are on; a test keeps the four old lives with the switch off |
| The look | Option B of the sketches in both plans; every number stands in `ground_look.h` and `births_deaths_look.h` | The user has not chosen it: another choice stays a small change |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Ground, births and deaths work on `main` as they did in the steps | Every test of #1519 and #1577, on the merged content | dev, graphics |
| `main` keeps what it had, #615's newcomers above all | Every test of `main`, on the merged content | CI in full |
| The two sides meet in the launcher, in SEND and in a stored world | New tests in 7f934d04b | dev |
| Switched off changes nothing | The recorded worlds, and `main` against this branch, byte for byte | dev, by hand |
| The same on every compiler | `kinetra_evo_world_check`, on Linux and Windows | CI in full |

## What and why

Closes #632
Closes #637

**For the user to look at**

- Carcasses are on and growth is off in the launcher's worlds. Is that the right pair? One constant, or reverting 389c8a460, takes it back.
- From far away at night a body that was eaten empty all but vanishes, and marks overlap where bodies lie in a row along the river.
- With `--ground on`: the pale soil, and LAB's layer GROUND with its percentages.
- The chronicle does not tell the births and the death of a creature that carries the name of a line you sent, though that name stands over it; the panel of the lines tells how the line fares. Is that what you want to see?
- The other questions for the version's text stand in #1577.

**What no step reviewed**

- 3b6e98546 merges `main` 1e120b0c into the train, without a conflict.
- 3f6d46b8c merges `main` 45c41c462, with #1539 (#615: a line sent to the open world, its name and panel, the launcher's OPEN WORLD card). Five files conflicted, and both sides stay whole:

  | File | Settled |
  | --- | --- |
  | `labs/evo/src/cards.h` | Generated anew from `cards.md`, which merged by itself: 252 cards before, 13 from the train, 11 from `main`, 276 now |
  | `labs/evo/CMakeLists.txt` | Both lists of source files keep the new files of both sides |
  | `lab_view.cpp`, `presentation.cpp`, `world_drawing.h` | Only `#include` lines met; both sides' lines stay, in order |

- b589ffcb2: the three optional points of #1577's second review. The number beside each cause's mark in the census is counted without the mark; all three marks in a ford must be there; a body's share stays between nothing and all of it at an odd tick. For the last one the review proposed to drop the check that the body is gone after 100 ticks. That check stays, because dropping it would loosen the test.
- 7f934d04b: tests for where #615 and #637 meet. The launcher's four places have carcasses and OPEN WORLD has none; SEND takes neither carcasses nor bodies along; a newcomer's line and bodies of both sizes go through one stored world.
- 318052f02: the usage text said "as the launcher's worlds do". With OPEN WORLD in the launcher that is no longer true, so it now names the four places.
- 71c27d341: a test of GROUND's legend took 0.52 s alone, over the quick limit of 0.4 s. It is now two cases, by pointer and by touch, with the same 9720 assertions.

- 10281178c, c9746c41c, 350741f9d and 586abd553: the tester's 13 tests for where #615 meets the ground, births, deaths and bodies.
- 5b6c032d2: the chronicle's two cards promised that every creature with a name is told. They now add that a line sent from elsewhere is told by its own panel.
- ad04f238b: `experiments.py` refuses an option that needs a value and has none. In a large world a bare `--carcasses` silently became `--carcasses off`.
- 1f2d60ace: a drawn test, by touch, that the panel of the lines and GROUND's legend do not overlap.
- 5d0600a41 merges `main` 898b8c2c1, with #1749 and #1752. One conflict, in `labs/evo/CMakeLists.txt`: the test target keeps the train's new source and `main`'s new library.

**Older recordings.** A run recorded before this with `--one-founder --habitat regions` and no `--carcasses` now gets carcasses, and its replay reports `diverged` at tick 0 with exit 1. With `--carcasses off` added to the record's config, it replays to the same final fingerprint.

**Where the two sides meet.** OPEN WORLD starts the release's stored world, whose settings have no carcasses, and only the large world founded by one creature gets them. `main` brings no new line in a stored world: the newcomers' lines were there before, and they share version 12 with the train's `shown`. A line's name from #615 is not a name you gave, so the chronicle does not tell its bearer's births and death; the panel of #615 tells how the line fares.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`)

5d0600a41 is the head: the merge of `main` 898b8c2c1. A check on an earlier commit names it.

| Check | Commit | Result |
| --- | --- | --- |
| CI in full: Linux, both Windows builds, web, clang-tidy | 5d0600a41 | Green |
| Evo's suites, preset `dev`, the four recorded lives among them | 5d0600a41 | 1277 of 1277 pass |
| The bench, capture, menu, GIF, launcher and record suites, preset `dev` | 5d0600a41 | 458 of 458 pass |
| Evo, launcher, menu, captures and smokes, preset `graphics` | 5d0600a41 | 440 of 440 pass |
| `kinetra_capture_release_stream` and `_energy`, which CI leaves out | 5d0600a41 | Both pass, in both presets; the first failed until #1749 brought its new scene (#1627) |
| `kinetra_evo_bench_standard` | 5d0600a41 | Passes |
| clang-format, `tidy_changed.py`, `make_cards.py --check`, `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_math`, `check_test_input` | 5d0600a41 | Clean |
| Tests of `bench/history`, `ci`, `capture`, `quick`, `verify`, `evo_observe` | 5d0600a41 | 15, 231, 26 (2 skipped), 26, 51 (2 skipped) and 105, none failed |
| Evo's cases labelled `soak` or `slow` (the benchmark and `one-founder-pace`) | 71c27d341 | 2 of 2 pass |
| `ctest --preset asan`: Evo's headless suites, with the launcher's and the record's | 318052f02 | 1004 of 1004 pass |
| `main` 45c41c462 against the train, in worlds outside the launcher's four places | 318052f02 | 21 of 21 runs give the same files and output, byte for byte: the release's open world (600 s; 120 s with ground and seasons; 300 s with a line sent in), a meadow and a new open world, one line in the meadow and by the river, the large world from its four places with `--carcasses off`, and a meadow with carcasses, growth, ground and seasons on; seeds 7 and 42 |
| The same comparison of the large world without `--carcasses off` | 318052f02 | Differs, as it should |
| The new cases, each alone, Release, median of three | 71c27d341, and 1f2d60ace for the 14 after it | Quick cases: at most 0.33 s of the 0.4 s allowed. The chronicle's feed takes 0.56 s and stands in `over_budget.txt`; the slowest graphics case takes 0.39 s |
| By eye, by the tester: the open world with all four layers and three lines | 586abd553 | Names and panels stay readable, on a desktop and a phone; 2.5D on the desktop and 3D there in PLAY were not looked at |

The merges and the commits after the two steps changed no recorded life or fingerprint. The only values recorded anew are the four of 389c8a460, under *Decisions*.

**Not run**

- The other labs' suites on this machine; CI ran them.
- The address sanitizer and the comparison with `main` after 318052f02. Since then the train itself changed only tests, two card texts and `experiments.py`; the rest is `main`'s.
- `main` moved to b74944f6b (#1758, the engine pointer) after the merge. It is not merged in here; there is no conflict.
- No bench or tuning experiment measures the launcher's four places with carcasses, and no variant has an option for them.

## Review notes

- One comment holds the tester's table: which change makes each of the 13 new tests fail.

Sessions: [manager](https://claude.ai/code/session_01PNJvEmrU8Kno1dFUyiBG5E) · [tester](https://claude.ai/code/session_01PNJvEkgjD4xvki8xeepCsW) · [reviewer](https://claude.ai/code/session_01PNJvEoENXezuG3YariTNJf) · [orchestrator](https://claude.ai/code/session_01PNJvEmrKgzebcqbdzcmJXV)

Effort: 781.3k tokens written (≈ 1202 pages) · 144.7M read · $104.35 at 2026-12 prices, 02:55 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmrU8Kno1dFUyiBG5E","role":"manager","written":781321,"read":144664770,"usd":104.35,"model":"opus","at":"2026-12-26T02:55:00Z"} -->

https://claude.ai/code/session_01PNJvEmrU8Kno1dFUyiBG5E

---
_Generated by [Claude Code](https://claude.ai/code)_
