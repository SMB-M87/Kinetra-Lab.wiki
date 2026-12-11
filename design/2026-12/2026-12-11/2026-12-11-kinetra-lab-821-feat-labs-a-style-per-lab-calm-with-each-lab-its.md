# feat(labs): a style per lab: Calm with each lab its accent

*Pull request [SMB-M87/Kinetra-Lab#821](https://github.com/SMB-M87/Kinetra-Lab/pull/821), merged 2026-12-11 from `feat/482-lab-style`.*

## Problem

Every lab draws in Kinetra's one look, `ui::default_theme()` (style "Calm"). Nothing on screen says which lab you are in: the launcher lists the labs in the same colors, and Kinetra's overlays (menu, explain cards, legend) look the same everywhere. Kinetra already lets an application supply its look at runtime (`Runtime::set_theme()`, `ApplicationRegistration::theme`, `ui::overlay_theme()` reads `Runtime::theme()`), but no lab uses it. Even if one did, much of the labs' own chrome would not follow: HUD panels, bars, buttons and text draw in literal colors or in `overlay_style.h`'s `*_color` constants, which are `constexpr` copies of `default_theme()` and ignore a lab's theme.

Decided with the user (2026-12-05 and 2026-12-11, in #482): Calm stays the base; each lab has its own accent; the launcher is Calm with each lab's accent on its tile; Kinetra's overlays follow the lab's theme; colors come from the runtime theme, never hard-coded; color-blind-safe palettes by default (#501); text effects only at moments.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Base look | Calm (`default_theme()`) for every lab and the launcher; a lab changes only its accent (and the band tinted toward it), and the extras below | User, 2026-12-11 |
| Accents | Set B, soft: Demo Calm blue, Dotio rose `{0.88, 0.52, 0.63}`, i4sim soft amber `{0.89, 0.71, 0.41}`, Evo mint `{0.41, 0.87, 0.72}`; closest pair 9/100 for any color vision (safe from 7/100) | User, 2026-12-11, from the [mockups](https://claude.ai/artifact/5SrwMLmE6sGUCqit3nc9Hp) (sets A, B, C) |
| Extras | Both: Dotio in the 5×7 pixel font for all its text (overlays and HUD); i4sim tight (square corners, no shadow, row height 13, padding 5, gap 3) | User, 2026-12-11, from the mockup `lab-extras` |
| Where a lab's look lives | `<lab>::theme()` in `labs/<lab>/include/<lab>/presentation/theme.h`, a `constexpr` Calm with the lab's picks; Demo, Dotio, i4sim and Evo each one. The band under the pointer is the surface 22% of the way to the accent, written as a literal (no color arithmetic in Lab) | One value per lab, readable and testable headless as a value |
| How the look reaches the screen | The session sets it at the start of every `render()`: `kinetra_lab::apply_accessibility(runtime, accessibility, <lab>::theme())` (calm motion still applies). The launcher's registrations also pass `.theme = <lab>::theme()`, for the tile's accent | One path for every place a lab starts: the launcher, alone, a capture and the tour (the #718 pitfall), with no list of places to keep in step |
| Overlays | Follow the lab: they already read `ui::overlay_theme()` = `Runtime::theme()`, which the per-render call keeps on the lab's look | User, 2026-12-11; no Kinetra change |
| What reads the theme | All UI chrome a lab draws: HUD panels, bars, buttons, their text, the blueprint screen, the tour's accent. They read `runtime.theme().colors.<role>`, not literals and not `overlay::*_color` | "Never hard-coded"; the `overlay::*_color` constants cannot follow a lab theme |
| What stays the lab's own | The world's art (floor, walls, agents, bolts, props, robots) and the debug layers' colors stay named constants of the lab; legends keep `colors.categories` (#501) | They are the lab's world palette, not UI; moving them into `Theme` would make the theme a lab's art file. Open to a veto |
| Launcher tile accent | SMB-M87/Kinetra#351 first: the launcher's menu draws in the theme, and each application's row carries its accent (`LaunchChoice::accent`, filled from `ApplicationRegistration::theme`) as a stripe, the name and the lit edge. This pull request then records Kinetra main's merge commit | Engine code (the launcher's menu is Kinetra's) |
| Dotio's HUD text | `ui::draw_text` with the theme, measured with `ui::drawn_text_width` while drawing and `hud_text_width()` (Dotio's theme) where no Runtime is at hand | "All its text" in the pixel font; layout and drawing must measure the same font |
| Kinetra's HUD lines | Statistics stay yellow and errors red (`hud_text.h`'s `statistics_color`, `error_color`) | Kinetra's convention for every application, not a lab's chrome |
| The tour's title cards | Keep their own amber accent | The video's own look, not a lab's chrome; changing it changes the release video |
| Out of scope | Feedback at hits, pickups and death (shake, flash), and text effects at moments | `Theme::motion` holds only the factors; Kinetra has no effect mechanism yet (`TextEffects` is outline and shadow). Follow-up #822 (Kinetra mechanism first, then Lab) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each lab registers its look, Calm stays the base, accents stay apart for color-blind viewers | `kinetra_menu:every lab registers its own look, Calm with an accent of its own` (surface, text and categories are Calm's; `find_clash` on the four accents; Dotio pixel, i4sim tight) | Targeted |
| A lab started alone keeps its look | `kinetra_menu:a lab started alone keeps its look` | Targeted |
| A running lab's chrome draws in its theme | `kinetra_i4sim_graphics`: the paused blueprint's RUN button outline is in `i4sim::theme()`'s accent (the session set the theme) | Graphics |
| Chrome reads the theme | `git grep` for `overlay::.*_color` in `labs/*/src` is empty (two tests still compare against roles that equal Calm's in every lab theme); Dotio's bars, labels and statistics and i4sim's button read `Runtime::theme()` | Targeted |
| Dotio's bars stay bottom middle while touch shows (#802), with the pixel font | Dotio's HUD layout and explain tests after merging `origin/main` | Targeted |
| Launcher rows carry each lab's accent | Kinetra's launcher test in SMB-M87/Kinetra#351 | Targeted (Kinetra) |

## What and why

Closes #482

Each lab draws in Calm with an accent of its own, set by the session every frame so the launcher, a lab started alone, the captures and the tour all show it; Kinetra's overlays follow; the labs' HUD chrome reads its colors from the runtime theme.

### Plan and status

1. **Lab themes and their path** (done): `apply_accessibility()` takes the lab's look; `<lab>::theme()` per lab; each session passes it every render; the launcher's registrations and `alone()` pass `.theme`.
2. **Mockups** (done): capture scenes `lab-accents-a/b/c` and `lab-extras`; the user picked B and both extras.
3. **Chrome from the theme** (done): i4sim's RUN button, scene description and blueprint screen; Dotio's bars, labels, statistics and enemy-state labels in its theme and font; Evo's panels. Demo's HUD has no chrome of its own beyond Kinetra's overlays.
4. **Kinetra** (done): SMB-M87/Kinetra#351 merged; the pointer records it, and the captures build their launcher menu through `SessionHost` so their rows carry the accents.
5. **Docs** (done): the rule in `docs/architecture.md`, a contract line in each lab README, the scenes in the capture guide. Follow-up #822 for feedback effects.

## Release video

- **Title card** Each lab its own color
- **Plain narration** The launcher shows each lab in its own color, and inside a lab its menus and panels take that color too.
- **Programmer narration** A lab hands its theme to the runtime every frame; Kinetra's overlays and the lab's HUD read their colors from it, so one value restyles a lab.

Film: the launcher scrolling over the four tiles, then Dotio and i4sim with the settings panel open, seed 1.

## Verification

- `cmake --build --preset dev` and `ctest --preset dev` on the impact targets (`kinetra_*_explain`, `kinetra_lab`, `kinetra_lab_palette`, `kinetra_launcher`, `kinetra_menu`, `kinetra_capture`): 151/151.
- clang-format 23 `--dry-run --Werror` on the changed C++; `check_math.py --base origin/main` (nothing new), `check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py`.
- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics` on the impact targets (the four labs' graphics and smoke tests, the launcher's, `kinetra_capture_smoke`, `kinetra_capture_flash`): 118/118.
- `cmake --preset tidy`, `python3 tools/tidy/tidy_changed.py --base origin/main`: clean after one fix (`performance-move-const-arg` in `alone.cpp`).
- The mockups rendered with `kinetra_capture <dir> lab-accents-a lab-accents-b lab-accents-c lab-extras` and looked at.
- Records Kinetra main 3a7e629 (SMB-M87/Kinetra#351 merged): after the pointer, `kinetra_menu`, `kinetra_launcher`, `kinetra_lab`, `kinetra_capture` 86/86 and the graphics and smoke tests of the launcher, the labs and the captures 29/29; the `launcher` capture shows each lab's row in its accent.

## Review notes

For the next worker: #802 (input actions and touch) changes the labs' `session.cpp` and HUDs at the same time; merge `origin/main` in before each step. A lab's chrome reads `runtime.theme()`; anything measured without a Runtime must use the lab's `theme()` (Dotio's `hud_text_width()`), or layout and drawing disagree in Dotio's pixel font. Dotio's bars now sit on Calm's surface (alpha 0.96, was opaque grey): worth a glance in the playtest. The `launcher` capture and the labs' media in `docs/media` are stale until the next refresh.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoAvfLjZkq4wrdgo5J) · [orchestrator](https://claude.ai/code/session_01PNJvEpNA8NQYbrEGctVdyK)

Effort: 75.3k tokens written (≈ 116 pages) · 42.3M read · $12.16 at 2026-12 prices, 12:49 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoAvfLjZkq4wrdgo5J","role":"worker","written":75316,"read":42273408,"usd":12.16,"at":"2026-12-11T12:49:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
