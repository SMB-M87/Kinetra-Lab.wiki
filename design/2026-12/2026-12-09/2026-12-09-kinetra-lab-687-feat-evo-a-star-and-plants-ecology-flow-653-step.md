# feat(evo): a star and plants (--ecology flow), #653 step 1

*Pull request [SMB-M87/Kinetra-Lab#687](https://github.com/SMB-M87/Kinetra-Lab/pull/687), merged 2026-12-09 from `evo/653-plants`.*

## What and why

Refs #653

Step 1 of #653's plan (merged in #684): `--ecology pieces|flow`, with `pieces` the default. Under `flow`, food no longer appears from nothing: a star lights a layer of plants that grow by light, soil grains and temperature, and bear the food as fruit; every change of energy and grains is booked in an incremental ledger that the tests hold to the cells, the food and the bodies every tick. `--ecology pieces` stays bit for bit.

- **The setting.** `WorldSettings::ecology` and `FlowSettings flow` (new `evo/ecology.h`); `--ecology` in the program and the speed table. Flow refuses `--patches`, `--settle`, `--habitat open`, a tick that is no whole share of a second, food of no whole quanta and storing (`World::store()` throws, `--save-world` refused); `--load-world`, `--open-world`, `--tournament` and `--hold-school` do not take it. A stored world is of pieces.
- **The star.** `star_at()`: light `max(0, sin)` over a 240 s day, dark in the second half exactly; temperature 293 ± 6 K an eighth of a day later; Arrhenius' factor `exp(6000 (1/293 − 1/T))`. Two `kinetra::sin` and one `kinetra::exp` a tick.
- **The plants.** `Plants`: `kinetra::CellGrid`s of 2-unit cells over the walls (plants and litter in quanta of 2^-16, grains in plants, soil and litter, fruit per cell, a ground mask). Tick t updates slice `t % ticks_per_second` (`ticks_per_second()`), each cell once a second: litter decays (rounded up) to heat and soil; growth `r P (1 − P/K) min(light, soil/(soil + 8))` capped by the grains; respiration to heat, dieback to litter; grains kept at 4 a unit; fruit with chance `fruit_rate P/K` at a free point from the plants' own stream (`plants_stream`), one a cell; then `kinetra::spread()` of the slice's plants and their grains. Each rate is one function in double, floored once.
- **The ledger.** `Ledger`: energy outside bodies in int64 quanta (`at_start + light + imported == plants + fruit + litter + heat + eaten`), bodies' float energy booked as `double(after) − double(before)` with the rest to heat (`eaten + body_imported == bodies + body_heat`), grains exact. Booked in `eat`, metabolism, birth, death, catch, founders/rescue/admission and the hand. `Plants::audited()` re-sums for the tests only.
- **Drawing.** Cells of ground between a pale soil and the floor by their grains, toward green by their plants; the floor dims to 45% at night.

## Decisions

Rows appended to `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| Ticks of a second | Of the two whole numbers around `1 / tick_seconds`, the n with `tick_seconds == 1.f / n` exactly; otherwise refused | `1 / (1.f/60)` is 59.999996 in float; no rounding function, and the star's phase is a whole number of ticks |
| Defaults | K 20, start 14, growth 0.14, respiration 0.004, dieback 0.002, decay 0.02, soil 40 (half at 8), 4 grains a unit, fruit 0.035 at full, one a cell, spread 1/16 | Calibrated (table below); at K 4 the plants were spent by midnight and the meadow fell to 5 creatures every night |
| Step 1's interim bookings | A piece's grains drop into its cell's soil when eaten; a death's energy goes to heat; a catch is an import | Closes the books without changing what a creature is; step 2a replaces each with its rule |
| The rift | The layer covers the second biome from the start; its fruit waits behind the gate; no cache at the opening | The cache appeared from nothing |
| Barren cells | What spreads onto rock or wall dies into its litter; litter rounds up, the rest down | `kinetra::spread` knows no ground; keeps spread exact and the litter finite |
| Drawing | 45% at night; soil tone by grains, green by plants | Readable day and night |

## Release video

- **Title card** A star and plants
- **Plain narration** The meadow now lives by a sun. By day the ground turns green and fruit appears where plants grow; at night it darkens, the plants shrink and the creatures live on what grew by day.
- **Programmer narration** `--ecology flow`: a grid of plant cells updated one slice a tick, grown by light, soil grains and Arrhenius, spread exactly with Kinetra's `spread`, bearing the food as fruit; every unit of energy and every grain is booked, and a test re-sums the world every tick.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j4`: 350 of 350 passed (after merging main).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 29 of 29, with the layer at noon and at midnight.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; `tools/tidy/tidy_changed.py --base origin/main`: 8 runs clean (after the merge); `check_math.py`: nothing new (one `exception` line: the star's phase as an angle); `check_docs.py`, `check_copies.py`, `verify_impact.py`: clean. The new test compiled with Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror`.
- **Pieces bit for bit**: the program's stored world (`--save-world`) and census for eight runs (meadow, hunters, maze, rift with tools, patches, settling open world, minds with bodies and reward, the release's open world) hashed with a release build of main before this branch (d6b9e27) and of the branch at 61e727d, 0c8e021 and c5c3ff2: identical. Every fingerprint test passes; the stored open world byte for byte (`open_world_tests.cpp`).
- **Books**: the conservation test re-sums cells, food and bodies after every tick for 10 simulated minutes on seeds 1–3 (hunters on 3, the hand after), and 60 s in a maze and a rift: energy outside bodies and grains exact, bodies' residual 0 measured (bound 1e-9 of what flowed).
- **Fingerprint**: one flow meadow of 60 s recorded on GCC (Linux); CI's CLANG64 and UCRT64 are the proof on the other two.
- **Calibration** (meadow, the stored schools' graduates, default settings; `food_per_second * food_energy` = 14 units/s under pieces):

  | Seed | Fruit/s over day 2, flow | Eaten/s over 10 min, flow / pieces | Mean population over 10 min, flow / pieces | Population at 10 min, flow / pieces |
  | --- | --- | --- | --- | --- |
  | 1 | 13.11 (−6%) | 14.29 / 14.24 | 118.6 / 119.0 | 159 / 122 |
  | 2 | 13.07 (−7%) | 14.14 / 14.25 | 119.1 / 119.8 | 191 / 119 |
  | 3 | 13.13 (−6%) | 14.41 / 14.23 | 123.1 / 117.2 | 204 / 121 |

  The population under flow swings with the day (about 60 at dawn to 180 in the afternoon; 10 minutes is 2.5 days, so the last column is the afternoon's peak); its mean matches pieces.
- **Speed** (`--speed-table --seconds 10`, release preset, five runs alternating pieces and flow, best of five; flow times the meadow only):

  | Creatures | ticks/s pieces | ticks/s flow | flow vs pieces |
  | --- | --- | --- | --- |
  | 100 | 25,660 | 26,526 | +3.4% |
  | 300 | 7,303 | 7,618 | +4.3% |
  | 1,000 | 1,897 | 1,857 | −2.1% |
  | 3,000 | 526 | 488 | −7.2% |

  The runs spread ±10% (3,000: pieces 458–526, flow 436–488), so the rows do not resolve 3%. Measured apart: `Plants::update()` for the 3,000-creature world's 19,360 cells costs 13.7 µs a tick, 0.7% of its 1.9–2.1 ms tick, and both worlds hold the same food (1,012 against 1,017 pieces on average): the plant layer itself is within the 3% target. A quieter machine should repeat the 3,000 row.
- Deferred to #644: eight-seed comparisons of flow against pieces; flow with `--movement body` and `--brain-kind mind` (not fingerprinted here).

## Review notes

- Look first at `labs/evo/src/ecology.cpp` (`update_cell`, the rate functions, the bookings) and the `if (plants_)` hooks in `world.cpp` (`eat`, `hunt`, `breed_and_die`, `tick`, `make_founder_creature`, `scatter_food`, `open_rift`); every hook is a no-op under pieces.
- The planned commits 1 to 3 (setting, grid and ledger, fruit and bookings) are one commit: the bookings live in the same World functions as the setting's hooks, and splitting them would leave commits that do not balance. A later fix commit answers tidy and the math check.
- Kinetra#252 merged; `external/Kinetra` is at its merge commit 1483dab, which main also records by now.
- `audited()` assumes every piece of food is fruit (true under flow: the hand's food is booked as imported fruit).

For the next worker:
- The calibration and the hashes used a scratch program linked against `build-release`'s static libraries (`libkinetra_evo_school.a`, `libkinetra_evo_logic.a`, the three labs' logic libraries, `libkinetra_simulation.a`); `kinetra_evo --save-world` plus `sha256sum` of the file is the quickest pieces-world hash, but drop the line naming the file before hashing the census.
- `kinetra::sin(π)` in float is 1.5e-7, not 0: the night is set to zero by phase, not by the sine.
- `1 / (1.f/60)` is 59.999996: never truncate `1 / tick_seconds`; use `evo::ticks_per_second()`.
- clang-tidy refuses `int(x + 0.5f)` (incorrect-roundings); the math check flags `a + (b - a) * t` (use `kinetra::lerp`), `std::floor` (raster) and `std::numbers::pi` (needs an `exception` line).
- Clang in the test: `CHECK(float == 0)` fails `-Wimplicit-int-float-conversion` when doctest is not a system include; use `0.f`, and an int64 against `0`, not `0.f`.
- Argument checks whose message follows the program's own lines (`Ecology: flow ...`) cannot anchor at `^`; they match `\n--ecology ...`.
- Step 2a replaces the three interim bookings (grains to soil on eating, death to heat, catch as import): search `book_death`, `eat_fruit` and the `true` import in `hunt()`.
- The speed table under flow times the meadow only; step 2b adds the open rows back.
- `Plants::bear_anywhere()` returns after the first cell that can bear even when `bear_on()` finds no free point there, so the food at the start can fall short of `food_at_start`; it should go on to the next try. Left for step 2a, which records the flow fingerprint again anyway.
- The population at 10 minutes is 159–204 under flow against about 120 under pieces, while the means match: the day's swing. A #644 item to measure, not a fix.
- Step 1's stand-in bookings, which step 2a must replace so that its conservation test catches any it misses: a piece's grains go into the soil when it is eaten (`Plants::eat_fruit`), a death's energy goes to heat (`Plants::book_death`), and a hunter's catch is an import (`book_body(..., true)` in `World::hunt`).

Sessions: https://claude.ai/code/session_01X7aQDCmKLWxNJYm5CvA8wV

https://claude.ai/code/session_01X7aQDCmKLWxNJYm5CvA8wV

---
_Generated by [Claude Code](https://claude.ai/code)_
