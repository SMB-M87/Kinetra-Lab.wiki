# docs(dotio): split Dotio's guide into guide, cards page and test guide

*Pull request [SMB-M87/Kinetra-Lab#857](https://github.com/SMB-M87/Kinetra-Lab/pull/857), merged 2026-12-11 from `docs/842-dotio`.*

## What and why

Part of #842: step 5 of the plan in #848, Dotio, by the pattern of step 4 (#855). Dotio's guide was 1,124 lines, 700 of them card blocks and 180 of them dated measurements; a newcomer now reads a 251-line guide that teaches, and the cards and logs each have a home of their own.

- **Cards** (`labs/dotio/docs/cards.md`, new): the 98 card blocks moved unchanged, headings up one level (`###` → `##`, the anchors kept), with the debug menu's table, its ENEMIES and SPAWNING tuning and its SYSTEMS text under "The debug menu". The AI states section there keeps one sentence and a link to the guide.
- **Guide** (`labs/dotio/README.md`) by the plan's outline: intro with `dotio-clip.gif`; Concepts with Legacy pixels shortened; **Start** (launcher, flags, seed, `--inspect`) and **Controls** (inputs and one touch line) out of "Launch and controls"; **On screen** as a short flow (tour, hints, memory) with the cards linked; Structure kept; How it works as A frame and its ticks / Residency and population / **AI states** (a `stateDiagram`, the table kept, and the colors and glyphs from the cards section) / Navigation, passing and wander / **Pursuit search** (a flowchart and the level table) / Combat and difficulty / Seeds; Invariants link `labs/README.md#its-look-is-its-theme` and `#determinism` and keep only Dotio's own; Changing kept; Tests as a summary with the commands; Open points one list; Provenance.
- **Tests** (`labs/dotio/tests/README.md`, new): suites, running, metamorphic relations, experiments with Paths, Game search baseline, The pursuit search against the baseline and Levels 3 and 4, each with one latest result and the decisions settled with the user.
- **History** (`docs/wiki/Dotio-measurement-history.md`, wiki outbox): the method table and per-difficulty table of Paths, the baseline tables and the spread analysis, the pursuit search's gate table, and the levels 3 and 4 table with its findings, unchanged.
- **Inbound links** redirected: `tools/bench/README.md`, `docs/performance.md`, `.agents/README.md`, the root README, `docs/media/README.md`, `docs/launcher-overlays.md` (Dotio's rows now on its cards page).
- **Code-side** (allowed by the brief): `ci.yml`'s Dotio `make_cards` path and comment, and `labs/dotio/src/cards.h` regenerated in its own commit (5626027).

## Verification

Docs level (`verify docs`), on 6e84945:

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: exit 0; it lists the moved text as "removed" and still named in the new pages, as expected.
- `python3 -B external/Kinetra/tools/make_cards.py --root . --out labs/dotio/src/cards.h --namespace dotio --function dotio_cards labs/dotio/docs/cards.md --check`: `cards.h matches 98 card(s)`.
- **cards.h differs only in source strings.** The diff of 5626027 is 98 lines out and 98 in, one per card. With the old file's `README.md#` replaced by `docs/cards.md#`, it equals the new file:

  ```sh
  diff <(git show 028a59b:labs/dotio/src/cards.h | sed 's#README\.md\##docs/cards.md\##g') labs/dotio/src/cards.h   # empty
  ```

- `clang-format --dry-run --Werror labs/dotio/src/cards.h` (23.1.5): clean, the longer source strings included.
- `origin/main` merged in before the push (no new commits since dfebd83; #845 has not landed yet).

## Review notes

- **For the reviewer (narrow task):** the card blocks moved unchanged (compare `README.md` lines 84–793 at `dfebd83` with `docs/cards.md`: only `###` → `##`, the AI states intro, and the debug-menu text from "Launch and controls" with its link depth fixed); `cards.h` differs only in source strings; nothing that reads a card's source points at the old place.
- A card's source is not shown to the player: `explain_tests.cpp` and the presentation read cards by id. Code comments in `session.cpp`, `menu.cpp`, `explain_tests.cpp` and `presentation.h` still say `labs/dotio/README.md, "On screen"` or `"AI states"`; both sections still exist in the guide and point on, and code edits are outside this step.
- `tools/capture/shorts/v0_2_0/short03.py` quotes the guide at render time (`cut.py check`, not CI). The AI-state quotes still hold (the table and the "five state types" sentence stayed); `"ACTIVE AGENTS, AI STATES"` now lives in `docs/cards.md`, so a re-render of that past short would need its path changed.
- The debug menu's STRENGTH row says "0 to 2" while the pursuit search has levels 0 to 4; kept as it was (a content fix, not a move).

**For the next worker (steps 6 and 7):**

- The split is three scripts' worth of work: build `docs/cards.md` from the card line range, rebuild the guide from line ranges of the old README, and relink moved text with `os.path.relpath` from the old directory to the new one (anchors of the test guide's sections → `tests/README.md#…`, others → `../README.md#…`). Asserting each source line's first words catches drifting line numbers.
- Grep `<lab>/README.md#` for inbound anchors and also `docs/launcher-overlays.md` (its "rows of each application" sentence) and `tools/capture/shorts/*/short*.py` (quotes checked at render time). Demo's link in `launcher-overlays.md` still points at its README, not its cards page.
- Run `clang-format --dry-run --Werror` on the regenerated `cards.h`: each source string grows by 4 characters (`docs/cards.md` against `README.md`).

Sessions: [worker](https://claude.ai/code/session_01PNJvEnQjbarPYPwX5fBqCW) · [manager](https://claude.ai/code/session_01PNJvEmpY3b6gPCuGTcqPKi)

Effort: 38.9k tokens written (≈ 60 pages) · 10.1M read · $3.85 at 2026-12 prices, 18:20 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnQjbarPYPwX5fBqCW","role":"worker","written":38930,"read":10135584,"usd":3.85471468,"at":"2026-12-11T18:20:08Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
