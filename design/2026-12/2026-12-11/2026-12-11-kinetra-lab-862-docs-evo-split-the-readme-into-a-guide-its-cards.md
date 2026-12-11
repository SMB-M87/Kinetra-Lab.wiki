# docs(evo): split the README into a guide, its cards page and option pages

*Pull request [SMB-M87/Kinetra-Lab#862](https://github.com/SMB-M87/Kinetra-Lab/pull/862), merged 2026-12-11 from `docs/842-evo`.*

## Decisions

The plan's step 7 ([#848](https://github.com/SMB-M87/Kinetra-Lab/pull/848)) decided the shape; these are the choices it left open.

| Decision | Choice | Why |
| --- | --- | --- |
| Sentences the v0.2.0 shorts quote | Stay in the README, unchanged: the intro, the attractor and diligence rows, `teach()`, the meadow's tick, the fire and know-how paragraphs, the ladder sentence and the takeaway, the stored open world and its measurement. So the README keeps a short **Settling** and **The world of the release** section beside "Options at a glance" | `cut.py` checks each quote as a substring of `labs/evo/README.md`; the plan allows a quote to move within its file, not to change |
| Temperament and the evolving mutation rate | To `docs/bodies-and-ecology.md`, under "Genes beside the brain" | They are genes beside the brain, like the body; they sat in the settling section only because jobs read them |
| The index of places (`PointIndex`, the neighbor lists) | Its detail paragraph to `docs/bodies-and-ecology.md#the-index-of-places`; the README keeps "Looking things up by place" | The outline shortens "A tick in the world"; the parting lists belong with the bodies |
| The labs' schools in detail (curricula, matrix, debug layers, flocks, Dotio, i4sim) | To `docs/schools-and-duels.md#the-labs-schools`; the README keeps School, Tribes and the measurement | Shortens "School" as the outline asks; the page already holds the habitats' schools |
| What the window draws (the six bullets, the hand, names) | To the top of `reference.md#what-the-window-draws` ("In short", then "In full"); the README has one new paragraph and the brain clip | The One home table names that page; the plan's "labeled screenshot" needs a capture change, so the README uses `evo-brain-clip.gif` |
| The observatory's text | To the top of `reference.md#observed-runs`; the one example command not yet there joined its Examples | "observing, storing → reference.md" |
| Concepts | 16 core rows in the README after an example grazer, 19 on the option pages | The newcomer test asks about camps, crafts, know-how and the hand; the diligence row is quoted |
| Newcomer test's sources | Widened from the cards pages to the pages in `labs/<lab>/docs/` | The option pages hold the full answers the README now summarizes |

## What and why

Part of #842: step 7, the Evo README. It was 1,532 lines, 63 % card blocks; it is now 450.

- **`labs/evo/README.md`**: a two-sentence intro with the camps clip; Run it with the launcher in three bullets, its screenshot and four commands; Controls with two lines on touch; What you see; Concepts; Structure with the file table grouped by target; How it works with the three overviews, School and A tick shortened, Options at a glance (one line and a link each), Settling, The world of the release, Stored generations and worlds; one invariant "an option that is off changes nothing" with its list; recipes with one line for each that moved; the test commands (now with `kinetra_evo_explain_tests`); open points in six groups.
- **New pages under `labs/evo/docs/`**: `cards.md` (the 132 card blocks, unchanged, headings one level up), `habitats.md`, `minds.md`, `bodies-and-ecology.md`, `settling.md`, `schools-and-duels.md`. Each opens with what it is for and links back.
- **Moved elsewhere**: the test table to `tests/README.md#areas`; the window's bullets, the hand and names to `reference.md#what-the-window-draws`; the observatory's paragraphs to `reference.md#observed-runs`.
- **Shared text replaced by links**: touch, its look is its theme, determinism and the make_cards command now link `labs/README.md`.
- **Open points**: the 22× speed point is out (it contradicted the 36× one, which matches `findings.md`; its next steps of #649 joined the 36× point); the "window stands still at school" point is out as stale (AT SCHOOL exists); "Release preparation brings each school back to eight" is out as a duplicate of the release's-world point and of the advance paragraph in `schools-and-duels.md`.
- **Inbound links**: `docs/launcher-overlays.md` (debug menu → cards page), `tools/evo_observe/README.md` (→ `reference.md#observed-runs`), `reference.md`, `tests/README.md`, `docs/releases/v0.2.2.md`.
- **Code**: `ci.yml`'s Evo make_cards path; `cards.h` regenerated in its own commit; `labs/shared/include/kinetra_lab/session.h:55` now says the cards come from the cards page.

## Verification

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve, wiki names free.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: exit 0 (moved text listed as removed).
- `make_cards.py ... --check` for all four labs: match (Evo: 132 cards).
- The normalized `cards.h` diff is empty:
  `diff <(git show 43c6654d:labs/evo/src/cards.h | sed 's|labs/evo/README.md#|labs/evo/docs/cards.md#|') labs/evo/src/cards.h` prints nothing.
- `clang-format --dry-run --Werror` on `cards.h` and `session.h`: clean.
- Every `quote=("labs/evo/README.md", …)` in `tools/capture/shorts/v0_2_0/` is still a substring of the README (checked with the same `in` test as `cut.py`).
- Merged `origin/main` (#861) in before the push; checks rerun after the merge.

## Review notes

**Reviewer's narrow task:** the card blocks moved unchanged; `cards.h` differs only in its source strings; nothing that reads a card's source points at the old place; and the newcomer test keeps every answer (below).

**The newcomer test** (`docs/releases/newcomer-test.md`), where each answer now stands:

| # | Question | Answer |
| --- | --- | --- |
| 1 | What is Evo, how to start | README intro and Purpose; Run it (launcher bullets, `kinetra --variant evo`, commands) |
| 2 | The habitats and their laws | README Run it, the PLAY bullet; each law on `docs/cards.md#the-worlds`; in full `docs/habitats.md` |
| 3 | Grazer, hunter, where brains come from | README Concepts (Role, Brain, Lesson, School, Founder) and What you see |
| 4 | The camp, how it begins, its fire | README Concepts (Camp) and Settling (the founding line and the fire paragraph) |
| 5 | The crafts, order, what each makes | README Settling: the ladder sentence and one clause per craft; costs in `docs/settling.md` |
| 6 | Know-how, learning and losing it | README Concepts (Know-how) and Settling's know-how paragraph |
| 7 | The brain panel | README What you see; `docs/cards.md#a-creature-up-close` |
| 8 | The hand | README Controls (right click, 1 and 2) and Concepts (Hand); `reference.md#what-the-window-draws`; `docs/cards.md#the-hand` |
| 9 | The statistics, the tribes' colors | README What you see and School's Tribes paragraph; `docs/cards.md#the-statistics` |
| 10 | Explain mode | README What you see (explain paragraph and the tour) |
| 11 | Where a rule lives | README How it works, "Where each rule lives" (unchanged) |
| 12 | A new habitat, failing tests | README Changing this module ("A new law", "A new habitat"); in full `docs/habitats.md#changing-the-habitats` |
| 13 | A new craft | README Changing this module ("A new craft or custom"); in full `docs/settling.md#changing-settling` |
| 14 | Determinism, fingerprints | README Invariants ("Deterministic", the off rule) and Changing ("A change of the meadow's rules") |
| 15 | Measuring across seeds, findings | README Run it (`--seconds 300 --report 30`), Options at a glance (`observe_seeds.py`), Purpose (findings) |

**Text written new** (not moved): the README's intro cut and "After school the creatures live", the three launcher bullet leads, the touch lines, the What you see paragraph, the example grazer before Concepts, the per-target lines over the file tables, Options at a glance, the founding line and the craft clauses in Settling, the line over The world of the release, the off-rule invariant, the theme and determinism bullets (shortened), three recipe lines, the Tests line, the open-point group headings, and each new page's intro.

**Code comments that cite a moved README section by name** (unchanged, apart from `session.h:55`): `labs/evo/src/presentation/session.cpp:43`, `labs/evo/src/application.cpp:439`, `labs/evo/include/evo/presentation/presentation.h:400`, `labs/evo/include/evo/configuration.h:51` and `labs/evo/tests/explain_tests.cpp:1` cite "On screen" (now the cards page and What you see); `labs/evo/src/main.cpp:378` cites "(README)" for the imitation rate, now in `docs/minds.md`. No card source is shown to the player; the explain tests read cards by id.

**For the next worker** (step 8, Evo's side pages):

- `reference.md#what-the-window-draws` now opens with "In short" (the README's old bullets, the hand and names) above its own "In full" paragraphs; they overlap, so merge them there.
- `tools/capture/shorts/v0_2_0/*.py` quotes thirteen sentences from `labs/evo/README.md`; they stay in the README's Concepts, School, A tick, Settling and The world of the release sections. Do not move those.
- The split was scripted (not committed): it read `git show HEAD:labs/evo/README.md`, found each paragraph by its first words, and relinked by an anchor map of every new page, so a fragment link lands where its heading now is.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmGbRvxWBApnasFLk6) · [manager](https://claude.ai/code/session_01PNJvEmpY3b6gPCuGTcqPKi)

Effort: 71.4k tokens written (≈ 110 pages) · 16.2M read · $6.11 at 2026-12 prices, 19:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmGbRvxWBApnasFLk6","role":"worker","written":71415,"read":16189167,"usd":6.11172352,"at":"2026-12-11T19:46:39Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
