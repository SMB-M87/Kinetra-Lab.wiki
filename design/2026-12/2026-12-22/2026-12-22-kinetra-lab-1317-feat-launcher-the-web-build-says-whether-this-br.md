# feat(launcher): the web build says whether this browser keeps the data

*Pull request [SMB-M87/Kinetra-Lab#1317](https://github.com/SMB-M87/Kinetra-Lab/pull/1317), merged 2026-12-22 from `feat/475-step-3-web-keeps`.*

## Problem

The web build keeps settings, records, replays and scenes in the browser's `localStorage`. A browser may clear that, a phone's browser soonest, and nothing in the program says so. The plan (#1225, step 3) decided to ask the browser once to keep the data (T7) and to show its answer in the settings.

## Decisions

*Seen by the user: https://claude.ai/artifact/APY1oYQ65NRdixFhUZNyJV#q2-a on 2026-12-21*, option (a): a row of its own, THIS BROWSER, under IMPORT, in the web build only. Decided here, in the building of it:

| Decision | Choice | Why |
| --- | --- | --- |
| Asking | `WebStore` asks its page storage once when it is made; the page's side calls `navigator.storage.persist()` behind a page-wide flag, so a second store of the same page asks nothing | T7; Firefox may put a question to the person, and one is enough |
| The answer | `Keeping`: `unknown`, `may_clear`, `kept`. Only a promise that resolves to `true` is `kept`; refused, rejected, thrown and a missing `navigator.storage` are `may_clear`; no answer stays `unknown` | Nothing claims that the data is kept before the browser said so. The row shows `unknown` as MAY CLEAR; the notice says that the browser has not answered yet |
| The size | The bytes of the store's own entries, not `navigator.storage.estimate()` as T7 says | `estimate()` does not count `localStorage`: in CI's Chromium it counted 0 of 1 MiB written there |
| When the row is asked | At a lab's start, and again when the settings panel opens (`kinetra_lab::DataRows`); the panel is made anew only when a row's text changed | `SettingsOverlay` fixes a row's text when it is made, while the browser answers later and the size grows during play |
| A page without storage | KEEPS NOTHING. EXPORT KEEPS A COPY. | Not in the sketches: a browser that blocks `localStorage` leaves the run in memory, and neither sketched text is true then |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Asked once, and any answer leaves the store working | `storage_tests.cpp`; in Chromium `web_store.mjs` with eight answers: kept, slow, refused, rejected, thrown, silent, no `navigator.storage`, and Chromium's own | Unit, web check |
| The row's text and the notice for each answer | `menu_tests.cpp` | Dev |
| The answer that comes after a lab started shows at the next opening, in every lab | `guide_tests.cpp`, `menu_tests.cpp` | Unit, dev |
| The row on a phone | `runtime_tests.cpp`: 430 x 932, 932 x 430 and 1280 x 800, every lab, both texts: inside the panel's margins, clear of the next row, the panel and the notice inside the window | Graphics |
| The desktop keeps DATA FOLDER and shows no such row | `menu_tests.cpp`, the existing cases | Dev |

## What and why

Part of #475: step 3 of the plan #1225.

- The web build's settings panel says whether this browser keeps the data or may clear it, and how much there is; pressing the row explains it and points to EXPORT.
- The page asks the browser once per load to keep the data.
- Every lab has an explain card for the row.
- Records Kinetra `main` at 6725dc6b, which holds SMB-M87/Kinetra#708: the panel with the new row stays inside the page. The range also brings SMB-M87/Kinetra#688, SMB-M87/Kinetra#699 and SMB-M87/Kinetra#700.
- Ride-along from the review of #1260, in its own commit: the `hand_out` case requires the file in the folder, and a page that refuses a download shows the refusal in the replay studio's note.

## Release video

- **Title card** "Does your browser keep your data?"
- **Plain narration** The web version now tells you whether your browser promised to keep your settings and records, or may clear them.
- **Programmer narration** One call to `navigator.storage.persist()`, and a row in the settings panel that shows its answer. Film the web build at phone width: settings, THIS BROWSER, its notice.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area).

- `cmake --build --preset dev` and `cmake --build --preset graphics`: no warning.
- `ctest --preset graphics -L graphics -j3`: 290 of 290 passed.
- `ctest --preset dev -j4`, the whole preset: 2191 of 2212 passed. The other 21 are `kinetra_i4sim_pressure`, which look for their fixtures through `__FILE__`; `CCACHE_BASEDIR` in this container made that path relative. The same binary run from `build-dev` passes 21 of 21, and CI passes them.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` and `check_math.py` with `--base origin/main`, and `make_cards.py --check` for the four labs: clean.
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++; `tidy_changed.py --base origin/main`: 20 runs clean.
- Looked at captures of the panel at 430 x 932 (Demo, Dotio, i4sim) and 932 x 430 (Dotio), and of the notice at both sizes: the row matches the chosen sketch, nothing overlaps or leaves the panel.
- After the tester, with `main` 4e3dcca and Kinetra 6725dc6b merged in: `cmake --build --preset dev`: no warning; `ctest --preset dev-fast -E i4sim_pressure`: 2245 of 2245 passed, the panel case with both help sections open among them, and `kinetra_i4sim_pressure_tests` from `build-dev`: 21 of 21. After one more merge of `main` (04849c43, the skate park): its suites, `kinetra_menu`, `kinetra_lab_guide` and `kinetra_lab_storage`, 245 of 245. The graphics suite did not run again here; CI runs it.
- Not run here: the web build (no Emscripten in this container) and Windows. CI ran both on 6688a5a9, all checks green, 2481 of 2481 in `linux (build)`.
- CI's `web` job, in Chromium: `persist()` asked once per page; the row says KEEPS IT (14 KB) after a yes, also one that comes half a second late, and MAY CLEAR before any answer and after a refusal, a rejection, an exception, silence, no `navigator.storage`, and headless Chromium's own answer; the store writes and reads after each. `estimate()` counts 0 of 1048576 bytes written to `localStorage`.
- Not proved: Safari and Firefox, and a real phone.

## Review notes

- Look first at `kinetra_lab_storage_ask_to_keep` in `labs/shared/src/storage_web.cpp`, then at `DataRows` in `labs/shared/include/kinetra_lab/guide.h`.
- The new row made the panel taller than the 440 units it was scaled for (455 in Dotio, 485 in i4sim, with both help sections open), so its lowest buttons left the page. The tester showed it; SMB-M87/Kinetra#708 scales the panel by its own height, and this pull request records it.
- When a text changed, the help sections fold again at the next opening.

### For the next worker

- Step 4 (`take_in`): `labs/shared/tests/include/kinetra_lab/testing/page_storage.h` has the page storage in memory for any suite that links `kinetra_lab_testing`.
- `web_store.mjs` passes a second argument to a check page as `keeps&arg=<answer>`.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnbqaqYG4bghuu53sw), the step by its subagent · [second manager](https://claude.ai/code/session_01PNJvEo9gkbfyC8RKgxeXqh) · [tester](https://claude.ai/code/session_01PNJvEpJwduyj2mWKjVZ7w4) · [reviewer](https://claude.ai/code/session_01PNJvEpbSLTfFuPGgk18pyQ) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2)

Effort: 226.6k tokens written (≈ 349 pages) · 48.5M read · $34.41 at 2026-12 prices, 02:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnbqaqYG4bghuu53sw","role":"manager","written":226609,"read":48474198,"usd":34.4118958,"model":"opus","step_model":"opus","at":"2026-12-22T02:32:17Z"} -->

Effort: 59.4k tokens written (≈ 91 pages) · 18.0M read · $10.67 at 2026-12 prices, 05:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo9gkbfyC8RKgxeXqh","role":"manager","written":59443,"read":17983802,"usd":10.67,"model":"opus","at":"2026-12-22T05:38:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
