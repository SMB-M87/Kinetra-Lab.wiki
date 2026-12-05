# feat(evo): the Evolution lab's first slice: creatures that learn from Demo and evolve

*Pull request [SMB-M87/Kinetra-Lab#507](https://github.com/SMB-M87/Kinetra-Lab/pull/507), merged 2026-12-05 from `feat/evo-lab-first-slice`.*

## Problem

The Evolution lab (#263) did not exist. The user decided on 2026-12-05 that its creatures first learn by imitating the AI of the other labs and then evolve, that the agent decides the design itself, and that the lab touches nothing else. This is the first slice: something that runs headless and shows that imitation carries over.

**Goals:** a seeded headless world of creatures with a small network; one imitation source, watched without changing its lab; tests; a program that shows a run. **Non-goals here:** the window, recordings and stored generations, the schools at Dotio and i4sim, the launcher, the capture tool and the release zip.

## Decisions

Made by the agent, as #263 leaves them to it.

| Decision | Choice | Why |
| --- | --- | --- |
| Name | Folder `labs/evo`, targets `kinetra_evo*`, namespace `evo` | Short and free in both repositories |
| What a creature perceives | 21 numbers without a unit in its own frame: direction and nearness of its *attractor*, speed, hunger, and per octant the nearest moving body and the nearest fixed surface | Demo, Dotio and i4sim use different lengths and speeds; shares of a radius, a top speed and a largest acceleration make their agents comparable with a creature |
| One description for creature and teacher | `evo::Sensor` and one `evo::sense()` for both | A creature can only learn what a teacher does if both perceive in the same terms; one function rules out a difference between school and meadow |
| The attractor | Food for a creature, the next waypoint of its route for a teacher | It turns "walk your route past the others" into "find food past the others" without any teacher ever seeing food |
| What a creature does | An acceleration in its own frame, held for a tenth of a second | That is what can be read off a teacher from outside: the change of its velocity over that time |
| How teachers are watched | Live, from outside, through the lab's public headless interface, in a target of its own (`kinetra_evo_school`) that links Demo's logic privately | No lab changes and no recorded file can go stale. The price: lessons follow Demo's behavior, so no test pins them to exact values. It is an exception to "applications never include each other's headers", written into the agent guide and kept to that one target |
| First teacher | Demo's showcases Crossing, Doorway, Bottleneck, Swarm and Chaos | Demo's `Simulation` runs headless as it is and its agents expose their route. Circle and Corridor were measured and teach worse foragers (about 100 and 50 pieces of 420 against 330 to 390) |
| The network | Fixed, 21-12-2, squashing with `x / (1 + |x|)` | Fixed can be taught by gradient descent; that squashing needs no C library function, so a brain decides the same on Linux and Windows bit for bit, which `tanh` would not |
| Evolution | No fitness function: food gives energy, four units give a mutated child, zero energy or 90 seconds of age is death | The issue's proposal, kept: it makes a world to watch, not an optimizer |
| No angles | A body's direction is a unit vector, a sector is found by comparing coordinates | No trigonometry at all in the lab, so nothing for the mathematics check and nothing that rounds differently per platform |
| Brain and genome stay in Lab | For now | They hold no game rule and may move to Kinetra with a second user; until then they change too often |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A brain decides within bounds, learns, mutates and follows its seed | `kinetra_evo:` brain cases | Targeted |
| The senses: sectors, body frame, gaps, the same in a turned and moved scene | `kinetra_evo:` senses cases | Targeted |
| The meadow is deterministic, here and on CI's Windows compilers | The same seed twice, a copy, and a recorded fingerprint | Targeted, then CI |
| The meadow's rules: walls and rocks, the account of births and deaths, starving, a child's inheritance, rescue, refused settings | `kinetra_evo:` world cases | Targeted |
| Demo is watched without being changed, deterministically | The same lessons twice; Demo's own suites in CI stay as they are (no file of Demo is touched) | Targeted, then CI |
| Imitation carries over | A pupil's error drops to under a third, and it eats more than before school, and more than 250 of 420 | Targeted |

## What and why

Adds `labs/evo`, the first slice of the Evolution lab. Part of #263.

- `kinetra_evo_logic` (on `Kinetra::Simulation` only): `Brain`, `sense()`, `teach()` and `World`, the meadow.
- `kinetra_evo_school`: `watch_demo()` turns the steering agents of a Demo showcase into lessons.
- `kinetra_evo`: schools a founder, runs a meadow and prints its census; `--unschooled` for comparison.

What there is to see, seed 1:

```text
School: 28877 lessons from Demo, error 0.2230 before and 0.1049 after
   seconds creatures      food  mean gen   max gen    energy    births   starved      aged     eaten   rescued
         0        48       160      0.00         0      2.00         0         0         0         0         0
        60       157        26      2.11         6      1.63       199        90         0       965         0
       120        98        30      4.64         8      2.03       303       215        38      1801         0
       300        95        38      9.05        13      1.96       627       423       157      4313         0
```

Measured once, to choose the curriculum: thirty copies of a brain, one minute, 420 pieces of food on offer, no birth or death.

| Brain | Pieces eaten (seeds 1 to 3) |
| --- | --- |
| Pupil of Crossing | 385, 394, 393 |
| Pupil of Chaos | 375, 368, 372 |
| Four random brains | 209 to 242, 20 to 27, 15 to 20, 8 to 16 |
| A brain of zeros | 11 |

**Outside the lab's folder**, the minimum a new lab needs: `add_subdirectory(evo)` in `labs/CMakeLists.txt`; a row in the root README's table, in `labs/README.md`, in `docs/README.md` and in the agent guide's functionality index; the school's exception in the agent guide's boundary rule; five lines in the architecture's diagram; a row in the impact table, which its own test requires for a new suite. No file of Demo, Dotio, i4sim, `labs/shared`, the launcher, the tools' code or Kinetra changed.

## Verification

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` | passed, warning-free |
| `ctest --preset dev -R '^kinetra_evo'` | 30 of 30 passed, 4 s |
| `ctest --preset dev -R kinetra_verify_impact` | passed |
| The same suite in the `release` preset | passed, the same fingerprint as Debug |
| `python3 tools/tidy/tidy_changed.py --base origin/main` | 9 runs clean |
| `python3 tools/math_check/check_math.py --base origin/main` | nothing new |
| `python3 external/Kinetra/tools/check_docs.py`, `check_copies.py`, `check_test_input.py labs/evo/tests` | passed |
| CI's gate on head `911fa79`: build and tests on Ubuntu, clang-tidy, Windows UCRT64 (GCC) and CLANG64 | passed; the recorded fingerprint holds on all three compilers |

## Review notes

- The recorded fingerprint in `world_tests.cpp` is what holds the three compilers to one result; it uses no lesson of Demo, so a change of Demo's steering does not move it.
- The school's test does depend on Demo's behavior, with wide margins (an error under a third, more than 250 of 420 pieces where 390 was measured). A large change of Demo's steering can still fail it; that is the price of watching live, and the test says so.
- Creatures pass through each other, and neighbors are sensed by position only; both are open points in the lab's README.


---
_Generated by [Claude Code](https://claude.ai/code)_
