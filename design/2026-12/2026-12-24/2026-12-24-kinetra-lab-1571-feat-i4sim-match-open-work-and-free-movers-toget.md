# feat(i4sim): match open work and free movers together, behind a choice

*Pull request [SMB-M87/Kinetra-Lab#1571](https://github.com/SMB-M87/Kinetra-Lab/pull/1571), merged 2026-12-24 from `feat/246-assignment`.*

## What and why

Part of #246: step 4 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1428). The base is the train `integration/optimisation-geometry-planning` at 8ed99288, which holds step 3 (#1563, merged).

Today each open product takes the nearest free mover at the moment it opens. That is a choice per product: two products can each send a mover past the other's. `planning.assignment` gets a second value:

| Value | What it does |
| --- | --- |
| `nearest` (default) | As before |
| `together` | When a product opens or a mover frees, all open products and all movers that have not left their place are matched at least total travel, with Kinetra's `assignment.h`. A matched mover can be matched again until it leaves its place |

It is a named choice, not a switch, because #484 adds a third value, `bidding`, on top of this step.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What a pair costs | The length of the way the mover would drive now | The straight distance is wrong around stations |
| A matched mover that cannot depart now | It keeps its product. Its pair costs the length of the way through the movers that stand in between, plus one mover extent | The station of a second product in the queue is normally taken, so no mover can depart for it. Without this rule the product would lose its mover at the next match |
| A mover that parks enclosed | Its pair costs one mover extent more, as with `nearest` | Other movers have to make way before it can leave |
| How the costs are found | They start at the straight distance, a lower bound; only chosen pairs get a planned way, then the matching runs again until every chosen pair is planned | The same optimum. Planning every pair made `8640x4800` take over 10 minutes for 12 runs |
| When a mover can still be matched again | While its destination is still its parking place | Counting a mover on its way to a holding place too cost 5 % products per empty km on `8640x4800`: movers turned back |
| Which products go without when movers are scarce | Rushed first, then the oldest, each product that can still get a mover of its own; among those served, the travel is least | As with `nearest`, no order waits for ever because newer ones are closer; a product that no free mover reaches keeps nobody idle |
| When it runs | When a product or a mover is new in the pool, in the tick after a rush, and every 0.15 s while both a product and a free mover are left over | A rush changes who goes first, and a way can open while nothing else changes |
| Ties | By cost, then by the definition's id, never by index; within one producer the nearest mover goes to the first in the queue | The order of a list may not decide |
| A goal that a standing mover covers | `grid_route` says at once that there is no departure | Two thirds of the asked pairs end like this; the instructions `together` adds went from +23.3 % to +6.5 % with no outcome changed |
| A change of the floor during a run (#1613) | Every product keeps its mover and its station; the list of who was matched last is not carried over, so the next tick matches again on the new floor | A new wall can make the way longer or close it. With the old list, a product whose waiting mover is walled in is never served |
| A trip that such a change breaks | The mover keeps the product and the station and gets another holding place. With `waitForGraph` a mover that was making way goes home and can be matched again there; without it, it goes on to its bay, as on `main` | Such a mover had not left its place for the product yet |
| Snapshot | One more value in the `planning` line, and the matched products and movers only with `together`, under step 3's heading `i4sim-state 8` | With `nearest` the state is that of step 3. A state whose lists of matched products or movers are not in ascending order is refused |

## Figures

`planning-assignment.json`: every traffic policy under the guarantee with step 3's two switches, one choice apart, five floors, 30 seeds, 600 s after 60 s of warm-up, 300 runs ([Bench run 51438596836](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51438596836)). It ran on e3a7b50e, which is f5e273ba plus one empty commit, with Kinetra 58122c9a. Contacts are 0 in every run.

`together` against `nearest`, with 95 % intervals:

| Floor | Products per hour | Empty travel per product | Waiting per goal-hour | Ticks per second |
| --- | --- | --- | --- | --- |
| `test-environment` | +2.6 % [+1.9, +3.2] | -6.8 % [-8.1, -5.4] | -14.2 % [-19.0, -9.0] | +0.5 % [-0.8, +2.3] |
| `1680x960+` | +1.9 % [+1.4, +2.3] | -6.6 % [-7.6, -5.6] | -5.7 % [-14.5, +4.8] | -1.8 % [-2.4, -1.3] |
| `3840x2400` | +3.3 % [+2.8, +3.7] | -12.0 % [-13.6, -10.4] | +3.0 % [-2.9, +9.4] | -1.0 % [-1.9, +0.1] |
| `4320x2400` | -0.4 % [-1.4, +0.7] | -2.7 % [-4.3, -1.2] | +0.7 % [-2.8, +4.3] | -1.0 % [-2.1, +0.2] |
| `8640x4800` | +6.8 % [+6.3, +7.2] | -1.4 % [-1.9, -0.8] | +5.6 % [+3.5, +7.9] | -6.3 % [-9.5, -1.6] |

**The figures also hold for 9d680e83,** although they were measured on f5e273ba. The later commits change what a rush does and which snapshots are refused, and no run of this experiment rushes a product or reads a snapshot. A rush comes only from a scenario in the floor's file, and none of the five floors has one. Checked with `together` on the five floors, seeds 1 and 2, before and after the change: the 10 runs are equal in every column but the time and the speed.

**The bench's verdict on `together` is *worse*,** because its two absolute gates, on standstill and on cycles, are missed; `nearest` misses both limits too. The two gates of this step pass: products per empty kilometer *better* (+7.5 % [+6.8, +8.2]), products per hour *not worse* (+2.8 % [+2.5, +3.1]), both the mean over the floors' runs. On `4320x2400` there is no gain in products per hour.

**What it costs.** On `8640x4800` movers wait 5.6 % more per hour with a goal, and the simulation runs 6.3 % fewer ticks per second.

**The gates it does not pass**, both from #246 and both for every run:

| Limit | `nearest` | `together` |
| --- | --- | --- |
| Standstill at most 10 s | missed in 2 of 150 runs: `4320x2400` seeds 12 (10.1 s) and 23 (11.4 s) | missed in 5 of 150 runs: `4320x2400` seeds 6 (13.1 s) and 28 (14.5 s), `8640x4800` seeds 8 (13.2 s), 12 (10.6 s) and 29 (10.3 s) |
| Cycle at most 1 s | missed in 2 of 150 runs: `8640x4800` seeds 6 (1.165 s) and 29 (1.275 s) | missed in 2 of 150 runs: `4320x2400` seed 2 (1.005 s) and `8640x4800` seed 23 (1.01 s) |

`together` misses the standstill limit in more runs than `nearest`; 150 runs are too few to say whether 5 against 2 is chance. The five standstills are not traced. The bench measures a long seal in two of those runs, `8640x4800` seeds 8 (13.5 s) and 29 (10.4 s); in the other three the longest seal is at most 1.1 s. Neither limit is this step's goal, but the switch-over needs both.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/optimisation-geometry-planning`: rows of more than one area).

The local run, on 9d680e83 with Kinetra 58122c9a, against the train at 8ed99288:

- `cmake --build --preset dev` for the table's i4sim and bench targets: no warnings. `ctest --preset dev` over them, with `slow`, `long` and `soak`: 1083 of 1083. `kinetra_lab_scene_file`, `kinetra_quick_budget` and `kinetra_verify_impact`: 21 of 21.
- The i4sim targets with the `graphics` preset: no warnings; `ctest --preset graphics -R '^kinetra_i4sim|smoke:i4sim'`: 1096 of 1096.
- `kinetra_bench run labs/i4sim/experiments/standard.json --events --recorded labs/i4sim/experiments/standard.recording.csv` (400 runs): "Every run equals the recording".
- `tidy_changed.py --base origin/integration/optimisation-geometry-planning`: 15 runs clean.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, clang-format 23.1.5 and a `clang++` syntax check of the changed files: clean.
- The fix round, five new tests and one that now runs with both choices. A rush gives a waiting mover to the rushed product in the next tick, does nothing with `nearest`, and a snapshot taken right after it goes on as the run does; a rush of a product that is being processed changes no pair; a mover that waits for its turn keeps its product; a product that loses its mover does not keep its old departure wait; a mover that parks enclosed counts one mover length farther; a snapshot whose matched lists are not ascending is refused. Each was seen to fail without the code it protects, except the second, which guards against harm. No test holds the size of the extra mover extent for a mover that cannot depart, only that it keeps its product.

On earlier commits of this pull request:

- On f5e273ba: with `nearest` nothing changes: `planning-graph.json`, `policies` and `both`, seeds 1, 2 and 7 on the five floors, 30 runs, equal to step 3's own Bench runs in every column but the time and the speed.
- A change of the floor, four new tests: a wall that makes a waiting mover's way longer or closes it, a wall on the holding place a mover drives to, a station that stops while another is added (each with a snapshot that goes on as the run does), and random edits on and off the wait-for graph. Carrying the matching over fails the first; sending the broken trip home fails the second; dropping the product at the change fails all three small ones. The fourth was not tried against a mutation.
- Not committed, on 28c69264, before step 3's last repair: random edits with `together` on every shipped floor, 612 runs with 9732 changes. No product was lost or served twice. Two runs tripped the check of the order of events, see *Review notes*.
- Not committed, on 28c69264: 131 runs with `together` in which movers in a yield got another goal (266 times, 19 of them in a second yield), and 402 such changes on a small floor made for it (276 in a second yield): no state of the old goal is kept, and every snapshot goes on as its run. On f5e273ba the small floor and six of the runs gave the same answer.
- The 30 seeds of f5e273ba, [Bench run 51438596836](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51438596836): finished, 300 runs, see *Figures*. Its 150 runs with `nearest` equal step 3's [Bench run 51411156091](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51411156091) in every column but the time and the speed.
- [CI on f5e273ba](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51438601984), green: `linux (build)` (preset `headless` 2984 of 2984, preset `ci` with graphics 5026 of 5026), `linux (clang-tidy)`, `windows (UCRT64)` and `windows (CLANG64)` (4987 of 4987 each), `web`. The Linux and Windows tests include the suites of Evo, Dotio, Demo, Reversi and Skatepark, without the tests labelled `slow`, `soak` or `release-shot`.

The full CI run is that of f5e273ba. A push to a train step gets only the light checks, so 9d680e83 has those and the local run above.

Not run: the tests labelled `slow`, `soak` or `release-shot` of the other applications, and the fuzz and sanitizer presets.

## Review notes

The change is `production.cpp`: `update` ends with `open_work`, `work_changed`, `assign_together`, `hand_out` and `depart`, only when the choice is not `nearest`; `allocate_mover` gives nothing then.

**Main's change of the floor and this step.** `Production::carry_over` copies the products and stations and leaves `matching_` empty on purpose. A station cannot go: `changed_floor` refuses to delete or move one, so a pairing never names a station, mover or number that the new floor lacks. A route that the old floor planned is not kept either.

**Step 3's last repair and this step.** In the first two rounds of a cycle, a mover that stands on a processing place which is not its goal no longer yields. A mover that has just finished stands like that, and it is in the pool. It keeps its goal and stays in the pool, so nothing is lost. In 16 runs with `together` such a spell lasted at most 0.09 s, and at most 0.01 s while a product waited for a mover.

**The review of f5e273ba** ([review](https://github.com/SMB-M87/Kinetra-Lab/pull/1571#pullrequestreview-6489013698)). A rush now starts a match (`Production::rush`), the two parts of a pair's cost are in *Decisions* with a test each, and two of the three nits are done: the departure wait and the ascending lists.

**Known and left**

- A closed aisle does not match again: a product keeps its waiting mover also when the aisle cuts that mover off, and is not served while the aisle stays closed. `nearest` does the same today. Filed as #1700.
- At one station the first in the queue gets the cheapest mover, also when that one cannot depart now and the next one can (`assign_together`). The reviewer found it in 5 of 4000 samples on `4320x2400` and in none on three other floors. Left as it is.

**A fault in the test helper of #1613, not in this step: #1683.** `faults_of_change` sorts make-way ends by the mover that is let pass, while the engine ends them by the mover that makes way. Two open trips can trip the check: 2 of the 612 runs above, and `1680x960+` seed 320 with `nearest`.

**For the user to decide**

- The default stays `nearest` in this pull request.
- Whether `together` becomes the default is judged with the whole train. For it: 2 to 7 % more products per hour on four of the five floors, and less empty travel per product on all five. Against it: no gain in products per hour on `4320x2400`, more waiting (+5.6 %) and fewer ticks per second (-6.3 %) on `8640x4800`, and a standstill over 10 s in 5 of 150 runs against 2.

### For the next worker

- **#484, `bidding`:** a third way returns its own `Handed` list where `assign_together` is called.
- **Step 5:** the pool compares a mover's destination with `Mover::parking`. A step that changes a mover's place changes its destination with it, or the mover drops out of the pool.
- A product that is not first in its producer's queue sends its mover to a holding place, normally its parking place; its real empty way is then home and back, while the cost counts only the way from where it stands.

Sessions: worker: subagent of the manager · [fix round](https://claude.ai/code/session_01X7aQDEPJ5ZSHiYnMSzxf4G) · [manager that finished it](https://claude.ai/code/session_01X7aQDFEYWCgBtmCKUcJcFd) · [manager](https://claude.ai/code/session_01PNJvEpx3ppsQApc7WixfPR) · [third manager](https://claude.ai/code/session_01PNJvEpWVvoEv4y7UurbkJA) · [second manager](https://claude.ai/code/session_01PNJvEon4mhQX5bTPEazWfb) · [first manager](https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEpx3ppsQApc7WixfPR

Effort: 99.8k tokens written (≈ 154 pages) · 17.6M read · $11.74 at 2026-12 prices, 01:05 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFEYWCgBtmCKUcJcFd","role":"worker","written":99834,"read":17587764,"usd":11.74,"model":"opus","at":"2026-12-24T01:05:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
