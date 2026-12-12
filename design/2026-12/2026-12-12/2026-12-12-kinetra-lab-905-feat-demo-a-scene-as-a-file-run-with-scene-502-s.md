# feat(demo): a scene as a file, run with --scene (#502 step 4)

*Pull request [SMB-M87/Kinetra-Lab#905](https://github.com/SMB-M87/Kinetra-Lab/pull/905), merged 2026-12-12 from `feat/502-step-4-demo-scene-file`.*

## Decisions

Step 4 of the plan in #901 ("Step 4: Demo's scene as a file"), on T4, T6, T7 and O2's advice (placement only; TERRAIN is no scene file). Choices this step made on top:

| Decision | Choice | Why |
| --- | --- | --- |
| A file's world has no built-in scenario | `Simulation::scenario()` returns `std::optional<Scenario>`, none for a file; a new `name()` holds the built-in's label or the file's name, which the title and the HUD show | A file is not one of the twelve scenes; every `scenario() == Scenario::x` caller compiles and stays right unchanged, and no enum value outside the launcher's order is needed |
| The layout's constructor | `Simulation(layout, seed, name, length_scale)` and `Application(seed, layout, name)`; `arrange_layout` now builds the script before any body, so a plan that does not fit the homes throws before anything is built (#903's review note) | The built-ins go through the same path, so their recordings hold |
| The session overload | `create_session(seed, layout, name, guide)`: no `count`, which only Terrain reads; a `name` for the title | The plan's `(count, seed, layout, guide)` had no place for the file's name |
| Props in a file | A file with `"props": true` has GRAVITY chosen and its shapes fall without Debug Mode, as in Gravity | A file written from GRAVITY must run as GRAVITY does; the round-trip test checks `gravity()` too |
| Numbers in a file | Each float written as its shortest decimal that reads back to the same float (`0.55`, not `0.550000011920929`) | Files a person reads and edits; written, read and written again gives the same text (tested for all eleven) |
| Proof of "unchanged" (T6) | Per authored scene, the world from the file and the code's world run 600 ticks side by side with every moving body's motion fingerprinted each tick: bit for bit equal | The text written again is the same, so the layout read back holds bit-equal values, and `arrange_layout` gets equal inputs; the only other differences, `scenario()` (compared only with TERRAIN in `simulation.cpp`) and `falls_alone_` (equal to the old `scenario() == gravity`), change nothing, so the file's world is the code's and the recorded lines (2400 frames with input) hold for it. The 600 ticks check that directly; running the characterization's recorder on a layout would rebuild its harness for no further check |
| Limits (T7) | Agents and walls at most 200; every point (homes, player, wall centers, stops, roam corners, lure loops) inside `scenario_area`, now public; radius 0.2 to 2; pause 0 to 60; lure speed above 0, at most 30; start 0 to 10000; one list of stops (two or more points) and one slot per agent; a lure loop of some length; a known script, one at most | Each makes `Simulation`'s constructor of a layout never throw for a file read without problems |
| `--scene` on `kinetra_demo` | Read before any window; a missing file or one with problems prints every problem (`  /data/radius: 0.05 is below 0.2`) and exits with 2; `--inspect` refuses `--scene` | As the plan says; the inspector trace stays on built-in scenes |

## What and why

Part of #502

Demo's scene as a file a person edits and runs without a build: `demo.scene` version 1 in the shared envelope of step 1, holding the `SceneLayout` that step 3 made of every authored scene. `scene_json` writes a layout, `read_scene` reads one with every problem and its JSON pointer, and `kinetra_demo --scene <file>` plays it. Every built-in scene written and read back gives the code's world, bit for bit.

## Release video

- **Title card** Your own scene, from a file
- **Plain narration** Open `two-groups.json`, move the doorway's walls a few units, save, and run `kinetra_demo --scene two-groups.json`: the scene plays with the new doorway, no build. Then type `"radius": 0.05` and run again: the program lists the problem and where it is.
- **Programmer narration** The file is a `SceneLayout` in the shared scene envelope; `read_scene` reads it strictly and lists every problem with its JSON pointer, and `Simulation`'s constructor of a layout builds the same world as a built-in. Step 5 films it from the launcher's MY SCENES.

## Verification

Block `lab`, on `a4bc7287`:

- `cmake --build --preset dev` of the impact targets (`kinetra_demo_tests` … `kinetra_demo_scene_file_tests`, `kinetra_demo_explain_tests`, `kinetra_evo_tests`); `ctest --preset dev-fast -R` the impact regex plus `^kinetra_evo:`: 570 tests, all passed (after fixing the impact row that `kinetra_verify_impact` caught).
- `kinetra_demo_scene_file_tests`: 5 cases, 21185 assertions, 6.6 s in the dev build.
- `cmake --build --preset graphics --target kinetra_demo_presentation_tests kinetra_demo kinetra_runtime_tests`; `ctest --preset graphics -L graphics -R '(kinetra_demo_graphics|kinetra_smoke:demo)|(^kinetra_graphics:(settings pause toggle|SCENARIOS in demo))'`: 17 passed, `kinetra_smoke:demo-scene` among them.
- `kinetra_demo --scene labs/demo/tests/data/broken.json` prints its 4 problems and exits with 2, a missing file exits with 2: by hand, and since 625eae57 as `kinetra_demo_arguments:scene-{broken,none}-exit` ([scene_exit.cmake](labs/demo/tests/scene_exit.cmake)), which check the code; 9 of 9 `^kinetra_demo_arguments:` passed.
- clang-format 23 `--dry-run --Werror` on the changed files; Clang `-fsyntax-only` on every changed `.cpp`; `tidy_changed.py --base origin/main`: 9 runs clean.
- `check_math.py`, `check_docs.py` (63 files), `check_copies.py --base origin/main`: clean; `python3 -B -m unittest discover -s tools/verify/tests`: OK.

## Review notes

- Look at `scene_file.cpp`'s readers against T7, and at the `std::optional<Scenario>` change in `simulation.h`.
- Step 2 (Dotio) runs beside this one; this step touches no shared argument reading or the launcher, so the two do not overlap.

### For the next worker

- `demo::read_scene(text)` gives a `SceneFile {name, summary, layout, problems}`; it plays when `playable()`. For a person's list: `kinetra_lab::user_scenes(store, "demo", demo::scene_format, {}, demo::read_scene_data)` (the reader is a `SceneCheck` as it stands).
- Run one with `demo::create_session(seed, file.layout, file.name, guide)`; `Simulation::scenario()` is none for it, `name()` its name. A built-in's file: `demo::scene_json(demo::builtin_layout(s), label, summary)`.
- The launcher's `Options::demo_scenario` still names a built-in; a file scene's SCENARIOS button opens Demo's page as before.
- `encode_scene` indents arrays one element per line, so a written built-in is long (FLEET's agents take three lines each); the README's example was hand-written compact.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnxiwMy3BbttNbTdNn) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 92.8k tokens written (≈ 143 pages) · 25.3M read · $10.44 at 2026-12 prices, 05:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnxiwMy3BbttNbTdNn","role":"worker","written":92786,"read":25310158,"usd":10.4398049,"at":"2026-12-12T05:38:50Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
