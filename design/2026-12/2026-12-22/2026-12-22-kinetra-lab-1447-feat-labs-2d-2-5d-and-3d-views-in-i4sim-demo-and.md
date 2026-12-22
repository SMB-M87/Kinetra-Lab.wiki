# feat(labs): 2D, 2.5D and 3D views in i4sim, Demo and Dotio

*Pull request [SMB-M87/Kinetra-Lab#1447](https://github.com/SMB-M87/Kinetra-Lab/pull/1447), merged 2026-12-22 from `integration/481-views`.*

## Problem

i4sim, Demo and Dotio drew their world flat. The user wants to see every lab in 2D, 2.5D and 3D and to change the view while the world runs. This pull request brings the four steps of the plan in #1335 that do this for i4sim, Demo and Dotio to `main`, in one merge. Evo follows on a train of its own.

## Decisions

The plan's decisions are in #1335, and each step's own decisions are in its pull request. These are the ones a reader of this merge needs.

| Decision | Choice | Why |
| --- | --- | --- |
| The world | It stays 2D. Only the drawing and the pointing know the view | One seed and one input give the same run in every view |
| Where the switch is | VIEW is the first row of the settings panel; TAB goes to the next view | Option A of the sketches, chosen by the user |
| What is saved | Per lab, in `settings.json`. The first start is 2D, and so is a missing or damaged entry | A lab keeps the view you left it in |
| 2D | It keeps its old order of drawing calls | The pictures stay equal, pixel for pixel |
| What a click means in 2.5D and 3D | The first body that the line of sight meets, else the floor | You point at what you see |
| Rings, arrows and marks of a body | On its top. Routes, trails, zones and grids stay on the floor | At its foot they would show beside or under the body |
| Fitting the floor | F, FRAME SCENE, the first picture and COMPARE fit it in the chosen view. Changing the view alone does not | The place you look at stays |
| Dotio's enemies that appear in sight | In 2.5D and 3D they grow in within 0.4 s; in 2D they stand at once, as before | The tilted views show more floor than the 2D window. Keeping enemies out of sight there would change every run |
| Edge smoothing in 2.5D and 3D | On, as the engine sets it | Its cost is SMB-M87/Kinetra#768 |

Seen by the user: https://claude.ai/artifact/LfYWseLmUxo51YCqBbExCL on 2026-12-22

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The views work on `main` as they did in the steps | Every test of the four steps, on the merged content | dev, graphics |
| `main` keeps what it had | Every test of `main`, on the merged content | dev, graphics |
| 2D stays as it was | The three labs' pictures and fingerprints against `main` | by hand |
| CI's full run, which no step had | Its presets and checks, as far as a Linux container can run them | dev, graphics |

## What and why

Part of #481

**What a player gets.** In i4sim, Demo and Dotio you change the view of the running world with TAB, or with VIEW in the settings panel: 2D, 2.5D (from above at an angle) or 3D (with perspective). The world tips over in 0.4 s and goes on; it does not restart or jump. In calm mode the view changes at once. Clicking, tapping, dragging, aiming, explain mode, the debug layers, i4sim's COMPARE and Dotio's killcam and REPLAYS work in every view. Each lab remembers its own view.

**The four steps**

| Step | Pull request | What it brought |
| --- | --- | --- |
| 1 | #1341 | i4sim draws, picks and drags in three views; the view in the shared `GuideMemory` |
| 2 | #1346 | Demo, with its streamed terrain |
| 3 | #1366 | Dotio, with aiming, the killcam, REPLAYS and the maps |
| 4 | #1378 | The switch, the saved view per lab, marks on the tops of bodies, and the engine's own functions for pointing and fitting |

**What no step reviewed:** the merges of `main` into the train, and four commits that change only tests.

`main` was merged at 70d25e17, bbb93281, 198c60ca, 4d34dfa6, e86fab96 and a47fd35a. The last one had no conflict. The conflicts, each settled by hand:

| Merge | File | Both sides | Settled |
| --- | --- | --- | --- |
| 70d25e17 | `labs/dotio/CMakeLists.txt` | The step's library for tests; `main`'s label for long tests (#1367) | Both kept |
| 70d25e17 | `labs/i4sim/CMakeLists.txt` | The step's `picking_tests.cpp`; `main`'s label for long tests | Both kept |
| 70d25e17 | `labs/dotio/tests/replay_studio_tests.cpp`, `launcher/tests/menu_tests.cpp` | New tests of the step; `main`'s `long` label on the test after them | Both kept |
| 70d25e17 | `external/Kinetra` | e02f8fe1 and 55e9a4de | 55e9a4de, which `main` records and which contains the other. It adds the rolling body; nothing that the views use changed |
| Step 4 at 5ca2ff8e | `labs/dotio/tests/replay_studio_tests.cpp`, `labs/i4sim/tests/picking_tests.cpp` | New tests of the review round; the `long` label that 49a79d7f put on the test after them | Both kept |
| 198c60ca | `labs/i4sim/tests/explain_tests.cpp` | The step's tests and #1391's test at the end of the file | All kept |
| e86fab96 | `labs/demo/tests/explain_tests.cpp`, `labs/i4sim/tests/explain_tests.cpp` | The step's own helpers, which know the VIEW row; #1415 moved those helpers to `labs/shared/tests/include/kinetra_lab/testing/explain_session.h` | The shared helpers, for the views' tests too. `toggle_debug_mode` there got a last parameter, `with_view`, off by default, because the row DEBUG MODE lies one lower in a panel with VIEW. One new test covers it in `explain_session_tests.cpp`. The test cases themselves did not conflict |
| e86fab96 | `external/Kinetra` | 55e9a4de and d8316830 | d8316830, which `main` records since #1408 and which is on Kinetra's `main` |

- No test of either side is missing. Before the last two merges: 2768 test cases on the train and 3012 on `main`, 2634 of them from before both, made 3146. With e86fab96: 3146 here and 3026 on `main`, 3012 of them from before both, plus the new one make 3161. `main` itself took away 8 tests of Evo (its own GIF writer and the schools' reports went) and renamed 3 of i4sim; they stay that way.
- Merged by Git without a conflict, with changes from both sides, and read by hand or by the reviewer. Each holds both sides:
  - at 70d25e17: `labs/demo/CMakeLists.txt`, `labs/demo/tests/explain_tests.cpp` and `labs/dotio/tests/killcam_tests.cpp`
  - at bbb93281: `launcher/tests/menu_tests.cpp` and `launcher/tests/runtime_tests.cpp`
  - at e86fab96: `labs/dotio/tests/map_tests.cpp`, `labs/i4sim/tests/presentation_tests.cpp` and `tools/verify/impact.md`
- `labs/dotio/tests/explain_tests.cpp` is equal to the one on `main`: the train does not change it.
- **The engine from 55e9a4de to d8316830:** nothing changed for the views. The VIEW row (`view_row`, `ChoiceRow`) is the same code. `settings_view.h` got a GIF button for the top bar, hidden until a lab asks for it; without it the buttons keep their places. The smooth edges are drawn as before: closing the scene got an opacity, which is 1 here and then takes the old path. The tilted drawing (`Solids`, `SolidPicker`, `raised`, the scene's camera) did not change. The lit scene, the frame history and the held sounds are new and unused here.
- #1391 (i4sim's contact seconds) was read by hand. The views change nothing in i4sim's simulation, snapshot or `hud.cpp`: those files, `pinned.snapshot` and #1391's tests of the simulation are equal to those on `main` and pass unchanged. The HUD takes its *Duration* from the simulation, which does not know the view.
- `labs/evo`, `labs/reversi` and `labs/skatepark` are equal to those on `main`. Evo's and Reversi's settings panels have no VIEW row, and TAB keeps its job in Evo.

The commits that are not merges:

| Commit | What | Why |
| --- | --- | --- |
| 49a79d7f | 21 tests of the views get the `long` label | They took about a second or more. `main` labels such tests since #1367 |
| 5898cd45 | *a framed replay zooms in small steps…* gets the `long` label | It takes about 4 seconds: every pair of views on five windows |
| 146bd7e2 | Three tests in Dotio's `scene_view_tests.cpp` take their empty input from a `SyntheticInput` | CI's `check_test_input.py` refuses an `Input` that a test builds itself. It runs only in the full matrix |
| dae39f07 | A loop variable in Dotio's `picking_tests.cpp` gets another name | It hid a name of the file. Clang refuses that (`-Wshadow`), GCC does not; CI has Clang only in the full matrix |

A `long` test is left out of `dev-quick` only. `dev-fast`, `ci`, `headless` and every other preset still run it.

## Release video

- **Title card:** One world, three views
- **Plain narration:** Dotio, seed 42, LEGENDARY: press TAB twice during a fight. The world tips over to 2.5D and then to 3D while the fight goes on. Then the settings panel with VIEW, and the same key in Demo and i4sim.
- **Programmer narration:** The view is only the camera, so one seed and one input give one fingerprint in every view. i4sim, blueprint 3840x2400: close an aisle and press TAB; the barriers stand up.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/main`)

The head is 7f9dbb42: `main` at a47fd35a, step 4 as merged in 3adb1e98, Kinetra d8316830. All runs on Linux, in a container without a graphics card. Each table names the commit it ran on.

**On 74a44baa**, the head before the last merge (`main` at e86fab96, the same Kinetra):

| Check | Result |
| --- | --- |
| `cmake --build --preset dev` and `cmake --build --preset graphics`, every target | No warnings |
| `ctest --preset dev-fast -j4`, all labs | 3026 of 3026 pass |
| `ctest --preset graphics -L graphics -j4`, all labs | 444 of 444 pass |
| The `asan` preset (address and undefined behavior): every target; i4sim, Demo, Dotio and the shared code with the merged explain tests, without the soak tests | 1191 of 1191 pass. The preset builds no window, so the four explain suites are not in it: they ran in a second build of it with the runtime on, 89 of 89 pass. That build leaves out the null and nonnull checks, because GCC with them refuses a `static_assert` in the engine's `settings_view.cpp`, older than this work |
| 2D against `main` at e86fab96: i4sim 748 pictures, Demo 984, Dotio 1305 (play, every layer, zooms, clicks, drags, COMPARE, killcam, REPLAYS) | All equal, pixel for pixel. Demo's session in Terrain drops ticks while it loads, so its 3 pictures at 1280 pixels vary from run to run, on `main` too; in 5 runs of each side both gave the same three outcomes |
| Every lab through the launcher at 1280, 390 and 844 pixels wide, settings panel closed and open, against `main` at e86fab96 in 2D | Only the open panels of i4sim, Demo and Dotio differ: the VIEW row |
| The `ci` preset with Clang 18: the suites with a test file that the merge of e86fab96 changed | No warnings |
| `python3 tools/tidy/tidy_changed.py --base origin/main --jobs 4` | 57 runs clean |

**On the head 7f9dbb42.** Against 74a44baa it changes only `.github/workflows/ci.yml`, `tools/ci/tests`, `tools/verify/impact.md` and `tools/verify/tests` (#1417, #1421):

| Check | Result |
| --- | --- |
| `python3 -m unittest discover -s tools/ci/tests` | 173 of 173 pass |
| `python3 -m unittest discover -s tools/verify/tests`, against the built `dev` and `graphics` trees | 37 of 37 pass on both. The eight rows of `impact.md` that the views changed name only suites they build, which #1417 asks |
| CI's Python checks: `check_math.py`, `check_logic_io.py`, `make_cards.py --check` for the five labs, `check_comments.py`, `check_copies.py`, `check_test_input.py`, `check_docs.py` with both wikis, and clang-format on the changed files | Clean; the mathematics allowlist did not grow |

**On older heads** of this branch, with Kinetra 55e9a4de. The two merges after them brought the test changes of #1415, Evo's repairs (#1401), the newer engine and CI's own files:

| Commit | Check | Result |
| --- | --- | --- |
| a19dc552 | The `ci` preset, Release with GCC: every target; i4sim, Reversi, the captures, the smoke tests and one of Evo's | No warnings; 1013 of 1013 pass |
| a19dc552 | The `headless` preset: every target; i4sim, Reversi and one of Evo's | 571 of 571 pass |
| a19dc552 | The `ci` preset with Clang 18, every target (CI has a newer Clang, on Windows) | Every file of the views compiles without a warning. `labs/shared/tests/control_tests.cpp` and `labs/reversi/tests/session_tests.cpp` of `main` do not build with it; CI's Clang passed both on `main` at 4d34dfa6 |
| a19dc552 | The `web` preset: build, Dotio's agent check, Evo's world check, `web_smoke.mjs` on the packed site and `web_store.mjs`, in Chromium | All pass |
| a19dc552 | `kinetra_capture --stills`, all 37 menu pictures, against `main` at 4d34dfa6 | All equal |
| c8eb6a56 | `ctest --preset dev -L "soak\|slow" -j4` | 28 of 28 pass |
| 5898cd45 | The whole `ci` preset and the whole `headless` preset | 3391 of 3391 and 2112 of 2112 pass |
| 5898cd45 | The MinGW cross build of the `windows` preset | Every program compiled and linked |

**Not run**

- On the head or on 74a44baa: the whole `ci` and `headless` presets, the web build and the Windows cross build. CI runs `ci`, `headless`, the web and Windows on this pull request.
- On the head or on 74a44baa: the soak and slow tests. CI runs them, the sanitizers, `fuzz` and `coverage` only after the merge, on `main`. Soak and slow last passed here on c8eb6a56.
- On the head itself: the builds and the suites. They ran on 74a44baa, and the last merge changes no source file.
- The tests on Windows. CI builds and tests there with GCC and Clang.
- Kinetra's own suites at d8316830. They passed here at 55e9a4de; the newer commit has only Kinetra's own CI behind it.
- The sanitizers for Evo, Reversi, the skatepark and the launcher at this content.
- `fuzz`, `coverage` and actionlint.

**Not measured or checked, for you to judge**

- Frame time in 2.5D and 3D on a real graphics card, on a phone and in the browser, above all with smooth edges (SMB-M87/Kinetra#768). When the processor also does the drawing, a tilted frame takes about 2 to 5 times as long with them. Please try Dotio in a full fight, Demo's `terrain` and i4sim's 8640x4800.
- Dotio's enemies that grow in, in plain sight. In three runs of 120 s without input, 304 enemies appeared: none inside the window in 2D, 31 in 2.5D and 74 in 3D. Is growing in enough? Keeping them out of sight in the tilted views too would change every run, also in 2D.
- How the views, the barriers and the marks on tops look and feel in play. They were judged from still pictures; nobody has played in 3D.
- Changing the view does not fit the floor again: in i4sim, press F after TAB.
- Demo in 3D: the far part of Terrain shows ground without agents, a click near the top at the widest zoom can answer "no route", and a window that shows more than 1000 units cuts the far terrain off.
- In 3D the frame on Dotio's map is wider than what you see near the bottom of the window, because it is a box around a trapezium.
- On a phone, names cover much of i4sim's floor, in 2D as well.
- A drag that leaves the window points at the floor, not at a body.
- In Dotio's REPLAYS: TAB to 3D, FRAME SCENE while the view still tips over, and TAB again within the same 0.4 s can change the zoom by about 25 % in one frame, in any window (19 % when the window has the size of the replay). Step 4's reviewer agreed to leave it.
- A controller cannot open the settings panel yet. That is SMB-M87/Kinetra#750.

Older than this work and left as they were: #1355 (Demo, walls missing at the edge with the free camera in 2D) and #1384 (Dotio, M on the end screen opens the map behind the card).

## Review notes

- Every step was tested and reviewed in its own pull request. New here are the merges of `main` and four commits in tests, listed above.
- Start with `GuideMemory::follow_chosen_view` in `labs/shared/include/kinetra_lab/guide.h`, then `picking.cpp` of each lab.
- The explaining pages follow after the merge, for all four steps together.

### For the next worker

- A step's light CI does not run Clang's warnings or the check of the tests' input. Compile each step with Clang once (preset `ci` with `-DCMAKE_CXX_COMPILER=clang++`), and run the check by hand: `python3 external/Kinetra/tools/check_test_input.py launcher/tests labs/demo/tests labs/dotio/tests labs/i4sim/tests labs/reversi/tests labs/skatepark/tests labs/shared/tests tools/capture`.
- A test that opens DEBUG MODE in a lab with the VIEW row calls the shared `toggle_debug_mode(..., rest, true)`.
- Evo needs `follow_chosen_view`, a `view_row` passed to `settings_rows`, a card `evo.settings.view` and its TAB key freed.

Sessions: [manager](https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq) · testers of [step 1](https://claude.ai/code/session_01PNJvEnHNps5bD4zWMYXwUg), [step 2](https://claude.ai/code/session_01PNJvEkKvKpgjRcpspQHg1D), [step 3](https://claude.ai/code/session_01PNJvEpycKjotDr148K1HVU) and [step 4](https://claude.ai/code/session_01PNJvEku2PRAFYiiGgyksKY) · reviewers of [step 1](https://claude.ai/code/session_01PNJvEkshmBMogAn46ZugEs), [step 2](https://claude.ai/code/session_01PNJvEobwov9UL71LPUorUA), [step 3](https://claude.ai/code/session_01PNJvEnxq9hrcENmMHTHaT9) and [step 4](https://claude.ai/code/session_01PNJvEobSYwdcoQKaonquZa)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq

Effort: 1020.2k tokens written (≈ 1570 pages) · 203.8M read · $161.24 at 2026-12 prices, 20:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEovY1KyG8aHDqjvZwq","role":"manager","written":1020199,"read":203836421,"usd":161.24,"model":"opus","at":"2026-12-22T20:46:36Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
