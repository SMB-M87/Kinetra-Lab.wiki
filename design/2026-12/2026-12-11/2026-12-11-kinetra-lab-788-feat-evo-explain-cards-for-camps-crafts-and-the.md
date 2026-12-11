# feat(evo): explain cards for camps, crafts and the open world (#643 step 3)

*Pull request [SMB-M87/Kinetra-Lab#788](https://github.com/SMB-M87/Kinetra-Lab/pull/788), merged 2026-12-11 from `feat/643-step3-camps`.*

## What and why

Part of #643

Step 3 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/643#issuecomment-7607404473), camps, crafts and the open world, and the last step. The roast of v0.2.1 (#749) understood camps and who does what only partly. Everything a settling world draws now explains itself.

- **19 cards** in `labs/evo/README.md`'s "On screen" (104 in all), compiled into `labs/evo/src/cards.h`:
  - under *The objects*: a shaded square of the open world, and the stones or wedge a grazer carries in the rift;
  - under a new heading *Camps and crafts*: loose wood and stone, a creature's load and its spark; the camp's ring, pile, hearth (cold), fire, firelight, huts and their shelter, field, carts (waiting or pulled), kiln and its smoke, engine and mine. Each piece names the craft that makes it.
- **`explain_screen`** registers them where `render` draws them, in the order step 2 set: the shaded squares right after the ground; the camp grounds after the layers' circles and before the rocks; material and the camp pieces after the work sites; the spark, cart, carried stones and load right after each body. Drawing and registering share one layout (`parts`, `pile_box`, `engine_center`, `cart_center`, `back_of`), the carried, load and loose-material sizes included; the drawn pixels do not change.
- **A tour step** in settling worlds, after the hand: the oldest camp, brought into view when it lies outside (the camera leaves a followed creature).
- **A hint** in settling worlds: "Pick FIRE (2) and right-click a cold hearth", done once the hand lights one.
- **The test** builds a stored world with every craft rather than running long: it edits one camp of the stored open world (pile with metal, fire, three huts, a field, a working kiln, an engine, a mine, two carts) and one grazer of its tribe (every craft, a cart, a load). It checks each card shows, and both directions of covering for every filled shape. It also covers a shaded square and a rock on one, the tour's camp step, the FIRE hint (shown only in settling worlds) and a rift grazer's stones and wedge, given by editing its line of a stored rift world.
- `kinetra_capture` gets the screenshot `evo-explain-camp`, rendered only by name like `evo-explain-brain`.

**Screenshot:** `kinetra_capture <dir> evo-explain-camp`. The open world: `?`, Next to the camp step, Skip, zoomed in and paused, the pointer resting on the camp nearest the middle.

![Explain mode on a camp in Evo's open world](https://github.com/SMB-M87/Kinetra-Lab/blob/1cde6b793fe904b7d1d929bd558db20dab8c2fd4/evo-explain-camp.png?raw=true)

(The image is on the branch `media/643-step3-camp`, which is not for merging.)

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where camps register | Grounds (smoke, firelight, ring, shelter, field) after the layers' circles and before the rocks; pieces and loose material after the work sites; a creature's spark, cart and load right after its body; shaded squares right after the ground | `render`'s order inside step 2's order: each ground keeps its card over the ground beneath it, each piece over its ground, the spark over its body |
| Cards for the crafts | The pieces name their craft; no card per rung or event word | A rung is a word in one statistics line, which registers as one element; the KNOW, CAMPS and latest-event lines already have cards. Release graduates are grazers and keep the grazer's card |
| A cold hearth | The hearth card, under the fire's card while one burns | One ring of stones, with or without a fire in it |
| The world with every craft | One camp and one grazer of the stored open world edited in the test | The stored world has no craft beyond fire; a long run is slow, and its outcome changes with any rule |
| The tour's camp step | After the hand, before the creature up close; the oldest camp, moved into view only when outside | It follows FIRE on the hand; the meadow with camps has no camp at the start, so the step then explains camps without an outline |

These are also in `labs/evo/decisions.md`.

## Release video

- **What to film:** in the launcher, EVO and then OPEN WORLD at the first start of a run. Next through the tour to the camp step, which brings the oldest camp into view. After DONE, `?` on and the pointer resting on the fire, the hearth, the pile and a creature's spark.
- **Why:** it answers the roast's "camps and who does what partly understood". Each piece says what it is and which craft made it.

## Verification

Lab block on 85b0d5e (Kinetra at the recorded pointer); de9e148 adds only `decisions.md`, checked with `check_docs.py`. The review round's 14e1a37 was rebuilt with `kinetra_evo_explain_tests` (16/16, each new case failing with its fix undone), clang-format, the Clang check, tidy, `check_math.py` and `check_docs.py`:

| Check | Result | Note |
| --- | --- | --- |
| `cmake --build --preset dev` for the targets `verify_impact.py` names; `ctest --preset dev-fast -R '(^kinetra_evo)\|(^kinetra_evo_explain:)'` | 404/404 passed | |
| `kinetra_evo_explain_tests` | 16/16 passed | 4 new cases (2 from the review) |
| `cmake --build --preset graphics` for `kinetra_evo_presentation_tests kinetra_evo kinetra_capture kinetra_capture_tests`; `ctest --preset graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo\|kinetra_evo_presentation'`; `kinetra_capture_tests` | 33/33 and 46/46 passed | software Mesa, offscreen |
| `kinetra_capture <dir> evo-explain-camp` | passed | checked by eye, the image above |
| clang-format 23.1.5 `--dry-run --Werror`; a Clang `-fsyntax-only -Werror` check of each changed `.cpp` | passed | |
| `tidy_changed.py --base origin/main` | clean | 6 files |
| `make_cards.py` for Evo (104) | current | |
| `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main` | passed | |

## Review notes

- `crafted_world()` in `explain_tests.cpp` edits the stored text by word position (`c` and `k` lines of `world_state.cpp`). If the stored format changes, it needs the same change. It picks the first camp whose test points are clear of creatures, food, material and rocks, so a new stored open world should still find one.
- The FIRE hint is left out of non-settling worlds by id after the list is built.

**For the next worker:**
- This was the plan's last step. #643's remaining goals (the videos, the README for developers, the newcomer test) are not in this pull request.
- A scene that rests the pointer on a world object should pause the world first: a creature walking under it restarts the card's delay (`evo-explain-camp` presses Space).
- A screenshot for a pull request goes on a parentless commit pushed as `media/<issue>-<step>`; the GitHub git-data API is refused through the proxy.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpqomav2kzEXnVwniK) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 104.5k tokens written (≈ 161 pages) · 36.7M read · $11.91 at 2026-12 prices, 04:57 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpqomav2kzEXnVwniK","role":"worker","written":104486,"read":36658120,"usd":11.91,"at":"2026-12-11T04:57:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
