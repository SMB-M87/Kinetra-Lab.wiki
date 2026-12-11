# feat(evo): a map and a jump to the next group of creatures

*Pull request [SMB-M87/Kinetra-Lab#836](https://github.com/SMB-M87/Kinetra-Lab/pull/836), merged 2026-12-11 from `feat/631-minimap-clusters`.*

## Problem

In Evo's open world (#571) the population of about 117 spreads over many squares after twenty simulated minutes, and the camera shows only a part: the user ran it for a while and thought nobody was left ([discussion of v0.2.0](https://github.com/SMB-M87/Kinetra-Lab/discussions/620)). Following one creature finds that one; nothing finds the others.

This change adds clusters of creatures, a minimap that shows them over the explored ground, and a key and a button that jump the camera to the next cluster, largest first. The minimap is a widget of Kinetra's UI kit (#701), because Dotio's minimap (#489) reuses it for its explored maze and fog.

```mermaid
flowchart LR
    subgraph Kinetra
        C["simulation/clusters.h<br/>proximity_clusters()"]
        M["runtime/ui/minimap.h<br/>minimap(), MinimapFit"]
    end
    subgraph Evo
        L["evo/clusters.h<br/>creature_clusters(world)"]
        A["Application<br/>clusters once a simulated second,<br/>Commands: next_cluster, look_at"]
        P["presentation<br/>Map panel top left,<br/>NEXT GROUP button, key G"]
    end
    C --> L --> A --> P
    M --> P
```

*Takeaway:* two engine mechanisms without a game rule (grouping points, drawing a map) go to Kinetra; which creatures, their tribes, the reach and the jump order stay Evo's.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where clustering lives | Kinetra `simulation/clusters.h`: `proximity_clusters(points, reach)`, the connected components of the graph that joins points at most `reach` apart (Euclidean), by union-find over `PointIndex::pairs_within()`. Returns a label per point and per cluster its count, mean center and bounds, largest first, ties by the lowest point index | A spatial grouping without a game rule is an engine mechanism ([boundaries](https://github.com/SMB-M87/Kinetra/blob/main/.agents/README.md#architecture-boundaries)); `PointIndex` already lists close pairs in one pass, so a cluster costs a pass and a union-find. Connected components are the issue's own suggestion; community detection with bonds (#638) can build on the same labels later |
| Evo's cluster | `evo::creature_clusters(world)`: every living creature (grazers and hunters), reach `cluster_reach_senses` = 2 sense reaches (`(1 + sense.radii) × creature_radius`), per cluster its count per tribe and its largest tribe | Two sense reaches joins creatures that could sense a third between them, so a loose herd stays one cluster; a creature alone is a cluster of one and is still found |
| How often | Recomputed by `Application` once a simulated second, never read by the simulation | The issue's rate; the world's fingerprint stays the same, since nothing in the world reads it |
| The minimap widget | Kinetra `runtime/ui/minimap.h`: `minimap(frame, rect, view, card)` draws a framed map of `view.world` fitted into `rect` with its aspect kept: `view.areas` (world rectangles, each with a color: Evo's explored squares, Dotio's explored maze), `view.marks` (dots at world points, radius in panel pixels, each with a color) and `view.camera` as an outline in the accent. A press on it, and a drag while held, return the world point under the pointer. `MinimapFit` maps world to screen and back, for tests and callers | Immediate mode like the other widgets (one call draws, answers input and registers its card). The widget draws only the map, not a panel, so Evo puts a title and a button around it and Dotio fog around it, each with the kit's panel and button |
| What Evo's map shows | Only in the open world (the walled habitats fit the window). The explored squares in the theme's `band` color on the panel's `surface`; each group a dot in its largest tribe's census color (the danger red for hunters alone), its radius 2 panel pixels plus 5 times its count over the largest group's, the largest drawn last; the camera's view in the accent (Evo's mint). Its world is the explored squares' bounds with the view; squares of a column that touch are merged into one box | Census colors keep a tribe's color the same in the census panel, the territory overlay and the map, from the color-blind-safe categories; size by count also tells clusters apart without color |
| Where the map sits | Top left, below the top row (settings button and hand toolbar), 200 × 140 panel pixels plus a title and a button row, at `DebugMenu::scale()`; in a low window the map gets less high (down to 60) so the panel keeps to the window's upper half. The overlays' legend (debug only) and the flows panel start below it | The bottom corners belong to the touch controls (#802, HUD C) and to the census and the population graph; the top right to the brain panel of a selected creature. Top left holds nothing below the top row outside debug |
| Touch | A `G` touch button above the move stick (bottom left), beside the map's own NEXT GROUP, which a tap presses as a click; a tap on the map moves the camera | The orchestrator asked for the jump in the touch layout. Above the stick it balances the three buttons on the right; the map's upper-half rule keeps it clear of the map on a phone in landscape |
| The jump | `PlayAction::next_cluster` on **G** (free in Evo and in Kinetra's UI actions) and the button `NEXT GROUP` under the map. Each jump unlocks a followed creature and centers the free camera on the next cluster in the order largest first, wrapping around; the order is the one of the last recomputation | G for "group". Unlocking is what a pan already does; keeping the index across recomputations makes repeated presses walk the clusters instead of returning to the largest |
| A press on the map | `Commands::look_at`: centers the free camera on that world point and unlocks a follow, as the jump does | One path for the map and the jump |
| A dot's size without a root | Linear in the share of the largest group, not by the square root of the count | Lab keeps no mathematics (`check_math.py`); a linear share still tells the large groups from the small |
| Kernel density for the map | Left for later: #843 | Dots sized by count already show where most creatures are at 117; a density layer is worth it at thousands, and Dotio's map has no use for it |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Clusters are connected components at `reach` | Kinetra `kinetra_clusters`: none, one, a chain joined only through its middle, two groups just over `reach` apart, exactly `reach` joins; labels, counts, centers and bounds; largest first, ties by lowest index; the same under translation and at another scale | Targeted (Kinetra) |
| The map fits and answers | Kinetra `kinetra_ui_widgets` (`minimap` cases): fit keeps the aspect and centers, world-to-screen-to-world round trip, a press returns the world point, a drag beyond the map while held keeps returning (clamped to the world), a press elsewhere returns nothing, the card is registered, an empty world draws without dividing by zero | Targeted (Kinetra) |
| Evo's clusters on the release world | `kinetra_evo` (`clusters_tests.cpp`): on the stored open world, the counts sum to the living, each cluster's tribe counts sum to its count, the largest tribe is the most counted, members of two clusters are farther apart than the reach, largest first; recomputed once a simulated second; against a twin world that runs the same ticks and explores the same view, the pulse every frame and the stored text after three seconds are the same | Targeted (Lab) |
| The jump and the map press | `kinetra_evo` on `Application`: G with a followed creature unlocks and centers on the largest cluster, a second press on the next, wrapping around; `look_at` centers there | Targeted (Lab) |
| The map's place and input | `kinetra_evo_explain`: at 1280 × 800 and 844 × 390 the map and NEXT GROUP have cards, sit under the top bar, clear of the brain panel and of every touch control (the `G` button among them), and stay put when touch shows; a click on the map centers there, NEXT GROUP on the largest group, G on the next; a walled world has no map and its left column keeps its top | Targeted (Lab) |
| It draws | Screenshots of the real program, desktop and touch (above); Evo's graphics suite and smoke run unchanged | Graphics |

## What and why

Closes #631

Evo's open world gets a map of the explored ground with a dot per group of creatures, and a jump to the next group (G, NEXT GROUP, or `G` on a touch screen), so the creatures can be found again. The engine half is SMB-M87/Kinetra#365 (`proximity_clusters` and `ui::minimap`) and SMB-M87/Kinetra#368 (`Aabb::merged`, which the map's world uses), both merged; this branch records Kinetra main at 864eb5b.

| Desktop | Touch (HUD C) |
| --- | --- |
| ![The map at the top left, the census and the chronicle as before](https://github.com/SMB-M87/Kinetra-Lab/blob/media/631-map/evo-map-desktop.png?raw=true) | ![Touch: the map stays, the census rests, G above the stick](https://github.com/SMB-M87/Kinetra-Lab/blob/media/631-map/evo-map-touch.png?raw=true) |

Both from `kinetra_evo --open-world` at 1280 × 800 under Xvfb; the touch shot from a local, uncommitted change that taps once at frame 20. The images live on the branch `media/631-map`, which is not for merging.

## Release video

- **Title card** Find them again.
- **Plain narration** In a world without edges the creatures wander off. The map in the corner shows where each tribe lives; press G and the camera jumps from group to group, the largest first.
- **Programmer narration** Creatures within two sense reaches of each other form a group: the connected components of a proximity graph, built by union-find over the close pairs of a point index, once a simulated second. The map is a widget of Kinetra's UI kit that Dotio will reuse.
- **Shot**: the release's open world (`--open-world`) after twenty simulated minutes at seed 1; press G four times, then click the map's far corner.

## Verification

- After merging Lab main (with #840) and recording Kinetra 864eb5b: `cmake --build --preset dev` and `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`, 433 cases passed; `cmake --build --preset graphics` and `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'` under `xvfb-run`, 42 cases passed.
- Kinetra's side was verified in SMB-M87/Kinetra#365 and #368 (impacted suites, CI green on both).
- clang-format 23.1.5 `--dry-run --Werror` and a Clang `-Werror` syntax check on every changed C++ file; `cmake --preset tidy` and `python3 tools/tidy/tidy_changed.py --base origin/main` (one finding fixed earlier), clang-tidy on the files changed since: clean.
- `python3 tools/math_check/check_math.py --base origin/main` (nothing new), `python3 external/Kinetra/tools/check_docs.py`, `python3 external/Kinetra/tools/check_copies.py --base origin/main`; `make_cards.py` regenerated `cards.h`.

## Review notes

- The map's input runs through `press_map()` before a click reaches the meadow, with a `FrameState` that `EvoSession` keeps, so a drag across the map holds the pointer; drawing uses a fresh one with no input, as the legend does.
- `MapContent::view()` builds the kit's view over the content's own vectors, so the spans never outlive them.
- Groups are found in `Application::advance()` after the ticks, once a simulated second by `ticks_per_second()`; the world never reads them, so no fingerprint moves.
- For the next worker: Dotio's map (#489) can take `kinetra::ui::minimap` as Evo calls it in `src/presentation/map.cpp`; `xvfb-run` plus `import -window root` gives a real screenshot of a lab in this container, but no window size other than the default.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmUkf8N3N7uYwkJe5W) · [orchestrator](https://claude.ai/code/session_01PNJvEmMcnan2K2PXfbr5Y9)

Effort: 7.9k tokens written (≈ 12 pages) · 10.3M read · $2.36 at 2026-12 prices, 15:40 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmUkf8N3N7uYwkJe5W","role":"worker","written":7875,"read":10332779,"usd":2.36,"at":"2026-12-11T15:40:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
