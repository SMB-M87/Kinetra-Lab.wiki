# feat(evo): huts, fields and carts: a ladder of crafts after fire

*Pull request [SMB-M87/Kinetra-Lab#563](https://github.com/SMB-M87/Kinetra-Lab/pull/563), merged 2026-12-05 from `ccr-6821ee78-sc1qfp`.*

## Problem

On 2026-12-05 the user asked for an Evo world whose creatures **build** (structures, vehicles, materials, fire, industry, a world that grows) and that **learn more** (#263, *A world that builds*). #562 gave the world material, camps and one craft, fire. A camp was still only a pile and a flame, stone had no use after a hearth, and nothing a tribe knew came after anything else, so a run had no story to follow.

Goals:

1. Structures: a camp raises huts and lays out a field, and each does something a census can show.
2. A vehicle: a cart that changes how material is fetched.
3. More to learn, in an order that can be watched: crafts that follow from each other.
4. Each craft can be measured against the world without it.
5. A run without `--settle` is unchanged.

Non-goals, each a later step in #263: industry (ore, kiln, workshop), a world that grows by regions, dark matter and portals, an inherited trait for how much a line works, a row in the launcher, a new version.

## Decisions

Made by the agent, as the issue leaves them to it.

| Decision | Choice | Why |
| --- | --- | --- |
| Order of learning | A ladder: fire, building, farming, the wheel. A creature tries only the craft after the last it knows; `--crafts N` ends the ladder after N | A run tells a story in order, a census says how far a tribe has come, and each craft has a control: the ladder that ends before it |
| A try at a later craft | As with fire: it uses the craft's material whether it catches or not. It catches with a chance of its own, 0.15 against fire's 0.05 | Such tries are rarer than tries at fire, because each waits for a pile beyond half full. At 0.05 the wheel was found within fifteen minutes on six of eight seeds without hunters and four with them; at 0.15 on eight and seven |
| When a camp builds | Only while its fire burns, one piece of work per delivery, the fire first, and only from the wood beyond half a full pile | Without the reserve, tries at the later crafts emptied the piles, the fires went out, and with them the knowledge was lost |
| Hut | Four wood and two stones, on one of six sites 4 units from the center, three per camp. Within 1.5 units no hunter smells or catches a grazer. It does not warm | A second use for stone, and safety that is left when a fire is out |
| Field | Four wood, one per camp, a round of 2 units. A grazer that knows farming sows two seeds for half a unit of energy; a seed ripens into a piece of food every three seconds, eight lying at most | Work that feeds: the first craft that raises how many grazers a meadow holds. The food is anyone's, and the field lies in the sower's camp |
| Cart | Four wood. It belongs to a camp; a tribe keeps two per camp, waiting or out. A grazer that knows the wheel takes one when a wanted piece lies within smell's reach (18 units), carries six pieces with it, and leaves it at the camp when nothing is left to fetch. It falls apart into its wood when its puller dies | A cart every knower kept for life took all the wood a camp could spare |
| Learning by seeing | In the light of its tribe's fire a grazer learns fire and every craft that has made something at that camp | The same rule as for fire, so a find still spreads from camp to camp inside a tribe |
| Carrying, **also in a world with fire alone** | A grazer fetches a kind only while its tribe's camps have room for more of it than its grazers already carry, and delivers to the nearest camp of its tribe that takes a kind it carries, laying down what that camp has room for | With delivery to the nearest camp alone, the loose pieces (24 of a kind at most) all came to lie near camps with full piles: nobody fetched them, no new piece appeared, camps farther off got no wood and their fires went out |
| Randomness | Food on a field takes its place from the placement stream; whether a try catches still comes from the discovery stream | A change of a chance moves no piece |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Huts are raised while the fire burns, on sites of their own, from the wood beyond half a pile, three per camp | `kinetra_evo:by its fire a camp raises huts on sites of their own, from the wood beyond half a pile` (seeds 1 to 4) | Targeted |
| A try at the next craft uses its material and catches with its chance; never with chance 0, always with 1 | `kinetra_evo:a try at the craft after the last it knows uses its material, and catches with its chance` | Targeted |
| With a hunter in sight and no fire, a grazer that knows building goes to a hut, and no hunter smells it there | `kinetra_evo:with a hunter in sight and no fire, a grazer that knows building goes to a hut, where no hunter smells it` | Targeted |
| A sowing costs its energy, and its seeds ripen into food on the field | `kinetra_evo:a farmer sows its field for energy, and the seeds ripen into food there` | Targeted |
| A cart is taken out at the camp, carries more, and is left there when idle | `kinetra_evo:a grazer takes a cart out at its camp, carries more with it and leaves it there when idle` | Targeted |
| With a cart a piece is fetched from smell's reach, on foot only from sight | `kinetra_evo:with a cart a grazer goes for pieces as far as it smells food, and on foot for what it sees` | Targeted |
| The crafts of a camp are learned in its light | `kinetra_evo:in the light of its tribe's fire a grazer learns the crafts that made something at that camp` | Targeted |
| The scenarios of #562 hold with the new carrying rule | the nine earlier cases of `settling_tests.cpp`, on a ladder of one | Targeted |
| A run without `--settle` is unchanged; a world with fire alone and one with the whole ladder are the same on every platform | the recorded fingerprints of `world_tests.cpp` unchanged; two recorded fingerprints in `kinetra_evo:a settling world is the same from the same seed, and the recorded one on every platform` | Targeted, then CI's three compilers |
| Bad settings for the later crafts are refused | `kinetra_evo:invalid settling settings are refused` | Targeted |
| The program takes `--crafts`, sums up huts, fields, carts and know-how, and refuses `--crafts` alone or out of range | `kinetra_evo_arguments:settle`, `:crafts`, `:crafts-alone`, `:crafts-none` | Full (`main.cpp`) |
| A village is drawn: huts, shelter, field and waiting carts | `kinetra_evo_graphics:a village shows its huts, its field and its waiting carts` | Full (presentation) |
| What each craft is worth | Measured with the program, reported below and in the README; not asserted | — |

## What and why

`kinetra_evo --settle` now goes on after fire. By its fire a camp finds **building**, **farming** and **the wheel**, in that order: it raises up to three huts, lays out a field that its grazers sow, and makes carts that fetch material from farther off. The window draws all of it, counts it in the lines at the bottom left, and names the latest event; the program prints what stands at the end, who knows which craft, and each tribe's first of each. `--crafts N` ends the ladder after N crafts, so `--crafts 1` is the world of #562 with the new carrying rule.

Measured on 2026-12-05 with the program, seeds 1 to 8, fifteen minutes each, counted every half minute from the fifth; grazers from the lowest seed to the highest, with the mean:

| Run | Grazers without hunters | Grazers with `--hunters demo` | Caught in a run with hunters |
| --- | --- | --- | --- |
| No `--settle` | 103 to 119 (112) | 48 to 63 (56) | 2,164 to 2,695 (2,434) |
| `--settle --crafts 1`: fire | 101 to 124 (112) | 65 to 99 (82) | 1,291 to 2,440 (1,818) |
| `--settle --crafts 2`: and huts | 110 to 119 (115) | 68 to 103 (86) | 1,254 to 2,431 (1,728) |
| `--settle --crafts 3`: and fields | 116 to 138 (126) | 56 to 98 (87) | 1,125 to 2,242 (1,761) |
| `--settle`: and carts | 118 to 137 (127) | 56 to 103 (89) | 1,076 to 2,272 (1,726) |

- **The carrying rule steadied fire.** With #562's rule a meadow with hunters and fire held 76 grazers and fires were out for part of a run; now 82, more than without settling on every seed, and in 63 of the 64 settling runs every camp's fire burned at the end.
- **Fields feed more grazers**: a tenth more than fire and huts without hunters, on every one of the eight seeds.
- **Huts and carts add little that a census shows**, a few grazers inside the spread between seeds. That is an honest result, and the README says so under its open points.
- **The ladder is climbed in every run without hunters**: building after 87 to 199 seconds, farming after 102 to 434, the wheel after 121 to 594. With hunters, building in all eight runs and farming and the wheel in seven.
- Controls from a scratch program on the same seeds: carrying without ever finding fire gave 106 grazers without hunters and 61 with them. Lines that knew all four crafts from the start numbered 125 and 101, against 127 and 89 for lines that had to find them.

Part of #263.

## Verification

Local, Ubuntu 24.04 with GCC 13:

- `ctest --preset dev -R '^kinetra_evo'` (Debug, warnings as errors): 126 of 126 passed. The same in the `headless` preset: 126 of 126.
- `graphics` preset, whole build, with offscreen SDL and software Mesa: `ctest --preset graphics -R 'kinetra_evo|kinetra_smoke:evo|kinetra_runtime|kinetra_menu|launcher'`, which holds Evo's graphics cases, the launcher's menu and runtime suites and the smoke runs: 165 of 165 passed.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 8 runs clean. Pinned clang-format 23.1.5: clean. `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `git diff --check`: clean.
- One filmed frame of `--settle` at seven minutes was looked at: camps with fires, huts and fields, and the three new lines of counts.
- Pending: the pull request's CI gate on Ubuntu and both Windows toolchains, which also holds the two recorded fingerprints to three compilers.

Measurements: 64 settling runs of fifteen minutes with a copy of `build-headless/kinetra_evo`, driven by a shell script kept out of the repository, and the 16 runs without `--settle` from #562, which this change leaves as they were; the commands are in the README. The controls came from a scratch program that links the lab's libraries and is not in this pull request; its numbers for the two rows it shares with the program agree (112 and 82 grazers, 1,818 caught).

## Review notes

Own review of the diff against `main`:

- **Fire alone behaves differently from #562**, by the carrying rule. Its fingerprint was recorded again, the README's table is replaced, and the scenario tests of #562 pass unchanged on a ladder of one.
- The first draft let a camp spend any wood on a try; piles emptied and fires went out. The reserve of half a pile came from that, and the settings are refused when the dearest craft would not fit above it.
- The first cart was a creature's own for life, and a tribe's wood all went into carts. Carts now belong to camps, with a bound per tribe, and fall apart into their wood when a puller dies.
- A pile can pass its limit by a creature's load in one case: every camp of the tribe is full when a carrier arrives, and it lays its load down all the same so that its hands come free. Demand counts what is already carried, so this needs a tribe's first camp to be founded while several of its grazers have full hands.
- The six sites of a camp are a constant table of directions in `settling.cpp`; `check_math.py` finds nothing new.
- `EventKind::fire_found` became `craft_found` and `Census::knowing_fire` became `knowing[]`; only `labs/evo` used them.
- Not covered by a test: a cart drawn behind its puller (the waiting carts are), and the window's lines of counts.

Limits, all in the README's open points: huts and carts show little in a census; stone has no use after a hearth and three huts; with hunters, how far a tribe climbs differs much between seeds, and on one seed of eight the grazers stayed too few to get past huts; every fed grazer works, so evolution does not yet decide who builds; the launcher has no row for a settling meadow; know-how is not stored.

Sessions: https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

---
_Generated by [Claude Code](https://claude.ai/code)_
