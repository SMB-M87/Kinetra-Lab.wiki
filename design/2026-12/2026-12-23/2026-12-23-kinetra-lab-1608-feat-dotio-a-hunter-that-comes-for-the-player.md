# feat(dotio): a hunter that comes for the player

*Pull request [SMB-M87/Kinetra-Lab#1608](https://github.com/SMB-M87/Kinetra-Lab/pull/1608), merged 2026-12-23 from `feat/479-hunter`.*

## Problem

A player who keeps moving and keeps his mana can wait a round out: nothing on MEDIUM forces him to act. This is step 5 of the plan in #1429, the second half of #479 (the elites were step 3): from time to time one hunter comes for the player, and stays until one of the two falls. It solves the problem only in part: it catches a player who stops, and a player who keeps running can still avoid it.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| **A *Done when* of #479 is replaced** | "Catches a player who runs around a block" becomes "catches a player who stops". At this pace (0.5, about 0.5 to 0.55 of the player's speed) a player who runs away round the block is neither seen nor touched in 60 s ([tester](https://github.com/SMB-M87/Kinetra-Lab/pull/1608#issuecomment-7992632863): blocks of 1, 3 and 5, MEDIUM and HARD). The version's text asks, together with MEDIUM's 65.6%, whether the pace is right or should be faster once #1221 trains on it | Decided by the orchestrator on the user's delegation on 2026-12-23. A faster hunter costs MEDIUM more rounds, and MEDIUM already misses its aim |
| What it is | An enemy of the pool in a state of its own, `Hunt`, the last one of the state machine | Bolts, arrows, neighbors, the map, the snapshot and `observe` carry it as they carry every enemy |
| Hits | 6 times those of an ordinary enemy of the difficulty | The issue |
| First hunter / then every | EASY 360/300 s, MEDIUM 360/300, HARD 180/180, LEGENDARY 120/180, in `DifficultySettings` | The sketch had EASY 300/240 and MEDIUM 240/240; both later for the balance |
| MEDIUM's first hunter at 6 minutes | It was 5 minutes; "then every" stays 5. Measured once, on the seeds 4001–4128, against the aim of 75% at 600 s: **missed, 65.6%**. The setting stays, is not tuned again on those seeds, and becomes a question in the version's text | Decided by the orchestrator on the user's delegation on 2026-12-23, because on the fresh seeds 3001–3128 only 70.3% reached 600 s with 5 minutes |
| What "every" counts from | The fall of the last hunter; the first from the start of the round | So never two live. With a fixed clock the next could be due while one lives |
| Its pace | A force of its own, 0.5 (a pursuer has 0.85), in the debug menu as HUNT FORCE; it shoots a quarter as often as an ordinary enemy | The balance. **A player who keeps running away outruns it**: it keeps coming and catches who stops |
| Its touch | 20 health, at most once a second, no mana; it stays. The end screen names it | A touch that ends it, as a kamikaze's does, would end the hunt |
| Its search | A planner of its own at level 2, or at the horde's level when that is higher; when the plan gives no route it goes straight for the player | The horde's search and its draws stay as they were, also at strength 0 |
| Never stuck on others | It and the other enemies do not push each other | A corridor is 100 wide; a hunter (54) and an elite (56) do not fit beside each other, so with pushing one would block the other |
| Size | Radius 27, ring 33 | Fits a corridor, and `contact_reach` of the crates holds up to 36 |
| Crates | It pushes them, and they do not hold it back | A crate in a corridor would hold it |
| The cornered-enemy rule | It never recovers and never turns kamikaze; an empty weapon reloads two arrows | It comes until one of the two falls |
| Ally | The ally sees it and shoots it. Its arrows cost the ally one of ten hits, its touch nothing | As the other enemies |
| The maze's shifting window | A hunter outside the window or without a route comes in again at the nearest entrance just off screen, with the hits it had. The spawner never takes its slot | It is never dropped |
| The announcement | 12 s ahead: `A HUNTER IS COMING`, the seconds, and an arrow at the edge of the screen (Kinetra's `edge_mark_toward`) | The sketch. `WAVE CLEARED`, `ALLY DOWN` and `ROUND OVER` take the text's place and the arrow stays; the ghost's kills line waits |
| Its color | 0.77 / 0.11 / 0.2 instead of the sketch's 0.85 / 0.05 / 0.2 | Under tritanopia the sketch's red was too close to the orange of an attack (0.052, the check asks 0.07; now 0.075) |
| Its gift | A large one, as an elite's | The issue |
| Random numbers | A stream of its own, `RandomStreams::hunter`, for the place it comes from and its gift. Its search draws nothing: it searches alone, and Monte Carlo starts at three pursuers | The maze, spawns, gifts and elites of a seed stay the same |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Interval per difficulty, hits, one at a time, entrance, a player who runs round a block outruns it and is caught once he stands still, passing an enemy and an elite in a corridor, a used-up route, touch, gift, ally, crates, window, a full enemy table | `hunter_tests.cpp` in `kinetra_dotio_tests` | Targeted |
| Snapshot, copy, fingerprint, and no draw from another stream | `kinetra_dotio_snapshot_tests` | Targeted |
| A branch goes on with the hunter's plan | `hunter_tests.cpp`, `kinetra_dotio_control_tests` | Targeted |
| `observe`, the killcam | `kinetra_dotio_control_tests`, the killcam cases | Targeted |
| A round with a hunter replays to its end, also after a jump back, and plays as a ghost | `kinetra_dotio_agent_tests` (long, about 1 minute in Debug) | Targeted |
| Body, mark, text and arrow at 1280×720 and 390×844 in 2D, 2.5D and 3D; COLLISION SHAPES and VELOCITY show it | `kinetra_dotio_presentation_tests` | Full |
| Colors; cards, the hunter's on its whole ring; texts | `kinetra_lab_palette_tests`, `kinetra_dotio_explain_tests`, `kinetra_dotio_feedback_tests` | Targeted |

## What and why

Closes #479

One hunter at a time comes for the player. The game says so 12 seconds ahead and points where from; it comes through the maze by a search of its own until it or the player falls, and leaves a large gift. It is about half as fast as the player, so it catches who stops, not who keeps running.

**No recorded value changed.** `standard.recording.csv` gains one column, `hunt_ticks`, which is 0 in all 48 runs: no hunter lives in its three minutes. On the seeds 2001–2128 every round that ends before the first call plays as before, fingerprint included: 119 of 119 on HARD, 10 of 10 on MEDIUM.

**Balance** (rules policy, cap 600 s, 128 rounds; median / 10th percentile / rounds that reached the cap). Before is 74663768d, the same base without the hunter. The MEDIUM rows "first at 5 minutes" were measured with the earlier setting; HARD's setting did not change.

| | HARD | MEDIUM |
| --- | --- | --- |
| Seeds 2001–2128, before | 45.7 / 27.5 / 2 | 600 / 392.1 / 111 (86.7%) |
| Seeds 2001–2128, with the hunter, MEDIUM's first at 5 minutes | 45.7 / 27.5 / 0 | 600 / 313.0 / 97 (75.8%) |
| Seeds 3001–3128, before | not run | 600 / 490.2 / 112 (87.5%) |
| Seeds 3001–3128, with the hunter, MEDIUM's first at 5 minutes | 49.2 / 26.4 / 0 | 600 / 315.0 / 90 (70.3%); 92 (71.9%) on 610a5a4d8, see below |
| **Seeds 4001–4128, with the hunter, MEDIUM's first at 6 minutes** (26bca121, one run) | not run | **600 / 176.4 / 84 (65.6%)** |

The aim is a HARD median of 40.2 to 60.2 s, which holds, and at least 75% of the MEDIUM rounds at 600 s. **MEDIUM misses that aim**: 84 of 128 rounds on the seeds 4001–4128, where 96 were needed. The setting was committed before the run, the run was done once, and nothing was tuned after it. The 75.8% on 2001–2128 comes from the seeds that about a dozen settings were tuned on, so it is no evidence for the aim.

- What the extra minute does is not known: the old setting was not run on 4001–4128, and the rows of different seeds cannot be compared for it.
- Of the 44 rounds that ended early, 16 ended before 4:48, so before any hunter was announced, under either setting; the other 28 ended after 6:00. All 44 ended by an arrow or a kamikaze, none by the hunter's own touch.
- The 90 of the seeds 3001–3128 is the result on bc27fdca7, before the last merge of the base, which brought fixes of step 4. On 610a5a4d8 the same command gives 92, with the same 10th percentile: two rounds differ (seeds 3012 and 3032). Both are under the aim.
- The room to tune is small: a hunter that neither shoots nor touches still leaves 96 of 128 (75.0%) on 2001–2128 with the first at 5 minutes, because the agent does not know the hunter and spends its mana on it.

The command: `build-graphics/kinetra_dotio_agent --policy rules --difficulty medium --seeds 4001-4128 --cap-seconds 600 --jobs 4`. Checked first on 610a5a4d8 with HARD and MEDIUM on 2001–2128, which gave the table's numbers; HARD's output is byte for byte the same with the new setting.

**Cost** (Release, HARD, seeds 1–4, 9000 ticks, best of five, alternately, quiet machine; the player walks half of the time, so the hunter searches in 2074 of 12000 decisions, 993 nodes each)

| | Ticks per second | Share of level 0 |
| --- | --- | --- |
| Level 0, no hunter | 25346 | 1.00 |
| Level 0, hunter | 23373 | 0.92 |
| Level 2, no hunter | 18774 | 0.74 |
| Level 2, hunter | 17810 | 0.70 |

The floor of #248 is half of level 0. The slowest tick goes from 2.2 to 3.1 ms at level 0. `kinetra_dotio_strength_speed` passes, but its rounds last 60 s and hold no hunter, so it says nothing about this change.

## Release video

- **Title card**: The hunter
- **Plain narration**: Every few minutes one enemy comes only for you. You are told 12 seconds ahead, and the arrow shows from where. It is slower than you, but it never gives up: keep running and you stay ahead, stop and it has you.
- **Programmer narration**: It plays a pursuit game against you on the cells of the maze, with a planner of its own. Where it comes from is drawn from random numbers of its own, so the rest of the seed's world stays the same.
- Film: MEDIUM, seed 2001, from 5:45: the call at 5:48, the arrow, the hunter from 6:00, around a block. A shorter wait: HARD, where the first call comes at 2:48.

## Verification

Risk level: Full (`verify_impact.py`, rows of more than one area)

All of this ran on the head, d33a620f, which holds the train c8d6a6f2 (Lab `main`, Kinetra 58122c9a). An earlier head is named where only that one was checked.

| What | Result |
| --- | --- |
| `cmake --build --preset dev` with the targets `verify_impact.py --base origin/integration/dotio-features` names, and `cmake --build --preset graphics` with every target | no warnings |
| `ctest --preset dev -R '<the regex it names>'`, the agent, replay and bench adapter tests among them | 1493 of 1493 |
| Evo's school, which plays Dotio's world: `ctest --preset dev -R '^kinetra_evo_arguments:school\|^kinetra_evo:.*(school\|Dotio\|pupil\|teacher)'` | 41 of 41 |
| `ctest --preset graphics -L graphics -R '<the regex it names>'` | 205 of 205 |
| `ctest --test-dir build-graphics -R '^kinetra_dotio_bench_(soak\|standard)$'`, in Release | 2 of 2 |
| `ctest --test-dir build-graphics -R '^kinetra_dotio_strength_speed$'`, in Release | 1 of 1 |
| `asan` preset, once as it is and once with `-D_GLIBCXX_ASSERTIONS`: `kinetra_bench run` of `soak.json`, in which a hunter lives on EASY, and of `standard.json`; `ctest --preset asan -R '^kinetra_dotio(:\|_bench_adapter:)'` | no report; 312 of 312 |
| `kinetra_dotio_agent`, rules policy, HARD on 2001–2128 and MEDIUM on 2001–2024: the output of 26bca121 against that of the head | the same, byte for byte |
| `python3 -B -m unittest discover -s tools/verify/tests` | 40 ran: 38 passed, 2 skipped |
| `tidy_changed.py`, clang-format, `check_math`, `check_logic_io`, `check_comments`, `check_docs`, `check_copies`, `make_cards.py --check` | clean |

**The benchmark's stray write** ([review](https://github.com/SMB-M87/Kinetra-Lab/pull/1608#discussion_r5033122720)): until 9215cef7 every tick of a living hunter was added to the benchmark's spawns. I ran the soak and the standard experiment with the old and the new program and compared every column:

| Number | With the write | Right |
| --- | --- | --- |
| Soak, EASY, spawns per minute | 264.91 (7360 spawns) | 49.78 (1383; the difference is the hunter's 5977 ticks) |
| Soak, EASY, route-following ticks without a route | 5.1% | 5.0%: not the write; a hunter out of sight of the player now counts as following a route, as a kamikaze does |

- Neither number was recorded or reported in this description before. The other soak scenarios and all 48 standard runs hold no hunter, and their counts are the same.
- The balance table is not touched: `kinetra_dotio_agent` does not use the benchmark's adapter. HARD on 2001–2128 gives the same output again.
- The cost table was not run again. The write only reached the count of the spawns, which that table does not hold.
- The `asan` preset alone does not report this write, because it stays inside one object. With `-D_GLIBCXX_ASSERTIONS` the old size aborts the soak.

The balance and the cost table are of earlier heads: MEDIUM on 4001–4128 of 26bca121, the rest of heads before it.

On 8a5f46eee, not again since: I looked at the pictures at 1280×720 and 390×844 in 2D, 2.5D and 3D. On the phone the arrow can lie over the HUD's bars; it is drawn on top and stays visible.

**Mutations.** The [tester's report](https://github.com/SMB-M87/Kinetra-Lab/pull/1608#issuecomment-7992632863) lists 23 new tests, each with the mutation that made it fail, and the mutations that earlier tests already caught. After its findings I tried four more on the rules below; each change was undone after the run.

| Mutation | Result |
| --- | --- |
| The hunter's card area takes the body's 27 in place of the ring's 33 | `a hunter's card answers on its whole ring …` fails |
| The hunter ignores its search's plan | `a hunter walks by its search …` fails, and no other #479 test in `kinetra_dotio_tests` |
| A restart keeps the announced hunter | `the player's death takes the announced hunter with it` and the test of the times fail |
| A hunter's touch counts as the end of its wave | `a wave is not cleared while a hunter lives … also after it touched the player` fails |
| An empty weapon reloads fully instead of two arrows | `a hunter shoots while it comes, and loads two arrows …` fails |
| A hunter that comes in again keeps its old route, or its old velocity | `a hunter that comes in again starts from standstill …` fails, for each |
| A hunter that sees the player keeps its route | `a hunter that sees the player leaves the rest of its route …` fails |
| The benchmark counts five states | `a hunter that lives is counted in its own column …` and the test of the columns fail |
| A probe that throws when the hunter's search draws, uses Monte Carlo or has more than one pursuer | never thrown in the 378 tests of `kinetra_dotio_tests`, `_snapshot_tests` and `_control_tests` |

## Review notes

- Look first at `entities/hunts.cpp`, `Hunt` in `ai/state.cpp`, and `PursuitPlanner` with its `PursuitParty`.
- `elites_tests.cpp` and `spawn_room_tests.cpp` turn hunters off in their worlds: a hunter would count as a spawn there.
- `tools/verify/impact.md` needs no new row, as there is no new suite; `hunter_view.h` and `hunts.*` joined the rows of the palette and of Dotio's graphics.

### For the next worker

- MEDIUM misses its aim of 75% on fresh seeds; see *Balance*. It is a question for the version's text. Do not tune on 4001–4128, nor on 2001–2128 without checking on others.
- Measure on the head you report: a merge of the base moved two of 128 rounds here.
- A probe whose player never stops measures no search: the hunter stays outside the planner's window. Count the decisions with `hunter_search()` before you believe a cost.
- A world in a test in which a hunter lives long needs `set_after_death(AfterDeath::wait)` or a healed player: else it ends the round and `hunter()` is null.
- A test of the look-ahead's planner must move the hunter along its plan; standing still, a new search gives the same plan and the test proves nothing.

Sessions: [manager 2](https://claude.ai/code/session_01PNJvEonvcro82aWiA7sjkG) · [manager 3](https://claude.ai/code/session_01PNJvEkv4QVMVnvw81qQaVK) · [tester](https://claude.ai/code/session_01PNJvEo257aTZNbtCZXWzo5) · [reviewer](https://claude.ai/code/session_01PNJvEn85EPt2V6kzQa1F68) · [orchestrator](https://claude.ai/code/session_01PNJvEpHhUriLDKda2Hv4ke)

Effort: 118.9k tokens written (≈ 183 pages) · 22.5M read · $20.74 at 2026-12 prices, 14:52 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkv4QVMVnvw81qQaVK","role":"manager","written":118886,"read":22458961,"usd":20.73848396,"model":"opus","at":"2026-12-23T14:52:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
