# feat(evo): diligence, a trait that evolves, and whether work pays

*Pull request [SMB-M87/Kinetra-Lab#564](https://github.com/SMB-M87/Kinetra-Lab/pull/564), merged 2026-12-05 from `ccr-6821ee78-sc1qfp`.*

## Problem

On 2026-12-05 the user asked for creatures that **learn more**, because since the first version little evolution showed (#263). Settling gave a tribe know-how that spreads within minutes (#562, #563), but that is learning, not evolution: every fed grazer worked from the same 1.3 units of energy, so nothing a line inherited decided how its camps fared. The issue lists the step: *how much a line works as a trait it inherits, so that evolution shows whether work pays*.

Goals:

1. How much a grazer works is inherited with small changes, and can be watched as it evolves.
2. A control: the same world with the trait fixed, so the trait's effect can be measured.
3. An answer, across seeds, to whether work pays.
4. A run without `--settle` is unchanged, and so is a settling run with the trait fixed.

Non-goals: a rule that makes work pay the worker (an open point below), stores and roads, industry, a growing world, portals, a row in the launcher, a new version.

## Decisions

Made by the agent, as the issue leaves them to it.

| Decision | Choice | Why |
| --- | --- | --- |
| What the trait is | **Diligence**, from 0 to 1: a grazer works while it holds at least `breed_energy × (1 − diligence)`. At 0 never, at 1 however hungry | The energy to work from is the one thing a fixed job needs decided, and it was a constant. A founder's 0.675 gives the 1.3 units of before, bit for bit |
| Where it lives | A number on the creature beside its brain, inherited like the tribe. Not in the genome, a creature code or a stored generation | The brain's layout, every stored generation and every shared code stay as they are |
| How it changes | A child's is its parent's plus a normal step, standard deviation 0.05 (`--drift X`), kept within 0 and 1. Founders, also rescued ones, have `--diligence X` (0.675) | Small steps, and a trait that moves within the minutes a viewer watches. Nothing scores it: only births select |
| Default | It evolves; `--drift 0` fixes it | The user asked for evolution that shows. The fixed world stays one option away as the control |
| Randomness | The steps come from a stream of their own, and none is drawn with a drift of zero or without `--settle` | Brains mutate the same with and without drift, and the worlds recorded before stand |
| What is shown | The mean in the window's lines, and mean, lowest and highest in the program's summary | One number that a viewer can see move |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A grazer works from the energy its diligence sets | `kinetra_evo:a grazer works from the energy its diligence sets` | Targeted |
| A child's diligence is its parent's changed by a step, within the bounds; without drift every line keeps the founders'; the census counts it | `kinetra_evo:a child has its parent's diligence changed by a step, and with no drift every line keeps it` (drifts 0, 0.05 and 0.6) | Targeted |
| With a drift of zero a settling world is the one of #563; with drift it is the same on every platform | the two fingerprints recorded in #563 unchanged, and a third with drift, in `kinetra_evo:a settling world is the same from the same seed, and the recorded one on every platform` | Targeted, then CI's three compilers |
| A run without `--settle` is unchanged | the recorded fingerprints of `world_tests.cpp` unchanged | Targeted |
| Bad diligence settings are refused | `kinetra_evo:invalid settling settings are refused` | Targeted |
| The program takes `--diligence` and `--drift`, sums diligence up, and refuses them alone or out of range | `kinetra_evo_arguments:diligence`, `:drift-alone`, `:diligence-high`, `:drift-negative`, `:settle` | Full (`main.cpp`) |
| Whether work pays | Measured with the program, reported below and in the README; not asserted | — |

## What and why

`kinetra_evo --settle` now lets how much a line works evolve. Each grazer has a diligence that it passes to its children with a small random change; the window shows the mean, and the program prints mean, lowest and highest at the end.

Measured on 2026-12-05 with the program, seeds 1 to 8, thirty minutes each with the whole ladder, counted every half minute from the fifth. Grazers are the mean of the eight seeds, without hunters and with `--hunters demo`:

| Founders' diligence | Grazers when it is fixed (`--drift 0`) | Grazers when it evolves | Diligence after thirty minutes, without hunters | With hunters |
| --- | --- | --- | --- | --- |
| 0.3 | 130 and 78 | 122 and 71 | 0.05 to 0.10 (0.08) | 0.06 to 0.38 (0.18) |
| 0.675 | 135 and 101 | 131 and 84 | 0.07 to 0.85 (0.34) | 0.04 to 0.55 (0.23) |
| 0.95 | 131 and 110 | 131 and 98 | 0.09 to 0.80 (0.44) | 0.26 to 0.80 (0.50) |

- **Work pays the tribe.** With hunters and a fixed diligence, diligent grazers numbered 110 and lazy ones 78, more on seven of the eight seeds, with half as many caught.
- **Work does not pay the worker.** When diligence evolves it falls from every start: 45 of the 48 runs ended below their founders' value. A fire shelters every grazer in its light and a field feeds whoever eats there, so the one that leaves the carrying to others has the same and more time to eat.
- **And the meadow pays.** With hunters, lines that grew lazier from 0.675 numbered 84 where the same lines held to it numbered 101, fewer on seven of the eight seeds, with 35 of 48 fires burning at the end against 53 of 53.

It is the commons, found by the creatures and not written into a rule: a tribe is better off when all work, and inside a tribe the one that works less has more children. That is the evolution the user asked to see, and it comes with an honest cost: by default a settling meadow with hunters now holds fewer grazers over a long run than with the trait fixed.

Part of #263.

## Verification

Local, Ubuntu 24.04 with GCC 13:

- `ctest --preset dev -R '^kinetra_evo'` (Debug, warnings as errors): 132 of 132 passed. The same in the `headless` preset: 132 of 132.
- `graphics` preset, whole build, with offscreen SDL and software Mesa: `ctest --preset graphics -R 'kinetra_evo|kinetra_smoke:evo|kinetra_runtime|kinetra_menu|launcher'`: 171 of 171 passed.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 6 runs clean. Pinned clang-format 23.1.5: clean. `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `git diff --check`: clean.
- Pending: the pull request's CI gate on Ubuntu and both Windows toolchains, which also holds the new fingerprint to three compilers.

Measurements: 96 runs of thirty minutes with a copy of `build-headless/kinetra_evo`, driven by a shell script kept out of the repository; the commands are in the README. A scratch program on the same seeds gave the same end values.

## Review notes

Own review of the diff against `main`:

- The threshold moved from `birth_energy × 0.65` to `breed_energy × (1 − 0.675)`. Both are the same float, 1.2999999523, and the two fingerprints of #563 stand with a drift of zero, which is the proof.
- The README's table of what the crafts are worth was measured with every line as diligent as the founders. It now says so and its commands carry `--drift 0`; the numbers are unchanged, because that world is.
- The window's line of know-how shows the mean diligence where it showed the tries; the tries stay in the program's summary.
- A hunter keeps the founders' diligence and takes no step; it never works.
- Not covered by a test: the window's line.

Limits, in the README's open points: nothing yet makes work pay the worker (a share of what it brings, a hut of its own, a field for the sower's kin first), so a long run with hunters loses fires; diligence is not kept in a code or a stored generation.

Sessions: https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

---
_Generated by [Claude Code](https://claude.ai/code)_
