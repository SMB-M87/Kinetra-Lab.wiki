# refactor(dotio): hold an enemy's AI state in kinetra::StateMachine

*Pull request [SMB-M87/Kinetra-Lab#279](https://github.com/SMB-M87/Kinetra-Lab/pull/279), merged 2026-12-01 from `refactor/dotio-state-machine`.*

Step 3 of 4 of Dotio's step onto the base ([#236](https://github.com/SMB-M87/Kinetra-Lab/issues/236)): `EnemyState` as a variant on `kinetra::StateMachine`, with Recover's memory. Based on `refactor/dotio-layer-set`; stack, bottom-up: `refactor/dotio-event-log` → `refactor/dotio-layer-set` → `refactor/dotio-state-machine` (this) → `refactor/dotio-pipeline`.

## Problem

An enemy's AI state was an enum with a table and two `switch`es (`labs/dotio/src/ai/state.cpp`, `execute()` and `decide()`). The data of one visit, the cycles of a pursuit, was a field of `Enemy` reset by hand on each change (`reset_pursuit()` in two decisions and in `Enemy::reset()`), and the memory of a failed shelter search, which must survive a visit, was another field of `Enemy` (`failed_shelter`). The [follow-up round](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#follow-up-round-after-dotios-split-merged) of the refactor program settled that a closed set of states is a `std::variant` of state types on `kinetra::StateMachine` ([Kinetra#133](https://github.com/SMB-M87/Kinetra/pull/133)).

Goals:

- The five states are types in a `kinetra::StateMachine`; a state's movement and decision are its member functions.
- Data of one visit lives in its state type and starts afresh on entry; Recover's failed search is its `Memory` and outlives a visit, as today.
- Every recorded result unchanged; the suites keep their cases.

Non-goals: hooks on entry or exit (no state has a rule for them today); any change to a decision; Demo's `Agent` and i4sim's movers (their lanes).

## Decisions

Settled with the user on 2026-11-30 and not asked again: always a `std::variant` of state types, also for `EnemyState`; data of one visit moves into its state type; a state may declare a `Memory`, and only Recover has one, `failed_shelter`; `kinetra::StateMachine<States...>`; in Dotio's step onto the base.

Details chosen within that design:

| Decision | Choice | Why |
| --- | --- | --- |
| The state types | `Wander`, `Attack`, `Pursue`, `Recover`, `Kamikaze` in `dotio/ai/state.h`, each with `static constexpr traits` (label, color, force), `execute(enemy, delta) const` and `decide(enemy)`; `EnemyStates` is the machine over them | The table's rows and the switch's cases become members of the type they belong to |
| Data of one visit | `Pursue::cycles_used`, with `exhausted(settings)`; `Enemy::pursuit_cycles_used_`, `count_pursuit_cycle()`, `pursuit_exhausted()` and `reset_pursuit()` go | Every entry into pursue reset the count (`decide_attack`, `decide_recover`, `Enemy::reset()`), so a fresh `Pursue` per visit is the same run |
| "The reload" | Nothing moved | The design names it beside `pursuit_cycles_used` as data of one visit, but the bow's count and cooldown (`Weapon`) outlive a change of state today: an attacker's cooldown runs on in pursuit. Moving either into a state changes results. See *Review notes* |
| Recover's memory | `Recover::Memory{failed_shelter}`; the machine keeps it while the enemy is in another state | As settled. `Enemy::failed_shelter` goes |
| A change of state | `Enemy::enter<Next>()`, which calls `change<Next>(*this)`; a decision calls it and returns | The machine keeps the deciding state alive until its visit returns; `Recover::decide` writes its memory before it enters Kamikaze, as Kinetra#133 asks |
| Reading the state | `Enemy::is<State>()`, `state_traits()`, and `states()` for the machine itself | `state() == EnemyState::x` and `traits(state)` had these two uses; `states()` is for the suites' helpers and the memory |
| Hooks | None | Where a decision clears the route before a change it does so for some changes and not others; a hook would change a result |
| The suites | `AiState` is an enum of the helper header again, mapped by `state_of` and `enter`; new helpers `pursuit_cycles`, `count_pursuit_cycles`, `pursuit_exhausted`, `failed_shelter` | `dotio/testing/worlds.h` is the one place that reads or sets a state, so no case changed its meaning |

```mermaid
sequenceDiagram
    participant E as Enemy::tick
    participant M as EnemyStates
    participant R as Recover (current)
    participant K as Kamikaze
    E->>M: visit(decide)
    M->>R: decide(enemy)
    R->>R: memory.failed_shelter = search
    R->>E: enemy.enter#lt;Kamikaze#gt;()
    E->>M: change#lt;Kamikaze#gt;(enemy)
    M->>M: Recover's memory kept, Kamikaze current
    R-->>M: decide returns
    M->>M: Recover destroyed
```

*Takeaway:* a decision changes the state from inside its own visit; what Recover remembers is with the machine before the state object goes.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No recorded result changes | Fingerprint (which mixes every enemy's state), characterization, determinism case | Targeted |
| Every transition | The existing transition, shelter, combat and passing cases, through the helpers | Targeted |
| Recover's memory outlives a visit to another state and a spawn; a pursuit starts at zero, also when a decision enters it | New case `a failed shelter search outlives a visit to another state and a pursuit starts anew` | Targeted |
| A pursuit counts a cycle per cooldown and gives up after the difficulty's cycles, through real decisions | New case `a pursuer without sight counts a cycle per cooldown and gives up after the difficulty's cycles` | Targeted |
| A change during a visit is safe | The whole logic suite under ASan and UBSan | Targeted |
| Labels, colors and the inspector | Graphics cases, inspector traces, five screenshots byte for byte | Full |
| Cost | Behavior benchmark in Release against `main` | Targeted |

## What and why

`state.h` holds the five state types and `EnemyStates`; `state.cpp` their member functions, the bodies unchanged but for `enter<Next>()`, `cycles_used` and `memory`. `Enemy` holds the machine. `passing.cpp`, `projectiles.cpp`, `inspector.cpp`, the presentation and the capture tool (`dotio_player.cpp`, one line; its tests, one line) ask `is<State>()`. Two new cases. Dotio's README describes the machine, the visit data and the memory, with its class diagram.

Part of #236.

## Verification

On `de920b7`, rebased on `main` at `4e6adbc` (Kinetra `1bd5404`), Ubuntu 24.04, GCC 13.3:

- `cmake --build --preset dev`: no warning. Recorded results: 3 of 3 unchanged.
- `ctest --preset dev -R '(^kinetra_dotio)|(^kinetra_capture)|launcher|(^kinetra_verify_impact$)|(^kinetra_math_check)' -E soak`: 120 of 120 passed.
- `cmake --build --preset asan --target kinetra_dotio_tests && ./build-asan/kinetra_dotio_tests` (before the rebase, same sources): 67 of 67 cases, 1,027,578 assertions, no report.
- `ctest --preset graphics -L graphics -R '(kinetra_dotio_graphics|kinetra_smoke:dotio)|(kinetra_capture_smoke)'`: 16 of 16 passed. Five screenshots `cmp` against `docs/media`: byte-identical.
- Mutations, each restored after:

  | Mutation | Result |
  | --- | --- |
  | Recover's memory cleared on every change of state | the new memory case fails; the fingerprint and the characterization pass (see *Review notes*) |
  | `++cycles_used` removed | the new pursuit case fails; before it existed, no case failed |
  | The count kept across visits (a static counter) | 5 cases fail, the fingerprint and the characterization among them |
  | `exhausted` one cycle late | the new pursuit case fails |

- `check_math.py --base origin/main`: nothing new; `state.cpp` and `enemy.cpp` keep their counted lines in place. `check_docs.py`, `clang-format --dry-run --Werror`, `git diff --check`: passed.
- Stale names: `git grep 'EnemyState\b\|set_state\|enemy_states\|pursuit_cycles_used\|Enemy::failed_shelter'` outside `external/`: no hit.
- Pending: the pull request's CI.

## Review notes

- **"The reload" as data of one visit: for the user.** The design's row says "data that holds for one visit (`pursuit_cycles_used`, the reload) moves into its state type". The pursuit's count moved. For the reload there is nothing that holds for one visit: arrows fired and the cooldown belong to the bow and carry over between states, so they stayed in `Weapon`. If a per-visit reload was meant as new behavior, it changes recorded results and is a replacement, not part of this step.
- **Recover's memory does not move the recorded runs.** The design chose the memory over "starting Recover empty, which changes the fingerprint". Clearing it on every change leaves both recorded values as they are: a repeated search with the same inputs fails again. The memory is kept as settled, since it saves the search (about 8 ms when cornered), and the new case pins it.
- **A gap closed.** No case reached the count of pursuit cycles inside the decision; the suites only counted through the helper. The second new case does.
- **Outside `labs/dotio`.** `tools/capture/src/dotio_player.cpp` and its test each read or set the state in one line and follow.
- **Size and cost.** An `Enemy` grows by the machine's list and memory; 666 pool slots. Benchmark, see the top of the stack: no cost beyond the noise.
- No capture changes.

---
_Generated by [Claude Code](https://claude.ai/code)_
