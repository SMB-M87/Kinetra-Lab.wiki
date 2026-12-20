# feat(evo): the river map with two fords and a trail measurement (#1119)

*Pull request [SMB-M87/Kinetra-Lab#1121](https://github.com/SMB-M87/Kinetra-Lab/pull/1121), merged 2026-12-20 from `feat/1119-evo-river-map`.*

## Problem

Direction D ([#945](https://github.com/SMB-M87/Kinetra-Lab/issues/945), [redesign](https://github.com/SMB-M87/Kinetra-Lab/wiki/Evo-redesign)) needs a map with a river, two fords and stone on the far bank, and its THEN AND NOW picture claims that generation 12 walks to the ford more directly than generation 1. The design page names that claim as a risk: if the world does not make it, the picture lies. Today's Evo has no river, places stone anywhere in the meadow, and records no trails, so nothing can measure the claim yet.

The plan answered the open questions of #1119. Two of them went to the user's form, with the three sketches. Every other answer below is the worker's decision under [Evo's own rules](https://github.com/SMB-M87/Kinetra-Lab/wiki/Work-agent-guide#evos-own-rules), and goes to Evo's decisions page on the wiki after the merge.

### The sketches (for the form)

Drawn, not captured. Each shows the meadow at about minute six: the camp, the river at the right, stone only on the far bank, gray trails of generation 1 and gold trails of generation 12. All three are also on one [sketch page](https://claude.ai/artifact/2Pn3zMUkb6UvEpDt18U5MZ).

| | |
| --- | --- |
| **A: a straight river, a narrow and a wide ford** (recommended). Three bodies wide, at the right fifth of the meadow. The fords differ only in width and place: the narrow ford lies in line with the stone, and the wide one lies far below it, where a creature is likelier to stumble on it. The river is a wall with two gaps, as the maze's walls are, so there is no new movement rule. It matches the design page's ten-minute picture. | ![A](https://github.com/SMB-M87/Kinetra-Lab/raw/feat/1119-evo-river-map/docs/media/2026-12-19-evo-river-a.png) |
| **B: a slow ford and a dry one.** Five bodies wide. The shallows lie in line with the stone but slow a creature to half speed; the dry ridge far below is fast but long. This adds a wading rule, and the lesson is subtler: the slow straight way is still the shorter trip. | ![B](https://github.com/SMB-M87/Kinetra-Lab/raw/feat/1119-evo-river-map/docs/media/2026-12-19-evo-river-b.png) |
| **C: the river cuts off a corner.** A diagonal river from the top to the right edge leaves the far bank as a corner, with the stone deep in it. The narrow ford is on the straight line from the camp and the wide one at the far end. It has A's rules in a different shape, with a smaller far bank. | ![C](https://github.com/SMB-M87/Kinetra-Lab/raw/feat/1119-evo-river-map/docs/media/2026-12-19-evo-river-c.png) |

**The user's answers** (form, 2026-12-19 23:54 UTC):

1. The look: **A**, "rechte rivier, smal en breed" (a straight river, narrow and wide).
2. The THEN AND NOW drawing comes after the measurement ("Na de meting"), outside this pull request, in #1123.

## Decisions

Look A, chosen by the user on 2026-12-19 ([sketch page](https://claude.ai/artifact/2Pn3zMUkb6UvEpDt18U5MZ)). The table is the decisions as built; where the build differs from the plan, the last column says so.

| Decision | Choice | Why |
| --- | --- | --- |
| How the headless world holds a river | A fifth habitat, `--habitat river` (`Habitat::river`), on the 64 × 40 meadow. The river runs from x = 14 to x = 17 over the full height, as three wall boxes with two gaps: the narrow ford, 2 bodies wide, above (y = +9), and the wide ford, 5 bodies wide, below (y = −13). `labs/evo/include/evo/river.h` holds the geometry; `Habitat`'s list of schooled habitats (`habitats`) stays four, and `all_habitats` holds five | Walls and their sensing exist (maze, rift), so there is no new movement rule. The schools are stored per habitat, and the river map uses the meadow's school, so the stored schools stay as they are |
| Where stone lies | Stone grows only on the far bank, in a field in line with the narrow ford; wood only on the near bank. The world starts with the hearth's 3 stones beside the founder (built: beside the founder rather than at a fixed place, because the founder's camp is where FIRE needs them) | FIRE stays before the first night; HUT and every later craft need the river |
| What makes a creature cross | A camp's want of stone, as before, and ACROSS: a know-how bit (`across_know_how`, built as a bit beside the crafts rather than a `Craft` value, because no craft is carried by hand). A grazer that brings far-bank stone to a camp shows ACROSS there and learns it; the camp keeps the ford of its fastest trip; other grazers learn ACROSS at the fire, as they learn the crafts. One that knows ACROSS and wants stone walks to its camp's ford and on to the stone field | Brains do not change their path in a few generations; know-how at the fire is how Evo already passes things on |
| ACROSS on the ladder | The sixth rung after FIELD, its chip and its chronicle event (`crossed`), on the river map only; the other maps keep five rungs | The measurement needs it, and the design page's ladder has ACROSS after FIELD |
| How a trip is recorded | A trip starts when a grazer is born or leaves its camp with empty hands, and ends at its first stone picked up on the far bank (built: it starts at the camp or at birth, rather than at the edge of the camp's range, which is simpler and adds the walk out of the camp to every trip alike). It keeps generation, tribe, start and end tick, the length walked (`kinetra::distance` per tick), the shortest walk, the ford and whether the grazer knew ACROSS; the first 8 trips of each generation also keep a path of one point every half second, up to 240 points. `--observe` writes them to `trips.jsonl`. A saved river world stores each grazer's trip in progress (all but its path) and each camp's ford, so it goes on tick for tick (after the review); finished trips are not stored | Bounded memory; headless, so it measures without a window |
| How "more directly" is measured | Directness = the shortest walk through either ford (`kinetra::polyline_length` over 17 crossing points per ford) ÷ the length walked, at most 1. `tools/evo_observe/ford.py` compares per seed the earliest generation with at least 3 trips ("then") with the latest ("now") | No new mathematics; the sampled crossing points keep the shortest walk below the walked one (the largest directness measured is 0.993) |
| When the line has learned the ford | On at least 8 of 10 seeds, "now" is at least 1.5 times as direct as "then" and mostly narrow, beside the control `--no-across` | Without the control the claim is true by construction |
| Where camps lie | In a river world every camp lies on the near bank: `camp_fits` refuses a site across, and a trip starts only on the near bank (after the tester found camps founded across on seeds 1, 3 and 4, whose trips measured no ford) | The river is the obstacle for every camp, and every trip measures a ford |
| The launcher | A RIVER card on Evo's page, the first card of the second page, after MEADOW WITH CAMPS (built: not beside ONE LINE, because the menu's first page holds four cards and the test keeps ONE LINE, OPEN WORLD, SETTLERS and MEADOW WITH CAMPS there), with ONE LINE's founder and food | A map nobody can open is not seen |
| Drawing | The river in water colour, the fords as shallows with stepping stones (a narrow and a wide pattern), the far bank's floor, explain cards for the river and both fords, and the ACROSS chip. The THEN AND NOW trails wait for #1123 (the user, 2026-12-19) | The map has to be visible; the claim waits for its numbers |
| Engine | Nothing new | No mathematics in Lab |
| After the measurement | Keep the RIVER card and record the result below as a finding; tune nothing in this pull request | The issue asks for the measurement and the rule to tune; tuning is the next issue's work |

## Findings (for Evo's findings page)

Ten seeds, 600 s each, release build, at `13cf2f8` (camps and trip starts on the near bank): `observe_seeds.py --seeds 1-10 --seconds 600 -- --graduates --settle --one-founder --habitat river`, and the same with `--no-across`; then `ford.py` and `pace.py`.

| | With ACROSS | Control (`--no-across`) |
| --- | --- | --- |
| Learned the ford (rule above) | 0 of 10 seeds | 0 of 10 seeds |
| Trips per seed | 0 to 22, 128 in all | 0 to 16, 103 in all |
| Seeds with a "then" and a "now" | 7; on 3 of them two different generations: 0.81 → 0.71, 0.69 → 0.74, 0.84 → 0.59 | 5; on 1 two different generations: 0.84 → 0.53 |
| Trips by grazers who knew ACROSS | 103: directness 0.77, 15 s, 81% narrow | — |
| Trips by grazers who did not | 25: directness 0.65, 23 s, 68% narrow | 103: directness 0.58, 25 s, 50% narrow |
| Lines that died out | 3 of 10 (at 90, 272 and 480 s) | 1 of 10 (at 90 s) |
| FIRE before the first night | 9 of 10 | 9 of 10 |
| HUT within 600 s | 8 of 10 | 9 of 10 |

**Does a later generation find the ford more directly than generation 1? No.** Generation 1 never crosses: the hearth's stones light the fire, so the first trips come with the first hut, from generation 7 to 11. ACROSS then spreads at the fire within a generation or two, so the earliest generation with enough trips already knows the ford, and "then" and "now" are alike or the same generation.

**ACROSS does make the trip better, against the control:** directness 0.77 against 0.58, 15 s against 25 s to the stone, and 81% through the narrow ford against 50%. The picture that the data supports is therefore "with ACROSS against without", or a line's trips before its camp knows a ford against after, rather than generation 1 against a late generation. It costs lives: 3 lines die out against 1 in the control.

**The rules to tune, in order:**

1. Hunger before the way across. `attractor_near` asks `settle_target` before food, and `way_across` sits in `settle_target`, so a hungry grazer that knows ACROSS still walks to the far bank. Only a fed grazer should take the way across.
2. What "then" is: compare a line's trips before its camp knows a ford with those after (or ACROSS against the control), since the generation alone does not separate them.
3. The number of trips: stone is wanted only for huts and later crafts, so a line makes at most 22 trips in ten minutes and at most 5 per generation.

THEN AND NOW (#1123) waits until a line meets the rule above, or the rule is changed as in point 2.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The river's geometry and its shortest walk | `river_tests.cpp`: the fords' order and widths, the stone field in line with the narrow ford, shortest walks on one side and across | Targeted |
| The river blocks and the fords pass | `river_tests.cpp`: no creature inside a wall over 120 s (seed 3) | Targeted |
| Hearth stones, stone only on the far bank | `river_tests.cpp` | Targeted |
| ACROSS learned and the trips valid | `river_tests.cpp`: ACROSS by 300 s on seed 1, each trip ends across with directness at most 1; the control learns nothing | Targeted |
| ACROSS on the ladder | `river_tests.cpp`: the rung's tick is the `crossed` event's; `ladder_tests.cpp` counts the rungs per habitat | Targeted |
| A saved river world | `river_tests.cpp`: store and restore keep the camps' fords and the fingerprint; a world saved while a grazer brings stone back across goes on tick for tick | Targeted |
| The tester's cases | `river_tests.cpp`: a stored river world goes on tick for tick, the same seed walks the same trips, a kept path walks from the near bank to the stone (at most `trip_path_limit` points), a meadow too small refuses the river, the shortest walk through the wide ford and both ways, `trips.jsonl`'s lines; every camp on the near bank; `test_ford.py`: the factor's and the narrow share's boundaries, the median | Targeted |
| Every other world unchanged | The recorded fingerprints of meadow, maze, rift and open, and the stored schools | Full |
| The cards, the chips and the menu | `explain_tests.cpp` (every world has its cards, ACROSS only on the river), `menu_tests.cpp` (the RIVER card and its place), `kinetra_launcher:habitat-unknown` | Full |
| The river map draws and the RIVER card starts it | The graphics suite and the card's preview, looked at | Full |
| `ford.py` | `tools/evo_observe/tests/test_ford.py`, 6 cases | Targeted |
| Then against now | The ten-seed batch above | Batch |

## What and why

The river map of Evo's direction D: a straight river with a narrow and a wide ford, stone only on the far bank, ACROSS as know-how and as the ladder's sixth rung on this map, trips recorded per grazer and measured over ten seeds against a control, and a RIVER card in the launcher. The measurement says the line does not yet learn the ford in a way THEN AND NOW could show, and names the rule to tune first.

Closes #1119

## Verification

Risk level: Full (`verify_impact.py`).

- After the tester's fixes (`13cf2f8`): `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_evo_observe_seeds$)'` 555 of 555, `tidy_changed.py` clean, format, math and comments clean.
- `cmake --build --preset dev` (the targets `verify_impact.py` names) and `ctest --preset dev -R '<its regex>'`: 713 tests, then the 150 menu, explain and launcher tests after the fixes; all pass. `kinetra_verify_impact` passes.
- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics -R '<its regex>'`: 89 of 89 pass.
- `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `check_math.py --base origin/main` (nothing new), `make_cards.py --check` (163 cards), `clang-format --dry-run --Werror` over every file: all pass.
- `tools/tidy/tidy_changed.py --base origin/main`: clean on all 25 changed files (one finding in `wayfaring.cpp`, an optional dereferenced and wrapped again, fixed).
- `launcher/previews/evo-river.png`, captured with `kinetra_capture --stills`, looked at: the whole map, the founder's camp, the river at the right with the narrow ford above and the wide one below.

## Release video

The RIVER card: the map from the start, the founder's camp, a grazer crossing at a ford and coming back with stone, the ACROSS chip lighting.

## Review notes

- Evo's pages (findings, decisions, reference, the module page, the redesign) live on the wiki branch now; the writer adds the findings above, the decisions, `river.h`'s contracts, `ford.py`'s section on Tools-evo_observe and the RIVER card after the merge.
- The `crossed` event, and so the ACROSS rung and chip, also fires under `--no-across`: it says that a line crossed, not that a grazer learned. The writer says so in the ladder's contract.
- The writer carries the ten-seed table above into Evo's findings word for word.
- `cards.md`'s sentences must fit the line limit once compiled: `make_cards.py` does not wrap, and the format check reads `cards.h`.

### For the next worker

- No test reaches "the first 8 trips of each generation keep a path": a run makes at most 5 trips per generation (the tester's finding 3). Left without a hook; a test needs a smaller `trip_paths_per_generation` or trips built without a world.
- `ford.py` reads `trips.jsonl`; `--least` sets how many trips a generation needs to count.
- To tune rule 1, look at `World::attractor_near` (`world.cpp`) and `World::way_across` (`wayfaring.cpp`).
- The design page is `evo/Evo-redesign.md` on the wiki branch.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnvT22b5GXp9hdkXJm) · [tester](https://claude.ai/code/session_01PNJvEnmxnpPH7E5ViB75Xf) · [orchestrator](https://claude.ai/code/session_01PNJvEmn7gfXyRwTpiTqYzi)

Effort: 170.8k tokens written (≈ 263 pages) · 64.6M read · $19.87 at 2026-12 prices, 00:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnvT22b5GXp9hdkXJm","role":"worker","model":"opus","written":170788,"read":64605333,"usd":19.8699683,"at":"2026-12-20T00:50:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
