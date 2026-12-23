# test(skatepark): riders and WATCH in ten parks made with the builder

*Pull request [SMB-M87/Kinetra-Lab#1661](https://github.com/SMB-M87/Kinetra-Lab/pull/1661), merged 2026-12-23 from `ext/262-share-riders`.*

## Problem

A player can build a park in BUILD, open one from a file and watch riders in it, but every test of WATCH and of the riders used the reference park, a small test park or random parts. Nothing showed that a park made the way a player makes one can be saved, opened, watched within the frame budget and ridden without a fall.

Beside it, one test of a dropped file failed once on Windows (#1657). Its temporary folder got its name from the clock alone, so two tests could share one, and the first to end removed it. And the test that looks at the watched rider in the picture read a pose that was already freed (#1668).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the parks are made | Ten parks through `Builder`, the class BUILD uses, in `tests/built_parks.h` | A part that the builder refuses fails the test, so these are parks a player can really make |
| Which parks | From a yard of 6 parts to 200 parts, the most a park may have; one bowl, one with everything aslant, two separate yards, the standard park with parts taken out | They reach each of the 8, 4 and 2 riders that WATCH offers |
| Riders asked for | 8, through RIDERS in the settings panel | WATCH opens with 4, which would hide that a bigger park gets fewer |
| Where the tests run | The two-minute rides in the `soak` suite, the nine other tests labelled `long` | The rides take over a minute in release; the others take 2.4 to 76 s in the `dev` build, over the 1 s of the quick selection (#1635) |
| The time a rider stands still | Printed by the rides, not checked | One of the 50 measured rides is over the 5 s that was agreed for the reference park (see *Verification*), so a check on seed 1 alone would claim more than was measured |
| A folder per sharing test (#1657) | `Folder` claims a folder with `create_directory` and takes the next name while that one exists; an error throws | No two processes can own the same folder, whatever the clock says |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A built park is a real park | Written, read back equal, ridable, and at most the triangles a park may have | `long` |
| It is watched from the park the player is in | Opened as a file, watched with key V, 8, 4 or 2 riders by its size, at most 40 draws and 150,000 triangles, and the same park after going back | `long` |
| A file chosen in the browser arrives while watching | WATCH closes, the builder opens with the park, and WATCH then shows it | `long` |
| Riders ride there | Two minutes in each park: nobody falls, touches another rider or rides on the grass, and every rider rides over at least one part | `soak` |
| The parks are ones a player can make | BUILD leaves every start where it is; the biggest park has the most parts a park may have, and one more is refused | `long` |
| One session, one park after another | 2 riders in the biggest park, then 8 and 4 again in smaller ones | `long` |
| WATCH shows the ride that the `soak` rides measure | In a park from a file, the same ride as `Riders` with seed 1 without a screen | `long` |
| The start and the biggest park survive | The player stands still on four wheels at the start of every park; a later session has the biggest park in its list, with its start | `long` |
| The watched rider's pose is not read after it is freed (#1668) | AddressSanitizer on that test, before and after | by hand |
| Two tests with the same clock reading get their own folder (#1657) | The forced pair of the issue, before and after | by hand |
| A file that a test could not write fails at the write, and a refused file shows its reason (#1657) | A full file system, and a broken file put in for one run | by hand |

## What and why

Part of #262

Part of #1657

Part of #1668

Step L11b: the proof that the riders (#1436), WATCH (#1534) and the park files (#1553) work in a park the player built. For #1657 the sharing tests each own their folder, and for #1668 a test keeps its own copy of a pose. Only tests and two entries in `labs/skatepark/CMakeLists.txt` change; no production code.

## Verification

Risk level: Full (raised by the manager)

`verify_impact.py` says Full too. The head is 6f3cad51ac4d1b4d57ad35ae302b29e868a13872. `ci` ran on it. The `dev` and `graphics` runs were on d195cc4d, one merge of `main` earlier; that merge changes only Evo, i4sim and the list of slow quick tests. All Skatepark test programs came out of the build byte for byte the same; the application was linked again, and the tests that start it passed again on the head (18 in `dev`, 20 in `graphics`).

**Built parks, release build, 120 s per ride,** measured again after the start of the biggest park moved: every ride is the same as before the move

| | This branch | Before, on 48454a58 with an older engine |
| --- | --- | --- |
| Rides | 50 (ten parks, seeds 1 to 5) | 50 |
| Falls, touches | 0, 0 | 0, 0 |
| Riders on the grass | 0 | not noted |
| Longest time a rider stands still | **5.25 s** (seed 3, Yard); the other 49 at most 4.03 s; seed 1, which the tests ride, at most 3.98 s | 4.6 s |
| Riders who ride over no part in the two minutes | 0 of 70 with seed 1, which the tests ride; **14 of 280** with seeds 2 to 5 | not noted |
| Riders in WATCH, 8 asked | 8 in eight parks, 4 in Crowded square, 2 in As big as it gets | the same |
| Draws | 34 in every park | 34 |
| Most triangles | 145,766 (Standard park with holes) | 145,766 |

The 5.25 s is over the 5 s that the riders keep to in the reference park. No test checks it, and nothing was changed to hide it; it is #1663, for later. The 14 riders without a part are in Bowl (8), Quarters all around (3), Yard (2) and Standard park with holes (1); why was not looked into. Seeds 2 to 5 were ridden with a local change that is not in the branch.

**The tests' own counts, as ctest gives them**

| Preset | What | Passed |
| --- | --- | --- |
| `dev` | All of Skatepark, `soak` included | 727 of 727 |
| `ci` | Everything but `soak` and `slow`, graphics included, warnings as errors | 4987 of 4987 |
| `graphics` | All of Skatepark, `soak` included, warnings as errors | 776 of 776 |

- `python3 tools/quick/quick_budget.py --preset ci --results build-ci/ctest.xml`: 3243 quick tests, none over 0.4 s; every listed test ran.
- Everything in the `dev` preset, the other applications included, last ran on 8b9641e5: 4337 of 4337.
- #1668, AddressSanitizer with the graphics tests on: `heap-use-after-free` at `watch_picture_tests.cpp:82` before, clean after. All Skatepark programs but the `soak` one ran under AddressSanitizer and UndefinedBehaviorSanitizer (one engine file, `settings_view.cpp`, without the null checks, which GCC cannot compile there): 743 test cases, no other report. "Slow frames change the picture that is drawn …" failed in those runs, beside other programs, because shading the park has a time budget per frame; it passes alone.
- #1657, the forced pair (same clock reading, 20 s grain): 20 of 20 failed before the fix, 0 of 30 after. On a file system without room the test now stops at `could not write …/given.json`; with a broken file it shows `This file is not a park, or it is damaged.`
- clang-format 23.1.5 and `tools/tidy/tidy_changed.py --base origin/main`: clean. The three `.cpp` files of the first round also compile with Clang and all warnings as errors.
- `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py --root .`, each against `origin/main`: clean.

| New test | Label | `dev` | Release |
| --- | --- | --- | --- |
| Ten built parks are real parks … | `long` | 9.7 s | 1.0 s |
| Every built park is watched … | `long` | 76 s | 7.7 s |
| A park file that comes while watching … | `long` | 3.4 s | 0.5 s |
| The biggest built park holds every part … | `long` | 4.2 s | 0.4 s |
| The start of every built park … | `long` | 2.4 s | 0.2 s |
| A smaller park after a big one … | `long` | 26 s | 2.6 s |
| WATCH shows in a park from a file the same ride … | `long` | 15 s | 1.8 s |
| In every built park the player stands still … | `long` | 35 s | 4.7 s |
| The biggest built park is in the list of a later session … | `long` | 21 s | 2.1 s |
| Nobody falls or touches in the built parks (10 cases) | `soak` | 58 to 98 s each | 4.7 to 12 s each |

**Web and Windows**

- Windows: MinGW checks the syntax and warnings of the 88 files of Skatepark and `labs/shared`, 0 bad, with the tests changed since in it. Nothing is linked or run there: CI skips Windows and the web on a step of the train, so the tests first run on Windows when the train goes to `main`.
- Web, on d3665ef1; only tests changed in Skatepark since: `kinetra` builds. In Chromium, as a desktop (1000 by 640) and as a phone with touch (390 by 844), two of the built parks (Plaza and the one with quarters all around) were opened with OPEN FILE and watched with the WATCH button: the park on screen is the built one, the riders move, RIDERS 8 gives "1 of 8", and the park is still there after going back. A file picked while WATCH is open opens BUILD with that park, and WATCH then shows it. No console errors.
- **Not checked:** the other eight parks in a browser, a real phone, frame times in a browser.

## Review notes

- **`main` is in the branch.** The first merge commit keeps none of the branch's older copies of #1436 and #1534: its tree is `main`'s. The train and this branch both have `main` 4252989c.
- **Dropped from the old branch:** "Leaving Skatepark from WATCH asks first when the park is not saved, and nothing is lost". `main` has "Leaving from WATCH asks about the unsaved park too, and nothing is lost" (`parks_screen_tests.cpp`), for every way of operating. Its second half, leaving without a change, is in "The launcher is reached from WATCH as from the ride" (`watch_use_tests.cpp`).
- **Kept, though it looks double:** "A park file that comes while watching …". `main` tests a file *dropped* in WATCH; this one comes from the browser's file dialog, and WATCH is opened again on it.
- The two lines in `session.cpp` of the old branch are on `main` with #1534.
- **Not done for #1657:** the same clock-only folder name is still in `labs/dotio/tests/hud_file_tests.cpp`, `labs/shared/tests/file_picker_tests.cpp`, `labs/shared/tests/storage_tests.cpp` and `launcher/tests/` (`gif_tests.cpp`, `menu_tests.cpp`, `runtime_tests.cpp`). That the shared folder caused the failure on Windows is likely, not proven.

### For the next worker

- `built_parks.h` holds the ten parks for any test; `parks_player.h` and `watch_helpers.h` cannot be in one test file.
- A second test of the longest time standing needs a decision first: 5.25 s in the Yard with seed 3 (#1663).

Sessions: [worker](https://claude.ai/code/session_01X7aQDCsUg91CJWzY4jcNvZ) · [tester](https://claude.ai/code/session_01X7aQDGWFr2DmjV4BSrvh7X) · [reviewer](https://claude.ai/code/session_01X7aQDCTFuHZDzBZYLzovtR) · [orchestrator](https://claude.ai/code/session_01X7aQDGKLWQZu3DDYv7BcwW)

Effort: 144.2k tokens written (≈ 222 pages) · 28.9M read · $29.67 at 2026-12 prices, 19:45 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCsUg91CJWzY4jcNvZ","role":"manager","written":144167,"read":28924657,"usd":29.67,"model":"opus","at":"2026-12-23T19:45:41Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
