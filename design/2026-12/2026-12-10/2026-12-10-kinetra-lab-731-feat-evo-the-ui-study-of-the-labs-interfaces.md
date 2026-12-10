# feat(evo): the UI study of the labs' interfaces

*Pull request [SMB-M87/Kinetra-Lab#731](https://github.com/SMB-M87/Kinetra-Lab/pull/731), merged 2026-12-10 from `evo/646-ui-study`.*

## Problem

Evo's window (#629, #631, #630) and the UI kit (#701) should start from what already works in Demo, Dotio, i4sim and the launcher, not from a blank page. Nobody had looked at those interfaces side by side: what each debug layer, inspector, legend, menu and HUD shows, how it shows it, and what a newcomer (#643) gets from it. This pull request is that study: [labs/evo/docs/ui-study.md](https://github.com/SMB-M87/Kinetra-Lab/blob/evo/646-ui-study/labs/evo/docs/ui-study.md), with its frames and the capture scenes that make them.

```mermaid
flowchart LR
  C["kinetra_capture<br/>study-* scenes, seed 42"] --> F["frames per lab:<br/>off, each layer group,<br/>inspector, menu, settings"]
  F --> N["ui-study.md:<br/>what, how, works / not"]
  N --> S["score: newcomer questions (#643)<br/>× cost × who uses it"]
  S --> Q["newcomer check:<br/>a context-free session"]
  Q --> K["#701 kit: panel, legend,<br/>tags, card, hints, bar"]
  Q --> E["Evo: #629, #630, #631"]
```

*Takeaway:* one capture pass, one document and one scored list, checked by a newcomer. The kit gets the mechanisms and Evo gets the five picks.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Frames in the repository or linked | **Committed**, within 3 MB (decided with the user on 2026-12-10) | Readable offline and in the wiki, and kept in the history a newcomer reads |
| `study-*` scenes in `tools/capture` | **Yes**: a fourth gallery, `study`, rendered only by name, never by `capture_media.sh` (decided with the user on 2026-12-10) | The labs stay untouched. Rows are clicked by label, so a renamed row stops the scene with the rows that were there |
| Evo's frame in the study | **Yes**: the meadow with camps after 90 s, plus its debug menu (decided with the user on 2026-12-10) | The baseline every pick is measured against |
| The SDF font | The study judges layout and information, not glyphs; **no full re-record** after Nunito lands. Only frames whose point is text width are rendered again, with #701's style screenshots (decided with the user on 2026-12-10; the font is Nunito) | What is shown and where does not change with the font |
| Labs and scenes | Demo's Terrain (the default) and Bottleneck; Dotio's default arena with the scripted player; i4sim's `4320x2400.json` in its busiest stretch; the launcher's pages; Evo's meadow with camps | The gallery's sessions and moments, so a study frame differs from the gallery's only in what it switches |
| Which frames | 18 `study-*` frames: each lab's layers off, each top-level layer group alone, settings, the crowded Bottleneck, Evo with and without its menu. The gallery's own frames (normal, debug, AIDS with inspector, launcher pages) are **linked from `docs/media`, not copied** | No duplicates; 1.1 MB in all |
| Frame size | **1920 × 1080**, not the 960 × 540 the plan named | The flat colors keep a full frame at 17–60 KB (Evo's 230 KB), and the bitmap text stays readable; the folder is 1.1 MB |
| How the five are chosen | Each candidate is scored by which of #643's questions it answers (what is this, the colors, what is it doing and why, the numbers, what can I do), with its cost in Evo breaking ties | #643 is the measure the issue names |
| The newcomer check changed one pick | By score the **launcher's preview card** was fifth. The context-free session found it answers nothing on the play screen, and that the numbers stay hardest, so **Dotio's named bars** (the census panel of #629) took its place. The card stays a task of #636 | The check is there to catch a pick that only its author finds clear |

The five picks for Evo: named bars instead of the HUD rows (#629), a legend from the swatches that stays visible (#629, #701's legend), a state word over a creature (#630), the explanation for the selected creature (#629's hearing overlay, #630), and the inspector panel for a creature and a camp (#630, #629, #631). The kit's list is in the page's last section.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every study frame renders again by name | All 18 rendered in 25 s and looked at one by one; `kinetra_capture_smoke` passes | Targeted |
| Page, scenes and frames stay together | New case in `kinetra_capture_tests`: every `study-*` scene is a screenshot with its PNG in `labs/evo/docs/ui-study/` and its link on the page | Targeted |
| A change to the page alone still runs that test | `needs_build.sh` reads `labs/evo/docs/ui-study.md` as a build input, as it does `docs/media/` | Docs |
| The five help a newcomer | A context-free session's answers, summarized on the page | Review |

## What and why

Closes #646

The study that opens M1: what works in the labs' interfaces today, five things for Evo to adopt, and what the UI kit should own. Nothing in the labs or the kit changes. The capture tool gains the `study-*` scenes that render the frames.

## Verification

- `ctest --test-dir build-graphics -R '^kinetra_capture' -LE 'slow|release-shot'`: 50 of 50 passed, including the new case and `kinetra_capture_smoke`.
- `build-graphics/kinetra_capture <dir> study-…`: 18 frames, 1.1 MB, each one looked at.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/main`: clean. `check_test_input.py tools/capture`: clean. `tools/verify` unit tests: OK.
- `clang-format` clean on the changed C++. `tools/tidy/tidy_changed.py --base origin/main`: 3 files clean.
- Not run locally: the Evo suites that `verify_impact.py` lists for `labs/evo/`. This change adds only a page and PNGs there, so CI runs them.

## Review notes

- Look at: [the five picks and the newcomer check](https://github.com/SMB-M87/Kinetra-Lab/blob/evo/646-ui-study/labs/evo/docs/ui-study.md#five-to-adopt), and the *Across the labs* table, which lists what the kit should fix: group rows without a swatch, VELOCITY in two colors, layers that draw nothing without saying why.
- Two findings that are not picks:
  - Demo's PATHS in Terrain and i4sim's HEATMAP under plain A* draw nothing and give no reason.
  - Evo's configuration pages in the launcher have no preview and no sentence (#636).
- **For the next worker:**
  - Configuring and building `kinetra_capture` in the `graphics` preset takes about ten minutes in a fresh container; a frame then takes about a second.
  - Each lab starts with different layers on (Demo: VELOCITY and PATHS; Dotio: none; i4sim: six), so a study script switches by label from those defaults. The comments in `scenes.cpp` name them.
  - Dotio's frames depend on the moment of the fight; the zoom of its debug clip shows the most enemies.

Sessions: [worker](https://claude.ai/code/session_01X7aQDEZqamPmGFE3FGoBny) · [orchestrator](https://claude.ai/code/session_01X7aQDEUfXsN9LhGmkBKrku)

Effort: 16.2k tokens written (≈ 25 pages), this post +4.9k · 5.3M read · $2.05 at 2026-12 prices, 04:52 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDEZqamPmGFE3FGoBny","role":"worker","written":16218,"read":5265910,"usd":2.05423522,"at":"2026-12-10T04:52:26Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
