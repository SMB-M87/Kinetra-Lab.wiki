# feat(demo): SHOWCASE layer draws stops, lures and formation slots

*Pull request [SMB-M87/Kinetra-Lab#783](https://github.com/SMB-M87/Kinetra-Lab/pull/783), merged 2026-12-11 from `feat/255-showcase-layer`.*

## What and why

Closes #255

Demo's showcase scripts steered their agents by points nobody could see. A new debug layer, **SHOWCASE**, the last row of LAYERS, draws them over the scene:

- **Shuttle** (Doorway, Corridor, Crossing, Circle, Bottleneck, Rally): each agent's stops in the order it visits them, a dot at each stop and a ring at the stop it heads for or holds at.
- **Follow** (Fleet, Swarm): each lure's loop and the lure on it, each agent's formation slot where it is now, and a line from the agent to its slot, so how loosely a formation is held shows.

It sits under Demo's Learn (#701) and has its explain card, `demo.layer.showcase`, so `unexplained` stays at zero. To draw it, `Showcase` and its scripts gained read-only accessors: `stops(index)`, `lure_count()` and `lure_loop(index)`.

Fleet, with SHOWCASE on (lure loop, slots, agent-to-slot lines):

![showcase-fleet](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/b783d84d825ce350172dfb68991905530ca8a248/.mockups/255/showcase-fleet.png)

Doorway: the stops of each shuttle, the ring at the next stop:

![showcase-doorway](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/b783d84d825ce350172dfb68991905530ca8a248/.mockups/255/showcase-doorway.png)

Both from `kinetra_capture` at seed 42, with a temporary scene that is not part of this change: open LAYERS, click SHOWCASE, wait four seconds. The pictures live in a commit of this branch and are removed in the next one.

## Release video

- **Title card** Demo shows what its showcases steer by
- **Plain narration** In Fleet, switch SHOWCASE on: the orange loop is the lure's track, each ring is a place in the formation, and the thin line shows how far each ship trails behind its place.
- **Programmer narration** The SHOWCASE layer draws the showcase script's own state: a shuttle's stop list and next stop, a follow script's lure loops, lure positions and `slot_position()`; the agent-to-slot line makes the quarter-second retargeting of loose formations visible. Film Fleet at seed 42 for one lap, then Doorway for one turn.

## Verification

Kinetra-Lab block (`lab`):

- `cmake --build --preset dev` on the targets of `verify_impact.py`; `ctest --preset dev-fast` on its regex: 229 tests passed (the four debug-menu tests that list the LAYERS rows now end with SHOWCASE; a new showcase test covers the accessors).
- `cmake --build --preset graphics --target kinetra_demo_presentation_tests kinetra_demo kinetra_capture kinetra_runtime_tests`; `ctest --preset graphics -R 'kinetra_graphics:'`: 15 passed (the launcher test that counts Demo's LAYERS rows now expects eight).
- `cmake --build --preset graphics --target kinetra_demo_presentation_tests kinetra_demo kinetra_capture`; `ctest --preset graphics -L graphics -R 'kinetra_demo_graphics|kinetra_smoke:demo'`: 11 passed.
- clang-format `--dry-run --Werror` on the changed files; `tidy_changed.py --base origin/main`: 8 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`, `make_cards.py ... --check`: clean.

## Review notes

- **Color**: `layer_color::showcase` is `kinetra::ui::default_theme().colors.categories[0]` (the theme's orange), not a new hard-coded value, so #501's palettes recolor it through the theme. It is the only theme-derived layer color; the others are still Demo's own constants.
- **Defaults kept**: off at the start, like the other non-default layers; not a step of the tour (the tour walks layers that show in every scene, and Gravity, Maze and Terrain have no showcase). Chaos (roam) draws nothing: its random points are not stops, and #255 asks for stops, lures and slots.
- Showcase points are in the simulation's coordinates; Terrain, the only scene with a moving origin, has no showcase.

**For the next worker**: Demo's debug-menu tests list the LAYERS rows literally in four places (`debug_menu_tests.cpp`); a new layer updates all four, and the launcher's `kinetra_graphics:demo and i4sim start with their default debug layers on` (`launcher/tests/runtime_tests.cpp`) counts Demo's LAYERS rows too. `verify_impact.py` does not name that test for a Demo change; only CI's linux build found it. `cards.h` is regenerated with the `make_cards.py` command in `labs/demo/README.md` ("On screen"). A one-off capture scene in `tools/capture/src/scenes/scenes.cpp` (start the scenario, `toggle_debug_menu`, `click_debug_label`) is the quickest way to a screenshot.

Sessions: [worker](https://claude.ai/code/session_01PNJvEodiybkjFf5Pm4u4GP) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 55.0k tokens written (≈ 85 pages) · 23.3M read · $7.84 at 2026-12 prices, 03:51 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEodiybkjFf5Pm4u4GP","role":"worker","written":54996,"read":23305443,"usd":7.84,"at":"2026-12-11T03:51:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
