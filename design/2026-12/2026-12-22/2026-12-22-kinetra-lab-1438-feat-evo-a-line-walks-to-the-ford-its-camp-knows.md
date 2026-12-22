# feat(evo): a line walks to the ford its camp knows

*Pull request [SMB-M87/Kinetra-Lab#1438](https://github.com/SMB-M87/Kinetra-Lab/pull/1438), merged 2026-12-22 from `feat/1138-trips-before-after`.*

## Problem

A line on the river map does not learn its ford ([#1138](https://github.com/SMB-M87/Kinetra-Lab/issues/1138)). The cause is the bar of #1139: a grazer who knows ACROSS set out only with the energy to have a child. `breed_and_die` runs every tick, so a fed grazer has that child first and drops to half the bar before it decides again. In seeds 1–75, **0 of 337** trips by a knower ever set out for the ford: ACROSS did nothing at all since #1139. The tests of #1139 did not see it, because they set the energy by hand.

The measurement hid it too. A trip starts at birth or at the last visit to the camp, so a knower's search for food counted as its way to the stone. And a line cannot be compared with itself: a seed has about two trips before its camp knows a ford, and only the lucky first crossers arrive, so those trips already look direct.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| When a knower sets out from its camp | At 0.8 of the energy a child costs its body, within the camp's radius | Below the breeding bar, so it can happen at all. In a camp that lies on another camp's way, 0.48 is enough, as anywhere on the way |
| When a knower on the way goes for the ford, and goes on | At 0.48, also when it comes by without having left at 0.8; on the far bank too | Most set-outs (81% of 610 in the tester's probe) start here, not at the camp. With 0.8 everywhere it would turn round after a few steps; only from the camp (a flag) gained less (+0.06 against +0.09 in the screening) |
| Where it may set out | Within the camp's radius of the way camp → ford → far bank | Going home first from everywhere gave the straightest trips (+0.12) but cost grazers (14 living instead of 18) and lines (21 to 31 of 75 died, the control's 16) |
| Which camp's ford | That of the camp whose way it is nearest to | The nearest camp changes on the way: a grazer forgot its ford when it passed a camp that knows none, or another one (found by the tester) |
| In a ford | It crosses by the ford it is in | It was steered across the water to its camp's ford (found by the reviewer) |
| What counts as setting out | The ford is the grazer's goal; a stone across keeps it going, other work or food is a turn-back. The last set-out counts | The record comes from the goal the grazer really has, not from a second copy of the conditions (found by the reviewer) |
| Lazy grazers | They turn back earlier: work asks for 1 − diligence of the breeding energy first, as all work in Evo does | Unchanged; for 349 of 1307 knowers that bar is above 0.48 |
| What to compare | The line's trips after its camp's first crossing with the control's, per seed, with a sign test | Before and after within one line compares lucky first crossers with everyone |
| Saved worlds | `set_out` and `turns` are not stored, like the path; a trip under way in a restored world gets no set-out record | They only feed `trips.jsonl`; the save format stays |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Knowers really set out | A world that runs by itself, no energy set by hand, has knowers that set out; without ACROSS none does | dev |
| The two bars | Leaves camp at 0.81, not at 0.79; keeps going at 0.49, not at 0.47; grows with the body's mass; the far bank at 0.5, not 0.45 | dev |
| Food still comes first | A hungry knower decides as a grazer who knows nothing; one away from the way is not drawn to the ford | dev |
| It keeps to one ford | Past a nearer camp that knows none (tester), and past one that knows the other ford | dev |
| A restored world tells no wrong set-out | Its record is the stored world's or none (tester) | dev |
| A grazer in the other ford crosses there | Its goal is the far end of the ford it is in | dev |
| The record follows the goal | A new set-out has the ford as its goal; going for a stone across is no turn-back, going for food there is one. Both fail without the fix | dev |
| `ford.py` tells before from after | `CampTests`, `CampGainTests` in `test_ford.py` | Python |

With both bars back at #1139's level, the three key tests fail.

## What and why

Closes #1138

A grazer who knows its camp's ford now leaves the camp for it before it is full enough to have a child, and keeps going unless it gets hungry. `ford.py` reports the trips before and after the camp knows a ford, where on the walk a grazer set out, how often it turned back, and with `--control` the gain per seed.

**Finding.** A line now walks better than the control once its camp knows a ford. River map, 600 s, one founder, on 150 seeds that played no part in choosing the rule (451–600):

| Trips after the camp knows a ford | Control (`--no-across`) | This change |
| --- | --- | --- |
| Trips, all | 905 | 1264 |
| Directness (shortest way ÷ walked) | 0.61 | 0.70 |
| Seconds to the stone | 21 | 17 |
| Through the narrow ford | 50% | 50% |
| Set out for the ford | – | 446 of 944, 0.87 direct from the last time they did |
| Turned back on the way | – | 456 times, in 293 trips |
| Seeds better than the control | – | 56 of 84, p = 0.0015, median gain +0.08 |
| Lines that died | 37 of 150 | 38 of 150 |
| Mean living | 16.5 | 16.0 |

Seeds 1–150, on which the rule was screened: +0.10, 66 of 91 seeds; 35 lines died against the control's 28, which the other seeds do not repeat. The rule before this change gained nothing there (0.00, 31 of 74 seeds).

The ten seeds of the issue, 1–10:

| | Control | Before | This change |
| --- | --- | --- | --- |
| Trips | 103 | 107 | 120 |
| Directness after | 0.55 | 0.59 | 0.68 |
| Seconds | 24 | 24 | 16 |
| Narrow ford | 45% | 55% | 57% |
| Set out | – | 0 | 41 |
| Lines that died | 1 | 1 | 1 |
| Mean living | 18.5 | 26.9 | 22.5 |
| Learned by generation (`ford.py`'s ×1.5 rule) | 0 of 10 | 0 of 10 | 0 of 10 |

**The large world** (`--habitat regions --start river`, seeds 1–150, 600 s) points the same way: trips rise from 838 to 1391 (control 850), the gain per seed after the camp knows a ford from 0.00 (19 of 41 pairs) to +0.08 (49 of 73, p = 0.002), and 19 lines die against 17 before and 16 in the control. Of #1205's four rules 2 are met instead of 1 (now's directness is 0.74, where it asks for 0.70). THEN AND NOW is still not drawn: 53 of 150 seeds have enough trips for a picture, where it asks for 75, and the gain by generation is not shown.

**What this does not show, and the next rule.** Learning by generation still stands at 0 of the ten seeds. The measurement points to #1119's rule 3, **the number of trips per generation**: only 96 of 834 generations have three trips or more, so just 21 of the 150 seeds can be compared at all (3 in the control), and the same shortage keeps #1205's picture from being drawn. The next rule is therefore one that makes more grazers of a generation walk to the stone; it is filed as #1449.

A second candidate comes after it: half the trips still take the wide ford and are less direct (0.64 against 0.78). A camp does keep the ford of its fastest trip, but its knowers walk only to the ford it knows, so the other one is seldom tried.

## Release video

- **Title card** They know the way
- **Plain narration** Once somebody finds a way across the river, the others at the camp learn it. Now they also use it: they leave the camp and walk straight to the crossing.
- **Programmer narration** The rule asked for exactly the energy at which a grazer has a child, and having a child comes first every tick. So nobody ever set out: 0 of 337 trips. A bar just below it fixed that. Film a seed of the river map with one founder after the first crossing, following one grazer from the camp to the stone.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

| Check | Result | Note |
| --- | --- | --- |
| `cmake --build --preset dev` on Evo's eight targets | passed | no warnings |
| `ctest --preset dev -R '(^kinetra_evo\|^kinetra_bench_standard:evo)\|(^kinetra_evo_observe_seeds$)'` | passed | 874 of 874 |
| `ctest --preset graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo'` | passed | 75 of 75, offscreen |
| `unittest discover -s tools/evo_observe/tests` | passed | |
| `tidy_changed.py`, `clang-format --dry-run --Werror` | passed | |
| `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py` | passed | no copy left |
| The three key tests with #1139's bar | fail, as they should | |

## Review notes

- After the tester and the reviewer: their findings are fixed and stand in the tables above. `trips.jsonl` holds finished trips only, so give-ups of a grazer that never reached the stone are not counted.
- The seeds 451–600 were run again after the reviewer's fixes; no choice between rules was made on them.
- The simulation changes on the river and in the large world only where a grazer knows ACROSS. The control's lineage is byte-identical before and after (seeds 1, 5 and 9).
- Look at `World::camp_whose_way`, `World::sets_out` and the order of the branches in `World::way_across`.

### For the next worker

- When a record says what an agent did, take it from the goal it had, not from a second copy of the conditions.
- Test a rule about energy in a world that runs by itself: a hand-set energy can be one no grazer ever has when it decides.
- Ten seeds do not separate these rules. Choose on one set of seeds and confirm on 150 others; `ford.py --control` prints the paired test.

Sessions: [worker](https://claude.ai/code/session_01PNJvEo38MX1e8M7fJJr45X) · [tester](https://claude.ai/code/session_01PNJvEmc4hiEmnuiFp2EGEz) · [reviewer](https://claude.ai/code/session_01PNJvEpv9iZJPnFXg3nxoL1) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: 323.4k tokens written (≈ 498 pages) · 58.2M read · $29.18 at 2026-12 prices, 21:17 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo38MX1e8M7fJJr45X","role":"manager","written":323437,"read":58184284,"usd":29.18,"at":"2026-12-22T21:17:10Z"} -->

https://claude.ai/code/session_01PNJvEo38MX1e8M7fJJr45X

---
_Generated by [Claude Code](https://claude.ai/code)_
