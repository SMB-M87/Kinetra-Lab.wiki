# feat(skatepark): keep the park you did not save and offer it at the next start

*Pull request [SMB-M87/Kinetra-Lab#1558](https://github.com/SMB-M87/Kinetra-Lab/pull/1558), merged 2026-12-23 from `ext/1507-unsaved-park`.*

## Problem

Closing the window, the browser tab or the phone's page while the park has changes that are not saved asks nothing, and the changes are gone.

## Decisions

Decided in the brief: keep the unsaved park beside the saved ones and offer it at the next start; do not ask on closing, because that needs the engine and a phone stops a page without asking. The user judges the look afterwards, so every choice of look and operation is here.

| Decision | Choice | Why |
| --- | --- | --- |
| Where the copy lives | One file, `skatepark/unsaved.json`, outside `skatepark/scenes/` | It never shows up in the list of parks, and it can never replace one |
| What is in it | The park as its own file holds it, its name and start, and which saved park it belongs to | After going on, SAVE still writes to the same park |
| When it is written | The first change at once, then at most once every 3 seconds, and once more when the session closes | A phone gives no end. A page that is stopped loses at most the last 3 seconds |
| The question at the start | "Go on with the changes you did not save in ...?" with GO ON WITH IT, THROW IT AWAY and NOT NOW. ENTER, SPACE or A take the first one | It is the question page of the parks screen, so all four ways of operating work as there |
| The size of its buttons | Always 44 pixels high, also with a mouse | Before the first touch the lab cannot know that a finger is coming, and THROW IT AWAY is next to GO ON |
| NOT NOW, or ESC | You ride; the copy stays. BUILD asks again, before anything can be built over it | Nothing is overwritten without a question |
| When the copy goes | After SAVE, THROW IT AWAY, LEAVE WITHOUT SAVING, OPEN WITHOUT SAVING, or an UNDO back to the saved park | Then there is nothing left that is not saved |
| The saved park is gone or has another name by now | Going on makes it a new park; SAVE does not touch the other one | |
| A copy that is the same as the saved park | Goes without a question | |
| A broken or newer copy, or one too large to draw | Says why, with THROW IT AWAY and NOT NOW | Only the player removes something |
| A copy that cannot be removed | Says so in the note after the answer, and in PARKS as long as it lasts. The player builds on and the lab tries again later | It never stops the lab |
| A full disk or refused write | PARKS says that what is not saved cannot be kept; building goes on | |
| A copy that cannot be read at the start | Nothing is offered, and nothing is written over it, also when it can be read later: PARKS says that this park is not kept. The next start offers it | Nothing is overwritten without a question |
| A file is dropped while the question is open, or before it is answered | The question comes first. After GO ON or THROW IT AWAY the file opens in the usual way, and that asks again when the park is not saved. NOT NOW, or ESC, lets go of the file, says so and stays; a second press closes the question | Without that the question would come back in every frame, and the file would go without a word |
| A folder that cannot be listed | The copy is read and offered all the same | The list only serves the check on its size |
| A park whose start has no level place | It is not written, the copy before it stays, and PARKS gives the reason | |
| Two windows or tabs | They share the one copy: the last one to build wins. A window that finds the copy removed by the other writes its own again, while building and on closing | One window cannot take the last copy of the other |
| Previews, and sessions without a store | Read, write and offer nothing | |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Close with an unsaved park and get it back, by keys, controller, mouse and finger, on four screens from 320 pixels wide; the saved park stays as it was until SAVE | `unsaved_offer_tests.cpp` (`long`) | Targeted |
| NOT NOW keeps the copy, BUILD asks again, THROW IT AWAY and leaving without saving remove it | `unsaved_offer_tests.cpp` | Targeted |
| The key that started the lab does not answer; the first key after that takes the first answer | `unsaved_offer_tests.cpp` | Targeted |
| At most one write every 3 seconds; closing writes the last change | `unsaved_park_tests.cpp` | Targeted |
| Broken, deeply nested, too large and newer copies; a full disk, a refused write, removal, listing or reading | both files | Targeted |
| A copy that could not be read stays whole after a change; a copy that another window removed comes back | `unsaved_park_tests.cpp`, `unsaved_offer_tests.cpp` | Targeted |
| A dropped file waits for the answer; NOT NOW lets go of it with a word; a file in the first frame asks once | `parks_sharing_tests.cpp` | Targeted |
| The question stays on the screen, its parts apart, with an explain card | `unsaved_offer_tests.cpp` | Targeted |

## What and why

Closes #1507

Skatepark now keeps a copy of the park you are building and, at the next start, asks whether you want to go on with it.

It holds the train's tip `1a49928e`, with #1553 (sharing park files). The merge commit `a713e5d6` joins the two.

**Try it:** `cmake --build --preset dev --target kinetra_skatepark && ./build-dev/labs/skatepark/kinetra_skatepark`, press B, place something, close the window and start it again.

Pictures from the web build, on a desktop and on a phone 320 pixels wide: [Skatepark unsaved park](https://claude.ai/artifact/4xRiTvPrSkGpeFxBjuFWkA), private to its owner.

## Release video

- **Title card** Close it halfway, your park is still there
- **Plain narration** Build a line, close the window without saving, start again and press GO ON. There is no random seed.
- **Programmer narration** The lab writes a copy of the park every few seconds, because a phone never says that it is about to stop a page.

## Verification

Risk level: Full (`verify_impact.py --base 1a49928e`)

CI runs only light checks on a pull request into the train, so the evidence is this local run on 1377f02b8103fba84b53d0a03af87b08ddba2fae.

- `ctest --preset dev -R <the regex of verify_impact.py>`: 669 of 669 pass, the `long` and `slow` ones included.
- `ctest --preset graphics -L graphics -R <the regex of verify_impact.py>`: 40 of 40 pass.
- `tidy_changed.py`, clang-format, `check_docs.py` (without its wiki checks: no `origin/wiki` here), `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `make_cards.py --check` and `python3 -m unittest discover -s tools/verify/tests`: clean.
- **The tester's findings** on `eabacb78`, both repaired in `1dcb2fa8`: the copy of a park with a file name of more than 120 characters was called damaged at the next start; the warning about a full disk stayed in PARKS after everything was saved. The same commit removes the copy at once after a save when the write before it was refused, with a test. The tester added 8 tests.
- **The reviewer's findings** on `1dcb2fa8`, repaired in `7a4c3493`: a copy that could not be read at the start was overwritten by the next change; a park that was refused was not kept without a word; one window could remove the copy of another for good. 6 tests came with it. In the second round, repaired in `731c52dc` with 3 tests: the message that a park is not kept stayed in PARKS after an UNDO back to the park that is kept; the limit on the size of the copy did not hold when the folder could not be listed.
- **Found by L11 in their own part** and true here too, repaired in `ce045674` with a test that failed before: a valid copy with a terrain too large to draw ended the lab at GO ON WITH IT. It is now refused with a reason, and so is such a park in the list.
- **Windows**: the orchestrator ran the syntax check (mingw-w64, warnings as errors) on `1377f02b` merged into the train's tip `8ba3483f` (engine e7d728c7): no errors in 61 files of `labs/skatepark`, 14 of `launcher` and 90 of the engine. `presentation_tests.cpp` shows one, line 1127, in a file this change does not touch; `main` repairs it. Linking and running on Windows are not covered.
- **On the web** (emsdk 7.0.3): the build of `1377f02b` gives no error or compiler warning; em++ only says that its binaryen is version 134 where it expects 133. In Chromium, on the same build, I placed a kicker, closed the page without saving and opened it again: all 31 parts were back, with ENTER at 1000 × 640 and by finger at 320 × 568. The page gave no errors.
- **The cost of a write**, measured on the first version of this pull request, release build on a cloud machine, median of 40:

| Park | A frame that writes the copy to a folder | The same text with the full check of a save | A frame that writes nothing | Reading it at the start |
| --- | --- | --- | --- | --- |
| 200 parts (56 kB) | 1.5 ms (worst 3.8) | 33 ms | under 0.001 ms | 38 ms |
| The park of the lab, 30 parts | 0.5 ms (worst 1.2) | 5 ms | under 0.001 ms | 5 ms |

  In Chromium the browser's own part of a write took 0.1 to 3.5 ms for 31 parts.
- Not tried: a real phone and a real controller.

## Review notes

- Because of that measurement the copy is written with `write_built_park`, which leaves out the check of the parts against each other. Reading it back does the full check, so a damaged copy never gets in.
- While a park is unsaved and unchanged, the lab reads the copy once every 3 seconds to see whether another window removed it: 0.16 ms (worst 3.1) for 200 parts and 0.03 ms (worst 0.05) for the park of the lab.
- On storage that is almost full the copy can take the room that SAVE needs. SAVE then says so and the copy stays. Removing the copy first would put the only version at risk, so I left it.
- In `parks_sharing_tests.cpp` seven checks counted every file in the store and now count the saved parks (`parks_of`), because the store also holds the copy.

### For the next worker

- The leave question from WATCH (#1534) goes through `ask_to_leave`, so LEAVE WITHOUT SAVING removes the copy there too.
- A test that walks to a button does not see which answer is marked at the start. That hid a fault here that only the try-out in the browser showed: ENTER took NOT NOW.

Sessions: [worker](https://claude.ai/code/session_01X7aQDEst3mbfVd1pgaoG57) · [tester](https://claude.ai/code/session_01X7aQDC8WXTKqCVs4gC4quY) · [reviewer](https://claude.ai/code/session_01X7aQDF3kNeHjtkEmGRqm17) · [orchestrator](https://claude.ai/code/session_01X7aQDEPxm5JsR1bH6tcYjx)

Effort: 128.7k tokens written (≈ 198 pages) · 36.5M read · $14.78 at 2026-12 prices, 11:42 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDEst3mbfVd1pgaoG57","role":"worker","written":128686,"read":36508914,"usd":14.78,"model":"opus","at":"2026-12-23T11:42:05Z"} -->

https://claude.ai/code/session_01X7aQDEst3mbfVd1pgaoG57

---
_Generated by [Claude Code](https://claude.ai/code)_
