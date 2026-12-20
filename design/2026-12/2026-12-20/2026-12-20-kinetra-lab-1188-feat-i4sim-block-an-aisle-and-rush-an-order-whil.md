# feat(i4sim): block an aisle and rush an order while a run goes on (#1169)

*Pull request [SMB-M87/Kinetra-Lab#1188](https://github.com/SMB-M87/Kinetra-Lab/pull/1188), merged 2026-12-20 from `feat/1169-aisle-rush-order`.*

## Problem

#1166 lets the user break a mover or stop a station while i4sim runs. A factory also loses an aisle (a corridor closed while the run goes on) and gets rush orders (a product that must jump the queue). Both should be inputs like the #1166 disruptions: applied at a tick boundary, recorded, repeated to the same fingerprint, scriptable for the bench, and measured in the recovery panel, the end report and `summary.json`. The user chose where they are offered: [sketch A](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/1169-aisle-rush-order/sketches/1169/sketch-a.png) ([choice](https://github.com/SMB-M87/Kinetra-Lab/issues/1169#issuecomment-7890307786), 2026-12-20).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where both are offered | On the thing (sketch A): tap the free floor of an aisle for `B  BLOCK AISLE` / `B  OPEN AISLE`; a selected mover that carries a product gets a second chip `U  RUSH` under `B  BREAK` | The user's choice, 2026-12-20. No loose button |
| Keys | **B**: block or open the selected aisle (beside break/repair a mover, stop/start a station). **U** (new): rush the product of the selected mover. No other key | The user's choice ("toets=Ja, U"). U is free in i4sim, `labs/shared` and Kinetra's runtime; C stays COMPARE (#495), R restart. Kinetra's `Key` had no U: SMB-M87/Kinetra#626 adds it, and this pull request records that commit, so it merges after #626 |
| What an aisle is | **Changed from the plan.** A strip of free cells through the tapped cell, along the axis with the longer free run (a tie goes across), reaching two cells each way; named by that cell | The plan said "a corridor of the floor plan", but the blueprints have almost none (0 or 1 each; `test-environment` none), so most floor could not be closed. A strip works on every floor, is as long as a sketch-A aisle, and overlapping strips add up |
| How an aisle closes | Its cells get a high routing weight (4096 on top of the heatmap's); a planned route that would still enter it from outside is refused; routes that cross it are replanned at the tick it closes; the shortcut of the path follower may not skip into it; refinement and recovery routes treat its cells as obstacle boxes. Whether a segment crosses closed cells is asked of Kinetra's `WeightedGrid::clear` on a grid of the closed cells | Blocking the grid cells would strand a mover inside (a path from a blocked cell is empty); the weight lets it leave by the cheapest end. No sampling of segments in Lab: `check_math` |
| A mover inside when it closes | Drives out to the nearer end, then on to its goal; no route enters | The user's choice ("mover=Rijdt eruit") |
| A goal inside a closed aisle | A tap or `move_to` aimed at any closed cell is refused, `GOAL REJECTED: AISLE CLOSED`, also when the goal would snap outside it; automatic goals inside wait until it opens | The user aimed into the aisle; a snapped goal next to it would hide that the aisle is closed |
| Picking an aisle by a tap (orchestrator's point 3) | A tap on free floor with nothing selected picks the aisle there. With a producer or an aisle selected, the first floor tap only clears it, as before for a producer. With a mover selected, a floor tap picks nothing (the mover stays, as before), so a shift-click still sends the mover. A chip tap never falls through to the floor in the same frame | No tap that cleared or sent before is taken by the new pick |
| Colours (#1173, the orchestrator's point 4) | A closed aisle: dark cells with grey hatching and a striped periwinkle barrier across both ends. A rushed mover: a double frame and a double chevron in cyan. No yellow or red, no text on the floor; `disruption_color` is in the colour-vision palette test with the mover and route colours | Shapes carry the meaning; the user finds yellow and red text disturbing |
| What a rush is | The product the selected mover carries is marked rush: it goes to the front of each producer queue it joins (behind earlier rushes, never ahead of the product being processed), and a station choice weighs only rushes ahead of it | The user's choice (sketch A: an existing product, not a new order) |
| Undo a rush | Not possible: a rush ends when its product is finished; `disrupt rush <id> repair` is refused | A rush is an order, not a state to toggle; keeps the recording simple |
| Targets | Aisle: the cell it was closed at (`AISLE col,row` in reports). Rush: product id (sequential, the same for one seed) | Stable within one blueprint and seed; a mover index would not identify the product |
| Scenario JSON and command | `{"aisle": <cell> or {"x": mm, "y": mm}, "seconds": s[, "repair": true]}`, `{"product": <id>, "seconds": s}`; `disrupt aisle <x,y or cell> [repair]`, `disrupt rush <product>`. A rush of a product that does not exist (yet) or is finished at its time is skipped, not an error | A point on the floor is how a blueprint author names an aisle; products appear during the run |
| Snapshot | No format change: closed aisles and rush flags are rebuilt from the recorded disruptions on restore; the disruption kind is read up to `rush_order` | The orchestrator's point 1 asks a restore test for a changed version; there is none, so the round trip with the same fingerprint is the test |
| Recovery measure | Aisle: the #1166 throughput window, `CLOSED AT` / `OPENED AT`, `REROUTED n`. Rush: the same window, `RUSHED AT` / `FINISHED AT`, `OVERTOOK n` and `LEAD TIME`, with `USUAL` (mean lead time of the same kind finished before it) when there is one; `leadSeconds` and `usualLeadSeconds` in `summary.json` | "Recovery visible and measured for both"; `DELAYED` would misname both counts |
| While comparing (#495) | The compared run receives every disruption the leader records (all four kinds), applied just before it steps to the recorded tick; a scheduled one it applies itself is not applied twice (a second apply changes nothing). A tap on side A selects as in a single run (no shift-goals there), the chips sit on side A, and the selection is drawn there | The orchestrator: both work in both runs while comparing, by touch too. This turns #1165's "world clicks off while comparing" on for side A only; a goal would differ between the runs, so shift stays off |
| The aisle as built, and the choices above | Kept as built | The user's literal answer, 20:02 UTC on 2026-12-20, through the orchestrator: "gang=Goed zo (aanbevolen); keuzes=Alles goed (aanbevolen)" |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| An aisle closed at a tick boundary is recorded and repeats to the same fingerprint | `disruption_tests`: close and open recorded at the next tick; seed 7 with a closed aisle and a rush twice, equal fingerprints | Unit |
| No route enters a closed aisle; one inside drives out by the nearer end | `disruption_tests`: weights and overlap; a moving mover inside leaves by the nearer end, no other enters | Unit |
| A goal inside a closed aisle is refused at every closed cell until it opens | `disruption_tests`; the message in `controller_tests` | Unit |
| A rush goes to the front of each queue, behind the product in process and earlier rushes, once | `disruption_tests` | Unit |
| Both survive a snapshot | `disruption_tests`: round trip mid-run, same fingerprint | Unit |
| Scenario keys and command parse, by cell and by point; a missing product is skipped | `disruption_tests`, `control_tests` | Unit |
| The bench applies each from a scenario, and `summary.json` carries both recoveries | `bench_adapter_tests`, `disruption-smoke` with `aisle-rush-environment` | Integration |
| U on a carrying mover offers and rushes once; U alone does nothing | `controller_tests` | Unit |
| A floor tap picks an aisle, its chip closes it, the next floor tap only clears, at 390x844, 844x390 and 1280x800; with a mover selected a floor tap picks nothing and shift-click still sends | `presentation_tests` | Graphics |
| Two chips stack at one width, a finger high, on screen | `presentation_tests` | Graphics |
| The chip labels; the recovery panel and the end report name both kinds | `presentation_tests` | Graphics |
| While comparing, a tap on side A picks an aisle and its chip lies on A, at the three sizes | `presentation_tests` | Graphics |
| While comparing, the leader's closed aisle and rush reach the compared run at the same tick, both runs repeat on one seed, scheduled ones are not doubled | `compare_tests` | Unit |
| The drawn colours pass the colour-vision check | `palette_tests` | Unit |

## What and why

Closes #1169

The user can block an aisle and place a rush order while i4sim runs, by mouse, keys and touch, as the user chose in sketch A. Each is recorded at a tick boundary, repeats to the same fingerprint, runs from a bench scenario, and its recovery is measured in the panel, the end report and `summary.json`.

### Stills

Capture floor 4320x2400, seed 42, 1920x1080 (a capture scene that is not committed).

| | |
| --- | --- |
| ![Aisle closed, recovery panel](https://github.com/SMB-M87/Kinetra-Lab/blob/85e165153bd16519c4923125bee5fd9eea5c16d9/sketches/1169/result-2-aisle-closed.png?raw=true) | ![B and U chips](https://github.com/SMB-M87/Kinetra-Lab/blob/85e165153bd16519c4923125bee5fd9eea5c16d9/sketches/1169/result-3-rush-chip.png?raw=true) |
| An aisle closed by its chip: hatching, a striped barrier at each end, `B  OPEN AISLE`, and the recovery panel (`AISLE 4,3 CLOSED AT`, `REROUTED 1`) | A selected mover that carries a product: `B  BREAK` and `U  RUSH`, stacked at one width |
| ![Rushed mover](https://github.com/SMB-M87/Kinetra-Lab/blob/85e165153bd16519c4923125bee5fd9eea5c16d9/sketches/1169/result-4-rushed-mover.png?raw=true) | ![Picked on side A](https://github.com/SMB-M87/Kinetra-Lab/blob/85e165153bd16519c4923125bee5fd9eea5c16d9/sketches/1169/result-1-aisle-picked.png?raw=true) |
| After U: a double frame and a double chevron, no text | While comparing: a click on side A picks the aisle, its chip sits on A |
| ![Closed in both runs](https://github.com/SMB-M87/Kinetra-Lab/blob/85e165153bd16519c4923125bee5fd9eea5c16d9/sketches/1169/result-5-comparing.png?raw=true) | |
| The chip closes it in A, and B closes it at the same tick | |

The aisle as built (a strip of free cells, `FloorPlan::aisle_reach` = 2 cells each way, one constant), at 1920x1080 and 390x844 (mouse, so the chip shows its key):

| | |
| --- | --- |
| ![Aisle as built, desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/94183f263f09ecf14237e71b9b6d5fb24566f65e/sketches/1169/aisle-as-built-1920x1080.png?raw=true) | ![Aisle as built, phone](https://github.com/SMB-M87/Kinetra-Lab/blob/94183f263f09ecf14237e71b9b6d5fb24566f65e/sketches/1169/aisle-as-built-390x844.png?raw=true) |

### Plan

One pull request in five commits, each built and tested before the next.

1. **Blocked aisle in the simulation.** `DisruptionKind::aisle_block` (`disruption.h`, `name()`, the snapshot's `choice(...)` bound), corridor lookup by point (`floor_plan.h/.cpp`: `corridor_at`), closed corridors in `Simulation` state with the grid weights (`floor_plan` gains `close_corridor(index, bool)`), the entry guard and the replanning of crossing routes (`routing.cpp`, `goals.cpp` or `simulation.cpp`), obstacle boxes for refinement and `recover_route`, `disrupted`/`disrupt` and target validation (`disruptions.cpp`), snapshot (`snapshot.cpp`), `target_id` (`run_report.cpp`). Tests in `simulation_tests.cpp`, `snapshot_tests.cpp`.
2. **Rush order in the simulation.** `DisruptionKind::rush_order`, `Product::rush` (`model.h`), queue order in `Production::enqueue` and in the station choice, moving an already queued product forward (`production.cpp`, `production.h`), state (`store_state`/`restore_state`), lead time in `Recovery` (`disruption.h`, `run_report.cpp`). Tests as above.
3. **Scenario, command and bench.** `scenario.cpp` / `scenario.h` (`aisle`, `product`), `control.h` (`disrupt aisle|rush`), a deferred check for products in `Simulation::schedule`, `tests/aisle-rush-environment.json`, the `disruption-smoke` experiment, `summary.json` fields through the bench adapter. Tests in `control_tests.cpp`, `bench_adapter_tests.cpp`.
4. **The window.** Aisle selection in `controller.cpp` `pick()` and `ViewControl` (`select_aisle`), `selected_disruptions()` returning up to two (`B` and `U`), the `rush` action bound to `U` (`controller.h/.cpp`), chips as a list (`disruption_view.h/.cpp`, `session.cpp`), drawing a closed aisle and a rushed mover (`world_view.cpp`), recovery and end-report wording (`disruption_view.cpp`, `end_report.cpp`), the chip cards (`cards.h`, `docs/cards.md`). Tests in `presentation_tests.cpp`.
5. **While comparing.** `CompareView::keep_up` / `ComparedRun` mirror the leader's new disruptions at their tick (`compare.h/.cpp`, `compare_view.cpp`); chips on the leader's half (`session.cpp`). Tests in `compare_tests.cpp`.

Done as planned, with the aisle as a strip of cells (Decisions) and the U key from SMB-M87/Kinetra#626; the tests went to a new `disruption_tests.cpp`.

Not touched: Evo, MQTT input (#484), the touch R button (#1175).

## Release video

- **Title card** An aisle closes, a rush order jumps the queue
- **Plain narration** Tap an aisle and close it: the movers inside drive out, the others find another way, and the panel shows how fast the floor recovers. Tap a loaded mover and rush its product: it goes first at every station.
- **Programmer narration** Both are disruptions recorded at a tick boundary, like a broken mover: the run repeats to the same fingerprint, and the bench scripts them. A closed aisle raises the routing cost of its cells instead of blocking them, so a mover inside can still leave by the nearer end.
- **Shot** Capture floor (4320x2400), capture seed, busy window: close the aisle of sketch A, hold 10 s; rush APM4220_2's product, hold until it is finished.

## Verification

- `python3 tools/verify/verify_impact.py --run --graphics` on d265c9d6: every row passed (check_docs, check_copies, check_comments; dev build of its 27 targets and 738 dev tests; the graphics build and `kinetra_i4sim_graphics|kinetra_smoke:i4sim`; Kinetra's dev and graphics rows) except my new palette test, which found the rush teal too close to the mover grey under deutan. Fixed in the next commit; the palette (13) and presentation (51 cases, 1360 assertions) suites pass on it.
- `check_math.py --base origin/main`: nothing new. `tidy_changed.py --base origin/main`: 29 runs clean. clang-format 23 clean.
- Merged origin/main (7e4a83ed, dotio only) before the push.
- Not run here: the web build and `web_smoke.mjs` (CI's `web` job); Windows (CI's `windows-native`). The touch paths are covered by the presentation tests at 390x844 and 844x390.
- Tester (a9395b6): 4 tests, 1 finding (a goal deeper into a closed aisle for a mover inside it), fixed in 57aefcb4.
- Risk level: Full (`verify_impact.py`: `labs/i4sim` presentation and simulation sources, a Kinetra pointer to a runtime change).

## Resume notes

- Kinetra pointer: Kinetra's `lab-pointer` waits for any open Lab PR that changes `external/Kinetra`, so this PR records Kinetra `main` 24f10773 itself (merge 9672079a); it holds 2fbad47 from Lab main and #626.
- Review 1 (reviewer session_01PNJvEnRrp2N55bQrBTp67q, on 3977a79f): five points fixed in f8c87dc8, each with a test that fails without it; replies under each comment. Next: ask the reviewer again once CI is green on the head, then report `CI green on <full sha>, approved` to orchestrator session_01PNJvEkJZiZxN7g6V1k5yRi with the tester's and reviewer's ids.

## Review notes

- Closed aisles bind make way and corridor recovery too (review point 1). On a floor where the only way past a parked mover runs through a closed aisle, make way now reports unavailable and the through mover waits; before, it started on a check that counted on that route.
- Corridor recovery's closed-aisle guard has no test of its own: the corridor-recovery showcase does no recovery even with its refuges open.

### For the next worker

- The orchestrator's notes on where a disruption kind plugs in (after #1166): `disruption.h` (and the snapshot's `choice(...)` bound), `disruptions.cpp`, `snapshot.cpp` restore_disruptions, `scenario.cpp` resolve_disruption, `control.h`, `run_report.cpp` target_id, and in the window `selected_disruption()`, `target_screen_box()`, `disruption_view.cpp`, `end_report.cpp`.
- While comparing (#1165), the chip was hidden and the second run did not receive disruptions; step 5 changes both, and side A takes taps again (not shift-goals).
- SMB-M87/Kinetra#626 (Key::u) merges first; this branch records its commit 12ce80a2 until then, and takes Kinetra `main` from Lab `main` (the `lab-pointer` workflow) after it merges.
- An aisle may hold a station's processing place; closing it then keeps that station from being served until it opens. Left as is: the user taps where the aisle is.
- Seen in the stills, from #1166: a mover's inspector covers the recovery panel at the top right. Not changed here.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmA1YeX3n8Ed4TVP5u) · [tester](https://claude.ai/code/session_01PNJvEmtzS8wYHtRvsER76L) · [reviewer](https://claude.ai/code/session_01PNJvEnRrp2N55bQrBTp67q) · [orchestrator](https://claude.ai/code/session_01PNJvEkJZiZxN7g6V1k5yRi)

Effort: 352.4k tokens written (≈ 542 pages) · 122.9M read · $39.12 at 2026-12 prices, 21:24 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmA1YeX3n8Ed4TVP5u","role":"worker","written":352372,"read":122912616,"usd":39.11953048,"model":"opus","at":"2026-12-20T21:24:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
