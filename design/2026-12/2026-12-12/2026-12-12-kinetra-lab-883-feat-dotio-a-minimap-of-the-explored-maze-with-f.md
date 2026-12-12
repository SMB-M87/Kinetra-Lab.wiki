# feat(dotio): a minimap of the explored maze with fog (#489)

*Pull request [SMB-M87/Kinetra-Lab#883](https://github.com/SMB-M87/Kinetra-Lab/pull/883), merged 2026-12-12 from `feat/489-dotio-minimap`.*

## Problem

Dotio's maze is endless and streamed in districts of 32×32 cells; nothing shows where the player has been, so the way back is easy to lose. #489 asks for a small map of the explored part with unexplored cells dark, built on the minimap widget that #631 put into Kinetra's UI kit for Evo. Its open questions were: how much of the endless map is kept, whether the map is always on screen or opens on a key, whether enemies show on it, and whether the maze's shuffle changes cells already drawn.

```mermaid
flowchart LR
    Advance["Application::advance"] -->|"the player's normal view"| Explored["ExploredMap: a bit and a wall per cell, by district"]
    Explored -->|"runs of wall and floor"| Content["map_content: areas, dots, camera"]
    Style["map_style: placement, enemies, fog"] --> Content
    Content --> Kit["kinetra::ui::minimap (Kinetra, #631)"]
    Session["Session: press_map, M"] -->|"large_map"| Advance
```

*Takeaway:* Dotio remembers only what was seen and draws it with the kit's widget; the user's three picks are one constant.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How much is kept | Every cell seen in this life, in absolute cells: per 32×32 district a bit for seen and a bit for the wall (256 bytes), allocated with the district's first seen cell. A death forgets it; a new world has a new `Application` | Mine, as advised in the mockups' report. A long life of a few hundred districts is tens of kilobytes; the resident window alone would forget the way back the map is for |
| What counts as seen | The player's normal view: the window's size around the player at the outermost zoom of play, rounded out to whole cells (`Application::explored_half`), every `advance()`; not the zoomed or the Ghost camera | What the player can see while playing; the same rectangle the spawns already use, so no window size or zoom gives more map than another |
| The maze's shuffle | Moot: `Grid::terrain_cell` is a function of the seed and a cell's absolute position, so a seen cell never changes. The map stores the walls once, when a district is first seen | Drawing then never calls the generator, whose cache holds 128 districts and would thrash on a large map |
| Where it lives | Logic: `ExploredMap` (`navigation/explored.h`) and `Application::explored()`, headless. Presentation: `map.cpp` with `map_layout`, `map_content`, `press_map`, `draw_map`; the kit's `minimap()` draws | The layer rule: remembering is a rule of the game and is tested without a window; Lab keeps no geometry (runs, not polygons; the kit fits and clips) |
| The user's picks (pending) | `dotio::map_style`, one line each, with the advised values: `placement = corner_and_large`, `enemies = on_screen`, `fog = dark`. Every option is implemented and tested, so a pick changes one line | The orchestrator's brief: build on the advised picks while the user's form is open |
| Placement (advised: both) | A small map top right (40×28 cells around the camera), always on; M or a press on it opens a large map of the whole life in 80% of the window over the darkened world; M or any press closes it | The small map shows the way nearby without a key; the large map shows the way back after a long trip |
| The large map holds the world | While it shows, the world waits as behind the settings panel (`kinetra::ModalPause`); a world the player paused stays paused after it. No press on a map reaches the world as a shot | It covers most of the window; playing blind under it would be unfair |
| Enemies (advised: on screen) | Enemies the camera shows, in the color of their AI state, 2.5 panel pixels; the player last, 3.5. Options: none, or every simulated one | The map shows nothing the player could not see; a radar of every simulated enemy changes the game |
| Fog (advised: dark) | Seen floor in the theme's `text`, seen walls in `border`, unseen the widget's dark background. Options: fading (cells out of the player's view in `dim` and `rule`) or the maze's own colors (`wall_color` over black floor) | The clearest way back: lit corridors |
| Where the small map sits | Top right, below the toolbar; below the frame-time graph while FRAME TIMES shows it; hidden while the inspector shows, which takes that corner. In a small window at most 40% of its width and 35% of its height | The bottom corners belong to the bars, the statistics and the touch sticks; the top left to the toolbar and the debug menu |
| The key | M, Dotio's `Action::map`; free in Lab (the launcher's `menu_action` is off). SIM CONTROLS gains `M  MAP` | M for map; touch uses a tap on the small map |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The map keeps exactly what was seen, across district borders, with the walls asked once per district | `kinetra_dotio` (`explored_tests.cpp`): marks over four districts at negative and positive cells, the wall function called once per cell of a new district and not again, bounds, count, clear | Targeted |
| Runs join across districts and break at walls and unseen cells | `kinetra_dotio`: runs of wall and floor in two rows, a gap, a range cut | Targeted |
| What counts as seen, and a new life | `kinetra_dotio`: after one frame at 1920×1080 the 13×21 cells around the player with the terrain's walls; the same at the closest zoom; the same absolute cells after a streaming shift; forgotten after a death | Targeted |
| Where the map sits | `kinetra_dotio_explain` (`map_tests.cpp`): at 1280×800, 844×390 and 360×640 with touch and statistics on, the small map is top right in the window, below the toolbar, clear of the bars, statistics, sticks, hint strip and toolbar buttons; below the frame-time graph; gone while inspecting; the large map centered; each placement's panels | Targeted |
| What each style shows | `kinetra_dotio_explain`: the small map's world is 40×28 cells around the camera; dark fog has floor and wall shades only; the player's dot last; on screen shows the enemy beside the player and not the far one; every simulated enemy; the maze's colors have black floor; fading dims cells seen before and out of view; the large map holds every explored cell and the view | Targeted |
| Input | `kinetra_dotio_explain` through the session: a click on the small map opens the large map, pauses the world and does not shoot; M closes and resumes; M opens and a click closes without a shot; a world the player paused stays paused | Targeted |
| Every new element has a card | `kinetra_dotio_explain`'s existing "each difficulty shows nothing without an explain card" now sees the small map; two cards (`dotio.hud.map`, `dotio.hud.large_map`) | Targeted |
| It draws | Screenshots of the real program (below); Dotio's graphics suite, its smokes and the launcher's settings cases | Graphics |

## What and why

Closes #489

Dotio gets a minimap: a small map top right of the cells around the camera as far as they were seen in this life, with the enemies on screen and the player, and on M or a press on it a large map of the whole life, which holds the world. It reuses Kinetra's `ui::minimap` from #631 unchanged; no Kinetra change.

The three choices of look are the user's and still open; this branch plays with the advised ones, and each is one line in `dotio::map_style` ([mockups](https://github.com/SMB-M87/Kinetra-Lab/blob/media/489-minimap/dotio-minimap-corner.png?raw=true): placement, [large](https://github.com/SMB-M87/Kinetra-Lab/blob/media/489-minimap/dotio-minimap-large.png?raw=true), [enemies](https://github.com/SMB-M87/Kinetra-Lab/blob/media/489-minimap/dotio-minimap-enemies.png?raw=true), [fog](https://github.com/SMB-M87/Kinetra-Lab/blob/media/489-minimap/dotio-minimap-fog.png?raw=true)).

| Small map, always on | Large map on M |
| --- | --- |
| ![The small map top right after a walk east](https://github.com/SMB-M87/Kinetra-Lab/blob/media/489-minimap/dotio-map-small.png?raw=true) | ![The large map of the life over the darkened world](https://github.com/SMB-M87/Kinetra-Lab/blob/media/489-minimap/dotio-map-large.png?raw=true) |

Both from `kinetra_capture` at 1920×1080 and seed 42, with a local, uncommitted scene that walks the player east along the planner's routes and then presses M. The images live on the branch `media/489-minimap`, which is not for merging.

## Release video

- **Title card** The way back.
- **Plain narration** The maze has no end and no landmarks. The map in the corner fills in as you explore, dark where you have not been; press M and the whole trip since your last death lies before you, while the world waits.
- **Programmer narration** Dotio keeps one bit per cell it has seen and the cell's wall, by district of the endless maze, since a seen cell never changes; the map draws runs of wall and floor through the minimap widget of Kinetra's UI kit that Evo's open world also uses.
- **Shot**: Dotio at seed 42, MEDIUM; walk east and south for half a minute so the small map fills, then press M, hold two seconds, press M.

## Verification

- `cmake --build --preset dev` for the impact table's targets and `ctest --preset dev-fast -R '(^kinetra_dotio(:|_metamorphic:|_bench_adapter:|_bench_smoke$|_cornered_smoke$|_inspector_trace))|(^kinetra_dotio_explain:)|(^kinetra_lab_palette:)|(^kinetra_launcher:)'`: 160 passed; after the tidy fix `ctest --preset dev-fast -R '^kinetra_dotio(_explain)?:'` again, 109 passed.
- `cmake --build --preset graphics` and, under `xvfb-run`, `ctest --preset graphics -R 'kinetra_dotio_graphics|kinetra_smoke:(dotio|launcher|launcher-dotio)$|^kinetra_graphics:(settings pause toggle|SCENARIOS in demo|.*alone)'`: 28 passed.
- clang-format 23.1.5 `--dry-run --Werror` on every changed C++ file; `cmake --preset tidy` and `python3 tools/tidy/tidy_changed.py --base origin/main`: one finding (`bugprone-misplaced-widening-cast` in `explored.cpp`) fixed, then 10 runs clean; a Clang `-Werror` syntax check of each new file.
- `python3 tools/math_check/check_math.py --base origin/main` (nothing new), `python3 external/Kinetra/tools/check_docs.py`, `python3 external/Kinetra/tools/check_copies.py --base origin/main`; `make_cards.py` regenerated `cards.h`.

## Review notes

- **Picks pending.** The user's form on placement, enemies and fog is open; the orchestrator merges only after the picks, and a pick that differs from the advice changes one line of `map_style` (and, for placement `corner`, drops `M  MAP` from SIM CONTROLS by the same constant).
- `press_map()` runs before the inspector and the world, with a `FrameState` the session keeps, as Evo's map does; drawing uses a fresh one with no input.
- The graphics case "an enemy's path is about 2.5 screen pixels wide at every zoom" sampled a path under the new small map at zoom 50; it now keeps off the map's corner and searches up to 12,000 frames instead of 3,000 for a sample.
- The launcher's settings case counts Dotio's SIM CONTROLS lines: 7 now (`M  MAP`).
- Dotio's media in `docs/media` (`dotio.png`, its clips and the preview) now show the small map; they are refreshed only when the user asks, at a version.
- For the next worker: the capture tool's `dotio_play()` holds its own route keys every frame, so a scene that walks the player must call `dotio_shoot()` alone after its own `hold()`; and the kit's minimap draws runs well, but a large map of a very long life is about rows × runs areas a frame, which an open point could reduce by merging runs down the columns, as Evo's map does.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmZnmoXDYgTArax8be) · [orchestrator](https://claude.ai/code/session_01PNJvEntYg1ioAvdVD73sMD)

Effort: 117k tokens written (≈ 181 pages) · 44.0M read · $13.64 at 2026-12 prices, 00:51 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmZnmoXDYgTArax8be","role":"worker","written":117339,"read":44047144,"usd":13.63713368,"at":"2026-12-12T00:51:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
