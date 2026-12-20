# feat(dotio): rule player, baselines and the evaluation executable (#1189 L2)

*Pull request [SMB-M87/Kinetra-Lab#1209](https://github.com/SMB-M87/Kinetra-Lab/pull/1209), merged 2026-12-20 from `feat/1189-l2-dotio-agent-player`.*

Step L2 of the plan in #1191.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the view is fixed | Each policy sends `view 1280 720` as its first line, so the episode's record carries it and `kinetra_dotio --replay` plays it; the record's config also names `view`, `policy` and `difficulty` | A view set outside the channel would not be in the record, and the replay would diverge; no change to `main.cpp` |
| The bolt's speed | `observe` answers `player.bolt_speed` (world units, as the velocities); `Player::shot_speed()` is the one place it is computed, used by `shoot` too | `kinetra::intercept_time` needs it; a constant copied into the player would drift from Dotio's rule |
| Policies step themselves? | No: a policy sends `go`, `shoot`, `cease` only; the runner's `step <decision_ticks>` (default 6) moves time | Kinetra's runner already steps a decision that moved no tick, and `run-to` is not allowed |
| What a turn sends | Only what changed since the last turn (`go`, `shoot`, `cease`) | Keeps the sparse record small: a 20-minute run would otherwise hold two lines every 6 ticks |
| The rules player | Arrows that close in push out of their line (`lerp` of away and sideways by `arrow_side`), enemies push by distance, KAMIKAZE more, every enemy in `crowd_reach` adds a flee direction, `momentum` keeps the last stick; it shoots where the enemy with the soonest `intercept_time` will be, scaled by `aim_lead` | 14 named weights, hand-set and the same for all four difficulties in L2; L3 tunes them per difficulty |
| The watchable replay | The best and the worst seed's episode is played again from its record with `AfterDeath::wait` while `ReplayRecorder` records it; the replay must arrive, may differ only in the fingerprint of the record's last frame, and must end with the episode's outcome, or no replay is written and the run exits 2 | The live game and the replay window both wait at death; an episode runs with `restart` (the `ControlledRun` default), and the fingerprint differs only at the death frame |
| `rules` without `--weights` | Plays the committed `weights-<difficulty>.json`, built into `kinetra_dotio_agent_logic` (`committed_rule_weights`, a file CMake writes from the four JSON files, as Evo stores its schools) | The executable's defaults are the evaluation, and they work from any folder; L3's tuned files reach the default on the next build |
| Names | Library `kinetra_dotio_agent_logic`, executable `kinetra_dotio_agent` | CMake needs two names; the plan named both `kinetra_dotio_agent` |
| Default difficulty and seeds | `legendary`, seeds 1001–1032, cap 1200 s, as the plan's measure | The executable's defaults are the evaluation |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| An episode of each policy is deterministic, on 1 and 4 threads | `kinetra_dotio_agent_tests`: the same seed twice and jobs 1 vs 4 give equal results (fingerprint, seconds, record) | unit |
| A recorded episode replays | The record names the view and replays to the same fingerprints (`replay_run`); the smoke plays one with `kinetra_dotio --replay` | unit, smoke |
| The `dotio-replay` opens and plays to its end | `open_replay` takes it, `ReplayPlayer` reaches the end without a divergence | unit |
| flee outlives idle on EASY | Median over 8 seeds, 60 s cap | unit (a smoke, not a measure) |
| The executable | `kinetra_dotio_agent_smoke`: 2 seeds, 20 s cap, the lines, the summary with `p10`, the files, a replay, the refusal of weights with `flee` ("--weights FILE goes only with --policy rules") | smoke |
| The executable's defaults are the evaluation (review) | `kinetra_dotio_agent_smoke` runs it with no option: exit 0, 32 lines of `rules` on `legendary`, `"episodes":32`; and `--seeds 1001-1002 --cap-seconds 20` alone prints the same lines as naming `--policy rules --weights weights-legendary.json --difficulty legendary`. `kinetra_dotio_agent_tests`: `committed_rule_weights(d)` equals each committed `weights-<d>.json` | smoke, unit |
| The player's rules | `flee_turn`, `rule_turn` (lead, range, the stick within [-1, 1], an arrow that closes vs one that leaves), `turn_lines`, the weights' round trip and refusals, the four committed files | unit |
| The cap fits a replay | `static_assert(agent_cap_seconds * real_time_ups <= replay_longest_ticks)` in `episode.cpp`; `kinetra_dotio_agent_tests`: `agent_settings` refuses 1200.01 s with "the longest run a replay holds", and its 1200 s cap fits `replay_longest_ticks` | build, unit |
| A replay asked for and not made fails the run | `watchable_replay` throws with the seed and the reason (a record with no frame: "No replay of seed 1005"); the executable's `main` turns it into exit 2 | unit |
| A replay that diverges from its episode is not written (review) | `kinetra_dotio_agent_tests`: a record whose middle checkpoint's fingerprint is flipped throws "No replay of seed 1005: the replay diverged from the episode at frame F (fingerprint)"; an episode outcome one second off throws "the replay ended another round than the episode scored"; the replay window's round of seed 1005 has the episode's `seconds`. Both new cases fail with the check removed (tried). The executable computes the best and the worst replay before writing either | unit |
| A cap under one tick is the agent's refusal | `agent_settings` refuses 0.001 s and 0 s with "one tick or more", and takes 0.02 s as one tick; by hand, `--cap-seconds 0.001` exits 2 with that message | unit, by hand |
| A capped clean round counts | The open `outcome` carries `counts` from `Simulation::round_counts()`: 1 for a clean EASY run, 0 after one invulnerable frame, 0 after a balance change, and 0 when that round ends with no tick between the change and the end (one predicate, `balance_off_preset()`, in `finish_tick`, `end_round` and `round_counts`); the 5 s capped EASY rules episode scores `counts` true | unit |
| The tester's 13 tests | Aim and lead, the soonest target, pushes, momentum and calm, turns, weight refusals, scores, the summary's numbers, the settings, the capped record, rules > 1.5 × flee on LEGENDARY | unit |
| L1 nits | The recenter test fires a bolt after the recenter and checks it flies toward the held absolute point (fails if the frame conversion is removed: tried); the radius test checks 0.8 and `bolt_speed` 0.244 | unit |

## What and why

Part of #1189 (step L2 of #1191; the issue closes with L4).

Dotio gets an agent that plays it in the process, through the agent channel:

- `labs/dotio/include/dotio/agent.h`, `labs/dotio/src/agent/{episode,policies}.cpp`: the library `kinetra_dotio_agent_logic` (headless; links `kinetra_dotio_replay`, `Kinetra::Control`, `Kinetra::Experiment` privately): Dotio's `EpisodeRun` over `ControlledRun`, the policies `idle`, `flee` and `rules`, the weights file, the score per episode, the summary through `kinetra::describe()` and `kinetra::quantile()`, and the watchable replay.
- `labs/dotio/src/agent/main.cpp`: `kinetra_dotio_agent --policy idle|flee|rules --weights FILE (rules only; default the committed file of the difficulty) --difficulty D --seeds A-B --cap-seconds N --decision-ticks N --jobs J --out DIR`. It prints a JSON line per seed and the summary; with `--out` it writes `<policy>-<difficulty>-episodes.jsonl`, `-summary.json`, `records/<policy>-<difficulty>-<seed>.run` and `<policy>-<difficulty>-best-<seed>.txt` / `-worst-<seed>.txt` (`dotio-replay`, opened in Dotio's replay window).
- `labs/dotio/agent/weights-<difficulty>.json`: hand-set weights, built into the library (`committed_rule_weights`, from `src/agent/committed_weights.cpp.in`) as the default of `rules`.
- `observe` answers `player.bolt_speed`; `outcome` answers `counts` before the round ends too (from the run's state), so a capped clean episode counts in the table.
- The agent's cap is at most what a replay holds (compile-time check and a refusal with its reason); a best or worst replay that cannot be made is an error, exit 2.
- `external/Kinetra` moves to Kinetra main 4fd4c3a5 (the episode runner of SMB-M87/Kinetra#633 and `quantile()` of SMB-M87/Kinetra#637).
- The L1 review's nits: the recenter and radius tests, and the presentation's radii through `world_length` instead of a literal 25.

First numbers (Debug, 32 evaluation seeds, cap 1200 s), seconds survived on LEGENDARY:

| Policy | Median | 10th pct | Minimum | Best |
| --- | --- | --- | --- | --- |
| idle | 5.6 | 4.4 | 3.8 | 10.1 |
| flee | 8.1 | 6.5 | 5.7 | 14.6 |
| rules (hand-set) | 14.5 | 11.0 | 7.5 | 25.3 |

On EASY (16 seeds, cap 300 s) the hand-set rules reach the cap on 14 of 16 seeds (median 300 s, 10th percentile 269 s).

## Release video

- **Title card** Dotio plays itself
- **Plain narration** A rule player dodges arrows and leads its shots on LEGENDARY; its best seed of 32, opened in the replay window.
- **Programmer narration** `kinetra_dotio_agent --out out` (rules, legendary, the committed weights) writes `rules-legendary-best-1016.txt`; open it in Dotio's replay window. The same lines a socket client sends, run in the process by Kinetra's episode runner.

## Verification

**On 1b41fef (round 3, xhigh review):** the defaults smoke run is bounded to `--cap-seconds 1` (its length no longer grows with tuned weights), and a replay's last-frame fingerprint difference is allowed only after a death. `ctest --preset dev -R '^kinetra_dotio_agent'`: 30 of 30 in 26 s. `kinetra_dotio_agent --out out` (Debug): exit 0 in 19.6 s, best replay seed 1016, worst 1009, median 14.45 s, p10 10.96 s, best 25.33 s. tidy_changed (10 runs), check_math and check_comments clean; CI green on 1b41fef.

Risk level: Full (`tools/verify/verify_impact.py`: rows of more than one area, the Kinetra pointer).

- `cmake --build --preset dev` of every target `verify_impact.py` names, plus `kinetra_dotio_explain_tests`: no warnings.
- `ctest --preset dev` with the tool's regex after merging origin/main and the tester's fixes: 423 tests, all pass but `kinetra_i4sim_controller_tests_NOT_BUILT` (matched by the control regex, not in the tool's targets); built separately, its 89 tests pass.
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++; `cmake --preset tidy` and `tools/tidy/tidy_changed.py --base origin/main`: clean.
- `check_math.py --base origin/main`: nothing new; Kinetra's `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`: clean.
- On 49419b0 (the tester's three points, after merging origin/main at f6ba68d with the pointer kept at Kinetra 4fd4c3a5): all of the above again; by hand, `--cap-seconds 0.001` and `--cap-seconds 1201` exit 2 with the agent's own messages, and a 3 s EASY run with `--out` writes `counts: true` lines and the best replay.
- On the review's round (0a4d6f1, three commits: the replay's result, the defaults, the shared balance predicate): every target `verify_impact.py` names plus `kinetra_i4sim_controller_tests` builds without warnings; `ctest --preset dev` with the tool's regex: 513 tests, all pass; clang-format `--dry-run --Werror` on the changed C++; `cmake --preset tidy` and `tidy_changed.py --base origin/main`: 10 runs clean; `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`: clean. By hand, `kinetra_dotio_agent` with no option prints the 32 lines and the summary (median 14.45 s, best seed 1016) in 19 s in Debug on one thread.
- Not run locally: the `graphics` preset; the presentation change is the same arithmetic through `world_length`, and CI builds it.

## Review notes

- New row in `tools/verify/impact.md` for Kinetra's control and statistics paths; the agent's suite and smoke join the Dotio logic row (a second `labs/dotio/**` row broke `test_verify_impact`'s one-row assumption).
- `seconds` is the round's float seconds as a double (`14.450000762939453`), as `outcome` answers it.

### For the next worker

- L3: CMA-ES tunes `RuleWeights` through `rule_weight_fields` (name and member, in file order); `read_rule_weights` refuses an unknown or a missing name. The rules player is far from the 20-minute bar on LEGENDARY (best 25 s), so the weights alone may not be enough: walls are not in `observe`, and the player often dies cornered.
- `rules` without `--weights` reads `committed_rule_weights(difficulty)`; CMake rewrites it from `labs/dotio/agent/weights-*.json` on the next build after L3 commits tuned files.
- A summary's `best_seed` and `worst_seed` pick the replays; the fingerprints in the JSON lines are 16-digit hex strings (safe for JavaScript under node).
- Episodes are fast: 32 LEGENDARY seeds of the rules player in about 2 s on 4 threads in Debug.

Sessions: worker (step subagent of the manager) · check: by the manager at Full

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
