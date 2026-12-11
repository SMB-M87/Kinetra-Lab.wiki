# feat(evo): a creature up close explains itself (#643 step 2)

*Pull request [SMB-M87/Kinetra-Lab#782](https://github.com/SMB-M87/Kinetra-Lab/pull/782), merged 2026-12-11 from `feat/643-step2-creature`.*

## What and why

Part of #643

Step 2 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/643#issuecomment-7607404473), a creature up close. The roast of v0.2.1 (#749) only partly understood the brain panel. Everything a selected creature shows now explains itself: the selection, the debug layers on the creatures, and each part of the brain panel.

- **25 cards** in `labs/evo/README.md`'s "On screen", under a new heading *A creature up close*, compiled into `labs/evo/src/cards.h` (85 cards in all). The cards cover:
  - the selection ring, the reach of its senses, its goal line, the call's listeners and the name beside it;
  - the panel's parts: the panel itself, its title, LOCK/UNLOCK CAMERA, HEARD BY, NAME CREATURE and the line shown while a name is typed;
  - one card per sense group (GOAL, SPEED, HUNGER, NB, ROCK, HUNT, HEAR), plus the hidden units, the weights and their colour rule, FWD, LEFT and CALL, a mind's ATTENTION (the panel and its line in the world) and its TD surprise.
- **The debug layers' drawings** (velocity arrows, sense circles, goal lines, terrain outlines) are registered with the existing `evo.layer.*` cards.
- **`explain_screen`** registers all of this. The brain panel goes where `render` draws it, after the statistics. The circles of the selection and the layers go over the ground's areas and beneath the objects on them; their lines go over the ground and beneath the creatures' bodies (see Decisions). `draw_brain` and `explain_screen` share one layout through `brain_rows`, `brain_state`, `attention_line`, `brain_title`, `heard_by` and `surprise_text`. The drawn pixels do not change.
- **Two tour steps**, inserted before SETTINGS:
  - "a creature up close" follows the grazer nearest the middle of the view and points at its brain panel;
  - SENSES turns that layer on and outlines the followed creature's own circle.
- **One hint:** "Click a creature to see its brain", done at the first selection.
- `Application::follow(id)` selects a creature by id and locks the camera, as a click does. The tour needs it.
- `kinetra_capture` gets the screenshot `evo-explain-brain`, rendered only by name like the labs' explain clips.

**Screenshot:** `kinetra_capture <dir> evo-explain-brain`. A followed grazer in MEADOW WITH HUNTERS, explain mode on, the pointer resting on the NB rows.

![Explain mode on Evo's brain panel](https://github.com/SMB-M87/Kinetra-Lab/blob/56273b412be7a6af72b5d969b8700edc55969efa/evo-explain-brain.png?raw=true)

(The image is on the branch `media/643-step2-brain`, which is not for merging.)

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the layers and the selection register | The circles (SENSES, the listeners' rings, the reach and selection ring) and TERRAIN's outline of a rock, as a rim just outside it, go after the ground's areas (the ground, the land beyond the rift, the patches) and beneath the objects on them (the rift's gate, rocks, walls, food, stones, work sites). The lines (velocity, goals, the call's links, the selected creature's goal and attention) and TERRAIN's outlines of walls and squares, as their four edges, go over the ground and beneath the creatures' bodies. The followed creature comes first. This departs from `render`'s order, which draws them over everything | Explain mode counts a circle or an outline as filled, and the last one registered is on top. On top, it would take every body, food piece and rock inside it. Beneath the areas, it would lose its own card beyond the rift and inside a patch. In this order each of them keeps its card, and so does the open part of a circle. The tour's SENSES step outlines the followed creature's own circle |
| Sense cards | One per group, not per row | The rows of a group mean the same thing for another sector or axis |
| The tour's creature | The grazer nearest the middle of the view, followed with the camera locked; none when no grazer lives | It shows the panel at work without a click |
| Where the new tour steps go | After the hand, before SETTINGS | SETTINGS and HABITATS close the tour by pointing to another world |
| The panel's hit area | The panel bounds get `evo.brain.panel`, with its parts registered on top | Before this step, explain mode fell through the panel to the world beneath it |

These are also in `labs/evo/decisions.md`.

## Release video

- **What to film:** in the launcher, EVO and then MEADOW WITH HUNTERS at the first start of a run. Next through the tour to "a creature up close": the grazer is followed and its panel outlined. Then SENSES: its circle is outlined. After DONE, `?` on and the pointer resting on the NB rows, on FWD and on the creature's circle.
- **Why:** it answers the roast's "brain panel partly understood". Each part of the panel says what it is.

## Verification

Lab block on 3bacf24 (Kinetra at the recorded pointer):

| Check | Result | Note |
| --- | --- | --- |
| `cmake --build --preset dev` for the targets `verify_impact.py` names; `ctest --preset dev-fast -R '(^kinetra_evo)\|(^kinetra_evo_explain:)\|(^kinetra_capture)'` | 453/453 passed | |
| `kinetra_evo_explain_tests` | 12/12 passed | 4 new cases, the tour case widened. The case for the reach over a patch fails with round 2's order (`evo.object.patch`). The case for food and rocks inside the circles fails with the first round's order (food answered `evo.object.reach`, rocks `evo.layer.senses`) |
| `cmake --build --preset graphics` for `kinetra_evo_presentation_tests kinetra_evo kinetra_capture`; `ctest --preset graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo\|kinetra_capture'` | 87/87 passed | software Mesa, offscreen |
| `kinetra_capture <dir> evo-explain-brain` | passed | checked by eye, the image above |
| clang-format 23.1.5 `--dry-run --Werror`; a Clang `-fsyntax-only -Werror` check of each changed `.cpp` | passed | |
| `tidy_changed.py --base origin/main` | clean | 7 files |
| CI on bf4873f and 795efc8 | green | before the review rounds' fixes |
| `make_cards.py` for Evo (85) | current | |
| `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main` | passed | |

## Review notes

- To look at: `explain_discs`, `explain_lines` and `explain_brain` in `presentation.cpp` against `draw_debug_layers`, `draw_call_listeners`, `draw_selection` and `draw_brain`; the ordering decision above.
- The case `a followed creature, …` checks the ordering. With every layer on, `explained_at` the followed creature's centre still gives a grazer or hunter card. With SENSES and TERRAIN on, food inside the followed creature's circles keeps `evo.object.food`, a rock keeps `evo.object.rock`, and its rim answers TERRAIN.
- Review round 1 (filled circles took the ground's cards) is fixed in 795efc8, and round 2 (the circles beneath the rift and the patches) in 3bacf24.
- A mind's surprise is tested in a world of minds with reward on. The test follows minds until one is surprised, then pauses.

**For the next worker (step 3):**
- The world part of `explain_screen` now runs in this order: the ground's areas (its box, the land beyond the rift, the patches), `explain_discs` (the filled circles), the objects on the ground (the rift's gate, rocks, walls, food, stones, work sites), trails, `explain_lines` (thin lines and TERRAIN's edges), then the creatures. The last one registered is on top.
- The open world's shaded tiles are a ground area: they go before `explain_discs`, so a circle keeps its card over them. Camp pieces and materials are objects on the ground: they go after `explain_discs` and before `explain_lines`, so the circles do not cover them. TERRAIN outlines squares and walls by their edges only. The spark, cart and load on a creature go after its body.
- A filled shape over other world objects needs a test that an object inside it keeps its own card. `unexplained == 0` cannot see a covered card.
- `explained_at` in `tools/capture/src/scenes/style.cpp` treats a panel's own parent rectangle as covering. For a part of a panel, look the entry up directly, as `evo_explain_brain` does.
- `quiet_guide()` now also lists the hint `creature`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmBTMUdwi7DvdsHxah) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 119.9k tokens written (≈ 184 pages) · 45.2M read · $14.09 at 2026-12 prices, 04:15 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmBTMUdwi7DvdsHxah","role":"worker","written":119875,"read":45201796,"usd":14.09,"at":"2026-12-11T04:15:45Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
