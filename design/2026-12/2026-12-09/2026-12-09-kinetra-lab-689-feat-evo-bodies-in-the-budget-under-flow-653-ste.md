# feat(evo): bodies in the budget under flow (#653 step 2a)

*Pull request [SMB-M87/Kinetra-Lab#689](https://github.com/SMB-M87/Kinetra-Lab/pull/689), merged 2026-12-09 from `evo/653-bodies`.*

## What and why

Refs #653

Step 2a of #653's plan (merged in #684): under `--ecology flow`, creatures' bodies enter the budget. Step 1's three stand-in bookings are replaced by their rules, so the conservation test, which re-sums cells, food and bodies (now with their grains) every tick, would catch a missed one. `--ecology pieces` stays bit for bit.

- **Grains in bodies.** `Creature::grains` (`std::int32_t`, zero and untouched under pieces, not stored: a flow world still refuses storing). A body holds at most `body_grains` (12) per unit of mass; a meal's grains beyond drop as dung into the soil of the piece's cell (`Plants::eat_fruit(point, kept)`, `drop_dung`).
- **Births.** A birth needs the child's `birth_grains` (8) per unit of mass as well as the energy; the parent gives them to the child, and waits while it lacks them. Founders, rescues and admissions bring their grains as arrivals (`import_grains`).
- **Deaths.** Starved, aged or caught, a body's energy goes to the litter of its cell in whole quanta (below a quantum, and a starved body's energy below zero, to heat) and all its grains to the litter (`book_death(energy, grains, point)`), replacing death → heat.
- **Catches.** At the catch the hunter takes `catch_share` (0.25) of the grazer's own energy and grains, up to its limits (energy beyond to heat, grains beyond as dung); the grazer keeps the rest and its death puts it into the litter (`World::take_share`), replacing the catch as an import. Pieces keeps `prey_energy * mass`.
- **The hand's food** stays an import.
- **The ledger** gains `returned` (quanta from dead bodies to the litter) and `body_grains`: `at_start + light + imported + returned == plants + fruit + litter + heat + eaten`, `eaten/Q + body_imported == bodies + body_heat + returned/Q`, and the grains with the living's.
- **Fix:** `Plants::bear_anywhere` goes on to the next cell when `bear_on` finds no free point (#687's note).

## Decisions

Rows appended to `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| Grains in bodies | At most 12 per unit of mass; a child gets 8 per unit from its parent, who waits without them; founders and rescues bring 8 as arrivals; dung into the piece's cell | 8 = a birth's 2 units at 4 grains a unit; 12 leaves room for three pieces before dung. Measured: grains do not gate births at the defaults (table) |
| Death | Energy to the cell's litter in whole quanta, the rest below a quantum to heat; all grains to the litter | Replaces death → heat; litter decays into soil, so the green returns where many died |
| Catch | `catch_share` 0.25 of the grazer's own energy and grains at the catch, up to the hunter's limits; the rest goes with the grazer's death to the litter | A grazer holds 2–5 units, so 0.5–1.25 against the fixed 0.6. Calibrated (table): 0.25 keeps grazers within ±20% of pieces; 0.3 put seed 2's grazers at −29%, 0.35 halved them |

## Release video

- **Title card** What dies feeds the ground
- **Plain narration** A creature that dies now returns to the soil where it fell, and its body feeds the plants there; a hunter takes only part of its prey. Where many die, the green comes back stronger.
- **Programmer narration** Bodies carry nutrient grains; dung, death and the rest of a catch go into the litter of the cell, which decays into soil and heat. Every grain and every unit of energy is booked, and a test re-sums the world every tick.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j4`: 357 of 357 (after merging main with #687).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 29 of 29.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; `tidy_changed.py --base origin/main` clean (after the merge); `check_math.py`: nothing new; `check_docs.py`, `check_copies.py`: clean. `plants_tests.cpp`, `world.cpp`, `ecology.cpp`, `world_state.cpp` also compiled with Clang `-fsyntax-only -Werror`.
- **Pieces bit for bit**: census and stored world (`--save-world`, sha256) of seven runs (meadow with Demo's hunters, maze, rift with tools, patches, settling open world, minds with bodies and reward, the release's open world), release builds of the base (655ad82) and of this branch: identical. Every fingerprint test passes; the stored open world byte for byte.
- **Books**: re-summed after every tick, 10 simulated minutes, seeds 1–3, meadow with 4 hunters each (caught > 0, returned > 0), the hand's food after; 60 s in a maze and a rift with hunters: energy outside bodies and grains (the living's included) exact, bodies within 1e-9 of what flowed.
- **Visible**: twin layers, a cell with a death's litter (12 grains) on a poor soil grows more plants within a minute than its twin.
- **Fingerprint**: the flow meadow's recorded again once (GCC Linux; CI's CLANG64 and UCRT64 are the proof on the other two).
- **Calibration** (meadow, graduates, `--hunters demo`, 600 s, report every 10 s; grazers = creatures − hunters):

  | Seed | Mean grazers pieces / flow-1 / flow-2a | Mean hunters pieces / flow-1 / flow-2a | Hunters at 10 min | Births a minute pieces / flow-1 / flow-2a |
  | --- | --- | --- | --- | --- |
  | 1 | 50.6 / 56.5 / 49.9 (−1%) | 17.6 / 13.0 / 13.6 | 14 / 21 / 17 | 231 / 181 / 182 |
  | 2 | 58.0 / 61.3 / 54.4 (−6%) | 13.1 / 10.7 / 10.0 | 15 / 15 / 16 | 192 / 170 / 177 |
  | 3 | 56.6 / 54.2 / 64.8 (+14%) | 15.2 / 13.5 / 10.5 | 20 / 29 / 12 | 206 / 175 / 158 |

  Hunters neither die out nor explode; their mean is 23–31% below pieces (step 1 already 11–26% below). Births under 2a match step 1's, so the grains do not gate them at the defaults; `birth_grains`/`body_grains` stay.
