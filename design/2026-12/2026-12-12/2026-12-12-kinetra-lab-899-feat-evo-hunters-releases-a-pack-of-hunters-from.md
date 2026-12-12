# feat(evo): HUNTERS releases a pack of hunters from the hand's own founder (#694 step 3)

*Pull request [SMB-M87/Kinetra-Lab#899](https://github.com/SMB-M87/Kinetra-Lab/pull/899), merged 2026-12-12 from `feat/694-hand-hunters`.*

## What and why

Part of #694

Step 3 of the plan in #884: **HUNTERS**, the hand's fifth tool. A right click releases a pack of three hunters at the pointer, mutated copies of a hunter founder the hand holds apart from the world's founders (T6), so no hunter rescue starts from it: the pack lives while it catches grazers and dies out when it cannot. CARRY and FLOOD stay listed in #694.

- `World::release_hunters(point, founder)` places `hand_hunters{3}` hunters within `hand_radius`, as `scatter_food` places its pieces from the world's placement stream (both now share `hand_square` and `hand_point`, which draw exactly as before), each arriving as a rescued founder does: a newborn's energy, under `flow` its body and grains booked as imports. `World::pack_size(point, founder)` says how many would land, from the same margin as the release (fewer at the population limit, none outside a walled world), for the preview. Counted in `Tally::hand_hunters`, which `touched()` and the keyed `hand` line (`hand hunters 3`, no new version) carry.
- `Application::give_hunter_founder()` holds the hand's founder; `tool_available(hunters)` is true where one was given. `create_session` takes it as an optional last argument.
- Composition roots: the launcher sends the seed's hunters' pupil (Demo) to school with every habitat's first start and gives it to every habitat; it is the world's founder too only where the habitat has hunters. `kinetra_evo` gives its own hunter founder where it has one, else Demo's pupil, printed as it goes to school, or a random hunter with `--unschooled`; a stored world its own hunter founder, or none. The release's stored open world goes to no school, so its hand has none and HUNTERS is dimmed there; its toolbar and touch buttons' explain card there says why (`evo.hand.hunters_absent`: this world has no hunter to release), as the orchestrator asked; so does any stored world without a hunter founder. `kinetra_sessions` and the capture tool start Evo through the launcher's registrations, so they follow.
- The preview: a ring of `hand_radius` in the hunters' red (the theme's danger color, as their rims) with RIGHT CLICK: HUNTERS, or a dim small ring with NO ROOM HERE. How the ring shows the pack's size is U2's switch point, `pack_look`; provisionally `figures`.
- Button `5` with a red swatch, touch button `5` above DROUGHT, digit key `five`, cards `evo.hand.hunters`, `evo.hand.hunters_absent` and `evo.hand.hunters_button`.
- Left over from step 2's review: the drought countdown rounds up without `ticks + per_second - 1` (which wrapped near `UINT64_MAX`); the countdown and FIRE's feedback move below the frame-time graph while it shows (`top_right_line`); an explain test of `evo.hand.drought_countdown` while a drought runs. Step 1's comment wrap in `presentation.h` is done.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| U2 (look, provisional) | `pack_look = PackLook::figures`: one hunter figure per hunter of the pack in a row across the ring's upper half (clear of the hint). Mockups (a) figures, (b) number, (c) hint: https://claude.ai/artifact/53C1cvo4ovoedwbxoUTM6Z | The pack reads as creatures before a word is read, and shows a smaller pack where the meadow is nearly full. The pick changes one constant |
| Which roots give the founder | Every habitat of the launcher, every world `kinetra_evo` founds, and a stored world's own hunter founder; not a stored world without one, such as the release's open world, where the dimmed button's card says why (accepted by the orchestrator for this round on that condition) | T6 says "available where a hunter founder was given". The launcher already schooled the hunters' pupil for the worlds with hunters; schooling it for every habitat costs one pupil more in a seed's first wait (cached per seed). `kinetra_evo` schools it before the window opens and prints it: as long as one grazer pupil, about a quarter more of the start (8 s in all with `build-graphics` for `--seed 42`; the review measured 37 s → 61 s on `build-dev`); `--unschooled`, which the smoke runs use, takes a random hunter at no cost. The stored world starts without any school, and making it wait for one pupil would undo that |
| Hunter color | The theme's danger color | It is the hunters' rim, the census's and the graph's color already, so the button says "hunters" |
| Preview and click | `pack_size` and `release_hunters` take the same founder and margin | The review found a founder of another body size could make them disagree near a wall |
| Placement | Shared helpers with `scatter_food`, same draws | One rule for where the hand puts things; scatter_food's draws stay identical, so every fingerprint holds |

