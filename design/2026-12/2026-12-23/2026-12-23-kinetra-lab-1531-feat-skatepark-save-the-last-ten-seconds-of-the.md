# feat(skatepark): save the last ten seconds of the ride with a GIF button

*Pull request [SMB-M87/Kinetra-Lab#1531](https://github.com/SMB-M87/Kinetra-Lab/pull/1531), merged 2026-12-23 from `ext/1521-gif-button`.*

## What and why

Closes #1521

Skatepark now has the GIF button the other five labs have: one press, or F9, saves the last ten seconds of the ride. It is the first 3D lab with this button; the engine lacked nothing for it.

On a phone 320 pixels wide the button would have lain over BUILD. There Skatepark's four buttons get narrower together, by 18%; from 360 pixels up nothing changes. Where the finger areas of GIF and BUILD still meet, one press does one of the two, never both.

## Release video

- **Title card** Save the trick you just did
- **Plain narration** You land something good and press GIF. The last ten seconds are a file you can send.
- **Programmer narration** The engine keeps small copies of the frames while you ride. On a cloud machine that draws in software this costs about 3 ms a frame, in 3D as in 2D.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/262-skatepark`)

CI runs only light checks on a pull request into the train, so the evidence is this local run on 869680e6423b704bbed15e0fa642412658b66cfe. It has the train at 3228b61c (the parks screen and #1518) and the tester's tests in it. The suites ran on the same tree just before it was committed (tree 56c53df4d88882fe09c630a6a23c8b9f73f79782), the web build after.

- `ctest --preset dev -R <the regex of verify_impact.py, and ^kinetra_gif:>`: 655 of 655 pass.
- `ctest --preset graphics -L graphics -R '(kinetra_skatepark_graphics|kinetra_smoke:skatepark)|(^kinetra_smoke:(demo|dotio|i4sim|evo|reversi|skatepark)$)|(kinetra_graphics|kinetra_smoke:launcher)'`: 96 of 96 pass. The launcher's GIF tests now also run Skatepark.
- New tests: a press on GIF by mouse and by finger, at its left, middle and right, on a desktop and on a phone of 320 pixels, leaves the ride and the builder equal to a run without the press; between GIF and BUILD a finger presses exactly one; the bar's buttons stay off GIF and hold their words from 320 pixels up.
- New tests with the parks screen open: a press on GIF by mouse and by finger changes nothing on its list, its name page or its question; its buttons lie clear of GIF's finger area at 1280 × 800, 390 × 844, 320 × 568 and 568 × 320; F9 while a park's name is typed leaves the name as it is.
- The tester added seven tests, which all pass, and found no fault in the change.
- Saved and looked at, on 40e47f53, before the parks screen came in: a GIF from `kinetra_skatepark` and one from `kinetra --variant skatepark`, by a mouse press in the real window (Xvfb). Each has 125 frames and lasts 10.0 seconds, shows the ride from start to end, and has no note in it. They are on [an artifact page](https://claude.ai/artifact/H86QaLoYNkbfXnNZ4uBVKY), private to its owner.
- Cost of the recording, also on 40e47f53, mean per frame, three alternating runs each, release build, software drawing:

| Picture | Without | With |
| --- | --- | --- |
| Skatepark, 390 × 844 | 62.7 ms | 65.5 ms |
| Skatepark, 1280 × 800 | 151.6 ms | 149.6 ms (less than the spread between runs) |
| Demo, 1280 × 800, to see the cost apart | 4.5 ms | 7.4 ms |

- Web (emsdk 7.0.3): `cmake --build build-web --target kinetra kinetra_skatepark` builds without an error or a compiler warning; em++ only says that its binaryen is version 134 where it expects 133.
- `tidy_changed.py`, clang-format, `check_docs.py` (without its wiki checks: no `origin/wiki` here), `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `make_cards.py --check`, `python3 -m unittest discover -s tools/verify/tests`: clean.
- Windows, a syntax check run by the manager on 869680e6423b704bbed15e0fa642412658b66cfe: `x86_64-w64-mingw32-g++-posix -fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` (mingw-w64 GCC 13), with the include paths and defines of each file's own build. The 56 files of `labs/skatepark` and the 13 of `launcher` in the `dev` build, `launcher/src/applications.cpp` among them, and from the `graphics` build `launcher/tests/runtime_tests.cpp` and `launcher/tests/gif_tests.cpp`: no error.
- One Windows error is on the train and not from this change: `labs/skatepark/tests/presentation_tests.cpp:952`, a sign conversion from #1516. This pull request does not touch that file. It is repaired in #1544 (6e4043cd), which comes into the train with `main`.
- Not done: a measurement on a real graphics card or a phone.

## Review notes

- Five files outside the lab, allowed by the outside orchestrator: `launcher/src/applications.cpp` ("skatepark" in the names of `with_gif`, and its variant in the loop of `applications()`) and `launcher/tests/runtime_tests.cpp` ("skatepark" in `gif_labs`), and line 119 of `docs/media/README.md`, which is `main`'s version of a wiki link whose heading is gone. After the review also `launcher/tests/gif_tests.cpp` (Skatepark among the labs started alone) and the GIF row of `tools/verify/impact.md` (a change to Skatepark's session selects the GIF tests).
- `with_gif` indexes its names by the variant, so the launcher and `main.cpp` change in one commit.
- Found by the tester, not changed here: while a thumb holds the stick, a tap on GIF saves nothing, and CAMERA does the same. The engine's `read_gestures` counts a tap only when no other finger was down (`company == 0`). Filed as SMB-M87/Kinetra#856.
- For the wiki: Launcher-overlays-gif, Launcher-overlays and Labs say that Skatepark has no GIF button. It has one now.

### For the next worker

- A GIF is written one frame per drawn frame. Where drawing is slow, as in software at 1280 × 800, saving takes long (more than 30 seconds with two programs at once); use a small window to try it.
- In `session.cpp`, `panels` is the input the settings panel reads and `input` is what is left for the ride, the builder and the parks screen. New controls read `input`.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGS1bVQzogwkkWU6o3) · [tester](https://claude.ai/code/session_01X7aQDF7DUg6kMU98tYuBE5) · [reviewer](https://claude.ai/code/session_01X7aQDEP4gypq9sSsG2pEUA) · [orchestrator](https://claude.ai/code/session_01X7aQDEPxm5JsR1bH6tcYjx)

Effort: 68.8k tokens written (≈ 106 pages) · 34.4M read · $10.89 at 2026-12 prices, 06:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGS1bVQzogwkkWU6o3","role":"worker","written":68792,"read":34369458,"usd":10.89,"model":"opus","at":"2026-12-23T06:46:42Z"} -->

https://claude.ai/code/session_01X7aQDGS1bVQzogwkkWU6o3

---
_Generated by [Claude Code](https://claude.ai/code)_
