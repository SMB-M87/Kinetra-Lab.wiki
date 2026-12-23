# feat(dotio): the enemies follow smoothed routes by default

*Pull request [SMB-M87/Kinetra-Lab#1569](https://github.com/SMB-M87/Kinetra-Lab/pull/1569), merged 2026-12-23 from `feat/248-dotio-smoothed-default`.*

## What and why

Part of #247, step 8b of the plan in #1430. Dotio's enemies now follow smoothed routes by default: fillets at the corners, followed by pure pursuit. This holds at every difficulty; the strength stays level 0. The old cell-by-cell routes stay selectable in code (`cell_by_cell_paths`) and in an experiment (`"pathSmoothing": "none", "pathFollowing": "visible"`).

The verdict was fixed before the run and ran once: [Bench run 51251620116](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51251620116), seeds 5001–5200, today's game against the same game with smoothed routes. Every gate of both files passes.

| Gate | Change, 95 % interval | Verdict |
| --- | --- | --- |
| Turning per cell, six scenarios pooled | −29.3 % [−30.1, −28.5] | better beyond 5 % |
| Peak curvature, pooled | −42.1 % [−42.8, −41.4] | better beyond 10 % |
| Path length per pursuit, pooled | −0.9 % [−1.2, −0.7] | not worse |
| Wall overlap, enemy-ticks per run, pooled | 0.003 → 0.011 | not worse (limit 1 per run) |
| Stuck episodes per run, pooled | 0.119 → 0.12 | not worse (limit 1 per run) |
| Pursuit duration, `hard` / `hard:mixed` | −3.0 % [−6.1, +0.1] / −0.8 % [−4.6, +3.1] | not worse |
| Pursuit success, `hard` / `hard:mixed` | 0.0 % / 0.0 % | not worse |
| Pursuit success and duration, `easy`, `medium` and their `:mixed` | between −0.7 % and +1.1 %; every interval lies within [−4.5, +3.9] | equivalent within 10 % |

Updates per second, not gated: −0.3 % [−0.6, +0.1].

## Two things a reader should know

**1. Smoothing has a bug, which the default now shows to players: #1561.** *Decided on 2026-12-23: this step goes into the train as judged; #1561 is repaired, with a new verdict on fresh seeds, before the train goes to `main`.* Dotio's test "no enemy stands still in a moving state for two seconds" failed on the new default (seed 5, Hard). An enemy beside a wall must first step back to get around it. `kinetra::pursuit_target` treats that waypoint as passed, because it is within one cell and lies behind the enemy in the direction of the next leg. The enemy then pushes against the wall for about 13 seconds, until its pursuit ends. I did not change the smoothing, because the verdict judged this code.

The old routes leave enemies standing still about as often. This count is 90 s around a standing player, seeds 1–200, runs with such an enemy:

| Difficulty | Cell by cell | Smoothed |
| --- | --- | --- |
| Easy | 4 (5 episodes) | 2 (2 episodes) |
| Hard | 61 (125 episodes) | 62 (118 episodes) |

The old test passed because its seed happened to have none. It now keeps the old routes on both difficulties and the new ones on Easy; the failing case stands beside it as a *finding* that expects to fail, and turns red once #1561 is repaired.

**2. The 12 enemy-ticks of wall overlap in `hard:mixed`, seed 5060, are not caused by smoothing.** I replayed that run with events. At updates 9573–9578 and 9590–9595 five to six enemies crowd in a corridor one cell wide. One of them is attacking, so it follows no route at all. One or two neighbours in contact push it up to 1.3 units per update into the wall, at most 2.6 units deep; the metric counts from 2, and an enemy's radius is 20. The three other runs with overlap in the verdict (two of today's game, one smoothed) show the same push on a wandering enemy, also without a route.

## What changes with the default

