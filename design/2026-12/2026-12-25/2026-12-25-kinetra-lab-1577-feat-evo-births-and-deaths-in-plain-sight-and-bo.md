# feat(evo): births and deaths in plain sight, and bodies that return to the ground (plan)

*Pull request [SMB-M87/Kinetra-Lab#1577](https://github.com/SMB-M87/Kinetra-Lab/pull/1577), merged 2026-12-25 from `feat/637-births-deaths`.*

## Problem

In Evo a child appears at full size, and a dead creature is gone within the tick. A viewer sees creatures appear and vanish, and cannot see why. What a body held disappears with it, so nothing returns to the ground that step 1 of #632 (#1530) now gives the worlds. #637 asks that every birth and every death can be seen where it happens and understood afterwards.

**How often it happens** (one seed each, release rules of today, without a window):

| World | Living | Births per minute | Starved per minute | Old age per minute |
| --- | --- | --- | --- | --- |
| The release's open world, 600 s | 83 to 118 | 91 | 35 | 48 |
| The large world with many founders, seed 3, 1200 s | 127 to 220 | 122 | 39 | 75 |

A body that lies for a minute therefore means about 80 bodies beside about 100 living creatures in the open world. The picture has to stay readable with that many, so every sketch also has a view from far away.

## Decisions

Decided by the agent, as Evo's own rules ask; the user's feedback comes at the version. Only the look waits for the user's choice.

| Decision | Choice | Why |
| --- | --- | --- |
| Word | *Carcass*: `carcass.h`, `--carcasses on\|off` | `--no-bodies` and `WorldSettings::bodies` already mean that creatures push each other apart |
| What a carcass holds | Its flesh, 0.6 times its mass, and the energy it had left | 0.6 is what a hunter gains from a catch today (`prey_energy`). A starved body then still holds something |
| A caught creature | What the hunter swallowed goes off its carcass | Today the prey's own energy vanishes. Now it stays for whoever comes next |
| How long it lies | 60 s, in equal parts per second into the cell of ground under it | The issue's minute. A straight line needs no exponent, which compilers could round differently |
| What the ground gains | For each unit of energy, what one meal of wild food wears, times a number `fertility`. It stays 1; 4 is measured too, and stays as a named setting, off by default, only if it shows an effect | At 1 the ground gets back what grazing took. Settled with the orchestrator, on the user's delegation, 23 December. See *A weak spot* below |
| Without a ground | Bodies lie and fade in the same way; what they lose is only counted | The visible part must not depend on whether #632 switches its ground on |
| Who eats | A creature that touches it takes at most one meal per second: a hunter with room for it, or a grazer with less energy than at its birth | "Hungry" uses a number that exists. A grazer eats dead of any tribe, its own included (settled with the orchestrator, on the user's delegation, 23 December); a custom about the dead is #640 |
| Who finds it | Nobody smells or sees a carcass; they eat what they happen to touch | Senses would change every brain. Scavengers that search are #645 |
| Counts | Energy laid down, eaten by hunters, eaten by grazers, returned to the ground. No meal, no reward and no learning | The four always balance. The tally's line in a stored world is positional, so it stays as it is |
| How a child grows | From half size to full in the first fifth of a life (18 s at ordinary size), `--growth on\|off` | A switch of its own, so its effect can be measured apart |
| What a small body can do | Its width and length follow its size. Its top speed runs from 0.7 to 1 times its adult speed, its energy limit from 0.5 to 1 | Evo's rule for the size gene makes small bodies *faster*, but the issue wants youth to cost something. By mass the limit would be 1.25, less than the 2 a child is born with |
| How births and deaths look (25 December) | Option B of the sketches: a rim and a small mark in the color the statistics use for the cause, grass where the body lay, and a thin line from a child to its parent while it grows. Decided by the orchestrator on the user's leave of that day; the user has not looked at the pictures | It shows the cause without covering a busy group. Marks, colors and times stand together in one place, so another choice of the user costs one small change |
| What is switched on (25 December) | Carcasses on in the launcher's worlds; growth stays off, so a child only *looks* small there | The rule of step 1's bar, applied to #1606's table: carcasses alone meet it on seeds 1 to 8 and 9 to 16, with and without a ground; growth and both together miss it. Orchestrator 28 agreed on 25 December, on the leave the user gave, that a launcher world's fingerprint may be recorded anew for this: in one last commit with the switch, every value listed old and new, no seed, tolerance or limit changed, and a test that keeps the old fingerprints with the switch off |
| Grass | Drawn from the ground's real richness, so only in a world with `--ground on` | The picture never promises food that does not grow. The launcher's worlds have no ground, so there a body leaves no grass |
| When it can breed | No new rule | Breeding takes 4 of 5 units of energy, which fit only from 80% of full size |
| Who arrives grown | Every creature that was not born here (in the data it is its own parent): founders, rescued founders, hunters from the hand or the night, newcomers (#615) | They come from elsewhere, not from a birth |
| `--ecology flow` | Refuses both | Its ledger already returns a body to the soil at the moment of death. No launcher card starts it |
| Schools, exams, tournaments | Never have them | Their brains and results stay as they are |
| Stored worlds | More names on version 12's line `layers`, and one line per carcass. Youth follows from age and is not stored | Version 12 is on `main` since #1649 but in no release, so no new version is needed. Step 2 adds an optional last value to a body's line, the size it was seen at; files without it still open (corrected 25 December) |
| Default | Off in the headless step. The visible step switches both on for the launcher's worlds, if the bar below is met. `off` stays as the control | "What is off changes nothing", and the user sees no invisible rule. This replaces the issue's `--instant-death` |
| Kinetra | No change | Both are game rules |

**A weak spot, by calculation, not measured.** In the open world one meal is 0.0095 of a cell's ordinary richness, because food is plentiful there. A body with 3 units of energy left, so 3.6 with its flesh, then adds 3%, which is gone in about 10 s. In the large world as the launcher starts it, from one founder with 2 pieces of food per second, it adds 24%, which lasts about 70 s. So with `fertility` 1 a place of many deaths grows visibly more only in that large world. The headless step measures 1 and 4; above 1 the ground gets back more than grazing took from it.

## Seen before built

[Three sketches](https://claude.ai/artifact/Pezwdw2P8nksKCS2XZumz1) (Dutch, private to the user): engine screenshots of one world, by night from close by and by day from far away, beside today's picture. In all three a child is born small inside a short ring, and a body fades in a minute.

| Sketch | A death | A birth |
| --- | --- | --- |
| A, quiet | A pale body on a dark green patch; the cause is not shown | The ring only |
| **B, with a mark (advice)** | A rim and a small mark in the color the statistics use for that cause: empty circle, hourglass, three scratches. Grass grows where it lay | Also a thin line to its parent while it grows |
| C, bones and words | Bones after 6 s; STARVED, OLD AGE or CAUGHT for 20 s | The line, and the word BORN |

B shows the cause without covering a busy group, also from far away. **Decided on 25 December: B** (see *Decisions*).

The sketches leave the grass for 90 s after the body, which the numbers above do not yet support in the open world. When built, grass follows the ground's real richness, so the picture never promises food that does not grow.

## Order and merging

```mermaid
flowchart LR
    C["#1567, climate"] --> H["1 Headless:<br/>carcasses, growth, eight seeds"]
    H --> V["2 Seen, and switched on:<br/>this pull request"]
    T481["#481's train on main"] --> V
    U["The user's choice of a sketch"] --> V
```

*Takeaway:* step 1 waits only for #1567; step 2 needs #481's train and the user.

Two pull requests, both on `integration/632-evo-layers`, because step 1 can merge while step 2 waits for others. This one stays the plan and becomes step 2.

| Other work | Files shared | Order |
| --- | --- | --- |
| #1567, step 2 of #632 | `world.h`, `world.cpp`, `world_state.cpp` (the line `layers`), `main.cpp`, `observatory.cpp`, `world_check.cpp`, `mode_options.cmake`, `CMakeLists.txt` | It first, then our step 1 |
| Step 3 of #632 (measuring) | The defaults in `ground.h`; `tools/evo_observe/examples` | Either order: we add files of our own there and change no default of the ground |
| #1545, newcomers (#615), on `main` | `world.h`, `world_state.cpp` (the line of the hand, not `layers`), `main.cpp`, `mode_options.cmake`, `CMakeLists.txt` | It reaches the train through `main`; whoever is second merges. Our step 1 has nothing in `application.*` |
| #481's train (#1562) | Step 2 only: `presentation/world_drawing.cpp`, `solid_cards.cpp`, `picking.*`, `application.*`, `docs/cards.md` | It first; step 2 starts from a train that has it |
| Step 4 of #632 (visible) | `world_drawing.cpp`, `docs/cards.md`, the switch in `configuration.cpp` | It first, then our step 2 (orchestrator, 23 December) |

## Step 1: headless

- **Branch** `feat/637-carcasses`. **Depends on** #1567. **Level** Full, because of `main.cpp`.
- **Files:** new `carcass.h`, `carcass.cpp`, `carcass_tests.cpp`, `growth_tests.cpp`; `world.h`, `world.cpp` (`hunt`, `breed_and_die`, and the places that read a creature's scale), `genes.h` and `genes.cpp` (the scale of a young body), `ground.h` and `ground.cpp` (the return, as `graze` in reverse), `tick_systems.h` (a system `DECAY CARCASSES` before `WEAR GROUND`), `world_state.cpp`, `observatory.cpp`, `main.cpp`, `world_check.cpp`, `mode_options.cmake`, `CMakeLists.txt`; `tools/evo_observe/examples/carcasses/*.json`.
- **What it brings:** `--carcasses` and `--growth`, `World::carcasses()` for step 2, and a file `carcasses.jsonl` in the observatory: each minute how many lie there, by cause, and where their energy went.
- **Eight seeds:** both options off, each alone, and both, with `fertility` 1 and 4 where the ground is on; in the open world and from the four starts of the large world.
- **The bar for switching on**, the same as for #632: from each start at most one family more dies out than with both off, and at most one fewer reaches its goal. An option that misses the bar stays off in play, and the finding says so. Then step 2 still draws births and deaths, but as a picture only: bodies lie there without a use, and children look small without being so.

## Step 2: seen, and switched on

- **Branch** `feat/637-births-deaths`, this pull request, into `integration/632-evo-layers`. **Depends on** step 1 (#1606, in) and step 4 of #632 (#1519). **Level** Full. The train's pull request closes #637.
- **Files:** `presentation/world_drawing.cpp`, `presentation/solid_cards.cpp`, `presentation/picking.*`, `presentation/statistics.cpp`, a new `presentation/births_deaths_look.h` for the look's numbers, `application.*` (additions), `docs/cards.md`, `configuration.cpp`, `world.cpp` (the gate, below), tests.
- **What it brings:**
  - A body lies where a creature died, with a rim and a small mark in the color the statistics use for the cause (empty circle for starved, hourglass for old age, three scratches for caught), and fades in its minute, in 2D, 2.5D and 3D.
  - Grass where richness is above ordinary (from #1519: `ground_look::pallor`, `WorldDrawing::draw_soil`, `richness_grid`; richness above 1 has no color yet).
  - A child is born inside a short ring, looks small and grows in the first fifth of its life, with a thin line to its parent while it grows. With growth off this is a picture only: size, speed and meals do not change.
  - A card with the cause in words when you point at a body; births and deaths of *named* creatures in the chronicle; deaths per minute split by cause in the census.
- **From #1606:** draw a body from `World::carcasses()->lying()` (`grown` is its size share at death, `left / laid` how much is there, `tick` when it died). A creature's own size is `body_radius(creature, settings)`; `world_drawing.cpp`, `presentation.cpp`, `picking.cpp` and `application.cpp` still use `creature_radius * body.size`.
- **From #1649's review:** with `--growth on`, a child that stands still beside the closed rift gate counts as a hit when its body grows into it (`World::touch_region_gate`, and the same count in `--habitat rift`). Count a hit only when the creature's own step goes into the gate, with a test of a child that grows beside the gate at speed 0.
- **Switching on comes last,** in a commit of its own, so that it can be taken out alone.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Off changes nothing | Every recorded fingerprint stays; stored worlds are byte for byte those of a build without this change; no new random draw | Step 1 |
| A carcass is gone after 60 s | Lies there one tick before, not after; the same in a stored and restored world | Step 1 |
| Energy balances | Laid down equals eaten plus returned plus what still lies there, after ten minutes with hunters | Step 1 |
| Each cause leaves the right carcass | Starved, old and caught, with what each still holds; a night hunter that leaves the world leaves none | Step 1 |
| Who may eat, and how much | Hungry and fed grazer, full hunter, two at one carcass, a night hunter; each with a twin world without a carcass | Step 1 |
| A place of deaths grows more | The ground under a carcass gets richer by the stated amount, and food falls there more often than in a twin world | Step 1 |
| A child grows | Size, speed and energy limit at birth, halfway and grown; founders, hunters and rescued founders start grown | Step 1 |
| A restored world is the stored one | Store, restore, run on: the same file; an unknown name or a value out of range is refused | Step 1 |
| The same on every compiler | A recorded world with both on, checked with GCC and Clang | Step 1 |
| Watching changes nothing | An observed world equals the unobserved one | Step 1 |
| Cost | `--open-world --seconds 600`, instruction count with and without; at most 3% more | Step 1 |
| A viewer can tell the three causes apart | Graphics suite: each cause draws its own mark, in each view; pointing at a body gives its card | Step 2 |
| Named creatures are told | Birth and death of a named creature in the chronicle, none for an unnamed one | Step 2 |

## Questions for the version's text

1. Is a minute the right time for a body, or does the open world get too full of them?
2. Grazers eat from their own dead when they are hungry. Does that fit Evo, or should only hunters do it?
3. A body gives the ground back only what grazing took, so in the full open world you hardly see it. Should bodies feed the ground more than that?
4. **Please look at this one.** In the launcher's four worlds a body now really lies there: hunters and hungry grazers eat from it. Growth is off, so a child only *looks* small. Is that the right pair, or should a small child also be slower, or a body be a picture only? One constant takes it back (`launcher_carcasses` in `labs/evo/include/evo/configuration.h`), and so does reverting commit 389c8a460.

Step 2 switches carcasses on, so the version's text says so in a line of its own; it is never a silent change.

## What and why

Step 2 of #637: births and deaths in Evo can now be seen, and in the launcher's worlds the dead really lie there.

- **A body** lies where a creature died, for its minute: a rim and a mark in the statistics' color of the cause (empty circle starved, hourglass old age, three scratches caught). It is drawn on the floor, so creatures, food and camps lie over it, in 2D, 2.5D and 3D. Pointing at it names the cause, also in a ford and where its mark reaches over the river's edge: bodies, rings, parent lines and grass answer in the order they are drawn.
- **A body that others have eaten empty** stays there too, at the faintest look, until its minute is over. It feeds nobody, as before. Its card names the cause and says that nothing is left to eat.
- **A world without carcasses** shows the same body as a picture. Both go through the same drawing code.
- **A child** stands in a ring for its first three seconds, looks half size and grows for a fifth of its life, with a thin line to its parent. With growth off this is a picture only. LAB's layer FAMILY draws its own lines, so there the thin line stays away.
- **Grass** grows where the ground is richer than ordinary, more with more richness; only with `--ground on`. The land beyond the rift is richer by nature, so there it starts above that.
- **The chronicle** names the births and deaths of creatures with a name, a parent's children in one line. That line counts all children the creature has had, also those from before its name. A birth stands before a death of the same tick. **The census** (debug mode) splits the deaths per minute by cause.
- **The gate:** with `--growth on`, a child that grows into the closed rift gate is no hit any more, in the large world and in `--habitat rift`. Worlds without growth count as before.
- **Switched on, in a commit of its own (389c8a460):** carcasses in the launcher's four worlds, and in the program with `--one-founder --habitat regions`, which founds the same worlds. Growth stays off. Every other world stays as it was, and a stored world keeps what its file says.
- **A stored world keeps the size a body was seen at.** With growth off a child is only drawn small, so others touch its body at full size (`Carcass::grown`) while the picture shows it small (`Carcass::shown`). The line of a body in version 12 gains that second number at its end, only where the two differ. Version 12 is on `main` since #1649: a file from before still opens, and such a body is then drawn at full size. The fingerprint leaves the number out.

**Every number of the look** (sizes, colors of its own, times, fading, marks, when a detail is too small to draw) stands in one header: `labs/evo/include/evo/presentation/births_deaths_look.h`. The causes' colors come from the statistics.

**Values recorded anew**, all four because carcasses are now on: the fingerprint of seed 5 after 180 s, in "the launcher's line from the … lives its recorded life", one case per start. GCC and Clang give the same.

| Start | Before | Now |
| --- | --- | --- |
| Meadow | 4202698888050051260 | 13178837208410348907 |
| River | 18133075189401539342 | 4072798326743675653 |
| Maze | 5581818962719277128 | 12000890872593060149 |
| Rift | 11728660944339755233 | 8443397610163521903 |

The four values under *Before* stay under test in "without carcasses the line from the … lives the life recorded …", two cases per start, which pass with the switch off and on. No recording of the benchmark, no stored world and no other fingerprint changed.

**Files shared with other work, only added to:** `application.h` and `application.cpp` (the births and deaths a window watches, the split of the deaths in a history sample) and `docs/cards.md` (eleven new cards, two texts made longer, one shortened). `presentation/session.cpp` is unchanged.

Closes #637

## Verification

Every row ran on the head, `aea1dc754`, unless it names another commit.

| Check | Result |
| --- | --- |
| All Evo suites of the table and `kinetra_capture_video_tools`, dev (`ctest --preset dev -R …` as `verify_impact.py` names it, without the benchmark) | 1211 of 1211 pass, the tester's 11 unchanged among them |
| `kinetra_evo_bench_standard`, alone | passes against its old recording, 49 s |
| Graphics: Evo's drawing, the smokes, the launcher's cases, the menu, the captures | 427 of 428 pass; `kinetra_capture_release_stream` fails, as it does on the train and on `main` (below) |
| The four new and four old fingerprints with Clang | the same as GCC |
| clang-tidy on the changed files, and Clang's warnings as errors | clean |
| clang-format on the whole repository | clean |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `check_test_input.py`, the cards | clean |
| The tests of `tools/evo_observe` | 104 pass |
| The new tests against code broken by hand, one break after another | each break is caught; see *Review notes* |
| The gate's case, and the case of the children's count, against the code without their fix (3e30ec779) | fail there, as they should |
| Two worlds stored on 25 December before the new number, 82 bodies each (3e30ec779) | open, and store again byte for byte the same |

**Not on the head:** the headless suite with the switch off passed on b5c87c289 (768 of 768); the case with the four old values runs with carcasses off on the head. The Windows builds and the full CI run come with the train's pull request.

**Cost per frame**, 3e30ec779 against the train at 3b6e98546, release build, software renderer, run alternately, best of five; both programs reach the same world:

| World and view | Before | Now |
| --- | --- | --- |
| Open world, seed 4 (150 living, 113 bodies), 2D near | 4.48 ms | 5.25 ms |
| 2D, whole window of the world | 6.66 ms | 7.85 ms |
| 2.5D, the same | 30.63 ms | 31.36 ms (medians 32.07 and 34.80) |
| 3D, the same | 34.59 ms | 38.68 ms |
| 2D, phone 390x844 | 4.70 ms | 3.94 ms; see below |
| Meadow with grass (181 living, 98 bodies, 40 of them empty), 2D | 9.52 ms | 10.11 ms |
| Launcher's river, seed 3, 600 s (32 living, 59 bodies, 11 empty), 2D near | 4.51 ms | 5.31 ms |
| 2D, whole window of the world | 3.75 ms | 4.76 ms |
| 2.5D, the same | 22.59 ms | 23.71 ms |
| 3D, the same | 23.80 ms | 24.48 ms |

At a phone's size the new program was faster in all 14 pairs of runs, so that is no noise; the cause is not found, and nothing is seen missing in its picture. At 0 s it is slower there (4.92 to 5.24 ms).

With the switch off (`launcher_carcasses` false, 3e30ec779) 775 of 776 headless cases pass; the one that fails holds the four new lives, and gives exactly the four old values.

Deciding what to draw takes 0.007 ms of that; the rest is the software renderer filling shapes. What is drawn is bounded by what is on screen.

Looked at: the open world near and far in the three views and at a phone's size, a fresh birth, a hunter's body, grass, LAB with all layers, the statistics with names in the chronicle. The launcher's four worlds with real carcasses, seed 2 at 240 s and 600 s: near in the three views, far in 2D and in LAB. Nothing is unreadable: every mark can be told apart from near by, and a body eaten empty is faint but clear, also by night. Two things to know: from far away by night the empty bodies all but vanish, and where many die in a row, at the river's bank, their marks overlap.

**Grass by Kinetra's draws** (8057cb020) costs about 1.9 µs more per grown cell, because each cell seeds its own generator: 900 cells in view, all rich, take 2.1 ms instead of 0.43 ms, once for the picture and once for the cards. In a real frame it is lost in the noise, best of six: the meadow with grass 9.44 against 9.27 ms in 2D, 33.4 against 33.3 ms in 3D.

**Time of the new cases,** `aea1dc754`, Release build, each of the 66 run alone, limit 0.4 s of `tools/quick/quick_budget.py`: all headless ones are under it but one. "the chronicle's feed sorts named births and deaths …" takes 0.60 s. That is one life of 120 s, checked every second: its 7200 ticks take 0.50 s without any application around them, and what this pull request adds is 0.2 % of the case, so it gets no cheaper without losing checks. So it alone stands in `tools/quick/over_budget.txt` since `1b42621bc`: the limit stays 0.4 s and CI still runs the case whole; only the local `dev-quick` leaves it out. That commit changes nothing else; after it `kinetra_quick_budget`, the tests of `tools/quick`, the case itself and the document, copies, comments, logic and input checks pass. Closest to the limit after it: "the picture's bodies are those of the deaths …" (0.36 s, of which 0.32 s is the two lives it compares), and in the graphics suite, which the limit does not count, "a picture-only body …" (0.40 s).

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/632-evo-layers`)

## Review notes

- **The pace changes with the switch.** In the launcher's meadow with seed 2 the first hut stands at 297 s instead of 207 s, and the first field at 412 s instead of 325 s: hungry grazers eat from bodies, so the family lives another life. This is one seed; the bar over eight and sixteen seeds is #1606's.
- **Three tests now name their world.** "a large world stored mid-life …", "a stored large world of another layout …" and "a loaded world's ladder …" took the launcher's default and assert things of a world without carcasses (stored as version 11; seed 2's hut before 240 s). They keep that world and every old assertion, and run a second time on one with carcasses (version 12; the ladder's world is loaded at 350 s there, between hut and field). They pass on both sides of the switch.
- **Fails on the train too, not from here:** `kinetra_capture_release_stream` finds 3 creatures by the rock where v0.3.0's shot wants 5. The same at the train's own head and on `main` (#1627); the test is left as it is.
- **The tester's four findings,** each fixed in a commit of its own, no test changed:
  - A body eaten empty vanished: 9bedef9fc.
  - "has had N children" missed some: 64b2a0791, with a test for a line that newer events pushed out of the chronicle.
  - A death stood before a birth of the same tick: 0ac050ab7.
  - A child's body doubled in size after a store and an open: 3e30ec779, with a test for a file from before.
- **The experiments** in `tools/evo_observe` now say `--carcasses off` for a large world that names none, so that a control stays a control.
- **Who opens a stored launcher world** with `regions_settings()` as its rules would add carcasses to it, as `--carcasses on` does by design. Nothing in the program or the launcher does so.

### The review of 25 December

| Point | Resolution | Commit |
| --- | --- | --- |
| Pointing at a body in a ford gives the ford's card | Bodies, rings, parent lines and grass are registered where they are drawn. Tests point at a body in a ford, a mark over the river's edge, a ring and a line in a ford, and a camp's floor on rich ground, in every view | b3e80da6a |
| The census's split has no proof | Each number against the deaths of its own cause over the same minute, and its color in the picture | 3e52a4fed |
| The parent line and the small newborn have no proof | The line's pixels between parent and child; a newborn's shape at half its grown size, and its pixels | f19e8799b |
| Expected colors and cards come from the code under test | One table written out in `labs/evo/tests/deaths_told.h`: cause, card, card when empty, `LifeEnd`, color, mark | d77346e39 |
| Two cases over 0.4 s | Split, not listed: one case per start, and the stored life apart. Every value, seed, duration and assertion is kept. The slowest takes 0.23 s. The bodies' case over all worlds (32 s) is now one case per world, that of the pixels one per view | 263f538ee, d77346e39 |
| `setup.json` without `--carcasses off`; `ford.py` | The file names the settings the run had, equal setups run once, and both commands of `ford.py` say `--carcasses off` | 37992107e |
| A uniform draw by hand | `kinetra::uniform_signed_unit` with a generator seeded from the cell's hash; its cost stands in *Verification* | 8057cb020 |

Of the nits, the card texts, the usage text and the two refusals are done (aea1dc754), and the tick that is no whole part of a second (8bbe021b5). The gait of a small child stays as it is: "the window keeps each creature's gait by id while it lives" asks for the grown size, and fails with the shown one.

**The new tests, seen failing on broken code,** which was then restored:

| Broken by hand | What fails |
| --- | --- |
| The old order of the cards | The three pointing tests |
| Two causes swapped in the history sample, or in the panel | The census against its own causes; the panel's swap also in the census's picture |
| No parent line | The line's pixels |
| A child at full size | The newborn's shape, and its pixels |
| Two causes swapped in `life_end`, `body_card`, or the statistics' colors | The table, and the tests that use it |
| No lower bound for a tick | The tick's test |
| `setup.json` as before | The test of the recorded setup |

### For the next worker

- The first commit is empty, so that the plan can be read before the code.
- The world of the sketches: `--graduates --settle --habitat open --night on --seed 4`, at 286 s and 310 s. It has all three causes and a fresh birth close together.
- `eat` and `hunt` run for each creature each tick. Let carcasses look for eaters once per second instead: that costs per carcass, not per creature.
- `with_last_days` in `labs/evo/tests/test_worlds.h` ends chosen creatures at the next tick, by hunger or by age: a body of a known cause without waiting for one.
- A test name with a `;` in it breaks ctest's list; it shows up as a second, failing test.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpkK8gNrqNBkPXnRif) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 622.0k tokens written (≈ 957 pages) · 110.8M read · $75.54 at 2026-12 prices, 23:35 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmrU8Kno1dFUyiBG5E","role":"manager","written":622000,"read":110803985,"usd":75.54,"model":"opus","at":"2026-12-25T23:35:00Z"} -->

https://claude.ai/code/session_01PNJvEmrU8Kno1dFUyiBG5E

---
_Generated by [Claude Code](https://claude.ai/code)_
