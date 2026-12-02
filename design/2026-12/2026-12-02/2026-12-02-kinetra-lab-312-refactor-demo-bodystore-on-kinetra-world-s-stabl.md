# refactor(demo): BodyStore on kinetra::World's stable handles with swap-remove (recording change)

*Pull request [SMB-M87/Kinetra-Lab#312](https://github.com/SMB-M87/Kinetra-Lab/pull/312), merged 2026-12-02 from `refactor/demo-stable-handles`.*

## What and why

Refs #237. Demo's first replacement after its split (#239): Demo's `BodyStore` on [`kinetra::World`'s stable handles with swap-remove](https://github.com/SMB-M87/Kinetra/pull/141) (SMB-M87/Kinetra#141, [contract](https://github.com/SMB-M87/Kinetra/blob/main/docs/engine/math-physics.md#bodies-in-a-world-indices-and-handles)), in place of the rebuild. Until now the world could not remove a body, so every stream that changed a chunk, a mover or an agent cleared the world and added every mover and every terrain body again, movers first; eviction compacted the movers and handed a remap to every holder of a body id. Now a body keeps its `kinetra::BodyHandle` for its whole life, eviction removes each evicted mover, terrain streaming removes what left and inserts what entered, and nobody remaps. **A deliberate recording change** (three scene-characterization lines), in a commit of its own, under the user's standing approval for #237.

- **`refactor(demo): authored scenarios add their agents after arranging the bodies`** (`80ec8ee`). An agent then joins a mover that exists, which a handle needs. Nothing recorded changes (163/163 Demo cases at that commit).
- **`refactor(demo): BodyStore on kinetra::World's stable handles with swap-remove`** (`bbe5521`). The change itself, by Kinetra#141's *Lab's adoption*:
  - `BodyStore` names bodies by handle: the movers' handles in **mover order** (the order they were added, which eviction keeps for the others), the player's handle, `add_mover`, `evict` (one `World::remove` per evicted mover, in mover order), `insert_terrain`/`remove_terrain`, `arrange`. `keep_only`, `remove` with its remap, `load_terrain` and the mover-first layout go.
  - `TerrainStreamer` keeps each loaded body's handle, keyed by its chunk and its index there; `load` keeps the handle of a body it loads again, removes the ones that left the resident area and appends the new ones (`place`). Its `loaded()` order, index and navigation are as before.
  - `Agent::body()` is a handle; `body_id()`/`remap_body()` go. `Population::evict` drops the agents whose body is gone, without a remap. `Selection` stays by home (it is also the inspector's CLI selector).
  - The tick numbers the movers by mover index (snapshot, avoidance ids, `PassingAdapter`'s coordinator), as it numbered them by body id; `SteeringRecord`, `TickSnapshots`, `AidTrails`, `Application` (`presented_pose`, `trail`, `camera_target`), the renderer and the capture tool look bodies up by handle, and `SteerPlayer` steers the player by its handle. The renderer draws movers in mover order, then terrain in loaded order, as before.
  - Nothing recorded changes in this commit: the 23 scene lines and the 4 crowd lines pass, with the scene characterization reading the world as *movers in mover order, then terrain in loaded order*, which is what the rebuild made the world's order.
- **`test(demo): the scene characterization pins the world's own order (recording change)`** (`53a32f8`). The fingerprint hashes the world in the world's own order again, which physics visits; three Terrain lines change their hash (below).
- **`docs(demo): bodies by handle and the world's two orders in Demo's README`** (`8755ced`). Glossary (*Body handle*, mover index), the structure diagram, streaming's steps with a diagram of one swap-remove, *Handles name bodies* and *Two orders* in place of *Mover-first layout* and *Renumbering*, pitfalls, tables, an open point; `docs/architecture.md` no longer says streaming renumbers Demo's bodies. `///` contracts were updated with the code (`BodyStore`, `TerrainStreamer`, `Agent`, `Population`, `Simulation`, `SteeringRecord`, `TickSnapshots`, `AidTrails`, `PassingAdapter`, `TickSnapshot`, `Application`).
- `origin/main` (#307, #308, #310) is merged in (`ba923d3`); it brings i4sim's broad phase and Kinetra 9ba28c4, whose range only adds functions (`clear_box_move`, `box_body`, `swept_path_overlaps`) that Demo does not call.

```mermaid
flowchart LR
    subgraph Before["World before: index, body"]
        direction LR
        W0["0: mover a"] --- W1["1: mover b"] --- W2["2: mover c"] --- W3["3: terrain t"]
    end
    subgraph After["After evict(b)"]
        direction LR
        V0["0: mover a"] --- V1["1: terrain t"] --- V2["2: mover c"]
    end
    Before -- "swap-remove" --> After
```

*Takeaway:* `a`, `c` and `t` keep their handles and the movers keep their order (`movers()` is `a, c`); only the world's order changes, and with it the order physics visits. The rebuild made it `a, c, t`.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the tick numbers the movers | **Mover index**: the place in `BodyStore::movers()`, the order the movers were added in, kept by eviction | It is exactly the old body id of every mover (the rebuild kept movers first, compacted in order), so the snapshot, avoidance ids (which order the constraints), passing's plans and the record follow the same numbers as before, and only physics sees the new order. World indices would have made avoidance and passing depend on swap-remove too, a second recording change without a reason |
| Evicted movers' order in the store | Kept for the others (an order-keeping erase of the handle list, O(movers) per eviction) | Mover indices stay the old body ids; the passing plans end at an eviction as before. The world itself swap-removes |
| Order of the world's calls in a stream | Evict (mover order), spawn (append), then the terrain: removals in old loaded order, insertions in new loaded order | Deterministic from the calls; on the first stream it gives movers, new agents, terrain, the rebuild's order, so a run that streams once keeps its bits |
| Terrain identity | A chunk body is (chunk coordinate, index in the chunk) | A seed and a coordinate determine a chunk, so the body is the same while the chunk stays; both lists are in that order, so one merge pass finds the bodies that stay |
| `arrange()` | Clears the world (Kinetra's `clear`), inserts the movers, then the obstacles; each agent takes the new mover at its old body's mover index (`Agent::rebind`) | Its contract (agents on the mover at their index) stays, and the world's order is movers then obstacles, so every authored line keeps its bits. `rebind` is only for `arrange`, which replaces every body |
| An agent's random sequence | From the mover index its body had when added (a constructor argument) | That is the old body id; a slot or world index would have changed every agent's wander |
| Spawn distance check | Against the movers only | When spawns happened the rebuilt world held only movers; now it also holds terrain, whose distance never counted (terrain counts by overlap) |
| `SteeringRecord::forget()` on streaming | **Kept** | By handle the record of the bodies that stay would still be right, but keeping it changes the frames the FORCES/AIDS layers draw after a stream and the characterization: a second recording change, so an open point in the README |
| Drawing order | Movers in mover order, then terrain in loaded order | Not the world's order, so overlapping bodies stack as before whatever streaming did; every capture stays byte-identical |
| The characterization's world hash | Pins the world's own order (commit 3), after commit 2 showed every line equal in the old order | Physics visits that order and its results can depend on it (below); a later change in the order of the calls should show |

Nothing in Kinetra changed.

## Recording change

Deliberate, as #237 plans it: only the order in which the world holds its bodies changes, and with it what physics computes where a step's contacts depend on that order.

**The characterization lines.** Three of 23 scene lines change their `state=` hash only; every count is unchanged. The 4 crowd lines are unchanged. *First differing frame* is the first frame whose fingerprint differs from the base's; *canonical* is the same fingerprint with the world read as movers in mover order and then terrain in loaded order (commit 2's reading).

| Line | `state=` before | `state=` after | First differing frame | Canonical | Why |
| --- | --- | --- | --- | --- | --- |
| Terrain under legacy steering | `e81b24384c64436c` | `ec52ffd642cab6a4` | 550 | equal, all 2400 frames | A chunk's 36 new agents are appended behind the loaded terrain; the load then removes the 37 terrain bodies that left the resident area by swap-remove and appends the 38 that entered. The rebuild gave movers, then terrain |
| Terrain with passing | `41ff61aba4c1cf2a` | `d499bce5be52d236` | 682 | equal, all 2400 frames | 60 new agents appended; 23 terrain bodies removed, 24 appended |
| the player's route through streamed Terrain with teleports | `8fa28f666250064f` | `2381437b5911d90f` | 126 | equal, all 2400 frames | A ghost-camera teleport moves the resident area: 9 terrain bodies leave by swap-remove, 13 are appended |

The other 20 lines (the authored scenarios, legacy and passing variants, the Maze route) never remove a body: their world, every index and every result stay, as Kinetra#141 promises without removal.

**A wider sweep.** A harness (in the worker's scratchpad, not committed) hashes after every frame the canonical state (every mover and terrain body in canonical order, every agent with its route, the player's route, selection, passing plans and events, recorded forces and aids, camera; bodies named by mover index) and the world in its own order, on the base `e3d3a9e` and on the head, Release. Runs: the ten authored scenarios × {steering, route wander} × {default, legacy + forces + aids, passing + forces + aids} with commands every 300 frames; Terrain × seeds {42, 7, 2026, 123, 456} × {40, 240} agents × {steering, route wander} × {idle, east then north, a square loop, the loop under legacy steering with forces and aids, the loop with passing}, commands every 300 frames; 2400 frames each, **160 runs, 384,000 frames**.

| Runs | Result |
| --- | --- |
| 60 authored | No removal ever; world order and canonical state **byte-identical** in all 144,000 frames |
| 20 idle Terrain | No reorder (first load only); **byte-identical** |
| 69 streaming Terrain | The world's order differs from frames 538–689 on; the canonical state stays **byte-identical** in every frame |
| 11 streaming Terrain (9 *east then north*, 2 *loop with passing*) | Canonical state differs from frames 1768–2382 on, 2,458 frames in all (1.0% of the Terrain frames); end counts of agents and bodies equal |

**Proof that the order is the only cause.** A probe build of the head whose `StepWorld` steps a fresh `World` holding the movers in mover order and then the terrain in loaded order (the rebuild's order) and copies the bodies back equals the base **in every frame of the 11 diverging runs** (26,400 frames), while the head differs. Example, *east then north*, seed 42, 40 agents, route wander, frame 2221: agent 142 touches a terrain body (world index 527 in the base, after every mover; 369 in the head, before the agent at 554) while it meets agent 150 within the tick. The base resolves the agents' pair first, the head the terrain contact; agent 142's velocity comes out as (−0.215537, 0.126046) in the base against (−0.215128, 0.126788) units/s in the head (agent 150's differs likewise), and the runs part from there.

**Game effect** in the 11 diverging runs, base → head (sums over 2400 frames; overlap sampled every 20 frames): avoidance-limited agent-ticks within ±1% (e.g. 144,363 → 143,466; 176,511 → 178,136), mean speed of awake agents within ±0.4% (3.6416 → 3.6296 at worst), swept-event budget never exhausted, deepest mover overlap ≤ 0.003 units in both (the crowd invariant allows 0.01), travelling agent-ticks equal or within 0.07%. Nothing a player would notice; which agent ends where after a three-body contact differs.

**Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes), Release, base and head: `diff -r` finds **no difference** (5005 files, 4978 PNG frames). `docs/media` is not re-rendered.

**Performance** (Release, this machine, three runs each, median; a Simulation driven as `Application` drives it, the player walking east then north for 2400 frames, seed 42). The rebuild's cost goes:

| | 48 agents base | 48 agents head | 240 agents base | 240 agents head |
| --- | --- | --- | --- | --- |
| Time in the world's mutations (the rebuild, or evict/insert/remove), whole run | 1.81 ms | 0.12 ms | 2.64 ms | 0.13 ms |
| `stream()` total, 29 streams that changed something | 264 ms | 265 ms | 327 ms | 323 ms |
| median changed stream | 6.52 ms | 6.50 ms | 6.45 ms | 6.42 ms |
| `update()` total, 2400 ticks | 974 ms | 1014 ms | 5053 ms | 4949 ms |

The world part of a changed stream falls from about 62–91 µs to about 4 µs, but a changed stream is dominated by the navigation rebuild (about 6.5 ms), so `stream()` as a whole does not move beyond noise; the ticks are within the 5% noise `docs/performance.md` reports. The mutation time was measured with timers around exactly those calls in uninstrumented copies of both trees.

## Verification

Ubuntu 24.04, GCC 13. Level: Full (Demo, `tools/capture`, the Kinetra pointer from the merge).

On the head (`ba923d3`, after merging `origin/main`; Kinetra 9ba28c4):

- `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): passed, **no warnings**. `ctest --test-dir build-dev -LE soak -j4`: **560/560 passed**. (`ctest --preset dev -LE soak` does not drop the soak label here, so the label filter runs on the build directory.)
- Soak: `cmake --build --preset release && ctest --test-dir build-release -L soak -j4`: **15/15 passed** (Demo's five crowd cases, Dotio's behavior soak, i4sim's contact cases).
- `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- Per commit before the merge: after `80ec8ee` `ctest -R '^kinetra_demo'` 163/163; after `bbe5521` the Demo and capture cases 201/201, all 23 scene lines and 4 crowd lines unchanged; after `53a32f8` the scene characterization 23/23 with the three new lines (3/23 failed on the old lines, as expected).
- `clang-format` 23.1.5 `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines. `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places. `git diff --check origin/main HEAD`: clean.
- The harness, the probe, the timing copies and the capture diff above (Release, scratchpad, not committed).

## Review notes

- **Read the commits one by one.** `bbe5521` changes no recorded line: the scene characterization reads the world there in the rebuild's order; `53a32f8` is the only commit that changes a recording, and only by hashing the world's own order.
- **Why so few lines change.** Kinetra's step is order-dependent only where contacts of one step interact (equal-time events, a body in several overlaps in one correction pass); Demo's avoidance keeps contacts rare, so most reordered runs keep their bits. The three lines change because they hash the order itself.
- **Mover index vs. world index.** Everything Demo computes per mover is numbered by mover index, which equals the old body id at every moment; only `World::step` sees the world's order. Code that mixes the two would be a bug; only `Simulation::teleport` (a collision test over every body) and `TickSnapshots` (poses with their handles) still walk the world by index, where its order does not matter.
- **`Agent::rebind`** looks like the old `remap_body`, but only `Simulation::arrange` calls it, which replaces every body (Kinetra's `clear` gives every body a new handle).
- **`PassingAdapter::cancel`** finds a mover index in the movers of the last passing step, by a linear search (a user command, not per tick); a mover that was not in the last step is in no plan.
- **`SteeringRecord`** is indexed by handle slot (as many slots as the world ever held bodies at once) with the full handle checked, so a stale handle reads nothing.
- Not run here: the Windows builds (CI covers Ubuntu and Windows GCC/Clang).

---
_Generated by [Claude Code](https://claude.ai/code)_
