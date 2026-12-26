# feat(dotio): enemies round their corners, and tools to judge and tune routes (train of #247 and #248)

*Pull request [SMB-M87/Kinetra-Lab#1749](https://github.com/SMB-M87/Kinetra-Lab/pull/1749), merged 2026-12-26 from `integration/optimisation-paths-tuning`.*

## What and why

Closes #1627

Closes #1561

Part of #247 and part of #248. Both stay open, because i4sim's steering still has to be tuned (step 9 of the plan, #1430).

**For a player: Dotio's enemies walk differently.** They used to go from grid cell to grid cell. Now they round the corners and come at you in one line, on every difficulty. Against the same game with the old routes they turn 28.9 % less per cell, and their sharpest turns are 41.4 % milder. Pursuits last about as long and succeed as often.

- **A new debug layer, PLAN,** shows which enemies hunt together, where each one goes and what they expect you to do. It is off at the start; set STRENGTH in the debug menu to 2 or higher to see a group.
- **Old Dotio replays no longer play.** They disappear from the list without a message (#1581), and the ghost of an old best run stays away until you set a new one.
- **A new world in Evo can come out differently for the same seed,** because its founders learn at Dotio's school, from the enemies that now walk differently (#1627).
- **Demo and i4sim play as before.**

**What is not switched on:**

| Part | State |
| --- | --- |
| Smoothed routes in Demo | Selectable in an experiment, off by default |
| Assigned formation slots in Demo's Fleet and Swarm | Selectable in an experiment, off by default |
| Flow fields for Demo's crowds | Selectable in an experiment, off by default |
| Dotio's horde that plans ahead (STRENGTH 1 to 4) | Selectable in the debug menu; level 0 stays the default |
| Any-angle routes in Demo and Dotio | [Dropped](https://github.com/SMB-M87/Kinetra-Lab/issues/247#issuecomment-7969045441); no code of them is in this change |
| Smoothed routes in i4sim | [Not built](https://github.com/SMB-M87/Kinetra-Lab/issues/247#issuecomment-7968987891); only their measurement is here |

**For a developer:**

- **Three saved formats get a new version:** Dotio's snapshot (3 to 4), Dotio's replay (2 to 3) and Demo's snapshot (2 to 3). Opening an older file is refused with a message that names its version.
- **`kinetra_bench`** can judge each scenario by itself (`"scenarios": "each"`), so a gain in one hides no loss in another. When a filter such as `--scenario` leaves out scenarios that such a gate covers, the console, `report.md` and `comparison.csv` name them as not judged; the verdict and the exit code still count only what ran.
- **The Bench workflow** also runs tunings, within a time budget (`tune --budget SECONDS`).
- **i4sim's bench** reports turning, peak curvature and path length. Dotio's experiments can set the search's weights and the difficulty presets.
- **Evo's lessons from Demo** use the point an agent steers to, not its first waypoint. The committed schools do not change.
- **v0.3.0's shot `stream`** is chosen again, and its test now checks the whole shot instead of only its start.

## Steps

| Step | Result | Pull request |
| --- | --- | --- |
| 1. Judge per scenario, tune in the workflow | Done | #1458 |
| 2. Any-angle routes | Dropped | #1446, closed unmerged |
| 3. Flow fields | Improved, off | #1560 |
| 4. Demo's motion tuned | Tuned values dropped | Experiments in #1679 |
| 5. Dotio's search tuned | Today's weights and level 0 stay | #1524 |
| 6. The PLAN layer | Done | #1470 |
| 7. i4sim's routes | Baseline measured, smoothing not built | #1459 |
| 8a. Demo's default | Stays; two faults in the selectable paths repaired | #1679 |
| 8b. Dotio's default | Smoothed routes | #1569 |
| Repair: a pursuer pushed against a wall (#1561) | Done | #1589 |
| `main` with Dotio's gifts, elites, hunter and ally | Merged in, Dotio recorded again | #1738 |
| The shot `stream` (#1627) | Done | #1745 |
| Demo's snapshot version, `main` again | Done | #1747 |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| When a default changes | Only if it passes gates fixed before a single run on unused seeds; inconclusive is a miss | A limit that is set after the result proves nothing |
| Dotio's default | Smoothed routes at level 0 | [All gates pass](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51807073515) on seeds 9001–9200, with #1655 in the game |
| Dotio's search, level 2 | Off by default | It captures sooner (−43.7 % [−66.5, −24.0]), but the interval had to clear 25 %. A fault that skipped some of the search's goals was repaired after that run, which was not repeated |
| Demo's default | As today | Turning (−4.7 %) and peak curvature (−10.4 %) had to be better beyond 5 % and 10 %, and neither interval clears its limit |
| Any-angle routes, i4sim's smoothing, the look of PLAN | Dropped, not built, the sketch *Lines* | Chosen on the user's delegation. Any-angle routes were the user's choice of 2026-12-04, but gave no visible gain on top of smoothing |

## For the user to look at

1. **Smoothed routes stay Dotio's default.** *To see it:* `kinetra_dotio --difficulty hard --seed 42` with PATHS on in the debug menu; a build of `main` shows the old routes on the same seed. The hunter was not judged: it first comes after 180 s on Hard, and a judged run ends there (#1732).
2. **On Hard with mixed players, enemies stood still more often in the last comparison:** 0.165 to 0.26 times per run. A [trace](https://github.com/SMB-M87/Kinetra-Lab/issues/1732#issuecomment-8071761231) shows that nearly all of them rest out of sight on purpose, to reload. From the same moment both kinds of route give nearly the same count, and over 600 seeds the totals are 130 and 134. So nothing is repaired here; two follow-ups are in #1732. *To see it:* `kinetra_bench run labs/dotio/experiments/verdict-routes.json --scenario hard:mixed`; its gates then judge that scenario alone, and the output says so.
3. **MEDIUM is harder than intended, and is the hunter's pace right?** Of the rounds played by the rules agent, 67.7 % reach 600 s; the aim was 75 %. The hunter moves at about half your speed. Both came with #1655 and are already on `main`; MEDIUM was measured there on the old routes, not again here. *To see it:* `kinetra_dotio --difficulty medium --seed 2001`; the hunter is announced at 5:48, or at 2:48 on HARD.
4. **The trained agent's bad runs are worse,** because it learned against the old enemies. Its median hardly moves, but the time that nine in ten runs survive falls from 28.4 to 24.1 s on Hard and from 25.1 to 22.7 s on Legendary. This was measured in #1569, before the wall repair and before #1655. *To see it:* `kinetra_dotio_agent --difficulty hard`. #1221 trains it again.
5. **Demo's default, assigned slots and flow fields stay as they are.** None can be switched on in Demo's menu; `labs/demo/experiments` compares them.
   - **Smoothed routes with assigned slots:** agents in Fleet and Swarm stay 21.6 % and 59.1 % closer to their slots, but contacts in Rally rise from 7.9 to 11.5 per run. The slots need a verdict of their own (`verdict-motion.json`).
   - **Flow fields:** 18.3 % more finished trips in Bottleneck and almost no contacts there, but a loss of more than 5 % in Rally is not ruled out (`flow-fields-all.json`).

## Release video

- **Title card:** Dotio's enemies take the corner
  - **Plain narration:** Enemies no longer walk from square to square. They round the corners and come at you in one line.
  - **Programmer narration:** The same A* route, with fillets at its corners and pure pursuit to follow it: 29 % less turning per cell and 41 % less peak curvature. Film seed 42 on Hard with PATHS on, beside the same seed with the old routes.
- **Title card:** What the hunters are thinking
  - **Plain narration:** The pink rings are enemies working together. The numbers show where each of them will be, turn by turn, and the dashed line is where they think you will run.
  - **Programmer narration:** STRENGTH 3 with PLAN on: the lines are the Monte Carlo search's own principal variation, three rounds deep. The scene of #1470 (MEDIUM, seed 85, frame 2798) is from before the new routes, so look for it again.
- **The existing shot `stream`:** a group parts around a rock, passes on both sides and gathers again below it (seed 29, from 91 s, at a quarter of the normal speed).

## Verification

Risk level: Full (`verify_impact.py`). The steps got only light checks in CI. `1a2ef356` holds `main` at `45c41c46` (#1539).

| Check | Commit | Result |
| --- | --- | --- |
| Sanitizers (`asan`), the whole train without the labels `soak`, `slow` and `release-shot`, and a second build for the capture, launcher and presentation suites | `7993437b` | [3276 of 3276, and 754 of 754](https://github.com/SMB-M87/Kinetra-Lab/pull/1430#issuecomment-8077064993), no report. Not covered: the `graphics` tests, the 7 `slow` ones and what came after that commit |
| [Full CI run](https://github.com/SMB-M87/Kinetra-Lab/commit/0853b0154cdf0a5a8261514e1d5bf89ada0ab8d3/checks): Linux, clang-tidy, Windows (UCRT64 and CLANG64) and web | `0853b015` | Green, with `main` at `45c41c46` |
| [Tester](https://github.com/SMB-M87/Kinetra-Lab/pull/1749#issuecomment-8077909313): the whole train's `dev-fast` selection, and four new tests where the steps meet | `97a1ee97` | 3955 of 3955; one minor finding, repaired in `9267a9db` |
| Local, that repair: the bench suites and adapters in `dev`, clang-tidy, the checks | `9267a9db` | 194 of 194; clean |
| Local, all 53 changed C++ files with Clang and the shared warnings; the bench suites again | `1c071875` | Clean; passed |
| [Reviewer](https://claude.ai/code/session_01PNJvEmv1x2WVoa3s7a5TxH) | `1c071875` | *Fix first*: no fault in the game or the verdict; three points on tests and experiment files, repaired up to `0853b015`. Second look: [ready to merge](https://github.com/SMB-M87/Kinetra-Lab/pull/1749#pullrequestreview-6511225761) |
| Local, those repairs: the selection against `1c071875`, clang-tidy, Clang on all changed files, the checks | `0853b015` | 1117 of 1117; clean |
| Local, the merge of #1539: what it touched, in `dev` and `graphics` | `1a2ef356` | 1454 of 1454 and 196 of 196; the checks and clang-tidy clean |
| Local, #1747: `dev-fast`, everything selected against `main` | `abb02194` | One failure, `kinetra_evo_control_observed`: two runs shared a folder. Alone it passes |
| Local, #1747: `graphics`, the same selection; `kinetra_evo_bench_standard` | `abb02194` | 301 of 301; passed |
| Local, #1747: what the last merge touched, and the new snapshot test | `7993437b` | Passed |
| Local, #1747: clang-format, clang-tidy and the repository's checks | `7993437b` | Clean |

## Review notes

Filed, not repaired here: #1590, #1591 and #1626 (enemies in Dotio that stand still), #1664 (an empty route in Demo), and the rest of #1587. Demo's half of #1587 is done; the lesson from Dotio (`dotio_teacher.cpp`) and PASS ENEMIES (`passing.cpp`, off by default) still read an enemy's first waypoint instead of the point it steers to. With smoothed routes as Dotio's default the two can differ at every corner.

### For the next worker

- The geometry train (#1428) conflicts with this one in seven files under `labs/i4sim/tests` and `tools/bench/tests`; whichever lands second takes the other in. Step 9 also needs step 8b of #1428.
- Near an obstacle, `TerrainStreamer::way_clear` in Demo allocates, because it gets a vector from `loaded_near` (#1757). The game did so before this change; pursuit's clear test, off by default, adds calls.
- A gate without `scenarios` pools them, and on a filtered run it does not say which ones its pool lacks. It was so before this change.
- For the writer: the bench pages on running, comparing and tuning do not yet say that a filtered run names what was not judged.
- A new verdict needs unused seeds; #1430 and the step pull requests list the used ones.

Sessions: [manager](https://claude.ai/code/session_01PNJvEmbFLjCrRTtU4oqZAX) · [tester](https://claude.ai/code/session_01PNJvEntHYeBuDtWRc6h3ez) · [reviewer](https://claude.ai/code/session_01PNJvEmv1x2WVoa3s7a5TxH) · [previous manager](https://claude.ai/code/session_01PNJvEoFT2DufgGTW4J3sWm) · [orchestrator](https://claude.ai/code/session_01PNJvEovkQPDGojT4eSYbGW) · [orchestrator at the merge](https://claude.ai/code/session_01PNJvEnaMYGPFRfeQDATsGB)

Effort: 135.1k tokens written (≈ 208 pages) · 38.5M read · $18.00 at 2026-12 prices, 01:17 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmbFLjCrRTtU4oqZAX","role":"manager","written":135103,"read":38530509,"usd":18.0,"model":"opus","at":"2026-12-26T01:17:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
