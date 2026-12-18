# feat(evo): Evo by touch: hold to place, drag to pan, fold the map

*Pull request [SMB-M87/Kinetra-Lab#1055](https://github.com/SMB-M87/Kinetra-Lab/pull/1055), merged 2026-12-18 from `feat/1053-evo-touch`.*

## Problem

On the web build on Android, much of Evo cannot be operated; the user could not light a fire (#1053). Before this change, a tool landed on the meadow only by a right click, or by touch by holding its on-screen button with one thumb and tapping the meadow with a second finger. A finger dragged on the meadow did not move the camera, the map could not be made smaller, and the overlays' legend read only the mouse.

**Seen before built.** The first commit (2bef1bc) held three sketches, each drawn over a real engine screenshot of Evo at 390×844 and 844×390:

- A, pick then tap: [sketch](https://github.com/SMB-M87/Kinetra-Lab/blob/2bef1bc4b0143198608563c4c691304938dbac6b/labs/evo/docs/mockups/1053/evo-touch-A.png?raw=true)
- B, hold to place: [sketch](https://github.com/SMB-M87/Kinetra-Lab/blob/2bef1bc4b0143198608563c4c691304938dbac6b/labs/evo/docs/mockups/1053/evo-touch-B.png?raw=true)
- C, drag from the button: [sketch](https://github.com/SMB-M87/Kinetra-Lab/blob/2bef1bc4b0143198608563c4c691304938dbac6b/labs/evo/docs/mockups/1053/evo-touch-C.png?raw=true)

The user's answer in the form, on 2026-12-18, verbatim: "vast houden om te plaatsen en ik wil ook dat er een manier is om de camera te dragen zodat je de camera kan bewegen door bijvoorbeeld je vinger te slepen op android, de overlays zijn op android soms een beetje erg vaag en overlappen op elkaar en je kan bijvoorbeeld in evo de map niet minimaliseren of zo".

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a tool is placed by touch | B: tap a tool button to pick it, then hold one finger still on the meadow for 0.4 s; a ring closes, then the tool drops there | The user's choice ("vast houden om te plaatsen") |
| One finger, three meanings | A still hold of 0.4 s places, a drag past the tap slop (10 px) pans, and a quick lift selects. Never two of these for one touch: once the hold has placed, Evo drops that finger, so its lift neither selects nor pans | The user wants a finger drag to move the camera, and a hold must not turn into a pan or a selection |
| Where the hold is timed | `kinetra::LongPress` (Kinetra#482), a timer over `Actions::press` (Kinetra#481) | A mechanism without a game rule belongs to Kinetra. `press` sees only free fingers, so a hold on the meadow works while a thumb holds the move stick. One engine mechanism for one gesture, agreed with #481's worker and the orchestrator. |
| The camera by finger | `Commands::drag` moves the camera by the screen distance the finger travelled; no mouse button pans in Evo (`Bindings::pan` is empty) | The right mouse button places, as before. A finger drag unlocks a followed creature, the way the move stick does. |
| Where a hold places | On the meadow only: not on the HAND toolbar, the map, the legend or the brain panel | A hold on a control is no placement |
| Folding the map | A `-` / `+` title button folds the map to its title row and unfolds it | "je kan ... de map niet minimaliseren" |
| Tool names | Each touch tool button shows its name beside it | A thumb cannot hover to read a card |
| Pause, slow motion and single tick | Kept debug-only, as #939 decided: by touch through SETTINGS → DEBUG MODE → DEBUG → RUNNING / SINGLE TICK, rows that now take taps. The debug menu's UPS `-` slows the run by touch. V's fixed slow motion (1, 1/2, 1/4, 1/8) has no row and stays a key. The sketches' time column is not built. | Evo's rules: decide, record, and put the question into the version's text. For v0.3.0's text: "Should pause, one step and slow motion be reachable by touch without debug mode?" Recorded in `labs/evo/decisions.md` with the other rows of this table. |
| Phone layout (vague overlays, overlaps, the HAND toolbar off screen in portrait) | Not in this pull request: #1057 (`later`) | The orchestrator kept this change to the controls |
| The sketches | Removed again in c513921; the links above point at 2bef1bc | They were the question, not documentation |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A hold of 0.4 s on the meadow with FIRE picked lights one fire | `kinetra_evo_explain` "on a phone one finger does three things" | Full |
| A hold over a creature places (FOOD scatters) and its lift selects nothing | same | Full |
| A quick tap selects the creature | same | Full |
| A finger drag moves the camera by its travel minus the slop, and places and selects nothing | same | Full |
| A finger that held, then moves, pans nothing | same | Full |
| A thumb on the move stick and a hold on the meadow: FOOD scatters once, and the stick keeps moving | same | Full |
| A hold on a tool button or the top bar places nothing | same | Full |
| A right mouse drag pans nothing; the right click places | same | Full |
| The map's fold button folds and unfolds by tap; a hold on the former map area then places | `kinetra_evo_explain` "on a phone a tap reaches the map's fold button ..." | Full |
| The legend's title, SETTINGS, DEBUG MODE, RESUME, DEBUG, RUNNING and SINGLE TICK take taps | same | Full |
| A drag that starts on the map, NEXT GROUP, the HAND toolbar or the brain panel moves no camera | `kinetra_evo_explain` "a drag that starts on the map ... moves no camera" (tester) | Full |
| Two fingers that place in turn each place once; the first, still down, places and pans nothing more | `kinetra_evo_explain` "two fingers that place one after the other" (review) | Full |
| A hold on a tool's name beside its button places nothing | `kinetra_evo_explain` "one finger does three things", subcase on the name | Full |
| A finger that lands beside a held tool button places once, also when it then rests | `kinetra_evo_explain` "a finger that lands beside a held tool button places once" (tester) | Full |
| After a pinch, after a focus loss or in explain mode a hold places nothing | `kinetra_evo_explain` "a hold places nothing after a pinch ..." (tester) | Full |
| The lift of a hold that placed plays no UI click | `kinetra_evo_explain` "one finger does three things", the subcase over a creature (review) | Full |
| The statistics' lines keep clear of every element of a touch control, the tools' names too | `kinetra_evo_explain` "the touch controls have cards, clear the statistics' lines ..." (review) | Full |
| Every new element has a card in explain mode (the fold button, the tool names) | `kinetra_evo_explain` "every element ... has a card" | Full |
| LongPress itself: tap, drag, hold, reused id, focus loss, second finger | Kinetra#482's `kinetra_actions` and `kinetra_ui_touch_controls` | Targeted (Kinetra) |

## What and why

Closes #1053

Evo on a phone: tap a tool button, then hold a finger still on the meadow until the ring closes to place the tool there (lighting a fire works); drag a finger to move the camera; tap to select. The map folds with its `-` button, the legend and the debug menu's rows take taps, and the touch tool buttons carry their names. The README's touch table lists all of it.

## Release video

- **Title card** Evo by touch: hold to place, drag to look around
- **Plain narration** On a phone you can now play Evo with one finger. Tap the fire, hold your finger on the meadow until the ring closes, and the fire is lit. Slide your finger to look around, tap a creature to follow it, and fold the map away when you need the room.
- **Programmer narration** One finger means three things that never mix: a hold is timed by Kinetra's new `LongPress` over `Actions::press`, a drag past the tap slop pans the camera through `Commands::drag`, and a quick lift selects. Once a hold has placed, Evo drops that finger, so its lift is neither a tap nor a drag, even while a thumb holds the move stick.

## Verification

Risk level: Full (verify_impact: Evo's presentation changed, and the Kinetra pointer moved with main).

At 9fd725e, with origin/main merged in after #1059 and #1061 (pointer Kinetra 1c7a7a6, which has #482):

- `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_evo)|(^kinetra_evo_explain:)'`: 576 of 576 pass. That includes the capture media test, which failed before #1059.
- `kinetra_evo_presentation_tests` (graphics): all pass.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new.
- `check_docs.py`: all links resolve. `make_cards.py --check` passes for Demo, i4sim, Dotio and Evo (156 cards).
- The merge's only conflicts were `labs/evo/decisions.md` (both sides' rows kept), Evo's generated `cards.h` and the pointer (main's). No Evo code needed hand-resolving.

## Review notes

Tester session (d2b1eee) added 3 test cases with 9 subcases. Two failed and are fixed in df71715:
- a drag that started on the map, the HAND toolbar or the brain panel panned the camera; a drag now pans only when its finger went down on the meadow;
- a finger that landed beside a held tool button placed, then placed again when it rested 0.4 s; that finger is now read no more after it places.

A third point is also fixed: the hold ring closed where a hold places nothing (the map, the legend, the brain panel, explain mode). It now shows only on the meadow outside explain mode. That is render-only and has no test. After df71715 the dev run of Evo passes 497 of 497 tests, the explain suite 29 of 29, and tidy and check_math are clean.

The first review ran at medium effort, below the level the table asks for (`xhigh` for this size, across Kinetra and Lab). Its should-fix and its nit are fixed:
- b90120c: two fingers that place one after the other. The first finger, still down, came back into the input and could drag the camera. Every touch that placed is now kept until its finger lifts, with a test.
- 806e87e: a hold on a tool's name beside its touch button placed. Tested both ways.

The review at `xhigh` (Fix first, on 806e87e) is answered:
- c71cc09, code: no UI click at the lift of a hold that placed (tested both ways). Its nits: a drag counts only the finger that is down, and the ring does not close over the open debug menu. The statistics test now checks every element of a control. That found FOOD's name covering the CAMPS line at 844 px, so the statistics' lines now keep clear of the tools' names too.
- d99d5c6, docs: the decisions in `labs/evo/decisions.md`, the touch cases in `labs/evo/tests/README.md`, the folded map and the hold in `labs/evo/reference.md`, and what stays mouse and keyboard in `labs/README.md`.
- The tester's findings are now a comment on this pull request, with how each test was shown to bite.

**The look.** Engine screenshots of the built controls at 390×844 and 844×390, the map open and folded, with a finger held for 0.3 s on the meadow, were looked at and not committed. In both, the ring closes around the finger and the five tools' names sit left of their buttons. The folded map is one title row with `+`, and the open one has `-`. In landscape the statistics' lines fit between the stick and the names. In portrait they shrink to fit the narrower gap and cannot be read. That is the phone layout, noted on #1057. The browser build on a phone is the user's to try after the merge.

Kinetra's pointer is main's, 1c7a7a6, which has #481 and #482. #1059 fixed the earlier red CI: the stale `cards.h` files and Kinetra's moved doc links. Merge order: Kinetra #481, then #482, then Lab's pointer and links pull request, then this one, with origin/main merged in and the pointer on Kinetra main.

### For the next worker

- A one-frame `touch_tap` does not press a touch button: press with `touch_down`, run a frame, then `touch_up`.
- FIRE needs a settled world: the touch tests use `open_world`. A fire cannot be lit on a creature, so the tests that hold over a creature use FOOD and count the tally.
- The drag loses its first 10 px to the tap slop, so a 100 px drag moves the camera 90 px.
- A phone-size engine screenshot: a `kinetra::Runtime` of 390×844, `evo::create_session(evo::stored_open_world())`, one `touch_tap` so the controls show, then `runtime.reader().frame()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEp4TWHVG6SK5XsD4MV) · [tester](https://claude.ai/code/session_01PNJvEndWnZsFwu7MmJKCWK) · [reviewer, medium](https://claude.ai/code/session_01PNJvEo2mXtFPqG46waqdpV) · [reviewer, xhigh](https://claude.ai/code/session_01PNJvEkGGYY4J17GQFA8V3z) · [orchestrator](https://claude.ai/code/session_01PNJvEpVb771fafXmLjqFoX)

Effort: 288.8k tokens written (≈ 444 pages) · 121.5M read · $36.07 at 2026-12 prices, 23:14 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp4TWHVG6SK5XsD4MV","role":"worker","written":288824,"read":121455902,"usd":36.07,"model":"opus","at":"2026-12-18T23:14:06Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
