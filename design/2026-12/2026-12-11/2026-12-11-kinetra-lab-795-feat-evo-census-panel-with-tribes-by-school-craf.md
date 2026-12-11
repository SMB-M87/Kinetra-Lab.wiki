# feat(evo): census panel with tribes by school, craft icons and rates

*Pull request [SMB-M87/Kinetra-Lab#795](https://github.com/SMB-M87/Kinetra-Lab/pull/795), merged 2026-12-11 from `claude/629-census-panel`.*

## What and why

Part of #629, step 1 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/629#issuecomment-7611098715): the census panel.

The two HUD rows `CREATURES 144  T0 133 …` and `KNOW FIRE 45  BUILDING …` become one kit panel at the bottom left, drawn with `kinetra::ui::panel()` and `named_bar()` in the runtime theme (Calm):

- a row per living tribe: its color swatch, its name of origin instead of `T0` (Meadow, Maze, Rift, Open in a world of graduates such as the open world; Demo, Dotio, i4sim in the habitats, whose founders come from the labs' schools; `Tribe <n>` past those), and a named bar `Rift 84 grazers` filled to its share of the living;
- in a settling world, an icon per rung of the ladder (flame, hut, field, wheel, kiln, gear, pick) right of the bar, in the tribe's color once any of its grazers knows the craft, in the theme's border color before;
- the hunters while any live, then `Food 259 pieces`, `Births 120 per minute`, `Deaths 60 per minute` (over the history's last simulated minute).

Every row registers a card: `evo.hud.census`, `evo.hud.tribe`, `evo.hud.crafts`, `evo.hud.hunters`, `evo.hud.food`, `evo.hud.births`, `evo.hud.deaths` (new blocks in `labs/evo/README.md`, `cards.h` regenerated). The rest of the old row 2 (generation, energy, callers, catches) stays a HUD line with its own card `evo.hud.generation`; DILIGENCE moves onto the CAMPS line; the MINES line drops KNOW MINING (the pick icon shows it) and moves down to line 5, so a settling world has 6 lines instead of 7. The population graph is unchanged.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Place | Bottom left, its bottom just above the highest HUD line (`statistics_lines()`); the flows panel moves above it (`flows_panel()` now takes the bottom it keeps above) | The toolbar and the habitat title hold the top row, the brain panel and the debug menu the top right, the graph the bottom right; the statistics stay together. A test checks the panel is below `HandToolbar::bounds()` and left of `brain_panel()` at 1280 × 800. |
| Tribe colors | `tribe_color()` returns the default theme's `categories` (the old Evo palette is gone); the panel takes the swatch from the runtime theme's `categories` | Swatches must match the creatures' rims and camp rings; Evo keeps no palette of its own, so #501's palettes apply without changes here. This changes the colors of tribes in the world (rims, camps, trails). |
| The runtime theme and #501 | Stays for #501 to route: `tribe_color()` reads `default_theme()` at compile time and `statistics_top()` lays the census out with `default_theme()` metrics, while the panel draws with the runtime theme; today both are Calm. When #501 lets the runtime palette or metrics differ, `tribe_color()` and `statistics_top()` must take the runtime theme (noted on #501) | `tribe_color()` has no theme today and is called from every world drawing; routing it through the runtime is #501's switch, not this panel's |
| Draw vs. explain | `render()` draws the panel with a frame of its own (no input), `explain_screen()` registers the same rectangles from `census_layout()` | The guide's frame draws last, over the settings panel and debug menu; drawing there would put the census on top of them. One layout function keeps both in step. |
| Births and deaths per minute | `HistorySample` gains the tally's births and deaths (starved + aged + caught); the rate is over the last 60 samples (one per simulated second) | No new state beyond the history the graph already keeps. |
| Names of origin | `tribe_origin()` follows `main.cpp`'s rule: a world whose grazer founders include a tribe past the three labs is a world of graduates | The same rule the census printout already uses. |

## Release video

- **Title card** Census
- **Plain narration** The rows of yellow numbers are now one panel: each tribe by the school it came from, its share of the living as a bar, and the crafts it has learned as icons that fill up; below, food and births and deaths per minute.
- **Programmer narration** One pure function (`census_panel()`) gives the rows, one (`census_layout()`) places them, and the kit draws them in the theme; explain mode reads the same rectangles.
- Film: `kinetra_evo --open-world`, statistics on, beside a screenshot of the old rows (`main` at the same seed); hover a tribe row and a craft icon in explain mode.

## Verification

`verify lab`:

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests`; `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`: 406/406 passed; explain tests rerun after the last changes, 17/17.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo`; `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 35/35 passed, with the two new cases (`the census panel shows each living tribe …`, `the census panel draws a swatch in each tribe's color of the theme`).
- clang-format 23 `--dry-run --Werror` on the changed files: clean. `tidy_changed.py --base origin/main`: 6 runs clean.
- `check_math.py`: nothing new. `check_docs.py`: all links resolve. `make_cards.py --check`: matches 110 cards. `check_copies.py`: two hits in `labs/evo/docs/ui-study.md`, which quotes the old rows as the study saw them; left as they are.
- After the review (73af53a): `kinetra_capture` builds, `ctest --preset dev -R '^kinetra_capture'` 53/53, the `evo-explain-camp` scene shoots offscreen (it walks the tour by `evo.hud.census` now); tidy and clang-format clean on the changed files.
- Looked at a frame of `--open-world --record` (offscreen): panel, swatches and world colors match.

## Review notes

- Tests changed with intent: the flows test now finds the panel above the census (`drawn()`), and the hue test reads its expected channels from `tribe_color(0)` instead of the old palette's numbers.
- Review round 1: the capture scene `evo-explain-camp` named the old card `evo.hud.creatures` (fixed); copies that named the old tribe colors (README, the duel's line in `main.cpp`, the tour script) and the tour's T0 rows now name the theme's colors and the census.
- `explain_tests` now checks every census card in every world, the hunters' in the meadow with hunters and the crafts' in a settling world; the hint-strip test covers them because their ids start with `evo.hud.`.

**For the next worker**

- The census panel takes the bottom left from just above the HUD lines upward; the flows panel sits above it. The legend (step 2) should take another corner: the bottom right holds the population graph, the top right the brain panel and the debug menu, the top row the toolbars and the title. The left edge between the top row and the census is free when there is no flows panel.
- Draw panels in `render()` with a local `kinetra::ui::Frame` and register the same rectangles in `explain_screen()`: the guide's frame draws over everything, settings included.
- A renamed card id: `git grep` it in `tools/capture` too; scenes and tours find steps by card id and fail only when shot, not in CI.
- `tribe_color()` is now the default theme's categories; for the legend's swatches use the runtime theme's `categories` as `draw_census()` does.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkzGQVNgcG7nLcV2tX) · [manager](https://claude.ai/code/session_01PNJvEo8RrJ92Lj3fMsmmQJ)

Effort: 79.1k tokens written (≈ 122 pages) · 26.5M read · $9.05 at 2026-12 prices, 06:14 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkzGQVNgcG7nLcV2tX","role":"worker","written":79082,"read":26535116,"usd":9.05,"at":"2026-12-11T06:14:55Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
