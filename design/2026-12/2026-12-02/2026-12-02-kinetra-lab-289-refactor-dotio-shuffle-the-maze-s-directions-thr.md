# refactor(dotio): shuffle the maze's directions through kinetra::uniform_index

*Pull request [SMB-M87/Kinetra-Lab#289](https://github.com/SMB-M87/Kinetra-Lab/pull/289), merged 2026-12-02 from `refactor/dotio-maze-uniform-index`.*

## What and why

Refs #237. This is the issue's next step: the maze's `shuffle_four()` draws from `kinetra::uniform_index`, in a pull request of its own that changes a recorded result ([program decision](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-program)). **The terrain changes once; the new terrain and recordings wait for the user's approval before merging.**

Until now `shuffle_four()` (`labs/dotio/src/navigation/grid.cpp`) wrote out libstdc++'s `std::shuffle` by hand, with a hand-written Lemire bounded draw, so that libc++ carved the same districts (CI's CLANG64 job, 2026-11-30). With this change:

- **Commit 1, `test(dotio): pin the terrain a seed carves`** (nothing recorded changes). A new case, *a seed carves its recorded terrain*, hashes the 5×5 districts of the starting window (cells 0..159) for seeds 42 and 7, so a change to the carving shows as its own number instead of only through the fingerprints of whole runs.
- **Commit 2, `test(dotio): look at the enemy whose state color the case checks`** (nothing recorded changes; passes on `main`'s terrain too). The graphics case *in Debug Mode an enemy's body shows its state's color* waited for an enemy outside ATTACK/KAMIKAZE to pass within about one cell of the standing player in seed 42. That depends on the maze: on the new terrain none comes by, not even in 500 s. It now takes such an enemy anywhere, clear of the other bodies, and puts the camera on it. Mutation check: without the Debug Mode color it still fails.
- **Commit 3, `refactor(dotio): shuffle the maze's directions through kinetra::uniform_index`** (the terrain changes). `shuffle_four()` is a forward Fisher–Yates shuffle over `kinetra::uniform_index`: for i = 1..3 it swaps value i with one at an index drawn from [0, i], always three draws. `bounded()` goes; the mathematics allowlist shrinks (`grid.cpp random 9 → 7`). New golden values, a re-picked characterization (see *Decisions*), the re-rendered Dotio captures and the launcher's Dotio still, and a before/after picture of the terrain.
- **Commit 4:** `main` (with #288) merged in; the recorded values held unchanged and a re-render of the captures on the merged head is byte-identical.

## Decisions

- **A forward Fisher–Yates shuffle in Lab, from `uniform_index`.** The issue names `uniform_index` as the source, so Kinetra gains nothing; a three-line loop over it is a composition of an engine draw, not mathematics (the math check finds nothing new). Forward (i = 1..3, as libstdc++'s order was) rather than backward: same uniformity, keeps the shape of the old code. A `kinetra::shuffle` would only pay off with a second user; none exists.
- **Re-pick the characterization's seeds by the rule they were chosen by.** On the new terrain seed 5 forms **no** passing event in 30 s (it had 8); the case still passed only because its coverage check adds both seeds. Its comment says the two seeds are the two of seeds 1–12 with the most passing events, so they were taken again from the new terrain: **seeds 7 and 8, six events each** (survey of seeds 1–12 Hard 30 s, before → after: 5: 8 → 0, 11: 8 → 5, 7: 0 → 6, 8: 0 → 6, 12: 3 → 5, others ≤ 3). Combined coverage before → after: passing targets 662 → 600, passing events 16 → 12, waypoints, arrows, bolts and crates all > 0. Keeping 5 and 11 would have pinned passing mostly through one seed.
- **Make the state-color case independent of the maze rather than pick another seed.** Another seed would keep the case waiting for chance; pointing the camera at a qualifying enemy is what the case means to check, and it no longer breaks with the next terrain change.
- **The terrain hash covers the starting window (districts 0–4), not districts around the origin,** so the picture and the hash show the part of the world the game starts in.

## Recording change

![Seed 42 before and after](https://github.com/SMB-M87/Kinetra-Lab/blob/6cfe7aaabfc6a3916d6406a647558b7a472dd7cc/docs/media/2026-12-02-dotio-maze-shuffle.png?raw=true)

*Seed 42, the 5×5 districts of the starting window. Red: became wall, green: became floor. The unchanged lines are the district edges: their ports come from a generator seeded by the edge alone, and the jittered node positions are drawn before the first shuffle, so both stay.*

| Recording | Before (`main` 4857468) | After (`6cfe7aa`) | Cause |
| --- | --- | --- | --- |
| Terrain, seed 42 (new case) | `0x743032ddfe1d395d` | `0x147bf0c5182a4869` | The shuffle draws three values instead of libstdc++'s two, by another recipe, so the depth-first carving and every later draw of the district differ |
| Terrain, seed 7 (new case) | `0xbeff306ef884cc3b` | `0x2b222c83e697421b` | Same |
| Fingerprint seed 42, Medium, 30 s | `0x9d126f5dc5068339` | `0x554d8d0ba828357a` | Another maze from the first update on |
| Characterization, Hard, PASSING + path wander | seeds 5 / 11: `0x0894aab2f03cb12a` / `0x4f2c48684a77ed97` | seeds 7 / 8: `0x6ba8cd83429dc836` / `0x8e16f4c83013cf2a` | Another maze; seeds re-picked (see *Decisions*) |
| Inspector traces, behavior smoke | – | pass | Self-consistent, no recorded value |
| Dotio media: `dotio`, `dotio-preview` (+ `launcher/previews/dotio.rgba`), `dotio-debug`, `dotio-settings`, `dotio-aids`, `dotio-clip`, `dotio-debug-clip` | – | re-rendered, committed | Another maze around the start. A re-render on `main` was byte-identical, so every difference is the maze. Each looked at: the captions still hold (the debug clip still starts with a RECOVER enemy; the aids still select the awake enemy nearest the player). `launcher.png` came out identical |
| Behavior benchmark fingerprints, 20 seeds × 120 s | steering `f580d69de24bae21 416b7735c3fd7a13 d67b3315ea660909`, path `db929a5229d559c3 69836b1b9891864d bf50abe631a84324` | steering `77c2360ca454cc48 be6e54a758884dae 45872aa5c98ada43`, path `43811e332c7f67ff 79ae597b81fc121b 165ec4bbddd33110` | Another maze per seed |

**What changes in the terrain.** About 29 % of the cells of a seed's starting window differ (7,662 of 25,600 for seed 42; 28.6–30.5 % over seeds 1–20). Two unrelated seeds of the old maze differ in 44.7 %, so each seed keeps its edges and junction positions but gets another maze of the same kind. **The kind does not change:** both shuffles are uniform over the 24 orders (the old one exactly; `uniform_index` for 3 has a bias of 1 in 2^24), so the distribution of mazes is the same by construction. Measured over seeds 1–20 (cells 0..159):

| Measure (mean of seeds 1–20) | Before | After | Spread between seeds (sd) |
| --- | --- | --- | --- |
| Floor share | 55.25 % | 55.05 % | about 0.6 % |
| Dead ends | 80.0 | 81.2 | 5.8 |
| Floor cells with three or more ways | 8,560 | 8,482 | 160 |
| Floor in one connected region | 100 % (1 region) | 100 % (1 region) | – |

**Effect on the game.** Behavior benchmark, 20 seeds × 120 s, both wander modes (Medium; before → after): steering — simulated enemies 12.64 → 11.73, pursuits that find the player 92.8 → 92.0 %, deaths 14.50 → 16.00 per 10 min, kills 15.95 → 14.85 /min, stuck 0.002 → 0.000; path — simulated enemies 12.83 → 11.34, finding 94.3 → 93.4 %, deaths 13.50 → 16.50, stuck 0.010 → 0.002. Wall overlap stays 0.00 % everywhere.
Because a different maze per seed is like a different seed, the question is whether these are more than seed-to-seed spread: **40 seeds × 120 s per build, both modes, each statistic compared by its standard error.** 7 of the 150 comparisons exceed 2 standard errors, the number chance gives (about 5 %); none exceeds 2.8. The largest: Medium attack distance 5.36 → 5.06 cells (steering, 2.8 se) and 5.14 → 4.90 (path, 2.2 se) — the same seeds in both modes, so not independent; Hard kills 11.0 → 11.8 /min (steering, 2.7 se). Easy/Medium simulated enemies are 0.6–1.0 lower in every run, at 0.8–1.6 se. No systematic effect on the game is measurable; which seed gives which maze changes.

**Performance:** release benchmark, 5 seeds × 60 s, alternating. Seeds 1–5: before 13.0k / 12.7k / 12.4k, after 14.4k / 14.3k / 14.1k UPS; seeds 6–10: before 12.7k / 13.0k / 12.3k, after 14.2k / 14.7k / 13.9k. A rebuild of `main`'s `grid.cpp` in the same tree gave 13.3k / 13.1k / 12.6k against after 14.2k / 12.9k / 13.6k, so part of the gap is the binary and the rest is within the machine's noise (±7 %) and the other mazes. No regression. Carving the districts of 21 seeds (dev libraries): before 0.46 / 0.40 / 0.48 s, after 0.43 / 0.42 / 0.44 s.

## Verification

- `cmake --build --preset dev` (whole tree, warnings as in CI): passed.
- `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_dotio(:|_behavior_smoke$|_inspector_trace))|(^kinetra_launcher:)|(^kinetra_math_check$)'` (verify_impact's set): 118/118 passed on the merged head (on `main` before: the Dotio/capture/math set 109/109). `ctest --preset dev -LE soak`: **534/534 passed**.
- Release: `ctest --preset release -R '(^kinetra_dotio(:|_behavior_smoke$|_inspector_trace))'`: 74/74 passed. Repeated by the coordinating session on `6cfe7aa`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **455/455 passed**.
- `cmake --build --preset graphics` and `xvfb-run ctest --preset graphics -L graphics`: **59/59 passed** (software Mesa), on the merged head. Before commit 2 the state-color case failed on the new terrain (*No enemy outside ATTACK and KAMIKAZE stood clear of the others in view*).
- `xvfb-run tools/capture/capture_media.sh build-graphics dotio dotio-preview dotio-debug dotio-settings dotio-aids dotio-clip dotio-debug-clip launcher`: on `main` byte-identical to the committed files; after the change 7 captures and the Dotio still changed (committed, each inspected); on the merged head byte-identical to the committed ones.
- `kinetra_dotio_behavior_benchmark --seeds 20 --seconds 120 --wander steering|path` before and after, plus `--first-seed 21`, plus 40 single-seed runs per build and mode (harness and terrain dump in the worker session's scratchpad, not committed).
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new; 67 allowlisted lines (was 69).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/main --term shuffle_four --term "libstdc++'s order" --term "eight passing events" --term "seeds 5 and 11"`: the remaining hits are `docs/windows.md`, which now says the shuffle uses `uniform_index` and mentions the old order as history, and unrelated uses of the word "bounded".
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Not run locally: the soak run (`-L soak`; the 20/40-seed benchmarks cover it) and the Windows builds (CI runs GCC and Clang/libc++, which is the point of this change: the CLANG64 job must reproduce the new values too).

## Review notes

- The CLANG64 job is the real proof of cross-library equality; `uniform_index` uses only the top 24 bits of `std::mt19937`, whose sequence the standard fixes.
- `windows.md` still names `shuffle_four()`: it explains why the function exists and now says it draws from `uniform_index`.
- `grid.cpp` keeps its other draws as `random() % n` (7 allowlisted lines). Replacing those would change every recorded result again; the code-structure design lists it as a separate open point, not part of this step.
- Docs: Dotio's README describes how a district is carved and that it draws only raw bits; a new *How to change it* bullet **Change how the maze is carved** (re-record, re-check the characterization seeds, refresh captures); the test table (59 cases, terrain and the seeds 7 and 8). `///` contract on `Grid::terrain_cell`. `docs/media/README.md` lists the new picture among the design screenshots.

---
_Generated by [Claude Code](https://claude.ai/code)_
