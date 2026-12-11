# feat(labs): calm mode in every lab, and the flash check

*Pull request [SMB-M87/Kinetra-Lab#809](https://github.com/SMB-M87/Kinetra-Lab/pull/809), merged 2026-12-11 from `feat/501-calm`.*

## What and why

Closes #501

Step L3 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/501#issuecomment-7606749586): calm mode in the labs, and the flash check.

- **CALM MODE in every lab's settings.** `kinetra_lab::settings_rows` takes the run's `kinetra::Accessibility` and adds Kinetra's `calm_mode_row` after FRAME TIMES, before the help sections; `settings_row("CALM MODE")` finds it. Each lab README's "On screen" has the card `<lab>.settings.calm_mode`, and the `cards.h` headers are regenerated.
- **One value for the run.** `kinetra_lab::GuideMemory` carries a `std::shared_ptr<kinetra::Accessibility>`; the launcher puts one value in the memory of every lab, so CALM MODE holds in every lab it starts. A session keeps the pointer (`kinetra_lab::accessibility_of`, a value of its own without a memory) and calls `kinetra_lab::apply_accessibility` at the start of `render()`: the Runtime's theme becomes `ui::theme_for(accessibility, theme)` with the default motion restored first, so turning calm off takes effect too.
- **Evo.** The campfire burns steady and the brain panel's surprise frame holds the full color of its sign under calm, read from `runtime.theme().motion.flashes` (`evo::flame_flicker`, `evo::surprise_color`).
- **Flash check.** `kinetra_capture_flash_tests` (graphics) starts Demo, Dotio, i4sim (on the captured blueprint, since its blueprint screen has no settings panel) and Evo through the capture stage, clicks CALM MODE on, and draws three seconds. It requires calm motion in the Runtime's theme on every frame, and fails on more than `kinetra::calm_flashes_per_second` flashes in any second, where a flash is a rise and fall of the frame's mean luminance by more than a tenth.
- Docs: `docs/launcher-overlays.md` (the row), `labs/README.md`, the capture README's suites, the impact table's new row.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the launcher hands the setting to every lab | A shared pointer in `GuideMemory`, which every session already gets | No new parameter on the eight `create_session` overloads and their callers; the memory is already "what the launcher keeps for a run" |
| Where the theme is applied | Every lab's session, at the start of `render()` | Kinetra's widgets and future animation (#220) read `Runtime::theme().motion`; only Evo has flashes today |

No look choices were made: colors are unchanged (Evo's surprise colors are the existing ones).

## Release video

- **Title card** Calm mode: no flashes, in every lab.
- **Plain narration** Open the settings in Evo, switch CALM MODE on: the campfire stops flickering, and the brain panel's frame holds still. Open another lab from the launcher: it is still on.
- **Programmer narration** One `kinetra::Accessibility` for the run, shared through the guide memory; each session turns it into the Runtime's theme, and drawing reads `theme.motion.flashes`. A graphics test measures every lab's first seconds for flashes.

## Verification

- `python3 tools/verify/verify_impact.py` targets, dev: built; `ctest --preset dev-fast` over its regex: 142 tests, all pass (after regenerating `cards.h`).
- Graphics: built the impact targets plus `kinetra_capture_flash_tests`; `ctest --preset graphics -L graphics` over the impact regex plus `^kinetra_capture_flash:`: 113 tests, all pass.
- clang-format 23 `--dry-run --Werror` on the changed files; Clang `-fsyntax-only` with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on every changed `.cpp`; `tidy_changed.py --base origin/main`: 21 runs clean.
- `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `tools/verify/tests`: pass.

## Review notes

- The flash check measures the whole frame's mean luminance, as the plan says: it catches full-screen flashes and large blinking areas, not a small flicker such as one campfire. The campfire and the surprise frame are covered by Evo's pure-function test instead.
- The flash test runs about 10 s, under the `graphics` label (not `slow`).
- For the next worker: a README card change needs `make_cards.py` per lab (the command is in each README's "On screen"), or the `*_explain` tests fail. i4sim's launcher entry opens the blueprint screen, which has no settings panel: use `Stage::start_i4sim`. `Stage::render()` is new, for checks that read pixels without writing a PNG.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpqYAAjZAU6Vtbnfvu) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 62.5k tokens written (≈ 96 pages) · 29.0M read · $8.91 at 2026-12 prices, 10:10 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpqYAAjZAU6Vtbnfvu","role":"worker","written":62455,"read":28973467,"usd":8.91,"at":"2026-12-11T10:10:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
