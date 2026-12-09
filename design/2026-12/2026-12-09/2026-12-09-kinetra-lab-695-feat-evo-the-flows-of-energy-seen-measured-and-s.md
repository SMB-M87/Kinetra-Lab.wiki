# feat(evo): the flows of energy seen, measured and stored (#653 step 3)

*Pull request [SMB-M87/Kinetra-Lab#695](https://github.com/SMB-M87/Kinetra-Lab/pull/695), merged 2026-12-09 from `evo/653-seen`.*

<!--
The description is the record of this change and becomes its design page in the wiki after the
merge. Template and rules: Kinetra's docs/workflow.md#the-pull-request-description and
docs/github.md#tracing-the-work-of-agents. Keep that template, Kinetra's copy of this file and this file the same.
-->

## Decisions

Rows appended to `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| World v8 | A world of `flow` is version 8. It writes v7's lines, always with the `brain` line, the genes and the hand's flags. It adds:<ul><li>`kinds <movement> <ecology>`, only in v8; a v7 file still infers bodies from its version;</li><li>each creature's grains;</li><li>after the chronicle: `plants`, `ledger` (doubles as their bits), `budget`, `rests`, and per block a `b` line and seven grid lines with runs as `value*count`;</li><li>the plants' stream last.</li></ul>Not stored: the star and a second's weathering, which follow from the ticks, and the marks, which `set_marks()` sets before every update. A world of pieces is written as before | The 100-row open world after 10 minutes is 1.61 MB, of which the 282 blocks are 1.04 MB. That is under the 2.5 MB at which fixed-width hex would pay, and decimal stays readable |
| Refusals | A v8 file is refused unless its cells, food and bodies hold what its ledger says, the ledger balances, and the open world's blocks are its revealed squares. A stored world keeps its ecology. `--load-world`/`--open-world` refuse an explicit other `--ecology` either way | A damaged file would run on with books that never balance again |
| Ledger by level | The ledger adds `respired` and `died`, and per level (grazers, hunters) `intake`, `level_heat` and `level_returned`. Efficiency is a level's intake over the level below's intake, and none when that is zero | The panel and the observatory need the flows between compartments. They are counted where they are booked, and no rule changes |
| `ledger.jsonl` | Written only under flow, at each observation of the tribes. Only then does `run.json` name the ecology, and `observatory_format` stays 1. `tools/evo_observe` sums the lines into `flows.jsonl`, and `distill.py` measures both efficiencies | Pieces writes byte for byte as before; #644 runs its eight seeds with `experiments.py` |
| Flows panel | Bottom left, its foot 6 px above the highest line the statistics can draw in that world (2, 3 with a rift, 4 with tools, 7 settling). It hides in a window where it would reach into the top 48 px; 380 by 190 px.<ul><li>Boxes: LIGHT → PLANTS → GRAZERS → HUNTERS, with bands between them carrying their units.</li><li>Bands drop to the LITTER and HEAT bars, and the litter's decay runs to the heat.</li><li>Below: the soil's grains, and the efficiency as "1/N".</li><li>Band height is the square root of the flow over the minute's largest, 2 to 26 px.</li><li>It shows the last whole minute of world time.</li></ul> | Approved by the product owner as planned. Keeping above the highest possible line means the panel never covers one and does not jump; the top left is #628's toolbar. A linear scale would draw the catches as nothing. The font has no `%` |

## What and why

Closes #653

Step 3 of #653's plan (#684), and the last step: under `--ecology flow` the energy budget can now be seen, measured and stored. `--ecology pieces` stays bit for bit.

- **The window's flows panel.** It shows the last whole simulated minute.
  - Bands run from light taken to plants, from plants to grazers and from grazers to hunters, each as tall as the energy that passed.
  - Bands drop to the litter (what died) and the heat (what was burnt), and the litter's decay runs to the heat.
  - Below: the soil's grains, with what weathered and what was lost.
  - The trophic efficiency of each level, as one in so many.
  - `Application::minute_flows()` keeps the minute's flows.
- **`ledger.jsonl`.** The observatory writes it once a minute: the star, the stocks of energy and grains, the flows since the line before and each level's efficiency. `tools/evo_observe` sums it per seed (`flows.jsonl`), and `distill.py` gives `efficiency_grazers` and `efficiency_hunters` for #644.
- **World v8.** A flow world is stored and restored whole. That covers the blocks with their cells and `awake` flags, the ledger, the fruit budget, sleeps and wakes, the bodies' grains and the plants' stream. The refusal of `--save-world` and of the window's store under flow is lifted.
- **The `energy` shot** of the v0.3.0 video, with a slow check `kinetra_capture_release_energy`.

## Release video

- **Title card** Where the energy goes
- **Plain narration** A new panel follows the sunlight through the world. Each minute it shows how much light the plants took in, how much of that the grazers ate, and how much reached the hunters. It also shows what died and what was burnt as heat. Only about one part in two hundred of the light reaches the grazers, and less than one part in a hundred of that reaches the hunters.
- **Programmer narration** The world keeps an exact ledger of energy and grains. The window and the observatory read the flows between its compartments once a simulated minute, and a world of flow can now be stored whole and go on tick for tick.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j6`: 382 of 382.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 31 of 31.
- Tool tests:
  - `python3 -B -m unittest discover -s tools/evo_observe/tests`: 18 OK.
  - `tools/capture/tests`: 30 OK, 2 skipped without a program.
  - The slow `kinetra_capture_release_energy` passes with the release build.
- Static checks:
  - clang-format 23.1.5 `--dry-run --Werror` and `tidy_changed.py --base origin/main`: 15 runs clean.
  - Clang `-fsyntax-only -Wall -Wextra -Werror` on every changed `.cpp`.
  - `check_math.py`: nothing new; one allowlisted exception, the panel's band scale.
  - `check_docs.py` and `check_copies.py`: clean.
- **Pieces bit for bit.** Release builds of `main` (3cc370e) and of this branch ran seven worlds:
  - a meadow with Demo's hunters;
  - a maze;
  - a rift with tools;
  - patches;
  - a settling open world with hunters;
  - minds with bodies and reward;
  - `--open-world`.

  Each run did `--save-world` and `--observe`. Every stored world and every observatory file is identical; the census differs only in its output paths. Every fingerprint test passes, and the stored open world is byte for byte.
- **Stored flow worlds:**
  - a flow meadow with hunters, stored at 130 s (past the first weathered grain at 100 s);
  - the settling open world with hunters, stored at 130 s with squares asleep and awake;
  - a settling open world with a working kiln.

  Each goes on for 60 s (30 s for the kiln) tick for tick: the pulse of creatures, food and ledger every tick, and the whole stored text every second. Each stores the same bytes again. The kiln world has no marks before its first tick and the original's after it.

  `kinetra_evo_arguments:world` stores a flow world with the program and goes on byte for byte as one run of the whole time. It also refuses `--ecology pieces` for that file, and `ecology-load-world` refuses `--ecology flow` for the release's world.
- **v8 size**: 1,612,736 bytes for the release's world under flow after 600 s (seed 1, 282 blocks). The grids take 1.04 MB: `pl` 484 kB, `li` 349 kB, `so` 117 kB, `pg` 51 kB, `lg` 29 kB.
- **Seed-1 smoke** (`--graduates --habitat open --settle --hunters demo --ecology flow --seed 1 --seconds 600 --observe`):
  - over ten minutes the plants took 1.53 million units of light, the grazers 8,250 and the hunters 65;
  - efficiency: plants to grazers 0.54%, grazers to hunters 0.79%;
  - per daylit minute the grazers' share ranges from 0.17% to 1.2%; night minutes are null.
- **Deferred to #644**: trophic efficiency on eight seeds, flow against pieces, and the decision on the default.
- **Visible**: a graphics test of the panel. A capture of the `energy` shot (`footage.sh build-graphics OUT energy`, director build, 600 frames, 1920 by 1080) shows the hunter followed at 4x. At 542 s the panel reads MINUTE 9, DAY 3. Its bands carry units: light 430K, eaten 726, caught 0.6, efficiency 1/592 and 1/1164. The panel stands above the settling world's seven census lines and the chronicle line; the footage stays out of Git.

## Review notes

- Start with `world_state.cpp` (`put_plants`, `plants_of`, the checks at the end of `restored()`), then `Plants::state()` and the third constructor in `ecology.cpp`. Then `Application::turn_minute()` and `draw_flows()`.
- Departures from the plan:
  - The energy shot starts at 480 s, on a whole minute, and runs at 4x until the panel turns over at 540 s. The panel counts whole minutes, so a world loaded at 530 s would show nothing in the shot.
  - The `b` line of an enclosed world holds its box: after the rift's gate opens, the box can no longer be derived.

For the next worker:
- `test_worlds.h` now has `stored()`, `pulse()` and `restore_and_compare()`: a mid-life restore test is three lines. It includes `test_support.h`, so `kinetra_evo_presentation_tests` now links `kinetra_lab_testing`.
- The observatory observes 60 s after it opens, not on the world's whole minutes. The panel uses whole minutes of the world's time. They agree for a fresh world, not for a world loaded mid-minute.
- Per-minute grazer efficiency swings with day and night (null at night). Compare whole runs (`flows.jsonl`) or whole days (240 s), not single minutes.
- The math check counts `std::floor` and `std::sqrt` in the presentation too. Count days in whole ticks.
- A world of flow restored under other `FlowSettings` takes those rules, as every rule. Pass the same settings in a mid-life test.

Sessions: https://claude.ai/code/session_01X7aQDCX37FCjMo3NjotBb3

https://claude.ai/code/session_01X7aQDCX37FCjMo3NjotBb3

---
_Generated by [Claude Code](https://claude.ai/code)_
