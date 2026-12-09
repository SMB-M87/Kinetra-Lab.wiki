# feat(evo): temperament on the fixed jobs (#650 step 3)

*Pull request [SMB-M87/Kinetra-Lab#671](https://github.com/SMB-M87/Kinetra-Lab/pull/671), merged 2026-12-09 from `evo/650-temperament`.*

## What and why

Refs #650 (step 3 of 4; step 4 closes it). **Temperament on the fixed jobs**, as planned in #669.

- `genes.h`: `Temperament` gains three genes, each defaulting to today's threshold exactly. **Boldness** (0.5 to 1.5, 1): a grazer sees a hunter as a threat within `(2 - boldness)` times `hunter_in_sight()`'s reach, so a bold one fetches wood where a shy one walks to its fire. **Curiosity** (0 to 1, 0.25f): the exploration chance of experience mode (#552), replacing the constant. **Sociability** (0.5 to 2, 1): the home range `camp_spacing * sociability` in `settle()`/`settle_target()` (walking to fire or hut, carts, field, founding its own camp beyond it). Diligence joins the part as it was.
- Temperament now belongs to a line: `Founder::temperament`, `encode(..., temperament)` / `Decoded::temperament`, generations and stored worlds carry the three genes. Diligence stays out of founders and codes.
- `--temperament-drift X` (`WorldSettings::temperament_drift`, default 0) drifts the three genes from `genome_`, after the body's genes, and only when above zero. `run.json` of `--observe` records `temperament_drift`.
- The brain's layout is unchanged.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Format | One list of genes beside the brain: the body's four, then boldness, curiosity, sociability. A writer leaves the temperament's three out while they are the defaults. No version bump (`EVO2-`, world 5, generation 4) | Step 1/2 files and codes read with today's temperament and are written byte for byte; a step-2 program refuses a list of seven. Step 4's mutation genes append the same way (orchestrator-approved plan) |
| What each gene scales | Boldness `sight * (2 - boldness)`; curiosity is the chance; sociability `camp_spacing * sociability`, while `camp_fits()` keeps `camp_spacing` | A factor of exactly 1 at the default keeps every threshold and fingerprint; how far camps lie apart is the world's, how far a grazer counts as home is its own |
| Neighbour-seeking | Not in this step | There is no fixed job that seeks a neighbour today; it waits for #638 (two parents) |
| Drift | From `genome_` after the body's genes, every role, drawn only above zero | One stream beside the brain, as the plan set; with drift off no draw moves |

The rows are in `labs/evo/decisions.md`.

## Release video

- **Title card:** Two siblings, one brain.
- **Plain narration:** Two grazers share the same brain, but not the same temperament. When a hunter comes into view, the shy one walks back to the fire and waits; the bold one keeps carrying wood and finds the next patch. A curious creature tries new moves more often, and a sociable one stays close to its camp while a solitary one works further out and founds a camp of its own.
- **Programmer narration:** Temperament is three genes beside the neural network: boldness scales the distance at which a hunter counts as a threat, curiosity is the exploration chance of experience learning, and sociability scales how far from camp a grazer still counts as home. At their defaults every threshold is exactly the old one, so every fingerprint and stored world holds. The genes extend the list that codes and save files already carry, so no format version changes; `--temperament-drift` lets them evolve.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo`; `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j6`: 246/246 passed (after merging `origin/main`). Every recorded fingerprint unchanged.
- Bit for bit against a build of `evo/650-bodies`: `--save-world` byte-identical for the open world (60 s), settle (seed 3), experience (seed 5), rift with tools and experience, and settle with `--body-drift 0.2` (world 5).
- New: fingerprint with `temperament_drift = 0.1` in experience mode (`9216600500558168296`, temperament genes `10345076108152745641`, 111 creatures) for the three compilers; without drift every creature keeps its founder's temperament.
- Old files: `EVO2-` codes of four genes, world-5 founder lines of four genes and the existing step 1/2 round-trip tests read with today's temperament and write as before; a temperament differing only in diligence writes `EVO1-`.
- Round trips with every temperament gene changed: codes (with and without a body), generation version 4, world version 5 that goes on bit for bit; out-of-range genes refused in codes, worlds and `genes_from()`.
- Scenarios: a bold and a shy grazer with one brain beside one hunter (shy walks to the fire 456 ticks where the bold one works 964); sociable vs solitary by a camp (39 / 11); curious, usual and incurious exploration rates at 0.75 / 0.25 / 0.05 within tolerance, 0 never.
- `kinetra_evo_arguments:temperament-drift`, `temperament-drift-high`, `temperament-drift-school` added.
- `cmake --build --preset graphics ...`; `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 22/22.
- clang-format 23.1.5 clean; `tidy_changed.py --base origin/main` clean after one fix (re-ran clang-tidy on that file); Clang `-fsyntax-only -Werror` on changed sources and tests; `check_math.py` nothing new; `check_docs.py`, `check_copies.py`, `verify_impact.py` clean.
- Deferred to #644 (eight seeds): what each temperament gene drifts to, and whether boldness pays with hunters.

## Review notes

- Look at: `settling.cpp` (`hunter_in_sight()`, `home_range()`), `world.cpp` (curiosity in `decide`, temperament from founder and drift at birth), `genes.cpp` (`genes_of()` trimming, `genes_from()`), `code.cpp`, `world_state.cpp` and `archive.cpp` (the `plain`/`with_genes` conditions now include `usual(temperament)`).
- `body_of()` was replaced by `genes_from()` returning `LineGenes { Body; Temperament; }`; `genes_of(body, temperament)` now returns a vector of 4 or 7.
- Was stacked on #670, which merged while this was built; `origin/main` merged in (one conflict in `decisions.md`, both rows kept).

**For the next worker**

- Step 4's mutation genes append to the list after sociability (`line_gene_count`), and `genes_of()` should trim them the same way (write only when not default; if mutation genes are non-default but temperament is default, the temperament's three must still be written to keep positions).
- `usual()` ignores diligence on purpose: diligence is per creature, from the settings and `trait_`; never let it decide a file's version.
- The settling scenario helper `beside_a_hunter()` (`settling_tests.cpp`) runs one grazer with a still hunter; a hunter can catch the grazer, which ends the look.
- Don't put `cat` (or anything reading stdin) in a Bash call: it blocks and the call goes to the background.

Sessions: https://claude.ai/code/session_01X7aQDC34rzStkXZgmHXoUT

---
_Generated by [Claude Code](https://claude.ai/code)_
