# feat(i4sim): draw a factory floor and run it (#492)

*Pull request [SMB-M87/Kinetra-Lab#1472](https://github.com/SMB-M87/Kinetra-Lab/pull/1472), merged 2026-12-23 from `integration/i4sim-blueprint-editor`.*

**The user chose on 2026-12-23: 1 A, 2 A first and then B, 3 A, 4 A.** So step 6 is part of the plan. Steps 0 (SMB-M87/Kinetra#829) and 1 (#1479) were built before the choices, because neither has a screen. Sketches: https://claude.ai/artifact/8JXnGWi8EiunCz7LKCn7qn (Dutch, private to the user). The same pictures are below and in `docs/sketches/492`. They are drawings in i4sim's colours, not engine screenshots.

## Problem

A factory floor is a JSON file written by hand, so only a developer can make one, and nobody can in the browser or on a phone. i4sim also says nothing when a floor cannot work: a station that no mover can reach is skipped and its orders wait forever.

The user decided on 2026-12-22 that both ways in must exist: an editor of its own, and an edit mode in the running session. This plan builds one editor and opens it from both places.

## The choices

| Choice | A | B | C | Advice |
| --- | --- | --- | --- | --- |
| 1. Placing a piece | Pick it from a list beside the floor, then tap a cell | Tap a cell, then pick what goes there | Paint with a brush | **A**: calm on a phone, and every piece is in view |
| 2. EDIT while the floor runs | The run stops; RUN starts at 0:00 | The run pauses; CONTINUE goes on with orders under way | | **A first, then B** as its own last step, because B needs new simulation code |
| 3. A floor that cannot work | Mark it at once, still allow RUN | Refuse the piece | Say it at RUN | **A**: you see it when it happens and can still try it |
| 4. Saving | By itself, as MY FLOOR 1 | SAVE with a name | | **A**: nothing is lost and nothing has to be typed |

Another choice changes few steps: 1 changes step 2; 2 decides whether step 6 exists; 3 changes step 2; 4 changes step 3.

<details><summary>1. Placing a piece</summary>

**A. A list beside the floor (advice).** Dragging moves a piece and draws walls. The list takes room: the floor is about a quarter narrower on a desktop than in B and C.

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-1-a-desktop.png?raw=true" width="640" alt="1-a, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-1-a-phone.png?raw=true" width="166" alt="1-a, phone">

**B. The cell first.** The largest floor, but two taps for everything, each wall included, and the menu covers part of the floor.

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-1-b-desktop.png?raw=true" width="640" alt="1-b, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-1-b-phone.png?raw=true" width="166" alt="1-b, phone">

**C. A brush.** Fastest for many walls and movers. On a phone a stray finger draws, and moving a piece means erasing and drawing again.

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-1-c-desktop.png?raw=true" width="640" alt="1-c, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-1-c-phone.png?raw=true" width="166" alt="1-c, phone">

</details>
<details><summary>2. EDIT while the floor runs</summary>

**A. Stop, and start again (advice, first).**

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-2-a-desktop.png?raw=true" width="640" alt="2-a, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-2-a-phone.png?raw=true" width="166" alt="2-a, phone">

**B. Pause, and go on (advice, as a later step).**

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-2-b-desktop.png?raw=true" width="640" alt="2-b, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-2-b-phone.png?raw=true" width="166" alt="2-b, phone">

</details>
<details><summary>3. A floor that cannot work</summary>

**A. Mark it at once, still allow RUN (advice).**

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-3-a-desktop.png?raw=true" width="640" alt="3-a, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-3-a-phone.png?raw=true" width="166" alt="3-a, phone">

**B. Refuse the piece.** It cannot catch a station that is missing.

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-3-b-desktop.png?raw=true" width="640" alt="3-b, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-3-b-phone.png?raw=true" width="166" alt="3-b, phone">

**C. Say it at RUN.**

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-3-c-desktop.png?raw=true" width="640" alt="3-c, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-3-c-phone.png?raw=true" width="166" alt="3-c, phone">

</details>
<details><summary>4. Saving</summary>

**A. By itself (advice): the start screen, and a floor of your own opened.**

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-4-start-desktop.png?raw=true" width="640" alt="4-start, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-4-start-phone.png?raw=true" width="166" alt="4-start, phone">

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-4-a-desktop.png?raw=true" width="640" alt="4-a, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-4-a-phone.png?raw=true" width="166" alt="4-a, phone">

**B. SAVE with a name.** Typing on a phone inside the program is untested.

<img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-4-b-desktop.png?raw=true" width="640" alt="4-b, desktop"> <img src="https://github.com/SMB-M87/Kinetra-Lab/blob/03dedba960701b50ee2754ed8d31a468c704a49c/docs/sketches/492/sketch-4-b-phone.png?raw=true" width="166" alt="4-b, phone">

</details>

## Decisions

Made for the plan; the user can still change them.

| Decision | Choice | Why |
| --- | --- | --- |
| Grid | One piece per cell of 240 mm | Every model is at most 235 mm, a station already blocks exactly one cell, and nothing can overlap. The loader does not check overlap today |
| A station's stop | The processing square lies in a neighbouring cell; TURN moves it round | One gesture instead of placing two things |
| A new floor | Starts as a small floor that already runs | The user's rule in #703: never begin from nothing |
| The shipped floors | EDIT makes a copy. Pieces that are off the grid stay there until they are moved | The originals are measured by the benches and golden tests |
| Walls | One `forbiddenZones` entry per cell. A larger zone in a copy is split into cells | The loader blocks whole cells already. Step 1 tests that the blocked cells stay the same |
| A scenario in a copied floor | Left out, and the screen says so | Its goals name movers and places that the edit can remove |
| File format | Today's blueprint JSON; the store wraps it in its `Document` with a version | A shared file also works in `labs/i4sim/blueprints/` |
| Where it is saved | `i4sim/floors/<slug>.json` through `kinetra_lab_storage`, from presentation code | The layer rule. Dotio and Reversi do the same |
| When storage is full | Say `not saved` and keep every floor; a limit of 100 floors | The other families delete their oldest entry, which here would delete someone's work |
| #770, explain mode on the blueprint screen | **Stays out** | It needs a change to Kinetra's `LaunchMenu`, and this editor does not: a floor's rows (RUN, EDIT, RENAME) fit the menu's existing `entries`. The editor draws its own frame, so its cards work from step 2. If the user moves #770 into the version, it fits beside step 3 |
| Step 6: dragging a mover in a paused run | It moves now, and its start place in the saved floor too | The saved floor shows what the player did. *Decided by orchestrator 20 on the user's delegation, for the user to look at* |
| Step 6: deleting a mover with an order | Allowed; another mover takes the order over | Refusing often leaves no mover to delete. *Same* |
| Step 6: no station left for an order's step | The order waits, and the card says so | Nothing is lost. *Same* |
| Step 6: a run with a scenario | No CONTINUE, only FROM 0:00 | Its goals name pieces that may be gone. *Same* |
| Sharing | A file, no link | Download and file picker exist; a link has no support in the web build yet |

## Steps

Each step is one pull request into this train. **Step 2 is the first thing a player can try.** The order is 0 to 6; 4 and 5 are independent of each other.

### Step 0: Kinetra, undo and keys (small)

- **Files:** a header for an undo history of values under `include/kinetra/`, `Key` in `view/input.h`, and their tests.
- **Does:** a bounded undo and redo list without a game rule, and the keys Z, Y and Delete, which `Key` lacks.
- **Depends on:** nothing. It merges in Kinetra before step 2.

### Step 1: the floor as something you can change (medium, headless)

- **Files:** new `floor_edit` and `floor_problems` in `labs/i4sim/include/i4sim/blueprint/` and `src/blueprint/`, a JSON writer and a reader from text beside `load_blueprint`, tests, the blueprint fuzz target, and the row in `tools/verify/impact.md`.
- **Does:** place, move, turn, copy and delete a piece, draw a wall, change the size; write and read; list problems: a station no mover can reach, a missing kind of station, no movers. Cells come from Kinetra's grid functions.
- **Depends on:** nothing.
- **For step 2:** each edit returns a new `Blueprint` or the reason it was refused.

### Step 2: the editor on the start screen (large, first playable)

- **Files:** a new `floor_editor` in `labs/i4sim/**/presentation/`, `blueprint_screen`, `controller` (loading a `Blueprint` from memory; today it takes only a path), `cards.h`, presentation and explain tests.
- **Does:** a NEW FLOOR card opens the editor; the list of pieces, the floor, the card of the selected piece, undo, redo, problems and RUN, with mouse and touch. Two fingers zoom, which i4sim allows only in debug today.
- **Depends on:** 0 and 1, and on `integration/i4sim-fixes` and #1388 being on `main`.
- **From the tests of step 0:** `read_button` ignores extra keys, so Ctrl+Shift+Z also starts an action bound to Ctrl+Z: check redo first. Ctrl alone opens i4sim's settings, so the shortcuts need care. A Mac's delete key is `Key::backspace`; bind it beside `Key::del`.
- **From step 1:** `floor_problems` runs after an edit, never per frame. The six showcases have no stations and report all four kinds missing.
- **Not yet:** a floor is gone when you leave. The screen says so until step 3.

### Step 2b: Kinetra, the size of a grid of n cells (small)

- `resize_floor` in Lab uses `std::nextafter` for this. It moves to Kinetra, and Lab calls it, before this train goes to `main`.

### Step 2c: Kinetra, the cells that a line crosses (small)

- **Does:** gives every cell under a line, for drawing walls: SMB-M87/Kinetra#866. Step 2 samples the line, which can skip a cell whose corner it cuts.
- **Goes** straight into Kinetra `main`; steps 1 and 2 use it before they go to Lab `main`.

### Step 2d: Kinetra, what step 3's start screen needs (small)

- **From:** the review of #1548, points 3, 5 and 6. In Kinetra, before step 3 goes to `main`.
- **Does:** (a) `ui::picture_card` ends a name that does not fit with `...`, as it already does for the summary; (b) a hook in `LaunchMenu::draw`, so that a lab draws its own panel inside the menu's frame, and `Runtime::draw_over` stays the launcher's: F9's note shows and the panel is in the GIF; (c) filling a rectangle, an outline and a circle in an `RgbaImage`, without a window.
- **Then in Lab, one small pull request into this train:** the new pointer, `Canvas` in `start_cards.cpp` replaced, the floor's panel drawn through the hook, and a graphics test with a 30-character name at both sizes.

### Step 3: your own floors (medium)

- **Files:** new `floor_files` in presentation, `blueprint_screen`, `main.cpp`, `launcher/src/applications.cpp`, storage tests with `MemoryStore` and the page storage fake.
- **Does:** save after each change; list your floors after NEW FLOOR and in the launcher; RUN, EDIT, RENAME and DELETE; EDIT A COPY on a shipped floor.
- **First:** measure whether a phone opens its keyboard for the engine's `ui::text_field`. If it does not, RENAME is desktop only until Kinetra supports it, and the automatic name is what a phone shows.
- **Depends on:** 2.

### Step 4: EDIT in the running session (medium)

- **Files:** `session`, `hud`, `controller`, `cards.h`, tests.
- **Does:** EDIT in the top bar stops the run and opens the same editor over the same floor; RUN starts it at 0:00.
- **Depends on:** 3, because a shipped floor becomes a copy.

### Step 5: share a floor (small)

- **Files:** `floor_files`, `blueprint_screen`, tests.
- **Does:** SAVE AS FILE on a floor and OPEN A FILE on the start screen, with `hand_out` and `FilePicker`. A broken file shows the loader's own reason.
- **Depends on:** 3.

### Step 6: change the floor while it runs (large)

- **Files:** `simulation`, `floor_plan`, `production`, `traffic`, `snapshot`, tests.
- **Does:** add, move and remove stations, movers and walls in a paused run, and hand the orders of a removed station to another of its kind.
- **Why last:** `Simulation` takes its floor once, in its constructor, and cannot add or remove a unit. This changes snapshots and has to stay deterministic for a seed, so it has [a short plan of its own](https://github.com/SMB-M87/Kinetra-Lab/pull/1472#issuecomment-7979838954). Open for the user, with sketches before the visible pull request: REDO on a phone, CONTINUE while there are problems, and the line in the report.
- **Depends on:** 4.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every edit, its refusal, undo and redo | Headless tests, steps 0 and 1 | Targeted |
| Written and read again gives the same floor, for each shipped blueprint | Headless test, step 1 | Targeted |
| Broken text never crashes the reader | Blueprint fuzz target, step 1 | Targeted |
| Each problem is found, and the shipped blueprints that run have none | Headless tests, step 1 | Targeted |
| A new floor finishes orders | Headless run with a fixed seed, step 2 | Full |
| The editor on 1280 × 720 and 390 × 844, with mouse and touch | Presentation tests, step 2 | Full |
| Every new control has a card | `kinetra_i4sim_explain_tests`, steps 2 to 5 | Targeted |
| Saved, full, unreadable and newer files | Storage tests, step 3 | Targeted |
| Existing floors behave the same | Golden and fingerprint tests unchanged, steps 1 to 5 | Full |

## What and why

A player can draw a factory floor in i4sim and run it at once, on a computer and on a phone.

Closes #492

## Release video

- **Title card:** draw your own factory
- **Plain narration:** a new floor, one more robot, a wall in the way, RUN, and the wagons find their way round it.
- **Programmer narration:** the editor and the loader share one format, so a drawn floor is a normal blueprint file.

## Verification

Risk level: Docs (`python3 tools/verify/verify_impact.py`), for the plan and the pictures only. Passed: `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `check_logic_io.py --base origin/main`. Nothing was built or run; the facts about today's code come from reading `main` at 2493809b. The train gets its own level when it holds code.

## Review notes

### For the next worker

- **State on 2026-12-23, 07:50 UTC, manager 3 stopped at 272k of context.** Its [working notes](https://github.com/SMB-M87/Kinetra-Lab/pull/1472#issuecomment-7984914702). Steps 0, 1, 2, 2b and 2c are in this train, with `main` b42b6db4 (the Skatepark landing is in) and Kinetra 4c277a62. Nothing outside holds the landing back.
- **Resume here, the merges,** in this order:
  1. **Land steps 1 and 2.** The full CI runs on 51a30f8b (Linux and both Windows builds were still running). When it is green and `main` has not moved, report `CI green on 51a30f8b, approved`; the orchestrator merges. Merge nothing into this train before that.
  2. **Step 2d, SMB-M87/Kinetra#888** (505d59f0, Full): its CI had only the summary job `checks` left. It needs a tester, then a reviewer. Its merge commit on Kinetra `main` is the next pointer; tell the orchestrator before you record it. Then the Lab half, in the plan under step 2d.
  3. **Step 3, #1548** (b2965cda): the review's points 1, 2 and 4 are fixed, 3, 5 and 6 are step 2d. Its [reviewer](https://claude.ai/code/session_01PNJvEnmkPhKeCmQ6dkV7oy) knows the new head and reports to the orchestrator until you give it your session id. Merge it after the landing of steps 1 and 2; step 3 goes to `main` only with both halves of step 2d. The light CI on b2965cda was still queued, and nothing built it on Windows or web.
  4. **Step 4, #1568** (800ee09a, on #1548): [tested](https://github.com/SMB-M87/Kinetra-Lab/pull/1568#issuecomment-7983503191), 1 test fails on purpose. In one push: merge step 3 in; check the limit of 10,000 cells inside `FloorDesk::open_own`, so EDIT in a run and EDIT on the start screen both refuse with the message; make EDIT whole in a window 320 wide, with and without the GIF button. Then a reviewer; then change its base to this train.
  5. **Step 6.1, #1578** (7b7e83d0, Full, already on this train): needs a tester, then a reviewer. Accepted by manager 3: 141 ms for one change on the largest floor, and movers that can stay stuck when they start from standstill in a one-lane place. Look at that again before 6.4, when a player can first meet it.
- **Resume here, step 5** (branch `feat/492-share-floor` at 84756eaf, built on step 4, no pull request):
  1. Merge step 4's final state in. Step 3 gives an unsaved floor its own identity (`same_floor`), so check every place where step 5 finds a floor by its name. Nothing may call `cards()` or `list()` while an editor is open.
  2. A broken JSON file shows the parser's raw text. Say in plain words that the file is damaged.
  3. OPEN A FILE is option A, provisionally. The user chooses from [three options](https://claude.ai/artifact/Kwk8VppGBv8PCPvFuL6B3u); the orchestrator passes the answer on. It does not go to `main` before that.
  4. Not run yet: the fuzz preset (the loader changed), `kinetra_capture`, Windows, a real browser with a real file dialog.
  5. Open the pull request into this train, then a tester and a reviewer.
- **Resume here, step 6** (6.1 is #1578; next is 6.2), after [its plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1472#issuecomment-7979838954). Read the plan's section on the deadlock before 6.2. The user has [sketches of the three open choices](https://claude.ai/artifact/MwnbeomVqUkQ2YicMX7qrc); 6.4 waits for the answer.
- i4sim uses only the pointer: arrows, WASD and the gamepad never reach it. A script chooses a card with the pointer and then presses Enter.
- One writer runs at #492's last merge, for all steps in both repositories.
- A pull request into this train gets light CI only: no builds, no web smoke, no `check_test_input.py`. A pull request with another base gets the full CI.
- Step 1's API: `floor_edit.h`, `floor_problems.h`, and `parse_blueprint`, `format_blueprint` and `on_floor` in `blueprint.h`. A `Piece` is a kind and an index, so a delete shifts the later ones. Shipped stations stop in a diagonal cell or farther; the first TURN or move brings the stop to one of the four sides.
- Step 0's API: `kinetra::UndoHistory<Value>(initial, bound)` in `kinetra/simulation/undo_history.h`; `Key::z`, `Key::y`, `Key::del`. Record a drag once, when it is released.
- With `CCACHE_BASEDIR` set, `ctest` fails the 21 `kinetra_i4sim_pressure` cases on a relative `__FILE__`; run from `build-dev` they pass.
- The sketches are drawn by a script that is not in the repository; the pictures in `docs/sketches/492` are the record.
- `load_blueprint` and `load_scenario` take only paths, and `write_blueprint` in `snapshot.cpp` writes state text, not JSON.
- A station's position is its centre; its processing position and a mover's position are the top left corner. y points down.
- The launcher builds i4sim's cards once, at registration. `ApplicationRegistration::refresh` in Kinetra's `launcher.h` is what makes a saved floor appear.

Sessions: [manager 1](https://claude.ai/code/session_01PNJvEpVxgNmhUQrk2znAUR) · [manager 2](https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q) · [manager 3](https://claude.ai/code/session_01PNJvEnJ5jzMGd6ryT461uY) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEpVxgNmhUQrk2znAUR


---
_Generated by [Claude Code](https://claude.ai/code)_
