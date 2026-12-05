# feat(dotio): the pursuit search, levels 1 and 2 behind strength (#248 step 8)

*Pull request [SMB-M87/Kinetra-Lab#506](https://github.com/SMB-M87/Kinetra-Lab/pull/506), merged 2026-12-05 from `feat/dotio-pursuit-search`.*

Part of #248, step 8 ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#plan-in-pull-requests)): the pursuit search in Lab Dotio, levels 1 and 2 behind `strength`, the STRENGTH row and the group and goal in the inspector. It uses Kinetra's `game_search.h` and `pursuit_game.h` (Kinetra main `de15224`, in Lab's pointer since #469); `retrograde.h` stays with the capture game of step 6.

## Problem

Dotio's pursuers each plan the shortest route to the player alone (`follow_target` in `labs/dotio/src/ai/state.cpp`): two pursuers queue on one route, and a loop lets the player circle away from both. Step 8 lets the pursuers near the player search one game together, by alpha-beta, so they cut the player off. Level 0 stays today's AI bit for bit; level 2 is the candidate of the three experiments of step 6.

Goals: the group search with levels 1 and 2 behind `EnemyTuning::strength`; the STRENGTH row; the group and the goal in the inspector; level 0 equal to the recording; level 2 against the design's [acceptance](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#acceptance).

Non-goals: levels 3 and 4 and MCTS (step 9); the PLAN layer (step 10); tuning the weights (step 11); a new default (step 14).

## Decisions

The user's decisions (#248): alpha-beta, with MCTS where the tree is too wide (step 9); level 2 as the middle default; deterministic per seed; the capture value by retrograde analysis; enemies that cut off together. This step's choices:

| Decision | Choice | Why |
| --- | --- | --- |
| Where | `dotio/ai/pursuit_search.h`: `SearchWindow`, `NoisyPursuitGame`, `PursuitSearch`, `PursuitPlanner`; `Simulation::plan_pursuits()` at the start of `Decide`; `Enemy::pursuit_goal` | Dotio's rules on Kinetra's search and game; no new Kinetra API, no pointer commit |
| The group (D4) | One group per decision tick: the enemies in Pursue, and in Kamikaze without sight, in the window, the nearest `group_size` by route distance in the window, ties by slot. At level 1 that is the nearest pursuer alone; the others pursue as at level 0 | D4 reads "one group per decision tick"; it bounds the cost to one search |
| Route distance | `PursuitGame::evaluation().distance` of a one-pursuer game with the cap at the window's size | Kinetra's breadth-first search; no graph mathematics in Lab |
| Re-search | The group keeps its last search while the window, the player's cell it sees and its members (slot, lifetime, speed) are the same and each member still stands on its own way along the line; otherwise it searches again | Deviates from the design's "when a cell changed": members that move along the line no longer trigger a search. That cut the search's cost by about a third and made the goals steadier: on Hard 1.68 s and 1.20 s per pursuit against 1.87 s and 1.31 s (10 seeds × 90 s) |
| Noise (D6) | Per pursuer and per move of its first move: the sum of two uniform integers within half the level's amount, from a new world stream `search` ("SRCH"); a fixed number of draws per search | Equal to adding the draws to the root moves' values, as D6 asks, through a wrapper game, with the alpha-beta search unchanged |
| Sight | Per pair of window cells, tested the first time the search asks, kept while the window lives | The same answers as the design's row bitsets, and only the pairs that are asked |
| The goal (D4) | A member's cell after `min(depth, 3)` rounds of the line, as the design; the member then follows a route **to the goal and on to the player**, kept while the goal's cell stays; a member that leaves the group keeps that route while it still ends at the player | A route that ends at the goal made each member stop at every goal: with distance weights, no noise and no reaction, pursuits on Hard were 1.98 s against 1.71 s (10 seeds × 90 s); through the goal 1.87 s, with the same capture behavior. Measured below |
| The capture game's policy | Level 1 and 2 play their search's line: one group when the level's group holds every pursuer, else each pursuer alone; no reaction time (the abstract game has no clock) | The level's policy in `capture.json`, against the best evader |
| Starting values, measured (agreed by the coordinator with the user as variant A) | Window 13 × 13 (reach 6, not 12); weights territory 0, exits 0, distance 8 with the cap at 64 (not 4, 16, 1 at 8); level 1 = group 1, 200 nodes, noise ±2, reaction 0.10 s; level 2 = group 2, 1,000 nodes, no noise, no reaction (not 2,000, ±4, 0.25 s) | The design calls these starting values to measure. Each of the design's made the pursuers worse than today's (see *Measurements*); step 11 tunes the weights |
| Speed floor | `kinetra_dotio_strength_speed` (label `soak`, run serially; skips without optimization): level 2 keeps at least 50 % of level 0's updates per second on Hard, 4 seeds × 60 s | The coordinator's decision (d), so a regression in the search's cost fails on main |

### How it works

```mermaid
flowchart LR
    Decide["Decide (20 Hz)"] --> Plan["Simulation::plan_pursuits"]
    Plan --> Ring["ring: player's cell per tick"]
    Plan --> Window["SearchWindow: 13x13 free cells, links, sight"]
    Plan --> Group["group: nearest pursuers by route distance"]
    Group --> Search["PursuitSearch: alpha-beta on NoisyPursuitGame"]
    Search --> Goals["Enemy::pursuit_goal"]
    Goals --> Follow["Pursue / Kamikaze: route through the goal to the player"]
```

*Takeaway:* the search only sets goals; the enemies' state machine, routes, smoothing and passing are as before, and at level 0 nothing of this runs.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Level 0 is today | `kinetra_bench run standard.json --recorded standard.recording.csv`: every run equals the recording; the golden fingerprint and characterization in `kinetra_dotio` | Targeted |
| The window | Its cells, links without corner cutting, no exits in a walled arena, sight both ways, a new window after a wall change | Unit |
| The search | Without noise equal to plain alpha-beta at the same depth; the same twice; a fixed number of draws; the noise on a first move only | Unit |
| The group | Nearest by route distance, ties by slot; Wander and a Kamikaze in sight excluded; goals set and cleared at level 0 and on a respawn; the search kept; the reaction ring | Unit |
| Cutting off | A loop with two ways out: two pursuers at level 2 take both, where level 0 takes one | Unit |
| Determinism | The strengths 1 and 2 equal on one and four threads; the smoke experiment with `level-2` equal on two threads and one | Adapter, smoke |
| The capture game | Levels 1 and 2 never under the exact value, the same per seed; level 2 captures sooner than level 0 | Adapter |
| STRENGTH, inspector | The row's order and limits, RESET PARAMETERS; the SEARCH group | Unit |
| The acceptance | `game-hard.json`, `game-band.json`, `capture.json` | Measured |
| Speed | `kinetra_dotio_strength_speed` | Soak (main) |
| The gate catches a regression | The group maximizing its evaluation fails `capture.json` and `game-hard.json` | Measured, by hand |

## Measurements

All Release, GCC, Linux, four threads.

**The design's starting values** (window 25 × 25, weights 4/16/1 capped at 8, level 2 at 2,000 nodes, noise ±4 and 0.25 s reaction):

- **Hard, 10 seeds × 90 s:** pursuits took 3.05 s against today's 1.89 s, and 89 % found the player against 100 %.
- **Capture, 24 seeds:** the gap was 15.8 rounds against 2.8 with one pursuer, and 14.8 against 5.2 with two; 25 % of the starts went uncaptured.
- **Cost:** 860–1090 µs per update against 70 µs, and the slowest decision 35–50 ms.

The causes, each measured on its own:

1. **The noise.** It is drawn anew for every search, so the pursuers swap between near-equal moves and never settle. Without noise, the capture gap with two pursuers is 1.1 rounds.
2. **The flat slope beyond the horizon.** With w_d = 1 capped at 8 cells, and territory and exits dominating the value, a pursuer beyond the horizon cannot tell its moves apart, and ties fall to "stay". With the distance alone (0/0/8, cap 64) the capture gap is 0.04 and 1.46 rounds against 4.58 and 5.29.
3. **The intermediate goals.** A route that ends at the goal makes the enemy stop at every goal. A route through the goal and on to the player keeps its pace.
4. **The reaction time.** It made every measure worse.
5. **The cost.** About 15 µs per node: every evaluation and every move order runs a breadth-first search over the window (`kinetra::PursuitGame::distances`, 42 % of all instructions in a level-2 game by callgrind).

**Level 2 as merged (variant A):**

| Experiment | Gate | Change | 95 % interval | Verdict |
| --- | --- | --- | --- | --- |
| `game-hard.json` | `pursuit_s`, better beyond 10 % | −2.9 % | [−7.8 %, +2.1 %] | not better |
| | `pursuit_success`, not worse within 1 % | +0.1 % | [−0.3 %, +0.5 %] | not worse |
| | `overlap_ticks`, within 1 per run | 0 | [0, 0] | not worse |
| | `stuck`, within 10 % (floor 0) | 0.17 to 0.23 per run | [−40 %, +130 %] | inconclusive |
| `game-band.json` | `pursuit_success`, equivalent within 10 % | +1.7 % | [+0.1 %, +3.4 %] | equivalent |
| | `pursuit_s`, equivalent within 10 % | −7.6 % | [−11.4 %, −3.7 %] | inconclusive (shorter) |
| | `overlap_ticks` | 0 | [0, 0] | not worse |
| | `stuck`, within 10 % (floor 0) | 0.15 to 0.11 per run | [−88.9 %, +33.3 %] | inconclusive |
| `capture.json` | `capture_gap`, better beyond 25 % | −48.9 % | [−75.7 %, −26.4 %] | **better** |
| | `uncaptured`, not worse | −57.9 % | [−94.7 %, −26.3 %] | not worse |

- **Per scenario:** pursuit duration on `hard` is −4.0 % [−10.1, +2.1] and on `hard:mixed` −1.6 % [−9.5, +6.9]. On the band: `easy` −7.1 %, `medium` −5.8 %, `easy:mixed` −9.4 %, `medium:mixed` −8.1 %. The capture gap is 2.24 against 3.50 rounds per start with one pursuer and 1.42 against 3.67 with two.
- **The paired spread** (same seed, strength alone differing) of pursuit duration is ±6–8 % per scenario on Hard, the walker included. Pairing narrows it little, so *better beyond 10 %* would need a gain of about 18 %.
- **Speed:**
  - Over 180 s on Hard, 125 against 70 µs per update (56 %).
  - `kinetra_dotio_strength_speed` over four runs: 56.3–64.6 %.
  - The slowest decision reaches up to 20 ms. The first iteration of alpha-beta always completes, and a kamikaze faster than the player moves twice in a round.
- **Mutation check:** the group maximizes its evaluation instead (`-evaluate`). `capture.json` is then **worse**: gap +1240 % and 92 % uncaptured. `game-hard.json` is **worse**: `pursuit_s` +54 % [+43, +65] and success −5.5 %.

### The gates, settled with the user on 2026-12-05 (#248)

- **`game-hard.json`:** `pursuit_s` is gated *not worse* within 10 % (`{"metric": "pursuit_s", "rule": "not_worse", "floor": 0, "relative": 0.1}`) and reported. The design's gain of 10 % moves to step 11's tuning of the weights (CMA-ES) and becomes a requirement on the defaults in step 14.
- **Stuck episodes** in `game-hard.json` and `game-band.json` allow one per run (`"floor": 1`), as there are only a few per experiment.
- **`game-band.json`'s `pursuit_s` band** stays *equivalent* within 10 %. Level 2 shortens pursuits on Easy and Medium (−7.6 % [−11.4, −3.7]); step 11's retuning of the Easy and Medium presets brings them back into the band, as the design's review foresaw.
- `capture.json` keeps *better* beyond 25 % and passes it.
- The speed floor of 50 % is `kinetra_dotio_strength_speed`.

Commit a193b39 applies the gates. With them and the intervals above, `game-hard.json` passes: `pursuit_s` +2.1 % at the upper end, stuck +0.07 per run against a floor of 1. `game-band.json` fails only on its `pursuit_s` band, which waits for step 11.

## What and why

Level 2 of #248 is real: the nearest two pursuers search one game by alpha-beta and pursue the player through their goals.
- The implementation is `labs/dotio/include/dotio/ai/pursuit_search.h`.
- Level 1 searches the nearest pursuer alone.
- Level 0, still the default, is today's AI bit for bit.
- STRENGTH sits in ENEMIES, and the inspector shows the SEARCH group.
- The bench adapter runs the strengths 0 to 2 in games and in the capture game, and the three experiments compare level 2 for real.
- The design's starting values made the pursuers worse, so this PR records the measured values and why (*Measurements*).

Part of #248 (step 8), so it closes nothing.

## Verification

- **Level 0 equals the recording.** `kinetra_bench run labs/dotio/experiments/standard.json --events --recorded labs/dotio/experiments/standard.recording.csv` prints *Every run equals the recording* (36 runs) on the final build.
- **Targeted suites.** `ctest --test-dir build-headless -R '^kinetra_dotio(:|_metamorphic:|_bench_adapter:|_bench_smoke$|_cornered_smoke$)|^kinetra_bench' -LE 'soak|slow'`: 152/152 passed, including the smoke experiment with `level-2` on two threads and one.
- **The speed floor.** `kinetra_dotio_strength_speed` passed at 56.3–64.6 % over four runs.
- **Static checks.** These are all clean:
  - `tools/tidy/tidy_changed.py --base origin/main`;
  - `check_math.py --base origin/main`, with one new `exception` line for rounding a speed ratio to quarters;
  - `check_test_input.py`;
  - `check_docs.py`;
  - `tools/verify/tests`.
- **The experiments and the mutation check** ran in Release; the figures are above.
- **Not run locally:** the `dev` preset (Debug) and Windows. CI covers them.

## Review notes

- **No Kinetra change and no pointer commit.** The cost per node sits in Kinetra's `PursuitGame`: it allocates and runs breadth-first searches for every evaluation and every move order. Cheaper distances there, incremental or shared between evaluation and ordering, would buy depth for step 9 or step 11.
- **D4's "one group".** Level 1 is the nearest pursuer alone, and the others pursue as at level 0.
- **The capture policy** plays the search's line directly, without goals or a reaction time.
- **Determinism.** The noise draws from a new world stream, `search` ("SRCH"); level 2 has no noise, so it draws nothing.


---
_Generated by [Claude Code](https://claude.ai/code)_
