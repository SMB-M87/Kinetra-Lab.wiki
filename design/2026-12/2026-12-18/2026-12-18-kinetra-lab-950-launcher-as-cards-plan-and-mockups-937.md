# Launcher as cards: plan and mockups (#937)

*Pull request [SMB-M87/Kinetra-Lab#950](https://github.com/SMB-M87/Kinetra-Lab/pull/950), merged 2026-12-18 from `feat/937-launcher-cards`.*

## Problem

The launcher is a list of names with folders below it: DEMO opens LEARN, PLAY and BUILD, then a list, then a card beside the list. A newcomer reads names and cannot see what a lab or a scenario is before starting it ("Ik snap niks van de folder structuren. Bij demo => Learn Play Build???", discussion #930). BACK, PREVIOUS, NEXT, LAUNCHER and EXIT share one footer row.

The goal: a card per lab and per scenario, each with a picture and a name; hover or focus shows a larger overlay with the scenario playing and a short explanation; more cards than fit give pages with `<` and `>`; only LAUNCHER and EXIT stay as buttons, at the top.

### Mockups

Rendered by `kinetra_capture` (`launcher-cards-<a|b|c>-<labs|demo>`, `tools/capture/src/scenes/launcher_cards.cpp`): every picture is a frame the session itself drew at seed 42, the cards, overlay and buttons are Kinetra's UI kit in the default look. In the build the overlay plays the scenario instead of a still, and the stills have no in-game UI (toolbar, hints).

**A: everything at once.** One grid; the overlay grows over the card under the pointer, kept on screen. Demo's twelve scenarios fit on one page, i4sim's eleven too; Evo's nine.

| First page | Demo |
| --- | --- |
| ![A, labs](https://github.com/SMB-M87/Kinetra-Lab/blob/70329d85658c416c039766df6070ffd5e33447b3/docs/media/2026-12-16-launcher-cards-a-labs.png?raw=true) | ![A, Demo](https://github.com/SMB-M87/Kinetra-Lab/blob/70329d85658c416c039766df6070ffd5e33447b3/docs/media/2026-12-16-launcher-cards-a-demo.png?raw=true) |

**B: a shelf of four large cards.** Each card also says what it is in two lines; pages of four with `<` and `>` at the sides and dots under the shelf (Demo: three pages). The overlay grows over the card as in A.

| First page | Demo |
| --- | --- |
| ![B, labs](https://github.com/SMB-M87/Kinetra-Lab/blob/70329d85658c416c039766df6070ffd5e33447b3/docs/media/2026-12-16-launcher-cards-b-labs.png?raw=true) | ![B, Demo](https://github.com/SMB-M87/Kinetra-Lab/blob/70329d85658c416c039766df6070ffd5e33447b3/docs/media/2026-12-16-launcher-cards-b-demo.png?raw=true) |

**C: grid and a fixed panel.** Smaller cards at the left; the overlay is a fixed panel at the right, where today's preview is, and shows the card under the pointer or the focus. Nothing is covered.

| First page | Demo |
| --- | --- |
| ![C, labs](https://github.com/SMB-M87/Kinetra-Lab/blob/70329d85658c416c039766df6070ffd5e33447b3/docs/media/2026-12-16-launcher-cards-c-labs.png?raw=true) | ![C, Demo](https://github.com/SMB-M87/Kinetra-Lab/blob/70329d85658c416c039766df6070ffd5e33447b3/docs/media/2026-12-16-launcher-cards-c-demo.png?raw=true) |

All three share the top bar: the launcher's name on the first page, `< LAUNCHER` on a lab's page at the left, the lab's name in the middle, `× EXIT` at the right; and the overlay's START with "ENTER, A OR A SECOND TAP" for keyboard, gamepad and touch.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Layout | **B**, the shelf: four large cards per page with the name and a two-line summary, pages with `<` and `>` at the sides and dots under the shelf, the overlay growing over the card; top bar `< LAUNCHER` left, the page's name in the middle, `× EXIT` right | The user's choice in a form on 2026-12-16, over A (one grid) and C (grid and a fixed panel) |
| Where the card widget lives | Kinetra's UI kit: a picture card and its overlay | `kinetra::LaunchMenu` draws the launcher, and Dotio's difficulty cards (#941) build on the widget |
| Pages, sections and footer | `LaunchMenu` shows one flat page of cards per lab; LEARN, PLAY and BUILD (`LaunchSection`) and the PREVIOUS, BACK, NEXT footer leave Kinetra's menu | The issue: no page shows LEARN, PLAY or BUILD; only LAUNCHER and EXIT stay |
| The playing overlay | The host starts the highlighted configuration as a second session without input and draws it into the overlay's picture slot, stepped with the menu; a still until it has drawn | Decided 2026-12-16: a still on the card, the scenario playing in the overlay. Engine mechanism, so Kinetra |
| Stills | Rendered by `kinetra_capture --stills` (`capture_stills.sh`) at seed 42 without in-game UI, one per card, committed as PNG and decoded at start by the launcher's own inflate and PNG reader (#965) | Decided 2026-12-16 (capture tooling, fixed seed, committed). PNG is a tenth of raw RGBA (35 stills, 568 KB). Not zlib, as first planned: the release's Windows zip is built with MinGW without zlib and checks the executables' imports |
| BUILD, MY SCENES, SAVE AS FILE | Out of the launcher's pages; `--scene` and the code stay | Back with the `+` card (#919, #502 step 6, #911 in `later`) |
| MY DATA | Leaves the list, into the Settings panel: EXPORT and IMPORT on the web, DATA FOLDER on the desktop | Issue's scope |
| Evo | Plain cards for its worlds, no LEARN page; no other Evo work | #945 redesigns Evo |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A newcomer picks a lab and a scenario from pictures | Launcher tests: every page of every lab is cards with a picture and a name; no page names LEARN, PLAY or BUILD | Unit (Kinetra and Lab) |
| Pointer, keyboard, gamepad, touch | Menu tests with `SyntheticInput`: hover and focus show the overlay, arrows move the focus in two dimensions, Enter and the gamepad's A start, a first tap shows the overlay and a second starts | Unit (Kinetra) |
| Pages | More cards than fit give `<` and `>`, and the focus crosses the page edge | Unit (Kinetra) |
| The overlay plays | The preview session advances while highlighted and is released when the focus leaves | Unit (Kinetra) and graphics (Lab) |
| Stills are current | `kinetra_capture` renders each still; a test compares one still's size and names against the registrations | Graphics (Lab) |
| Settings holds MY DATA (step 3b) | Settings rows on desktop and web; the action row reports its press | Unit (Kinetra and Lab) |
| The web page shows the same cards | The web check of `tools/web` | Web (CI) |
| Captures and tour still run | Capture smoke test and the tour's `--tour - demo` part | Graphics (Lab) |

## What and why

Closes #937

The plan of #937 and its mockups. This pull request merges last; each step below is its own pull request, started by the manager, one at a time unless marked independent. The layout is B, the user's pick from the mockups.

### Step 1 (Kinetra): the picture card and its overlay in the UI kit

- **Files:** `include/kinetra/runtime/ui/widgets.h` and `src/runtime/ui/widgets.cpp` (or a new `cards.h`/`cards.cpp` beside them), tests in `tests/ui_*`.
- **What:** `ui::picture_card(frame, rect, picture, name, summary, accent, lit)`: a 16:9 picture on top, the name under it (in the accent when given), up to two lines of `summary` under the name in the small, dim role (layout B), the lit look under the pointer or the focus; and `ui::card_overlay(...)`: a larger opaque panel with a picture slot, the name as a title, the wrapped text and a START button, kept on screen. The kit's panel fill lets the world through; the overlay draws opaque (seen in the mockups). Card height for a width, as `card_height` does. Pure layout functions for the rectangles, so the menu and tests share them.
- **Tests:** layout of card and overlay at several widths, the overlay kept inside the window, lit look under a synthetic pointer.
- **Next step must know:** the names and the layout functions; #941 builds Dotio's difficulty cards on it.

### Step 2 (Kinetra): `LaunchMenu` as cards

- **Depends on:** step 1.
- **Files:** `include/kinetra/runtime/launcher.h`, `src/runtime/launcher.cpp`, `tests/launcher_tests.cpp`, `tests/runtime_tests.cpp`, `tests/consumer/main.cpp`, `src/runtime/README.md`.
- **What:** the application list and each configuration page as layout B's shelf of cards (`LaunchChoice::preview` and `LaunchEntry::preview` become the card's still, `description` and `text` the overlay's). Focus moves in two dimensions with the arrows and the gamepad's stick or pad; Enter, Space and A start; hover and focus show the overlay; touch: first tap shows it, second starts. Pages with `<` and `>` when the cards do not fit. A top bar with LAUNCHER (on a lab's page) and EXIT with its cross; `FooterButton::previous` and `next`, BACK and `LaunchSection` go. `MenuLayout` gives the card rectangles, so the tour and tests click by geometry from the menu itself.
- **Breaks Lab:** the sections and footer buttons are used by `launcher/src/applications.cpp`, `launcher/tests/menu_tests.cpp`, `tools/capture/src/tour/*`, `labs/i4sim/src/presentation/blueprint_screen.cpp`. Per the pitfalls, the Lab pull request of step 3 is opened before this one merges, and records Kinetra's merge commit.
- **Tests:** the test plan's Kinetra rows.

### Step 3 (Lab): every lab's page as cards

- **Depends on:** step 2 (opened alongside it, merged after it).
- **Files:** `launcher/src/applications.cpp`, `launcher/include/launcher/applications.h`, `launcher/src/my_data.cpp`, `labs/shared` (settings rows for MY DATA), `labs/i4sim/src/presentation/blueprint_screen.cpp`, `labs/evo/include/evo/configuration.h`, `launcher/tests/*`, `tools/capture/src/tour/*`, `tools/capture/src/scenes/ui_clips.cpp`, `launcher/README.md`, `docs/launcher-overlays.md`.
- **What:** Demo's twelve scenarios as one page (no sections); i4sim's five blueprints and six showcases as cards (the blueprint screen inside the session shows the same cards); Evo's nine worlds as plain cards, the LEARN page and its school summaries leave the launcher; Dotio's three difficulties as plain cards (#941 makes them its own). MY SCENES and SAVE AS FILE leave the list; MY DATA stays as the list's last card until step 3b. Each card shows today's lab still until step 4.
- **Tests:** a newcomer's path in `menu_tests.cpp`; the tour and the capture smoke test.

### Step 3b (Kinetra, then Lab): MY DATA into the Settings panel

- **Depends on:** step 3 (Lab part); the Kinetra part is independent of steps 3 to 5.
- **Files (Kinetra):** the settings overlay's rows (`SettingsRow`, today `ZoomRow`, `ToggleRow` or `HelpSection`) and `SettingsOverlay`, tests. **(Lab):** `launcher/src/my_data.cpp`, `labs/shared` (each lab's settings rows), the tour and the tests that place settings rows by count, `launcher/README.md`, `docs/launcher-overlays.md`.
- **What:** Kinetra gains an action row in the settings panel (a labelled button that reports its press, as a row the host fills). Lab moves MY DATA there: EXPORT and IMPORT on the web page, DATA FOLDER (the data folder's place, informing) on the desktop, in every lab's panel; the MY DATA card leaves the launcher's list.
- **Why its own step:** found in step 3 (#958): the settings panel has no row that acts, and every lab's panel grows a row.

### Step 4 (Lab): the stills

- **Depends on:** step 3.
- **Files:** `tools/capture/src/scenes/` (a still scene per card, without in-game UI), `tools/capture/capture_media.sh` or a `capture_stills.sh`, `launcher/previews/` (PNG), `launcher/EmbedPreviews.cmake` (embeds the PNG bytes), a small PNG reader with zlib in `launcher/src/`, the web build's zlib flag (superseded: the launcher's own inflate and PNG reader, see Decisions).
- **What:** one still per lab and per card at seed 42, committed; the launcher decodes them at start. Evo's worlds get stills of today's look only (#945).
- **Tests:** the reader on a committed still (size, a pixel); every registration's card has a still.

### Step 5 (Kinetra, then Lab): the overlay plays

- **Depends on:** step 2 (Kinetra part) and step 4 (Lab part); independent of step 4 in Kinetra.
- **Files (Kinetra):** `src/runtime/launcher.cpp` (`SessionHost`), `include/kinetra/runtime/launcher.h`, the renderer for drawing a session into a rectangle (viewport and scissor), tests. **(Lab):** the registrations' preview session (no tour, no hints, no sound), `launcher/README.md`.
- **What:** while a card is highlighted the host keeps a preview session of that configuration, steps it with the menu's frame and draws it into the overlay's picture slot; the still shows until its first frame; leaving the card releases it. Evo's worlds keep the still (their schools take seconds).
- **Risk:** drawing a session into a rectangle may need a renderer change; if that grows large, this step splits into its Kinetra and Lab pull requests.

### Step 6 (Lab): captures, docs and the web page

- **Depends on:** steps 3 to 5.
- **Files:** `tools/capture/src/scenes/scenes.cpp` (the launcher scenes), `docs/media/launcher*.png`, the READMEs that show the launcher, `tools/web` check.
- **What:** the launcher's screenshots and clips anew, the docs that describe LEARN, PLAY and BUILD rewritten, the web page checked on its cards.

## Release video

- **Title card:** Pick a lab by its picture.
- **Plain narration:** The launcher shows every lab and every scenario as a card with a picture; resting on one plays it in a larger window, with a line on what it shows.
- **Programmer narration:** The overlay is a second session of the same configuration, stepped with the menu and drawn into a rectangle of the window.
- **Film:** the first page, the pointer resting on DEMO, its page, the pointer moving over CROSSING and DOORWAY with the overlay playing, START. Seed 42.

## Verification

Lab, for this pull request's mockup scenes: `cmake --build --preset dev --target kinetra_capture_tests kinetra_capture`, `ctest --preset dev-fast -R kinetra_capture`, the graphics build of `kinetra_capture` and its smoke and flash tests, clang-format 23 on the changed files, clang-tidy on the changed files, `check_math.py`, `check_docs.py`, `check_copies.py`. The six mockups render with `kinetra_capture <dir> launcher-cards-a-labs ... launcher-cards-c-demo` in about four seconds, the same bytes on each run.

## Review notes

The mockup scenes stay in the capture tool as the earlier mockups did (Gallery `style`, rendered only by name), and their screenshots are in `docs/media` with the date, as design documents' screenshots are.

### Delivered (2026-12-18)

Every step merged, one pull request each, each with a tester (from step 4) and a reviewer:

| Step | Pull request | What |
| --- | --- | --- |
| 1 | SMB-M87/Kinetra#397 | `ui/cards.h`: `picture_card`, `card_overlay` and their layout functions |
| 2 | SMB-M87/Kinetra#398 | `LaunchMenu` as layout B's shelf of cards; sections, BACK, PREVIOUS and NEXT gone; gamepad keys |
| 3 | #958 | every lab's page as cards |
| 3b | SMB-M87/Kinetra#409, #975 | `ActionRow` in the settings panel; MY DATA there (EXPORT and IMPORT on the web, DATA FOLDER on the desktop) |
| 4 | #965 | 35 card stills from `capture_stills.sh`, the launcher's own PNG reader |
| 5 | SMB-M87/Kinetra#408, #969 | the overlay plays a preview session; page arrows over the overlay |
| 6 | #978, SMB-M87/Kinetra#412 | captures, docs and the web check; Kinetra's `ui-launcher` clip |

Follow-up outside #937: SMB-M87/Kinetra#410 (the settings panel's scale), merged as SMB-M87/Kinetra#411. For #919 (the `+` card): a card is a `LaunchEntry` with a `configuration`, a `text` and a `preview` still (`launcher/src/stills.cpp`, stills only from `capture_stills.sh`, a card without one fails `kinetra_menu`); the overlay plays `ApplicationRegistration::preview` (null keeps the still); a page of more than four cards pages with `<` and `>`.

The tester's two findings on the mockups (B's overlay hides the page dots on Demo's page; summaries cut without an ellipsis) stay as they are: the mockups are the record of what the user chose from on 2026-12-16, rendered from the scenes in this pull request at 70329d8; a render today differs, for example without the in-app tour's NEXT and SKIP buttons on GRAVITY (gone with #961); the delivered launcher draws its own cards (SMB-M87/Kinetra#397, #398).

<details><summary>Resume notes while the steps ran</summary>

### Resume notes (2026-12-16, stopped at the weekly usage limit)

- **Merged:** step 1, SMB-M87/Kinetra#397 (`ui/cards.h`: `picture_card`, `card_overlay` and their layout functions); step 2, SMB-M87/Kinetra#398 (`LaunchMenu` as layout B's cards, Kinetra main `18f6f47`); step 3, #958 (every lab's page as cards, `external/Kinetra` at `18f6f47`).
- **Merged on 2026-12-17:** step 4, #965 (35 card stills, the launcher's own PNG reader).
- **Merged on 2026-12-18:** step 5's Kinetra half, SMB-M87/Kinetra#408 (`ApplicationRegistration::preview`, the overlay plays a preview session, page arrows over the overlay; a throwing or null factory keeps the still), Kinetra main `f4937e6`; step 3b's Kinetra half, SMB-M87/Kinetra#409 (`kinetra::ActionRow{label, on_press, info, card}` in `SettingsRow`, pressed in the frame of the click), Kinetra main `b1552fb`.
- **Merged:** step 5's Lab half, #969 (a preview factory per lab, silent preview memory; `external/Kinetra` at `f4937e6`), merged by the orchestrator on the user's wish. Docs nit for step 6: a `--scene` file keeps its still and is not listed.
- **Merged:** step 3b's Lab half, #975 (MY DATA in the settings panel through `ActionRow`, only in the `kinetra` program via `launcher::WithMyData`; gamepad A and B close its notices).
- **In flight:** step 6, the last (captures, docs, web check), branch `feat/937-captures-and-docs`; this plan pull request merges after it and closes #937.
- **For 3b's Lab half, from Kinetra#409:** check Lab's tallest settings panel against `scale()`'s 228 x 315; a gamepad alone cannot open the panel (no Start key in `Key`); LAUNCHER, RESUME and EXIT are not in the focus order; the reviewer's nit: drop the header clause "update() reads nothing of the overlay after the call".
- **Open points:**
  - Fixed in Kinetra#408: a card's overlay is wider than its card and covered the page arrows; in a 960 x 540 window, hovering the card beside `<` and clicking `<` starts the card (a unit test in #958 shows it). The arrows should take the click before the overlay; #958's tour goes around it (`Tour::click_menu_point()`). Fix in Kinetra with step 5 or on its own.
  - MY DATA moved into Settings in #975 (step 3b's Lab half), only in the `kinetra` program (`launcher::WithMyData`, `Options::my_data`); captures, tests and labs started alone have none, as before.
  - Kinetra follow-up SMB-M87/Kinetra#410, not in #937: `SettingsOverlay::scale()` assumes a panel of at most 228 x 315, but i4sim's panel with both help sections open was already 361 high before #975 and is 407 with MY DATA.
  - From #965 for step 6: the `*-preview` scenes and their rows in `docs/media/README.md` no longer feed the launcher and can go. Stills come only from `capture_stills.sh`; a new card fails `kinetra_menu` until it is run. i4sim fits its floor in the first frame it draws after loading.
  - Nits from #958's review for step 6: `start()`'s doc comment in `launcher/tests` or `runtime_tests.cpp` sits above `showcase_scenes()`; `docs/launcher-overlays.md:49` still names Evo's PLAY page.
  - From #958: `LaunchMenu::page()` follows the focus; i4sim's blueprint screen keeps the page of the card it last loaded; Escape and M on the blueprint screen always leave i4sim.

</details>

### For the next worker

- The kit's panel fill is translucent (it lets the world through): an overlay over cards must draw opaque, or the cards' text shows through.
- Demo draws its arena in the middle of the window: a still crops the middle half (`grab(stage, factor, 2)` in `launcher_cards.cpp`).
- `overlay_theme(runtime)` is the theme of the session that ran last; the launcher's look is `ui::default_theme()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoLcpoB7GBTfSTuxKg) · [orchestrator](https://claude.ai/code/session_01PNJvEnuhd12JKSn8qRFytb)

Effort: 131.6k tokens written (≈ 202 pages) · 108.9M read · $33.25 at 2026-12 prices, 05:23 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoLcpoB7GBTfSTuxKg","role":"worker","written":131572,"read":108921614,"usd":33.24956062,"at":"2026-12-18T05:23:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
