# refactor(demo): Showcase's three scripts in a std::variant, with the legs they share

*Pull request [SMB-M87/Kinetra-Lab#299](https://github.com/SMB-M87/Kinetra-Lab/pull/299), merged 2026-12-02 from `refactor/demo-showcase-variant`.*

## What and why

Refs #239. The first slice of step 4 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes)): `Showcase` held three scripts behind `enum Kind` with two `switch`es and one per-agent `State` that mixed all three. The design splits it into `ShuttleScript`, `RoamScript` and `FollowScript` in a `std::variant`, by the program's rule that a closed set is always a variant. **No recorded result changes and no capture changes.** `Showcase`'s public API does not change, so no caller changes.

- **`refactor(demo): keep the showcase's per-agent hold and release in ShowcaseLegs`** (`c702c5c`). Extract Class: what every kind shares moves into `demo::ShowcaseLegs` (`world/showcase_legs.h`): per agent the seconds held since its last command and whether a command of the user owns it, and the agents the current update commanded. `begin(dt, agents)` is the old first loop of `update` (a holding agent is the script's again and has held `dt` longer; any other has held for none); `send(index, agent, goal)` is the common part of the old `send` (skip a dormant agent, record it, reset its time, then `retarget(goal())`); `release(index)`.
- **`refactor(demo): Showcase's three scripts as ShuttleScript, RoamScript and FollowScript in a std::variant`** (`05101b8`). Replace Type Code with State: each kind is a value type in `world/showcase_scripts.h` with only its own state, its validation (the old factory checks, same order and messages) and `update(dt, agents, legs)`:

  | Script | Its state | Was |
  | --- | --- | --- |
  | `ShuttleScript` | stops per agent, the index of each agent's stop, `Turn`, pause, group time held, turns so far | `State::stops`/`stop`, `turn_`, `pause_`, `group_held_`, `turns_` |
  | `RoamScript` | number of agents, area, pause, `std::mt19937` | `area_`, `pause_`, `random_` (and `agents_` of empty `State`s) |
  | `FollowScript` | lures, slots, rotate, distance travelled per lure, time until the next command | `lures_`, `slots_`, `rotate_`, `travelled_`, `until_command_` |

  `Showcase` holds `std::variant<ShuttleScript, RoamScript, FollowScript>` beside its `ShowcaseLegs`; `update` validates, calls `legs_.begin` and `std::visit`s the script; `stop`, `lure_position` and `slot_target` ask `std::get_if` for the script that has them. `Turn`, `Lure` and `Slot` move with the scripts (`showcase.h` includes `showcase_scripts.h`, so every include still works). The three allowlisted `wrap` lines of the follow script move with it: `tools/math_check/allowlist.txt` now names `showcase_scripts.cpp` for them (same rule, same count, as the [math check's README](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/math_check/README.md) allows for a class split).
- **`test(demo): ShowcaseLegs and each showcase script on their own`** (`9e67326`). Five cases in `showcase_tests.cpp` without a simulation around them: the legs (time held, a held agent given back, a dormant agent skipped without asking for its goal, range checks); a shuttle turning its owned agents together without a released one, and an agent alone after the pause; a roam drawing its points from its seed, a copy drawing the same points; a follow moving its lures and sending its owned agents every quarter second; `Showcase` answering `stop()`, `lure_position()` and `slot_target()` only for the script that has them.
- **`docs(demo): Showcase's scripts and legs in Demo's README`** (`7fda1ea`). *Showcases* names the three classes and the legs; the structure diagram adds `ShowcaseRunner *-- Showcase`, `Showcase *-- ShowcaseLegs` and the three scripts; the file table gains `showcase_scripts.h` and `showcase_legs.h`; the takeaway leaves `Agent`, `DebugPanel` and `Application` for step 4; *Changing this module* gains *A new showcase script*; the tests table counts 18 showcase cases. `///` contracts on every new class and member; `Showcase`'s class contract names the variant and the legs, and `lure_position`/`slot_target` say they throw `std::out_of_range` in a script without lures or slots (as before, through the empty vectors).
- `main` (with #298) is merged in (`2372ea8`); its tree equals this branch's base `9e0f675`, so the merge changed nothing.

```mermaid
classDiagram
    ShowcaseRunner *-- "0..1" Showcase : script
    Showcase *-- ShowcaseLegs : held, released, commanded
    Showcase *-- ShuttleScript : one of
    Showcase *-- RoamScript : one of
    Showcase *-- FollowScript : one of
    ShuttleScript ..> ShowcaseLegs : send()
    RoamScript ..> ShowcaseLegs : send()
    FollowScript ..> ShowcaseLegs : send()
```

## Decisions

The design names the three scripts and the variant; each smaller choice below is the option closest to it.

| Decision | Choice | Why |
| --- | --- | --- |
| What the three scripts share | A class of its own, `ShowcaseLegs`, beside the variant in `Showcase` | Time held, release and the commanded list are the same in all three and are touched by `begin` before any script runs; one copy per script would triplicate them, and the start of a leg (skip a dormant agent, record, reset, retarget) is the one place a script may command an agent |
| How a script starts a leg | `ShowcaseLegs::send(index, agent, goal)` with a callable that yields the goal, called only for an awake agent | Keeps the old order exactly: the shuttle advances its stop index and the roam draws its two points only when the agent is awake, x before y, so the random sequence and the stops stay bitwise the same |
| `Showcase`'s public API | Unchanged: the factories, `agent_count`, `stop`, `lure_position`, `slot_target`, `update`, `release` | Callers (`scenarios.cpp`, `ShowcaseRunner`, the characterization, the tests) need no change; the variant and the legs stay private. Scripts are public types, so they can be tested on their own |
| Where the scripts live | `world/showcase_scripts.h`/`.cpp`, with `Turn`, `Lure` and `Slot`; `ShowcaseLegs` in `world/showcase_legs.h`/`.cpp` | One class per header as in step 3's parts, except the three scripts, which form one closed set and read best side by side |
| The shuttle that turns alone | Shares `send_rested` with the roam (an internal helper in the `.cpp`) | It was a `[[fallthrough]]` into the roam's case; the helper names that sharing without a switch |
| A visitor helper (`overloaded`) | None: `update` is one generic lambda, the queries use `std::get_if` | Every script has the same `update` signature; the queries exist for one alternative each, so `get_if` says it directly |
| How long agents have held at the start | A parameter of `Showcase`'s private constructor, set by each factory (pause, pause, 0) | As before: a shuttle's and a roam's first update sends every agent at once, a follow's sends at its first command |

Nothing in Kinetra changed.

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**, `scene_characterization_tests.cpp` untouched. `kinetra_demo_crowd_characterization`: **4/4 passed**, untouched.
- **Per-frame hashes.** A harness built from the characterization's own fingerprint (`add_world`, `add_population`, `add_passing`, `add_showcase` with every stop, slot and lure, `add_recorded`, plus the camera, `last_action`, `ticks_run` and the camera target), written after every frame. Both wander modes × seeds {42, 7, 2026} × the ten authored scenarios × five scripts (idle default, legacy steering with forces and aids, PASSING under reciprocal and under legacy steering, and clicks that select an agent and command it away twice, clear the selection and CLICK SETS GOAL, so every script is released and takes its agents back), 2400 frames each; with seeds {42, 9} also the legacy Terrain script, Terrain passing, the Terrain player route and the Maze route. Release, base `9e0f675` against the branch after **every** refactor commit and on the head: **758,400 per-frame hashes, byte-identical** (sha256 `a170cf2f8d54e392…` for all). A mutation (`follow_interval` 0.25 → 0.26) changes the sweep from line 84,066 on, so the sweep sees a script change. The harness is in the worker session's scratchpad and is not committed.
- **Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes) from a clean worktree at the base `9e0f675` and from the head: `diff -r` finds **no difference** (5005 files, 4978 PNG frames).

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged. Level: Full (`python3 tools/verify/verify_impact.py --base origin/refactor/demo-simulation-rename`: Demo, build and math rows).

- After each refactor commit, `release` preset: `cmake --build --preset release --target kinetra_demo_tests kinetra_demo_characterization_tests kinetra_demo_crowd_characterization_tests kinetra_demo_terrain_tests kinetra_demo_passing_tests` and `ctest --preset release -R '^kinetra_demo(:|_terrain|_characterization|_passing|_crowd_characterization)' -j4`: **140/140 passed** both times (145 after the test commit); the hash sweep identical after each.
- On the head: `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): passed, **no warnings**; `ctest --preset dev -LE soak -j4`: **563/563 passed**. `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines (the follow script's three `wrap` lines moved with their line). `kinetra_math_check` (the tool's own tests, which compare the tree with the allowlist): passed.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/refactor/demo-simulation-rename`: 0 places. `git diff --check`: clean.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang. No mutation run beyond the sweep's own check: no logic changed.

## Review notes

- **Read the commits one by one.** `c702c5c` moves three fields and the common half of `send` into `ShowcaseLegs`, with the `switch`es still in place; `05101b8` replaces `Kind` and the `switch`es with the variant, each `case` becoming its script's `update` or goal callable with the same expressions; `9e67326` is tests, `7fda1ea` docs.
- **Order of the random draws.** The roam's goal is `{uniform_between(x), uniform_between(y)}`, a braced list, evaluated left to right as `retarget({…})` was; it runs only inside `ShowcaseLegs::send` after the dormant check, as before.
- **Validation order.** The scripts' constructors check exactly what the factories checked, in the same order (pause first), with the same messages; nothing is observable before the check, since the object does not exist yet.
- **`stop(index)` on a roam or follow script** still throws `std::out_of_range` beyond `agent_count()` and returns none otherwise; `lure_position`/`slot_target` still throw `std::out_of_range` without lures or slots, now with their own message instead of `vector::at`'s. No caller relies on the message.
- **`FollowScript::update`** returns early while `until_command_ > 0`; the old code sent when `until_command_ <= 0`. `dt` is validated finite, so the two are the same.

### Remaining slices of step 4, in order

1. **`Agent`.** Its five activity flags as one state on `kinetra::StateMachine`; the replan time it reports outside a trip is dropped, with a deliberate recording change (as #239 says).
2. **`DebugPanel`** and 3. **`Application`**, as the [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo) lists them for step 4; their cut is decided in their own pull requests.

---
_Generated by [Claude Code](https://claude.ai/code)_
