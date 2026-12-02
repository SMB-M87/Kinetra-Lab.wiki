# refactor(i4sim): adopt Kinetra's broad phase in the motion tick

*Pull request [SMB-M87/Kinetra-Lab#308](https://github.com/SMB-M87/Kinetra-Lab/pull/308), merged 2026-12-02 from `refactor/i4sim-broad-phase`.*

## What and why

Refs #241. Step 3 of i4sim's class split, Lab's half of the first slice ([design, i4sim](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim)): i4sim adopts the broad phase that SMB-M87/Kinetra#140 extracted from its motion tick, `kinetra::BoundsCache`, `kinetra::OverlapSweep` and `kinetra::WideQuery` ([broad_phase.h](https://github.com/SMB-M87/Kinetra/blob/main/include/kinetra/simulation/broad_phase.h)). Lab's pointer is already at that merge (#306), so this pull request changes only i4sim. **No recorded result changes and no capture changes.**

The commits, each one named refactoring:

1. **take the mover bounds from `kinetra::BoundsCache`.** `ContactResolver` and `SnapshotBodies` each keep a `BoundsCache` in place of `MoverBoxes`, which goes.
2. **find the touching mover pairs with `kinetra::OverlapSweep`.** `ContactResolver::overlapping_pairs()`, its sort order and pair storage, and the finiteness flag go; the sweep keeps its order from tick to tick as before.
3. **query the borders near a mover through `kinetra::WideQuery`.** `ContactResolver` and `NeighborQuery` keep a `WideQuery` per mover in place of `BorderCandidates`, `candidates()` and `borders_in()`. The slack, 32 mm, is now an argument (`border_slack_mm`). `border_search_margin_mm` and `border_slack_mm` move to `simulation_constants.h`, and **`motion_geometry.{h,cpp}` go**. The README's file table follows in the same commit, so no commit has a broken link.
4. **docs**: the table under *A motion tick* names which system uses which of the three, and what each keeps from tick to tick.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the two border constants live | `simulation_constants.h`, beside the other named millimeter values | Both `ContactResolver` and `NeighborQuery` use the margin, and the slack is now an argument both pass; `motion_geometry.h` held only them after the move. `motion_tick.h` holds the contexts, not tuning values |
| `ContactResolver`'s inline `covers()` | Kept: `known.covers(area) ? known.ids() : known.candidates(...)` | It was there for cost (the call of `candidates()` costs more than the walk over the few borders it finds); `WideQuery` offers `covers()` and `ids()` for exactly this |
| `FloorPlan::border_boxes()` | Kept | `ContactResolver` still tests `border_boxes[j].overlaps(area)` on the candidates; `WideQuery::query()` itself picks from `SpatialGrid::bounds()`, an exact copy of the same boxes (`rebuild()` assigns them), so the ids are the same |
| The fallback of the overlap sweep | Kinetra's: every pair is tested when a left edge is NaN, where i4sim's fell back on any nonfinite box | Kinetra's sweep returns exactly the pairs a test of every pair finds for any box, so the narrower fallback changes no pair; no recorded run has a nonfinite box either |

The mathematics allowlist does not shrink: none of its 67 lines was in the removed code (`motion_geometry.cpp` and `overlapping_pairs()` held no counted case).

## Recording

Nothing recorded changes.

- **Golden and pressure lines.** `KINETRA_PRINT_GOLDEN=1 ./build-headless/kinetra_i4sim_golden_tests` and `... kinetra_i4sim_pressure_tests` (Release): the 12 golden and 20 pressure lines printed on `main` (`3539278`) and after **every** refactor commit are identical (`diff` of the whole output, source paths normalized).
- **Standard sweep**, Release, after every refactor commit: `./build-headless/kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` ends with **`Every run equals the recording`** on `87210ca`, `7e407c4` and `f424d58`.
- **i4sim captures.** `xvfb-run -a ./build-graphics/kinetra_capture DIR` with all 12 i4sim scenes (`i4sim`, `i4sim-debug`, `i4sim-aids`, `i4sim-preview`, `i4sim-clip`, `i4sim-debug-clip` and the six showcase clips), from the branch and from the same build rebuilt at `main`: `diff -r` finds **no difference** (1778 files).

## Cost

`kinetra_i4sim_motion_benchmark --ticks 200000`, Release (headless preset), `main` and the branch alternated five times on the same machine; the median `elapsed_ms` per layout and seed, every result column identical in all ten runs:

| Layout, seed | `main` | Branch | Change |
| --- | ---: | ---: | ---: |
| test-environment, 42 | 311 | 303 | −2.6% |
| test-environment, 915839214 | 295 | 303 | +2.7% |
| 3840x2400, 42 | 893 | 902 | +1.0% |
| 3840x2400, 915839214 | 885 | 904 | +2.1% |
| 8640x4800, 42 | 10363 | 10101 | −2.5% |
| 8640x4800, 915839214 | 10398 | 10129 | −2.6% |
| **Total** | 23145 | 22642 | **−2.2%** |

Within the noise of this machine: the code is the same algorithm. The standard sweep's wall time on this cloud machine's four threads varied between 138 s and 161 s from run to run (budget 150 s); it is a report, not a failure.

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged (`94b3792`). GitHub Actions is degraded today, so everything below ran locally.

- After every refactor commit: goldens, pressure lines and the sweep above.
- `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and Kinetra warnings on): passed, **no warnings**.
- `ctest --preset dev -LE soak -j4`: **574/574 passed**. The preset's filter ran the 15 soak cases as well, among them every case of the contact soak (`kinetra_i4sim_contact`, 9 cases).
- `cmake --preset graphics && cmake --build --preset graphics` (whole tree): no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- `clang-format` 23.1.5 (CI's pinned version) `--dry-run --Werror` on every tracked C++ file: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines. `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places. `git grep --recurse-submodules` for `MoverBoxes`, `BorderCandidates`, `borders_in`, `overlapping_pairs`, `motion_geometry`, `finite_boxes`: nothing. `git diff --check`: clean.
- `python3 tools/verify/verify_impact.py`: Full (i4sim and its CMake); the targeted i4sim commands are covered by the runs above.

## Review notes

- The three commits are mechanical replacements of code Kinetra#140 took from these files; compare `git show 87210ca^:labs/i4sim/src/simulation/motion_geometry.cpp` with Kinetra's `src/simulation/broad_phase.cpp`. The differences are the ones Kinetra#140 made: `BoundsCache` marks an empty entry by angle zero instead of a flag, `OverlapSweep` sorts from scratch past eight insertion moves per box and tests every pair only for a NaN left edge, and `WideQuery` validates the slack and rejects an inverted area before `covers()`. None changes a result: an i4sim area is a position plus and minus a finite limit.
- One path no run takes differs: when the border index rejects both the wider and the exact area (a nonfinite mover position), i4sim's `candidates()` dropped the kept ids before rethrowing, and `WideQuery` keeps them. Both throw.
- Not changed: `docs/performance.md`'s profile names `ContactResolver::run` and its old pair test as history; the measurements there predate the sweep.

---
_Generated by [Claude Code](https://claude.ai/code)_
