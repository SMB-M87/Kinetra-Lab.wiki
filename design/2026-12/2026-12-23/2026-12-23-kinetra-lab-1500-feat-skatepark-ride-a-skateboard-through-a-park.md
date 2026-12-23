# feat(skatepark): ride a skateboard through a park in 3D

*Pull request [SMB-M87/Kinetra-Lab#1500](https://github.com/SMB-M87/Kinetra-Lab/pull/1500), merged 2026-12-23 from `integration/262-skatepark-1`.*

## What and why

Part of #262. The first part of the Skatepark train: you ride a skateboard through a concrete park in 3D, from the launcher or with `kinetra_skatepark`. Each step was its own pull request into `integration/262-skatepark`, tested by a tester and approved by a reviewer. BUILD and WATCH come in a later part; nothing of them can be reached here.

| Step | What it brings |
| --- | --- |
| #1426 (L3) | The ride in 3D behind our own skateboard, in the launcher as THE PARK |
| #1463 (L4) | Materials, murals, surroundings, cast shadows and the hour of the day |
| #1420, #1452 (L5a, L5b) | A rider who stands, crouches, grabs, falls and gets up |
| #1419 (L6a) | Tricks and grinding in the logic |
| #1468 (L6b) | The board turns in a trick, the last trick stands in the strip, and the ride has its sounds |
| #1481 | A pumping rider reaches the bowl's coping, 1.8 m up |
| #1475 | A rider who holds a thin lip between the wheels falls instead of hanging there (SMB-M87/Kinetra#787) |
| #1422 | The engine pointer goes to SMB-M87/Kinetra 1f6b3619, with the repaired rolling body; the first ride is recorded again |
| #1409, #1410 (L9a, L10a) | Placing parts with undo, and a park in a file: code without a screen yet |

**To try:** `kinetra_skatepark`, or THE PARK in the launcher. W pushes, S brakes, A and D lean; hold SPACE and let go to pop, F with a direction does a trick, C shows the map, R goes back to the start. On a phone a stick and two buttons appear at a touch.

**Kinetra's `lab` job** fails on every pull request into Kinetra's `main` since SMB-M87/Kinetra#818, because the lab's side of it (#1422) was only on the train. This pull request brings it to `main`.

## Verification

Risk level: Full (`verify_impact.py --base origin/main`, rows of more than one area)

Run here on 71d86ae3, with `main` at 9638b62d; the note under the table says which rows ran on earlier content:

| Check | Result |
| --- | --- |
| `dev`: Skatepark with its slow and long cases, the launcher's menu, GIF, the shared guide, capture | 612 of 612 pass |
| `graphics`: Skatepark, the launcher, every lab's smoke, capture | 116 of 116 pass |
| ASan and UBSan: every Skatepark test | 230 of 230 pass |
| clang-tidy on the changed C++ files | clean |
| Web: the whole page with CI's Emscripten 7.0.3, the two checks under node, the browser smoke test (41 checks) and the storage check | pass, Skatepark among them |
| Windows compilers (mingw-w64 GCC 13 and Clang 18), syntax and warnings only, on 77 files of Skatepark, the launcher and capture | clean |
| `check_math`, `check_logic_io`, `check_comments`, `check_docs` with both wikis, the explain cards, the `tools/verify` tests | clean |
| Compiler warnings | 0 |

After the merge of `main`, #1481's last change (`rider_tests.cpp`) and e63056f4 touch only `labs/skatepark`. All its `dev` tests (326) and its graphics tests (27) ran again on the changed `rider_pose.cpp`, and the 96 play tests on the changed `ride_sound_tests.cpp`. The menu, GIF, capture and other graphics rows ran before both changes, the sanitizers before e63056f4. Skatepark's window-free tests also ran as Windows programs under Wine: 219 pass, and so do the 9 checks of the program by hand, the recorded ride among them. Not run here: the window tests on Windows, and Kinetra's own suites.

This pull request's CI is the full round. Not run anywhere yet: a phone, so the frame rate there is unknown.

## Review notes

**Paths outside `labs/skatepark`:**

| Paths | Why |
| --- | --- |
| `launcher/CMakeLists.txt`, `launcher/include/launcher/applications.h`, `launcher/src/applications.cpp`, `launcher/src/main.cpp`, `launcher/previews/skatepark-the-park.png` | Skatepark is the launcher's sixth lab, with one card |
| `launcher/tests/attract_tests.cpp`, `menu_tests.cpp`, `runtime_tests.cpp`, `variant_log.cmake` | The launcher's cases count and start six labs |
| `tools/capture/src/stage.cpp`, `src/stills.cpp`, `tests/capture_tests.cpp`, `tests/flash_tests.cpp` | The capture tool can ride, for the launcher's picture |
| `tools/verify/impact.md`, `tests/test_verify_impact.py` | Skatepark's rows |
| `tools/web/web_smoke.mjs`, `tools/release/README-windows.txt`, `tools/release/web/manifest.webmanifest`, `.github/workflows/release.yml` | Skatepark in the web smoke test and in the releases |
| `.github/workflows/ci.yml` | The check on Skatepark's explain cards |
| `.gitattributes` | The recorded rides in the tests keep their line endings on Windows |
| `README.md`, `AGENTS.md` | They name the lab |
| `external/Kinetra` | 5ca6725a to 1f6b3619, on Kinetra's `main` |

- **Fixed for `main`'s round:** e63056f4 repairs two faults that a train step's light checks cannot see. `rider_pose.cpp` kept an iterator of a `std::array` as a pointer, which the web's library does not allow; `ride_sound_tests.cpp` returned a count as `long`, which has 32 bits on Windows. The first is compared with the old code bit for bit, over 637 million inputs without a difference.
- **The web smoke test asks Skatepark for 30 frames in a 640x360 window**; the other rows still draw 120 frames at 1280x720. CI draws without a graphics card, and Skatepark's cost is per pixel: 0.5 frames a second in CI (83 of 120 frames in the limit of 180 s), and here 3.4 at 1280x720 and 8.8 at 640x360. It still proves that the page starts, draws, ends by itself and reports no error. The frame rate on a phone is #1511.
- **Conflicts with `main`:** `launcher/src/main.cpp` takes the scenario names from `demo::scenario_choices()` and keeps `skatepark` as a variant; `tools/capture/src/stills.cpp` takes `play_reversi_until` and keeps `ride_skatepark`; `launcher/CMakeLists.txt` links the skatepark next to `main`'s `Kinetra::Film`; `tools/verify/impact.md` keeps both sides, with the GIF rows of #1388.
- **Known limits:** with 8 riders a normal frame has 148,478 triangles of the plan's 150,000, but single frames that draw the park's shadows again have 227,740 (SMB-M87/Kinetra#825). A device that refuses the shadow maps shows no shadow under the board (SMB-M87/Kinetra#826). A slow rider who leans back falls off low ledges more often than before the engine's repair (SMB-M87/Kinetra#812).
- **The GIF button** of #1388 is not in Skatepark yet; it is a later small step.
- The launcher's picture of Skatepark is older than the look of #1463; pictures are renewed only when the user asks.
- The wiki pages of the steps follow after this merge. What a video can show stands in each step's *Release video*.

Sessions: [manager](https://claude.ai/code/session_01X7aQDCqfnJPRcPDY8nDs5G) · [manager of the steps since 23:54 UTC](https://claude.ai/code/session_01X7aQDEPxm5JsR1bH6tcYjx) · [orchestrator](https://claude.ai/code/session_01X7aQDDheMrZ9vWtgGtHxFY); testers and reviewers are named in the steps

Effort: 192.7k tokens written (≈ 297 pages) · 84.9M read · $27.68 at 2026-12 prices, 02:16 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCqfnJPRcPDY8nDs5G","role":"manager","written":192739,"read":84918044,"usd":27.68,"model":"opus","at":"2026-12-23T02:16:30Z"} -->

https://claude.ai/code/session_01X7aQDCqfnJPRcPDY8nDs5G

---
_Generated by [Claude Code](https://claude.ai/code)_
