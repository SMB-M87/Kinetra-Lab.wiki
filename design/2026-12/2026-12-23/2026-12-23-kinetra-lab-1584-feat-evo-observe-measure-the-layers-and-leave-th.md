# feat(evo-observe): measure the layers, and leave them off (#632, step 3)

*Pull request [SMB-M87/Kinetra-Lab#1584](https://github.com/SMB-M87/Kinetra-Lab/pull/1584), merged 2026-12-23 from `feat/632-layers-measured`.*

## Problem

Step 3 of the plan in #1519. The ground (#1530) and the seasons (#1567) work, but only as options. Two questions decide what step 4 may do with them: **do tribes move when their ground wears out**, and does a layered world keep its families alive?

**Answer.** It is not shown that they move. The rule fixed beforehand says yes for three settings, but compared at equal numbers of grazers their families only roam a little wider around the same home. On worn ground more families die. **No setting meets the bar on both sets of eight seeds**, so the layers stay an option that is off, and step 4 should not switch them on.

**Measured again on step 2's final code** (`1200b0135`, merged here): every row below, for the large world and the open world. [What moved](#what-moved-with-step-2s-fixes) stands apart. The answer did not change.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Fixed before the first result | The measures, the seeds, the bar and the settings | Written down before the first run. What was added later is named as added |
| Length of a run | 2400 simulated seconds | Two whole years, so a season cannot tip a result |
| Main measure: *kept* | The share of the cells of 8 units a tribe uses in one minute that it uses again five minutes later, from minute 10 on. Next to it, the same after one minute | The plan's measure. A small family also misses cells by chance; the one-minute share shows how much |
| Second and third measure | Whether worn cells are left more than others, and whether a new camp stands on richer ground than the tribe's other camps | Both against `watch`, which counts the same wear without effect |
| The bar | From each start at most one family more dies out than in `watch`, and at most one fewer reaches its goal: a first field from MEADOW and RIVER, the river from MAZE and RIFT | The plan's bar with the game's own goals |
| A fair 32 against 8 | Feet and ash divided by 16, smoke by 4.3 | Smoke, feet and ash are an amount per cell, so a wide cell wears more land. A circle of 8 units touches 8.1 cells of 8 on average, or 2.2 cells of 32, which is 4.3 times the land |
| Default numbers | Unchanged | No other number is better: what spares the families also hides the ground (table below). A change would move three recorded worlds for nothing |
| Defaults of `on` and `--seasons` | Off, as they were | The bar is not met |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Do tribes move, do families live? | Seeds 1–8 against `watch`, a check on 9–16, and seeds 17–64 for how much is chance | By hand, below |
| `distill.py` reads `ground.jsonl` | Tests: dead tribes left out, seasons without a ground, a failed seed skipped, also when it stopped halfway through a line; nothing left of an earlier run in the same directory | `kinetra_evo_observe_seeds` |
| The sweep files run | All ten, on this branch with the plain program | By hand, below |

## What and why

Part of #632

- `tools/evo_observe/examples/layers/`: ten sweep files, two for the open world and two for each start of the large world: `watch` with the ground on and with the seasons on, and both together.
- `distill.py` reads `ground.jsonl` and adds four quantities: the soil under grazers and under camps, food refused by poor ground, and the season where the tribes live. Soil and season are means over the tribes' observations: each tribe counts equally, and stops counting when it dies out.
- A seed's earlier `*.jsonl` files are removed before it runs again, so a second run into the same `--output` reports nothing of the first.
- No C++ changes, so every recorded fingerprint stays, `native_layered_world` too.

### The bar: every setting tried

Died out and reached the goal, of 8 families, from meadow · maze · rift · river. `on` without seasons, unless it says otherwise. "Equal" is the fair scaling above. *Every place alike* gives the maze and the rift ordinary ground.

| Setting | Died, 1–8 | Goal, 1–8 | Bar | Died, 9–16 | Goal, 9–16 | Bar |
| --- | --- | --- | --- | --- | --- | --- |
| `watch` (control) | 1 · 0 · 0 · 2 | 7 · 8 · 8 · 5 | | 3 · 0 · 0 · 1 | 6 · 8 · 8 · 7 | |
| Cell 8, balance 1 (as shipped) | 4 · 1 · 1 · 4 | 4 · 8 · 7 · 5 | no | 4 · 2 · 2 · 3 | 5 · 7 · 6 · 7 | no |
| Cell 8, balance 2 | 1 · 1 · 0 · 4 | 4 · 7 · 7 · 6 | no | 3 · 0 · 0 · 1 | 4 · 6 · 7 · 6 | no |
| Cell 8, balance 4 | 4 · 1 · 0 · 2 | 5 · 8 · 8 · 4 | no | 2 · 3 · 0 · 2 | 5 · 4 · 7 · 5 | no |
| Cell 8, balance 8 | 4 · 0 · 0 · 1 | 5 · 8 · 7 · 6 | no | 1 · 1 · 0 · 4 | 5 · 6 · 6 · 5 | no |
| Cell 16, equal | 3 · 2 · 0 · 2 | 6 · 7 · 8 · 4 | no | 0 · 2 · 0 · 3 | 5 · 7 · 7 · 6 | no |
| Cell 32, equal | 4 · 2 · 0 · 2 | 4 · 7 · 8 · 6 | no | 1 · 3 · 0 · 2 | 4 · 4 · 6 · 6 | no |
| Cell 32, numbers as shipped | 2 · 3 · 2 · 2 | 4 · 6 · 5 · 7 | no | 3 · 3 · 5 · 2 | 5 · 5 · 3 · 6 | no |
| Seasons only | 0 · 0 · 0 · 1 | 5 · 7 · 8 · 7 | no | 1 · 0 · 1 · 2 | 7 · 6 · 8 · 6 | no |
| Both, cell 8, balance 1 | 6 · 2 · 0 · 4 | 4 · 5 · 7 · 4 | no | 5 · 2 · 1 · 2 | 6 · 6 · 7 · 5 | no |
| Both, cell 32, equal | 2 · 2 · 0 · 2 | 5 · 7 · 7 · 6 | no | 1 · 3 · 0 · 1 | 6 · 5 · 8 · 6 | no |
| *Added:* places only, no wear | 2 · 2 · 0 · 2 | 8 · 8 · 8 · 4 | no | 3 · 1 · 0 · 4 | 6 · 8 · 7 · 6 | no |
| *Added:* wear, every place alike | 5 · 1 · 1 · 2 | 5 · 7 · 7 · 5 | no | 3 · 0 · 2 · 5 | 4 · 6 · 6 · 5 | no |
| *Added:* balance 4, every place alike | 1 · 0 · 0 · 0 | 6 · 8 · 7 · 5 | **yes** | 1 · 0 · 0 · 3 | 5 · 7 · 8 · 6 | no |
| *Added:* cell 32 equal, every place alike | 1 · 0 · 0 · 3 | 6 · 8 · 8 · 5 | **yes** | 1 · 0 · 0 · 2 | 7 · 6 · 7 · 7 | no |
| *Added:* `on`, but hardly anything wears (a meal 1%, no feet, ash or smoke) and every place alike | 3 · 0 · 0 · 2 | 8 · 8 · 7 · 4 | no | 2 · 0 · 0 · 4 | 7 · 6 · 8 · 6 | no |

*Places only* also leaves a meal 1% of its wear, and no feet, ash or smoke.

The added rows came after the first look at seeds 1–8, to tell wear from the places' own richness. Two of them met the bar there; neither did at its one check.

### How much is chance: the bar cannot tell

Two sets of eight families, both drawn from the 64 `watch` runs, fail the bar against each other in **58%** of draws. The last row shows the same: a ground that does next to nothing fails twice. So "no" for one setting says little. Seeds 17–64 (192 families a setting) say more; between brackets, the 95% interval:

| Setting | Died out | More than `watch`, points | Living at the end, against `watch` | Kept, against `watch`, points | Soil under grazers (median) |
| --- | --- | --- | --- | --- | --- |
| `watch` | 13% | | | | |
| Cell 8, balance 1 | 33% | **+20** [+14, +28] | −5.9 [−7.7, −4.2] | −9.4 [−10.8, −7.9] | 0.88 |
| Both, cell 8, balance 1 | 34% | **+21** [+14, +28] | −5.3 [−7.1, −3.5] | −12.3 [−13.9, −10.6] | 0.87 |
| Cell 8, balance 2 | 25% | **+12** [+6, +18] | −4.4 [−6.0, −3.0] | −7.1 [−8.7, −5.6] | 0.96 |
| Cell 8, balance 4 | 22% | **+9** [+2, +16] | −2.7 [−4.6, −0.5] | −5.5 [−7.1, −3.9] | 0.99 |
| Places only, no wear | 21% | **+8** [+2, +16] | −1.0 [−2.9, +0.8] | −4.8 [−6.5, −3.2] | 1.00 |
| Balance 4, every place alike | 18% | +5 [−3, +11] | −1.2 [−3.0, +0.5] | −2.2 [−3.7, −0.5] | 0.99 |
| Cell 32, equal | 16% | +3 [−4, +10] | −1.5 [−3.3, +0.4] | −4.7 [−6.1, −3.4] | 0.99 |
| Cell 32 equal, every place alike | 15% | +2 [−4, +8] | −0.2 [−2.0, +1.6] | −1.3 [−2.7, +0.1] | 0.99 |
| Seasons only | 12% | −1 [−7, +5] | +1.5 [−0.4, +3.1] | −2.8 [−4.3, −1.2] | (counted only) |

- **What a family feels, kills.** The settings that wear the ground and still spare families leave it at 0.99, so there is nothing to feel or to see either.
- **The maze's own 0.6 kills without any wear:** 27% of its families died with places only, none of 48 in `watch`.
- **Seasons do no harm** in the large world, on their own.

### Do tribes move?

- **By the rule written beforehand** (fewer cells kept, p < 0.05 on both sets of eight seeds, and the five-minute share falling more than the one-minute share): yes for both layers together at the shipped numbers, for cell 8 with balance 8, and for wear with every place alike; no for the shipped ground alone, whose second sign turns on seeds 9–16, and for all others.
- **That rule is fragile.** Before step 2's fixes it said yes for balance 2 and no for balance 8. And the first round did not write down which test gave p. This round uses Wilcoxon's signed ranks over families paired by start and seed, chosen because it gives the first round's verdict for the row that did not move (wear, every place alike). A test that flips signs at random gives p = 0.09 there on seeds 9–16, so "no".
- **Compared at equal numbers of grazers, that is not moving** (added afterwards). At the shipped numbers families kept 3.1 points fewer of their cells after one minute, 2.4 after five and 3.6 after fifteen (seeds 1–64); with seasons too, 4.3, 4.1 and 4.9. A tribe that leaves would lose more and more cells the longer you wait. This is wider roaming around the same home; the rest of the fall in *kept* is that fewer grazers live. Minutes are compared within the same start, the same number of grazers, and about the same number (in steps of five) at the later minute.
- **Worn cells are left a little more:** 65% of the cells below 0.4 are used again after five minutes, against 84% in `watch`; other cells 45% against 49%. Part of that is only that fewer grazers live there: at equal numbers of grazers the second check finds 70% against 77%. They are still the busiest cells.
- **New camps do not seek richer ground:** the soil under a new camp is 0.04 poorer than under the tribe's standing camps, against 0.02 richer in `watch`.

### Per seed

Grazers living at 2400 s; – died out, \* goal not reached. The last column is *kept* in percent for seeds 1–8.

| Setting | Start | Seeds 1–8 | Seeds 9–16 | Kept, 1–8 |
| --- | --- | --- | --- | --- |
| `watch` | meadow | 11 18 14 22 –\* 29 19 31 | – 15 21 –\* 13 4 –\* 17 | 41 61 50 57 – 51 54 49 |
| `watch` | maze | 13 18 19 15 15 15 9 20 | 25 17 13 20 18 12 22 19 | 54 54 55 52 59 53 57 56 |
| `watch` | rift | 17 16 21 22 22 9 22 21 | 19 16 10 19 20 12 13 19 | 55 55 55 57 54 56 57 58 |
| `watch` | river | –\* 16 17 27 16\* – 25 17\* | 17 18 32 20 25 15 –\* 23 | – 53 47 55 50 35 46 49 |
| Cell 8, balance 1 | meadow | –\* 23 – 21 –\* – 15\* 16\* | 15\* –\* –\* – 12 – 31 11 | 4 41 41 50 – 43 40 39 |
| Cell 8, balance 1 | maze | 12 – 15 10 7 6 10 22 | 34 14 – 4 – 7\* 11 3 | 35 13 39 32 51 35 45 40 |
| Cell 8, balance 1 | rift | 28 12 18 17 23 –\* 12 11 | 16 –\* 29 14 18 –\* 18 15 | 51 49 54 55 54 – 50 52 |
| Cell 8, balance 1 | river | – – –\* 14\* 16 3 – 18\* | – 12 – 23 21 – 21\* 23 | – 36 – 44 47 42 31 45 |
| Cell 8, balance 4 | meadow | –\* – 15 21\* 21 30 –\* – | – 16 31 9\* 24 – 23\* 18\* | 6 47 47 48 55 55 – 21 |
| Cell 8, balance 4 | maze | – 19 8 15 11 10 10 10 | –\* –\* –\* 11 22 6\* 10 4 | 39 40 42 34 41 34 46 38 |
| Cell 8, balance 4 | rift | 20 12 24 14 18 8 21 15 | 22 24 19 15 19\* 16 19 17 | 55 56 50 56 55 54 55 58 |
| Cell 8, balance 4 | river | –\* 29 –\* 12\* 12 19\* 18 34 | –\* 26 52 –\* 39 14 24\* 29 | – 49 – 52 46 45 57 57 |
| Cell 32, equal | meadow | 19 20 –\* 24\* –\* – –\* 40 | –\* 17 25 26\* 1 14 14\* 30\* | 49 54 – 45 2 – – 48 |
| Cell 32, equal | maze | 10 –\* 18 – 14 14 16 3 | 4 12\* –\* 10 3 –\* 9 –\* | 35 – 40 26 35 35 31 43 |
| Cell 32, equal | rift | 17 20 16 10 19 21 12 14 | 20 22 23 18 15\* 15 27\* 19 | 56 51 59 52 55 53 55 58 |
| Cell 32, equal | river | 21 21 –\* 17 25 –\* 2 4 | –\* 31 19 22 21 16 10 –\* | 44 56 – 45 58 19 29 51 |
| Balance 4, places alike | meadow | – 20 22 16\* 18 16\* 41 15 | – 21\* 15 10 43 19\* 18\* 32 | – 53 48 45 53 52 45 48 |
| Balance 4, places alike | maze | 25 19 26 15 17 13 25 20 | 14 22\* 15 9 19 12 14 17 | 48 55 55 51 54 51 55 61 |
| Balance 4, places alike | rift | 18\* 14 10 19 15 8 10 23 | 17 19 15 18 15 19 21 23 | 56 53 53 54 59 56 58 60 |
| Balance 4, places alike | river | 11\* 29 16 23\* 35 10 23 18\* | –\* – 26 14 10 24 29 –\* | 42 45 49 51 49 48 52 40 |
| Cell 32 equal, places alike | meadow | 20 10 6 13\* 18\* – 48 20 | – 21 25 19 23 18 12\* 10 | 56 52 50 50 51 48 51 47 |
| Cell 32 equal, places alike | maze | 14 15 11 19 11 10 23 19 | 23 13\* 19 31 15 14\* 19 15 | 49 54 56 54 55 52 53 55 |
| Cell 32 equal, places alike | rift | 22 20 16 17 21 11 18 16 | 22 15\* 18 21 14 15 24 18 | 55 53 57 53 54 53 51 57 |
| Cell 32 equal, places alike | river | 18 14 –\* 17 –\* 8 18 –\* | 20 23 20 7 – 20 19 –\* | 50 48 – 51 – 33 46 – |
| Seasons only | meadow | 16\* 8 37 24 26\* 24\* 23 21 | 14 36 25 34 27 25 –\* 33 | 41 46 48 51 47 40 43 45 |
| Seasons only | maze | 25 26 25\* 17 20 26 16 25 | 21 19\* 28 19 16 26\* 25 25 | 53 56 74 53 52 54 54 56 |
| Seasons only | rift | 16 13 17 20 11 15 24 17 | 25 12 – 20 14 10 9 19 | 50 53 56 55 51 54 49 56 |
| Seasons only | river | 26 23 7 –\* 12 33 18 10 | –\* 17 19 – 23 38\* 12 29 | 44 44 49 – 54 60 55 48 |
| Both, cell 8, balance 1 | meadow | –\* –\* – –\* – 16\* – 20 | –\* 12 – – – – 14\* 17 | – – 56 34 34 47 – 40 |
| Both, cell 8, balance 1 | maze | 12 14 11 –\* 11\* 19 –\* 15 | 6 15 11 13 15 –\* 13 –\* | 33 23 43 – 55 35 – 34 |
| Both, cell 8, balance 1 | rift | 16 21 20 22 6 17 25 17\* | 25 10 17 22 13 5 –\* 26 | 47 50 45 53 50 51 51 50 |
| Both, cell 8, balance 1 | river | 16 –\* 18 22 –\* – –\* 17\* | 20 16 16 11 26 –\* 16\* –\* | 43 – 46 51 – 22 – 42 |

### Checked first

- **A field wears its cell** to 0.41 in `on` and to 0.02 in `watch`, where it goes on giving at full pace (the median of a family's observations of its fields, then the median over the families of seeds 1–64). Balance 2 leaves 0.70, balance 4 0.94. The first round gave 0.28, 0.01, 0.59 and 0.90; how it took them from the runs is lost, so the two rounds do not compare. By calculation, a field in full use goes to 0.15.
- **Smoke hardly plays a part:** a kiln worked in 0.6 of a run's 240 observations in `watch`, and in 0.1 with the ground on. The scaling to a wide cell matters for feet, not for smoke.

### Open world

Medians over seeds 1–8, two years:

| Open world | `watch` | Seasons, before step 2's fix (`cf3855bcc`) | Seasons, now | Ground | Both |
| --- | --- | --- | --- | --- | --- |
| Pieces the world is meant to give | 33,600 | 33,600 | 33,600 | 33,600 | 33,600 |
| Fell | 27,551 | 40,396 | 33,536 | 29,071 | 33,519 |
| Lost because 260 pieces already lay there | 6,209 | 59 | 83 | 4,642 | 5 |
| Refused by poor ground | | | | 53 | 82 |
| Mean season where the creatures are | 1.00 (1.03 had there been seasons) | 1.20 | 1.19 | | 1.18 |
| Living at the end (least to most) | 93 (74–123) | 163 | 137 (119–139) | 120 (99–131) | 124 (119–138) |

- **The surplus is gone.** The first round found that seasons gave the open world 1.2 times its yearly food. Step 2 now divides the season of a piece that falls round a creature by the creatures' mean season, and what falls and what is lost add up to the 33,600 again, within 0.5% in each seed with seasons alone, and within 0.6% with both layers.
- **More creatures still live with seasons:** 137 against 93. The world gives no more than it is meant to; it loses less. The likely reason: creatures that gather in summer eat what falls before the limit of 260 pieces refuses more. So about 6,000 more pieces reach the ground than in `watch`.
- **The price**, as step 2 says: where all creatures live in one place, that food has no winter.
- **The ground is hardly felt there:** the soil stays above 0.99 on average.

### What moved with step 2's fixes

| Runs | Against the first round (`cf3855bcc`) |
| --- | --- |
| `watch`; every row with all places alike; places only; cell 16; cell 32, equal | The same counts. Where the table per seed lists them, the same families |
| Ground on, cell 8, from maze and rift | The same families |
| Ground on, cell 8, from meadow and river | Moved: ash on the river bank now fades at the ordinary pace. As shipped, 4 families from the river die where 2 did (seeds 1–8), and 3 where 2 did (9–16) |
| Every row with seasons | Moved. Seasons alone: 1 family of 32 dies out where 6 did (1–8), 4 as before (9–16). Both layers: 12 as before (1–8), 10 where 12 did (9–16) |
| Open world with seasons | Moved, see above. Without seasons: the same medians |

A run is chaotic: a change of smoke in its fourth digit already gave other families in both runs I tried it on. So a moved count is mostly another draw, not a better or worse rule; over seeds 17–64 no difference in deaths moved by more than 2 points.

### How it was measured

- **From the repository alone:** the sweep files here, with the plain program, give deaths, numbers, soil and season for `watch`, the shipped ground, seasons and both, seeds 1–8.
- **Not from the repository:** *kept*, worn cells, new camps, fields and kilns, the open world's fallen and lost pieces, and every row with other numbers than the shipped ones. The program takes no numbers for the ground and does not write which cells a tribe uses.
- **So those runs used a local copy** of this branch that reads the numbers from the environment and writes, every ten seconds, each tribe's cells with their richness, its camps and the count of food. The first round's copy, scripts and raw runs are gone; this copy was made anew. Its patch and the scripts are in [the reply to the check](https://github.com/SMB-M87/Kinetra-Lab/pull/1584#issuecomment-7988229944), so the numbers can be made again.
- **Why the new copy can be trusted:** with the same options it wrote the same files as the plain program, byte for byte, in all 160 runs of the sweep files (1,120 files). It gives all 30 values of *kept* the first round listed for `watch`, and the same counts and families in every row that step 2 does not touch. Two numbers of the first round were not written down exactly, the wear in the last added row and smoke for the wide cell; they were found by matching such rows.
- **Not matched exactly:** *kept* against `watch` over seeds 17–64 comes out 0.1 to 0.2 lower in size than the first round's in the two rows that did not move. Worn cells, new camps and equal numbers of grazers were defined anew, as described above; the cut at 0.4 was chosen because it returns the first round's 84% and 49% for `watch`.

## Verification

Risk level: Targeted (`python3 tools/verify/verify_impact.py --base origin/integration/632-evo-layers`)

| Check | Result |
| --- | --- |
| `ctest --preset dev -R '^kinetra_evo_observe_seeds$'` | passed, 98 Python tests |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, with base `origin/integration/632-evo-layers` | passed |
| `experiments.py --jobs 2 … examples/layers/*.json` on `4d4bf026b` (step 2 and `main` b927107e), plain release build without a window | all 160 runs done; `run`, `tribes`, `camps`, `events`, `lineage`, `trips` and `ground` files equal the measuring copy's byte for byte |
| Clang's warnings, clang-tidy, clang-format, fingerprints | not run: no C++ changed |

## Review notes

- Check: Targeted, 157k tokens (Agent total), 4 findings, all in this description and all corrected; the first check had 6.
- 2,976 runs with the measuring copy, and the sweep's 160. Seeds 17–64 ran for the settings in the second table only; the other settings have 1–16.
- Intervals come from drawing seeds again within each start (1,000 times).
- The bar and the settings are those of the first round; none was added. New is that *both layers* also ran on seeds 17–64, as decided before the first new result.
- Older than this change and left alone: `summarize_seed` in `observe_seeds.py` still stops on a half-written line in `tribes.jsonl`.

### For the next worker

- **Advice to step 4: leave the layers off in every world.** The layer to see the ground by can still come, for a world started with `--ground on`.
- A bar of eight seeds cannot judge a layer. With 48 seeds from each start a difference in deaths is known to about 7 points; that takes a few minutes for each setting on four cores.
- Before the ground is tuned again, change what a family can do about it. Wearing ground takes food from families that do not leave; a creature senses food, not soil.
- The maze's richness of 0.6 costs lives by itself. Look at it apart from wear.
- To repeat *kept* from the repository, `ground.jsonl` needs each tribe's cells and the program needs a way to take the ground's numbers. Both are small; they are proposed as a follow-up, not built here.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnkXyEYamLZdRMuMwy) · [manager, second round](https://claude.ai/code/session_01PNJvEpVrEakekWoHiCSm1p) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 97.8k tokens written (≈ 151 pages) · 18.3M read · $10.10 at 2026-12 prices, 10:14 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpVrEakekWoHiCSm1p","role":"manager","written":97831,"read":18326670,"usd":10.09953586,"model":"opus","step_model":"opus","at":"2026-12-23T10:14:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
