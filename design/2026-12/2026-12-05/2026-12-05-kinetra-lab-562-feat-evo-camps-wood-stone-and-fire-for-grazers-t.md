# feat(evo): camps, wood, stone and fire for grazers that settle

*Pull request [SMB-M87/Kinetra-Lab#562](https://github.com/SMB-M87/Kinetra-Lab/pull/562), merged 2026-12-05 from `ccr-6821ee78-sc1qfp`.*

## Problem

On 2026-12-05 the user asked for an Evo world whose creatures **build** (structures, vehicles, materials, fire, industry, a world that grows) and that **learn more**, because since the first version little evolution showed (#263, *A world that builds*). Until now a creature in Evo could only eat, breed, call and, in the rift, wedge a gate open. Nothing it did stayed in the world, and everything a line knew was in its genes, where it changes too slowly to watch.

Goals:

1. Creatures gather material and leave something standing: camps of their tribe.
2. A first craft, fire, with an effect that a census can show.
3. Knowledge that is found, handed down and can be watched as it spreads, without changing the brain's layout or a shared creature code.
4. A run without the option is unchanged.

Non-goals, each a later step in #263: fields, stores and huts, vehicles, industry, a growing world, dark matter and portals, a row in the launcher, a new version.

## Decisions

Made by the agent, as the issue leaves them to it.

| Decision | Choice | Why |
| --- | --- | --- |
| How a creature builds | Fixed jobs for a fed grazer (1.3 energy or more), as tool work in the rift: the world sets its attractor to a piece or its camp, and the brain only walks | The attractor is the one sense a pupil learned to follow. No new sense, output or lesson, so every brain and code shared so far settles as it is |
| Material | Loose wood and stone (`Material`, `Loose`), three pieces every two seconds, two wood then one stone, at most 24 of a kind loose; a creature carries two | Two kinds are enough for a hearth and a fire, and leave room for more |
| Camps | Per tribe, 16 units apart, founded where a grazer with full hands stands if one fits; left when the tribe has no grazer | Several camps keep a walk short and show where a tribe lives |
| Fire | A hearth of three stones once, three wood to light, one piece every twelve seconds. In its light (6 units) no hunter smells or catches a grazer and rest costs half. A fed knower heads for its fire when a hunter is in sight | One craft with an effect that can be measured |
| Know-how | A bit per craft on the creature, not a gene: taught by the parent at birth, found by a try, learned in the light of a fire of its own tribe | Knowledge in a population can be seen spreading, and can be lost. A gene would spread no faster than births and would change the brain's layout |
| A try | A delivery by a creature that does not know fire, to a camp that holds what a fire takes: it uses the three pieces and catches one time in twenty | When a failed try cost one piece, piles filled, nobody delivered, and nobody tried again: fire could stay unfound for good |
| What a creature sees | Material within its neighbor senses' reach (6 units), not at smell's reach (18) | At smell's reach every fed grazer walked to the same piece and the meadow held a tenth fewer grazers |
| Randomness | Pieces take their places from the placement stream; whether a try catches comes from a stream of its own | A change of the chance moves no piece. Without `--settle` nothing is drawn |
| With tools | `--settle` and `--tools` exclude each other for now | Both give a grazer things to carry; one pair of hands for both is a step of its own |
| Not stored | A stored generation and a code keep no know-how | The formats stay as they are; a loaded generation finds fire again |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Pieces appear in turn up to their limit, and only in a settling world | `kinetra_evo:wood and stone appear in turn up to their limit, and only in a settling world` | Targeted |
| A fed grazer gathers two pieces, founds a camp where one fits, delivers, and stops when the camp wants no more | `kinetra_evo:a fed grazer gathers two pieces, founds a camp where one fits and delivers there` (seeds 1 to 4) | Targeted |
| A try uses the wood of a lighting, catches with its chance, and the find is in the chronicle | `kinetra_evo:a try at fire uses the wood of a lighting, and catches with its chance` | Targeted |
| A fire burns its pile down at its rate and goes out; a camp is left with its tribe | `kinetra_evo:a fire burns its pile down and goes out, and a camp is left with its tribe` (seeds 1 to 4) | Targeted |
| In the light a hunter neither smells nor catches a grazer, and rest costs half; the same grazer without fire is caught | `kinetra_evo:in the light of a fire a grazer is safe from a hunter and rests at a share of the cost` (seeds 1 to 4) | Targeted |
| A fed knower heads for its fire with a hunter in sight | `kinetra_evo:a grazer that knows fire heads for the fire of its camp while a hunter is in sight` (seeds 1 to 4) | Targeted |
| Fire is learned at a fire of the own tribe only; a child is taught; pieces drop at death | `kinetra_evo:a grazer learns fire in the light of a fire of its tribe, and no other tribe does`, `…a child is taught what its parent knows`, `…a creature that dies leaves the pieces it carried where it died` | Targeted |
| A run without `--settle` is unchanged, and a settling world is the same on every platform | the recorded fingerprints of `world_tests.cpp` unchanged; `kinetra_evo:a settling world is the same from the same seed, and the recorded one on every platform` | Targeted, then CI's three compilers |
| Bad settling settings and settling with tools are refused | `kinetra_evo:invalid settling settings are refused`, `kinetra_evo_arguments:settle-tools` | Targeted, Full (`main.cpp`) |
| The program takes `--settle`, says so and sums up; a tournament refuses it | `kinetra_evo_arguments:settle`, `kinetra_evo_arguments:tournament` | Full (`main.cpp`) |
| A camp shows its ground, hearth, flame and light | `kinetra_evo_graphics:a camp shows its trodden ground, its hearth and its fire, and the fire's light around it` | Full (presentation) |
| What fire is worth | Measured with the program, reported below and in the README; not asserted | — |

## What and why

`kinetra_evo --settle` puts wood and stone in the world. Fed grazers carry them to camps of their tribe, try to light a fire there, and a try that catches teaches fire to the creature that made it. From there it spreads: to children at birth and to every grazer of the tribe that comes into the light. The window shows the pieces, each camp's ring in its tribe's color, pile, hearth and flame, a spark on every creature that knows fire, and the latest event of the chronicle; the program prints each tribe's first camp, find and fire.

Measured on 2026-12-05 with the program, seeds 1 to 8, fifteen minutes each, counted every half minute from the fifth:

| Run | Grazers, lowest to highest (mean) | Caught in the run (mean) |
| --- | --- | --- |
| Plain meadow | 103 to 119 (112) | none |
| `--settle` | 103 to 118 (113) | none |
| `--hunters demo` | 48 to 63 (56) | 2,164 to 2,695 (2,434) |
| `--hunters demo --settle` | 52 to 98 (76) | 1,221 to 2,466 (1,972) |

- Fire was found in all sixteen settling runs, after 34 to 111 seconds without hunters and 42 to 215 with them, and at the end every living grazer knew it.
- Without hunters settling costs nothing that shows. With hunters a settling meadow held more grazers on all eight seeds, and fewer were caught on seven.
- Controls from a scratch program on the same seeds: carrying without ever finding fire gave 106 grazers without hunters and 58 with them, so the gain is the fire's; lines that knew fire from the start numbered 80 with hunters.

This is the first knowledge in the lab that lives in a population and not in a genome, which is what the user asked to see more of.

Part of #263.

## Verification

Local, Ubuntu 24.04 with GCC 13:

- `ctest --preset dev -R '^kinetra_evo'` (Debug, warnings as errors): 116 of 116 passed. The same in the `headless` preset: 116 of 116.
- `graphics` preset, whole build, with offscreen SDL and software Mesa: `ctest --preset graphics -R 'kinetra_evo|kinetra_smoke:evo|kinetra_runtime|kinetra_menu|launcher'`, which holds Evo's graphics cases, the launcher's menu and runtime suites and the smoke runs: 154 of 154 passed. The launcher has no settling row, and its case that compares a row with this program's meadow still passes.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 10 runs clean. Pinned clang-format 23.1.5: clean. `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `git diff --check`: clean.
- One filmed frame of `--settle` was looked at: camps with their tribe's ring, piles, fires and their light. The first draft drew a light across the outer wall; a camp now only fits where its light stays inside.
- Pending: the pull request's CI gate on Ubuntu and both Windows toolchains, which also holds the new fingerprint to three compilers.

Measurements: 32 runs of fifteen minutes with `build-headless/kinetra_evo`, driven by a shell script kept out of the repository; the commands are in the README. The two controls came from a scratch program that links the lab's libraries and is not in this pull request.

## Review notes

Own review of the diff against `main`:

- Dropping tool stones at death is no longer guarded by `settings_.tools`: without tools a creature holds none, so the call does nothing, and the recorded fingerprints confirm it.
- The refusal of `--settle` with `--tools` first came from the world's validation, after the program had printed its opening lines; it is now checked with the other arguments, and the world still refuses the pair for callers that are not the program.
- The scenario tests first held on one seed only. They now loop over four seeds and wait for a state (a camp, a fire, a hunter) instead of a fixed time.
- The README first said every run ended with four to seven camps; with hunters it is three to six, and the sentence now says three to seven.

Limits, all in the README's open points: stone has no use after the hearth; every fed grazer works, so evolution does not yet decide who builds; with hunters the gain differs much between seeds (52 to 98 grazers), because fires go out where few grazers are left to carry; the launcher has no row for a settling meadow; know-how is not stored.

Sessions: https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

---
_Generated by [Claude Code](https://claude.ai/code)_
