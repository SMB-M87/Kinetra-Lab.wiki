# feat(evo): bodies from physics, size and elongation with their costs (#650 step 2)

*Pull request [SMB-M87/Kinetra-Lab#670](https://github.com/SMB-M87/Kinetra-Lab/pull/670), merged 2026-12-09 from `evo/650-bodies`.*

## What and why

Refs #650 (step 2 of 4; the later steps close it). **Bodies from physics: size and elongation with their costs.** The plan is in #669's description.

- `genes.h`: `BodyScale scale_of(Body)`. A body's radius is its size times `creature_radius`; its mass is size squared (a flat world: mass goes with area).
  - **Burn** at rest and in motion: `rest_cost` and `speed_cost` times mass^(3/4) (Kleiber), the speed as a share of its own top speed. A large body burns more in all, less per unit of mass.
  - **Stores** (`energy_limit`), the energy that breeds and a child's cost (`breed_energy`, `birth_energy`), and settling's work thresholds, times mass; so it outlasts hunger by mass^(1/4). A hunter gains `prey_energy` times its prey's mass.
  - **Lifespan** times mass^(1/4).
  - **Motion**: acceleration and top speed times mass^(-1/4); elongation's fourth root multiplies the forward push and top speed and divides the push sideways (its turns).
  - Powers as square roots only: mass^(3/4) = size·sqrt(size), mass^(1/4) = sqrt(size), elongation^(1/4) = sqrt(sqrt(elongation)). At size 1 and elongation 1 every factor is exactly 1.0f.
- Each creature parts, eats, hunts and senses with **its own radius**. Senses keep their reach in body radii, so a larger body senses, smells and is sensed from farther. The sensing lists, `hunt()`'s lookup and `part()`'s lists and cells reach from the largest radius alive (per decision, per tick), never below the settings' radius.
- **Drift**: size and elongation share `--body-drift` with hue and pattern, additive normal steps from `genome_` drawn after theirs; size within [0.5, 2], elongation within [1, 3]. `body_of()` refuses genes outside these ranges.
- The window draws a body at its size, an elongated one as a capsule of the same area along its facing; the selection and debug sense rings and velocity arrows use the body's own reach and top speed. `run.json` records `body_drift`.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Mass and its laws | Mass = size²; burn ×m^(3/4); lifespan ×m^(1/4); acceleration and top speed ×m^(-1/4) | Biology's laws across animals in a flat world. Muscles' power grows as burn does, so acceleration falls as m^(-1/4) |
| Stores and breeding | `energy_limit`, `breed_energy`, `birth_energy` (and the settling work thresholds) ×mass; prey ×prey's mass | A larger store with a fixed breeding threshold would let a large body breed as fast as a small one for free; with all three scaled, a large body outlasts hunger by m^(1/4), as large animals do. A child starts with `birth_energy` times its parent's mass, what the parent paid, not its own drifted mass, so energy is conserved |
| Elongation | Acts on motion only: forward push and top speed ×e^(1/4), sideways ÷e^(1/4); contact stays round of radius r | A capsule collision and per-direction sensing would be a much larger change than the step's question needs. The window draws the capsule |
| Senses | Reach stays "in body radii" (`SenseRange`), now the body's own, so a larger body senses and is sensed farther; settling jobs' reaches stay the settings' radius | The existing rule; `sense()` is unchanged and a large body pays for its reach with its burn. A job is the world's, not the body's. Cost: a world all at size 2 runs 1.6 to 1.8 times slower (Verification) |
| Drift | One `--body-drift` for all four body genes, additive and clamped; size [0.5, 2], elongation [1, 3] | One option per part, as the plan set. The ranges keep a body within twice the maze's lane width of today and the index cells within their measured scale |
| Lookups | Reach from the largest radius alive, not a fixed bound | A fixed bound for size 2 would slow every world of plain bodies; this costs nothing at size 1, where cells, lists and squares are exactly as before |
| Step 1's drift fingerprint | Recorded again (world `9420238336750586537`, bodies `11037385966456319259`) | Size and elongation now act, so a drifting meadow is no longer the one without drift; every fingerprint without drift stays |
| `sqrt` in Lab | An `exception` line for `genes.cpp` in the math allowlist (2 lines), as `crowd.cpp` has | Kinetra has no power function, and the orchestrator ruled out a Kinetra change; IEEE `sqrt` is correctly rounded on all three compilers |

The rows that set rules for later changes are in `labs/evo/decisions.md`.

## Release video

- **Title card:** Big and small in one meadow.
- **Plain narration:** A creature's body now has a size and a shape that its children inherit with small changes. A big body is slow and needs more food in all, but it uses less per kilogram, stores more, outlasts hunger and lives longer. A small one is quick and cheap but short-lived. A long, thin body runs fast straight ahead but turns badly. Which bodies win is up to the meadow.
- **Programmer narration:** Size sets mass as its square, and every cost follows a power law from biology: Kleiber's mass to the three quarters for the burn, a quarter power for lifespan and speed, taken as square roots so the result is the same on every compiler. Each creature now collides, eats, hunts and senses with its own radius, and the spatial lookups reach from the largest body alive, so a world of plain bodies runs exactly, bit for bit, as before.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo`; `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j8`: 233/233 (after merging `origin/main`). **Every recorded fingerprint unchanged** with drift off.
- **Bit-exact at size 1**: `--save-world` after the same run from `evo/650-genome` and from this branch, byte for byte equal in six worlds: meadow (seed 3, 120 s), open world (120 s), settling open (seed 2, 120 s), hunters random (seed 4, 120 s), maze (seed 5, 60 s), experience + imitation + patches (seed 6, 60 s). A stored world holds positions, velocities, energy, brains, food and every stream.
- New `body_tests.cpp`: size 1 scales nothing (all factors == 1.0f); large vs small burn (more in all, less per mass, 2.83× and 0.354× of plain) and birth energy ×mass; slower large, faster small, faster elongated straight ahead (top speed and first-tick push); elongated slower to turn (first tick sideways ×3^(-1/4)); longer life of age (2·√2 s at lifespan 2) and of hunger for a large body; bodies of three sizes pressed together keep apart by their own radii (deepest overlap ≤ 0.1).
- New drift fingerprint, to be held by CI on three compilers: seed 42, `body_drift = 0.1`, 900 ticks: 118 creatures, world `9420238336750586537`, bodies `11037385966456319259` (replaces step 1's, as size now acts). The stored-world test of step 1 now checks that the drifting world drifts rather than that it stays the same.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo`; `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 22/22, including a new case that reads a large, a small and an elongated body from a drawn frame.
- **Speed table** (`kinetra_evo --speed-table`, two quiet runs each, × real time):

  | World | Creatures | Before | After |
  | --- | --- | --- | --- |
  | meadow | 300 | 22.4 / 22.6 | 21.7 / 21.6 |
  | meadow | 1000 | 6.4 / 6.5 | 6.3 / 6.3 |
  | meadow | 3000 | 2.0 / 2.0 | 1.9 / 1.8 |
  | open | 300 | 22.1 / 21.5 | 21.0 / 21.0 |
  | open | 1000 | 5.5 / 5.7 | 5.5 / 5.3 |
  | open | 3000 | 1.3 / 1.4 | 1.3 / 1.3 |

  About 2 to 5 % slower: two square roots per creature per use of `scale_of()` and the scan for the largest radius. (The 100-creature rows vary by ±10 % between runs.)
- **Cost of large bodies** (orchestrator's watch-point): the same speed table with every founder at size 2 (a local, uncommitted change to `print_speed_table`; two runs each, × real time). Senses reach in body radii, so a lookup meets about four times the neighbors:

  | World | Creatures | Size 1 | Size 2 |
  | --- | --- | --- | --- |
  | meadow | 300 | 21.7 / 21.6 | 12.1 / 11.6 |
  | meadow | 1000 | 6.3 / 6.3 | 3.5 / 3.4 |
  | meadow | 3000 | 1.9 / 1.8 | 1.0 / 1.0 |
  | open | 300 | 21.0 / 21.0 | 12.8 / 13.2 |
  | open | 1000 | 5.5 / 5.3 | 3.5 / 3.5 |
  | open | 3000 | 1.3 / 1.3 | 0.9 / 0.9 |

  A world that drifts all the way to size 2 runs 1.6 to 1.8 times slower; the next steps and #644 should expect that if sizes grow.
- clang-format 23.1.5 clean; `tidy_changed.py --base origin/main` 24 files clean; Clang `-Werror -Wconversion -Wshadow` syntax check of the changed sources and tests; `check_math.py --base origin/main` nothing new (one exception line added); `check_docs.py`, `check_copies.py`, `verify_impact.py` clean.
- **Deferred to #644** (eight seeds, the version batch): whether sizes split under drift, and whether big bodies win in lean worlds.

## Review notes

- Stacked on #669, which merged first; `origin/main` merged in (no conflicts).
- Look at: `world.cpp` `part()` (lists and cells from `largest_radius()`; `parting.listed` replaces the constant), `hunt()` (lookup reach `radius + largest_at_tick_ + moved_most_`), the energy scaling in `tick()`/`breed_and_die()`/`eat()`; `genes.cpp` `scale_of()`; `presentation.cpp` (capsule; at elongation 1 the old circles exactly).
- `body_of()` now refuses size outside [0.5, 2] and elongation outside [1, 3]. Step 1 never drifted them, so no stored file or code outside these exists; one test used elongation 0.75 and now uses 1.75.
- The census and the observatory still have no size columns; the #644 batch needs them to measure whether sizes split (a follow-up for that batch).

**For the next worker**

- At size 1 everything must stay exactly 1.0f: write new body factors as products whose parts are exactly 1 (`x * 1.0f == x`) and keep the old association order of float operations where you insert a factor (e.g. `rest_cost * scale.kleiber * share` keeps `rest_cost * share`'s order). Prove it with `--save-world` byte comparisons against a build of the base branch (a `git worktree` in the scratchpad builds in a few minutes).
- `World::radius_of()` and `largest_radius()` are the place for a body's radius; any new reach that touches another creature must use them, and any list or index must reach from the largest.
- Founders are placed without regard to other creatures; a graphics test with several founders must pick a seed that keeps them apart (see the new presentation case).
- Don't run `--speed-table` while tidy runs: it skews the numbers by 10 to 20 %.
- **Temperament genes in the formats (step 3):** the body list is exact-length-checked: `body_of()` (genes.cpp) and the readers (`code.cpp`, `world_state.cpp` `body_of(Line&)`, `archive.cpp`) refuse more than `body_gene_count` genes. So temperament genes must not be appended to the body list; give them their own list beside it: a new field after the body on founder and creature lines in `world_state.cpp` (`put_body()`/`body_of(Line&)` as the model, `Temperament` is already on `Creature` and destructured there), the same in `archive.cpp`, and after the body's floats in an `EVO2-` code (`code.cpp`, `genes_payload`). That is a new version (`EVO3-`, world 6, generation 5), written only when a temperament differs from its default, as step 1 did for bodies, so that today's files stay byte for byte. Decide in step 3 whether a founder carries a temperament (it does not yet: diligence comes from the settings).

Sessions: https://claude.ai/code/session_01X7aQDG3KrEQrwfJnakxupr

https://claude.ai/code/session_01X7aQDG3KrEQrwfJnakxupr

---
_Generated by [Claude Code](https://claude.ai/code)_
