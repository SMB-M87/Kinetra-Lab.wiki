# feat(demo): arrival after the move, so that Demo's convergence check passes at 120 ticks per second (#244)

*Pull request [SMB-M87/Kinetra-Lab#412](https://github.com/SMB-M87/Kinetra-Lab/pull/412), merged 2026-12-04 from `fix/demo-convergence-findings`.*

Follow-up of step 10 of *Optimization 2: the numerical foundation* (#244, #410): the two open findings of Demo's convergence check, Doorway at 60 ticks per second and the formation scripts' legs. The goal was that 120 ticks per second passes the convergence gates. It does now, with a new switch that is off on `main`. Every standard recording is unchanged.

## Problem

#410 left Demo's convergence check (`convergence.json`, every switch on, against 480 ticks per second) *inconclusive* at 120, on legs per minute −0.5 % [−1.1, +0.1], with Swarm at −5.4 % and Fleet at −1.1 %, and *worse* at 60 from Doorway's 36 legs against 42 in every seed.

Goals: find both causes; fix in Demo behind a `NumericsSettings` switch that is off by default; and where something cannot be fixed within Demo, say exactly why. Non-goals: i4sim, Kinetra, Demo's objective.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where an agent arrives | With `NumericsSettings::arrival_after_move` (`{"numerics": {"arrivalAfterMove": true}}`), every awake agent arrives at the end of `StepWorld`, at the state the step left (`Agent::arrive()`, extracted from `advance_navigation()` in a refactor commit) | Today an agent arrives in the next tick's `NavigateAgents`, after the `ShowcaseRunner` has already given its next command. An arrival in the last tick before a command is lost, and the window is one tick wide. Reading the state after every move is D3's phase order |
| Its own switch, not `rulesInSeconds` | Yes | It changes runs at 120 too, while `rulesInSeconds` keeps 120 bit for bit |
| No new pipeline system | The arrival runs inside `StepWorld::run` | A new system would add a SYSTEMS row to the debug menu and change the characterizations |
| Exact relaxation for Demo (S1, `kinetra::Relaxation::exact`) | Tried, not included | 10 seeds: Fleet unchanged (2,021 against 1,996 legs per minute, the same as without it), Swarm at 120 worse (3,475 against 3,263) |
| Doorway at 60 | Not fixed: a model question, described below | The coarse tick changes who reaches the door first. The jam that follows comes from route agents that do not avoid terrain locally, which is the model, not a rule in ticks |

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| The arrival after the move | `world_classes_tests.cpp`: an agent 0.65 units short of its goal at 4 units per second holds after the 1/60 s step's `StepWorld` with the switch, and not without | Targeted |
| The refactor changes nothing | Demo's characterizations, passing and metamorphic suites, and the standard recording | Targeted, Release |
| The bench reads the switch | Adapter faults (`arrivalAfterMove` a boolean); the convergence file carries every switch | Targeted |
| 120 passes the gates | `convergence.json`, full size | Release |
| No recording changes | `standard.json` of i4sim, Dotio and Demo against their recordings | Release |

## What and why

- `labs/demo`: the refactor `Agent::arrive(const Body &)`, then `NumericsSettings::arrival_after_move` and its use in `StepWorld::run`.
- Bench: `arrivalAfterMove` in the variant's `numerics`; `convergence.json` turns it on with `relativeGuards` and `rulesInSeconds`.
- Docs: Demo's README (*Arrival after the move*, the convergence results and the causes, the open point), and the bench README's list of switches.

Part of #244. Does not close it.

## Verification

GCC 13.3, Release, at Lab `1abd519` (Kinetra `4858d9b`).

### The causes, measured

**Formation legs (Fleet, Swarm).** A leg ends by arrival or is cut by the next command 0.25 s later. Instrumented on Fleet, 5 seeds: per tick, the script's command came before the arrival check, so an arrival in the tick before a command was lost. With the arrival after the move, a leg takes 0.1857, 0.1874, 0.1878 and 0.1885 s on average at 60, 120, 240 and 480 ticks per second (counted from the command's tick to the arrival's tick). What remains is semi-implicit Euler's lead of about half a tick under acceleration, which is the stated scheme (D3). In a race against a command, that lead still moves Fleet by +1.2 % at 120.

**Doorway at 60** (`kinetra_bench run labs/demo/experiments/convergence.json --variant tick-60 --scenario doorway --seed 1 --events`):

- The order at the door turns. In every round at 120 and 480 agent 3 passes first (13.71 and 13.61 s in round 2); at 60 it passes last (15.63 s).
- At 60, reciprocal avoidance pushes agent 3 off its route just before the door (at its limit from 11.3 to 11.5 s). It then steers straight at the next waypoint, at a constant (3.9, −0.89) units per second, and runs into the door frame at x = −1.25 at 12.55 s.
- An agent on a route avoids only movers. In `tick.cpp`: "Terrain clearance is handled by the swept route. Local avoidance handles movers without fighting planned static-obstacle corners." So nothing keeps it off the frame once avoidance has moved it off the route.
- It slides along the frame and needs about a second to come free (0.1 to 0.7 units per second from 12.6 to 13.7 s).
- The rounds take 9.4 s against 8.27 s at 120 to 480, whose rounds agree within 0.03 s. Every seed is the same because the seeds only move the authored starts by up to 0.1 units.
- The same happens with every switch off. No rule counts in ticks here. A Demo fix would be a model change: local terrain avoidance for an agent on a route, or a replan when avoidance has pushed it off its route. That is for the user to decide, not a numerics switch.

### `arrivalAfterMove` on against off at 120 ticks per second (standard scenarios, independent seeds 31–60, both with `relativeGuards` and `rulesInSeconds`)

| Tier | Change | Verdict |
| --- | --- | --- |
| 1, deep overlaps and exhausted sweeps | [0, 0] | equivalent |
| 2, contact pair-s (5 %) | +3.7 % [−1.3, +9.0] | inconclusive |
| 3, legs per minute (1 %) | +0.5 % [+0.2, +0.9] (Fleet +2.3 %, Swarm +1.6 %) | equivalent |
| 4, waiting (5 %) | −4.5 % [−13.1, +3.8] | inconclusive |

The verdict is *inconclusive*, decided on tier 2 (exit 3); nothing is worse. The switch is a behavior change: the arrivals that were lost now count.

### Demo's convergence check (`convergence.json`, every switch on, 30 seeds of 60 s against 480; 1,200 runs in 292 s, exit 1)

| Ticks per second | Tier 1 | Contact episodes (gate, 20 %) | Legs per minute (gate, 1 %) | Waiting (reported) | Verdict |
| --- | --- | --- | --- | --- | --- |
| 60 | [0, 0] | −28.4 % [−38.2, −18.3] inconclusive | −1.2 % [−1.9, −0.5] worse | +18.6 % [+7.1, +31.8] | **worse** |
| 120 | [0, 0] | −10.5 % [−19.8, −1.3] equivalent | 0.0 % [−0.6, +0.6] equivalent | +2.5 % [−9.9, +17.3] | **equivalent** |
| 240 | [0, 0] | −2.4 % [−12.9, +7.9] equivalent | +0.1 % [−0.5, +0.8] equivalent | −4.1 % [−14.9, +7.4] | **equivalent** |

In #410, without the switch, 120 was *inconclusive*: legs −0.5 % [−1.1, +0.1], with Swarm −5.4 %. Per scenario at 120: Fleet +1.2 % and Swarm −3.9 % [−7.7, −0.3]; pooled over the nine scenarios with legs, they cancel. The 60 failure comes from Doorway (−14.3 %).

### Checks

- `standard.json` of i4sim, Dotio and Demo against their recordings, Release: *Every run equals the recording* (all three).
- `ctest --preset dev -LE soak -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_metamorphic:|_bench_adapter:|_bench_smoke$|_inspector_trace)'`: 202 of 202 passed.
- The following are clean: `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py`, `clang-format --dry-run`, `tidy_changed.py --base origin/main`, and every changed `.cpp` under Clang with CI's warning flags.
- CI: see the checks of this PR.

## Review notes

- **For the user (via the coordinator): Doorway at 60.** The fix would be a model change: local terrain avoidance for a route agent, or a replan after avoidance pushed it off its route. Both change Demo at 120 too. Not done here.
- Swarm at 120 still differs by −3.9 % [−7.7, −0.3] on its own. It is a dense formation, and its legs race the command like Fleet's. The pooled gate passes, but the margin is not wide: legs [−0.6, +0.6] against 1 %, and episodes [−19.8, −1.3] against 20 %.
- The arrival after the move gives the switch-on runs more legs (+0.5 % at 120), as arrivals that were lost now count. The objective sees it as a behavior change, not a rounding.

https://claude.ai/code/session_01PNJvEp8Xa8v5jQnjsbKAUo

---
_Generated by [Claude Code](https://claude.ai/code)_
