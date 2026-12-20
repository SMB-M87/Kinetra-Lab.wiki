# feat(motion): Lab uses the motion mechanism

*Pull request [SMB-M87/Kinetra-Lab#1163](https://github.com/SMB-M87/Kinetra-Lab/pull/1163), merged 2026-12-20 from `feat/1147-lab-motion`.*

## Problem

Kinetra's motion mechanism is on Lab's pointer, but Lab does not use it. `launcher::bindings` has no `accessibility`, so the menu, the card overlay and the 0.25 s screen fade ignore CALM MODE. Evo's census builds a fresh `FrameState` on every draw, so `named_bar` still jumps to each new value. Dotio and i4sim call `EndScreenState::opacity()` with the default `Motion{}` and handle calm with `fade = 0`. The Demo has no particles or shake.

## Decisions

| Decision | Choice | Why |
|---|---|---|
| How calm reaches the launcher | New `kinetra::LauncherBindings launcher::launcher_bindings(const Options &)`: a copy of `launcher::bindings` with `accessibility` set to `options.guide->accessibility`, else `options.settings->accessibility()`; `main.cpp` and `alone.cpp` pass it to `run_launcher` | The same pointer the sessions get; Kinetra's launcher checks `calm()` every frame, so a toggle inside a lab reaches the menu on the next frame. The constant `bindings` stays for the tests |
| Where Evo's census `FrameState` lives | Member `census_state_` of `EvoSession`; `EvoSession::advance` calls `census_state_.advance(elapsed)` once per frame; `evo::render` takes `kinetra::ui::FrameState &census` and passes it to `draw_census` | `evo::Application` is headless logic and cannot hold a UI type; `render` has one caller |
| Other HUD panels | Unchanged | Only the census uses `named_bar` |
| End-screen opacity | `end_state_.opacity(frame.theme().motion)` (Dotio `session.cpp:418`, `:440`), `report_state_.opacity(frame.theme().motion)` (i4sim `:352`) | The frame theme is `theme_for(calm)`, so calm arrives as `calm_motion` and the opacity is 1 at once (the #598 reviewer's ask) |
| Calm special cases | `dotio::end_screen_state()` loses its `bool calm`, `fade` stays 0.25; i4sim `open_report` drops `if (calm) report_state_.fade = 0`; `end_slowdown(calm)` stays | Done-when: no special case for calm; the slowdown is not one of the four screens |
| Demo's seed | `demo::Application::seed()` returns the seed it was given; `ParticleField` and `Shake` are built from it | Determinism |
| Demo's trigger | Logic counts the pointer results it reports: `actions()` and `action_at()`, raised where `last_action_` is set in `apply_pointer` | Marks each new action without mathematics; stays headless; nothing enters `Simulation::store` or `fingerprint`, so snapshots and recordings stay the same |
| Which Demo events | All scenes. A walk goal (`walking`, `agent_goals_set`): a small burst (12) at the destination. `teleported`: a burst (32) at the arrival and `shake.add(0.35f)`. `no_route`, `teleport_blocked`: `shake.add(0.25f)` only, never stronger than the teleport's | Particles mean "done here", shake means "refused"; each is the player's own action, so same seed and input give the same result; a phone tap is the same `PointerCommand` |
| Where the Demo effects live | New `demo/presentation/effects.h` and `src/presentation/effects.cpp`: `struct Effects { ParticleField sparks; Shake shake; std::uint64_t seen; explicit Effects(std::uint32_t seed); void advance(double, const Application &, const ui::Motion &); }`, a member of `DemoSession` | Presentation only, testable without a window; with `calm_motion` Kinetra emits nothing and the shake offset is 0 |
| How the Demo draws them | `FrameOverlays` gains `particles` and `shake` pointers; `demo::render` sets a `ScopedShake` after `runtime.begin()`, draws particles after the bodies and debug layers, and drops the shake before the statistics HUD | Only the world shakes; the HUD stays still |
| Captures across a switch | No code change unless the check finds one; findings in the pull request | The tour drives `SessionHost` and `LaunchMenu` itself and never reaches `run_launcher`'s private screen fade; the `launcher_menu` and `launcher_page` scenes never call `LaunchMenu::advance` |
| Tour showing the fade | Out of scope; a Kinetra follow-up issue if the orchestrator wants it | Kinetra would have to give the fade to a host outside `run_launcher` |

## Test plan

| Goal or scenario | Check | Level |
|---|---|---|
| Bindings hold the run's calm | `launcher_bindings(options).accessibility` equals the settings', or the guide's when set (`launcher/tests/menu_tests.cpp`) | unit |
| Calm reaches the launcher and the application theme | A test `Session` records `runtime.theme().motion`: `calm_motion` with calm on; set on frame 2, seen on frame 3 (`launcher/tests/runtime_tests.cpp`) | graphics |
| The census follows its value and snaps in calm | `draw_census` with a kept `FrameState`: each follower shifted away from its value moves back toward it after `advance(1/60.0)`; under `theme_for({true})` it equals the target (`labs/evo/tests/presentation_tests.cpp`) | graphics |
| Dotio's end screen has no calm case | `end_screen_state().fade == 0.25`; at `shown = 0`, `opacity(calm_motion) == 1` and `opacity({}) < 1`; after `advance(0.25)`, `opacity({}) == 1` (`end_screen_tests.cpp`) | unit |
| Demo actions are counted | A walk, a ghost teleport and a blocked teleport each raise `actions()` by one and set `action_at()`; `seed()` returns the seed (`application_tests.cpp`) | unit |
| Demo effects are deterministic | Same seed and actions give the same particles and shake offset; another seed differs (`labs/demo/tests/effects_tests.cpp`) | unit |
| Demo effects follow the action | A teleport puts particles at `action_at()` and trauma > 0; a blocked click gives trauma and no particles | unit |
| Calm shows none | With `calm_motion`: no sparks, zero shake offset | unit |
| Captures across a switch | Read `tour.cpp`, `scenes.cpp`, `launcher_cards.cmake`; run `launcher_cards.cmake` and `smoke.cmake` | graphics |
| Rules | `check_math.py --base origin/main`, warnings as errors, Linux build, the web build in CI, `tools/agent_maps.sh` leaves no diff | lab |

## Steps

1. **Calm reaches the launcher** (Done-when 1): `launcher/include/launcher/applications.h`, `launcher/src/applications.cpp`, `launcher/src/main.cpp:174`, `launcher/src/alone.cpp:35`; tests in `menu_tests.cpp`, `runtime_tests.cpp`. Evo alone with a recording has `guide == nullptr`: fall back to `settings`, or none.
2. **Evo's census keeps its `FrameState`** (Done-when 2): `labs/evo/src/presentation/session.cpp`, `presentation.h`, `presentation.cpp` (`draw_census` leaves the anonymous namespace), `presentation_tests.cpp`. `advance` exactly once per frame: `Frame::follow` steps only when `state.frame` changed, and `advance` drops followers not drawn last frame.
3. **Theme's motion into `opacity()`**: Dotio `session.cpp:418`, `:440`, i4sim `:352`; no behaviour change while `fade = 0` remains.
4. **Drop calm's `fade = 0`** (Done-when 3): `labs/dotio/include/dotio/presentation/end_screen.h:37`, `src/presentation/end_screen.cpp:28`, Dotio `session.cpp:330`, i4sim `session.cpp:318`, `end_screen_tests.cpp:258-265`. Before the first `render` the theme is `default_theme()`: a headless test that sets calm and expects input on the end screen at once renders once first or waits 0.25 s.
5. **Demo logic: seed and action counter** (Done-when 4): `labs/demo/include/demo/application.h`, `src/application.cpp`, `tests/application_tests.cpp`. Only `kinetra/simulation` types.
6. **Demo effects: particles and shake** (Done-when 4): new `effects.h`/`effects.cpp` (in `kinetra_demo_presentation`), `renderer.h`, `renderer.cpp`, `session.cpp`, new `tests/effects_tests.cpp`, regenerated `docs/agent-map.md`. Burst values are constants, not mathematics; no `#ifdef`; a preview gets no pointer commands, so no effects.
7. **Captures against the fade** (Done-when 5): read and run as in the test plan; record the finding.

## What and why

Closes #1147

Lab now uses Kinetra's motion mechanism (SMB-M87/Kinetra#598): calm mode set in Lab reaches the launcher's menu, card overlay and switch fade; Evo's census bars glide to their values and snap in calm; Dotio's and i4sim's end screens fade on the theme's motion, with no special case for calm; the Demo shows sparks where a walk goal or a teleport lands and a shake for a teleport or a refused click, from its own seed, none in calm. The plan was given go on #1147 (https://github.com/SMB-M87/Kinetra-Lab/issues/1147#issuecomment-7882254760).

The Demo's moments and strengths wait on the user's judgement on the web build: every strength and count is a named constant in `labs/demo/src/presentation/effects.cpp`, and the effect comes out by removing the `Effects` member, its one `advance` call in `DemoSession::advance` and the two `FrameOverlays` pointers.

## Release video

- **Title card** Calm or lively, one switch
- **Plain narration** In the Demo, sparks mark where you sent the walker and the view shakes when a teleport lands or a click is refused; Evo's census bars glide. Turn on CALM MODE in settings and all of it, and the menu's fades, stop at once.
- **Programmer narration** Lab passes the run's `Accessibility` to the launcher's bindings and keeps the census `FrameState` across frames; the effects come from Kinetra's `ParticleField` and `Shake`, seeded by the Demo's own seed, so the same input gives the same picture.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`). `verify_impact.py --run --graphics` passed all 7 commands; `tidy_changed.py` (19 files), `check_math.py`, `check_comments.py`, clang-format 23.1.5 clean. New dev test target `kinetra_demo_effects_tests`, with its row in `tools/verify/impact.md`. Step 7: the capture tour drives `SessionHost` and `LaunchMenu` itself and never reaches `run_launcher`'s screen fade or `LaunchMenu::advance`; `kinetra_capture_smoke` and `kinetra_capture_launcher_cards` pass and two runs give identical output. Not verified here: the web build, Windows, a real phone (CI's `web` and `windows` jobs cover the builds).

## Review notes

- Deviation: Kinetra's shake scales its maximum offset by trauma squared, so at its default 8 px a teleport moved about 1 px; `effects.cpp` uses `shake_pixels` 24 and `shake_fade_seconds` 0.5 (named constants). Refused click 0.25, teleport 0.35, as planned.
- The tour's Demo walk clicks (`demo_walk_click`) now show sparks, since `capture_options` has no guide and calm is off; stills and the video change there.
- Evo: only the census `FrameState`, as the orchestrator set.
- Follow-up: SMB-M87/Kinetra#611 (`later`): a host outside `run_launcher` drives the switch fade, so the tour can show it.
- Kinetra-Lab#1157 (touch wiring) also touches each lab's `session.cpp`: whichever is green first merges, the other merges `origin/main`.

### For the next worker

`docs/agent-map.md` is gitignored: regenerate it, never commit it. `Frame::follow` steps a follower only when `state.frame` changed, so call `FrameState::advance` exactly once per frame.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnHupfiQTjrFJ5Pfhq) · [tester](https://claude.ai/code/session_01PNJvEkHtn8QQq4t6BEy7GY) · [reviewer](https://claude.ai/code/session_01PNJvEoHu7KXLUe2RKhMXua) · [orchestrator](https://claude.ai/code/session_01PNJvEo2LUa2svM3WJkhwn5)

Effort: 320.9k tokens written (≈ 494 pages) · 130.7M read · $46.09 at 2026-12 prices, 08:06 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnHupfiQTjrFJ5Pfhq","role":"manager","written":320865,"read":130730176,"usd":46.09,"model":"opus","at":"2026-12-20T08:06:05Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
