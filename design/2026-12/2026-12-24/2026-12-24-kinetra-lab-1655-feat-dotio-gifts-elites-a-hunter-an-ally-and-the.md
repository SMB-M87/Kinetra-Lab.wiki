# feat(dotio): gifts, elites, a hunter, an ally and the ghost of your best run

*Pull request [SMB-M87/Kinetra-Lab#1655](https://github.com/SMB-M87/Kinetra-Lab/pull/1655), merged 2026-12-24 from `integration/dotio-features`.*

## What and why

Part of #478, #479, #480 and #1120. All four are done with this merge; the orchestrator closes them by hand.

Dotio gets something to walk to, something to fear and something to race. Each step was its own pull request into `integration/dotio-features`, tested and approved there. The plan and its choices are in #1429.

| Step | What it brings |
| --- | --- |
| #1476 (#478) | Two of three dead ends hold a gift: mana, or health in one of three |
| #1493 (#478) | Some enemies leave a gift when they fall, a cracked crate breaks after two bolts and leaves one, and who keeps firing on an empty bar gets mana a short walk away. These run out after 15 s |
| #1525 (#479) | Elites: larger, a gold ring, three times the hits, shown as dots. Beating one always leaves a large gift |
| #1542 (#480) | A cage in a dead end holds an ally. Touch it and it follows you, shoots, stops arrows and falls at the tenth |
| #1488 (#1120) | On the maze and difficulty of your best run its ghost plays beside you, with the kills you are ahead or behind. `BEST RUN GHOST` in SETTINGS turns it off |
| #1608 (#479) | A hunter: announced 12 seconds ahead, an arrow shows from where, and it comes until it or you fall |
| SMB-M87/Kinetra#832 | `Solids::ring` in the engine, for the rings in 2.5D and 3D; on Kinetra's `main` |

**To try:** `kinetra_dotio --difficulty medium --seed 2001`, or DOTIO in the launcher. Walk into dead ends for gifts and a cage. The hunter is announced at 5:48; on HARD at 2:48. For the ghost, play the same maze and difficulty again after a best run.

## For the user

- **Is MEDIUM right like this?** The aim was that 75% of its rounds, played by the rules agent, reach 600 s. It is missed on each of three sets of 128 seeds: 64.8%, 72.7% and 65.6%, together 260 of 384 (67.7%).
- **Is the hunter's pace right?** It moves at about half your speed: it catches a player who stops, and a player who keeps running outruns it. Or should it be faster once #1221 trains on it?
- **An outdated picture:** `docs/media/dotio-settings.png` is not refreshed, because captures are made again only when you ask. The SETTINGS panel now has the row `BEST RUN GHOST`, which the picture lacks. It was already behind on `main`: VIEW, the calm mode, the sound rows and `RESET HUD` are missing too.

## Decisions

The choices, and why, are in #1429. Two of them ask something of the user: the pace of the hunter and MEDIUM's balance, above.

## Release video

- **Title card** Dotio: gifts, elites, a hunter, an ally and your own ghost
- **Plain narration** Dead ends now hold gifts, and sometimes a cage with a friend in it. A gold ring means three times the hits. And every few minutes one enemy comes only for you.
- **Programmer narration** Gifts, elites, allies and the hunter each draw from a random stream of their own, so the maze of a seed stays the same.
- **Shots**
  - A dead end with a gift, then a cracked crate that breaks (#1476, #1493)
  - An elite loses its dots and leaves a large gift (#1525)
  - A cage opens and the ally walks and shoots along (#1542)
  - The hunter on MEDIUM, seed 2001, from 5:45: the call, the arrow, a run around a block (#1608)
  - The maze of the best run again, with the ghost and the line of kills (#1488)

## Verification

Risk level: Full (`verify_impact.py`, rows of more than one area)

The head is 2ff632f78402d4aa603cce55bbe8c0ef18d92ea3: the reviewed c54e0c059f9e992a37877f7a0af677b55c52db6e, then `main` 0c97bdcf merged in (7460c5be), then the fixes of the review of 23 December (3073d921, 2ff632f7).

**On this head, run here:**

| Check | Result |
| --- | --- |
| `dev`: every target builds without a warning | 760 build steps |
| `dev`: all of Dotio's tests, soak included | 752 of 752 pass |
| `dev`: the other tests `verify_impact.py` names (Evo's school, the explain suites, the launcher's menu, the shared code, the tools) | 2150 of 2150 pass, the long rides of Skatepark's riders among them |
| `graphics` (Release, warnings as errors): every target builds; the tests of Dotio, the shared code, the launcher and every lab's smoke | 1466 of 1466 pass |
| The five new tests | 0.02 to 0.12 s each in Release, so none is a slow test |
| Dotio's tests with the `asan` preset | 514 of 514 pass, and the check of the agent's weights |
| Clang 18's warnings as errors and clang-tidy on the files the fixes change | clean |
| `check_docs`, `check_copies`, `check_comments`, `check_math`, `check_logic_io`, `check_test_input`, clang-format | clean |

No recording and no fingerprint moved.

**CI on this head:** every job is green (01:35 UTC): `linux (build)` with 5261 of 5261 tests and "3453 quick tests, none over 0.4 s; every listed test ran", clang-tidy, web, and Windows with UCRT64 and CLANG64.

**Before these commits**, on c54e0c05 and b62c3754 (`main` 0f8d05cb merged in):

| Check | On | Result |
| --- | --- | --- |
| The budget of the quick tests as CI runs it: `ctest --preset ci`, then `quick_budget.py --preset ci --results build-ci/ctest.xml` | c54e0c05 | 5134 of 5134 pass; "3380 quick tests, none over 0.4 s; every listed test ran". Before the two commits it failed on five tests of this train |
| `dev`: the tests `verify_impact.py` names, with Evo's school cases | b62c3754 | 2765 of 2765 pass |
| `dev`: `kinetra_dotio_tests`, the only test program that changed after it, and the tests of the two tools | c54e0c05 | 294 of 294 pass |
| `graphics` (Release, warnings as errors): every target builds without a warning, in `dev` and `ci` too; the tests of Dotio, the launcher and Skatepark | c54e0c05 | 261 of 261 pass |
| `kinetra_dotio_bench_soak`, `_bench_standard` and `kinetra_dotio_strength_speed` in Release | c54e0c05 | 3 of 3 pass; level 4 adds 55.8% of the reference work, the limit is 95% |
| Clang 18's warnings as errors on every `.cpp` that differs from `main` or includes a header that does; a shadow put in on purpose is reported | c54e0c05 | 172 files, nothing in the train. It reports two test files that are the same as on `main`: Reversi's `session_tests.cpp`, as before, and Skatepark's `watch_picture_tests.cpp:80` (a reference into a temporary, since fixed on `main`) |
| `tidy_changed.py --base origin/main` | c54e0c05 | 65 runs, all clean |
| `check_docs`, `check_copies`, `check_comments`, `check_math`, `check_logic_io`, clang-format | c54e0c05 | clean |
| The Python tests of `tools/` (11 suites), Dotio's cards, `check_test_input` | b62c3754 | 545 run, 4 of them skipped, none failed; clean |
| The four changed tests with the `asan` preset | c54e0c05 | 4 of 4 pass |

**From before the merge of 0f8d05cb:** "the head" in these rows is caf0edbf7e3f10f4a19e25439f873b591f53060c (the train abd8a5e8, `main` 00600091 and one commit that changes only `tools/verify/impact.md`), and "the merge" is 1e7950bb, the same code.

| Check | On | Result |
| --- | --- | --- |
| Dotio's suites with the `asan` preset | the head | 531 of 531 pass |
| The same with `-D_GLIBCXX_ASSERTIONS`, in a local build tree | the head | 531 of 531 pass |
| Clang's warnings as errors, after CI's CLANG64 and web builds stopped at `pickups.cpp`: every `.cpp` that differs from `main` or includes a header that does, with Clang 18 (dev and graphics) and Clang 22 for Windows (graphics); then every target builds, Dotio's tests, clang-tidy on the file, `check_comments` | 5d7be34f | 202 files, that error was the only one in the train (Clang 18 also reports three shadows in Reversi's `session_tests.cpp`, unchanged from `main`; Clang 22 does not); dev 549 of 549, graphics 203 of 203, the rest clean |

**Balance** over the whole train: rules agent, cap 600 s, seeds 2001 to 2128, Release.

| | Median | 10th percentile | Rounds at 600 s | Aim |
| --- | --- | --- | --- | --- |
| HARD | 45.7 s | 27.5 s | 0 of 128 | median 40.2 to 60.2 s: met |
| MEDIUM | 600 s | 371.9 s | 83 of 128 (64.8%) | at least 75%: **missed** |

The merge of `main` changed no round of MEDIUM: the hunter's branch (d33a620f) gives the same output byte for byte. **Moving MEDIUM's first hunter from 5 to 6 minutes made no measurable difference to how many rounds reach 600 s**, and both settings miss the aim:

| MEDIUM, rounds at 600 s (10th percentile) | 5 minutes (610a5a4d) | 6 minutes (this train) | Only with 5 / only with 6 |
| --- | --- | --- | --- |
| Seeds 3001 to 3128, neither setting tuned on them | 92 of 128, 71.9% (315.0 s) | 93 of 128, 72.7% (376.5 s) | 19 / 20 |
| Seeds 2001 to 2128, the 5-minute settings tuned on them, which flatters 97 | 97 of 128, 75.8% (313.0 s) | 83 of 128, 64.8% (371.9 s) | 26 / 12 |
| Seeds 4001 to 4128 | not run | 84 of 128, 65.6% (176.4 s) | |

Nothing was tuned after this.

Not run by hand: the web build and Windows (CI builds both), coverage, fuzzing, the sanitizers on other labs than Dotio, clang-tidy on unchanged files, and Kinetra's own suites. The balance was not measured again after the fixes; no recording moved. The ghost's cost in a browser is not measured. No real GPU and no phone. The balance on EASY and LEGENDARY was not measured with the hunter.

## Review notes

**Fixed after the [review of the whole train](https://github.com/SMB-M87/Kinetra-Lab/pull/1655#pullrequestreview-6485325444):**

- **3073d921:** after the fall of a hunter that had searched, Dotio refused its own snapshots: no killcam, and a jump back in a replay threw. The search now drops its old plan together with its window.
- **2ff632f7:** above 60 Hz the ghost and a replay could stop, at the next hunter's call or when an enemy far behind the player was switched off. A frame that runs no tick now changes no enemy and no hunter. Two existing tests, the debug teleport and the freezing of far enemies, streamed the world through a frame of zero seconds; they now run one tick, and their checks are the same.
- **Still open, #1701:** above 60 Hz the ghost can still stop early in one rare case, a shot in the first tick after the maze's window moved. By reading, `main` has it too.

The [second review](https://github.com/SMB-M87/Kinetra-Lab/pull/1655#pullrequestreview-6489363357) approves these commits and the merge of `main`. It repeated the first review's measurements: 0 of 1584 snapshots refused after a hunter's fall, and no world parted at 144 Hz.

**Not covered by a step's review:**

- **e7a8ec95** is a direct commit on the train. It moves the expected score of Evo's school exam from 0.0268 to 0.0267 in `labs/evo/CMakeLists.txt`. Evo's school plays Dotio's world, and the elites change that world; with the elites' draw off the exam gives the old score.
- **caf0edbf** adds `hunter_tests.cpp` to the note of Dotio's logic row in `tools/verify/impact.md`, a nit of the review of #1608. Targets and tests stay the same.
- **5d7be34f** renames the local `traits` to `gift` in `taken_text` (`labs/dotio/src/entities/pickups.cpp`): it shadowed the file's table of that name, which Clang refuses and GCC does not. Behaviour is unchanged.
- **723034d2 and c54e0c05** bring the train within the budget of the quick tests (#1635). 26 of its tests took about a second or more in Debug.
  - Three are now fast and stay quick: the hunter's search uses one world for its 24 places instead of 24 worlds (6.4 s to 0.2 s), the hunter's ways stop at the seed that completes the four quarters (1.3 s to 0.4 s), and the cage's test walks away only until the cage is gone (1.3 s to 0.2 s).
  - "a seed always lays the same gifts" stops once it has its answer (5.0 s to 2.0 s), and is on the list all the same.
  - All four still fail when the rule they guard is broken; I broke each one to see it.
  - 23 tests, that one among them, are in `tools/quick/over_budget.txt`: 11 of `kinetra_dotio`, 7 of `_snapshot`, 2 of `_replay`, 2 of `_ghost` and 1 of `_ghost_session`. They play long runs or many mazes. Kinetra's `lab` job skips them; Lab's `linux (build)` runs them all.
- **The merges of `main`:**

| Merge | `main` | How it was resolved |
| --- | --- | --- |
| 507948de | eba51778 | Kinetra 69a6189c, the newer of the two commits. Also by hand: `presentation.cpp` and `session.cpp` |
| e468becb | b123e145 | The look-ahead agent (#1392); `check.jsonl` recorded again, because gifts change the rounds. With the gift rules off it equals `main`'s file. Also by hand: `control.h`, `crates.cpp` and `snapshot_tests.cpp`, and a new test in `control_tests.cpp` |
| c6ba3574 | e166389f | Dotio's row of the impact table: the train's row with `main`'s words |
| bd50ca59 | a570f106 | Kinetra 3228e312 |
| ea71a5ed | b42b6db4 | The second Skatepark landing |
| 6327350a | bd3c26d8 | The impact table: Dotio's rows keep the train's words, the other labs take `main`'s |
| c8d6a6f2 | 4bdc2b8e | No conflict; Kinetra 58122c9a |
| 1e7950bb | 00600091 | No conflict. Both sides changed `labs/evo/CMakeLists.txt` and the impact table, in different lines |
| b62c3754 | 0f8d05cb | No conflict. Both sides changed only the impact table, in different rows |
| 7460c5be | 0c97bdcf | Dotio's presentation row of the impact table: the train's row, with `main`'s `temporary_path.h` added. Kinetra 2c171376 |

The engine is Kinetra 2c171376, the commit Lab's `main` records.

**Paths outside `labs/dotio`:**

| Paths | Why |
| --- | --- |
| `labs/shared/include/kinetra_lab/saved_settings.h` and its test | The ghost's switch is saved (#1488) |
| `labs/shared/tests/palette_tests.cpp` | The new colors pass the color-vision check |
| `labs/evo/CMakeLists.txt` | The school exam's score, e7a8ec95 |
| `tools/verify/impact.md` | The new files and suites in Dotio's rows |
| `tools/quick/over_budget.txt` | The slow tests of this train (c54e0c05) |

- **Kept rounds from before no longer play,** because the replay version went up.
  - A file the player opens is refused with the existing message: "Made by Dotio replay version 1; this Dotio plays version 2."
  - REPLAYS leaves such rounds out without a word, and says "No replay kept yet" when there is no other.
  - The records stay, but a best run must be played again before its ghost shows.
- **Known and accepted:** two elites that meet head-on in a corridor of one cell can stand stuck, which is rare (measured in the review of #1525); a crate pushed over an ally's bolt in flight lets that bolt through.
- The *Done when* of #479 changed: the hunter catches a player who stops, not one who runs around a block.
- The wiki pages follow after this merge.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1) · [manager 2](https://claude.ai/code/session_01PNJvEonvcro82aWiA7sjkG) · [manager 3](https://claude.ai/code/session_01PNJvEkv4QVMVnvw81qQaVK) · [manager 4](https://claude.ai/code/session_01X7aQDDcbWYmsa4Xx4qiNG9) · [orchestrator](https://claude.ai/code/session_01PNJvEnV8mEcAJrkqcXh2EP) · [orchestrator 7](https://claude.ai/code/session_01X7aQDGWKJpN5LGYcuUrtDc); testers and reviewers are named in the steps

Effort: 92.0k tokens written (≈ 142 pages) · 21.1M read · $11.69 at 2026-12 prices, 02:05 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDcbWYmsa4Xx4qiNG9","role":"worker","written":92029,"read":21122659,"usd":11.69,"model":"opus","at":"2026-12-24T02:05:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
