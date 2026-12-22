# feat(evo): a run ends with a card, won or lost (#1206)

*Pull request [SMB-M87/Kinetra-Lab#1376](https://github.com/SMB-M87/Kinetra-Lab/pull/1376), merged 2026-12-22 from `feat/1206-evo-run-end`.*

Part of #1206, with #1007. The train's pull request into `main` closes both.

Seen by the user: https://claude.ai/artifact/QyFooiQhsheCepJ2bAb3uk#q2-a on 2026-12-21 (option A)

## Problem

A world of one line had no end. The family built its field or died out, and the world went on, or stood empty, without a word. The player never learned whether the run went well, how long it took or what to try next.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A win (user, 2026-12-22) | The first FIELD from ONE LINE and RIVER; the family reaching the river from MAZE and RIFT | Measured: no line of 50 laid out a field from the maze or the rift within an hour, and all of 20 reached the river |
| A loss (user, 2026-12-22) | No living grazer; hunters do not count | Hunters are no part of the family |
| The next run (user, 2026-12-22) | AGAIN after a win takes the next seed, TRY AGAIN after a loss keeps the seed | After a loss, only the player's hand can change the outcome |
| BEST TIME (user, 2026-12-22) | Left out, and no record is saved | Without a record the card needs no new saved data |
| "Reaching the river" | The world's own `reached` event: a grazer has the river in sight | It is the rule the map and the log already use |
| Where the end is decided | In `Application`, in the tick it happens; a win goes before a loss in the same tick | The same tick at every speed; the logic stays headless and `World` does not change, so no fingerprint moves |
| Who stops | Only a played session. A film (`--record`), a capture, the agent channel's headless run and a replay run on | `Application::stop_at_end` is off by default, and the session leaves it off when it runs every due tick |
| CART and MINE | On the card only | The top bar has no room on a phone |
| LOOK IN LAB | The world runs on in LAB, the card waits in PLAY with the first ending | LAB is for looking on; one run has one ending |
| The three buttons | One row, also at 360 wide, where the picture stacked them | They fit with their 44 pixel touch areas, so Kinetra's `EndRow` serves |
| A world loaded after its first field | Not won by that field, so where the field is the goal it can only be lost | The player did not play it |
| Which worlds end | Only a world of one founder without rescue (`has_ending`) | A river or a large world of several families is no single line; a world from `--load-world` has the lab's rescue, so it has no ending |
| A step from before a world was loaded | Its time without a generation; CHILD and CART say EARLIER | The world keeps the events' times, not the generation, and CHILD and CART have no event |
| Rules changed in LAB | Stay in AGAIN and TRY AGAIN, as in RESTART; the cards say so | The player changed them on purpose |
| A world loaded without a living grazer | No card | No run of this player ended there |
| CART on the card | Read from the world's count of carts, as CHILD from its births | A cart tells no event, and a new one would change every stored world and its fingerprint |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The end falls in the tick of the first field, equal at one tick and at a hundred a frame | `run_end_tests.cpp` | logic |
| Lost with hunters alive; won from the rift at the river; many families have no ending | `run_end_tests.cpp` | logic |
| The lineage equals a separate count of births and deaths | `run_end_tests.cpp` | logic |
| Without the stop, the world equals a world alone, by fingerprint | `run_end_tests.cpp` | logic |
| AGAIN and TRY AGAIN: seeds, also from a loaded world | `run_end_tests.cpp` | logic |
| A craft without a name is "a thing" (#1007) | `ladder_tests.cpp` | logic |
| Card and buttons fit at 360x800, 390x844, 412x915, 844x390 and 1280x800 | `end_screen_tests.cpp` | session, no window |
| Space, Enter, gamepad A, click and tap; the lock; nothing reaches the world behind | `end_screen_tests.cpp` | session, no window |
| LOOK IN LAB, LAUNCHER, the settings and `?` over the card; an explain card for every part | `end_screen_tests.cpp` | session, no window |
| Gold in the tree after a win, the red cross after a loss | `presentation_tests.cpp` | graphics |

## What and why

A run of one line now ends in PLAY. The world stands still, its last picture stays for a second, and Kinetra's end card opens: what was won or lost, time, generations, most alive and seed, the ladder with the time and generation of each step, and the family tree (at most 12 generations by 9 creatures; the living branches in gold, after a loss a red cross at the last shown creature to die). AGAIN or TRY AGAIN, LOOK IN LAB and LAUNCHER are its buttons; Space, Enter, gamepad A or a press beside the buttons starts the next run.

`Lineage` keeps the family from the births and deaths of the world, `RunEnd` is the ending with what the card shows, `EndCard` draws it. The pointer moves to Kinetra's `main` with SMB-M87/Kinetra#753 (the table and the tree in rows). #617 stays open.

How often a run ends within 60 simulated minutes when nobody helps, seeds 1 to 20 per start:

| Start | Won | Died out | Neither |
| --- | --- | --- | --- |
| ONE LINE | 17 (FIELD) | 2 | 1 |
| RIVER | 15 (FIELD) | 2 | 3 |
| MAZE | 20 (river) | 0 | 0 |
| RIFT | 20 (river) | 0 | 0 |

## Release video

- **Title card:** A run has an end
- **What to film:** ONE LINE with seed 2, the last ten seconds before 5:42 and then the card: Dara's line lays out its first field, the world stops, and the tree shows which children's families still live. Then ONE LINE with seed 5 to 4:25 for a loss. A film runs past an ending on purpose, so filming the card needs a played session (or a footage patch that leaves `stop_at_end` on).
- **Plain narration:** Every family now has an ending. Lay out the first field and you have won; lose the last one and the card shows how far they came. In the tree, gold leads to everyone still alive.
- **Programmer narration:** The ending is decided inside the tick, so a run ends in the same tick at any speed. The family tree comes from births and deaths the world already reports; the world itself did not change.

## Verification

Risk level: Full (`verify_impact.py`)

A step into the train gets no build in CI, so these runs are the proof.

On 611cd9ce, which holds the train with #1372, with `--base origin/integration/evo-1198` on Linux with GCC: `dev` 907 of 907 and `kinetra_menu:` 118 of 118; `graphics` 72 of 72 and the launcher's `kinetra_graphics:` 34 of 34; clang-format, `tidy_changed.py`, docs, copies, comments, logic IO and math check clean. The web build and Kinetra's own selection were not repeated on it.

On 97c2ee10, after the review, with `verify_impact.py --base 80ffd7fd`: its `dev` selection 847 of 847, its `graphics` selection 73 of 73, `tidy_changed.py` 12 runs clean, Clang's `-Wshadow -Wconversion` clean on the 11 changed `.cpp` files. Not run on it: the web build, `kinetra_menu:`, the rest of `graphics`, Kinetra's own suite.

On 80ffd7fd, after the tester: Evo in `dev` 835 of 835, `kinetra_menu:` 118 of 118, all of `graphics` 357 of 357, `tidy_changed.py` clean. A trial merge of `main` (96cfed59) into 611cd9ce, not pushed, ran all of `dev` (2770) and `graphics` (359): 21 `kinetra_i4sim_pressure:` tests failed there on a relative path from this machine's compiler cache, and pass when compiled without it.

Before that merge, local, GCC 13 and Clang 18 on Linux, on 60efc50f, with Kinetra e02f8fe1:

| Check | Result |
| --- | --- |
| The `dev` selection (Evo, its cards, capture, the end card's users, `kinetra_math_check`) | 897 of 897 passed; the cases of this change again after the last two commits |
| The `graphics` selection (Evo, its smoke, the launcher's cases that drive a lab), offscreen with software Mesa | 69 of 69 passed |
| The `web` build, `web_smoke.mjs --site`, `kinetra_evo_world_check.js` | Built without errors; 37 passes, no failure; every stored world goes on |
| `tidy_changed.py`, `clang++ -fsyntax-only -Wshadow -Wconversion -Wsign-conversion -Werror` on the changed files | Clean |
| clang-format, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_math.py`, `check_logic_io.py`, `make_cards.py --check` | Clean |
| Pictures of a win and a loss at 360x800, 390x844, 844x390 and 1280x800 | Looked at; the text and the buttons fit |

Kinetra's own selection for the moved pointer: 1430 of 1430 in `dev`, 248 of 248 in `graphics`.

Not run: Windows, the sanitizers, a real phone or gamepad. For the user to try: how the card feels after a run on a phone.

## Review notes

- #1007: a run now prints its first cart ("First cart made at 431.82 s"), read from the ladder because a cart writes no event. A craft without a name is no longer called a hut, so both of its *Done when* points hold.
- The end card's row of buttons is built in Dotio and in Evo; #1382 moves it to Kinetra.
- In the picture of a loss (ONE LINE, seed 5) the creature in the middle is the night's only hunter: it caught the last grazer in the tick the run ended.
- *Beside the buttons* includes the PLAY and LAB switch and STATS, which stand dimmed behind the card: a press there starts the next run. SETTINGS and `?` keep working.
- The picture's button "AGAIN · A NEW MAP" says AGAIN here: in the large world the places lie the same on every seed.
- In LAB the world runs on at once; there is no control to pause it there, and none was added.

### For the next worker

- `Rung` has 8 values now, but `rungs_of()` still returns the 5 or 6 of the top bar; `card_rungs_of()` adds CART and MINE.
- The ending is taken from `Application::run_end()`; `ended()` is true only when the session asked for the stop and PLAY is shown.
- The wiki needs: Evo's guide (the card and its keys, EARLIER for a loaded world, the rules of LAB that stay); on the redesign page *How a run ends* as built, and the "Planned" rows of the family tree and the end screen set to built.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoX38qbzNgJAhyBoDD), then [its successor](https://claude.ai/code/session_01PNJvEoScVHQekixLGEZocS) · [tester](https://claude.ai/code/session_01PNJvEpfDoAXqtZfB2V13Mu) · [reviewer](https://claude.ai/code/session_01PNJvEpPvYSBxGCs9VHVwux) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
