# refactor(dotio): keep the debug layers in kinetra::LayerSet

*Pull request [SMB-M87/Kinetra-Lab#278](https://github.com/SMB-M87/Kinetra-Lab/pull/278), merged 2026-12-01 from `refactor/dotio-layer-set`.*

Step 2 of 4 of Dotio's step onto the base ([#236](https://github.com/SMB-M87/Kinetra-Lab/issues/236)): `Layers` on `kinetra::LayerSet`. Based on `refactor/dotio-event-log`; stack, bottom-up: `refactor/dotio-event-log` → `refactor/dotio-layer-set` (this) → `refactor/dotio-state-machine` → `refactor/dotio-pipeline`.

## Problem

`dotio::Layers` (`labs/dotio/include/dotio/debug/layers.h`) was a struct of flags, two nested structs of parts and a `std::array<bool, 6>` whose indices a comment explained, with HIDING HITS as `paths[5]`; `add_layer_entries` (`labs/dotio/src/debug/menu.cpp`) built a row per flag by hand and repeated the rule "a layer lists its parts while it is on" three times. The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#shared-concepts) settled one form for all labs, `kinetra::LayerSet` ([Kinetra#134](https://github.com/SMB-M87/Kinetra/pull/134), which names how Dotio moves onto it).

Goals:

- Dotio's layers are one `kinetra::LayerSet` over its own enum, with FORCES, AIDS and PATHS as parents of their parts.
- The LAYERS rows come from one table through `kinetra::add_layer_rows`: same rows, order, depth, colors and starting selection.
- The presentation draws what it drew: every screenshot byte-identical.

Non-goals: new layers; a change in what starts selected; the settings panel.

## Decisions

Settled with the user on 2026-11-30 and not asked again: `kinetra::LayerSet` over the lab's enum, with parents and parts, the menu rows derived from it; one store per lab; labels and which layers exist stay in the lab.

Details chosen within that design:

| Decision | Choice | Why |
| --- | --- | --- |
| The enum | `dotio::Layer`, 21 values in the order of the menu rows; `parent_layer` gives FORCES, AIDS and PATHS for their parts; `layer_count = 21` beside it | As Kinetra#134's table has it; HIDING HITS is a layer of its own instead of `paths[5]` |
| STATISTICS and FRAME TIMES | Not in the set: `Application::statistics` and `Application::frame_times`, plain flags | They are toggles of the settings panel, and `kinetra_lab::settings_rows` borrows a `bool` each (`labs/shared`, outside this lane). That leaves the 21 layers Kinetra#134 counts |
| What starts selected | The constant `starting_layers`: the parts of FORCES and of AIDS except ALL BODIES | What the struct's default member values were; a new `LayerSet` has nothing selected |
| What the presentation asks | `shows(part)` for a part, `selected(layer)` for a layer | `shows` is "it and its parent are selected", which is what each drawing condition spelled out |
| The row table | `layer_rows` in `menu.cpp`, one `LayerRow` per layer with its swatch | It needs `state_color` for the PATHS parts, which `layers.h` does not include |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Same rows, order, depth, colors; a part's row switches that part alone; parts keep their selection while their layer is off | The existing menu cases, on the set; new case `the layers section lists every layer and part in its order and depth when all are on`, which also clicks every row and compares the whole set | Targeted |
| Same starting selection | New case `a new game has no layer on and the parts of forces and aids selected except all bodies` | Targeted |
| The presentation draws what it drew | The graphics cases; five screenshots compared byte for byte with `docs/media` | Full |
| The capture tool's clicks still find their rows | `kinetra_capture` suite | Targeted |
| No recorded result changes | Fingerprint, characterization, determinism case | Targeted |

## What and why

`Layers` is `kinetra::LayerSet<Layer, layer_count, parent_layer>`; `debug_menu` builds LAYERS with `add_layer_rows` over `layer_rows`; the presentation and `Application` read the set; STATISTICS and FRAME TIMES are flags of `Application`. The suites and the capture tool's tests (`tools/capture/tests/capture_tests.cpp`, four lines that read `application.layers`) follow. Two new cases. Dotio's README describes the enum, the set and the rule for parts.

Part of #236.

## Verification

On `8208733`, rebased on `main` at `4e6adbc` (Kinetra `1bd5404`), Ubuntu 24.04, GCC 13.3:

- `cmake --build --preset dev`: no warning. Recorded results: 3 of 3 unchanged.
- `ctest --preset dev -R '(^kinetra_dotio)|(^kinetra_capture)|launcher|(^kinetra_verify_impact$)|(^kinetra_math_check)' -E soak`: 118 of 118 passed.
- `ctest --preset graphics -L graphics -R '(kinetra_dotio_graphics|kinetra_smoke:dotio)|(kinetra_capture_smoke)'`: 16 of 16 passed.
- `kinetra_capture <dir> dotio dotio-preview dotio-debug dotio-settings dotio-aids`, `cmp` against `docs/media`: 5 of 5 byte-identical, the debug screenshot with every layer on among them.
- Mutations, each restored after:

  | Mutation | Result |
  | --- | --- |
  | Two rows of `layer_rows` with their layers swapped | 1 case fails |
  | ALL BODIES no part of AIDS | 5 cases fail |
  | `starting_layers` without TRAIL | 3 cases fail |
  | `mark_aided` ignores ALL BODIES | 1 case fails |
  | The trail kept while AIDS is off (`selected` for `shows`) | survives: an enemy is aided only while AIDS is on, so no trail exists then; an equivalent mutant |

- `check_math.py --base origin/main`: nothing new. `check_docs.py`, `clang-format --dry-run --Werror`, `git diff --check`: passed.
- Not run: the two Dotio clips (`dotio-clip.gif`, `dotio-debug-clip.gif`); their click script is covered by the capture suite's case on the debug clicks and by the smoke run.
- Pending: the pull request's CI.

## Review notes

- **Outside `labs/dotio`.** `tools/capture/tests/capture_tests.cpp` reads Dotio's layers and had to follow to compile; nothing else of the tool changes here.
- **`layer_count` is written by hand** beside the enum, as Kinetra#134's review notes say; a case walks all 21 values and requires the row table to have that many rows.
- **STATISTICS and FRAME TIMES moved** from `layers.statistics` to `Application::statistics`. Moving them into the set needs `settings_rows` to take something other than a `bool &`, which is `labs/shared` and every lab's concern.
- No capture changes: the menu shows the same rows.

---
_Generated by [Claude Code](https://claude.ai/code)_
