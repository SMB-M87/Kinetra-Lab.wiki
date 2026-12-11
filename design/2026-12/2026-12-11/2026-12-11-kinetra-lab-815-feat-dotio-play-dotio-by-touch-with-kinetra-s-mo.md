# feat(dotio): play Dotio by touch with Kinetra's move and FIRE sticks

*Pull request [SMB-M87/Kinetra-Lab#815](https://github.com/SMB-M87/Kinetra-Lab/pull/815), merged 2026-12-11 from `feat/802-1-dotio`.*

## Problem

Dotio read the keyboard and the mouse directly, so on a touch screen it could not be played: no way to move, and a held finger did not aim. Kinetra now draws on-screen controls (`kinetra::ui::TouchControls`); Dotio only has to say which actions it shows. Kinetra's move stick sits bottom left, exactly where Dotio's HEALTH, MANA and BULLET SPEED bars and the hint strip are.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Dotio's actions | `dotio::Action { fire }`, `dotio::bindings()`: the Lab's move (WASD/arrows) and fire on the left mouse button, written out | The plan's shape for a lab's own actions; the keys do not follow Kinetra's defaults |
| Controls | `ui::move_stick` bottom left, `ui::action_stick(fire, bottom_right, "FIRE")` | Decided in #802: the aim is `actions.stick[fire]`, and it fires while it points |
| Touch aim | Aim point = the player's world position plus the normalized stick times 1000 world units | `Player::shoot` takes the direction from where the player stands after the frame's ticks; a near point turned the shot while walking (review) |
| Teleport, wheel zoom, Shift+right-click | Stay mouse and keyboard reads | Debug Mode stays mouse and keyboard (#802 decisions) |
| HUD beside the sticks | Option C of the [mockups](https://claude.ai/artifact/ESnWkgteiSNgBVzXUkwVfh): while the controls show, the bars move to the bottom middle between the sticks, scaled down where the window is narrow, and the hint strip stays above the sticks | Chosen by the user on 2026-12-11; keyboard and mouse players see the HUD as before |
| Statistics beside the sticks | While the sticks show, FPS/UPS/TPS and AGENTS stand above the FIRE stick, at the window's scale | STATISTICS is a setting of its own, not only Debug Mode (review) |
| The game behind the settings panel | Gets an empty frame with the pointer where it is | An empty frame's pointer at the origin read as a mouse move and hid the sticks after the panel (review) |
| Explain cards | `dotio.hud.move_stick` and `dotio.hud.fire_stick` in the README, registered while the sticks show | Everything the session shows has a card |
| How a test sees the device | `kinetra_lab::Session::device()` (virtual, `none` by default), Dotio returns `guide_.device()` | The guide is private to the session; Demo and Evo can override it the same way |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A finger makes touch the device | `session->device() == Device::touch` after one tap | `kinetra_dotio_graphics` |
| The move stick moves the player | Finger held on the stick pushed right for 20 frames: the player walks right | `kinetra_dotio_graphics` |
| The FIRE stick fires along itself | A finger on the stick's middle does not fire; pushed up, one bolt flies up | `kinetra_dotio_graphics` |
| The FIRE stick aims true while walking | Walking right, FIRE stick up at 0.2 deflection, one frame of 3 ticks: the bolt flies up, |vx| < |vy|/20 | `kinetra_dotio_graphics` |
| Sticks outlast the settings panel | Touch, SETTINGS and RESUME by touch, mouse resting mid-window: the sticks show and the FIRE stick fires | `kinetra_dotio_explain` |
| Sticks have cards and clear the HUD | At 1280×800, 800×400, 360×640 in Debug Mode with STATISTICS: no unexplained element; the sticks overlap no bar, statistics row or hint | `kinetra_dotio_explain` |
| Controls show only for touch | The FIRE ring's pixels change after a tap and return after a key | `kinetra_dotio_graphics` |
| The HUD clears the sticks | At 1280×800, 800×400 and 360×640: bars bottom left without touch; centred between the sticks with touch; hint `top` above the move stick | `kinetra_dotio_graphics` |
| Keyboard and mouse unchanged | The existing input, inspector, teleport and fingerprint tests run unchanged | `kinetra_dotio_graphics`, dev tests |

## What and why

Part of #802 (step 1 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/issues/802#issuecomment-7617332842)).

The session reads its actions with `controls_.read(input, dotio::bindings(), actions_, viewport)` in place of a direct read of the input, turns them into `Commands` with `dotio::read_commands(actions, input, camera, player)`, and draws the controls after the world and the HUD, under the menu and the overlays. The touch hint now says "Move with the left stick and point the FIRE stick to shoot". The README's controls table and tests table say the same.

## Release video

- **Title card** Dotio on a touch screen
- **Plain narration** Dotio plays by touch now: the left thumb steers, the right thumb aims and fires. The health bars slide between the sticks so nothing hides under a thumb.
- **Programmer narration** Dotio declares one action, fire, and hands its move and FIRE sticks to Kinetra's `TouchControls`; the session keeps the frame before's actions for the controls and the pan. The HUD layout reads the controls' positions and centres the bars between them. Film: seed 42, Medium, a phone-landscape window; touch once, then hold both sticks, walking and firing around a corner; finish with one key press to show the controls and the HUD going back.

## Verification

Block `lab`, on 9f110c4d:

- `cmake --build --preset dev --target kinetra_dotio_explain_tests kinetra_lab_palette_tests kinetra_i4sim_explain_tests kinetra_demo_explain_tests kinetra_evo_explain_tests kinetra_lab_tests kinetra_lab_guide_tests` and `ctest --preset dev-fast -R '…'` (the impact regex, now with Dotio's own targets): 206/206 passed.
- `cmake --build --preset graphics --target kinetra_dotio_presentation_tests kinetra_dotio`, `ctest --preset graphics -R 'kinetra_dotio_graphics|kinetra_smoke:dotio'`: 21/21 passed.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean. `tools/tidy/tidy_changed.py --base origin/main`: 6 runs clean. `make_cards.py --check`: cards.h matches 98 cards. `check_test_input.py`: clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`: nothing new.

## Review notes

- Look at `hud_layout()` in `presentation.cpp`: it takes the controls and, while they show, places the bars between the inner edges of the two corners' controls.
- In a portrait window (360×640) the bars shrink to scale 0.72 to fit between the sticks; small but readable. If that is too small, a follow-up could stack them above the sticks on narrow windows.

**For the next worker** (Demo, Evo): the session keeps `kinetra::ui::TouchControls<…> controls_` and the frame before's `Actions actions_` as members; in `advance()` it builds the filtered input (`modal ? idle : keys_captured ? without_keys(input) : input`, where `idle` is an empty `Input` with `mouse` set to the real pointer), then `actions_ = controls_.read(that, bindings(), actions_, camera.viewport)`, and passes `&controls_` to `render()` to draw after the HUD, under the menu. Not `Input{}`: its origin pointer reads as a mouse move and hides the sticks (review of this PR). Register the sticks with explain cards while `controls_.shown()`. Override `kinetra_lab::Session::device()` with `guide_.device()` to test that a finger sets touch. Check the bottom corners for the lab's own HUD: the sticks are 48 px × `touch_scale()` (up to 1.5) with a 24 px margin. To screenshot headless, read `runtime.reader().frame()` after `session->render(runtime)`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEku48Vo3r7NLZFA23j) · [orchestrator](https://claude.ai/code/session_01PNJvEo83H4LTJXAod5dRGB)

Effort: 48k tokens written (≈ 74 pages) · 18.0M read · $5.78 at 2026-12 prices, 11:08 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEku48Vo3r7NLZFA23j","role":"worker","written":48280,"read":18036314,"usd":5.78344176,"at":"2026-12-11T11:08:32Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