## Release video

- **Title card**: "The hand releases hunters"
- **Plain narration**: In a meadow without hunters, pick 5 and right-click near a group of grazers: three hunters appear and chase. No more ever walk in; when they cannot catch enough, the pack dies out and the meadow is the grazers' again.
- **Programmer narration**: The pack is drawn from the world's own random stream, so the same clicks give the same world. Its founder is held by the hand, not the world, so the hunter rescue never starts: the counter says TOUCHED BY HAND: HUNTERS 3. Film MEADOW, seed 42, a release at about 30 s near the largest group, and the census's hunters row until it reaches 0.

## Verification

Full (composition roots change):

- `cmake --build --preset dev` of `kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests kinetra_menu_tests kinetra_demo kinetra_dotio kinetra_i4sim`, warning-free; `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)|(^kinetra_menu:)|(^kinetra_math_check$)'`: 468 of 468 pass; after the dimmed card's commit `ctest --preset dev -R '^kinetra_evo_explain:'` 27 of 27 and the Evo graphics and smoke tests 45 of 45. After the review's fixes (3ca4400): `ctest --preset dev-fast -R '(^kinetra_evo:)|(^kinetra_evo_explain:)'` 360 of 360, `ctest --preset graphics -R '^kinetra_evo_graphics|^kinetra_smoke:|^kinetra_graphics:(Evo starts|.*alone)'` 59 of 59, tidy 22 runs clean, and a window start of `kinetra_evo --seed 42 --frames 5` prints the hand's school.
- `cmake --build --preset graphics`; `ctest --preset graphics -L graphics -R '^kinetra_graphics:|kinetra_capture|^kinetra_smoke:|kinetra_evo_graphics'`: 74 of 74 pass, the smoke runs of every graphical executable (`launcher-evo`, `evo`, `evo-record` among them) and the capture tool's included.
- clang-format 23 `--dry-run --Werror` on the changed files; a Clang `-fsyntax-only` check with the Lab's warnings of each changed `.cpp`; `tools/tidy/tidy_changed.py --base origin/main`: 22 runs clean (one finding, `bugprone-optional-value-conversion`, fixed in 45a29be).
- `tools/math_check/check_math.py --base origin/main`: nothing new; `check_docs.py`, `check_copies.py --base origin/main` and `make_cards.py --check`: clean.

## Review notes

- The look is provisional until the user's pick (U2); the train merges to `main` only after it.
- The preview's ring cannot be read in a graphics test: the presentation reads the window's own pointer (`runtime.input()`), which a test does not move. `application_tests.cpp` holds the preview; the graphics case reads the button and the release.
- The launcher test "Evo starts each launcher configuration" now expects the school wait at MEADOW (with the hunters' pupil) and not again at MEADOW WITH HUNTERS, and checks HUNTERS is offered everywhere but in the release's world.
- `hand_hunter()` in `main.cpp` has no headless test (the review's nit): it lives under `EVO_RUNTIME` in the program's root, and only the smoke runs and the launcher's test reach the roots.
- For the next worker: compute a tool's preview and its action from the same inputs (the review's proposed check). a tool's founder or other program-given input goes on the Application (`give_hunter_founder`) and through `create_session`'s last argument; the roots are `launcher/src/applications.cpp` (`start_evo`) and `labs/evo/src/main.cpp` (`hand_hunter`), and the capture tool and `kinetra_sessions` follow the launcher. A tool that places things in the world can use `World::hand_square` and `hand_point`. `HandPreview::pack` is a count beside the ring; a tool with a count of its own can reuse it. Six digit keys remain in `tool_keys`: a sixth tool (CARRY) is the last that fits without adding keys. Mockups of a preview: the throwaway patch overrides `runtime.input().mouse` in `pointer_on_world` and `draw_hand_preview` from an environment variable and sets the tool, then `kinetra_capture <dir> study-evo` (1920x1080).

Sessions: [worker](https://claude.ai/code/session_01PNJvEoQXUmf6bbSYLqgEsd) · [manager](https://claude.ai/code/session_01PNJvEpsu2zystqMFWvoVVr)

Effort: 173.0k tokens written (≈ 266 pages) · 77.0M read · $23.89 at 2026-12 prices, 04:16 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoQXUmf6bbSYLqgEsd","role":"worker","written":172990,"read":76999546,"usd":23.89092276,"at":"2026-12-12T04:16:30Z"} -->

https://claude.ai/code/session_01PNJvEoQXUmf6bbSYLqgEsd

---
_Generated by [Claude Code](https://claude.ai/code)_
