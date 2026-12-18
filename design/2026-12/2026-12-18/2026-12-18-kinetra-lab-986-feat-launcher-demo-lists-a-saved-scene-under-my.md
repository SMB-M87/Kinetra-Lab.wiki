# feat(launcher): Demo lists a saved scene under MY SCENES at once (#919)

*Pull request [SMB-M87/Kinetra-Lab#986](https://github.com/SMB-M87/Kinetra-Lab/pull/986), merged 2026-12-18 from `feat/919-my-scenes-at-once`.*

## Problem

Kinetra's launcher built its menu once per run, so a scene that SAVE AS FILE wrote, or a file added in the data folder, appeared under MY SCENES only after a restart. SMB-M87/Kinetra#415 added `ApplicationRegistration::refresh`; this pull request gives Demo's registration one.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| When Demo's scenes are listed | Whenever Demo's page opens and whenever a session of Demo returns to the menu, through `ApplicationRegistration::refresh` | Covers both the issue's cases: after SAVE AS FILE (its notice asks for the page), and a file added or changed in the data folder (the card opens the page) |
| Order of the configurations past the built-ins | The `--scene` file, then the SAVE AS FILE rows, then the person's scenes in the order the run first listed them; new scenes are appended | The menu's focus follows an index, not a name (#415). SAVE AS FILE's notice goes back to the page focused on the row that ran, so that row must keep its index after the new scene is listed |
| A scene that leaves the store during the run | Its configuration stays and says the file no longer exists, and a card in its place says so until the launcher starts again. MY SCENES's cards follow the order the run first listed the scenes. A broken scene gets a configuration too, which a card starts once the file is fixed | `LaunchMenu::replace_choice` restores the focus by configuration and by card place, so neither may move, or the focus would jump to another scene (tester's and reviewer's findings) |
| Scope (orchestrator, 2026-12-18) | (b): `Options::scene_files` stays off in the product, and the listing is live behind the option. No `+` card, IMPORT's "a later version" message and the docs' "`+` card" wording stay | #937 records the user's decision of 2026-12-16: MY SCENES and SAVE AS FILE leave the UI until a `+` card, whose look is the user's choice and not designed yet |
| SAVE AS FILE on the web (`Options::page_files`) | **Proposed: hidden.** MY SCENES there names IMPORT under MY DATA as the way a scene comes in. Stays open for the `+` card | Trade-off: on the web SAVE AS FILE would write into the browser's storage, which no text editor opens, so its point ("change it in a text editor") only works through EXPORT, then editing the bundle, then IMPORT. Shown, it would give a starting scene to copy; hidden, MY SCENES says the one way that works. Advice: hidden until the `+` card's design decides how a scene is made on the web |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| SAVE AS FILE, then Demo's page: the new scene is there and runs | `kinetra_menu`: through a `SessionHost` and `LaunchMenu`, the notice's Enter refreshes the page, focus stays on the SAVE AS FILE row, the scene is listed after a scene listed earlier, and it starts | Unit |
| The same, drawn | `kinetra_graphics`: SAVE AS FILE's notice renders, the page draws, and the saved scene runs and renders for 10 frames | Graphics |
| A file added, changed, broken, fixed or removed in the data folder | `kinetra_menu`: each refresh lists it; the configurations keep their indices, a removed scene's configuration says "no longer exists" | Unit |
| `--scene` with a person's scenes | `kinetra_menu`: `scene_selection()` is the first configuration after the built-ins | Unit |
| Web: no SAVE AS FILE, an imported scene listed and running | `kinetra_menu` with fake page files; `tools/web/web_store.mjs` loads `kinetra_lab_web_scenes_check.html`, which presses MY DATA's IMPORT, takes a scene through the browser's picker, and after a reload finds it under MY SCENES and runs it | Unit, web page (CI) |
| The product without scene files | The existing tests: Demo's registration has no `refresh`, and its page lists the built-ins alone | Unit |

## What and why

Closes #919

Demo's MY SCENES now lists a person's scene files anew whenever Demo's page opens. A scene that SAVE AS FILE wrote shows at once, and so does a file added, changed or removed in the data folder. The option stays off in the launcher until the `+` card. A web page check covers IMPORT, a reload, and the listed scene running.

## Verification

- `cmake --build --preset dev --target kinetra_menu_tests` and `ctest --preset dev -R '^kinetra_menu:'`: 75 of 75 pass.
- `cmake --build --preset graphics --target kinetra_runtime_tests kinetra`, then `ctest --preset graphics` on the new case, "every launch…" and every `kinetra_smoke:launcher*`: all pass.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; a Clang `-fsyntax-only` check with `-Werror` of `applications.cpp`, `menu_tests.cpp` and `web_scenes_check.cpp`; `tidy_changed.py --base origin/main`: clean on the 4 changed C++ files.
- `check_math.py`, `check_docs.py` and `check_copies.py --base origin/main`: clean.
- Not run here: the web build and `tools/web/web_store.mjs`, because this container has no Emscripten. CI's web job runs them; `node --check` passes on the script.

## Review notes

- `launcher/src/applications.cpp`: `scene_rows()` now takes the run's `known` scenes and appends to them; `demo_choice()` builds Demo's choice and is called once by `applications()` and then by `refresh`. The session factory reads `starts` from the same shared `DemoScenes`.
- `launcher/tests/web_scenes_check.cpp` is built only by the `web` preset (`CMakePresets.json`'s build list), as `kinetra_lab_web_store_check` is.

### For the next worker

- MY SCENES and SAVE AS FILE are live behind `Options::scene_files`, which `launcher/src/main.cpp` still never sets. The `+` card only needs to switch it on (and pass the web's `page_files`, which `main.cpp` already does). Then change IMPORT's "a later version" message (`launcher/src/my_data.cpp`) and the "`+` card" sentences in `docs/scenes.md`, `labs/demo/README.md` and `launcher/README.md`. Whether SAVE AS FILE shows on the web is still open: this pull request hides it.
- `LaunchMenu` focus follows an index: append new configurations, never insert. `scene_selection()` relies on the `--scene` file sitting right after the built-ins.
- Reviewer's nit, left for the `+` card: when every listed scene has left the store, MY SCENES's text says "No scene files yet" while it still shows the gone scenes' cards (`scene_rows()` in `launcher/src/applications.cpp`).
- `alone()` (`launcher/src/alone.cpp`) rebuilds a registration field by field: a new field of `ApplicationRegistration` must be passed on there too.
- `host.choices()` returns a copy: `const auto &x = host.choices()[i].configurations` dangles.
- The first `git checkout -b` after `git fetch` failed silently because a submodule fetch errored (`not our ref`); check `git branch --show-current` before committing.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn3KjiMdMqL9DQL8ME) · [orchestrator](https://claude.ai/code/session_01PNJvEoQD8QGK8ZJttZ7pgn)

Effort: 82.0k tokens written (≈ 126 pages) · 47.7M read · $13.70 at 2026-12 prices, 08:48 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn3KjiMdMqL9DQL8ME","role":"worker","written":82029,"read":47671449,"usd":13.69977874,"at":"2026-12-18T08:48:20Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
