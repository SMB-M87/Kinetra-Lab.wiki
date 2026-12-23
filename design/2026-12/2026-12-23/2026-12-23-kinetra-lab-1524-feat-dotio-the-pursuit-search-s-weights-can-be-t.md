# feat(dotio): the pursuit search's weights can be tuned; level 2 stays off by default

*Pull request [SMB-M87/Kinetra-Lab#1524](https://github.com/SMB-M87/Kinetra-Lab/pull/1524), merged 2026-12-23 from `feat/248-dotio-search-tuning`.*

## Problem

At level 2, Dotio's enemies search a pursuit game before they choose where to run. Three weights rate a position: territory, exits and distance. They were constants in the code and could not be changed from an experiment, so nobody knew whether better ones exist, or whether level 2 is good enough to become the default. This step makes them settable, tunes them once and gives the verdict.

**Outcome: the tuned weights are not used, today's stay, and level 2 stays off as the default.** The game plays as before.

## Decisions

The rows marked † are chosen by the orchestrator on the user's delegation of 2026-12-22, not yet seen by the user.

| Decision | Choice | Why |
| --- | --- | --- |
| Where the weights live | In the strength level, 0/0/8 (territory/exits/distance) at every level | A level without weights of its own plays as before |
| What a bench variant can set | `weights`, and per difficulty `presets` with `movement` and `pursuitCycles` | The tuning needs the first, the sweep of Easy and Medium the second |
| Snapshots | A level with today's weights is stored as before; other weights are written after it | Snapshots of the normal game keep their text |
| Rounds of tuning † | One, at level 2 | 120 candidates show no sign of 10 % shorter pursuits |
| Which weights go into the verdict † | Today's, unless the tuned ones have a better capture gap with the interval below zero **and** pursuits not worse than 5 % for each player. *Inconclusive* keeps today's | No candidate passed the tuning, and it never ran today's weights. Set before the comparison ran |
| When level 2 becomes the default † | Capture gap better beyond 25 % **and** pursuits not worse than 5 % for each player, both on seeds 301–500 | Set before the verdicts ran. The capture gap misses, so level 2 stays off |
| The two verdict files that fail | They stay, gates unchanged | They document a result; a looser gate would hide it |
| Levels 3 and 4, and the presets sweep | Not tuned, not run | Their verdicts pass with today's weights and presets |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A variant sets weights and presets; wrong ones are refused | `bench_adapter_tests.cpp`, `pursuit_search_tests.cpp` | dev |
| Today's weights and presets written out play as none; others play another game | `bench_adapter_tests.cpp` | dev |
| Snapshots keep the weights, and today's leave the text as it was | `snapshot_tests.cpp` | dev |
| A level has the same weights and settings in all ten files that name it, on the seeds held out for them | `bench_adapter_tests.cpp`, "the verdict files name one variant per level" | dev |
| A candidate's weights in the capture game go to the pursuers only; the largest weights play; a logged run plays its variant; a snapshot keeps a plan's weights apart from later ones | Five tests of the check, in 6b835f5e | dev |
| Are the tuned weights better, and is level 2 good enough? | The three runs below | Bench workflow |

## What and why

Part of #248: step 5 of the plan in #1430.

- **Dotio:** evaluation weights per strength level, used by the planner and stored in snapshots.
- **Bench adapter:** `weights` and `presets` in a variant. In the capture game with three pursuers, the evader keeps today's weights, so a candidate cannot win by weakening its opponent.
- **Experiments:** three tunings, the experiment behind them, a presets sweep and eight verdict files. Each description says what its run found, or that it was not run.

## Verification

Risk level: Targeted (`verify_impact.py --base origin/integration/optimisation-paths-tuning`).

Changes are in percent of the baseline, with the 95 % interval in brackets; in `verdict-strength` and `verdict-strength-agreed`, which judge two candidates at once, it is 97.5 %, and for levels 2 to 4 in `verdict-speed` between 95 % and 98.33 %. The capture gap is the number of rounds to a capture beyond the exact optimum; lower is better, as for pursuit time.

**1. The tuning**, [run 51189808061](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51189808061): level 2 against level 0, both with smoothed routes. None of the 120 candidates passes. The best, 3/56/458, on the validation seeds 2101–2160:

| Figure | Result |
| --- | --- |
| Pursuit time, both players pooled | −0.6 % [−4.5, +3.2]: **misses** "better beyond 10 %" |
| Capture gap, capture-1 | −73.3 % [−145.3, −18.5] |

**2. Tuned against today's weights**, [run 51222790515](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51222790515), level 2 with smoothed routes, seeds 3001–3200:

| Figure | Tuned against today's weights | Result |
| --- | --- | --- |
| Capture gap, pooled | −18.8 % [−47.2, +2.4] | **Not better**: the interval is not below zero, so today's weights stay |
| capture-1 / capture-2 | 0.0 % [−23.4, +23.4] / −40.9 % [−98.6, −4.8] | |
| Pursuit time, `hard` / `hard:mixed` | −1.7 % [−4.6, +1.3] / −0.6 % [−3.7, +2.6] | Not worse than 5 % |

As a reference, level 0's capture gap is 52.9 % [+27.2, +84.1] larger than level 2's with today's weights.

**3. The verdicts**, [run 51224830615](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51224830615), each file once, with today's weights and the code of cf9ee0e3. Level 2 has smoothed routes and is compared with today's game, unless named:

| File | Figure | Result |
| --- | --- | --- |
| `verdict-capture`, seeds 301–500 | Capture gap −43.7 % [−66.5, −24.0]; uncaptured starts 3.5 % → 1.8 % | **Fails** by one point: the interval must clear 25 % |
| `verdict-hard`, seeds 101–130 | Pursuit time +8.4 % [+2.0, +15.1], where 10 % shorter is asked | **Fails**: longer, not shorter |
| `verdict-pursuits`, seeds 301–500 | Pursuit time −0.8 % [−3.8, +2.3] on `hard`, −4.2 % [−7.4, −1.0] on `hard:mixed` | Passes 5 % |
| `verdict-paths`, seeds 101–130 | Turning −23.3 %, peak curvature −37.2 %, path length +0.1 % [−0.6, +0.9] | Passes |
| `verdict-band` (Easy and Medium), seeds 101–130 | Pursuit success −0.6 % [−2.4, +1.2], pursuit time +0.7 % [−4.0, +5.5] | Passes 10 % |
| `verdict-speed`, against level 0 with smoothed routes | Updates per second: level 2 −7.8 %, level 3 −14.1 %, level 4 −18.6 % | Passes the 50 % floor |
| `verdict-strength`, seeds 101–130, against level 2 | Pursuit time: level 3 −2.4 % [−8.3, +3.4], level 4 −3.3 % [−9.2, +2.6] | Passes 10 % |
| `verdict-strength-agreed`, seeds 1–30, against level 2 | Level 3 −2.6 % [−8.9, +3.8], level 4 −3.3 % [−9.3, +2.5] | Passes 10 % |

`verdict-capture.json` and `verdict-hard.json` exit 1 on purpose. No test and no CI job runs a verdict file: CTest and CI run only `smoke`, `soak` and `standard`, and the tests read the verdict files without playing them.

**Checks on this head:**

- The Dotio adapter's `dev` tests and its smoke: 28 of 28 pass. They cover the last commit, which changes only descriptions in 13 JSON files; a comparison with the commit before confirms that nothing else in them differs.
- `clang-format`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` and `check_math.py`: clean.
- No new row in `tools/verify/impact.md`: Dotio's row covers every file here, and there is no new suite.

**Earlier, on the code of cf9ee0e3:** the 310 Dotio `dev` tests and `tidy_changed.py` were run and not repeated on this head; their results are superseded by the check's run below. CI is no record here: on a step of the train it builds and tests no code. Without weights in the variant, the standard recording was equal, and so were 48 runs at levels 0 to 4 against a bench without this change.

**By the check subagent, on 6b835f5e with its five new tests:** 315 of 315 Dotio `dev` tests pass (in two parts, 267 and 48), and `tidy_changed.py` is clean.

**Not run:** the tests labelled `soak`, which are the soak experiment, the standard experiment as a test and the pursuit search's speed floor (`kinetra_dotio_strength_speed`); the tunings of levels 3 and 4; `presets-sweep.json`.

## Review notes

- **The two pursuit verdicts disagree.** On 30 seeds level 2's pursuits are 8.4 % longer, on 200 other seeds they are not. The larger run weighs more, but neither shows the 10 % gain #248 hoped for.
- **The capture gap misses narrowly.** Level 2 does capture sooner; what is not shown is that the gain is more than 25 %. There was no rerun and no other limit.
- The tuned weights look better on capture-2 alone, but the rule asked for both capture scenarios pooled.

### For the next worker

- Step 8b gives Dotio's default only the smoothed routes at level 0, if they pass on seeds 5001–5200 (*Decisions* in #1430). `verdict-paths` was measured with level 2, so it does not count there.
- Seeds 1–30, 101–130, 301–500, 2001–2160 and 3001–3200 have been used: a new verdict needs others.
- A change to a level's weights goes into all ten files that name it; the test fails otherwise.
- `exits` does nothing in the capture game, which has no exits.

Sessions: [worker: step subagent of the manager](https://claude.ai/code/session_01PNJvEo7aVh5564kLC24tt1) · [second manager](https://claude.ai/code/session_01PNJvEpkxKs6nXXiH4Fgnuo) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo)

Effort: 290k tokens written (≈ 446 pages) · 45.9M read · $39.81 at 2026-12 prices, 03:16 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo7aVh5564kLC24tt1","role":"manager","model":"opus","step_model":"opus","written":289884,"read":45895116,"usd":39.81195334,"at":"2026-12-23T03:16:00Z"} -->

https://claude.ai/code/session_01PNJvEo7aVh5564kLC24tt1


---
_Generated by [Claude Code](https://claude.ai/code)_
