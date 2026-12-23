# feat(evo): choose 2D, 2.5D or 3D in Evo, and point at what you see (#481)

*Pull request [SMB-M87/Kinetra-Lab#1562](https://github.com/SMB-M87/Kinetra-Lab/pull/1562), merged 2026-12-23 from `feat/481-evo-switch`.*

## Decisions

The plan and its decisions are in #1335, *Step 6: point, click and switch in Evo*. These are the choices the plan left open, or that the code changed.

| Decision | Choice | Why |
| --- | --- | --- |
| What a click chooses in 2.5D and 3D | The creature that is drawn under the pointer, with its load, cart and spark. A rock, wall, gate or building under the pointer chooses nothing, as a click on empty ground. On small things (food, loose pieces, tool stones, piles, a hearth) and on bare floor the click works as in 2D: the nearest creature within 3 radii of that floor point | You choose what you see, and at a far zoom a creature stays as easy to hit as in 2D |
| Outside the window | The floor point there, with the same reach; no solid is found | The picker answers only inside the window |
| Dragging in 2.5D and 3D | The floor you grabbed stays under the pointer. Above the window's top the pointer counts as at its top edge, as in i4sim | In 3D the floor near the horizon is far away, and the camera would run off |
| Cards in explain mode | Everything drawn has its own outline and height; rings that lie at a creature's top answer on their line | What you point at is what is explained, and in 2D nothing changes |
| What a creature carries | One list, `belongings` in `evo/picking.h`, for drawing, clicking and cards | Nothing is drawn that cannot be clicked |
| TAB while a creature gets its name | Does nothing, as every other key of the game then | You are typing |
| Next rule in WORLD RULES | R instead of TAB | TAB is the view's key in every lab |

## What and why

Part of #481 (step 6, the last one; the train's pull request into `main` closes it)

**Evo can now be played in 2D, 2.5D and 3D.** VIEW is the first row of the settings panel, and TAB goes to the next view. The first start is 2D, and Evo remembers your choice, apart from the other labs. The world does not stop, restart or jump when you switch.

- **Clicking and tapping** choose the creature you see, also at its top.
- **The hand** drops food, wood, stone or a drought on the floor under the pointer: by right click, long press or a held tool. The preview ring lies there too.
- **Dragging** keeps the floor you grabbed under the pointer.
- **Explain mode** has a card for everything that is drawn, where it is drawn.
- **The overlays' legend and the map's frame** follow the floor you see. The rectangle that opens the map is the same as before.
- **The arrow keys and a gamepad** now walk Evo's settings panel, as in the other labs.
- **R** picks the next rule in WORLD RULES, where TAB did that.
- `README.md` says that Demo, Dotio, i4sim and Evo each show their flat world in three ways.

Three small changes from the review of #1508, each in its own commit: the drawn color test covers the gate and the tool stones, `draw_body` uses `split_share`, and `statistics.cpp` uses Kinetra's float `lerp`.

**For the user to judge:**

- A click on a rock, wall or building in front of a creature takes the choice away, as a click on empty ground does. Is that right, or should it leave the chosen creature?
- In 3D the map's frame is the rectangle around the floor you see, as far as the map goes, so it is larger than in 2D and reaches ahead of the camera.
- The kiln's smoke and a hut's roof can be clicked too, and choose nothing.
- The points about the look in #1508, now that you can switch while playing.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`)

Run on dde05713; dd63a295 only merges the train and has the same files. After it came the tester's 7 tests (a5c6c622) and the reviewer's fix (2ceb01b12), with their own rows below. It holds step 5 (#1508), `integration/481-evo` ec4e2dbc and `main` b123e145 with Kinetra 69a6189c. All on Linux.

| Check | Result |
| --- | --- |
| 2D against `main` eba51778: 28 worlds in two windows, with and without the GIF button (2 x 5112 pictures), the tester's 3200 pictures, and the triangles that touch the window in their order (1600 and 5112 pictures). The settings panel is not in these pictures; it has one row more. `main` b123e145 changes no file of Evo | All equal. `main` eba51778 itself draws the 5112 pictures as 9638b62d did |
| `ctest --preset dev-fast`, every lab | 3450 of 3450 pass, no warnings |
| `ctest -L 'soak\|slow' -R evo` | 1 of 1 passes |
| `ctest --preset graphics -L graphics`, every lab and the launcher | 544 of 544 pass, no warnings |
| `ctest --preset asan -LE 'soak\|release-shot' -R '^kinetra_evo'` | 746 of 746 pass |
| `kinetra_evo_explain_tests` with the sanitizers, which no preset builds | 191 of 193 pass. The 2 failures are the known ones of #1509, in `main`'s own tests |
| Clang, `ci` preset: Evo with its logic, drawn, explain and control tests, the launcher's menu and runtime tests, `kinetra_capture` | Builds without a warning |
| `tidy_changed.py` (42 runs), clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `make_cards.py --check` for Evo, `check_test_input.py` on CI's folders, the tests of `tools/verify` (38, 1 skips itself) | Clean |
| `check_copies.py` | 5 places name the jobs *publish*, *render* and *source* of the removed `tour.yml`; they are `main`'s own workflows that have jobs of the same name |
| `python3 -B -m unittest discover -s tools/capture/tests`: Evo compiles with both film patches | 24 pass, 2 skip themselves |
| On 2ceb01b12: `dev-fast` for Evo and capture (999), `graphics` for Evo, the launcher and capture (166), the film patches, `tidy_changed.py`, clang-format, `check_math.py`, `check_comments.py`, `check_copies.py` | Clean. One observatory test failed because a sanitizer run used the same folder in `/tmp` at that moment; alone it passes |
| On dd63a295: the 29 soak and slow tests, and the whole `asan` suite (2424), which CI runs only after the merge | 29 pass; 2400 pass and 24 failed, all by how I ran them: 21 i4sim cases could not find their scenario files, because a compiler cache setting made the source path relative, and 3 observatory cases shared that `/tmp` folder. The first 21 pass from the build folder, the last 3 alone |

New tests:

- `pointing_tests.cpp` (no window, 23 cases with the tester's 7): a click or a tap on a creature's drawn top and beside it, at the first zoom and close by, on a desktop and on a phone upright and lying; a rock, wall or building before a creature; every kind of solid gives its card; what a creature carries; right click, long press and a held tool on the floor under the pointer; a drag keeps its floor by mouse and finger, also past the window's top; a pixel outside the window; the ring's card; the legend. For the switch: TAB in PLAY, in LAB with WORLD RULES open and shut, with a chosen creature, the debug menu and the settings panel; while typing a name; twice within one switch and in calm mode; during a drag and a long press; and a run of 600 frames with and without TAB, equal tick for tick.
- `scene_view_tests.cpp`, after the review: the map's frame shows its four sides in every view, in four window sizes, in a new open world and in the maze, the rift and the river at the widest zoom. It failed before the fix.
- `end_screen_tests.cpp`: TAB behind the card at the end of a run.
- `scene_view_tests.cpp`: the fingerprint test also runs with TAB pressed all the time; every kind of ground solid, now with the gate and the tool stones, shows its own color.
- `menu_tests.cpp`: Evo is now in the launcher's cases for VIEW by mouse, finger and arrow keys, for keeping the choice for the next start without touching another lab's, and for keys that move nothing while the panel is open. A damaged settings file is covered by the shared `saved_settings_tests.cpp`.

**Frame time** with the pointer moving over the world, release build, no vsync, best of seven medians. Processor time of one frame in ms (input and drawing), with the drawing commands left out:

| | 2D | 2.5D | 3D |
| --- | --- | --- | --- |
| ONE LINE after 600 s, 1280x800, all layers | 1.34 | 1.30 | 1.60 |
| Open world with 320 creatures, 1280x800 | 3.85 | 1.66 | 1.92 |
| The same with all layers | 6.38 | 5.20 | 6.94 |
| The same with explain mode on | 6.60 | 5.86 | 7.74 |
| The same with a click in every frame | 7.05 | 5.82 | 7.24 |
| 320 creatures, 390x844, all layers, explain mode | 6.47 | 5.25 | 6.62 |

At most 1.14 ms more than 2D (allowed: 2 ms).

**Not run:**

- A real graphics card, a phone and a browser. How dragging and tapping feel in 3D needs a person.
- Windows and the web build. CI builds them on the way to `main`.

## Review notes

**Tests with a new premise**, because the switch changes what they held:

| Test | Held | Holds now |
| --- | --- | --- |
| `explain_tests.cpp`, *no arrow key or gamepad button walks Evo's settings ...* (#1075) | Arrow keys do nothing in the open panel | They walk to a row and set it, and move nothing in the world. A click still works |
| `explain_tests.cpp`, *by the keyboard TAB picks a slider ...* (#1203) | TAB picks the next rule | R picks it, TAB does not, and R types a letter in a name |
| `explain_tests.cpp`, SETTINGS on a phone, and the words of the panel's rows | The panel starts with STATISTICS | It starts with VIEW, so DEBUG MODE is one row lower |
| `scene_view_tests.cpp`, *Evo has no VIEW row yet ...* | TAB leaves the view alone | TAB goes through the three views in PLAY and in LAB, and a held TAB goes one on |
| `menu_tests.cpp`, `has_views`, and `runtime_tests.cpp`, `has_view` | Evo is a lab without views | Evo is in every case that holds for a lab with views, with its fingerprint and ticks compared |

No test was weakened, skipped, pinned again or removed.

- `tools/capture`: `stage.cpp` no longer has an exception for Evo's panel. The recordings and the launcher's previews stay 2D.
- `tools/verify/impact.md`: `pointing_tests.cpp` and `evo/picking.*` select Evo's explain suite.
- The attention line of the brain panel is explained on the floor, while it is drawn from the creature's top. The difference is at most one creature's height, at one end of the line.
- `main` b123e145 is merged here because it removed the tour that this branch had changed. The train has since taken in the same commit, so the diff shows only this step.
- **For Kinetra:** SMB-M87/Kinetra#843, one function that caps the visible floor, and SMB-M87/Kinetra#887: at some zooms rounding drops a side of the map's frame that lies on the map's edge, in 2D on `main` too.

## Release video

Follow one creature in ONE LINE, press TAB twice while it walks, and click another creature by its top in 3D. Then turn to a village with smoke, huts and a cart in 2.5D, and drop food at a creature's feet. Stills of the panel and of a click in each view, desktop and phone, are ready.

Sessions: [manager](https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq) · [second manager](https://claude.ai/code/session_01PNJvEmpgUBjC2AQDuiJFHp) · [tester](https://claude.ai/code/session_01PNJvEpGmg4rpKRMb2RtA35) · [reviewer](https://claude.ai/code/session_01PNJvEoDMG951G8nNQTpTGD) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq

Effort: 1636.1k tokens written (≈ 2517 pages) · 336.4M read · $251.52 at 2026-12 prices, 07:37 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEovY1KyG8aHDqjvZwq","role":"manager","written":1636133,"read":336368382,"usd":251.52215898,"model":"opus","at":"2026-12-23T07:37:06Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
