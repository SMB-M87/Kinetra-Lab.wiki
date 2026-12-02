# refactor(i4sim): adopt Kinetra's label stack and menu rows through a setter

*Pull request [SMB-M87/Kinetra-Lab#326](https://github.com/SMB-M87/Kinetra-Lab/pull/326), merged 2026-12-02 from `refactor/i4sim-presentation-mechanisms`.*

## What and why

Refs #241. Step 3 of i4sim's class split, Lab's half of the presentation slice ([design, i4sim](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim)): i4sim adopts the mechanisms that SMB-M87/Kinetra#147 extracted from it, `kinetra::LabelStack` ([label_stack.h](https://github.com/SMB-M87/Kinetra/blob/main/include/kinetra/view/label_stack.h)) drawn by `kinetra::DebugLabels` ([debug_view.h](https://github.com/SMB-M87/Kinetra/blob/main/include/kinetra/runtime/debug_view.h)), and `kinetra::DebugSetter<Settings>` ([debug_menu.h](https://github.com/SMB-M87/Kinetra/blob/main/include/kinetra/view/debug_menu.h)), and drops its own versions. Lab's pointer already records Kinetra main past that merge (#319 at `b1077a6`, now #321 at `fde0b30`), so this pull request changes only i4sim and its README. **No recorded result changes and no capture changes.**

One commit per mechanism, each the mechanical replacement that Kinetra#147's *Lab's adoption* describes (its trial kept every result and capture byte for byte):

1. **Name labels (`DebugLabels`).** `world_view.cpp`: the class `LabelStack` goes. `draw_world` makes a `DebugLabels labels(runtime)` and passes each anchor in the runtime's world, `flip_y(shown_position(mover, blend))` and `flip_y(producer.definition.position)`, which i4sim's own `add` computed itself. No style is passed: Kinetra's defaults are i4sim's look. The comment that says why (names above their bodies, moved up until clear, so dense parking rows stay readable) stays at the call. `bitmap_text.h`, `<string_view>` and `<vector>`, used only by the removed class, go.
2. **Motion rows (`DebugSetter`).** `controller.{h,cpp}`: `change_motion`, `motion_check` and `motion_number` go for `motion_setter()`, a `kinetra::DebugSetter<MotionSettings>` whose `get` copies the simulation's motion settings and whose `set` calls `configure_motion`, clearing the message or showing the simulation's refusal, as `change_motion` did. `add_motion_entries` and `add_traffic_entries` build their check and number rows with `rows.check(...)` and `rows.number(label, text, decrease, increase)`; SPEED, FORCE and HORIZON's text takes the value (`[](const MotionSettings &m) { return number_text(m.speed); }`). The PROFILE and PLANNER lists change through the same `rows`. STEP and RESET PARAMETERS keep `change_step`, which scales UPS.

The i4sim README names `DebugLabels` beside `world_view.cpp` and describes the motion rows through `motion_setter()` under *Menu entries*.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| PROFILE and PLANNER | Their `choose` captures the menu build's `rows` (`rows.change(...)`) | Kinetra#147's plan calls `motion_setter().change(...)` per click; the captured setter is the same pair of functions, already made for the rows below, and keeps the call on one line |
| Includes in `world_view.cpp` | `bitmap_text.h`, `<string_view>` and `<vector>` dropped | Only the removed class used them; include what is used |

**The mathematics allowlist does not shrink**: none of its lines names `world_view.cpp` or `controller.cpp` (`check_math.py --base origin/main`: nothing new, 67 allowlisted lines).

## Recording

Nothing recorded changes.

- **Golden and pressure lines.** `KINETRA_PRINT_GOLDEN=1 ./build-graphics/kinetra_i4sim_golden_tests` and `... kinetra_i4sim_pressure_tests` (Release): the whole output on `main` and on the branch is identical (`diff`, source paths normalized); 12 of 12 golden cases pass.
- **Standard sweep**, Release: `./build-graphics/kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` ends with **`Every run equals the recording`** (wall time 111.7 s of 150 s).
- **i4sim captures.** `xvfb-run -a ./build-graphics/kinetra_capture DIR` with all 12 i4sim scenes (`i4sim`, `i4sim-debug`, `i4sim-aids`, `i4sim-preview`, `i4sim-clip`, `i4sim-debug-clip` and the six showcase clips), from the branch and from `main` (`5b472b1`) built the same way: `diff -r` finds **no difference** (1778 files).

## Verification

Ubuntu 24.04, GCC 13; Kinetra at `fde0b30` (the pointer on `main`, unchanged by this pull request). The branch was first verified against Kinetra `cbbec01` and `b1077a6`, both with the same results; after #320 and #321 merged, `origin/main` (`5b472b1`) was merged into the branch without conflict, and every run below is on that merge (`a8b5c9f`) against `main` at `5b472b1`.

- The recordings above.
- `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and Kinetra warnings on): passed, **no warnings**. `ctest --preset dev -LE soak -j4`: **580/580 passed**.
- `cmake --preset graphics && cmake --build --preset graphics`; `xvfb-run -a ctest --preset graphics -R 'kinetra_i4sim|kinetra_smoke:i4sim|kinetra_capture' -j4`: **324/324 passed**, the controller suite among them (*the number rows show their value and step it*, *the recovery and traffic entries are check boxes on the motion settings*, *a motion setting the simulation rejects shows its reason and changes nothing*).
- `clang-format` 23.1.5 (CI's pinned version) `--dry-run --Werror` on the changed C++ files: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places. `git grep -n 'LabelStack\|change_motion\|motion_check\|motion_number' -- ':!external'`: nothing. `git diff --check`: clean.
- `python3 tools/verify/verify_impact.py`: Full (i4sim presentation); its targeted commands are covered by the runs above, and the pull request's CI runs the rest on Ubuntu and Windows.

## Review notes

- Compare the removed code with Kinetra's: `git show a012d27^:labs/i4sim/src/presentation/world_view.cpp` (class `LabelStack`) against `LabelStack::place` and `DebugLabels::add`, and `git show 1a56138^:labs/i4sim/src/controller.cpp` (`change_motion`, `motion_check`, `motion_number`) against `DebugSetter`. Kinetra#147's review notes show that each sum keeps i4sim's bits with the defaults; the captures above confirm it for i4sim.
- What differs is validation only, on paths i4sim never takes: `DebugLabels::add` throws for a point the camera maps off the finite screen; `DebugSetter` throws when a row is made without `get` or `set`, which `motion_setter()` always sets.
- A check row's `active` and a number row's `value` now read a copy of the motion settings (`get`), where they read a reference; a few hundred bytes per row and frame while the menu shows.

---
_Generated by [Claude Code](https://claude.ai/code)_
