# perf(skatepark): text and panels on the screen in two draws

*Pull request [SMB-M87/Kinetra-Lab#1704](https://github.com/SMB-M87/Kinetra-Lab/pull/1704), merged 2026-12-25 from `ext/1535-fewer-screen-draws`.*

## Problem

Every panel followed by its words made the engine switch between two shaders, and each switch is a draw. Buttons drawn one after another therefore took two draws each.

Measured at the GL calls (`glDrawArrays`, `glDrawElements`, `glDrawElementsInstanced`) on `0c97bdcf`, reference park, with the GIF button as in the real window. 1280x800, 390x844, 844x390 and 320x568 gave the same numbers in RIDE and WATCH.

| Source of the screen's draws | RIDE, mouse | RIDE, finger | WATCH |
| --- | --- | --- | --- |
| Buttons | 10 | 10 | 8 |
| Strip with numbers | 4 | 4 | 4 |
| POP and TRICK | 0 | 4 | 0 |
| Mark over the watched rider | 0 | 0 | 2 |
| SETTINGS and GIF | 4 | 4 | 4 |
| Help button | 1 | 1 | 1 |
| **Before** | **19** | **23** | **19** |
| **After** | **2** | **2** | **2** |

FRAME TIMES adds 2, before and after. With #1709, #1718 and #1720 merged in the counts are the same, at 360x640 too. The issue's 16 was counted by the tester of #1534; these counts include the GIF button, which a session without a window does not show. The scene's own draws did not change (35 in this measurement).

| Other screens | Before | After |
| --- | --- | --- |
| BUILD at 1280x800 / 390x844 / 844x390 / 360x640 / 320x568 | 55 / 35 / 45 / 35 / 33 | 2 |
| RIDE and WATCH with the help on, before a card | 19 | 3 |
| Settings open, RIDE / WATCH / BUILD | 46 / 54 / 64 | 44 / 50 / 64 |
| The player's parks | 27 | 24 |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the gain comes from | Lab draws all panels first and lets the words wait (`ScreenWords`) | It needs no change in Kinetra |
| Panels that lie over words | A panel that would cover waiting words has those words drawn first | The picture stays the same whatever overlaps: a dragged stick over the strip, the mark behind a button, the settings over everything. That costs 2 more draws only while it happens |
| Drawing of the parts | Kinetra's own functions twice: once without words, once with a theme whose panels are transparent | Lab copies no drawing code |
| Touch controls | Each one is drawn in its turn: words under its circle first, then its circle, and its label waits | Controls that overlap keep Kinetra's order, and so does whatever is drawn later over a stick's label |
| BUILD | Goes along | Its bar and strip use the same two functions, and it had the most draws |
| Settings panel and the list of parks | Left as they are | Their rows are drawn inside one function of Kinetra or are not on screen while riding |
| FRAME TIMES | Left as it is | Off by default, 2 draws |

**What Kinetra would need for more** (SMB-M87/Kinetra#951, after which `ScreenWords` can go): let `BatchRenderer` draw shapes with the glyph shader (a filled texel in the atlas, one vertex format), and all text and rectangles of every lab share one draw, the open settings included.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The number of draws is known and does not grow back | `screen_draws_tests.cpp` counts them at the GL calls, at four sizes | graphics |
| The look stays the same, also where parts overlap | The same file compares pixels with Kinetra's own drawing; 1095 pictures before and after, once | graphics, once by hand |
| A stick's label, overlapping touch controls, a knob dragged past its ring and the strip's shadow keep Kinetra's picture | Four cases of their own in the same file, and random touch controls in its heaps | graphics |
| Buttons, strip and settings still answer as before | The existing play, watch and menu suites | dev |

## What and why

Closes #1535

The text and panels on Skatepark's screen take 2 draws a frame in RIDE, WATCH and BUILD, where they took 19 to 55. The look does not change.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/262-skatepark-parks`). Head `b58bef49`, with the train, #1709, #1718 and #1720 merged in.

- **No phone was measured.** This container has none. What was measured is the number of GL draws at phone sizes with software OpenGL. What that saves in milliseconds on a phone is not known.
- **Look:** 1095 pictures of the version without this change (the train with #1709, #1718 and #1720) and of this one, byte for byte: 0 different. RIDE, WATCH, BUILD and the player's parks at 1280x800, 390x844, 844x390, 360x640 and 320x568, with the pointer over each button, paused, the settings open and pointed at, the help on with its cards, fingers with a dragged stick, the map, the free camera, GIF pointed at, held, dragged off and tapped by a second finger beside a steering thumb, and FRAME TIMES with fixed times in its graph. This was a throwaway program; the pictures are not in the repository. The drawing code has not changed since they were made.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target <the table's targets>`, then `ctest --preset dev-fast -j4 -R '^kinetra_skatepark(_holes\|_park_file\|_riders)?:\|^kinetra_skatepark_arguments:parts$\|^kinetra_skatepark_control_\|^kinetra_skatepark_(play\|watch\|watch_soak):\|^kinetra_menu:\|^kinetra_quick_budget$'` | 905 of 905 |
| `ctest --preset graphics -L graphics -R 'kinetra_skatepark_graphics\|kinetra_smoke:skatepark\|^kinetra_graphics:.*GIF'` | 74 of 74, the 14 cases of `screen_draws_tests.cpp` among them |
| `ctest -j2 -L 'soak\|slow' -R skatepark` in `build-release` | 25 of 25 |
| `tidy_changed.py` | Clean (19 files) |
| clang-format 23.1.5, `check_math`, `check_comments`, `check_docs`, `check_copies`, `check_logic_io`, `check_test_input` | Clean |

The dev and release runs were on `191a8240`. After them only `screen_draws_tests.cpp` changed, which those presets do not build; graphics, clang-tidy on that file and the light checks ran again on `82ba60dd`. Two merges of the train followed: `fc668739` (#1718 and #1720), with the full CI green on it, Web and Windows included, and `1a22a265` (#1709), whose files are the same as those of `fc668739`.

After the review, `1c6a3ed2` and `b58bef49` change only the impact table and `screen_draws_tests.cpp`. On them: the graphics command of the table again, 74 of 74; clang-tidy, clang-format and the light checks clean; the tests of `tools/verify` 51, 1 skipped. The dev preset, which does not build that file, did not run again.

**Memory check of `screen_draws_tests.cpp`** (GCC 13, `-fsanitize=address,undefined`): before the fix `stack-use-after-scope` at line 471, in the case with the heaps; after it all 14 cases pass without a report. Leak detection was off: with it on, all 32 reports come from the graphics driver.

**Mutations** of `screen_words.cpp`, each built and run against the 14 cases of `screen_draws_tests.cpp`:

| Mutation | Cases that fail |
| --- | --- |
| `make_way` never draws (did not compile for the tester) | 9 |
| A button waits with its rect only (did not compile for the tester) | 1, the heaps |
| The strip makes way without its shadow (did not compile for the tester) | None at first; now 1, "Words beside the strip lie under its shadow" |
| No `make_way` for the stick's knob | 1, "A stick's knob dragged past its ring covers the words it reaches" |
| `draw_controls` as it was before this fix | 3 |

**Time:** the four new cases and the heaps take 0.04 to 0.32 s each in the graphics build. They have the label `graphics`, which `dev-quick` leaves out, so `tools/quick/over_budget.txt` needs no line.

**Not run:** anything on a phone.

## Review notes

- Outside `labs/skatepark` only the impact table changes, and `button_rects` is untouched (#1630 works there). `strip_frame`, `buttons_frame`, `watch_buttons_frame`, `mark_frame`, `bar_frame` and `build_strip_frame` take a `ScreenWords &` as their last argument.
- `draw_settings` draws the frames of SETTINGS and GIF itself, because `SettingsOverlay::draw` has no call without words. The session keeps the pointer that the overlay last saw, so both light up together.
- **The tester's two findings are settled.** (1) `draw_controls` drew all circles before all labels, and let a stick's label wait with the area of its circle although it is drawn above it. Now each control is drawn in its turn and its label waits with the area of its own text. (2) The `make_way` for the stick's knob is needed: a knob dragged to its edge reaches past its ring, and words just outside the ring then lie under it. The missing case is added; it fails without the call.
- `buttons_frame` and `watch_buttons_frame` take both the settings (#1709) and `ScreenWords &` (this pull request).

### For the next worker

- A new part of the screen goes through `draw_button`, `draw_strip` or `ScreenWords::add`; drawn directly it brings its own draws back, and the count test fails.
- A shape among the waiting words costs a draw. That is why the toolbar, whose gear is a shape, goes first (`add_with_icon`).

Sessions: [manager 22](https://claude.ai/code/session_01PNJvEpSCTPv9ANZV2MFdJg) · [worker](https://claude.ai/code/session_01X7aQDCWDFqPDpXwafXaUjM) · [tester](https://claude.ai/code/session_01X7aQDG5VKV5AvKXTWJF4ti) · [reviewer](https://claude.ai/code/session_01PNJvEodLuEbBifFxbJ7juV) · [manager 26](https://claude.ai/code/session_01PNJvEmEgq4KSvkKSi7rj9c) · [orchestrator](https://claude.ai/code/session_01X7aQDEsPGbXoERtgVmvRuZ)

Effort: 60.9k tokens written (≈ 94 pages) · 15.7M read · $9.29 at 2026-12 prices, 21:23 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmEgq4KSvkKSi7rj9c","role":"manager","written":60860,"read":15748481,"usd":9.28570636,"model":"opus","at":"2026-12-25T21:23:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
