# refactor(demo): hold Demo's debug layers in one kinetra::LayerSet and gravity in one store

*Pull request [SMB-M87/Kinetra-Lab#292](https://github.com/SMB-M87/Kinetra-Lab/pull/292), merged 2026-12-02 from `refactor/demo-layer-set-gravity`.*

## What and why

Refs #239. Step 2 of the Demo lane ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes)): `LayerSet` and one gravity. The design's problem table names both: "layers twice (`DebugLayers`, `PresentationOptions`), synced per frame" and "gravity stored three times (`DebugPanel`, `Application`, `World`)". **No recorded result changes and no capture changes.**

Before:

- `DebugLayers` was a struct of 16 flags with a hand-written `none()`. `DebugPanel::add_layer_entries` built a row per flag by hand and repeated "a layer lists its parts while it is on" twice.
- VELOCITY, PATHS and FORCES were stored a second time in `Application::presentation_` (`PresentationOptions`). Every frame `DebugPanel::apply` compared the two and sent `toggle_vectors` / `toggle_paths` to flip the copy; the renderer read half its layers from one store and half from the other.
- Gravity lived in `DebugPanel::gravity_` (the row), `Application::gravity_` (a copy flipped by `toggle_gravity`) and `World::gravity`, which the panel read back (`gravity.y != 0`) to decide whether to send the toggle.

Commits:

- **`test(demo): pin the layer rows, their parts' selection, gravity per scenario and the status's paths`.** Written against the old API, all pass on it:
  - LAYERS with every layer and part listed: label, order, depth, kind and swatch of each of the 16 rows; a click on a row switches that row alone.
  - A layer switched off keeps the selection of its parts (and the commands follow).
  - GRAVITY starts on in Gravity alone; outside Debug Mode the world falls only in Gravity; the row keeps its choice across Debug Mode.
  - The status's `paths ON/OFF` follows the PATHS row (graphics suite, through the real session and menu clicks).
- **`refactor(demo): hold the debug layers in one kinetra::LayerSet and gravity in Application alone`.**
  - `demo::Layer`, 16 values in the order of the rows; `parent_layer` gives FORCES for SEEK, AVOIDANCE, SEPARATION, RESULT and AIDS for ENCOUNTER, WANTED, TRAIL, SENSING, ALL BODIES; `layer_count = 16`; `Layers = kinetra::LayerSet<Layer, layer_count, parent_layer>`; `starting_layers` (VELOCITY, PATHS and every part but ALL BODIES, the old struct's defaults).
  - LAYERS rows come from one table, `layer_rows` in `debug_panel.cpp`, through `kinetra::add_layer_rows`; under reciprocal avoidance the SEPARATION row is left out of the table passed in, as before. A `static_assert` requires one row per layer.
  - `PresentationOptions`, `Application::presentation()` and `FrameCommands::toggle_vectors/toggle_paths/toggle_gravity` are gone. The renderer reads only the `Layers` it is given (`shows(...)`), and `status_text` takes the layers too; the session passes `panel_.layers(debug_)` to both. `FrameCommands` still carries what the scene must record (`forces`, `aids`, `trails`), now derived from the set.
  - Gravity: `Application::gravity()` / `set_gravity()` is the one store of the choice (starts on in Gravity). `advance` gives the world `{0, -9.81}` while it is chosen and Debug Mode is on, or in Gravity always; no gravity otherwise. The GRAVITY row reads and sets it; nothing reads `World::gravity` back.
  - Tests follow the API: `debug_panel_tests.cpp` reads the set; `presentation_tests.cpp` passes `Layers` to `render` instead of toggling the copy; one `application_tests.cpp` case uses `toggle_lock` in place of the removed `toggle_vectors` to show a rejected frame changes nothing.
  - Docs: Demo's README (debug menu text, structure diagram, file table, new invariant **One store each**, *A new debug layer*, test counts 44 and 9); `///` contracts on `Layer`, `parent_layer`, `Layers`, `starting_layers`, `DebugPanel::apply`/`layers`, `Application::gravity`/`set_gravity`, `FrameCommands::debug`, `render`, `status_text`.
- `main` (with #291) is merged in; the merge's tree equals the refactor commit's tree.

## Decisions

Settled before and not asked again: `kinetra::LayerSet` over the lab's enum, with parents and parts, the menu rows derived from it; one store per lab, no toggles per frame (wiki, *Shared concepts*); gravity one source (wiki, *Demo*).

| Decision | Choice | Why |
| --- | --- | --- |
| Where the layer set lives | `DebugPanel::layers_`, as `DebugLayers` did; the renderer and status get `panel.layers(debug_mode)` | Demo's layers were always the panel's; the copy in `Application` existed only to be synced. Dotio keeps its set in `Application` because its layers were there. Step 4 splits `DebugPanel` and `Application` and may move it with the rest |
| What the commands still carry | `forces`, `aids`, `trails`: what the scene records and the application keeps, derived from the set each frame | They are states the logic needs, not a second store; the characterization records the recorded forces and aids |
| The enum | `demo::Layer` in row order, `layer_count = 16` written by hand beside it, `parent_layer` as Kinetra#134's form | As Dotio (#278) |
| SEPARATION under reciprocal avoidance | Left out of the rows passed to `add_layer_rows`; stays a selected part | `add_layer_rows` documents "leave out a part that does not apply at the moment"; same rows as before |
| Where gravity's one store lives | `Application::gravity_`, the choice; the world's gravity is derived from it and `commands.debug` in every `advance` | `Application` already started it from the scenario and owns the scene; the panel row binds to it as RUNNING binds to `paused()`. The Debug-Mode gate moves from the panel into `Application`, which already reads `commands.debug`. `World::gravity` stays the engine's input, written only from this |
| The gate for a headless `Application` | Same rule as the panel had: gravity acts while chosen and in Debug Mode, or in Gravity | Without a panel no frame ever toggled gravity, so no headless caller changes |

`LayerSet` was enough: `selected`, `shows`, `deselect`, the `initializer_list` constructor as a constant, `operator==`, `add_layer_rows` and `LayerRow`. Nothing in Kinetra changed.

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: 23/23 passed, `scene_characterization_tests.cpp` untouched. It drives `Application` without a panel, so it exercises the new gravity gate (Gravity falls with `debug = false`; no other scenario has gravity).
- `kinetra_demo_crowd_characterization`: 4/4 passed, untouched.
- Captures: `kinetra_capture` for every Demo scene, the launcher scenes and Kinetra's five shared-UI clips (24 scenes, 2980 PNG frames), rendered from the base (`f4f1743`, the tests commit on `c8a456e`) and from this branch: `diff -r` finds no difference. `tools/capture/capture_media.sh build-graphics <the same 24 scenes>` changes nothing in `docs/media` or Kinetra's media that this branch could cause; see *Review notes* for two GIFs that were stale already.

## Verification

On `bc66846` (tree identical to the merge `2d5dc81` with `origin/main` `c8a456e`), Ubuntu 24.04, GCC 13, Kinetra pointer unchanged:

- `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): passed, no warnings.
- After the tests commit alone, on the old code: `ctest --preset dev -R '^kinetra_demo:'` **61/61**; `xvfb-run -a ctest --preset graphics -R kinetra_demo_graphics` **9/9**.
- verify_impact's Demo set: `ctest --preset dev -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_inspector_trace)' -LE soak -j4`: **133/133 passed**, the 23 characterization and 4 crowd-characterization lines among them.
- `cmake --build --preset graphics` and `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed** (Demo presentation, launcher runtime and smoke, capture smoke, every lab's graphics).
- Captures: 2980 frames byte-identical before and after (see *Recording*).
- Repeated by the coordinating session on `2d5dc81`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **464/464 passed**; `clang-format` 23.1.5 `--dry-run --Werror` on every tracked C++ file: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `git diff --check`: clean.
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- `render` used to read VELOCITY, PATHS and the FORCES gate from `Application::presentation()` and the rest from its `layers` argument. It now reads all of them from `layers`. In the session the two were equal after every `apply`, which is what the byte-identical captures show; a caller that renders without layers now draws no VELOCITY or PATHS, which is what the default `{}` says.
- `shows(part)` replaces "the part's flag" in the renderer: equal, because the old code only reached a part's flag behind its parent's (`options.forces`, `layers.aids`).
- The GRAVITY row is a hand-built check row (`action`/`active` on `Application`) instead of `debug_check` over a `bool &`, the same shape as RUNNING.
- **Stale GIFs on `main`, not from this branch.** `capture_media.sh` rewrites `docs/media/demo-clip.gif` and Kinetra's `docs/media/ui-launcher.gif` with different bytes, also from the base's frames (the frames are identical before and after this branch, and the GIF step is deterministic: a rerun gives the same bytes). Left out of this pull request; a media refresh can take them.
- `Scene::set_gravity` stays: `Application` is its only caller outside tests, and the terrain tests set gravity on a bare `Scene`.

---
_Generated by [Claude Code](https://claude.ai/code)_