- **Speed** (`--speed-table --seconds 10`, release, five rounds alternating pieces / flow-2a / flow-1, best of five; meadow rows):

  | Creatures | ticks/s pieces | ticks/s flow-1 | ticks/s flow-2a | 2a vs pieces |
  | --- | --- | --- | --- | --- |
  | 100 | 26,437 | 27,190 | 26,826 | +1.5% |
  | 300 | 7,452 | 7,624 | 7,450 | −0.0% |
  | 1,000 | 1,888 | 1,915 | 1,927 | +2.1% |
  | 3,000 | 566 | 578 | 588 | +3.9% |

  Within the 3% target on every row (runs spread ±10%).
- Deferred to #644: eight-seed comparisons of flow against pieces, the hunters' share among them; flow with `--movement body` and `--brain-kind mind`.

## Review notes

- Look first at `World::take_share` and the `plants_` hooks in `eat`, `breed_and_die` and `make_founder_creature` (`labs/evo/src/world.cpp`), then `Plants::book_death`, `eat_fruit`, `drop_dung` in `ecology.cpp`.
- The catch moves the share at the catch (the grazer's energy and grains drop then) rather than at its removal, so the rest reaches the litter by the ordinary death booking and nothing is booked twice.
- Step 1's decision row on interim bookings stays as history; the new rows say what replaced each.
- `world_state.cpp`'s structured binding over `Creature` names `grains` (not written: only pieces worlds are stored).

For the next worker:
- The calibration is a census run: `kinetra_evo --graduates --hunters demo --ecology flow --seed N --seconds 600 --report 10`; columns 2 (creatures) and 16 (hunters). `--hunters demo` trains first (about 5 s).
- The pieces hash: `--save-world FILE` plus the census (drop the line naming the file) for seven configurations against a release build of the base in a `git worktree` under the scratchpad.
- A world-level catch test needs a hunter that steers (`evo::testing::chaser()`); `steady()` drives it into a corner. Habitats smaller than `2 * rock_radius_max + 4 * creature_radius` are refused: shrink the rocks too.
- `catch_share` has no option of its own; tuning means a rebuild of the release target.
- Step 2b, places with no booking yet (settling and the open world are refused under flow until then), each for 2b's conservation test to cover:
  - sowing: `creature.energy -= settings_.sow_cost` in `settling.cpp` (the plan: into the plants of the field's cells);
  - mining: `creature.energy -= mining_energy` in `settling.cpp`;
  - fields ripening seeds (`ripen_fields`) and engines (`run_engines`): food that appears from nothing; under flow, faster growth of their cells (`field_growth`);
  - kiln smoke: today it stops food in its reach; under flow it must stop fruit there and move `smoke_loss` soil grains to a new "lost" compartment;
  - erosion of bare soil to "lost", and weathering from rock (new compartments and flows in `Ledger` and its equations);
  - the open world: `grow_food`'s removal of far food (must not run under flow), and a plant block per explored square (the layer is one fixed `CellGrid` today);
  - `drop_materials`/`drop_carried` carry no energy or grains, so need none.

Sessions: https://claude.ai/code/session_01X7aQDE6XmhQTxW62hMhQ7F

https://claude.ai/code/session_01X7aQDE6XmhQTxW62hMhQ7F

---
_Generated by [Claude Code](https://claude.ai/code)_