- **Every world gets it from one place**, the defaults of `PathSettings`: the program, the launcher, the captures, Evo's Dotio school, the agent, the tests and the bench adapter found their worlds with it. No other code sets the paths. The debug menu's *RESET PARAMETERS* returns to it too.
- **Bit for bit the switched-on variant:** a new test compares the full state's fingerprint at each of 1,800 updates, at all four difficulties; a second one compares every column of a bench run. The old routes still give the old recorded fingerprints.
- **Experiments:** the 12 files whose baseline is the game of its day now name the old routes. On seed 9001, `runs.csv` without the timing columns is the same before and after for these 12, and for the eight that already named their paths or play only the capture game. `smoke`, `soak`, `standard` and `wander` name no paths and follow the game's default on purpose.
- **`replay_version` is 2:** a saved replay would meet other enemies. An old one is refused with its reason. The kept test replay is recorded again; `tests/records/hard-11.run` still plays equal, so it stays.
- **Dotio's standard recording** is recorded again. A build with the old default still equals the old recording.
- **Evo: one recorded figure changes**, the exam of the pupil that learns by watching Dotio (`kinetra_evo_arguments:school-exam`): its error goes from 0.0268 to 0.0261. With the old default it still scores 0.0268, so this default is the only cause. Evo's standard experiment gives the same recording byte for byte before and after, with the 10 differences of #1547 that `main` already has. The committed schools were trained while watching the old enemies and stay as they are.

### Two repairs after the tester

- At levels 1 to 4 a smoothed route could skip the goal that the search gives a pursuer (11.1 % of the plans on Hard, strength 2). The way to the goal and the way to the player are now smoothed apart. Level 0 has no goals and plays the same.
- A pursue force so small that its turn radius rounds to 0 no longer throws.

### The agent

`check.jsonl` is recorded again; 16 of its 17 episodes play differently. Over its 16 one-minute episodes, 6 now end in a death instead of 5. That table is too small to judge by, so I also played the committed weights on seeds 1001–1032, up to 20 minutes each. Seconds survived:

| Difficulty | Median | 10th percentile | Worst | Best | Reached 20 minutes |
| --- | --- | --- | --- | --- | --- |
| Easy | 1200 → 1200 | 1200 → 1200 | 1200 → 1200 | 1200 → 1200 | 32 → 32 |
| Medium | 1200 → 1200 | 1200 → 1198.7 | 738.1 → 52.6 | 1200 → 1200 | 30 → 28 |
| Hard | 47.4 → 47.9 | 28.4 → 24.1 | 23.0 → 19.1 | 356.7 → 1200 | 0 → 1 |
| Legendary | 33.8 → 32.7 | 25.1 → 22.7 | 23.8 → 19.0 | 67.2 → 108.9 | 0 → 0 |

The median hardly moves, but **the agent's bad runs get worse** on Medium, Hard and Legendary: it was trained against the old enemies. #1221's final training comes after this step.

### The speed check of #1543

**With `main` a570f106 merged in,** the check is the new one of #1559: a level's added time against a fixed workload. Three runs on `8ac378dd` pass: level 2 adds 18–20 % (limit 35), level 3 44–46 % (70), level 4 62–64 % (95). The table below is the old check, on `0733d325`.

`kinetra_dotio_strength_speed`, three runs each, alternating, under the speed lock. Share of level 0's updates per second:

| Level | Before | After | Floor |
| --- | --- | --- | --- |
| 2 | 70.1–71.0 % | 69.0–70.0 % | 50 % |
| 3 | 54.6–55.6 % | 62.1–62.3 % | 50 % |
| 4 | **45.2–46.3 %, red** | 58.8–59.3 %, passes | 50 % |

This is **not a repair**: level 0 takes the same time, and I changed nothing in the search. The enemies play another game on the check's four seeds, which asks less of the search. The repair, #1559, has since come in with `main`.

## Release video

