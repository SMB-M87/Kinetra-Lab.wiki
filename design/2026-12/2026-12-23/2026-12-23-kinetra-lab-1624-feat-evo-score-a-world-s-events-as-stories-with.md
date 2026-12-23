# feat(evo): score a world's events as stories, with a place and a subject

*Pull request [SMB-M87/Kinetra-Lab#1624](https://github.com/SMB-M87/Kinetra-Lab/pull/1624), merged 2026-12-23 from `feat/647-stories`.*

## Problem

A documentary camera for Evo (#647, plan in #1620) needs to know which moment is worth showing, and where it is. The world tells what happened, but not where or to whom: a chronicle event and a death hold no place. This is step 1 of three, without a window: every event, birth and death of a run becomes a *story* with its place, its subject and a score. The camera and the captions are step 2.

## Decisions

The plan's decisions hold, except where this table says otherwise.

| Decision | Choice | Why |
| --- | --- | --- |
| Which camp an event is about | The camp whose state changed in that tick, found by comparing every camp with one tick earlier | A tribe can have several camps, so its number is not enough |
| Who did it | The founder of a camp, the finder of a craft, the bringer of the first stone across and the first to see a place are named. For a fire or a building only the place is told | The world does not record who lit or built it, and nothing is guessed |
| Who found a craft | At each camp that newly shows the craft, only the first grazer that learned it there can be its finder. It is named when nobody else could have started it there: not the hand, and no grazer that already knew the craft and had its turn earlier. It is also named when there are as many such camps as finds | Grazers that learn from a fire or a building of the same tick are pupils. If the world cannot tell which camp the finder was at, the story has no subject, and its place is that of a grazer that learned the craft in that tick, which may not be the finder's |
| Which hunter | Of the hunters that ate in that tick, the one nearest to the prey, and none for more catches than it ate | Where several hunters eat in one tick, the world records how many each ate, not whom, so the nearest is a guess. Checked against the true hunter in crowds of 60 grazers and 20 hunters: 2 of 1200 catches named the wrong one, and 8 to 10 of 3302 to 4803 where creatures also breed. Carcasses and growth (#1649) do not change that |
| **Added to the plan:** an event in the tick in which its tribe dies out and its camps go | It is told, but no camp is left to look at. A founded camp is told at a grazer that carried enough and stood far enough from other camps; a craft at a grazer that learned it at a camp; a fire, a building and a first crossing at the center of a camp of the tribe where a loaded grazer stood. A founder or finder is named only when no other grazer could have done it; the bringer of a crossing is not named | The camp's last state is not recorded. The place is always the tribe's, but it can be another grazer or camp than the real one when several fit (counts under *Verification*) |
| **Exception:** what died before anybody saw it | A creature set down between two ticks that dies in its first tick has no known place, so its death is not told. A named line whose first member dies so is told with the next member that lives; a whole line that dies so is not told. Both still count for "first" and for rarity | A place would be made up. A creature that a hunter caught is still told, at its hunter (by reading; no test holds this) |
| "First", rarity and names | "First" counts per craft and per region; rarity counts per kind. A named parent or prey doubles the score too, and two names double it once | A second craft is a first time of its own, but no rarer as a kind of story |
| First `observe`, also in the middle of a run | It only looks: it tells nothing, takes "first" from the whole chronicle and the world's counts, and rarity from the chronicle's last 300 s | One tick earlier is unknown, so a place would be a guess. Earlier births and deaths have no recorded tick, so their rarity starts at zero |
| A gap, or another world | The same as a first `observe`, so it must run after every tick. Another world is noticed by its seed, by a clock that is not at the next tick, by a shorter chronicle, or by another event where the last told one stood. **Two worlds of one seed that agree on all of these are not told apart: whoever restarts or loads a world must call `clear()`** | No other recorded fact is compared, so the contract is `clear()`, not recognition |
| **Changed from the plan:** drama of ordinary lives | Birth 4 (was 2), starved 1 (was 3); old age stays 2. Fire out 3 (was 4) | With the plan's numbers a starvation won 80% of the stretches in the large world with 48 founders, and a birth almost none. A newborn can also be followed; the dead cannot |
| **Added to the plan:** a named line that walks in | A story of its own, drama 4, always counted as named | The plan names it as an exception but gave it no kind or number |
| Carcasses and growing up (#1649) | No kind of story of their own. `stories.cpp` needed no change: a meal from a carcass does not raise `eaten`, so it makes no hunter a catcher; a young body differs in size, speed and the energy it can hold, not in what a story reads; carcasses decay after the camps' work and write no event | The plan adds none. The new tests below run with both on |
| Seam for #639, #640 and #641 | A row in `rules` and a recogniser per kind. None is added for them now | As planned. A new `EventKind` without a story does not compile, because the switches have no default. The number of kinds comes from the enum's last entry `count`, so a new kind without a row does not compile either |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every story is an event of the run, and every event, birth and death is told once | After every tick, compared with the chronicle, the deaths and the new creatures: the open world, a settling world, a river line and small worlds | Targeted |
| Place and subject are right | Compared with the world one tick earlier: camps, crafts, fires, nights, catches, the crossing, a place in sight. A world that raises a hut, a field, a kiln, an engine and a mine; two huts in one tick; a crossing while an older grazer carries another stone | Targeted |
| The drama of each kind | All 16 numbers of the decision, written out | Targeted |
| The last tick of a tribe | The same world, once with a lifespan that ends in that tick and once living on: same events, a named subject is the true one, and the same for a watcher that begins one tick before | Targeted |
| What nobody saw | A line that loses its first member, or all of them, in its first tick | Targeted |
| Rarity, first time, name, many children, fading | The score is worked out again in the test for each story | Targeted |
| "First" is true in a stored world | The open world, begun at second 600 | Targeted |
| The stories stay true with carcasses and growth on | The same comparison after every tick, in a crowd that breeds, in a settling world and in a line the night takes. Each carcass laid in the tick has its story within one creature radius, and hunters ate as often as there were catches | Targeted |
| A craft names its finder, or nobody | A fire the hand lit, a building raised at another camp in the same tick, and a tick in which the world cannot tell | Targeted |
| Another world starts anew | Another seed, and the same seed with another last event; each at the same tick and one tick later | Targeted |
| The world is unchanged | Its stored text after 6 s in the open world and 35 s in the settling one, with and without `Stories` | Targeted |

## What and why

Part of #647, which step 2 closes. New: `Stories` in `labs/evo/include/evo/stories.h`. Nothing uses it yet, so no viewer sees a change.

**What the scores choose.** For each stretch of 10 s, the kind of the highest-scoring story; 1200 simulated seconds per run, a Release build:

| | Open world of the release | Large world, one founder | Large world, 48 founders | Settling meadow |
| --- | --- | --- | --- | --- |
| Seeds | 4, stored at second 600 | 1 to 4 | 1 to 4 | 1 to 4 |
| Stretches without a story | 0% | 1.0% | 0% | 0% |
| Won by a chronicle event or a catch | 87% | 49% | 16% | 29% |
| Won by a birth / old age / starvation | 11 / 3 / 0% | 25 / 16 / 9% | 57 / 24 / 3% | 35 / 23 / 13% |
| The same with the plan's numbers | 0 / 2 / 12% | 8 / 24 / 18% | 1 / 3 / 80% | 2 / 7 / 63% |
| Same kind as the stretch before | 31% | 29% | 59% | 45% |
| `observe` per tick, beside the tick itself | 0.55 of 73 µs | 0.18 of 18 µs | 0.90 of 144 µs | 0.96 of 154 µs |

All 902 chronicle events of these runs got a place, and the choices were the same on a later head; they were not measured again after #1649 was merged in. The costs in the table were measured on `25084a4ad`; the current ones, and those with carcasses and growth, are under *Verification*. The large world with 48 founders stays dull: 84% of its stretches show only ordinary lives.

Worlds and command: the open world is `labs/evo/worlds/open.world`; one founder is `World{regions_settings(), seed, graduate_founders(stored_schools())}`; the other two were stored after 1 s with `kinetra_evo --seed N --graduates --settle --habitat regions --seconds 1 --save-world FILE` and `kinetra_evo --seed N --settle --seconds 1 --save-world FILE`. A throwaway program outside the repository ran them: `measure 1200 open.world`, `measure 1200 one:1 one:2 one:3 one:4`, `measure 1199 FILE...`.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area, because `labs/evo/CMakeLists.txt` changes).

All on the head `f5f668f3a88ec8e7e0c4220c9e2c4c70d0d67536`, with `main` at `300d8b0a8` merged in:

| Check | Result |
| --- | --- |
| `python3 tools/verify/verify_impact.py --run`: builds its eight targets in `dev`, then `ctest --preset dev -R '^kinetra_evo\|^kinetra_bench_standard:evo\|^kinetra_capture_video_tools$'` | 1141 of 1141 passed, `soak` and `slow` included; no warnings |
| `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_evo_tests`, then `ctest --preset graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo'` | 94 of 94 passed; no warnings |
| `cmake --build --preset ci`, then `ctest --preset ci` | 4971 of 4971 passed; no warnings |
| `python3 -B tools/quick/quick_budget.py --preset ci --results build-ci/ctest.xml` | 3233 quick tests, none over 0.4 s; every listed test ran |
| `tidy_changed.py`, `clang-format` | passed |
| `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_math --base origin/main` | passed |
| Cost of `observe`, Release build, 1199 simulated seconds per run (one stored open world, four seeds of the others) | 0.7 to 1.0% of a tick without carcasses and growth, 0.6 to 0.9% with both on (table below) |

| `observe` per tick, beside the tick itself | Open world of the release | Large world, one founder | Large world, 48 founders | Settling meadow |
| --- | --- | --- | --- | --- |
| Carcasses and growth off | 0.58 of 73.7 µs (0.8%) | 0.15 of 15.1 µs (1.0%) | 0.64 of 94.4 µs (0.7%) | 0.84 of 116.4 µs (0.7%) |
| Both on | 0.81 of 88.5 µs (0.9%) | 0.17 of 23.2 µs (0.7%) | 0.86 of 133.2 µs (0.7%) | 0.67 of 107.6 µs (0.6%) |

Every chronicle event of these runs got a place, 901 with both off and 820 with both on.

**The three tests with carcasses and growth on** pass on an unchanged `stories.cpp`. When a carcass meal is made to count in `eaten`, the first of them fails.

**The budget of a quick test (#1635).** Two of the stories tests took over 0.4 s in Release (0.69 and 0.55 s) and ten took over 1 s in Debug in at least one run (up to 5.1 s at best). None is listed or labelled `long`: they were made cheaper with smaller and shorter worlds, one world watched with and without names instead of two, and the two crossings in a test each, so there were 42 tests, now 45 with the three for carcasses and growth. The slowest takes 0.08 s in the `ci` run, the three new ones at most 0.03 s there and 0.19 s in Debug. Measured on `ceea02127` in Debug, the slowest takes 0.63 to 0.73 s when the stories tests run alone, and 1.0 s in the `dev` run of that head, which had other builds and tests beside it.

**The tests notice a fault** (measured on `ceea02127`; `stories.cpp` did not change since). 75 changed copies of `stories.cpp`, one change each, against the stories tests before and after they were made cheaper. Both catch the same 72; some copies are now caught by fewer tests, each still by at least one:

| Change | Caught |
| --- | --- |
| The reviewer's: a night at (0, 0); a line that walks in at (0, 0); a field, a kiln, a mine at the camp's center; `crossed` naming the first that carried a stone; birth 2, starved 3, fire out 4; the last tick not told; two huts at the second | all |
| The place moved, and the subject changed, for each of the 16 kinds | 32 of 32 |
| No limit by `eaten`; a fire out at a camp with wood; an untold event not counted; a founder guessed; and the like | all |
| New, for what the cheaper tests guard: a memory of 200 or 320 s, or none that ends; a fixed 60 ticks per second; double from four or six children; names, first times and the past of a stored world left out; `observe` changing the world; a second camp's fire told at the first camp; and the like | 20 of 20 |
| One of the three conditions of `crossed` left out (tribe, reach, stone gone) | 0 of 3: in the river worlds tried the other two always decide. Without reach and stone gone together it is caught |

**The last tick, measured** on an earlier head, without carcasses and growth, in 297 worlds of eight grazers, each compared with the same world living on: 60 stories named a subject, of which 0 wrongly. Told at another place of the tribe than the real one: 21 of 88 camps founded, 1 of 28 crafts, 3 of 171 fires lit, 3 of 50 buildings, 0 of 80 fires out.

## Review notes

### For the next worker

- Call `observe` once when the mode turns on and then after every tick, also when a frame runs several ticks. Call `clear` at every restart and whenever another world is loaded: a world of the same seed is not always noticed.
- `subject` may be dead (starved, old age) or absent: then show `place`. It is absent for fires, buildings, camps left, a night told at a camp, a crossing whose bringer died in that tick, and rarely for a found craft or a founded camp. For a catch, `subject` is the hunter and `other` the prey; for a birth, `other` is the parent.
- The hunter of a catch is a guess when several hunters ate in the same tick: a caption should not state it as a fact then. The place is the prey's, so it is right either way.
- `StoryKind::count` is no kind of story: a switch over the kinds needs a case for it.
- The last of a tribe caught at night gives two stories, the catch and `died_in_night`, with the same subject.
- In the large world with 48 founders and in the settling meadow, about half of the stretches repeat the kind before them, so there the director's rule for variety does the work.

Sessions: worker = [manager 1](https://claude.ai/code/session_01PNJvEkgX4GKnAQDhf3qb9U), [manager 2](https://claude.ai/code/session_01PNJvEnfd3viK8LLy9R6r7S) · [tester](https://claude.ai/code/session_01PNJvEnRMJtUuUwjyxRsAS6) · [reviewer](https://claude.ai/code/session_01PNJvEmwcw8uubToKtjEofr) · [orchestrator](https://claude.ai/code/session_01PNJvEnV8mEcAJrkqcXh2EP)

Effort: 206.0k tokens written (≈ 317 pages) · 29.3M read · $25.30 at 2026-12 prices, 19:06 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnfd3viK8LLy9R6r7S","role":"manager","written":205960,"read":29297603,"usd":25.3,"model":"opus","at":"2026-12-23T19:06:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
