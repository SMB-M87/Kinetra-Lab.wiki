# refactor(demo): Agent's activity as one state on kinetra::StateMachine; drop the replan time outside a trip

*Pull request [SMB-M87/Kinetra-Lab#300](https://github.com/SMB-M87/Kinetra-Lab/pull/300), merged 2026-12-02 from `refactor/demo-agent-state`.*

## What and why

Refs #239. The second slice of step 4 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [follow-up round](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#follow-up-round-after-dotios-split-merged)): `Agent` kept what it does in five flags (`active_`, `wandering_`, `holding_`, `holds_on_arrival_`, `steers_without_route_`) plus two timers that belong to one activity each. The design makes it one state on `kinetra::StateMachine`, a closed set as a `std::variant` of state types, as Dotio's `EnemyState` (#279). And #291 kept a replan time outside a trip (`idle_replan_in_`) only because the characterization recorded it; this pull request drops it, **with a deliberate recording change in one commit of its own**. #299 merged while this was being finished; `origin/main` is merged in (its tree equals this branch's base, so the merge changes nothing) and this pull request targets `main`.

- **`test(demo): pin an agent's activity across sleep, holds and commands`** (`e0f383a`). Four cases in `terrain_tests.cpp`, written against the old `Agent` and passing on it: a failed wander leg is tried again after the replan interval, or at the next tick when invalidated, observed through the route (not the reported time); commanded travel keeps its time left through sleep, and a dormant wanderer told to hold holds at once; a hold set during travel holds on arrival and after every later command; `steers_without_route()` records the last active tick (it lags a command or a hold until the next one and clears on sleep).
- **`refactor(demo): Agent's activity as one state on kinetra::StateMachine`** (`2b35172`). Replace Type Code with State. Nothing recorded changes.

  | State | Data of one visit | Was |
  | --- | --- | --- |
  | `Wandering` | `leg_left`: seconds until the next wander leg (a new visit starts at 0) | `wandering_ && !holding_`, `wander_remaining_` |
  | `Travelling` | `time_left` (20 s on entry), `hold_after` | `!wandering_`, `command_remaining_`, `holds_on_arrival_` |
  | `Holding` | — | `holding_` (and `holds_on_arrival_`) |

  `holds_on_arrival_` folds in because once set it can only be read in `Holding` or in `Travelling` that ends in a hold: `hold_on_arrival()` moves a wanderer to `Holding` at once and marks travel `hold_after`; travel commanded to a holding agent carries `hold_after`. `wandering()` and `holding()` keep their meaning (`!is<Travelling>()`, `is<Holding>()`); the state types are private.
- **`refactor(demo): an agent reports no replan time outside a trip (recording change)`** (`fe49ad4`). `Agent::replan_in()` becomes `std::optional<float>`: the trip's replan time while it follows one, nothing otherwise. `idle_replan_in_` goes, `leave_trip()` loses its time parameter. The one place behavior read the idle time, the retry of a wander leg that could not be chosen, waits on `Wandering::leg_left`, which already held the same value; `invalidate_route()` sets it to 0 for a wanderer without a trip, as it set the idle time. The characterization hashes the optional (presence word, then value) and its 22 lines with agents are re-recorded; tests that checked a replan time outside a trip now expect none, and the #291 case that pinned the reported wait of a failed leg gives way to the behavioral case of the first commit. Demo's README sentence that said the idle time was kept is corrected in the same commit.
- **`docs(demo): Agent's activity as a state machine in Demo's README and contracts`** (`f785e47`). The lifecycle diagram shows `Wandering`, `Travelling` and `Holding` with `hold_on_arrival()` and a new command during travel, and says what each state holds and why sleep and the steering report are no state; glossary *Activity*; the structure diagram `Agent *-- StateMachine` and `Agent *-- RouteFollower`; the file table and the takeaway; *Changing this module* gains *A new agent activity*; the terrain suite counts 34. `///` contracts: the class, `replan_in`, `retarget` (travel commanded to a holding agent ends in a hold again), `update_visibility`, `advance_navigation`, and each state type.

```mermaid
stateDiagram-v2
    [*] --> Wandering
    Wandering --> Travelling : retarget()
    Travelling --> Travelling : retarget() (20 s again)
    Travelling --> Wandering : arrival or 20 active s
    Travelling --> Holding : travel ends, hold_after
    Wandering --> Holding : hold_on_arrival()
    Holding --> Travelling : retarget() (hold_after)
```

*Takeaway:* what an agent does is one of three states; whether it is awake and what its last tick steered stay beside the machine.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Enum or variant | `kinetra::StateMachine<Wandering, Travelling, Holding>` of state types | The design: "a closed set is always a `std::variant`, also where its alternatives carry no data", and "`Agent`'s five flags one state on `kinetra::StateMachine`". Two states carry the data of one visit (`time_left`/`hold_after`, `leg_left`), which a fresh visit starts afresh, as the machine intends |
| Whether the agent is awake (`active_`) | **Stays a flag beside the machine** | It is orthogonal to the activity: a dormant agent keeps travelling's time left, a hold, or wander, and goes on with it on waking; `hold_on_arrival()` applies while dormant. In the machine it would need a `Dormant` state that nests the activity it interrupted, a second variant of the same set. The tick sets it from the view every tick |
| The steering report (`steers_without_route_`) | **Stays a record of the last active tick** beside the machine | Its contract is "whether the last active tick wandered by steering": after `retarget()` or `hold_on_arrival()` it keeps that tick's answer until the next active tick. As data of `Wandering` it would read false at once after a command, which a paused frame records: a mutation that clears it in `retarget()` changes **810 frames** of the per-frame sweep (all in the paused-clicks script). That is a recording change outside this slice's one; a later pull request can make it the activity's if wanted |
| Hooks | None | No state has a rule on entry or exit; a change of state happens where the flags changed before, in the same order |
| Where the states live | Private nested types of `Agent`, the machine `activity_{Wandering{}}` | No caller needs them: `wandering()`, `holding()` and `active()` stay the public reading, so the inspector, passing, the showcase and the renderer do not change. Nested types with default member initializers are not default-constructible inside their class, hence the explicit initial state |
| What `replan_in()` reports outside a trip | `std::optional<float>`, empty | Kinetra's `RouteFollower::replan_in()` is "meaningless while the follower follows nothing"; an empty optional says so instead of a number. Callers were the fingerprint and tests only |
| The failed leg's retry | `Wandering::leg_left`, already set to the replan interval with the idle time and counting down with it | No new state; invalidation sets it to 0 for a wanderer without a trip, as the idle time was. Pinned by the first commit's behavioral case, on the old code and the new |

Nothing in Kinetra changed.

## Recording change

Deliberate, as #239 and #291's *Decisions* planned it: only the replan time an agent reports **outside a trip** changes; every other recorded value is unchanged.

**The 23 characterization lines.** 22 change their `state=` hash only; every count in every line (agents, bodies, renumbered, waypoints, limited, formed, ended, plans, walked, teleports, selected, locked, forces, aids) is unchanged. Gravity, without agents, keeps its line. `kinetra_demo_crowd_characterization` does not record the replan time and is unchanged (4/4).

The fingerprint now adds a presence word before each agent's replan time, so the hash changes from the first frame in which any agent follows a trip ("first differing frame"). "First value frame" is the first frame where a head hash that adds `replan_in().value_or(0)` in the old format differs from the base: the first frame where an agent outside a trip reported a time other than 0.

| Line | `state=` before | `state=` after | First differing frame | First value frame | Why |
| --- | --- | --- | --- | --- | --- |
| Maze | `c3606d749cd0a90b` | `9d385681986f913f` | 0 | 1363 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Doorway | `6260f5378324f3d0` | `b8c3091f7cd092cf` | 0 | 680 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Corridor | `74bad2c2973ba0db` | `3fcbfbfea31a9bd2` | 0 | 1116 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Crossing | `4bb818844f47e112` | `a03921c64006fffa` | 0 | 635 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Circle | `de047a568bf24cc1` | `ad05db3a2f722b2d` | 0 | 904 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Bottleneck | `d82d479f63fd6500` | `32d4e6da9556804e` | 0 | 822 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Chaos | `386871fd13396d7a` | `2c8f0518a9ddee97` | 0 | 100 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Fleet | `d70909a5e749adf9` | `5177485c9c4db033` | 0 | 0 | Fleet's and Swarm's agents start holding (`hold_on_arrival`, then −dt a tick); the value goes from frame 0 |
| Swarm | `83065cf616e79194` | `bfa2c47e3e2b750e` | 0 | 0 | Fleet's and Swarm's agents start holding (`hold_on_arrival`, then −dt a tick); the value goes from frame 0 |
| Terrain under legacy steering | `bc7d9004ce659794` | `e81b24384c64436c` | 240 | — | Only the presence word: every agent outside a trip steered and reported exactly 0, which hashes like *none*; the first trip starts at the first command |
| Maze under legacy steering | `f480183bccc5b67a` | `a352495df2da5f5b` | 0 | 1483 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Doorway under legacy steering | `3ab866df81ddcf28` | `147e77c07fa80a9c` | 0 | 714 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Crossing under legacy steering | `d855ffa2291bde13` | `7b1bc691c1296c5c` | 0 | 643 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Chaos under legacy steering | `82f8e7c74bc2c127` | `81b5d506495d1459` | 0 | 112 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Fleet under legacy steering | `77f676fe43cf6253` | `a66abe0ee3b02379` | 0 | 0 | Fleet's and Swarm's agents start holding (`hold_on_arrival`, then −dt a tick); the value goes from frame 0 |
| Corridor with passing | `2684a858e944e818` | `df71f3958e7cd3a9` | 0 | 1118 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Doorway with passing | `da16539089fd5edc` | `5629017761dd1574` | 0 | 667 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Circle with passing | `80c193a023964020` | `edbeb93e6993e593` | 0 | 700 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| Terrain with passing | `480027749c0a879b` | `41ff61aba4c1cf2a` | 6 | — | Only the presence word: every agent outside a trip steered and reported exactly 0, which hashes like *none*; the first trip starts at the first command |
| Corridor with passing under legacy steering | `ad536e23d3818c5c` | `55f50a05fe04e793` | 0 | 1174 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |
| the player's route through streamed Terrain with teleports | `5422cef96c50fd86` | `8fa28f666250064f` | 1600 | — | Only the presence word: every agent outside a trip steered and reported exactly 0, which hashes like *none*; the first trip starts at the first command |
| the player's route through the Maze with a teleport | `19186ca27ee8cfdd` | `f1239ba692a50206` | 0 | 1363 | Presence word from the first trip; the value from the first agent that stops at a hold (it reported the trip's leftover time, counting on) |