- **Title card:** Dotio's enemies take the corner
- **Plain narration:** Enemies no longer walk from square to square. They round the corners and come at you in one line.
- **Programmer narration:** The same A* route, with fillets at its corners and pure pursuit to follow it: 29 % less turning per cell and 42 % less peak curvature. Film seed 42 on Hard with PATHS on, beside the same seed with the old routes.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/optimisation-paths-tuning`: rows of more than one area, because Evo's exam figure changes too)

All in the container, on `0733d325` or on a commit whose tested files are the same; CI runs only its light checks on a train step.

- `ctest --preset dev -j2 -R '^kinetra_dotio|^kinetra_evo|^kinetra_menu|^kinetra_capture:'` without Dotio's soak, standard and speed checks: 1,610 of 1,611 pass. The one failure was Evo's exam figure above; with the new figure it passes.
- `ctest --preset dev -j2 -R '^kinetra_bench'`: 85 of 85.
- `ctest --preset graphics -j2 -R 'kinetra_dotio_graphics|kinetra_smoke:dotio|^kinetra_graphics:(settings pause toggle|the debug shortcut opens the menu)'`: 182 of 182.
- Headless (Release): Dotio's standard experiment equals its new recording, the agent check plays all 17 episodes equal to its new table, and the soak experiment ends with exit 0.
- `tidy_changed.py`: 8 runs clean. clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, against the train: nothing found.

**On `dd544e02`,** with the train (`main` a570f106, step 3) merged in: `ctest --preset dev -j3 -R '^kinetra_dotio|^kinetra_evo|^kinetra_bench|^kinetra_menu'` without the soak and the speed check: 1,666 of 1,666 pass. In Release the soak experiment ends with exit 0 and the speed check passes.

**On `8ac378dd`,** after the tester's findings: the 555 tests of `^kinetra_dotio` without the soak and the speed check pass (one of them after its setup was changed, in the same commit), and tidy, clang-format and the Python checks find nothing. Evo's suites were not run again: its school plays at level 0.

**Not run:** Demo's, i4sim's, Reversi's and Skatepark's suites (this step changes nothing they use), the capture program's filmed smoke, the sanitizers and Windows.

## Review notes

- **Where to look:** `PathSettings` in `difficulty.h` is the whole change to the game. The rest is tests, pins and recordings.
- **Why the default sits in `PathSettings` and not in `EnemyTuning`:** helpers such as `play_behavior(…, {})` pass empty path settings. They would have kept the old routes without anyone noticing.
- An experiment that names only one half, such as `{"pathSmoothing": "shortcut"}`, now takes the default for the other half. `paths-methods.json` therefore names both everywhere, and a test asks this of every Dotio experiment with gates that plays the game.
- Two characterization tests of passing moved from seeds 7 and 8 to 6 and 12, because no enemies pass each other there on smoothed routes. Over seeds 1–40 it happens about as often as before: in 23 runs, against 22.

- **Tested and reviewed:** the tester's three points and the reviewer's one are answered below their comments; what is left for later is #1581 and #1587.

### For the next worker

- **#1221:** the table above is the starting point; `check.jsonl` changes again with new weights.
- **#1543:** measure its repair on the old routes too, or the four seeds hide what the search costs.
- **#1561** changes the enemies again: raise `replay_version` and record the same tables.
- Do not build Evo's targets `kinetra_evo_hold_schools`, `…_found_open_world`, `…_hold_open_hunter` or `…_advance_open_world` as part of a build list: they retrain and overwrite the committed schools and worlds.
- **For the train's writer:** the wiki still describes cell-by-cell routes as Dotio's default.

Sessions: [manager, with a step subagent](https://claude.ai/code/session_01PNJvEnCYrrNt5sEFfJS8aF) · [next manager](https://claude.ai/code/session_01PNJvEkbonht58W5q25EkGX) · [tester](https://claude.ai/code/session_01PNJvEkR1unt68Tx1fjHBxK) · [reviewer](https://claude.ai/code/session_01PNJvEnwfT2yMwgzBKPQvML) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 264k tokens written (≈ 406 pages), this post +90k · 53.5M read · $36.91 at 2026-12 prices, 06:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnCYrrNt5sEFfJS8aF","role":"manager","model":"opus","step_model":"opus","written":264026,"read":53513113,"usd":36.9059829,"at":"2026-12-23T06:38:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
