# Dotio game search baseline: mixed player, capture value, game experiments (#248 step 6)

*Pull request [SMB-M87/Kinetra-Lab#472](https://github.com/SMB-M87/Kinetra-Lab/pull/472), merged 2026-12-05 from `feat/dotio-game-baseline`.*

Part of #248, step 6 ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#plan-in-pull-requests)): the baseline in Lab Dotio. It uses Kinetra's `pursuit_game.h` and `retrograde.h` (Kinetra main `de15224`, recorded by #469).

## What and why

The baseline the game search (steps 8 and 9) is measured against. No behavior change: the standard recording stays bit for bit.

- **Mixed player** (D8). A scenario names its player: `hard` is today's walker; `hard:mixed` draws one strategy per seed from a stream of its own (`mixed_strategy()`): walker, evader or kiter. `:evader` and `:kiter` name one strategy, for diagnosis.
  - Evader: every third tick it moves to the linked cell, or stays, where it keeps the most territory. That is one round of `kinetra::PursuitGame` on the 25×25 window, without search, against the four nearest enemies it saw in the last 2 s. It never shoots.
  - Kiter: it keeps the nearest enemy in sight at 0.9 of its shooting range, and shoots.
  - Both walk like the walker when they have nothing to do. A mixed seed that draws the walker plays the walker's game.
- **Capture scenarios** `capture-1` and `capture-2` (D7).
  - Arena: the largest connected part (at least 64 cells) of a 16×16 cut from the seed's terrain. Cells are linked like `plan_route` links them. Capture uses the grid's own sight test between cell centers.
  - `retrograde_analysis` solves the game at equal speeds. The start is drawn among states captured in 4 rounds or more. The evader plays the table's best move; the pursuers play level 0, a step along a shortest route. The cap is 4 × value + 20 rounds.
  - New columns `capture_gap`, `capture_optimal`, `uncaptured`, and the metrics `capture_gap` and `uncaptured`.
- **`slowest_decision_ms`**. `Application::time_decisions()` runs the tick with Kinetra's `SystemTimes` hook around DECIDE. It is off by default and only reads a clock.
  - It is a column of `statistics.csv`, not of `runs.csv`: a wall time can't be a compared column.
- **`strength`** is read. Only 0 is valid; 1–4 fail with a message pointing to steps 8 and 9.
- **Experiments** with D12's gates, baseline `today` = `{"strength": 0}`:
  - `game-hard.json`: `hard`, `hard:mixed`, 30×180 s. Gates: `pursuit_s` better beyond 10 %, pursuit success not worse within 1 %, overlaps within 1 per run, stuck within 10 %.
  - `game-band.json`: `easy`, `medium`, `easy:mixed`, `medium:mixed`. Gates: success and duration equivalent within 10 %, the rest as above.
  - `capture.json`: 200 seeds of each capture scenario. Gates: `capture_gap` better beyond 25 %, `uncaptured` not worse within 0.01 per run.
  - The candidate `level-2` plays strength 0 until step 8. So `game-hard.json` and `capture.json` exit 1 on `main` by design (*not better*), and `game-band.json` passes.
  - Level 4 is not in the files yet; step 9 adds it.
- `smoke.json` adds `hard:mixed` and `capture-1`, so the two-thread vs one-thread check covers them.

## Baseline (2026-12-05, Linux, GCC, Release, 4 threads; 22 s, 47 s, 157 s)

The mixed player in seeds 1–30: 15 walkers, 7 evaders, 8 kiters.

| Scenario | Pursuit success | Pursuit (s) | Spread of a paired difference, success / duration | Slowest decision (ms) |
| --- | --- | --- | --- | --- |
| easy | 71.3 % | 3.99 | ±7.6 % / ±8.1 % | 0.35 |
| medium | 91.6 % | 2.95 | ±3.0 % / ±8.2 % | 0.26 |
| hard | 98.6 % | 2.05 | ±0.7 % / ±7.6 % | 0.20 |
| easy:mixed | 88.5 % | 2.26 | ±9.9 % / ±22.0 % | 0.31 |
| medium:mixed | 97.0 % | 1.80 | ±2.9 % / ±21.8 % | 1.10 |
| hard:mixed | 99.5 % | 1.45 | ±0.6 % / ±17.2 % | 0.34 |

| Capture | Value (rounds) | Gap (rounds) | Uncaptured |
| --- | --- | --- | --- |
| capture-1 | 9.45 | 3.50 | 6.5 % |
| capture-2 | 11.07 | 3.67 | 3.0 % |

- Hard runs at about 16,500 ticks/s with either player.
- One arena with two pursuers (~170 cells, ~16 M states) solves in 0.7–2.7 s.
- Spread: the 95 % half-width of a scenario's relative paired difference, assuming independent runs (1.96·√2·SD/√30/mean). Pairing by seed only narrows it.

## For step 8

- **The mixed player shortens pursuits; it does not lengthen them.**
  - The evader breaks sight often but is found again within a second: on Hard, 7.8 pursuits per enemy-minute of 0.91 s each, against the walker's 3.6 of 2.05 s.
  - The kiter keeps its enemy in sight: 1.8 pursuits of 1.22 s.
  - `hard:mixed` therefore has 99.5 % success and 1.45 s per pursuit.
- **D12's 10 % margin is tight with the mixed player.** Its strategies differ per seed, so pursuit duration varies by ±17–22 % per scenario.
  - Pooled: about ±9 % on Hard and ±8 % over the band's four scenarios.
  - So *better beyond 10 %* on `game-hard.json` needs a gain near 20 %, unless pairing narrows the interval.
  - Today's walker alone resolves the 10 % band.
- **`slowest_decision_ms` is noisy**: a wall-time maximum over 30 runs, 0.2–1.4 ms between two runs of the same games on this machine. D12's 2 ms has that much margin.
- Step 8 decides on the 10 % margin with the real paired spread: the same seed, only `strength` differs. If that is still too wide, `pursuit_s` gates the walker scenarios and the mixed ones are reported. `slowest_decision_ms` stays reported only, as D12 says.

## Verification

- `kinetra_bench run labs/dotio/experiments/standard.json --recorded …standard.recording.csv`: **Every run equals the recording** (36 runs). The new columns are reported as not compared.
- `ctest --preset headless -R '^kinetra_dotio(:|_metamorphic:|_bench_adapter:|_bench_smoke$|_cornered_smoke$)|^kinetra_bench' -LE 'soak|slow'`: 141/141 passed.
- New adapter cases cover:
  - the mixed draw and each strategy;
  - the evader never shooting;
  - strength 0 equal to `{}`;
  - the decision timed;
  - the arena: connected, links between eight-neighbors, symmetric sight, the same per seed;
  - a capture run: never under the exact value, the same per seed, its event log empty.
- `tools/tidy/tidy_changed.py --base origin/main` clean. `check_math.py` nothing new. `check_test_input.py` clean. `check_docs.py` every link resolves.
- The three experiments run in Release; figures above. The Kinetra suites of the pointer range ran in Kinetra's PRs and #469.
- Not run locally: the `dev` (Debug) preset and Windows; CI covers them.

## Review notes

- The capture table is computed per run, so baseline and candidate each solve it. That is simple and costs 157 s for `capture.json`.
- The evader uses equal speeds in its one-round look-ahead. The speed ratio from settling speeds comes with step 8's game in Dotio's `ai/`.
- The cell graph and arena helpers live in the adapter (test code). Step 8 moves what the game needs into Dotio's `navigation/`.

https://claude.ai/code/session_01PNJvEoLf4EtYTz9WGD4HHn

---
_Generated by [Claude Code](https://claude.ai/code)_
