# fix(labs): the tour leaves the debug mode and its layers as it found them

*Pull request [SMB-M87/Kinetra-Lab#951](https://github.com/SMB-M87/Kinetra-Lab/pull/951), merged 2026-12-16 from `fix/935-explain-debug-layers`.*

## Problem

With Debug Mode off in SETTINGS, `?` starts the tour, and its layer steps switched Debug Mode on themselves (`debug_ = true` in each lab's step) and selected their layers; those layers stayed on after the step and after the tour. The cause lies in Lab, not Kinetra: each lab's `TourStep::on_enter` (Demo `show_layers`, Dotio and i4sim `show`, Evo's SENSES step) did it, and nothing took the change back.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Debug Mode off | A step touches the debug menu and its layers only while Debug Mode is on; otherwise it shows only its card | The issue: explain mode never changes debug state while debug mode is off |
| Taking back | `kinetra_lab::Guide::keep_undo`: a step records how to undo each view change; the guide undoes them, latest first, before it enters the next step (Next or Back) and when the tour ends (DONE, Skip, or `?`) | One mechanism for the four labs, in the shared guide; no Kinetra change needed (`TourStep` has no `on_leave`, and the guide wraps `on_enter`) |
| What is taken back | The debug menu's visibility, its open section and the layers; not the inspected enemy, the followed grazer, FOOD or the statistics | Those are no debug state; Evo's tour keeps them as before |
| Opening a section | New `kinetra_lab::open_section(rows[, label])` reads or sets the open section | `DebugFolds` cannot be copied, so the section is restored through its heading row |
| Dotio's explain capture | Switches Debug Mode on with the debug shortcut before `?` | Its first step still shows AI STATES on, as the release video needs |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Demo, Debug Mode off (the reported path): no step draws a layer, shows the menu or the DEBUG button | `kinetra_demo_explain`: "with the debug mode off, the tour switches neither it nor a layer on" | Fails before, passes after |
| i4sim, Debug Mode off: neither the DEBUG button nor the menu at any step; DONE closes the menu in Debug Mode | `kinetra_i4sim_explain`: new case, and the tour case | Fails before, passes after |
| Dotio, Debug Mode off: debug and layers unchanged through the whole tour; on: each step shows only its own layers and section, DONE restores layers and menu | `kinetra_dotio_explain`: the tour case, and a new case | Fails before, passes after |
| Evo, Debug Mode off: SENSES stays off; on: SENSES only on its own step, Back re-enters it, Skip takes it back | `kinetra_evo_explain`: the tour case, and a new case | Fails before, passes after |
| The guide's undo order at Next, Skip and `?` | `kinetra_lab_guide`: "a step's view changes are taken back, latest first, …" | Unit |

## What and why

Closes #935

The tour no longer switches Debug Mode or a debug layer on. With Debug Mode on, a step still opens its section and switches its layers on, and the next step or the tour's end takes that back.

## Verification

- `python3 tools/verify/verify_impact.py` targets, `cmake --build --preset dev` and `ctest --preset dev-fast`: 1192 tests passed.
- Graphics: `cmake --build --preset graphics` and `ctest --preset graphics` on the impact targets: 117 tests passed.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean. Clang `-fsyntax-only` with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the four sessions and four of the five test files: clean.
- `cmake --preset tidy` and `tidy_changed.py --base origin/main`: 12 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`: clean.
- The new and changed tests failed with the session changes stashed: 5 in Demo, Dotio and Evo, 2 in i4sim.

## Review notes

- `Guide::set_steps` now wraps every step's `on_enter` with the undo; steps without changes record nothing.
- i4sim restores layers through their rows (its `ViewLayers` has no setter): each layer row the step switched on is switched off again, before the section is restored, so the row is still listed.

### For the next worker

- Demo's and i4sim's Debug Mode is private to the session: the tests switch it off by clicking DEBUG MODE in the settings panel through a mirror panel with the same Lab rows (as `i4sim/tests/presentation_tests.cpp` does). The DEBUG toolbar button's card (`<lab>.settings.debug_button`) shows only in Debug Mode, which makes a direct check.
- The Dotio explain capture (`tools/capture/src/scenes/style.cpp`) relied on the tour switching Debug Mode on; any new capture that starts the tour must switch it on itself.

Sessions: [worker](https://claude.ai/code/session_01PNJvEo4qo89wvc17A6NdoN) · [orchestrator](https://claude.ai/code/session_01PNJvEnuhd12JKSn8qRFytb)

Effort: 49.7k tokens written (≈ 76 pages) · 16.8M read · $5.49 at 2026-12 prices, 14:58 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo4qo89wvc17A6NdoN","role":"worker","written":49694,"read":16829030,"usd":5.4939427,"at":"2026-12-16T14:58:34Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