Example (Doorway, frame 680): agent 5 arrives at its stop and holds. Before: `replan_in() = 0.350001574` (the trip's leftover time, then `0.341668248` at frame 681, counting on while it holds); after: none. Agents 0–4, on their trips, report `0.350001574` before and after.

**Proof that only the reported replan time changed.** A harness built from the characterization's own fingerprint (`add_world`, `add_population`, `add_passing`, `add_showcase`, `add_recorded`, plus the camera, `last_action`, `ticks_run` and the camera target) writes, after every frame, the hash of that frame's state twice: in full, and **without the replan time**. Runs: both wander modes × seeds {42, 7, 2026} × the eleven scenarios × six scripts (idle as the characterization runs it; idle with the wander mode switched every 500 frames; legacy steering with forces and aids; PASSING under reciprocal and under legacy steering; and a paused-clicks script: pause, a CLICK SETS GOAL, single steps, a selection commanded away and cleared, all while paused, so a command that no tick follows is recorded), 2400 frames each; with seeds {42, 9} also the legacy Terrain script, Terrain passing, the Terrain player route and the Maze route. **412 runs, 988,800 frames**, Release.

| Comparison | Result |
| --- | --- |
| Base `2372ea8` vs. after `e0f383a` (tests) and after `2b35172` (refactor), full hash | **byte-identical** (sha256 `f7978a45be3503a0…` for all three) |
| Base vs. head, hash **without** the replan time | **byte-identical**, all 988,800 frames |
| Base vs. head, full hash | 862,817 frames differ in 364 runs; unchanged: the 36 Gravity runs and 12 steering-only Terrain runs (no trip, every reported time exactly 0) |
| Base vs. head, replan time as `value_or(0)` | 357,525 frames in 330 runs: where an agent outside a trip reported a time other than 0 |
| Mutation: clear `steers_without_route_` in `retarget()` | 810 frames differ, all in paused-clicks: the sweep sees the record of the last tick |

**Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes) from a clean worktree at the base `2372ea8` and from the head: `diff -r` finds **no difference** (5005 files, 4978 PNG frames). Nothing draws the replan time.

