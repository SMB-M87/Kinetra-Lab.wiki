# feat(launcher): MY DATA into every lab's settings panel (#937 step 3b)

*Pull request [SMB-M87/Kinetra-Lab#975](https://github.com/SMB-M87/Kinetra-Lab/pull/975), merged 2026-12-18 from `feat/937-my-data-in-settings`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a press shows its result | A press leaves a notice (`Notice`, `ImportWait`, as before) that `launcher::WithMyData`, a wrapper around every session a registration starts, runs in the lab's place until it leaves; the lab then runs on with its panel still open | An `ActionRow`'s `info` is fixed when the panel is built, and Lab's labs cannot reach the launcher's notices; the wrapper reuses MY DATA's notices unchanged and touches no lab's frame |
| Who gets MY DATA | `Options::my_data`, set by the `kinetra` program (desktop and web); captures, tests and the labs started alone leave it off | The wrapper hides a lab's class from `dynamic_cast`, which the tour, the capture stage and many tests use; without the flag they see the labs' own sessions and panels |
| How the rows reach the labs | `GuideMemory::data_rows`, which `kinetra_lab::settings_rows()` places after SOUND, before the help sections (`data_rows_of()`) | Every lab already takes its CALM MODE and SOUND from its memory |
| The rows' text | Desktop: DATA FOLDER, text the folder's path (NOT KEPT for `--data memory`); web: EXPORT `TO A FILE`, IMPORT `FROM A FILE`, short enough to stand beside the button | The panel was already taller than `scale()` assumes (below); one line each keeps the web rows at 36 panel pixels |
| Explain cards | `<lab>.settings.data_folder`, `.export`, `.import` in each lab's cards page | `with_cards()` names every labelled row's card |

## What and why

Part of #937: step 3b's Lab half of the plan in #950. MY DATA leaves the launcher's list and becomes action rows (`kinetra::ActionRow`, SMB-M87/Kinetra#409) of every lab's settings panel: EXPORT and IMPORT on the web page, DATA FOLDER on the desktop. IMPORT still opens the browser's file picker in the frame of the press: `on_press` runs inside the panel's update. The launcher's list holds the four labs; the capture tool and the tour count four cards. `external/Kinetra` is already at `b1552fb` on main.

## Release video

- **Title card** Your data, in every lab's settings
- **Plain narration** Open the settings of any lab: on the web page, EXPORT saves your settings and Dotio's records as a file, and IMPORT brings them into another browser. On the desktop, DATA FOLDER says where they are.
- **Programmer narration** MY DATA is no longer a card of the launcher: Kinetra's new action row puts it into every lab's panel, and the file picker opens in the frame of the press, as a browser demands. Film it in the web build (seed 42, Demo's first scene): open SETTINGS, press EXPORT, then IMPORT. The capture tool runs without MY DATA, so this one is filmed by hand.

## Verification

Block `lab`, on `17714dd`:

- `cmake --build --preset dev` of the impact table's targets, `ctest --preset dev-fast` on them: 1390 of 1390 passed.
- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics` on the impact table's regex: 143 of 143 passed.
- clang-format 23.1.5 `--dry-run --Werror` on every changed `*.h` and `*.cpp`: clean. Clang `-fsyntax-only -Werror` on `my_data.cpp`, `applications.cpp` and the four labs' sessions: clean. `tidy_changed.py --base origin/main`: 18 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`: clean. The four `cards.h` were made again with `make_cards.py`.

## Review notes

- **The panel's height, for Kinetra.** `SettingsOverlay::scale()` assumes 228 x 315. i4sim's panel (Lab's tallest) with both help sections open was already 361 high before this change; with MY DATA it is 397 (web) or 407 (desktop, the path wraps under its button). Closed, or with SIM CONTROLS alone open, it fits 315. At 1280 x 800 (scale 2) both sections open reach 14 pixels past the window on the desktop. `menu_tests.cpp` measures it; the fix is Kinetra's: `scale()` assuming about 228 x 420, filed as SMB-M87/Kinetra#410.
- **Not in the labs started alone** (`kinetra_dotio` and the others): `Options::my_data` is off there, as for captures. Easy to turn on in each executable if wanted.
- **Evo**'s panel is not pressed by the unit test: its worlds start with their school (`SchoolWait`); the test checks that its session is wrapped.
- From Kinetra#409's reviewer, for Kinetra: drop the header clause "update() reads nothing of the overlay after the call" (in SMB-M87/Kinetra#410).
- **The gamepad** (review): A presses a MY DATA row, so `Notice` and `ImportWait` now also leave on the gamepad's A and B.

### For the next worker

- A wrapper session hides the lab's class: anything that casts the session a registration created (`launcher::shown()`, the tour, the capture stage, tests) must look through `WithMyData::lab()` if it runs with `Options::my_data`.
- i4sim's blueprint screen has no settings panel; its factory (configuration 1 and up) has.
- `build-dev/kinetra_menu_tests` is at the build root, not under `launcher/`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnyDD4mvp4DyoUB6xM) · [manager](https://claude.ai/code/session_01PNJvEoLcpoB7GBTfSTuxKg)

Effort: 59k tokens written (≈ 91 pages) · 19.4M read · $6.44 at 2026-12 prices, 03:40 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnyDD4mvp4DyoUB6xM","role":"worker","written":59112,"read":19384355,"usd":6.43765978,"at":"2026-12-18T03:40:11Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
