# feat(evo): overlays with their legend (#629 step 2)

*Pull request [SMB-M87/Kinetra-Lab#797](https://github.com/SMB-M87/Kinetra-Lab/pull/797), merged 2026-12-11 from `claude/629-overlays-legend`.*

## Problem

Step 2 of #629: Evo has debug layers for single bodies, but nothing that shows at a glance where things happen over the ground. The plan asks for overlays switched in the debug menu, each a grid the logic computes headless, and a legend built from Kinetra's `kinetra::ui::legend()` in the lab's theme.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the grids live | `labs/evo/include/evo/overlays.h`, `src/overlays.cpp` in `kinetra_evo_logic`, plain data (`kinetra::CellGrid<float>`) | Headless and testable; the observatory can store them later (not wired here) |
| Raster | `kinetra::CellGrid` and `kinetra::grid_cell()` | `check_math` flags raster mathematics in Lab; Kinetra already has it |
| Grid area | The camera's view within the world's bounds, on whole cells of the raster from the origin; cells of 4 world units, doubled until at most 4096 cells | A far zoom on the open world stays cheap, and a cell is the same square at any pan |
| Territory | `Territory` observed after every tick in `Application::advance()`: each grazer marks its 4-unit cell with its tribe and time; marks older than 60 simulated seconds are forgotten (once a second); a cell shows the freshest mark, fading over the minute; cleared at restart | "Who was where in the last minute" at the cost of one pass over the creatures a tick |
| Light and smoke | Two rows, FIRE LIGHT and KILN SMOKE, from `World::lit()` and `World::smoky()` at each cell's center | They mean different rules; the legend tells them apart |
| Hearing | A line from each listener to the living caller it heard (`Creature::heard_from`) | "Who hears whom" is a pair, not a density |
| Energy | A dot on each creature, `mixed(theme.danger, theme.on, share)` | Red to green from theme roles, never a hard-coded color |
| Colors | Food, light, smoke, hearing from `theme.colors.categories` (2, 3, 7, 1); territory per tribe from `census_color()` as `draw_census()` does; all read from `overlay_theme(runtime)` | A later color-blind palette (#501) applies without changes here |
| Legend width | `overlay_legend_width()`: the widest of its title and rows (swatch, label, note, check) as `legend()` lays them out, at least 160 panel px | A fixed width let the `nothing` notes run past the legend |
| Legend place | Left edge: from `flows_panel_clear_top` (48 px, below the top row of toolbars, `?` and title) down to 6 px above the hint strip, which keeps above `statistics_top()` (census, population graph, flows panel); rows that do not fit are left out | Checked in the code: top row = toolbars/title, top right = brain panel and debug menu, bottom right = population graph, bottom left = census, flows above it, hint strip above that. The left edge below the top row is the only free column |
| Legend input | A press on a row hides that row's colors (`Application::legend_hidden`, by label, kept across restarts like the switches); a press on the title folds it; the press goes no further (selects no creature), and a right click on it drops no food | As `legend()` intends; state is plain data on `Application` so render and input share it |
| Legend `nothing` | Each overlay says why it draws nothing in view: no food here, no fire burns here, this world has no camps, no creature heard a call, no grazer stood here in the last minute | The legend explains an empty overlay |
| Overlays shown | While `Application::debug` is on, like the layers | Same switch as the menu they come from |
| Explain mode | Cells and lines registered right after the ground's areas, beneath what stands on them; the legend's rectangle and each row with its card | A creature keeps its own card over an overlay |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Grids on whole cells, clipped to bounds, capped by doubling | `overlays_tests.cpp` | Unit |
| Food counted once per piece; light exactly where `lit()`; no smoke without a kiln | `overlays_tests.cpp` (a settling world that lights a fire) | Unit |
| Heard calls link listener to living caller | `overlays_tests.cpp` (grazers that call) | Unit |
| Territory marks tribes, forgets after a minute, clears | `overlays_tests.cpp` | Unit |
| Determinism | Two runs of the same world give the same grids, tribes and calls | Unit |
| Application observes every tick, restart forgets, OVERLAYS rows with cards | `overlays_tests.cpp` | Unit |
| Every overlay explained, legend registered, nothing unexplained | `explain_tests.cpp` (every world, OVERLAYS open, all on) | Session |
| FOOD draws over the ground; a press on its legend row hides and shows it and selects no creature drawn under it; a right click drops no food; the title folds | `presentation_tests.cpp` | Graphics |
| No note runs past the legend | `presentation_tests.cpp`: every overlay on, the warning color inside the legend and none to its right | Graphics |

## What and why

Part of #629 (step 2 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/629#issuecomment-7611098715)).

The debug menu gets an OVERLAYS section with TERRITORY, FOOD, FIRE LIGHT, KILN SMOKE, HEARING and ENERGY. Each is computed headless in the new `evo/overlays.h` and drawn in the runtime theme, with `kinetra::ui::legend()` at the left edge listing one row per color shown, a card per row, and `nothing` while an overlay has nothing to draw. Eight new cards in `labs/evo/README.md`, `cards.h` regenerated.

## Release video

- **Title card** Who lives where: territory and food overlays
- **Plain narration** Switch on TERRITORY in the debug menu's OVERLAYS: each tribe's color shows where its grazers walked in the last minute, fading as the minute passes. Then FOOD: the food lies where the colors are thin. The legend at the left names each color.
- **Programmer narration** Each overlay is a `kinetra::CellGrid` the logic computes over the view (`evo/overlays.h`); the window only colors it from the theme's categories, so a color-blind palette changes it without code here. Shot: the meadow with hunters, seed 3, statistics on, DEBUG on; OVERLAYS open; TERRITORY on for 20 s, then FOOD on; click the legend's Food row off and on.

## Verification

Level: lab (`python3 tools/verify/verify_impact.py`).

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests` and `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`: 416/416 passed.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 37/37 passed (after the review round).
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean. `cmake --preset tidy` and `tools/tidy/tidy_changed.py --base origin/main`: 8 runs clean.
- `check_math.py --base origin/main`: nothing new (after moving the raster onto `CellGrid`). `check_docs.py`, `check_copies.py --base origin/main`: clean. `make_cards.py --check`: 118 cards match.
- No card id renamed, so `tools/capture` needs no change.

## Review notes

- Look at `overlay_legend_rect()` (placement) and `press_overlay_legend()` (input, in `EvoSession::play_input` before selection) in `presentation.cpp`/`session.cpp`.
- The session keeps a copy of the runtime theme from the last `render()` to lay out the legend for a press between frames, as `kinetra_lab::Guide` does.
- Territory is observed in `Application::advance()`'s tick loop always, not only while the overlay is on, so it is ready the moment it is switched on.
- The step stayed one PR (about 400 lines of code and tests plus cards); no split into 2a/2b.

For the next worker:
- `tools/math_check` refuses raster code (`floor(x / cell)`) in Lab: use `kinetra::CellGrid` and `grid_cell()` from the start.
- `evo::testing::` holds `bare()`, `chaser()`, `steady()`, `run()`; a `World` takes a named `std::vector<Founder>`, not a braced list. Random brains rarely call: give a brain a call bias to test hearing.
- The overlays' legend sits at the left edge from y = 48 down to the hint strip; a new left-edge panel must share that column.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmnXVijD7fTCPTUp3k) · [manager](https://claude.ai/code/session_01PNJvEo8RrJ92Lj3fMsmmQJ)

Effort: 113.2k tokens written (≈ 174 pages) · 40.6M read · $12.96 at 2026-12 prices, 06:53 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmnXVijD7fTCPTUp3k","role":"worker","written":113170,"read":40569808,"usd":12.96,"at":"2026-12-11T06:53:25Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