The harness is in the worker session's scratchpad and is not committed.

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged. Level: Full (`python3 tools/verify/verify_impact.py --base origin/refactor/demo-showcase-variant`: Demo rows).

- After the code commits, `release` preset: `cmake --build --preset release --target kinetra_demo_tests kinetra_demo_terrain_tests kinetra_demo_characterization_tests kinetra_demo_crowd_characterization_tests kinetra_demo_passing_tests` and `ctest --preset release -R '^kinetra_demo(:|_terrain|_characterization|_passing|_crowd_characterization)' -j4`: after the tests commit, on the old code, `ctest --preset release -R '^kinetra_demo_terrain:'` **35/35**; after the refactor **149/149**; **148/148** after the recording change (one case replaced, lines re-recorded; 22/23 failed before re-recording, as expected).
- On the head (`f785e47`; the merge of `main` changes no file): `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): passed, **no warnings**; `ctest --preset dev -LE soak -j4`: **566/566 passed**. `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/refactor/demo-showcase-variant`: 0 places. `git diff --check`: clean. `git grep` for `idle_replan_in_`, `wandering_`, `holding_`, `holds_on_arrival_`, `command_remaining_`, `wander_remaining_`: nothing left in Demo.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- **Read the commits one by one.** `2b35172` keeps `advance_navigation`'s control flow and only maps the predicates (`wandering_` → `wandering()`, `holding_` → `holding()`, `!wandering_` → `get_if<Travelling>()`); `fe49ad4` is the only commit that changes a recording.
- **`wander_remaining_` counted down in every active tick, also while travelling or holding.** Its value there was never read: travel's end set it to 0 and a hold never returns to wander. As `Wandering::leg_left` it exists only while wandering, and a new visit starts at 0, which is what `end_travel()` set. The float operations in `Wandering` are the same, in the same order.
- **A change of state during `advance_navigation`.** `end_travel()` may replace the `Travelling` the code holds a pointer to; the code does not touch that pointer afterwards, and no change happens inside a `visit`.
- **Why the retry can move to `leg_left`.** Outside a trip in `Wandering`, the idle time and `wander_remaining_` were always equal: a failed leg set both to 2, steering wander both to 0, and both counted down by the same `dt`; only invalidation set the idle time alone, which `invalidate_route()` now does for `leg_left`. The hash without the replan time over 988,800 frames confirms it.
- **The fingerprint's presence word.** In the old hash a float `+0` and in the new one an empty optional both add the word 0, so frames in which every agent outside a trip reported exactly 0 and none followed a trip hash the same; that is why the steering-only Terrain runs and the first frames of the Terrain lines keep their hash. In the new recording an empty optional and a trip with time 0 differ.
- **Two flags remain** (`active_`, `steers_without_route_`); see *Decisions*. If the reviewer wants either in the machine, the steering report is a recording change of its own (810 paused frames in the sweep).

### Remaining slices of step 4

1. **`DebugPanel`** and 2. **`Application`**, as the [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo) lists them; their cut is decided in their own pull requests. Then #237's Demo replacements.

---
_Generated by [Claude Code](https://claude.ai/code)_
