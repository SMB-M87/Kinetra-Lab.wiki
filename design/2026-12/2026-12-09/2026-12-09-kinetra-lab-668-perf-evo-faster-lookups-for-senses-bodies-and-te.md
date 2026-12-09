# perf(evo): faster lookups for senses, bodies and terrain, bit for bit

*Pull request [SMB-M87/Kinetra-Lab#668](https://github.com/SMB-M87/Kinetra-Lab/pull/668), merged 2026-12-09 from `evo/649-speed`.*

## What and why

Closes #649 (step B, speed; step A was #667). **The issue's estimate of 50× is not reached: 36×, bit for bit.** Records Kinetra `main` at 7e33091, the merge of SMB-M87/Kinetra#250 (the same tree as its tested head eb280f0); Kinetra's lab-pointer waits for this pull request to merge.

Profiled the open settling world at 1,000 creatures (perf on a Release build with symbols, 60 simulated seconds) and removed the hottest costs, one commit per step, each keeping a hash of every creature's position, velocity, energy, action and senses and of all food after 30 simulated seconds at 1,000 creatures (`e16e6c9ba0d29cf7` on `main` and after every commit):

| Commit | Step | x real time at 1,000 (bench, noisy machine) |
| --- | --- | ---: |
| `chore(external)` | Kinetra pointer at c9a3873 (`kinetra::PointIndex`) | 20.6 |
| `look up creatures and food in Kinetra's PointIndex` | The five point lookups use `PointIndex`, the same indices in the same order as `SpatialGrid` | 27 |
| `one terrain lookup per move` | `OpenTerrain::reveal_at()` with an exact cache of recent squares | 30 |
| `keep the buffers and shapes of sensing` | `ConvexShape`s of over a kilobyte written in place instead of built per rock per creature per decision | 33 |
| `part() takes its pairs from lists` | `neighbors_within()` once per tick; the lookup's own square picks from the lists; lookups take over when pushes outgrow them | 36 |
| `list every creature's sensed neighbors once per decision` | the same for the senses' reach | 37 |
| `sum a brain's hidden units side by side` | each sum in its own unchanged order | 36.5 |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the point index lives | Kinetra, `kinetra::PointIndex` beside `SpatialGrid` (SMB-M87/Kinetra#250) | A spatial query holds no game rule; by the architecture boundary it belongs in the engine |
| Lists instead of lookups | Superset lists filtered by the lookup's own test (`widened()` shared by both) | Each pair found once instead of twice, and no per-lookup overhead; exactness does not rest on luck, and a fallback covers large pushes |
| Stop at 36× | No behaviour change | 50 was the issue's own estimate. The rest is spread out (sensing about a third, parting about a fifth, nothing above a tenth); larger savings would change what a creature senses or how bodies part, so every recorded fingerprint, stored world and finding. That trade is the user's at a version |

Recorded in `labs/evo/decisions.md`.

## Verification

- Bit for bit: `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_math_check$)' -LE 'soak|slow'`: 218 of 218 pass, including every recorded fingerprint (meadow with and without bodies, crowds, settling, stored worlds byte for byte). The world hash above holds after every commit; the census of ten simulated minutes of the release world is identical between the two builds.
- The index's own suite is Kinetra's `kinetra_point_index` (SMB-M87/Kinetra#250). New in `world_tests.cpp`: `reveal_at` equals `reveal` plus `at` on edges and far beyond the limit, and a copied terrain's cache does not point into the original.
- Speed, Release, same machine, one after the other, `kinetra_evo --speed-table` (20 s per row): open settling 1,000 creatures 20.6× → 36.0×, meadow 1,000 22.4× → 36.2×, 3,000: 5.3× → 9.0× and 6.2× → 10.1×. Ten simulated minutes of the release world: 2.3 s → 1.04 s. Table in `labs/evo/findings.md#speed`.
- Batch timing (a timing, not a finding): 8 seeds × 2 settings (release world, and `--drift 0`) × 7200 s on 4 cores via `tools/evo_observe/experiments.py --jobs 4`: 235 s, all 16 runs done.
- clang-format 23.1.5 clean; `tidy_changed.py --base origin/main` clean; `check_math.py` (no exception added), `check_docs.py`, `check_copies.py` pass. With the final commit the release build again gives open 1,000 at 35–36×, and the same census of ten minutes. Graphics suite not run: nothing drawn or behaving differently.

## Review notes

- Read `World::part()` with the old version beside it: `take` is the old visitor unchanged, `look_up` the old lookup, and `pass_over` walks only creatures with a listed neighbor while `lists_hold()`; when it stops holding, every creature from the one after the last taken on is looked up. The pass structure (stop when nothing pressed, swap active and touched, four passes at most) is the old loop unrolled once.
- `senses_near()` with places reads `Places::heard_near` (built in `index_places()` with `widened(sense_within())`); without places, the pass over everything is unchanged, and the crowd cases still compare both.
- `OpenTerrain::Recent` points into the map: copies start empty on purpose.
- `sense()` keeps one `ConvexShape` per thread (`thread_local`).
- `refactor(evo): part() in named steps` (after review): the pair, the lookup, whether the lists hold and one pass are private members over a `Parting` state; same world hash and fingerprints.
- **For the next worker** (what cost time here):
  - Messages from the orchestrator can reach a busy session late (here up to 45 minutes, during long tool runs). Read notifications before every push and every PR state change.
  - A spatial query is Kinetra's, even with one user: the Evo-only exception covers game rules (brain, genome), not mechanisms like an index. Put such a thing in Kinetra first.
  - Kinetra's `tools/tests/test_impact_table.py` wants every suite in the impact-table row of each file it includes (the core simulation row too, since a test includes `math.h` and `spatial_grid.h`). Run `python3 -B -m unittest discover -s tools/tests` in `external/Kinetra` before pushing there.
  - On Clang, `CHECK_THROWS_AS(Type(std::numeric_limits<float>::infinity()), ...)` parses as a declaration (most vexing parse) and fails only on the Windows CLANG64 job. Use braces, `Type{value}`. Compile new Kinetra tests with `clang++ ... -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` before pushing.
  - This session's permission check refused the merge call (`PUT pulls/{n}/merge`). Ask the orchestrator to merge rather than retrying.
  - Never force-push, not even your own branch. Add commits or open a new branch.
  - `kinetra::ConvexShape` is over 1 KB (room for 128 points). Building one in a hot loop was the biggest hidden cost in Evo's senses.
  - The cloud machine's timings vary by ±10% from run to run. Compare against a base build run alternately with it (best of five), and keep a world hash (positions, velocities, energies, actions, senses, food) to prove a change is bit-exact before running the slow test suite.
  - `perf` is not installed by default: `apt-get install linux-tools-generic`, then `/usr/lib/linux-tools/*/perf record -e cpu-clock -g`; only software events work in this VM.

Sessions: https://claude.ai/code/session_01X7aQDCB7JZQCEJ4eq7wzZu

https://claude.ai/code/session_01X7aQDCB7JZQCEJ4eq7wzZu


---
_Generated by [Claude Code](https://claude.ai/code)_
