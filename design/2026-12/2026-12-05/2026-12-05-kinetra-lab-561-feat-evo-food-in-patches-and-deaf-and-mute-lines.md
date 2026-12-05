# feat(evo): food in patches, and deaf and mute lines to measure what calls are worth

*Pull request [SMB-M87/Kinetra-Lab#561](https://github.com/SMB-M87/Kinetra-Lab/pull/561), merged 2026-12-05 from `ccr-6821ee78-sc1qfp`.*

## Problem

Issue #263 has one step of Evo's own list still open: *calls that pay*. Calls exist since #521, and its measurement found no benefit, but two things were missing to say more:

- **A world in which a call could carry news.** Food grows at any free point and a creature smells it from 18 units, farther than the 12 units it hears (`labs/evo/include/evo/world.h`, `smell_ranges` and `SenseRange::hearing_radii`). The README named *food in patches* as what might change that.
- **A measure that can see a benefit.** #521 counted the living in a hearing and in a deaf meadow, with temporary switches that were never committed. Food limits a meadow whatever its creatures do, so that count cannot tell a useful call from noise.

Goals:

1. Food can grow in patches that keep moving, in every habitat, seeded, without changing a run that has none.
2. A line of descent can be made deaf or mute from the command line, as a control, so the measurement is repeatable with the program itself.
3. Measure what calls are worth in the open meadow and among patches, and write down what holds across seeds.

Non-goals: giving a call a meaning, changing the senses or the brain's layout, a row in the launcher.

## Decisions

Made by the agent, as the issue leaves them to it.

| Decision | Choice | Why |
| --- | --- | --- |
| What a patch is | `WorldSettings::food_patches` round patches of `patch_radius`; a piece for each patch in turn, at the same `food_per_second` and `food_limit` | Total food stays the same, so a run with patches compares with one without |
| A patch moves | After `patch_pieces` pieces (160, about half a minute) it wilts, leaves its pieces and sprouts at a random free point; the patches start a share of a life apart | A patch that stayed would be camped on for good. One that moves keeps asking where the food is, which is the news a call could carry |
| The patch regime | `--patches` is `with_patches()`: three patches, smell at one sense range (6 units), hearing at 80 body radii (40 units) | A creature must hear others before it smells food, or a call tells it nothing its nose does not. Harder regimes were tried and dropped: with two patches and half the smell, three of every fourteen pieces stayed uneaten, founders walked in some 350 times in eight runs, and hearing gained no more |
| Without patches nothing changes | Food at the start and later pieces go through one `grow_piece()`, which takes the old draws when there are no patches | The recorded fingerprint and every earlier measurement stand |
| The control | `enum class Handicap { none, deaf, mute }` on `Founder` and `Creature`, inherited like the tribe. Deaf: the three hearing senses are zero. Mute: `Action::call` is zero, so nothing is paid | The twin has the same genome and the same code, so a duel differs in hearing or voice alone. A gene would change the brain's layout and break every shared code |
| Whose handicap | `--handicap deaf\|mute`: in a duel the second creature's line, in any other run every creature | The twin duel shows what a brain makes of calls as it is. A whole run without hearing gives lines that never leaned on it |
| Not stored | A code and a stored generation do not keep a handicap | It is a property of an experiment, not of a creature; the file format and the code stay as they are |
| In the window | A patch is a disc of richer ground under its food | A freshly sprouted patch is empty; without the ground it would not show |

Tried and dropped, not in this pull request: hearing the *sum* of all calls instead of the loudest one, so that a crowd is louder than a creature. Hearing worlds did no better than deaf ones with it either (eight seeds, 30 minutes), so the senses stay as they were.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Food grows only inside its patches, in turn; a patch moves exactly when it has grown its pieces, clear of rocks and walls, and leaves its pieces | `kinetra_evo:food in patches grows inside them, and a patch that has grown its pieces sprouts elsewhere` | Targeted |
| Patches in a maze keep food off the walls; the regime is valid in every habitat; bad patch settings are refused | `kinetra_evo:patches in a maze…`, `…the patch regime changes…`, `…invalid settings…` | Targeted |
| A run without patches is unchanged, and a patch world is the same on every platform | `kinetra_evo:a seeded meadow is the recorded one on every platform`: the old fingerprint unchanged, a second one for `with_patches` | Targeted, then CI's three compilers |
| A deaf creature hears nothing beside a listener that hears the same caller; a mute one makes no call and pays for none | `kinetra_evo:a deaf creature hears no call and a mute one makes none` | Targeted |
| A line keeps its handicap through births and rescues | `kinetra_evo:a line keeps its handicap through births and rescues` | Targeted |
| The program takes `--patches` and `--handicap`, alone, in a duel and (patches) in a tournament, and refuses an unknown handicap and a handicap in a tournament | `kinetra_evo_arguments:patches`, `:handicap`, `:handicap-unknown`, `kinetra_evo_duel`, `kinetra_evo_arguments:tournament` | Full (`main.cpp`) |
| A patch shows in the window | `kinetra_evo_graphics:a patch shows as richer ground under its food` | Full (presentation) |
| What calls are worth | Measured with the program, reported below and in the README; not asserted | — |

## What and why

`kinetra_evo --patches` grows food in three patches that wilt and sprout elsewhere, and `--handicap deaf|mute` takes hearing or the voice from a line. Together they answer the open question of #263 with the program itself. The answer is no, not yet, and it is sharper than before:

- **Patches feed more creatures on the same food**: 149 to 179 grazers against 104 to 125 (seeds 1 to 8, 30 minutes, counted from the tenth). A creature at a patch moves less: 0.37 of its top speed and 0.083 units of energy a second, against 0.62 and 0.110.
- **A whole world without hearing holds as many**: meadow 116 hearing and 109 deaf on average, patches 163 and 164.
- **An evolved brain leans on what it hears.** A champion after 15 minutes against its own twin, 36 duels per row:

  | | Champion wins | Twin wins | Level |
  | --- | ---: | ---: | ---: |
  | Meadow, twin as it is | 17 | 19 | 0 |
  | Meadow, deaf twin | 27 | 9 | 0 |
  | Meadow, mute twin | 27 | 9 | 0 |
  | Patches, twin as it is | 20 | 15 | 1 |
  | Patches, deaf twin | 22 | 14 | 0 |
  | Patches, mute twin | 19 | 15 | 2 |

- **But a line that never heard does as well.** Champions of runs with and without hearing, 24 seeds, two duels each: in the meadow the hearing line won both duels 9 times and the deaf line 11 times; among patches 8 and 7.

So calls are a habit of the brain, not a profit, and food in patches alone does not change that. The README's open points name what may give a caller a reason. The step stays open in #263; this pull request is part of it.

Part of #263.

## Verification

Local, Ubuntu 24.04 with GCC 13:

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_evo_(arguments:|generations$))'`: 103 of 103 passed (Debug, warnings as errors).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'` with offscreen SDL and software Mesa: 9 of 9 passed. `ctest -R '^kinetra_evo'` in the `headless` preset: 103 of 103.
- Each of the two code commits was built and tested on its own in the `headless` preset: 99 and 103 passed.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 6 runs clean. Pinned clang-format 23.1.5: clean. `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `git diff --check`: clean.
- One filmed minute of `--patches` was looked at: three patches of richer ground, each with its crowd.
- `main` moved while this was written (the launcher's Rift rows, #557), so it is merged into the branch; two conflicts, both resolved by keeping both sides. On the merged head: the `dev` run above again, 103 of 103, and in the `graphics` preset the Evo graphics cases, the launcher's menu and runtime suites and the Evo and launcher smoke runs, 44 of 44. The launcher's Evo rows have no patches, and its case that compares a row with this program's meadow still passes.
- Pending: the pull request's CI gate on Ubuntu and both Windows toolchains, which also holds the new fingerprint to three compilers.

Measurements, all on 2026-12-05 with `build-headless/kinetra_evo`: 32 runs of 30 minutes, 96 runs of 15 minutes for the champions' codes, and 312 duels of ten minutes, driven by a shell script kept out of the repository. The commands are in the README. The speed and energy figures, the harder regimes and the summed hearing came from a scratch program that links the lab's libraries; neither it nor the summed hearing is in this pull request.

## Review notes

Own review of the diff against `main`:

- The comment on `validate()` named a rule the code does not have (room beside the largest rock); it now states the two rules that are checked. The regime's constants now carry what they were measured against.
- The stagger of the patches multiplied two `int`s; it is computed in 64 bits.
- A first draft of the README said a duel between two copies is decided by its seed in the same way for most brains. The duel results did not show that, and the sentence was replaced by what they do show.
- A third handicap, deaf and mute at once, was built for the measurements and removed: the duels did not need it.

Limits: `--patches` also shortens a hunter's smell of prey, which was not measured. A patch world crashes now and then: two of eight runs needed founders once, and three of 108 patch duels ended with nobody. A handicap cannot be given to tribe 0 of a duel. All are in the README's open points.

Sessions: https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

---
_Generated by [Claude Code](https://claude.ai/code)_
