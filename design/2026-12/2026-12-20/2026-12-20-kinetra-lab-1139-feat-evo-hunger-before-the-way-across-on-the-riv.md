# feat(evo): hunger before the way across on the river map

*Pull request [SMB-M87/Kinetra-Lab#1139](https://github.com/SMB-M87/Kinetra-Lab/pull/1139), merged 2026-12-20 from `feat/1127-evo-hunger-before-ford`.*

## Problem

On the river map, ACROSS made a trip better but cost lines: 3 of 10 died out against 1 in the control (#1119's findings, rule 1). `World::attractor_near` asks `settle_target` before food, and the way across (`World::way_across`) sits in `settle_target`, so a hungry grazer that knows ACROSS still walked to the far bank.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where hunger is checked | In `World::way_across`, on the trip out only: an empty-handed grazer that knows ACROSS takes the way across only when fed. A grazer carrying stone back is not held. | The outward trip is the one that starves a grazer; bringing stone home ends near the camp and its food. |
| The threshold of "fed" | `energy >= breed_energy × mass` (the energy a grazer needs to breed), without the diligence discount `can_settle` uses | A trip is 15 to 25 s; a grazer that could breed has the reserve for it. A diligent grazer settles at a lower energy, but the trip across is the one place where that discount killed lines. |
| Rule 2 of #1119's findings (trips before and after the camp knows a ford) | Not in this pull request; proposed as #1138, without a version | The brief: if the rule does not move the measurement, propose the next rule rather than widen this one. |

For the version's text: should the threshold be lower (say the energy a grazer works at, `birth_energy × mass × 0.65`), so that fed grazers cross more often and ACROSS keeps its better trip? This pull request takes the stricter bar, because the measurement asked first for no lost lines.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A hungry grazer who knows ACROSS goes for food first, a fed one still takes the way | `river_tests.cpp`: "a hungry grazer who knows ACROSS goes for food before the way across" (a fed copy of a grazer heads for its ford; the same grazer at 90% and 10% of the bar does not). Fails without the rule (2 of 3 assertions). | Targeted |
| ACROSS no longer costs lines | Ten seeds, before and after, `ford.py` and `pace.py` | Measurement |
| The rest of Evo unchanged | `ctest --preset dev -R '^kinetra_evo'`, graphics preset | Targeted |

## What and why

Closes #1127
Closes #1142

A grazer that knows ACROSS now walks to the far bank for stone only once it is fed; a hungry one eats first.

**The measurement** (Release build, 600 s, `observe_seeds.py --seeds 1-10 -- --graduates --settle --one-founder --habitat river`, with and without `--no-across`; before: `origin/main` at the branch point, after: 890754af):

| | ACROSS, before | ACROSS, after | Control (`--no-across`), before = after |
| --- | --- | --- | --- |
| Ford learned (`ford.py`) | 0 of 10 | **0 of 10** | 0 of 10 |
| Lines that died out | 3 of 10 (seeds 5, 6, 2 at 90, 272, 480 s) | **1 of 10** (seed 5, at 90 s) | 1 of 10 (seed 5, at 90 s) |
| Mean living at 600 s | 13.3 | **26.9** | 18.5 |
| Trips in all | 128 | 107 | 103 |
| Trips by grazers who knew ACROSS | 103: directness 0.77, 15 s, 81% narrow | 78: directness 0.60, 23 s, 55% narrow | — |
| Trips by grazers who did not | 25: 0.65, 23 s, 68% narrow | 29: 0.59, 36 s, 62% narrow | 103: 0.58, 25 s, 50% narrow |
| FIRE before the first night / HUT within 600 s / FIELD | 9 / 8 / 7 of 10 | 9 / 9 / 9 of 10 | 9 / 9 / 7 of 10 |

- **Lines:** done. With ACROSS no more lines die out than in the control (1 against 1, the same seed, before any trip), and ACROSS lines now end with more grazers than the control's.
- **The ford is still not learned:** 0 of 10, before and after. The rule does not move that measurement.
- **The trip got worse:** a knower's trip now has the control's directness (0.60 against 0.58) and is no faster. A plausible cause: a grazer now starts the trip where it got fed, not from its camp, and the fewer fed grazers make fewer trips. #1138 measures trips before and after the camp knows a ford (rule 2), and asks where a trip starts.
- The control is identical before and after, as it must be: the rule only acts when a grazer knows ACROSS.

For the writer at the merge: this table and the three points go to `Evo-findings.md` under *The river and its fords* (rule 1 done), the threshold to `Evo-decisions.md`.

**Rides along: #1142, the green circle at the screen's corner.** The user saw a green circle at 0,0 of the screen in Evo's web build. It is the hand's preview ring (Food tool, `draw_hand_preview`): Kinetra's `Input::mouse` starts at (0,0) and touch never moves it, so before the mouse moves, and always on a touch screen, the ring sat at the corner, in every habitat. It is now drawn only for a pointer with a position (no touch seen, a mouse off (0,0)). The presentation test "the hand's ring waits for a pointer" counts 97 green ring pixels without the fix, 0 with it. Evo's code; the engine's `Input` has no "the mouse has a position" flag, which would be the cleaner signal.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`: rows of more than one area since the #1142 commit; the check subagent raised it)

- `verify_impact.py --run`: check_docs, check_copies, check_comments, dev build passed; `ctest --preset dev -R '^kinetra_evo'` passed after building `kinetra_evo_explain_tests`, which the impact row does not build (reported `NOT_BUILT` first).
- `check_math.py --base origin/main`: nothing new. clang-format 23 clean; `tidy_changed.py`: 2 files clean.
- Graphics preset: built, `ctest --preset graphics -R '^kinetra_evo'` 604 of 604 passed.
- The measurement: above.

## Review notes

Check: Targeted check subagent on 2f1a4eba, 104k tokens, approve; 3 tests added (the trip home with stone, the far bank, hungry knower = non-knower); then raised to Full for #1142. Tester session: 2 tests (the mass in the fed bar; the ring follows a moved mouse and hides after a touch), no bug found. The Windows jobs were red on 2f1a4eba because the ring test assumed the pointer starts at (0,0); fixed in 92cd2c40 (the test warps the mouse).

### For the next worker

- `observe_seeds.py` takes `--program`: copy each build's `kinetra_evo` aside before measuring, and never edit sources while the release build runs (my first "before" binary picked up the edit).
- Grazers seldom reach `breed_energy × mass` by themselves, so the test sets a copy's energy instead of waiting for a fed grazer.
- The impact row for Evo misses `kinetra_evo_explain_tests`; ctest reports it as `NOT_BUILT`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoHpu7d3WyJ8f8tqBE) · [tester](https://claude.ai/code/session_01PNJvEkmm5XeVbE78Kq4HxQ) · [reviewer](https://claude.ai/code/session_01PNJvEpycaqWKfJKVtZZr4t) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEkHN3AuRVNDbHFQgzM)

Effort: 69.3k tokens written (≈ 107 pages) · 25.3M read · $8.58 at 2026-12 prices, 03:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoHpu7d3WyJ8f8tqBE","role":"worker","written":69262,"read":25293938,"usd":8.579,"model":"opus","at":"2026-12-20T03:38:32Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
