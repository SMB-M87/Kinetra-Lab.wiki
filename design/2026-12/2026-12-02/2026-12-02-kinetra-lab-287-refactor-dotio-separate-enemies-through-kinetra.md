# refactor(dotio): separate enemies through kinetra::SpatialGrid

*Pull request [SMB-M87/Kinetra-Lab#287](https://github.com/SMB-M87/Kinetra-Lab/pull/287), merged 2026-12-02 from `refactor/dotio-spatial-grid`.*

## What and why

Refs #237. This is the issue's next step: Dotio's neighbor hash is replaced by `kinetra::SpatialGrid`, in a pull request of its own that changes a recorded result ([program decision](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-program)). **The new recording waits for the user's approval before merging.**

Until now, each enemy registered itself after its move in a `std::unordered_map<GridEntry, std::set<PhysicsObject *>>` over Dotio's 100 px cells. Separation then walked the up to four cells its body reached into. With this change:

- **`dotio::Neighbors`** (`entities/neighbors.h`, new) holds a `kinetra::SpatialGrid` over the bodies of the simulated enemies (active and not frozen). `Simulation::update_enemies()` indexes them once before it moves them and reports every later move through `moved()`. A query widens its area by the farthest an indexed enemy has moved since then, and a move of more than one cell rebuilds the index. So the answer is a superset of the enemies that overlap the area *now*, as pool slots in ascending order.
- **`Enemy::separate_from_neighbors`** pushes the enemy out of each candidate it overlaps, one after another, in pool order.
- **Removed:** `Simulation::neighbor_index()`, `PhysicsObject::registered_cells`, `GridEntry::neighbor_mask`, `neighbor_cells` and `get_cell_position`, and `std::hash<GridEntry>`. The bookkeeping in streaming, retirement, spawning and reset goes too. The `fmod` case `labs/dotio/src/navigation/cell.cpp wrap 1` leaves the mathematics allowlist.
- **The SENSING aid** (`Enemy::sensed_cells`) still shows grid cells: those the body covers at its next position, which is the area that was searched. The presentation is unchanged.

## Decisions

- **Rebuild once per update, then widen queries by drift instead of rebuilding after every move.** SpatialGrid has no incremental update, and rebuilding before every enemy would be O(n²). Indexing once without widening would miss neighbors that moved earlier in the same update. Widening by the largest drift keeps the broad phase conservative. The answer is then "every simulated enemy it overlaps, in pool order" and depends neither on the cell size nor on when the index was rebuilt. This follows the pattern of `kinetra::World`, which rebuilds once per pass.
- **Each neighbor is tested once per update.** This is the actual cause of the recording change (see below). The old hash tested a neighbor once for every cell they shared. Keeping the repeated tests would mean imitating an artifact of the cell borders, and how often a pair was pushed depended on where on the grid it stood.
- **Cell size 40 px, the diameter of an enemy.** SpatialGrid asks for a size near the object size. The widest query is a body plus less than one cell of drift on each side, so at most 3×3 cells.
- **Nonfinite positions and areas are left out instead of throwing.** One bad enemy must not stop the game loop. The old hash did not find such an enemy either.

## Recording change

| Recording | Before | After | Cause |
| --- | --- | --- | --- |
| Fingerprint seed 42, Medium, 30 s | `0x9d126f5dc5068339` | unchanged | No update in this run where the old hash tested one neighbor twice |
| Characterization seed 5, Hard, PASSING + path wander | `0xdde2ad04e2b5ee1d` | `0x0894aab2f03cb12a` | First difference at update 1105: the old hash pushed enemy 3 out of enemy 11 **twice** (they shared two cells). Now it does so once, after which 11 pushes itself out of 3 in its own update. Positions move by 0.12 px (slot 3) and 1.06 px (slot 11); after that the run follows its own course |
| Characterization seed 11, Hard, PASSING + path wander | `0xc1b42e53aed9f5b8` | `0x4f2c48684a77ed97` | First difference at update 453: the old hash pushed enemy 8 out of enemy 0 **four times** (all four cells shared). Now it does so once, and the pair ends 0.5 px less far apart |
| Inspector traces, behavior smoke, Dotio media (7 captures) | – | unchanged | The captures came out byte-identical after a re-render |

**The neighbor order itself was never the cause.** Every contact was logged in 72 runs (12 seeds × Easy/Medium/Hard × steering/path wander, 60 s, old vs new). In every one of the 65 runs that differ, the first difference is an update where the old hash pushed an enemy out of the same neighbor more than once. No case of a different order and no contact missed by the old index came up.

**Effect on the game**, from those 72 runs (end of each update, pairs of simulated enemies):

| Measure | Before | After |
| --- | --- | --- |
| Repeated pushes out of the same neighbor | 183–720 per configuration | 0 |
| Average overlap of an overlapping pair | 0.18–0.34 px | 0.21–0.37 px (+0.03 px; the body is 40 px wide) |
| Overlapping pairs | 0.15–0.7 % of enemy updates | about the same: lower in 3 configurations, higher in 3 |

**Behavior benchmark** (20 seeds × 120 s, both wander modes): spawns, kills, damage, deaths, time per state, pursuits, routes, stuck episodes and wall overlap all stay within the spread between seeds. Examples for Medium steering: pursuits that find the player 93.8 → 92.8 %, deaths 15.25 → 14.50 per 10 min, stuck 0.002 → 0.002.

**Performance:** release benchmark, 5 seeds × 60 s, three alternating runs. Before: 16.4k / 16.4k / 21.2k UPS. After: 17.7k / 17.1k / 17.2k UPS. No measurable difference; separation is a small share of the tick.

## Verification

- `cmake --build --preset dev --target kinetra_dotio_tests kinetra_dotio_behavior_benchmark kinetra_dotio` passed.
- `ctest --preset dev -R '(^kinetra_dotio(:|_behavior_smoke$|_inspector_trace))|(^kinetra_math_check$)'`: 73/73 passed (on `main` beforehand the Dotio set was 71/71). Repeated by the coordinating session in a headless Release build: `ctest -R 'dotio|math_check'` 72/72 passed.
- `cmake --build --preset graphics --target kinetra_capture kinetra_dotio_presentation_tests` and `xvfb-run ctest --preset graphics -R kinetra_dotio_graphics`: 15/15 passed.
- `xvfb-run tools/capture/capture_media.sh build-graphics dotio dotio-preview dotio-debug dotio-settings dotio-aids dotio-clip dotio-debug-clip`: all files byte-identical to `main`, so nothing to commit.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new; 69 allowlisted lines (was 70).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places name a removed name.
- `clang-format` 23.1.5 (CI's pinned version) `--dry-run --Werror` on every tracked C++ file: clean.
- New tests:
  - *the neighbor index finds every simulated enemy that overlaps an area, in pool order*: a property test with 800 random moves (some beyond a cell, so rebuilds happen) and queries, including frozen, inactive and nonfinite enemies. With the widening switched off it fails 30 times.
  - *an enemy is pushed out of the neighbors it overlaps in pool order*: rewritten. It checks the end position against pushes in slot order, with slots swapped, and requires that the reverse order differs.
- Not run locally: the soak run (`-L soak`); the 20-seed × 120 s benchmark covers it. CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- `Neighbors::query` returns a reference to its own buffer, valid until the next query. `moved()`, which may rebuild, leaves that buffer alone. That is why separation can call `moved(other)` inside the loop.
- An enemy outside the 155×155 window now also separates. The old hash only looked at cells inside the grid. In practice no simulated enemy stands there, because streaming retires them near the edge.
- Separation is a little softer per update (one resolution per pair instead of up to four). If that should become stiffer, that is a choice of its own (for example a fixed number of passes), not part of this replacement.
- Dotio's README has been updated: the file table, the test table (57 cases), the invariants "One seed, one run" and "Stable addresses", SENSING, and streaming and retirement, which no longer drop neighbor cells.

---
_Generated by [Claude Code](https://claude.ai/code)_
