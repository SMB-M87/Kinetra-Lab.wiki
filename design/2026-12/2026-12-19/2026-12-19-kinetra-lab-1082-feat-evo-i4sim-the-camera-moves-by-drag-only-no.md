# feat(evo,i4sim): the camera moves by drag only, no WASD, arrows, gamepad or move stick

*Pull request [SMB-M87/Kinetra-Lab#1082](https://github.com/SMB-M87/Kinetra-Lab/pull/1082), merged 2026-12-19 from `feat/1075-drag-only-camera`.*

## Problem

In Evo and i4sim nobody steers an agent or a player, yet WASD, the arrows, a gamepad and an on-screen move stick moved the camera there, and the mouse could not drag it. The user wants keys and gamepad only where a player is steered, in Demo and Dotio; in Evo and i4sim the camera moves by click and drag, or by a drag on a phone.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How far "off" goes | WASD, the arrows and the gamepad do nothing in Evo and i4sim, menus and panels included; the launcher keeps them | The user, [decided](https://github.com/SMB-M87/Kinetra-Lab/issues/1075#issuecomment-7865106458) |
| How the labs drop them | Each session reads `kinetra_lab::pointer_only(input)` first, which clears those fourteen keys (`steering_keys`) with Kinetra's `without_keys(Input, keys)` | The engine's panels read the arrows and the pad through `ui_actions`, which a lab's bindings do not reach; dropping the keys at the session's door reaches every panel at once |
| Which button drags | The left: `Bindings::drag` (SMB-M87/Kinetra#537), `point` empty; a press within the tap slop is a click at its release, one past it pans | The orchestrator's decision in the same form; the same threshold as a finger, so a drag never selects or follows |
| A press a panel took | The session clears `drag_from` at a press its chrome took (Evo: the map, the Statistics panel, the overlays' legend, the debug menu; i4sim: the debug menu and the inspector), so its release points nowhere | Those panels act at the press; without it the release would select in the world under them |
| Where a mouse drag pans | Evo: from the meadow only, as a finger; i4sim: unless it began on a panel, for the mouse and the finger alike | Each lab's existing rule for where its world starts |
| i4sim's pan | `ViewControl::move_camera` takes the drag in pixels, as Evo's drag, and drops its pan speed | No key pans any more, so nothing pans by time |
| The move stick | Gone in both labs; Evo's `G` and i4sim's `R` stay | The user's decision; a finger drag pans already |
| Zoom and other keys | Wheel, pinch, F, Space, T, V, Q, E, R, G, 1 to 6, Ctrl and Enter stay | The decision keeps them |
| The MY DATA notice and import wait over Evo and i4sim | They keep the pad: `WithMyData` hands them the raw input | They are the launcher's screens, not the lab's panels, and the decision lets the launcher keep the keys and the pad; the lab under them still gets `pointer_only` input |
| Demo and Dotio | Unchanged; a test per lab holds keys and the gamepad there | Out of scope, and held so |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No steering key or gamepad button pans, and none reaches the session | Evo and i4sim explain: "no arrow key, WASD or gamepad button pans the camera" (camera and device unchanged) | Targeted |
| No arrow key or pad turns i4sim's blueprint page; a click on the page arrow does | i4sim explain: "the blueprint screen shows nothing without an explain card" | Targeted |
| A mouse drag pans, a still click keeps its meaning | Evo explain: dragged left pans right and keeps the followed creature, a still click follows; i4sim explain and controller: drag pans by its pixels, a still click pans nothing, a drag selects nothing | Targeted |
| A finger drag pans | Both labs' explain: "a finger dragged left pans right" | Targeted |
| No card and no settings row names WASD, the arrow keys, a gamepad or a stick | Evo and i4sim explain: "no card and no settings row of … names WASD, the arrow keys, a gamepad or a stick" over every card field and every settings row, label and help line (mutation: `WASD / ARROWS  FREE CAMERA` back in Evo's SIM CONTROLS row, a gamepad line in an Evo card, `STICK  MOVE` in i4sim's row: each fails) | Targeted |
| A drag is decided by where it began | i4sim explain: a finger or the mouse from the inspector onto the floor leaves the camera still; a mouse or finger drag from the floor across the inspector keeps the grabbed point under the pointer. Evo explain: a meadow drag keeps the grabbed point under the pointer across the debug menu (mutation: each fix reverted fails at the steps over the panel) | Targeted |
| A finger drag pans and a still tap selects on a phone | The web build in Playwright Chromium as a Pixel 7 with touch (see Verification) | Manual |
| A drag ends LOCKED in i4sim | Controller: "LOCKED keeps the camera … until panning" by a drag | Targeted |
| No move stick or its card, the controls' cards and layout hold | Both labs' touch-control cases; Evo's short phone sizes that drop a Statistics line | Targeted |
| `pointer_only` keeps every other key, the mouse and the text | Shared: "pointer_only drops WASD, the arrows and the gamepad, and keeps every other key, the mouse and the text" | Targeted |
| Demo and Dotio keep keys and gamepad | Demo and Dotio explain: "the keys move … and a gamepad button reaches …" | Targeted |
| Drawing: the controls, the open world's pan, i4sim's blueprint choice by pointer | Evo's and i4sim's `graphics` suites | Full |

## What and why

Closes #1075

Evo and i4sim move their camera by a left drag, or a finger's drag on a phone; a click that stays still keeps its meaning. WASD, the arrows, the gamepad and the on-screen move stick are gone there, also in their menus and panels, and every settings row, card and test that named them says drag now. Demo and Dotio keep their keys, gamepad and sticks. The click-or-drag button and the key filter are Kinetra's (SMB-M87/Kinetra#542, which merges first); this records its merge commit on Kinetra `main` (a81821ee).

## Release video

- **Title card** Drag to look around
- **Plain narration** In Evo and in the factory you move the view by dragging it, with the mouse or a finger; the keys and the gamepad are kept for the labs where you steer someone. Film Evo's open world (seed 3), drag the land left past a followed creature: the view moves and the creature's brain stays open; then i4sim's 3840x2400 blueprint dragged by a finger on the phone layout.
- **Programmer narration** One threshold, the tap slop, tells a click from a drag for mouse and touch: still, it clicks at the release; past it, it pans. The labs drop the steering keys at the session's door, so no panel sees them.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: rows of more than one area, and the Kinetra pointer)

- `cmake --build --preset dev --target <the 18 targets the tool names>`, `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)|(^kinetra_(i4sim|bench))|(^kinetra_i4sim_explain:)|(^kinetra_demo_explain:)|(^kinetra_dotio_explain:)|(^kinetra_lab:)'`: 1000 cases pass, and `kinetra_i4sim_control_tests` (77).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests kinetra_i4sim_presentation_tests kinetra_i4sim`, `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:(settings pause toggle|SCENARIOS in demo))|(kinetra_i4sim_graphics|kinetra_smoke:i4sim)'`: 74 pass.
- Kinetra's rows in `external/Kinetra` (`dev`): 695 pass.
- `clang-format --dry-run --Werror` on the changed C++; `python3 tools/math_check/check_math.py --base origin/main`, Kinetra's `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `make_cards.py --check` for Evo and i4sim: pass.
- `cmake --preset tidy`, `python3 tools/tidy/tidy_changed.py --base origin/main`: 16 runs clean.
- The phone in the web build (fe8c63b7, built with `cmake --preset web` and `tools/release/package_web.sh`, Playwright Chromium as a Pixel 7 with touch, fingers sent by CDP `Input.dispatchTouchEvent`): in Evo three finger drags over the meadow move the view by exactly the finger's travel, a still tap on the empty meadow deselects, a still tap on the founder selects it, and a drag with a creature selected unlocks the camera and keeps the selection. In i4sim, drags over the floor move it by exactly the finger's travel, both running and paused (the clock unchanged), and a still tap on a mover while paused selects it; taps on moving movers from a stale screenshot missed, which is the test's timing.

## Review notes

- SMB-M87/Kinetra#542 merged at a81821ee; `external/Kinetra` records that commit.
- The lab READMEs and `labs/README.md` moved to the `wiki` branch with #1078 while this was open; their controls tables (WASD, the move stick) go to the writer, with `wiki` as base.
- Evo's `Commands::pan` stays in the application: its tests and the headless paths still use it, though the session no longer fills it.

### For the next worker

The engine's panels act at the press, a drag button's click at the release: a session that adds a panel must clear `drag_from` at a press the panel took, as `on_chrome` (Evo) and `on_panel` (i4sim) do. i4sim's blueprint screen is chosen by pointer in tests now: hover a card (`MenuLayout::card`) and press Enter, or click the page arrows.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn1BWTFqKr92YxAq5h) · [tester](https://claude.ai/code/session_01PNJvEmixC4Agcmd2zFaFei) · [orchestrator](https://claude.ai/code/session_01PNJvEow41bq5n3Wrq5J7Wv)

Effort: 230.3k tokens written (≈ 354 pages) · 85.1M read · $27.03 at 2026-12 prices, 14:40 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn1BWTFqKr92YxAq5h","role":"worker","written":230300,"read":85091955,"usd":27.027,"model":"opus","at":"2026-12-19T14:40:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
