# feat(evo): hover cards with live values, and units for the last numbers (#629 step 4)

*Pull request [SMB-M87/Kinetra-Lab#803](https://github.com/SMB-M87/Kinetra-Lab/pull/803), merged 2026-12-11 from `claude/629-hover-cards`.*

## Problem

Step 4 of the plan of #629 ([comment](https://github.com/SMB-M87/Kinetra-Lab/issues/629#issuecomment-7611098715)): hovering a creature or a camp in explain mode should say what that object holds now, and every number left of the old HUD text needs a label, a unit and a card. The kit's explain cards are static text from the docs, so a card had no way to carry a creature's energy.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where live values enter | `kinetra_lab::Guide::frame` takes an optional `LiveCard`: called with the top-most entry under the pointer and its index while explain mode is on, it returns that entry's card with values; for that frame the guide looks cards up in a catalog with the live card first | No Kinetra change: the kit's `explain_mode()` takes any `CardCatalog`, first id wins. The card id stays the docs' card, so the explain check (`unexplained()`) and the resting delay are unchanged |
| Which entries are live | `explain_screen()` lists, with an optional `std::vector<LiveObject>`, the creatures' bodies and every piece of a camp (ground, shelter, field, pile, hearth, fire, huts, kiln, mine, engine, carts) by registry index | The pointer is on "the camp" wherever it is on one of its pieces; a creature's carried things keep their own cards |
| The card's text | The docs' card, with `live_values()` as a first paragraph of `what` | Title, why and try stay the docs' own; the values read first |
| Creature values | name (if named), role and tribe of origin, generation, age of lifespan in s, energy of `energy_limit`, what it carries (wood, stone, a cart), and in a settling world the crafts it knows | As the plan names: tribe, age, energy, what it carries |
| Camp values | tribe of origin, fire burns / hearth cold / no hearth yet, store of wood and stone (and metal once a kiln stands), crafts made there (`Camp::shows`) | As the plan names: tribe, fire, store, crafts |
| Cost | The catalog with the live card is built only while explain mode is on and the pointer is on a live object | 124 cards copied once a frame then, nothing otherwise |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A camp's hut and the carrying grazer, hovered in explain mode, show their own card with their values, and the docs' text after them | `kinetra_evo_explain_tests`, "a camp with every craft…", subcase "hovering the camp and the grazer in explain mode shows their cards with live values (#629)" | dev |
| A live card replaces the catalog card only that frame, and the guide passes the entry's index | `kinetra_lab_guide_tests`, "a live card replaces its catalog card for the element under the pointer, that frame only" | dev |
| Nothing on screen lacks a card in every world | the existing explain tests | dev |

## What and why

Closes #629

Hovering a creature in explain mode now names it with its tribe, generation, age, energy, what it carries and the crafts it knows; hovering any piece of a camp names its tribe, its fire, its store and the crafts made there. The statistics lines got their units: GENERATION mean and highest, mean ENERGY out of the most a creature stores, DILIGENCE as a mean percentage.

**The open question: which numbers stayed on screen, and why.**

- **The census panel** (step 1): tribes with their grazers and share, crafts, hunters, food, births and deaths per minute. The numbers a newcomer reads first: who is winning, and whether the world grows.
- **The statistics lines**, each with its card: TIME in seconds with the births and deaths since the start and the SEED (a run is repeatable by its seed, and these totals are what the observatory measures); GENERATION mean and highest with mean ENERGY of the limit, callers and catches (how far the lines came, and how well fed they are); in a settling world the camps line (what was built) and mines; in the rift the gate's damage of twelve; with tools the stones and wedges. They stayed because each answers a question the census does not, and they are the numbers the findings and the release videos quote. They moved nowhere new: the panel above them carries the overview.
- **The population graph and the chronicle feed** (steps 3 and before): the trend and the history, with simulated seconds.
- **Gone into hover cards**: everything about one creature or one camp. Those numbers matter only for the object you look at, so they show where you look, in explain mode, instead of on a line.

## Release video

- **Title card** Hover to read a creature
- **Plain narration** Turn on explain mode with the question mark and rest the pointer on a grazer: its card says which tribe it belongs to, how old it is, how much energy it holds and what it carries. Rest it on a camp and the card says whether its fire burns and what lies in its store.
- **Programmer narration** The explain cards are text from the README, compiled in. A live card is that same card with the object's values of this frame on top: the session lists which registered shapes are creatures and camps, and the shared guide swaps in the live card for the one under the pointer.
- Film: `kinetra_evo --open-world` (the stored open world, settling), explain mode on, rest on a grazer that carries wood, then on a camp with a fire.

## Verification

- `cmake --build --preset dev` and `ctest --preset dev-fast -R '(^kinetra_evo_explain:)|(^kinetra_evo)|(^kinetra_i4sim_explain:)|(^kinetra_demo_explain:)|(^kinetra_dotio_explain:)|(^kinetra_lab:)|(^kinetra_lab_guide:)'`: 466 of 466 passed
- `cmake --build --preset graphics` and `ctest --preset graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_lab_guide_graphics:)'`: 41 of 41 passed
- clang-format 23 `--dry-run --Werror` on the changed files: clean. `tools/tidy/tidy_changed.py --base origin/main`: 7 runs clean
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`, `make_cards.py --check`: pass.

## Review notes

- Look at `Guide::frame` in `labs/shared/include/kinetra_lab/guide.h` (the live catalog) and `live_values()` with the `LiveObject` listing in `labs/evo/src/presentation/presentation.cpp`.
- `crafts_in_words()` shares the craft words with `chronicle_feed()`, which now uses the same constant.

**For the next worker**

- The kit's cards are static; `Guide::LiveCard` is the way to put values in one, for any lab. Its id must be a catalog card, so the explain check stays meaningful.
- The build directory is `build-dev`, not `build/dev`; a fresh session's submodule needs `git -C external/Kinetra fetch origin <sha>` when `submodule update` says "not our ref".

Sessions: [worker](https://claude.ai/code/session_01PNJvEp4Ja8XEmTXj6fTruT) · [manager](https://claude.ai/code/session_01PNJvEo8RrJ92Lj3fMsmmQJ) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 76.7k tokens written (≈ 118 pages) · 28.7M read · $9.70 at 2026-12 prices, 08:14 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp4Ja8XEmTXj6fTruT","role":"worker","written":76651,"read":28735152,"usd":9.7,"at":"2026-12-11T08:14:22Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
