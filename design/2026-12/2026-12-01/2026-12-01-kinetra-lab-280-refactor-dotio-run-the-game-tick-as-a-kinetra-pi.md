# refactor(dotio): run the game tick as a kinetra::Pipeline with Every<3, Decide>

*Pull request [SMB-M87/Kinetra-Lab#280](https://github.com/SMB-M87/Kinetra-Lab/pull/280), merged 2026-12-01 from `refactor/dotio-pipeline`.*

Step 4 of 4 of Dotio's step onto the base, and the last step of [#236](https://github.com/SMB-M87/Kinetra-Lab/issues/236): `GameTick` on `kinetra::Pipeline` with `Every<3, Decide>`. Based on `refactor/dotio-state-machine`; stack, bottom-up: `refactor/dotio-event-log` → `refactor/dotio-layer-set` → `refactor/dotio-state-machine` → `refactor/dotio-pipeline` (this).

## Problem

`GameTick::run` (`labs/dotio/src/frame/tick.cpp`) was a function of calls in a fixed order, with its own phase counter for the enemies' decision on every third tick. The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline) settled that every lab expresses its tick with `kinetra::Pipeline` ([Kinetra#130](https://github.com/SMB-M87/Kinetra/pull/130)), and Dotio's decision as `Every<3, Decide>`.

Goals:

- One game tick is a `kinetra::Pipeline` whose type lists the systems in today's order; the decision is `kinetra::Every<3, Decide>`, counting as the phase counter did.
- Whether the enemies decided reaches the caller through the context.
- Every recorded result unchanged.

Non-goals: rows in the debug menu to switch systems off, and what follows from them (see *Review notes*: a choice for the user); a time per system on screen; PASSING as a system of its own.

## Decisions

Settled with the user on 2026-11-30 and not asked again: `kinetra::Pipeline` for the order of a tick, the context a type of the lab; `Every<N, System>` keeps the phase, and whether it ran is written to the lab's context; Dotio's decision is `Every<3, Decide>`, no result changes.

Details chosen within that design:

| Decision | Choice | Why |
| --- | --- | --- |
| The context | `TickContext{simulation, input, aim, decided}`, made anew per tick | What `GameTick::run` took as arguments and returned |
| The systems | Ten, one per statement group of the old function, in its order: `MovePlayer`, `StreamWindow`, `ConstrainPlayer`, `ShootBolt`, `Every<3, Decide>`, `MoveEnemies`, `MoveCrates`, `MoveBolts`, `MoveArrows`, `ClampPlayer` | The order is the type; streaming sits between the player's move and its wall collision today, so those are three systems, not one |
| `GameTick` | An alias of the pipeline; `Application` makes the context and counts `decided` | No wrapper class with nothing of its own |
| PASSING | Stays inside `Simulation::update_enemies`, which `MoveEnemies` calls; the setting stays its switch | Suites and the benchmark call `update_enemies` directly, and the design keeps a setting as the switch of its behavior |
| Switches | Every system on; Dotio offers no way to switch one off | See *Review notes* |

```mermaid
flowchart LR
    C["TickContext<br/>simulation, input, aim"] --> P
    subgraph P["GameTick = kinetra::Pipeline"]
        direction LR
        A[MovePlayer] --> B[StreamWindow] --> D[ConstrainPlayer] --> E[ShootBolt] --> F["Every#lt;3, Decide#gt;"] --> G[MoveEnemies] --> H[MoveCrates] --> I[MoveBolts] --> J[MoveArrows] --> K[ClampPlayer]
    end
    F -. "decided = true on ticks 3, 6, …" .-> O["Application: decision_rate"]
```

*Takeaway:* the order of a tick is the pipeline's type, and the decision's count is `Every`'s.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No recorded result changes | Fingerprint, characterization, determinism case; the behavior benchmark's tables against `main` | Targeted |
| The enemies decide in every third tick, the movement runs in every tick, `decided` says so, every system is on | New case `a game tick runs all its systems and the enemies decide in every third one` | Targeted |
| The order | Mutations of the type list against the recorded results | Targeted |
| The application's frame | The existing application, menu, single-tick and UPS cases; inspector traces; graphics cases and five screenshots | Full |
| Cost | Behavior benchmark in Release against `main` | Targeted |

## What and why

`tick.h` holds `TickContext`, the ten systems and `GameTick`, the pipeline over them; `tick.cpp` the systems' bodies, each the statements it had in `GameTick::run`. `Application::advance` makes a context per tick and counts a decision from `decided`. One new case. Dotio's README lists the systems in the frame diagram and in *A frame and its ticks*.

With the three steps below, Dotio is on every mechanism of the base. Part of #236: the issue stays open until the user has decided on the open points in *Review notes*.

## Verification

On `5011c71`, rebased on `main` at `4e6adbc` (Kinetra `1bd5404`), Ubuntu 24.04, GCC 13.3:

- `cmake --build --preset dev`: no warning. Recorded results: 3 of 3 unchanged.
- `ctest --preset dev -R '(^kinetra_dotio)|(^kinetra_capture)|launcher|(^kinetra_verify_impact$)|(^kinetra_math_check)' -E soak`: 121 of 121 passed.
- `ctest --preset graphics -L graphics -R '(kinetra_dotio_graphics|kinetra_smoke:dotio)|(kinetra_capture_smoke)'`: 16 of 16 passed. Five screenshots `cmp` against `docs/media`: byte-identical.
- The same checks on each of the three branches below, at `c55ebb6`, `8208733` and `de920b7`: 116, 118 and 120 of the `dev` tests, 16 of 16 graphics tests and 5 of 5 screenshots each.
- Behavior benchmark, Release without runtime, `--seeds 2 --seconds 120`, `main` at `b910428` against this head before the rebase (`9d71389`), five alternating runs: every statistic of the tables identical (only the timing rows differ); wall time median 4.08 s on `main`, 4.10 s here, runs between 3.97 and 4.23 on `main` and 3.99 and 4.45 here: no cost beyond the noise, for the pipeline and the state machine together.
- Mutations, each restored after:

  | Mutation | Result |
  | --- | --- |
  | `Every<2, Decide>` | does not compile: the case's `static_assert` on the interval |
  | `Decide` does not set `decided` | the new case fails |
  | `Decide` after `MoveEnemies` | the characterization fails |
  | `MoveCrates` before `MoveEnemies` | the characterization fails |
  | `ShootBolt` before `StreamWindow` | the characterization fails |
  | No clamp in `ClampPlayer` | the characterization fails |
  | `MoveArrows` before `MoveBolts` | survives: no case fails |
  | `ConstrainPlayer` before `StreamWindow` | survives: no case fails |

- `check_math.py --base origin/main`: nothing new on every branch (70 current lines; no counted line moved to another file). `check_docs.py`, `clang-format --dry-run --Werror`, `git diff --check`: passed.
- Not run: the soak run (label `soak`, which the impact table leaves out), the Windows build, the two Dotio clips.
- Pending: the pull request's CI on Ubuntu and both Windows entries.

## Review notes

- **Switching a system off: a choice for the user.** The design allows every system to be switched off, as a debug function in the debug menu, with the run saying so in its summary and its `--inspect` trace, and Kinetra#130 leaves the rows to the labs. This step adds no rows: every system is on and nothing in Dotio can reach `disable()`. Adding them changes the debug menu (a new section or ten rows), so `dotio-debug.png`, the debug clip, the capture tool's click script and the launcher's menu test move, which is no longer "every recorded result unchanged" and reaches outside `labs/dotio`. Where the rows go, and what Dotio's summary is (it prints none today), is not settled in the design. Proposed: an issue of its own after this stack.
- **PASSING and the rule "setting off equals system off".** PASSING is no system of its own, so that rule's test does not apply yet. Making it one means splitting `Simulation::update_enemies`, which the suites and the benchmark call.
- **Two orders that no recorded result pins.** Swapping `MoveBolts` with `MoveArrows`, or `StreamWindow` with `ConstrainPlayer`, fails no case: the safety net does not see them, and it is the same suite that guarded the old function (the swap was not tried on `main`). The type list keeps the old function's order; a case for each would need a tick in which an arrow kills the player while a bolt flies, and one in which the window streams while the player touches a wall.
- **The timing hook is not used.** No time per system is shown; `SystemTimes` fits when a view asks for it.
- **Compiler messages**, the program's open point: a system whose `run` does not take `TickContext &` fails at the `TickSystem` constraint in the alias, naming the system; readable in this step.
- No capture changes.

---
_Generated by [Claude Code](https://claude.ai/code)_
