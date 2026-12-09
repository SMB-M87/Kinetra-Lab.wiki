# feat(evo): genome 2.0 step 1, the genome in parts and genes you can see

*Pull request [SMB-M87/Kinetra-Lab#669](https://github.com/SMB-M87/Kinetra-Lab/pull/669), merged 2026-12-09 from `evo/650-genome`.*

## Problem

The genome is the 435 weights of a fixed brain; diligence is the only trait beside it, and size, speed, burn, lifespan and the mutation rate are the same for every creature (`WorldSettings`). #650 asks for a genome in parts, like a real one: what a body is, how it burns energy, how it tends to behave and how fast it changes, each inherited and mutated, with costs taken from biology. Every recorded fingerprint, creature code and stored world rests on today's genome, so the plan has to grow it without breaking them.

The plan below was agreed before any code; this pull request is step 1. Each step is one pull request, the later ones stacked on this one.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Brain layout | Unchanged in #650. Temperament acts as thresholds of the fixed jobs, and only where it must as a bias on outputs the brain already has; no new brain inputs | New inputs change the layout, and every brain and stored school with it. #651 (memory, attention) changes the layout anyway, so the new inputs come there and the schools are held once (#633), not twice |
| Shape of the genome | `Genome { Brain brain; Body body; Metabolism metabolism; Temperament temperament; Mutation mutation; }`, the parts beside the brain as diligence is now; diligence moves into `Temperament` | A trait beside the brain leaves every brain, code and school decidable as before |
| Defaults | Every new gene starts at the value that gives today's world; Kleiber's constant is fixed so that today's size burns today's `rest_cost`; lifespan's scale so that today's size lives today's `lifespan` | With the new genes not drifting, every recorded fingerprint holds; step 1 proves it |
| Randomness | The new genes mutate from a stream of their own (`genome_`), apart from `mutation_` (brains) and `trait_` (diligence) | A change of the new genes then moves no other draw, so a run with them off is today's run, and with them on differs by them alone |
| Drift | Off by default for the new genes, on per part by an option (`--body-drift`, `--temperament-drift`, `--evolve-mutation`); diligence keeps its own default | Fingerprints hold, and each step's effect is measured against its own control. The version's batch (#644) measures them on, and then the release world turns them on in one place |
| Format | One new version for creature codes (`EVO2-`), stored worlds (5), archives (4) and school records (2), each reading every older version with the new genes at today's values | One bump keeps a stored world, its school and the codes made from it in step; today's stored files are the test that old files load |
| Diploidy and dominance | Not in #650; moved to #638 (two parents) by a comment there | With one parent a second copy is a copy of the same line and hides nothing |
| Mathematics | Kleiber's power law and the self-adaptation of the mutation rate use Kinetra's math (`kinetra` has `exp` that rounds the same everywhere; a power with a fixed exponent goes there too if missing) | No mathematics in Lab beyond Evo's allowlisted cases, and the results must be the same on three compilers |

The rows that set rules for later changes are in `labs/evo/decisions.md` (this pull request's commit).

## Steps, one pull request each

**1. The genome in parts, the new format, and genes you can see.** `Genome` with its parts; the format versions above; body genes size, elongation, hue and pattern. In this step only hue and pattern drift (with `--body-drift`), and the window draws a creature in its hue with its pattern, its tribe as an outline; size and elongation are carried at 1 until step 2 gives them their costs, so nothing is drawn that does not act.
- Check: every recorded fingerprint unchanged with drift off; today's stored open world, stored schools and an `EVO1-` code load and give the same world; codes and stored worlds round-trip the new genes; a graphics case reads a creature's hue and pattern from a drawn frame; a fingerprint recorded with `--body-drift`.
- A viewer sees: a meadow of one colour per tribe slowly turning into families of hues and patterns.
- Deferred to #644: nothing; hue and pattern act on no rule.

**2. Bodies from physics: size and elongation with their costs.** Mass grows with the area of the body (size squared, in a flat world); burn at rest follows Kleiber, `rest_cost * mass^(3/4)`; top speed and acceleration fall with size and rise straight ahead with elongation, turning falls with elongation; lifespan grows with `mass^(1/4)`, as across animals; a larger body stores more energy and is seen and heard from farther. Each creature gets its own radius in parting, sensing, eating and hunting; `part()`'s lists then reach from the largest pair (the index of #649 is sized from the widest lookup).
- Check: size 1 and elongation 1 give exactly today's numbers (factor 1.0 bit for bit) and the fingerprints; scenario tests for a large and a small creature (burn per mass lower, total burn higher, slower, longer life) and an elongated one (faster straight, slower to turn); parting keeps bodies of different sizes apart.
- A viewer sees: big slow grazers and small quick ones in one meadow.
- Deferred to #644: whether sizes split, and whether big bodies win in lean worlds (eight seeds).

**3. Temperament on the fixed jobs.** Boldness sets how close a grazer works and walks with a hunter in sight (`hunter_in_sight()` reach and the walk to the fire); curiosity sets its exploration chance (#552, now a constant 0.25); sociability sets how far it goes to a camp or a neighbour before working alone; diligence joins the part as it is. Two siblings with one brain then act differently.
- Check: defaults give today's thresholds and fingerprints; scenario tests: a bold and a shy grazer with the same brain beside one hunter, a curious and an incurious one in experience mode.
- A viewer sees: the video's two siblings, the bold one finding a new patch, the shy one staying by the fire.
- Deferred to #644: what each temperament gene drifts to, and whether boldness pays with hunters.

**4. A mutation rate that evolves.** Each line carries its mutation chance and strength, adapted by the self-adaptation of evolution strategies (a log-normal step from its own stream, bounded), and its brain mutates with them; the body and temperament genes' steps scale with them too.
- Check: with `--evolve-mutation` off, today's fingerprints; the rates stay within bounds over a long run; a line's children mutate by its own rates (a scenario with two lines of very different rates).
- A viewer sees: the census's new column, the mean mutation rate, falling in a settled world and rising after a crash.
- Deferred to #644: whether evolvability is selected (rates after two hours, on eight seeds, with and without hunters).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Today's world unchanged with the new genes still | Every recorded fingerprint, each step | `kinetra_evo:` |
| Old files still load | Today's stored open world, schools and an `EVO1-` code, with the new genes at their defaults (step 1) | `kinetra_evo:`, `kinetra_evo_arguments:` |
| New genes stored and shared | Round trips of codes, worlds and archives with every new gene changed | `kinetra_evo:` |
| What each gene does | The scenario tests listed per step | `kinetra_evo:` |
| What is drawn | Hue and pattern from a drawn frame (step 1), a large and a small body (step 2) | `kinetra_evo_graphics:` |
| Same on three compilers | A fingerprint per step with its drift on, recorded and held by CI on Linux and both Windows builds | CI |

## What and why

Refs #650 (step 1 of 4; the later steps close it). **The genome in parts, the new format, and genes you can see.**

- `genes.h`: `Body` (size, elongation, hue, pattern) and `Temperament` (diligence, moved from `Creature`). A `Founder` carries a body; a creature has its founder's or its parent's.
- Hue and pattern drift with `--body-drift X` (`WorldSettings::body_drift`, default 0), from a stream of their own (`genome_`). **Hue and pattern drift is neutral: no rule reads either, so a change of color is not selection.** Size and elongation are carried at 1 and drawn at 1; they act from step 2.
- The window draws a creature in its own color (its tribe's turned around the color wheel by its hue) inside a rim of its tribe's, and its pattern as a dark mark in its middle. At hue 0 and pattern 0 it draws exactly as before.
- Formats: a code of another body is `EVO2-` (the body's genes as exact floats after the brain), a stored world version 5 (body genes on founder and creature lines, and the `genome_` stream), a stored generation version 4. Each reads every older version with today's bodies. A file or code whose bodies are all today's is written as before, so an `EVO1-` code re-shares as `EVO1-`. The prefix check is strict: `EVO2-` with a bad checksum, a body gene out of range, or more body genes than this program knows is refused.

## Decisions (step 1)

| Decision | Choice | Why |
| --- | --- | --- |
| Lowest version that holds it | `EVO1-`, world 2 to 4 and generation 3 for files whose bodies are all today's; `EVO2-`, world 5 and generation 4 otherwise | Today's stored world, schools and codes stay byte for byte, which is the proof that old ones load; the stored world already worked this way for the hand |
| School record | Stays version 1 (the plan said 2) | It holds codes, which carry their own version, and schools are held without drift. Nothing a school record holds changed |
| Body genes as an extensible list | Size, elongation, hue, pattern in a fixed order; a reader fills missing genes with defaults | Steps 2 to 4 can add genes without another version, and files of this step keep reading |
| Shape of the genome | The brain stays on `Creature`/`Founder`; `Body` and `Temperament` are members beside it; `Genome` keeps naming the brain's weights (the plan sketched `Genome { Brain brain; Body body; ... }`) | Same parts, without touching every use of a brain. `Metabolism` and `Mutation` come with the steps that give them genes |
| Founder's temperament | Not on `Founder` or in a code; diligence comes from the settings as before | No temperament gene is inherited by a founder yet; step 3 decides that with its genes |
| Hue | A turn of the color wheel from the tribe's color, drawn inside a tribe-colored rim | Hue 0 draws today's creature exactly, and a tribe stays recognisable while its hues spread |
| Color turn in Lab | `creature_color()` in Evo's presentation, plain arithmetic (no trig, floor or C library) | A drawing helper used once; if Kinetra should own a hue turn, it moves with a second user |

The rows that set rules for later changes are in `labs/evo/decisions.md`.

## Release video

- **Title card:** A meadow in colour.
- **Plain narration:** Every creature now carries a body beside its brain. Its colour and its markings are passed to its children with small changes, so a tribe that started as one colour slowly splits into families of hues and patterns you can follow by eye. The colour does nothing in the game; it shows who is related to whom.
- **Programmer narration:** The genome now has parts beside the neural network: a body (size, elongation, hue, pattern) and a temperament. Hue and pattern drift from their own random stream, so with drift on the world itself is bit for bit the recorded one; only the colours change. Codes, stored worlds and stored generations got a new version that still reads every old file, and today's files are written byte for byte as before.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo`; `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j8`: 227/227 passed. Every recorded fingerprint unchanged.
- New: the seeded meadow with `body_drift = 0.1` keeps the recorded fingerprint `15972140507430849483` and adds a body fingerprint `7486072414679517410` (hues and patterns) for the three compilers; without drift every creature has its founder's body.
- Old files: the stored open world and the four stored schools read with today's bodies and are written back byte for byte; a version-4 world reads with today's bodies, writes as it was, and may drift from then on; `EVO1-` codes decode with today's body and re-encode identically (existing duel and tournament tests run on `EVO1-` codes).
- Round trips: `EVO2-` codes keep the body exactly; a world with drifting bodies is version 5, keeps every body and goes on bit for bit; a generation of another body is version 4 and founds it again; damaged files and codes are refused with the reason.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo`; `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 21/21, including hue, rim and pattern read from a drawn frame (grazer and hunter).
- clang-format 23.1.5 clean; `tidy_changed.py --base origin/main` 22 files clean; Clang syntax check of the changed tests with `-Werror`; `check_math.py --base origin/main` nothing new; `check_docs.py`, `check_copies.py`, `verify_impact.py` clean.
- `kinetra_evo_arguments:body-drift`, `body-drift-high`, `body-drift-school` added.
- Deferred to #644: nothing; hue and pattern act on no rule.

## Review notes

- Stacked on #668 (`evo/649-speed`); merges after it. `origin/evo/649-speed` merged in, one conflict in `decisions.md` (both sets of rows kept).
- Look at: `world_state.cpp` (version choice in `store()`, `genome_` restored freshly seeded for versions before 5), `code.cpp` (EVO2 layout and refusals), `presentation.cpp` (`creature_color`, rim and mark).
- `run.json` of `--observe` does not yet record `body_drift`; the census and observatory have no hue columns. Neither is needed until a step measures them.

**For the next worker**

- Step 2 adds body genes' effects; size/elongation already round-trip in every format. A new gene appends to `genes_of()`/`body_of()` (and `body_gene_count`), no version bump needed; `EVO2-` and world-5 readers fill missing genes with defaults.
- Body drift lives in `drifted()` (`genes.cpp`) and draws from `World::genome_`. Keep any new gene's draws on that stream and only when its drift is above zero, or the drift fingerprint (`world_tests.cpp`, "a body's hue and pattern drift…") moves; with drift 0 it must take no draw at all.
- `store()` writes version 5 only if a body is not `Body{}` or `genome_` has drawn; keep that, or the stored open world test (`open_world_tests.cpp`, byte for byte) breaks.
- GCC `-Wmissing-field-initializers` fires on aggregates whose new member has no `{}` initializer (bit me on `Decoded::body`); give new members `{}`.
- `tidy_changed.py` takes several minutes; run it in the background.
- `--observe`'s `run.json` does not record `body_drift` yet (orchestrator: step 2's to add, with the reference's field list).

Sessions: https://claude.ai/code/session_01X7aQDCB7JZQCEJ4eq7wzZu, https://claude.ai/code/session_01X7aQDG1DqmEX1r7bW9i4zz

https://claude.ai/code/session_01X7aQDG1DqmEX1r7bW9i4zz

---
_Generated by [Claude Code](https://claude.ai/code)_
