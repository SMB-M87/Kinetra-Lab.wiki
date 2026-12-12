# docs(evo): plan of the hand's next tools (#694)

*Pull request [SMB-M87/Kinetra-Lab#884](https://github.com/SMB-M87/Kinetra-Lab/pull/884), merged 2026-12-12 from `feat/694-evo-hand-tools`.*

## Problem

The hand's toolbar (#628) has two tools, FOOD and FIRE. #694 (with the events folded in from #616) asks for more: STONE at a camp, a pack of HUNTERS, a DROUGHT, a FLOOD, and a tool that picks up a creature and puts it elsewhere. Each must show what its right click will do before it is used, as FOOD and FIRE do (`HandPreview`), and the touched counter must name it.

What is there today (main at 36e1a2b):

- `labs/evo/include/evo/hand.h`: `HandTool {food, fire}`, `hand_tools`, `hand_tool_label`, `HandToolbar` (left 224, label 44, cells of 60 px, so the row ends at x 388), `picked_tool(input, fire_available)` with digit keys `one`, `two`, `over_toolbar`, `HandPreview`.
- `labs/evo/src/application.cpp:360-368` applies `Commands::pick` and `Commands::hand`; `hand_preview()` at 496, `touched()` at 504 ("TOUCHED BY HAND: FOOD 12  FIRE 1").
- `World::scatter_food`, `World::light_camp_fire`, `World::hearth_to_light` (`labs/evo/include/evo/world.h:473-486`); the counters `Tally::scattered`, `Tally::hand_fires`; the store writes `hand_fires` from version 3 and marks the hand's food from version 4 (`labs/evo/src/world_state.cpp:21-39`, highest version today 8, `flow_version`).
- `labs/evo/src/presentation/session.cpp:154` reads `scattered > 0 || hand_fires > 0` as "touched".
- Drawing: `draw_hand_toolbar` and `draw_hand_preview` (`labs/evo/src/presentation/presentation.cpp:1553-1600`); the habitat's title sits right of the toolbar (1602); explain cards `evo.hand.*` in `labs/evo/docs/cards.md:512-552`.
- Hunters: a world indexes creatures for hunting as soon as any hunter lives (`world.cpp:1505`), so a world without hunters can take them in. But a hunter founder in `World::founders()` switches on the hunter rescue (`hunter_rescue_below`, default 2, `world.cpp:1470`), and hunter founders come from the school at the composition roots only (`launcher/src/applications.cpp:143`, `labs/evo/src/main.cpp:269`).

**Goals.** Each tool a viewer can pick from the toolbar (button, digit key, touch), whose preview says what a right click will do and where it would not act, which counts in the tally and names itself in the touched counter, and which leaves an untouched run bit for bit as it was (fingerprints unchanged).

**Non-goals.** How a stored world records that an event happened, as a history: #475 (M3). A run changed by a tool stays a touched run, as FOOD's and FIRE's do. Tools in a run without a window (the hand exists only in the window, [decisions](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/evo/decisions.md#world)).

### What each tool teaches about lasting, and what it costs

| Tool | What the viewer learns about lasting | Cost | Advice |
| --- | --- | --- | --- |
| STONE | Given material is not know-how: a gift of stone at a camp becomes a hearth (3 stones), a hut (2) or a kiln (4) only where someone of the tribe knows the craft; elsewhere it lies in the pile. What lasts is what a tribe knows | Low: one `World` method beside `light_camp_fire`, a setting, a counter; settling worlds only, as FIRE. Carries the generalisation the next tools need (step 1) | v0.3.0, first |
| DROUGHT | A reserve: a minute of half growth thins the wanderers; a tribe whose field still ripens, or a small one, comes through. Lasting is a reserve that does not hang on the wild | Low to medium: a timer in `World`, stored; a factor in both ecologies; the first tool without a target point, with a countdown on screen | v0.3.0, second |
| HUNTERS | Shelter: a pack in the light of a camp's fire or by its huts finds nothing (`out_of_reach`); a pack among wanderers eats them. Fire and huts are what let a tribe last | Medium: a hunter founder supplied by every composition root, placement, flow imports; touches `main.cpp` and the launcher, so Full verification | v0.3.0, third |
| CARRY (pick up, put down) | The group: a creature set down far from its kin loses its fire's light, its teachers and its mates, and mostly dies or starts alone. Lasting is the tribe | Medium: a held state, a two-click hand beside left-click selection, its own UX | Later (v0.4.0) |
| FLOOD | Place: a camp under water loses its pile and its hearth; a tribe that lasts moves | High: water as a new obstacle in collision, senses, food, camps, the store and the drawing, for a time | Later, with a plan of its own |

**Advice, decided by the orchestrator on 2026-12-12.** v0.3.0 takes STONE, DROUGHT and HUNTERS, in that order: cheapest first, and each step lays what the next needs (step 1 the generalised toolbar and counters, step 2 a tool without a target, step 3 a tool fed from the composition roots). Three tools show three sides of lasting (knowing, a reserve, shelter), which is the story of a settling world. CARRY and FLOOD cost more for less and stay listed in #694 as steps 4 and 5, with no new issue; step 3's pull request says `Part of #694`, and #694 goes back to `next` after this round.

```mermaid
flowchart LR
    S1["1 STONE<br/>generalise toolbar,<br/>counters, store"] --> S2["2 DROUGHT<br/>tool without a target,<br/>stored timer"]
    S2 --> S3["3 HUNTERS<br/>founder from the<br/>composition roots"]
    S3 -. later .-> S4["4 CARRY"]
    S3 -. later .-> S5["5 FLOOD"]
```

*Takeaway:* the three v0.3.0 steps build on each other in that order; 4 and 5 are proposed for later.

## Decisions

Technical choices, advised by the manager. T1 to T7 and T9 decided by the orchestrator, 2026-12-12, as advised; T8 as written.

| Decision | Choice | Why |
| --- | --- | --- |
| T1 Which tools can be picked | `picked_tool` takes `std::array<bool, hand_tools.size()> available` instead of `bool fire_available`; `Application::tool_available(HandTool)` fills it (FIRE and STONE in a settling world, the rest everywhere). Digit keys from a table `one`…`nine` | One rule for every tool instead of one flag per tool; the key table keeps index i on digit i + 1 |
| T2 Counters | One `Tally` counter per tool: `hand_stones` (pieces given), `droughts`, `hand_hunters` (creatures released), later `carried`, `floods`; `bool Tally::touched() const` replaces the checks in `session.cpp:154` and `touched()` | The tally is what marks a touched run; one predicate cannot forget a tool |
| T3 Store format | Step 1 adds version 9 with one keyed `hand` line (`hand stones 4 droughts 1 …`), written only when one of the new counters is above zero; later tools add a key, not a version. A world without the new counters is stored as before | Five versions for five counters would grow the reader's ladder of versions for nothing; a keyed line is how a later gene was handled too (`world_state.cpp:270`) |
| T4 STONE | `WorldSettings::hand_stones{4}` (one kiln, or a hearth and change) into the stock of the camp under the point, as `hearth_to_light` finds it (`World::camp_for_stone(point)` for the preview, `World::give_stone(point)`); counted in `hand_stones`; under flow nothing to book (stone is no energy) | Mirrors FIRE, so the preview and the hit rule are known; four is the largest single need (`kiln_stone`) |
| T5 DROUGHT | World-wide: a right click anywhere starts it; while one runs, a click does nothing and the preview says so. `WorldSettings::drought_seconds{60}`, `drought_factor{0.5}`; the world keeps `drought_left` seconds, ticks it down, and the store writes it (it is the world's state, not the record of the event, which is #475). It scales the wild growth (`food_per_second` under pieces, the plants' growth under flow); a field's seeds ripen as before | The issue's "half the rate for a minute"; fields are the reserve the lesson is about. A stored running drought must restore to the same world (`restore_and_compare`) |
| T6 HUNTERS | The Application holds an optional hunter founder apart from `World::founders()`, given by each composition root that starts a window (launcher, `kinetra_evo`, `kinetra_sessions`, capture); `World::release_hunters(point, founder)` places `hand_hunters{3}` mutated copies at free points within `hand_radius` from the world's stream, counted in `hand_hunters` and booked as imports under flow. Available where a hunter founder was given | A founder in `founders()` would switch on the hunter rescue and keep hunters in the world for ever; outside it, the pack lives or dies by itself |
| T7 CARRY (later) | A held creature id in the Application; the creature stays in the world while held (drawn on the pointer); a second right click calls `World::move_creature(id, point)` to the nearest free point. Counted in `carried` | Keeps the world a value type with no hidden creature; to settle in its own step |
| T8 FLOOD (later) | Its own plan when it is due | It changes collision, senses, food and camps |
| T9 Steps | One step session at a time; each opens with mockups of its button and preview (step 1 also of where the toolbar grows) and reports "mockups ready" before its code | The brief: look and UX go to the user |

**The user's picks, 2026-12-12, all as built:** U1 (b) narrow cells with digit and swatch; STONE (1) a camp ring and hint; DROUGHT (1) a band along the window's edges; HUNTERS (a) the pack as figures in the ring; HUNTERS in the release's stored open world as follow-up #910.

Look and UX choices, which go to the user with 2–3 mockups each, through the orchestrator. The user is away: a step does not wait for the pick. It reports "mockups ready", builds on its advised option as provisional, and keeps the choice at one switch point (one constant or one function), so the pick changes one place:

- **U1 Where the toolbar grows** (in step 1, before its code). With five tools the row ends at x 568, and the habitat's title moves right of it. Mockups: (a) one row of 60 px cells, the title further right; (b) narrower cells with an icon each, the name in the preview's hint; (c) the extra tools behind a MORE cell that opens a column under the row. The touch buttons follow the same choice.
- **U2 Each tool's button and preview** (in its own step): STONE's ring on a camp; DROUGHT's world-wide preview and countdown; HUNTERS' ring with the pack's size.

## Test plan

Each step, headless unless said otherwise, in `labs/evo/tests/` (`application_tests.cpp`, `world_tests.cpp`, `settling_tests.cpp`, `world_state_tests.cpp`):

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The tool is picked by its digit key, its button, its touch button; not where unavailable | `picked_tool` cases as for FIRE (`application_tests.cpp:437-486`) | Targeted |
| A right click acts where the preview says ready, and nowhere else | `hand_preview(point).ready` against the world's change, per tool | Targeted |
| The same touches give the same world; an untouched world is unchanged | Two worlds with the same tool uses compared; every fingerprint test of Evo passes unchanged | Targeted |
| The counter names the tool, and the run is touched | `touched()` text and `Tally::touched()` | Targeted |
| A stored touched world restores whole, an untouched one is stored as before | `restore_and_compare` with the tool used; an old file reads; a world without the new counters writes its old version | Targeted |
| The toolbar does not overlap the time controls, `?` or the title | The graphics test that reads a drawn frame (#628), with the new cells | Full (graphics) |

## What and why

The plan of #694: one step per tool, one pull request each, run by the manager. This pull request holds the plan and its decision in `labs/evo/decisions.md`; it merges last.

Part of #694

## Merge train

Decided by the orchestrator, 2026-12-12: the look choices are not confirmed, so nothing merges to `main` yet. Each approved step merges into `integration/694-hand-tools` (made from `main` at 36e1a2b); every step branches from it and its pull request targets it. The manager reports "train green on <sha>, approved, picks pending" after step 3, or when the user's picks come, whichever is first; the orchestrator merges the train to `main` after the picks. This plan pull request merges last.

## Status

| Step | Pull request | Into the train at | Look, picked by the user on 2026-12-12 as built |
| --- | --- | --- | --- |
| 1 STONE | #892 | d5e940a | U1 (b) narrow cells, `HandToolbar::named_cells`; STONE preview (1) ([mockups](https://claude.ai/artifact/X26bVsq45spoQM6hmzU3Ug)) |
| 2 DROUGHT | #896 | 71a039d | (1) a band along the window's edges, `drought_look` ([mockups](https://claude.ai/artifact/NVv1zSTEHXvgh36W7TG7Ry)) |
| `main` 9c428bc | #897 | d792894 | |
| 3 HUNTERS | #899 | 4b14b5a | (a) the pack as figures in the ring, `pack_look` ([mockups](https://claude.ai/artifact/53C1cvo4ovoedwbxoUTM6Z)); dimmed with its reason in the release's stored world until follow-up #910 |
| `main` 60c3330, the picks recorded | #912 | | |
| The train to `main` (with `main` 7e2f887 and ae57716 merged in) | #913 | merged to `main` 2026-12-12 | |

## Steps

Each step session reads only its section and the Decisions above. Verification `lab`. Every step changes `labs/evo/include/evo/hand.h`, `labs/evo/src/hand.cpp`, `labs/evo/include/evo/application.h`, `labs/evo/src/application.cpp`, `labs/evo/src/presentation/presentation.cpp`, `labs/evo/docs/cards.md` (and the generated `labs/evo/src/cards.h`), `labs/evo/reference.md`, `labs/evo/decisions.md` and `labs/evo/tests/README.md`; the sections name what is its own. A step that touches `presentation/` is Full verification ([Lab's levels](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.agents/README.md#verification-in-lab)). Start its reviewer with `create_session` once; if that is refused (the session tree is at depth 8 of 8), run `pr-review` in reviewer mode in a subagent (`Agent`) instead.

### Step 1: STONE, and the toolbar that grows

- **First:** mockups for U1 (where the toolbar grows) and U2 (STONE's button and preview), screenshots from `kinetra_evo` where it can draw them; report "mockups ready" with the links to the manager, then build on the advised option as provisional, with U1's choice at one switch point.
- **Generalise (T1, T2, T3):** `picked_tool` takes the array of available tools; the digit key table; `Application::tool_available`; `Tally::touched()` used by `session.cpp:154` and `Application::touched()`; store version 9 with the keyed `hand` line (`labs/evo/src/world_state.cpp`), its doc comment and the version list in `labs/evo/reference.md`.
- **STONE (T4):** `HandTool::stone`, label `STONE`; `WorldSettings::hand_stones` (validated `>= 0`); `World::camp_for_stone(point)` and `World::give_stone(point)` in `labs/evo/src/settling.cpp` beside `light_camp_fire`; `Tally::hand_stones`; the preview (ready on a camp, hint where there is none); the counter text `STONE n`.
- **Tests:** the Test plan's rows for STONE, and the store version 9 round trip.
- **The next step must know:** the shape of the keyed `hand` line and how a key is added; where the toolbar grew (U1's choice) and its constants.

### Step 2: DROUGHT

- **Depends on:** step 1 (keyed `hand` line, available array, `Tally::touched()`).
- **From step 1 (#892, merged into the train at d5e940a):** add the tool's key to `each_hand_count()` in `labs/evo/src/world_state.cpp` (no new version) and its count to `Tally::touched()`; add the tool to `HandTool`, `hand_tools`, `hand_tool_label`, `hand_tool_color`, `hand_tool_card`, `tool_action` and `PlayAction` (every `switch` over `HandTool` fails to compile until it does), a touch button and its card in `touch_controls()` and `control_cards`, and its `tool_available` rule. Availability is `HandToolFlags`, the digit keys `tool_keys` (`evo/hand.h`). The toolbar: `left` 224, `label_width` 44, `cell_width` 32 (U1 (b), switch point `HandToolbar::named_cells`); the 640-window top-row test in `explain_tests.cpp` names the last tool's card. Graphics tests on Windows poll the real cursor into `runtime.input()`, so keep text near the pointer off the default tool. The capture tool does not feed `runtime.input()`, so the preview never shows in a capture: mockups of a preview need a throwaway patch. Left over from step 1's review: an optional comment wrap in `presentation.h`.
- **First:** mockups for U2 (DROUGHT's button, its world-wide preview and the countdown while it runs); report "mockups ready".
- **Build (T5):** `HandTool::drought`; `WorldSettings::drought_seconds`, `drought_factor`; `World::start_drought()` (false while one runs), `World::drought_left()`; the tick counts it down and scales the wild growth in both ecologies (`labs/evo/src/world.cpp` for pieces, `labs/evo/src/ecology.cpp` for flow), not a field's ripening; the store writes `drought_left` when above zero (a key in the world's state, no new version if step 1's line allows it; else version 10); `Tally::droughts`. The preview has no target: ready unless a drought runs.
- **Tests:** growth over a drought is half (pieces: counted pieces; flow: the plants' gross growth) and returns after `drought_seconds`; a field ripens as before; store and restore in the middle of a drought; the Test plan's rows.
- **The next step must know:** how a tool's preview without a target is drawn, and any change to the `hand` line.

### Step 3: HUNTERS

- **Depends on:** step 1; step 2 only for the shared files. Read step 2's "From step 1" notes: they hold for every tool.
- **From step 2 (#896, merged into the train at 71a039d; `main` synced in by #897):** a tool without a target returns a `HandPreview` with radius 0 and its hint; a world-wide mark goes in screen space before the panels (`draw_drought_mark`), a lasting state's text at the top right (`draw_drought_countdown`). The `hand` line may carry world state beside the counts: a key handled before `each_hand_count()` in `World::restored` (see `drought_key`). A new `HandTool` also needs `tool_keys` to reach it (six keys) and the toolbar bound in `application_tests.cpp` (now five tools). Mockups of a preview: a throwaway patch that overrides the mouse from an environment variable in `pointer_on_world` and `draw_hand_preview`, then `kinetra_capture <dir> study-evo`. Left over from step 2's review, to fix here: `drought_countdown()` wraps at `UINT64_MAX` ticks (use `ticks / per_second + (ticks % per_second != 0)`); the FPS graph covers the top-right countdown; no explain test of `evo.hand.drought_countdown` while a drought runs. Also step 1's optional comment wrap in `presentation.h`.
- **First:** mockups for U2 (HUNTERS' button and its ring with the pack's size); report "mockups ready".
- **Build (T6):** `HandTool::hunters`; `WorldSettings::hand_hunters{3}`; `World::release_hunters(point, const Founder &)`, placement like `scatter_food` from the world's stream, booked as imports under flow; `Tally::hand_hunters`; the Application's optional hunter founder, given by `launcher/src/applications.cpp`, `labs/evo/src/main.cpp`, the sessions' and capture's roots (`kinetra_sessions`, `tools/capture`), from `school::hunter_founder` as they make one today. No hunter rescue starts from it.
- **Tests:** the pack appears within `hand_radius`, counted; a world without hunters keeps `hunter_rescue_below` from bringing more once the pack is dead; a grazer by a burning fire is not caught by the pack; the Test plan's rows; the smoke runs of the changed executables.
- **Closes:** nothing: `Part of #694` (CARRY and FLOOD stay listed there).

### Step 4 (later): CARRY

- **Depends on:** step 1. Mockups first (the held creature on the pointer, the two clicks).
- **Build (T7):** `HandTool::carry`; a held creature id in the Application, cleared when that creature dies; `World::move_creature(id, point)` to the nearest free point; `Tally::carried`; the preview shows the creature under the pointer to pick, then the held one.

### Step 5 (later): FLOOD

- **Depends on:** step 1. Its own plan first (T8): water as an obstacle for a time, in collision, senses, food, camps, the store and the drawing.

## Verification

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve (63 Markdown files).
- After the train: `main` merged into this branch without conflicts; the decision row in `labs/evo/decisions.md` now says what was delivered.

## Review notes

- The plan's decision is in `labs/evo/decisions.md` (World). If the orchestrator decides another set or order of tools, that row changes before this merges.
- For the next worker: a fresh container's `external/Kinetra` can sit at another commit than the one Lab records, and `check_docs.py` then reports missing anchors: run `git submodule update --init` first. A step session is at depth 8 of 8 in the session tree: it tries `create_session` for its reviewer once and otherwise runs it as a subagent.

Sessions: [manager](https://claude.ai/code/session_01PNJvEpsu2zystqMFWvoVVr) · [orchestrator](https://claude.ai/code/session_01PNJvEntYg1ioAvdVD73sMD)

Effort: 67.0k tokens written (≈ 103 pages) · 37.6M read · $11.79 at 2026-12 prices, 08:15 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpsu2zystqMFWvoVVr","role":"worker","written":67019,"read":37634517,"usd":11.79364276,"at":"2026-12-12T08:15:20Z"} -->

https://claude.ai/code/session_01PNJvEpsu2zystqMFWvoVVr

---
_Generated by [Claude Code](https://claude.ai/code)_
