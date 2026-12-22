# feat(reversi): choose your opponent and color, and the ladder remembers

*Pull request [SMB-M87/Kinetra-Lab#1360](https://github.com/SMB-M87/Kinetra-Lab/pull/1360), merged 2026-12-22 from `feat/1304-reversi-ladder-memory`.*

## What and why

Closes #1304

You can now choose your opponent and your color, and Reversi remembers how far up the ladder you are. A panel beside the board lists the six opponents, the strongest on top, with your games won, drawn and lost against each; a filled mark is an opponent you have beaten. The launcher's card of an opponent shows the same numbers. Results and the last color are saved, so they survive a restart and a reload of the page. Part of #1300.

- **Choosing:** the opponent on the launcher's cards, as before; the color with the button PLAY WHITE or PLAY BLACK under the ladder. On the command line: `kinetra_reversi --opponent strategist --color white`, and the same two options for `kinetra`.
- **New game, Give up, Rematch:** three buttons that keep their place. NEW GAME (or R) says REMATCH once the game is over. GIVE UP works from your first disc on and counts as lost. The end screen says so, shows your games against this opponent, and offers REMATCH.
- **Saved:** `reversi/ladder.json` (the counts) and `reversi/settings.json` (the color), through `kinetra_lab_storage` in `ladder_file.cpp`. The rules' library only knows `Ladder`, `Result` and `Match::give_up`.

**Builds on #1331** (effects, sound, end screen), which is in `main`. What this change does to its files: `end_screen_of` also takes your counts, a given-up game sounds as a lost one, and the color button and GIVE UP follow the rule that a finger counts only in the game in which it went down.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where you choose the color | A button in the game, remembered for the next games. **This differs from the issue's scope,** which names a launch choice for both | On the launcher it would be a second page before every game and twelve stills instead of six. In the game it is one press, by mouse and tap, and you can switch between two games without leaving |
| The ladder's place | In the panel beside the board, in the area the board kept free; sketch below | You see it before, during and after a game, with no extra screen |
| What counts | Finished and given-up games. A game you leave with NEW GAME, the color button or the launcher does not count | The program cannot tell a closed tab from a lost game, so leaving is the same everywhere. It does mean you can walk away from a losing game without a loss |
| When you can give up | From your first disc on | Before that there is no game to lose |
| A broken file | Set aside as `.unreadable` and counting starts again; a file of a newer version is never written over, and results then count until you leave for the menu | As Dotio's records |
| A result that cannot be saved | It counts on the ladder until you leave for the menu, is saved with the next result that can be, and the end screen says so. A data folder that throws counts as one that refuses | A full disk or a locked folder costs the saving, not the game |
| Two windows at once | A result is added to what the file says at that moment | Neither window erases the other's results |

**Sketches,** in `docs/sketches/1304/`: A, the ladder beside the board, is built (`built-desktop.png`, `built-phone.png`). B asks the color on a second launcher page (`sketch-b-desktop.png`). C is a ladder screen of its own before every game (`sketch-c-desktop.png`). B and C each add a screen between you and the board.

## Release video

- **Title card:** Climb the ladder
- **Plain narration:** Six opponents, each a little smarter than the one below. Beat one and its mark fills in, and it stays filled when you come back.
- **Programmer narration:** Film `kinetra_reversi --opponent greedy --color white --seed 4`. The counts live in one small JSON file, `reversi/ladder.json`, that a reload of the page reads back.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

On the merge with `main` (engine 60d7928, #1331 included), with the tester's nine tests and those of the review's two rounds:

| Check | Result |
| --- | --- |
| `ctest --preset dev`: Reversi (rules, play, arguments), the menu, the launcher's arguments, capture, impact table | 379 passed |
| `ctest --preset dev`: perft, the tournaments, SOLVER's sliced search (`slow`, `soak`) | 6 passed |
| `ctest --preset graphics`: Reversi's drawing, the launcher, the smokes of all labs but Skatepark, impact table | 65 passed |
| `tidy_changed.py`, the files that differ from #1331 | 30 runs, clean; the files changed after that checked again, clean |
| clang-format, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `make_cards.py --check` | Passed |
| Web build, Windows | Not run here; CI |

What the tests cover: whole games in both colors counted once each and read back by a second session; a page reload with a fake browser storage; eight kinds of broken file, a newer one and a full store, whose results reach the file with the next one that is saved; a data folder that throws on a write or a read, in a game and on the launcher's cards; the color button and GIVE UP by mouse and tap at 1280 x 800, 390 x 844, 320 x 568 and 844 x 390; a game that ends in the very frame R starts the next; a given-up game on the end screen, with one lost sound and a rematch in the same color. Looked at: the panel at those four sizes and 700 x 700, the end screen of a given-up game, and the launcher's cards on a desktop and a phone.

Looked at after the review: 390 x 664 and 375 x 553 (phone browsers with their bars), 768 x 1024 and 800 x 900, with a folder that cannot be written.

**Limits:** where the whole ladder would cost the board more than a fifth of its side, it shows only the line of the opponent you play: 375 x 553 and 700 x 700, for example. No window from 320 x 568 up shows less than that line, and a test over the drawn panel checks that all seven lines show wherever there is room for them. The launcher itself still does not start when its own `settings.json` cannot be read; that was so before this change (#1371).

## Review notes

- The launcher's six stills still show the old single NEW GAME button; pictures are refreshed only when the user asks.
- The texts of MY DATA and the *Data folder* cards of the other labs still name only Dotio's records. Reversi's own card says "results"; the others are left out to keep the change in `launcher/` small: #1369.

### For the next worker

- **#1307, saving whole games:** a `Match` is its settings (seed, opponent, color), its moves and `given_up()`. Give each game an entry of its own, such as `reversi/games/<time>.json` with a `Budget`, as Dotio's replays, and use `Opponent`'s `key` and `side_key` for the names. Leave the counts in `reversi/ladder.json`, so that trimming old games never changes them. Unknown fields in that file are ignored when read, but dropped at the next write.
- `ReversiSession::keep_end` is the one place that sees a game end, once per game; save the game there.
- #1306 and #1307 share `Layout::insight` with the ladder, which takes the top seven lines of it (147 of about 590 pixels on a desktop).
- After an edit of `cards.md`, run clang-format with `--dry-run` on `cards.h`: a sentence over about 95 characters makes it fail.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpnu9UH3VbHP38CkHo) · [tester](https://claude.ai/code/session_01PNJvEmbd9qmG3ncFtLvA1d) · [reviewer](https://claude.ai/code/session_01PNJvEkRUwYkir2G31ESUha) · [manager](https://claude.ai/code/session_01PNJvEn5G5LiS4FE3h5FQGW)

Effort: 138.5k tokens written (≈ 213 pages) · 35.6M read · $14.06 at 2026-12 prices, 11:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpnu9UH3VbHP38CkHo","role":"worker","written":138502,"read":35624970,"usd":14.06,"model":"opus","at":"2026-12-22T11:32:21Z"} -->

https://claude.ai/code/session_01PNJvEpnu9UH3VbHP38CkHo

---
_Generated by [Claude Code](https://claude.ai/code)_
