# feat(evo): one large world with the meadow, the maze, the rift and the river (#1204, part 2)

*Pull request [SMB-M87/Kinetra-Lab#1345](https://github.com/SMB-M87/Kinetra-Lab/pull/1345), merged 2026-12-22 from `feat/1204-evo-regions`.*

## Problem

Evo has five small worlds that each show one thing. The user wants one large world that holds them all (#1204): a line starts in the meadow and finds the maze, the rift and the river as it spreads. The plan is in [#1204](https://github.com/SMB-M87/Kinetra-Lab/issues/1204#issuecomment-7934049037), in three parts. This pull request is **part 2 of 3**, with part 1's measurements in it. The launcher does not offer the world yet; that is part 3.

## Decisions

From the plan: a new `Habitat::regions` beside the old ones, places that lie the same on every seed, tiles that list the walls near them, a gate that is state of the world, stone only across the river, and snapshot version 11 for this habitat only.

Decided while building:

| Decision | Choice | Why |
| --- | --- | --- |
| Where the river lies | 8 units east of today's river map, not 32 | At 32 no seed of 50 built a HUT from the meadow within 600 s; see *Pace* |
| A failed try at a craft | Keeps its stones, in the large world only. The wood is used up, the chance stays 15% | 34 of 45 runs without a hut had stone but never found BUILDING |
| The maze | 32 units further west, x -96 to 0 | The river has no end and would run through it |
| Until the first fire | Food grows in the start box, wood there scaled by 0.7; after it, both grow round a home with a grazer near (food 0.7 of the time, wood always). A night hunter in a home does not count | As planned, the line spread and split its three hearth stones: FIRE on 22 of 50 |
| Camps | Only near a home; before the first fire no second camp of a tribe while one of its own lacks its stones | The same |
| Smell and stone walls | In the large world a creature smells no food, wood, stone or prey behind a stone wall; water does not block it. The same holds for a place it knows: its camp, fire, hut, field, mine, cart or ford draws it only while no stone wall lies between. Stored worlds of this habitat are now layout 4 | From the maze, founders stood pinned against a wall until they starved; see *The maze start* |
| Explored ground | A mark on the tile, set where a creature or camp is near. It is not stored, so no fingerprint and no old world changes | Placing food, wood and stone, and looking around, also made tiles, and the map showed those as explored |
| A stored open world | Every square it stores counts as explored | The file does not say who found a square |
| The ground by night | Darker in every endless world with a night, so also in an old stored open world | Announced in the plan; the floor of the rift dims with it |
| Drawing | A circle outside the view is not drawn, and a detail less than one pixel wide is left out, except the spark that says a creature knows fire and the stones of a hearth. The pixel is the page's: up to 3 real ones on a phone of density 3, because Kinetra does not tell Lab the drawable scale. A creature of size 1 loses its eye under about 3.6 pixels a unit; OPEN WORLD opens at about 5.3 | The profile: three quarters of a late frame went to circles, most of them outside the view |
| Starting the page in the large world | `--start meadow\|maze\|rift\|river` and `--after SECONDS` of the program `kinetra`, so also of the page's link | The measurement needs it; no button or card |

### Pace: 61%, and one combination that was left out

HUT within 600 s from the meadow. [All tables](https://github.com/SMB-M87/Kinetra-Lab/issues/1204#issuecomment-7937276870).

| Offset | Meadow, HUT | River start, HUT |
| --- | --- | --- |
| 32, as planned (seeds 1 to 50) | 0 of 50 | 38 of 50 |
| 0, nearer only (seeds 51 to 150) | 60 of 100 | the same place |
| 16, stones kept (seeds 1 to 150) | 65 of 150 | 110 of 150 |
| **8, stones kept (seeds 1 to 150), this pull request** | **92 of 150 (61%)** | **113 of 150 (75%)** |
| 0, stones kept (seeds 1 to 150), run only after the review | **114 of 150 (76%)** | the same place |

The mark was 70% from the meadow. **Offset 0 with kept stones passes it**; an earlier text here said that no combination does, without having run this one. It was left out because the RIVER start would then be the same place as the meadow start, so the card RIVER would show nothing of its own. The river stays at 8 here; see the first question for the user. ONE LINE of today builds a hut on 46 of 50 seeds, so the large world is slower to its first hut.

### The maze start

The tester found that a line that starts in the maze died out early on 6 of 100 seeds. **One cause for all of them**, and for the three more that this measurement counts: the grazer walks straight at the nearest food or wood it smells, also when a wall stands between, and stays pinned against that wall until it starves or its life ends. No founder and no food was placed badly. Today's maze habitat has the same fault: 8 of 100 lines die out there within 80 s. It keeps it, because the old habitats do not change.

Settings of `regions_settings`: before the first fix, after it (b338f71e), and on this head, where a known place behind a wall no longer draws a creature either:

| Start | Died out within 80 s, seeds 1 to 100 | Died out within 600 s, seeds 1 to 150 | FIRE before 240 s, seeds 1 to 150 | HUT within 600 s, seeds 1 to 150 |
| --- | --- | --- | --- | --- |
| Maze | 6 → 0 → **0** | 38 → 4 → **0** | 59 → 61 → **64** | 0 → 0 → 0 |
| Meadow | 0 → 0 → 0 | 4 → 4 → 4 | 114 → 114 → 114 | 92 → 92 → 92 |
| River | 3 → 3 → 3 | 17 → 17 → 17 | 113 → 113 → 113 | 114 → 114 → 113 |
| Rift | 0 → 0 → 0 | not measured → 2 → 2 | not measured → 114 → 114 | not measured → 0 → 0 |

- The rule for known places was kept because the maze gains and no other start loses a fire; the river's one hut less comes from the rule that a hunter does not make a home lived in.
- **FIRE from the maze stays far below the other starts** (43% against 75 to 76%). A grazer now wanders instead of standing against the wall, but it does not know the way round.
- The three lines that die out at the river (17, 70, 79): 79 was followed, and is pinned at the water by food on the other bank. The river keeps today's rules, so it stays.
- Tried and not taken: walking round the wall's corner instead of ignoring what lies behind it. From the maze that gives FIRE on 103 of 150, but it needs a search for a path in every decision.

### Frame time

`tools/web/frame_time.mjs`, 390 by 844 with touch, processor slowed 4 times, the page's own frame callback, 10 s, three runs: the middle run, with the lowest and the highest. From [CI's web job on b338f71e](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51016832655). **A slowed processor is not a phone, and CI's machine is faster than the one used before.** This head draws a few details more than b338f71e and is not measured again.

| World | Median, ms | 95th percentile, ms | Longest, ms | Frames a second | 95th against RIVER | Marks |
| --- | --- | --- | --- | --- | --- | --- |
| ONE LINE | 1.3 (1.2 to 1.3) | 4.8 (4.4 to 7.0) | 12.5 (10.8 to 12.8) | 60 | 0.79 | pass |
| RIVER | 1.4 (1.3 to 1.4) | 6.1 (5.5 to 6.9) | 13.4 (12.5 to 15.4) | 60 | 1.00 | pass |
| RIVER, late | 2.0 (1.6 to 2.2) | 7.8 (7.4 to 8.7) | 16.0 (15.8 to 19.4) | 60 | 1.28 | pass |
| OPEN WORLD | 7.0 (6.5 to 7.0) | 11.2 (10.8 to 11.3) | 17.5 (17.3 to 17.9) | 60 | 1.84 | between |
| Large world | 1.3 (1.3 to 1.3) | 5.8 (5.6 to 7.1) | 12.5 (11.5 to 12.6) | 60 | 0.95 | pass |
| Large world, late | 1.7 (1.5 to 1.8) | 7.2 (7.1 to 7.5) | 12.4 (12.1 to 15.5) | 60 | 1.18 | pass |
| Large world, late, zoomed out | 7.4 (7.1 to 8.0) | 11.9 (11.5 to 13.0) | 16.2 (15.7 to 18.1) | 60 | 1.95 | between |
| Large world, maze, late | 1.1 (1.1 to 1.3) | 3.4 (3.4 to 3.4) | 8.6 (7.8 to 8.9) | 60 | 0.56 | pass |

Against the plan's marks (95th percentile 8 ms or less passes, more than 12 ms fails; median 5 and 8; at most 1.5 times RIVER's):

- **At its start, late on the meadow and late in the maze the large world passes in this run, but without much certainty.** [An earlier run of the same job](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51002497873), on a0ee59f4, gave 1.49 times RIVER at the start, 2.10 late and 3.06 zoomed out. On the slower development machine, on a head before the maze fix, it was 1.11, 1.91 and 5.00, with 10.3 ms late and 27.0 ms zoomed out.
- **Zoomed out late it misses the mark** of 1.5 times RIVER in every run, and lies between pass and fail in milliseconds here. OPEN WORLD misses it too; it leaves the launcher in part 3.

On the development machine, before this pull request's change to the drawing, one short run of 4 s each gave a median and 95th percentile of 7.8 and 11.5 ms for ONE LINE, 9.2 and 12.3 for RIVER, 85.6 and 95.8 for OPEN WORLD, and 47.6 and 58.0 for the large world late: today's own worlds stood at the edge or past it.

The profile names the cause: not the world's rules (2 to 6% of a frame) but `Renderer::circle` in Kinetra, which draws every circle with at least 24 segments, also a dot of two pixels. Tried locally and not committed, a minimum of 8 gave, in two runs of 6 s, 5.8 and 7.6 ms for the large world late (the 95th percentile passes, the median stays just above 5 ms), 8.8 to 9.0 and 10.8 to 11.7 zoomed out, and 8.6 to 8.9 and 11.5 to 12.1 for OPEN WORLD. That is a change in Kinetra: SMB-M87/Kinetra#730. The mark that is missed zoomed out waits on it.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Only ground a creature has been near is explored | Tick by tick in the large and the open world, with food falling and the view far away; failed before the fix | dev |
| The map shows exactly the explored tiles | Every tile the open world holds, against the map's areas | dev |
| A body half outside the view is drawn | Pixels at three edges of the window | graphics |
| `--start` and `--after` start the world the program measures | Equal fingerprint after 120 ticks; five refusals | graphics, dev |
| Walls, water, fords and the gate hold; nothing starts in them | The smallest and largest body at top speed against every wall; four starts | dev |
| A known place behind a wall draws nobody | Eight goals, each with and without a wall between; failed with the rule off | dev |
| A hunter smells no prey behind a wall; water hides nothing | A creature and a target on both sides of a wall and of the water | dev |
| No hut before stone came across, and one after | From the river start, seeds 3 and 59 | dev |
| Only the own tribe's camp waits for stones; food grows only where a grazer lives | Two tribes; a hunter alone in a home | dev |
| The spark and the hearth stones at every zoom, the eye on a phone's view | Pixels at 2, 3 and 5.3 pixels a unit | graphics |
| Old habitats stay the same | 31 stored worlds, sha256 and byte for byte | by hand |

## What and why

Part of #1204 (part 2 of 3)

- `kinetra_evo --habitat regions [--start meadow|maze|rift|river]` runs the large world: its terrain, river, rift, camps, night and stored form.
- The window draws its water, fords, walls, rift, gate and night; the overlays follow the view.
- The map marks only ground a creature has been near, in the open world too.
- Every world of Evo draws faster.
- CI's `web` job prints a table of frame times in its summary. It gates nothing.

### What differs from the plan

- The river's place, the kept stones, the maze's place and the rules for food, wood and camps above.
- **The marks were changed after the first runs**, because the river start itself, the control, built a hut on only 49% of seeds 51 to 150. FIRE before the first night: the plan asked 9 of 10 seeds, the new mark was 75% of 150. HUT within 600 s: first 35 of 50 seeds, then 70% of 150 from the meadow and 87 of 150 from the river.
- **Marks that are missed**, meadow start on this head:

  | Mark | Asked | Seeds 1 to 10 | Seeds 1 to 150 |
  | --- | --- | --- | --- |
  | FIRE before 240 s | 9 of 10 | 8 | 114 (76%) |
  | 8 to 20 living at 240 s | 6 of 10 | 3 | 81 (54%): 36 have fewer, 33 more, middle 13 |
  | HUT within 600 s (new mark) | 70% | 7 | 92 (61%) |
  | Frame time, late and zoomed out | 1.5 times RIVER | | 1.95 times, see *Frame time* |

- Marks that are met: the family is 46 units from its start within 600 s on 147 of 150 seeds (asked 8 of 10); the river is reached within 600 s on 10 of 10 seeds, 137 of 150 (asked 8 of 10); from the river start, a hut on 7 of the first 10 seeds (asked 7) and 56 trips together (asked 50). On no seed from any start was there a hut before a grazer had carried stone on the far bank. From the meadow the maze is reached within 600 s on 22 of 150 seeds and the rift on 12.
- How far the farthest living grazer is from the start (middle seed, with the 10th and the 90th percentile):

  | World | 120 s | 240 s | 600 s | 8 to 20 living at 240 s |
  | --- | --- | --- | --- | --- |
  | Meadow | 35 (28 to 54) | 33 (21 to 57) | 45 (26 to 73) | 81 of 150 |
  | Maze | 37 (31 to 50) | 34 (29 to 52) | 43 (29 to 69) | 79 of 150 |
  | Rift | 35 (31 to 48) | 33 (26 to 55) | 54 (31 to 79) | 79 of 150 |
  | River | 35 (27 to 52) | 35 (22 to 60) | 44 (27 to 70) | 83 of 150 |
  | Open ground, without places (the plan's part 1) | 60 (48 to 78) | 76 (48 to 108) | 113 (79 to 151) | 99 of 150 |

- Pace on open ground, measured only now: FIRE before 240 s on 119 of 150 seeds, HUT within 600 s on 6.
- Wood can lie about 75 units from a grazer, not 64.
- `--ecology flow`, `--tournament` and `--hold-school` are refused in this habitat, `--start` is refused with a stored world, and the habitat is no scenario of the bench.
- The start place gives no `reached` event: it is not reached.
- Not measured: the frame time on a real phone, and the frame time of this head.
- The frame time is measured on eight worlds instead of four: also late in a life, zoomed out and in the maze. CI measures 10 s per run instead of 20, to keep the step short.
- Of the plan's steps for a slow frame only the first was taken. The others would take creatures or places away, while the cause is how a circle is drawn.

## Release video

- **Title card** ONE LARGE WORLD
- **Plain narration** One family, one endless land. They find a river, and carry stone back over the ford for their first hut.
- **Programmer narration** `kinetra_evo --graduates --settle --one-founder --habitat regions --seed 3`: fire at 27 s, across the river at 263 s, a hut at 287 s. The places lie the same on every seed; each tile stays a pure function of seed and cell.

## Verification

Risk level: Full (`verify_impact.py`).

On aeab31a2, which holds `origin/main` at 41caa059 and Kinetra at e5a28db9; Linux, four cores. The last commit changes one graphics test only; the `dev` selections ran on the commit before it.

- **CI on b338f71e** ([run](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51016832655)) is green: `linux` (1931 and 2885 tests), both Windows builds (2853 tests each), clang-tidy and `web`. The commits after it, the merge of `main` among them, are checked only here and by the light gate, until the train goes into `main`.
- `ctest --preset dev -j3`, the selection of `verify_impact.py --base origin/integration/evo-1198`: 936 of 936 pass. The rest of the wider selection that it named for the merge: 945 tests; one suite was not built at first, and its 95 tests passed after its build.
- `xvfb-run -a ctest --preset graphics -j1 -L graphics`, the same wider selection: 259 of 259 pass. A first run failed one test, which read a far body's color at the spot where its eye is drawn again; the test now reads beside the eye.
- `web` preset with Emscripten 7.0.3: builds; `web_smoke.mjs --site`, `web_store.mjs`, `kinetra_dotio_agent_check.js` and `kinetra_evo_world_check.js` pass (with Playwright 1.63 instead of CI's 1.55).
- **Same seed twice, and store and go on:** seed 3, each of the four starts: two runs of 36,000 ticks store the same bytes, and a world stored at 7,200 ticks and loaded is equal at 14,400.
- The two values recorded in `world_check.cpp` did not move, natively and in the web build.
- Old habitats: 34 runs (the five habitats on seeds 1 to 3, with camps and a night and without, and one each with tools, energy flows, `--open-world` and a night in the maze) store byte for byte what the program before the review's fixes stores. The 15 stored worlds of the hand-over were compared on b338f71e.
- Each new test of a rule fails with its rule switched off: known places, a hunter's smell, water, the own tribe, a hunter in a home, the spark, the hearth stones and the eye.
- **The tester's six seeds** of the maze: 7, 37, 38, 67, 72 and 88 all live 100 s and have a child; 72 is now in the test too, with fire at 89 s and 11 living at 240 s.
- `tidy_changed.py --base origin/main`: 26 runs, clean. `check_math.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `check_logic_io.py`, `make_cards.py --check`, clang-format: clean. `clang++ -fsyntax-only` with `-Wshadow -Wconversion -Wsign-conversion -Werror`: clean on the files changed since b338f71e, except `launcher/tests/menu_tests.cpp`, which needs a definition from its build and is covered by clang-tidy.
- Not run: Kinetra's own suites, the Windows builds of this head, the frame times of this head, a real phone.


## Review notes

A large world that is stored and loaded again shows only the ground near its creatures as explored: the mark is not stored, as today for this habitat. Storing it would change this world's fingerprint, so it is left for a decision.

Left as they are:

- `--start` and `--after` apply again each time the card is opened, and `--after 3600` runs 216,000 ticks before the first frame: both are for measuring, not for a player.
- `frame_time.mjs` writes its table only at the end, so a page that fails leaves the summary empty; and it measures at density 1, where near circles have fewer segments than on a phone.

### For the user's review

- Is the river at the right distance from the meadow? 8 units nearer gives a hut in time on 76% of the seeds instead of 61%, but then the RIVER card starts at the same place as the meadow.
- In the large world a failed try at a hut does not use up the stones. May that hold in every world?
- ONE LINE builds its first hut in 600 s on 46 of 50 seeds, the large world on 61%. Is that too slow for the card that will replace it?
- The places lie the same on every seed. Should they move with the seed?
- Stone lies only across the river, so there is no hut without a trip. Is that right?
- A family may not settle across the river. Should it?
- What does FRAME TIMES show on your phone?

### For the next worker

- Part 3: the launcher's cards. `start_evo` in `launcher/src/applications.cpp` already builds the large world from `Options::evo_start`; the cards ONE LINE, MAZE, RIFT and RIVER can use the same path. `--start` can go when `--habitat maze` and the others mean the large world.
- Part 3 also needs the four pictures, the names on the map, the tap that jumps to a place, `open-world` and `ada-s-line` starting in the meadow, and the worlds in `frame_time.mjs` renamed.
- `OpenTile::explored` says what the map may show. `World::reached(Region)` says which place to fill in.
- Frame time: a smaller minimum of segments in Kinetra's `Renderer::circle` (`src/runtime/renderer.cpp`, now 24) brings the large world late to 7.6 ms at the 95th percentile, inside that mark, and to 5.8 ms at the median, just above its 5 ms. It changes the drawing of every lab, so it has its own issue, SMB-M87/Kinetra#730, and needs a look at the pictures. The check that skips a circle outside the view (`in_view` in Evo's `presentation.cpp`) can move there with it.
- The web build needs SDL2's source: where its download is refused, clone the tag `release-2.32.10` and set `EMCC_LOCAL_PORTS=sdl2=<folder>`.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnwo93jaLBqdUq1xR3) · [tester](https://claude.ai/code/session_01PNJvEmZB4jt9V4ntbefwTM) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2), [its successor](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
