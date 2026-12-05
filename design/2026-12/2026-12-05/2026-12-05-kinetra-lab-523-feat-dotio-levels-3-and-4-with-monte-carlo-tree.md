# feat(dotio): levels 3 and 4 with Monte Carlo tree search (#248 step 9)

*Pull request [SMB-M87/Kinetra-Lab#523](https://github.com/SMB-M87/Kinetra-Lab/pull/523), merged 2026-12-05 from `feat/dotio-mcts-levels`.*

Part of #248, step 9 ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#plan-in-pull-requests)): Dotio's levels 3 and 4 with Monte Carlo tree search for groups of three or four pursuers, and alpha-beta against tree search for three pursuers at equal budgets. It uses SMB-M87/Kinetra#224 (the distance table and `PursuitGame::with_rules()`), merged and recorded in Lab by #522; this branch has `main` merged in. **Settled with the user on 2026-12-05** ([#248](https://github.com/SMB-M87/Kinetra-Lab/issues/248#issuecomment-7437587818)): this merges with `pursuit_s` in `strength-hard.json` reported, not gated, on seeds 1–30; step 11's tuning of the weights must bring the levels 3 and 4 to *not worse* than level 2 within 10 % there.

## Problem

Step 8 gave the levels 1 and 2: the nearest one or two pursuers search one game by alpha-beta. The design's levels 3 and 4 group three and four pursuers, whose joint moves grow as nine to the power of the group; the design (D1) searches those by Monte Carlo tree search and keeps that threshold only if it beats alpha-beta at equal budgets. Two obstacles stood in the way:

- **Cost.** Each node of the search ran a breadth-first search per piece in `kinetra::PursuitGame` (about 15 µs a node), and level 2 alone kept 54 % of level 0's updates per second against the floor of 50 %, which the user set on 2026-12-05 and which this step applies to every level.
- **A measure for three pursuers.** The capture game's exact value (retrograde analysis) reaches one and two pursuers; three have some billion states.

Goals: the levels 3 and 4 behind `strength`; the method comparison; capture gap and pursuit duration *not worse* than level 2; the speed floor for each level, with the exact cost and the slowest decision reported; level 0 equal to the recording.

Non-goals: the PLAN layer (step 10), tuning the weights (step 11), a new default (step 14).

## Decisions

The user's decisions (#248): alpha-beta, tree search only where the tree is too wide; deterministic per seed; the speed floor of 50 % for the levels; *not worse* than the previous step. This step's choices:

| Decision | Choice | Why |
| --- | --- | --- |
| The cost | Kinetra#224: `PursuitGame` keeps every pair's distance from its construction (graphs up to 1,024 vertices) and `with_rules()` gives the same graph under other rules; Lab builds the window's game once per window and gives each search its members' speeds | Values, moves and order unchanged (every column of 60 Lab runs at levels 1 and 2 equal before and after); level 2 from 54 % to 75 % of level 0's updates per second, which makes room for the levels 3 and 4 |
| Method by group | `StrengthLevel::monte_carlo_from`: a group of three or four searches by UCT (`kinetra::MonteCarloSearch`), a smaller one by alpha-beta, both within the level's `budget` (nodes or iterations) | D1; measured below, tree search wins at equal budgets for three, so the threshold stays at three |
| Tree search | Each member's move a level of the tree (the game's own order); a new position evaluated where it stands (`playout_rounds = 0`); the value ranked: a capture after p moves at 0.1 · p / 64, an evaluation at 0.2 + 0.8 · v / (2 × the root's evaluation), clamped to 1; exploration 0.1; the most visited line as the line; no draws (`playout_move` is the game's first, greedy move) | Measured on the seeds 201–500 of `capture-3`, never on the experiments' seeds: exploration 0.05–0.25 capture alike, 0.5 and above later; the design's two greedy playout rounds captured later (at 0.25, 9.6 against 8.1 rounds over 100 seeds), as greedy playouts send every pursuer down the same route; a scale of the root's evaluation alone captured later than twice it |
| Levels | 3: group 3, budget 2,000; 4: group 4, budget 3,000; no noise, no reaction | Step 8 found noise and reaction worse; level 4 at the design's 20,000 (or even 8,000) breaks the speed floor, at 4,000 it kept 51–52 %, at 3,000 57–64 % |
| Three pursuers in the capture game | `capture-3`: the arena of `capture-1/2`, three pursuers starting at least six moves from the evader and out of its sight, the evader searching by alpha-beta (20,000 nodes per move), `capture_gap` the rounds to capture (no exact value, `capture_optimal` 0), a cap of 60 rounds | A clean, deterministic measure of the search alone, independent of the game's noise; the strongest evader at hand |
| Experiment knobs | A variant's `"search": "alpha-beta" \| "monte-carlo"` and `"budget"` on a level above 0, through `Simulation::override_strength_level` | The method comparison at one level and equal budget, in play and in the capture game |
| Experiments | New `strength-hard.json` (Hard, level 2 against 3 and 4, `game-hard.json`'s gates on success, overlaps and stuck episodes; pursuit duration reported, the user's decision), `strength-capture.json` (capture-1/2/3, capture gap and uncaptured *not worse*), `search-methods.json` (capture-3, 500 seeds from 501, tree search *better* than alpha-beta); `game-hard.json` and `capture.json` keep level 2 alone | A second candidate in those files widens level 2's intervals by Holm: `capture.json`'s level 2 then fails *better beyond 25 %* |
| Speed floor | `kinetra_dotio_strength_speed` holds the levels 2, 3 and 4 each to 50 % | The user's floor for every level |
| Inspector | SEARCH shows METHOD (ALPHA-BETA or MONTE CARLO) for a member | Which search set the goal |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Level 0 is today | `kinetra_bench run standard.json --events --recorded standard.recording.csv`: *Every run equals the recording* | Targeted |
| Tree search from three | A group of three at level 3 by tree search, paths ending at the goals, the same twice, no draws; two pursuers at level 3 and a level without a tree by alpha-beta | Unit |
| Rewards | In [0, 1], captures below every evaluation, sooner lower, exactly 1 at the scale (a rounding past 1 found while measuring), a scale below 1 refused | Unit |
| The planner | Three pursuers in one group at level 3 with goals; an override by alpha-beta, by level 0, and back | Unit |
| Variants | `search` and `budget` parsed whatever the order, and their faults | Adapter |
| Determinism | The strengths 1 to 4 equal on one and four threads; the smoke experiment with `level-4` and `capture-3` equal on two threads and one | Adapter, smoke |
| `capture-3` | The same per seed, within the cap; tree search and alpha-beta play other games | Adapter |
| Kinetra#224 | Evaluation and move order equal to a test-local breadth-first search with and without the table; `with_rules()` equal to a game built with its rules | Kinetra unit |
| Acceptance | `strength-hard.json`, `strength-capture.json`, `search-methods.json` | Measured |
| Speed | `kinetra_dotio_strength_speed` | Soak (main) |

