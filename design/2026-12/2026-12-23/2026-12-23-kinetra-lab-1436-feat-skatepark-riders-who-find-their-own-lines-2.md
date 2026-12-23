# feat(skatepark): riders who find their own lines (#262, L7)

*Pull request [SMB-M87/Kinetra-Lab#1436](https://github.com/SMB-M87/Kinetra-Lab/pull/1436), merged 2026-12-23 from `ext/262-riders`.*

## Problem

The Skatepark lab has a park and one rider: the player. Step L7 of the plan (#1295) adds others. They use the same controls as the player and have no other power, they work on any valid park (an empty one and one from the builder too), and they do not hit each other or stand about.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a rider avoids falls and collisions | It rehearses its next plan in the headless ride, books the path in Kinetra's `ReservationTable`, and only then rides it. Every plan ends in a stop with room around it. | A plan that falls, touches the grass around the park or crosses another rider's path is dropped before anyone sees it. If no new plan comes in time, the old one still ends safely. |
| What a rider may do | Only `RideControls`. The ride that is shown is the rehearsed one, tick for tick. | A test steps a plain `Rider` with the same controls and finds the same state. |
| Where the lines come from | `Lines` measures the level ground of any park and draws lines over each piece of each part from four sides, with a level run-up. | Nothing is tied to the reference park. |
| Which line | The one ridden least, by this rider and by all, with a penalty for lines that keep failing. | Every kind of part gets its turn, and a line nobody can ride is left alone. |
| `avoidance.h` | Not used | It steers a disc that can move in any direction. A board turns in a circle of 2 to 4 m. |
| `graph.h` | Not used for waiting; routes come from `WeightedGrid` | Nobody waits for a fixed resource, so there is no wait-for graph. |
| Kinetra | No change | The reservation table, the grid and the clusters do all of it. |
| A rider who is stuck | After about 2.5 s without a way out it may restart at its own start, as a player can | It keeps everybody moving. |
| How much the riders think | A fixed budget per tick for all riders together, counted in priced steps and not in time. The first plans are made while the park loads. | The same seed gives the same ride on every machine. |
| Trees and houses | Left out of the scene the riders rehearse in | A rehearsal stops at the grass, so no rider reaches them, and they cost 13 µs of every step. Rides stayed the same, seed for seed. |
| Which floors get riders | The one with the most room to start always, any other from 100 m² up; one rider per 40 m² of level ground | A small floor gives a rider no way to turn and leave. So of several equal small floors only one gets riders. |
| Building | The riders start again when the player rides on in a changed park | Their plans belong to the old park. |
| The frame budget | #1436 lands over it, as a known limit of WATCH that stays open: WATCH opens with 4 riders, and 8 stay one choice away. No test and no limit is loosened. | Per frame, web in Node on a shared 2.1 GHz machine: 4 riders take 0.93 to 0.97 ms on average, inside the 1 ms, but one tick that repeats takes 5.05 to 7.6 ms, over the 5 ms limit. 8 riders take 1.09 to 1.20 ms, over the 1 ms. The rest is #1619 (the slow ticks) and #1572 (the number of riders by frame time), both `later`. |
| The ten-minute runs | Labelled `soak`, not `slow` or `long` | The sanitizer job leaves out only `soak`; `slow` and `long` do run there, and it is close to its limit (#1383). `ci-slow` runs them on `main`. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| 8 riders, 10 minutes, no collision, no fall, nobody within one metre for more than 5 s, every kind of part used | `kinetra_skatepark_riders:Eight riders ride…` | soak |
| The same seed gives the same run | A short run in the normal suite, two minutes in the soak suite | unit, soak |
| Other parks: random parts, places and turns; a bare floor; only terrain; only a bowl | `kinetra_skatepark_riders:Riders ride parks nobody drew…` and `…one bare part…` | soak |
| No park, or one too small to ride | No riders, and `step` still works | unit |
| No other power than the controls | A plain `Rider` with the given controls ends in the same state | unit |
| Riders on the map, and still in a pause | `kinetra_skatepark_graphics:The other riders…` | graphics |

## What and why

Part of #262, step L7.

Up to 16 other riders in the park, off unless asked for. To try: `kinetra_skatepark --riders 8`, then **C** for the whole park. The other riders are blue, you are orange.

To look at:

1. Do they look like riders with a plan, or do they wander?
2. Do they pass each other at a natural distance?
3. How often do they stand still, and does it bother you?

They do not see the player yet, so they can ride through you.

## Verification

Risk level: Full (`verify_impact.py`: presentation, `main.cpp` and CMake)

Run on b3f5e3c6, unless a line names another commit. The head 70a0e15c adds only the merge of the train's tip 52ea3849 and has the same content. It holds the board engine (Kinetra 58122c9a, #1556) and #1558. On this engine the riders ride differently than on the one before it.

- `ctest --preset dev-fast` for Skatepark, the menu, the launcher, the control and record suites and `kinetra_verify_impact`: 1135 of 1135 pass.
- `kinetra_skatepark_riders_tests` in release, three at a time on 4 cores: 7 of 7 pass.

| Soak test | Result | Time |
| --- | --- | --- |
| Ten minutes with 8 riders, every kind of part | passes | 52 s |
| Random parks | passes | 43 s |
| Eight riders between twelve parts nobody drew | passes | 31 s |
| Two minutes twice, the same ride | passes | 24 s |
| Sixteen riders | passes | 15 s |
| Small floors | passes | 11 s |
| Bare parts | passes | 8 s |

- **The frame time is over the plan's budgets.** 8 riders are over the 1 ms per frame. 4 riders are inside it on average, but one of their ticks takes more than 5 ms. A frame at 60 per second holds two ticks. **Measured by the manager** on a local merge of 49fa3487 and 1092ff75 (Kinetra 58122c9a), before the join with #1558: reference park, simulation only, seeds 1 to 4 of 2 minutes, 4 runs, on a shared 4-core 2.1 GHz machine. The web build ran in Node 22, not in a browser or on a phone.

| Build | Riders | Average ms per frame | Slowest tick that repeats, ms (seed, tick) | Ticks over 1 ms |
| --- | --- | --- | --- | --- |
| Web in Node | 8 | 1.09 to 1.20 | 6.5 to 7.4 (1, 5329) | 6.1 to 8.6% |
| Web in Node | 4 | 0.93 to 0.97 | 5.05 to 7.6 (3, 4084) | 5.3 to 6.1% |
| Native | 8 | 1.15 to 1.27 | 6.8 to 7.5 (1, 5329) | 6.9 to 9.7% |
| Native | 4 | 0.98 to 1.04 | none; (3, 4084) took 4.7 to 6.2 | 5.7 to 7.1% |

  The riders' soak suite there: 7 of 7, 0 falls, longest stay 3.99 s. One native run in the worker's container on 70a0e15c, 8 riders, gave 1.33 to 1.36 ms per frame on average; single frames took up to 18 ms, not checked for repeating. What is left: #1619 (the slow ticks), #1572 (WATCH chooses the number of riders by the frame time) and #1575 (fit the step prices to this engine).
- **Before the board engine** the time was about twice as much. 8 riders on the reference park, simulation only, one plain run of two minutes per seed on b41e04c9, both builds in the same container (4 cores). The web build ran in Node 22, **not in Chromium**. A frame at 60 per second holds two ticks; both units come from the same run. Average / worst, in ms:

| Seed | Web, per tick | Web, per frame | Native, per tick | Native, per frame |
| --- | --- | --- | --- | --- |
| 1 | 0.97 / 3.55 | 1.95 / 6.55 | 0.99 / 4.99 | 1.97 / 6.93 |
| 2 | 1.08 / 4.20 | 2.15 / 7.17 | 1.08 / 4.43 | 2.16 / 8.15 |
| 3 | 0.95 / 3.93 | 1.91 / 5.97 | 1.02 / 5.76 | 2.03 / 8.72 |
| 4 | 1.11 / 5.87 | 2.21 / 9.79 | 1.14 / 7.76 | 2.29 / 12.78 |

  The repairs in `lines.cpp` after the review change the rides but not the time: old and new code one after the other on Kinetra 06ac6e58, twice, gave 1.23 and 1.24, and 1.24 and 1.26 ms per tick. This container is slower now than when the table was made: 49fa3487 gives 2.31 to 2.53 ms per frame, native.
  The worst tick differs from run to run: an earlier run gave 6.4 ms in the web build and 7.7 ms native. Nearly all of the time is thinking; riding is a replay of about 0.002 ms. How to measure again is under *For the next worker*.
- Where the worst tick came from on that engine ([measured by the tester](https://github.com/SMB-M87/Kinetra-Lab/pull/1436#issuecomment-7982609950)): single steps of the ride that cost up to 371 µs instead of about 44, for example nearly still on a bank. Not several riders at once, and not failed rehearsals.
The next five points were measured before the board engine, on 49fa3487 or the commit they name.

- Making the riders of the reference park, native: 3 ms when nobody asked for any (it was 43 ms), 248 ms for 8, 467 ms for 16. It happens at the start and after each change of the park.
- **Every valid park:** 4497 random valid parks of up to 6 of the builder's parts load and ride half a second without a crash; 1343 of them have room for riders.
- 154 runs of one or two minutes (80 random parks, 64 small floors, 7 double floors, 3 with 16 riders): no fall, nobody closer than 0.9 m. Eight seeds of ten minutes on the reference park, on b41e04c9: no fall, the longest stay 3.7 to 4.1 s; not repeated after the last repair.
- **Known limits (#1526)**, outside the seeds of the tests: 5 of 16 ten-minute seeds miss the down rail (2 of 16 missed a part before the last repair; the down rail is ridden 29 times in all, 31 before); 1 of 80 random parks has a stay over 5 s (seed 205, 7.3 s); one of 7 double floors has one of 6.3 s. A floor of 40 by 3 m has a stay of 6.2 s on 1 of 21 seeds, and with 16 riders 9 of 48 ride no part in two minutes, both measured before the last repair.
- With `riders.cpp` of 29e8d906 on Kinetra 06ac6e58, 7 of 16 seeds miss a kind of part and 9 of 80 random parks go over 5 s, up to 9.0 s. The repairs since then cost about 0.1 ms per tick.
On b3f5e3c6 again:

- 38 of 38 Skatepark graphics and smoke tests pass. clang-format, tidy on the changed files, `check_math`, `check_logic_io`, `check_docs`, `check_copies` and `check_comments` are clean, but for one line that clang-format wants to break: `cards.h:436`, which came with #1558 and is not changed here.
- Emscripten 7.0.3, the version CI uses: the whole `web` preset compiles. The page itself was not opened in a browser.
- All 68 Skatepark sources with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror`, with gcc and as a syntax check with mingw-w64: clean.

## Review notes

- "Nobody stands still for more than 5 s" does not hold in crowded parks: #1526.
- A part counts as ridden once the rider is over it, not when the plan is made. For the ground and the terrain the test only checks that a rider crossed their box.
- The feel of the ride is not touched: `feel.h`, `rider.h` and `first-ride.run` are unchanged.
- Found on the way: a rider placed on a slope stands frozen (#1434, repaired in the train).

### For the next worker

- `thinks`, `thinks_when_held_up`, `thinks_at_most` and `thinks_for_each` in `riders.cpp` are the budget per tick. A smaller budget gives longer stays.
- To measure the time per tick and per frame again, build the `headless` and `web` presets in release, save the program below as `bench.cpp`, link it to both and run it in both. Use plain runs, not the fastest of several.

<details><summary>bench.cpp and its commands</summary>

```cpp
#include "skatepark/park.h"
#include "skatepark/riders.h"
#include <algorithm>
#include <chrono>
#include <cstdio>
#include <vector>
int main() {
    using clock = std::chrono::steady_clock;
    const auto show = [](const char *unit, const std::vector<double> &ms) {
        double sum = 0;
        for (const double each : ms)
            sum += each;
        std::printf("  per %s: average %.2f worst %.2f ms\n", unit, sum / static_cast<double>(ms.size()),
                    *std::max_element(ms.begin(), ms.end()));
    };
    for (int seed = 1; seed < 5; ++seed) {
        skatepark::Riders riders(skatepark::reference_park(), 8, seed);
        std::vector<double> ticks(14400), frames;
        for (auto &tick : ticks) {
            const auto from = clock::now();
            riders.step();
            tick = std::chrono::duration<double, std::milli>(clock::now() - from).count();
        }
        for (std::size_t i = 0; i < ticks.size(); i += 2)
            frames.push_back(ticks[i] + ticks[i + 1]);
        std::printf("seed %d, fingerprint %llx\n", seed, static_cast<unsigned long long>(riders.fingerprint()));
        show("tick", ticks);
        show("frame of two ticks", frames);
    }
}
```

```bash
I="-Ilabs/skatepark/include -Iexternal/Kinetra/include -Ilabs/shared/include"
g++ -std=c++20 -O3 -DNDEBUG $I bench.cpp build-headless/labs/skatepark/libkinetra_skatepark_logic.a "$(find build-headless -name libkinetra_simulation.a)" -o bench && ./bench
em++ -std=gnu++20 -O3 -DNDEBUG -fexceptions -sALLOW_MEMORY_GROWTH=1 -sSTACK_SIZE=5MB $I bench.cpp build-web/labs/skatepark/libkinetra_skatepark_logic.a build-web/kinetra-core/libkinetra_simulation.a -o bench.js && node bench.js
```

</details>

- `price` in `riders.cpp` says what a step costs, fitted to Kinetra 06ac6e58; fitting it to the board engine is #1575: a place that is slower than its price shows up as a peak in the frame time.
- A rider needs two or three rehearsals per plan. If that gets worse, print why rehearsals fail before tuning: here it was one route in the wrong frame.
- To make riders see the player, reserve the player's place in every rider's `others` table each tick.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGJsyhTE14vHrRzndj) · [tester](https://claude.ai/code/session_01X7aQDCzLvhtTAjEBocpueP) · [manager](https://claude.ai/code/session_01X7aQDE5chVXWKTEMU9zgMZ)

Effort: 427.9k tokens written (≈ 658 pages) · 98.3M read · $42.04 at 2026-12 prices, 12:19 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGJsyhTE14vHrRzndj","role":"worker","written":427913,"read":98329995,"usd":42.04,"model":"opus","at":"2026-12-23T12:19:53Z"} -->

https://claude.ai/code/session_01X7aQDGJsyhTE14vHrRzndj

---
_Generated by [Claude Code](https://claude.ai/code)_
