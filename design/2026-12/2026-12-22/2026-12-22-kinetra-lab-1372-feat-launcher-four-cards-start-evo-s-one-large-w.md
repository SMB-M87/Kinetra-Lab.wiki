# feat(launcher): four cards start Evo's one large world, and its map names the places (#1204)

*Pull request [SMB-M87/Kinetra-Lab#1372](https://github.com/SMB-M87/Kinetra-Lab/pull/1372), merged 2026-12-22 from `feat/1204-evo-launcher`.*

## Problem

The large world of #1345 can only be started with `--start` on the command line. The launcher still offers three separate worlds, and the map shows explored ground without saying where the maze, the rift or the river lies (#1204, #579). This is **part 3 of 3** of [the plan](https://github.com/SMB-M87/Kinetra-Lab/issues/1204#issuecomment-7934049037).

## Decisions

Seen by the user: https://claude.ai/artifact/29faDQuPQAzgjJV2WZPPVb on 2026-12-22 (launcher sketch A, map sketch A)

| Decision | Choice | Why |
| --- | --- | --- |
| The cards | ONE LINE, MAZE, RIFT and RIVER start the same large world with one line, each at another place. The OPEN WORLD card goes | Launcher sketch A; the four fill Evo's page exactly |
| The map | The places' names on the map panel that exists: a dim name and an outline until the line reaches the place, then filled. A tap moves the camera there | Map sketch A |
| Earlier names of `--habitat` | `ada-s-line`, `open-world`, `meadow`, `meadow-with-hunters`, `meadow-with-camps` and `settlers` start in the meadow, `maze-with-hunters` in the maze, `rift-with-tools` at the rift | An old link keeps working. The last six were refused since #1199 |
| `--start` and `--after` | Stay. `--start X` picks the card of that place; together with `--habitat` it is still refused. `--after` now ages its card only the first time it is opened | Links and measurements use them. A review note on #1345: the card came back aged each time |
| The stored open world | Leaves the cards; `kinetra_evo --open-world` and its file stay. The launcher's attract mode still shows it, as on `main`, and now starts it itself | As planned; a single grazer would leave the attract scene nearly still |
| HUNTERS in LAB | Every card offers it, with the hunter of the stored open world | Only OPEN WORLD had it, so it would have left the launcher |
| Home's name on the map | HOME where the line began in the meadow, else MEADOW | A line that starts at the rift has no home in the meadow |
| A tap on the map | On a group's dot or inside a place it goes to that point; on a place's name it goes to that place's middle; within 22 pixels outside a place it goes to the nearest place's middle. A drag still looks where it points | The sketch asks that a tap near a small place counts; a dot near a place stays reachable |
| A name without room | Is moved round its place; if no spot is free it is left out | Only seen with the view very far away, where the places are a few pixels wide |
| The river on the map | A box like the others, and a line over the full height once reached | The river has no end |
| Cards of the guide | New `evo.start.*` cards beside the old `evo.habitat.*` | `kinetra_evo` still runs the small habitats |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Four cards on one page without overlap at 390 by 844, 844 by 390 and 1920 by 1080 | `menu_tests.cpp` | dev |
| Each card starts one line inside its own start box in `Habitat::regions` | `runtime_tests.cpp`, four seeds | graphics |
| `--after` ages only the card it names, and only the first time | `runtime_tests.cpp` | graphics |
| Earlier names start at their place | `menu_tests.cpp`; five of them run as smoke tests | dev, graphics |
| Home and the four places are in view, the panel is at most half as wide as the screen | `places_tests.cpp`, three sizes, four starts | dev |
| No name overlaps another or leaves the map | The same, also after 300 s and with the view far away | dev |
| A tap within 22 pixels puts the camera inside the place; the fingerprint stays | The same, eight directions and the middle | dev |
| A place fills when the line reaches it, not when the view gets there | The same; its pixels in `presentation_tests.cpp` | dev, graphics |
| The attract scenes still play, move and stay silent | `attract_tests.cpp`, `runtime_tests.cpp` | dev, graphics |
| ONE LINE, RIVER and an old link start on the page without console errors | `web_smoke.mjs` | web |

## What and why

Part of #1204, with #579. This is the last pull request of #1204; the train's pull request into `main` closes both.

- Evo's page has four cards with new pictures, all for the one large world.
- The map names HOME, MAZE, RIFT and RIVER. A tap near one looks there.
- Guide texts, the tour's caption, the capture scenes and the two web tools name the new cards.
- `main` is merged in, so the diff against the train also shows Reversi's #1331 and the engine pointer of #1361.

### What differs from the plan and the sketch

- The sketch draws the river's two fords as light marks on the small map; the built map does not. Its outlines are solid, not dashed. The words under the pictures are longer than in the sketch.
- `--start` stays, as above; #1345 suggested that it could go.
- HUNTERS on every card, the names HOME and MEADOW, the order of what a tap hits, and names that are left out are additions.
- `frame_time.mjs` measures the four cards and four late lives; OPEN WORLD is no longer measured.
- The other captures, the tour's clips and the README pictures still show the old cards; they are refreshed when the user asks.

## Release video

- **Title card** FOUR WAYS IN
- **Plain narration** One world, four places to begin: the meadow, the maze, the rift or the river. The map shows what your family has yet to find.
- **Programmer narration** Each card is the same `Habitat::regions` with another start. The map fills a place from `World::reached`, and a tap moves only the camera: the fingerprint stays the same.

## Verification

Risk level: Full (`verify_impact.py`)

A step into the train gets no build in CI, so these runs are the proof. Linux, four cores, GCC, with `--base origin/integration/evo-1198`:

- `ctest --preset dev -j2 -R '(^kinetra_evo|^kinetra_bench_standard:evo)|(^kinetra_evo_explain:)|(^kinetra_reversi(_perft|_ladder)?:)|(^kinetra_reversi_(play|thinking):)|(^kinetra_menu:)|(^kinetra_launcher:)|(^kinetra_capture)|(^kinetra_verify_impact$)'`: **1132 of 1132 pass** on 25534349. After it came one word in a card's text and a merge of the train with two Python files (#1370). On the head, `ctest --preset dev -j3 -R '^kinetra_evo_explain:|^kinetra_menu:|^kinetra_launcher:|^kinetra_capture|^kinetra_verify_impact$'`: 313 of 313 pass.
- On the head, `xvfb-run -a ctest --preset graphics -j2 -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:(settings pause toggle|SCENARIOS in demo))|(^kinetra_reversi_graphics:|^kinetra_smoke:reversi$)|(kinetra_graphics|kinetra_smoke:launcher)|(^kinetra_graphics:(Evo starts|Evo'"'"'s one line|an Evo card|.*alone)|^kinetra_smoke:(demo|dotio|i4sim|evo|reversi)$)|(kinetra_capture_smoke)|(^kinetra_capture_flash:)|(^kinetra_capture_motion:)'`: **137 of 137 pass**.
- On the head, `cmake --build --preset web` (Emscripten 7.0.3), `tools/release/package_web.sh build-web dist`, `web_smoke.mjs dist --site`: **37 of 37 pass**; `web_store.mjs build-web`: pass. On 25534349, `node build-web/kinetra_dotio_agent_check.js` and `node build-web/kinetra_evo_world_check.js`: pass.
- On 55a3f190 (the fix after the tester, one function in `map.cpp`): `kinetra_evo_explain:` and `kinetra_menu:` 240 of 240, the graphics cases of Evo and `kinetra_graphics:` 101 of 101, clang-tidy and `-Wshadow` on `map.cpp` clean. The web build was not repeated after it.
- On a6e53be5 (after the review): the dev selection of `verify_impact.py --base 55a3f190` 990 of 990, its graphics selection 126 of 126, `tidy_changed.py` and `-Wshadow` on the changed files clean. The capture scene `evo-explain-camp`, run alone with `kinetra_capture`, finds its camp after 90 simulated seconds and writes its picture. The web build was not repeated; `web_smoke.mjs` only got a new run name and `node --check`.
- `python3 tools/tidy/tidy_changed.py --base origin/integration/evo-1198`: 29 runs, clean (25534349).
- `clang++ -fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the 25 changed `.cpp` files (25534349): 24 clean. `labs/reversi/tests/session_tests.cpp` gives three `-Wshadow` errors; it comes unchanged from `main` (#1331) and is not touched here.
- clang-format, `make_cards.py --check` for the five labs, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`: clean on the head.
- Looked at, in the web build: Evo's page at 1920 by 1080, the map at 390 by 844 and 1280 by 800 after 200 s, the map from the rift, and a tap on RIFT, beside the sketches.
- Not run: the rest of the engine's and the labs' tests, Windows, macOS, the whole tour, a real phone.

### Frame time

`frame_time.mjs` with the same five starts for both builds (`--start` and `--after`), 390 by 844, processor slowed 4 times, 8 s a run. The train before this step (ff305ac5) and this branch (25534349) were measured in turns. The middle of three rounds, with the lowest and the highest, in ms:

| World | Train: median | This branch: median | Train: 95th percentile | This branch: 95th percentile |
| --- | --- | --- | --- | --- |
| Meadow start | 4.3 (4.1 to 4.5) | 4.3 (3.8 to 4.7) | 6.3 (5.8 to 6.4) | 6.3 (5.9 to 7.5) |
| River start | 4.5 (4.5 to 4.6) | 4.3 (3.7 to 4.8) | 6.8 (6.7 to 7.0) | 5.8 (5.7 to 7.6) |
| Meadow, 1200 s, seed 3 | 8.2 (7.2 to 8.3) | 7.4 (7.4 to 8.8) | 11.8 (11.3 to 12.8) | 11.6 (11.5 to 11.7) |
| The same, zoomed out | 26.3 (25.1 to 28.6) | 27.9 (23.1 to 28.4) | 33.1 (32.9 to 34.3) | 34.0 (32.7 to 34.4) |
| Maze, 900 s | 4.8 (4.7 to 4.9) | 5.3 (5.3 to 5.8) | 7.4 (7.0 to 8.0) | 8.0 (7.8 to 8.1) |

- **Four of the five show no difference beyond the spread of the runs.** Late in the maze this branch is slower by 0.5 to 0.9 ms in each of the three rounds; the cause was not looked for.
- Five rounds were run. In the last two another job started on the machine and both builds slowed down, so they are left out; there too the maze was slower, by 0.3 and 0.6 ms.
- A slowed processor is not a phone, and these numbers do not compare with #1345's table from CI's machine.

## Review notes

- After the review the launcher prints `Start: <place>`, a group's dot is drawn over a place's name, and the smoke run `evo-river` draws the small river world.
- **Known limit:** `--after` runs its whole time before the first frame. In the web build on this machine the first frame of ONE LINE comes after 0.4 s, with `--after 1200` after 3.3 s and with `--after 3600` after 6.8 s; a phone needs longer. Spreading it over frames is a change of its own.
- With a start at the rift on a phone, the name RIVER covers part of the meadow's outline. The names themselves do not overlap.

### For the user's review

- **From the cards MAZE and RIFT no line builds anything after FIRE**, over 50 seeds and 60 simulated minutes without a player's hand. The lines live on but hardly ever cross the river, where the stone is: 2 of 50 from the rift, none from the maze ([table](https://github.com/SMB-M87/Kinetra-Lab/issues/1206#issuecomment-7946901968)). The texts of the two cards promise no more than that; no rule of the world was changed for it.
- Is the map readable on your phone, and what does FRAME TIMES show?
- The map names a place before your line has reached it. Would you rather be surprised?
- Should the places move with the seed?
- Is ONE LINE still the right name, now that every card starts with one line?
- The untouched menu still plays the world of the four tribes, which no card starts any more. Keep it, or show the large world there?

### For the next worker

- #1205 and #1206: `evo::map_content` gives the map's places, `evo::map_names` lays out their names and `press_map` decides what a tap means; a new mark on the map belongs there. `launcher::evo_cards` and `evo_starts` in `launcher/src/applications.cpp` tie a card to a `Region`.
- Evo's page is full with four cards. A fifth opens a second page, and the test for one page fails.
- A new text in `labs/evo/docs/cards.md` of more than about 95 characters breaks clang-format in the generated `cards.h`, while `make_cards.py --check` passes.
- After `clear_selection()` the camera stays put; while the line is followed, setting `camera.position` has no effect.
- `web_store.mjs` must run from the repository's root: it reads a test scene by a relative path.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoX38qbzNgJAhyBoDD), then [its successor](https://claude.ai/code/session_01PNJvEoScVHQekixLGEZocS) · [tester](https://claude.ai/code/session_01PNJvEoJbHUNttKJ4jEHJem) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