## Measurements

All Release, GCC, Linux, four threads, one build, paired by seed.

**Against level 2** (the experiments as bundled; Holm's levels per candidate):

| Experiment | Candidate | Gate | Change | Interval | Verdict |
| --- | --- | --- | --- | --- | --- |
| `strength-hard.json` (30 seeds × 180 s) | `level-3` | `pursuit_s`, reported (measured against the 10 % bound at Holm's level, before the decision) | +6.9 % | [+0.8 %, +13.2 %] | **worse** |
| | `level-4` | | +6.0 % | [+0.4 %, +12.1 %] | **worse** |
| | `level-3-alpha-beta` | | +4.1 % | [−1.0 %, +9.5 %] | not worse |
| | `level-4-alpha-beta` | | +7.0 % | [+0.5 %, +14.1 %] | **worse** |
| | all four | `pursuit_success`, `overlap_ticks`, `stuck` | within −0.4 to +0.1 %, 0, −29 to 0 % | | not worse |
| Same file, seeds 1–120 (a check, not the gate) | `level-3` | `pursuit_s` | +2.9 % | [−0.7 %, +6.5 %] | not worse |
| | `level-4` | | +2.0 % | [−1.6 %, +5.6 %] | not worse |
| | `level-3-alpha-beta` | | +2.6 % | [−1.2 %, +6.5 %] | not worse |
| | `level-4-alpha-beta` | | +3.4 % | [−0.3 %, +7.4 %] | not worse |
| `strength-capture.json` (200 seeds) | `level-3` | `capture_gap`, not worse within 10 % | −11.2 % | [−23.2 %, −1.8 %] | not worse |
| | `level-4` | | −8.9 % | [−19.6 %, +0.8 %] | not worse |
| | `level-3` / `level-4` | `uncaptured`, within 1 in 100 | −66.7 % / −44.4 % | | not worse |

- **Per scenario, play** (seeds 1–30, s per pursuit): `hard` 1.97 (level 2), 2.04 (3), 2.08 (4); `hard:mixed` 1.35, 1.50, 1.42. Over 120 seeds: `hard` 2.00, 2.04, 2.03; `hard:mixed` 1.27, 1.30, 1.29.
- **Per scenario, capture gap** (rounds per start): `capture-1` 2.24, 1.25, 1.69; `capture-2` 1.42, 1.29, 1.21; `capture-3` 8.81, 8.53, 8.47.
- **Reading.** In the capture game the levels 3 and 4 capture sooner. In play a larger group does not shorten pursuits: every candidate lies 2 to 3.4 % above level 2 over 120 seeds, and the paired spread of ±6 % on 30 seeds pushes that small loss past the 10 % bound on seeds 1–30 for three of the four candidates. Looking for the cause on the seeds 31–60 (goals one, two or three rounds ahead for tree search, goals for the nearest two members only, more budget for two pursuers) moved the figures within that noise and found no lever; the evaluation by distances alone gives a larger group nothing to cut off with, which step 11's weights (territory, exits) are meant to change.
- **Strength order** (reported): capture gap 4.16 → 3.69 → 3.79 rounds per start pooled (level 2 → 3 → 4); pursuit duration on `hard:mixed` 1.27 → 1.30 → 1.29 over 120 seeds.

**Alpha-beta against tree search for three pursuers, equal budgets** (`search-methods.json`, `capture-3`, 500 seeds from 501, which no setting was chosen on): tree search **better**, 8.59 against 8.93 rounds, −3.8 % [−6.9 %, −1.4 %]; at level 4's budget (3,000) −3.6 % [−6.5 %, −1.4 %]. On the seeds 1–200 both budgets give −0.7 % [−3.7 %, +2.3 %]. In play the two are alike (above). So the threshold of three is kept.

**Speed** (`kinetra_dotio_strength_speed`, serial, 4 seeds × 60 s on Hard; three runs): level 2 keeps 75 %, level 3 63–72 %, level 4 57–64 % of level 0's updates per second (level 4 at 4,000: 51–52 %). Per update over `strength-hard.json`'s games: level 0 44 µs (`game-hard.json`), level 2 54, level 3 59 (by alpha-beta alone 54), level 4 65 (57). The slowest decision, the largest wall time over the runs on a shared machine: level 2 3.1–6.2 ms, level 3 2.1–4.3 ms (alpha-beta 1.9–2.0), level 4 7.5–8.2 ms (alpha-beta 2.6–3.2) by scenario.

## What and why

- `labs/dotio/include/dotio/ai/pursuit_search.h`: `StrengthLevel` gets `budget` and `monte_carlo_from`, the levels 3 and 4 run; `PursuitSearch` searches by alpha-beta or UCT; `NoisyPursuitGame` gives the tree its greedy playout move and rewards; the planner takes a level override and builds its game once per window.
- `searched_strength` is gone: STRENGTH, `validate()` and the bench take 0 to 4.
- The bench adapter: `search`, `budget`, `capture-3`; three experiments; the speed floor for three levels.

Part of #248 (step 9), so it closes nothing.

## Verification

- **Level 0 equals the recording.** `kinetra_bench run labs/dotio/experiments/standard.json --events --recorded labs/dotio/experiments/standard.recording.csv`: *Every run equals the recording*.
- **Targeted suites** (`headless`, Release): `ctest --preset headless -R '^kinetra_dotio(:|_metamorphic:|_bench_adapter:|_bench_smoke$|_cornered_smoke$)' -LE 'soak|slow'`: 122/122 passed.
- **Speed floor.** `kinetra_dotio_strength_speed` passed three times (figures above).
- **Kinetra#224's suites**: `ctest --preset headless -R '^kinetra_(pursuit_game|game_search|monte_carlo)'` in Kinetra: 38/38.
- **Static checks**, all clean: `tools/tidy/tidy_changed.py --base origin/main` (8 runs), `check_math.py --base origin/main`, `check_test_input.py`, `check_docs.py`, `check_copies.py --base origin/main`, clang-format.
- **After merging `main`** (pointer at Kinetra `69146b4`): the targeted suites 122/122 and the standard recording again.
- **Not run locally:** the `dev` preset (Debug), graphics and Windows; CI covers them.

## Review notes

- **The play gate.** On the experiment's 30 seeds, `level-3`, `level-4` and `level-4-alpha-beta` were *worse* on pursuit duration against the 10 % bound (the interval wholly above zero, its upper end past 10 %); over 120 seeds every candidate is *not worse*, within +2 to +3.4 %. The user decided (#248): `pursuit_s` is reported, not gated, in `strength-hard.json`, and the requirement moves to step 11. With that file, `kinetra_bench run strength-hard.json` exits 0, every candidate *equivalent* (every gate passes); `pursuit_s` shows in the descriptive table, `level-3` +6.9 % [+1.9 %, +12.0 %] at 95 %.
- **Determinism.** Tree search draws nothing (greedy playouts, no noise at these levels); its scores use Kinetra's platform-independent logarithm. The rewards are computed share-first and clamped, since (1 − r) × e / s rounded to 1.0000000000000002 at e = s.
- **No Lab pointer commit**: the pointer moves by Kinetra's `lab-pointer` workflow after Kinetra#224.


---
_Generated by [Claude Code](https://claude.ai/code)_
