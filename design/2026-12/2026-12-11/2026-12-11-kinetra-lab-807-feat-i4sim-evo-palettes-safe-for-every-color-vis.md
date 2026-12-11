# feat(i4sim,evo): palettes safe for every color vision

*Pull request [SMB-M87/Kinetra-Lab#807](https://github.com/SMB-M87/Kinetra-Lab/pull/807), merged 2026-12-11 from `feat/501-palettes-i4sim-evo`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Which sets are checked | Every color drawn from or around one object in layers that can be on together, checked against what it meets: around an i4sim mover the arrows (seek, collision, border, predictive, result, velocity), the parts of AIDS, the route and targets and the mover's gray body, as one set of 14; the traffic zones with the route and targets in them; the producers with a blocked one and the route that ends at one; a mover's states. Evo's tribes; the brain panel and a selected creature's lines (positive, negative, slow unit, attention, attractor); the signed ramp at each size | All i4sim colors at once (23) cannot pass 0.07 (measured: the best search reaches 0.061). A set per layer hid a clash between layers in every review round, so each set now holds what an object's colors meet |
| i4sim's arrows | The theme's categories (Okabe-Ito), each near its old hue: seek bluish green, collision vermilion, border orange, predictive reddish purple, velocity sky blue; result stays white. Min 0.074 | The old pure green and cyan clashed with the wanted teal (tritan 0.022) |
| AIDS, route and targets | Searched over an RGB grid with the force arrows, trail gray and the fixed colors they meet held, each new color at least 0.3 from the floor: encounter green {0.4, 0.9, 0.4}, wanted lavender {0.6, 0.5, 1}, sensing cream {1, 0.9, 0.7}; then route blue {0.15, 0.3, 1}, retreat mauve {0.6, 0.4, 0.65}, passing purple {0.7, 0.15, 0.8}, by an exhaustive search over triples against the arrows, AIDS, the body and the traffic zones (min 0.076) | Demo's pink, teal and pale amber and the old route and targets clashed with the arrows (wanted teal vs seek, tritan 0.022; retreat pink vs predictive, deutan 0.027). Demo keeps its colors |
| Producers | Brand colors stay; a blocked producer turns salmon {0.85, 0.5, 0.4} and the manual station pale blue {0.55, 0.8, 0.9}, apart from each other, the brands and the route blue (min 0.099 for blocked) | Red clashed with Kuka orange for deutans (0.049); violet (first try) matched the route; the old blue-gray manual matched the new route blue for tritans (0.053). No second cue needed |
| Heatmap | `mix_perceptual(floor, orange)` (`i4sim::heatmap_color`), lightness rises at every step under every vision | The plan's OKLab lightness ramp; Lab computes no color itself |
| Evo's tribes | Unchanged: `tribe_color` reads the theme's categories (#795, #629); `palette_tests` checks them through `tribe_color` | As the brief says, not re-picked |
| Evo's attention | White instead of magenta, the selection ring's white on purpose (a line from inside the ring, not a ring); `attractor_color` moves to the header and joins the checked set. Min 0.101 | Magenta clashed with the negative blue for protans (0.026); gold (first try) matched the attractor's line from the same creature (deutan 0.029, found by the reviewer) |

No set needed D2's fallback (a second cue): every set passes on its colors alone.

## What and why

Part of #501, step L2 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/issues/501#issuecomment-7606749586): i4sim's and Evo's meaning colors stay apart for every color vision (D1: safe by default, one palette per set). The named palettes live in `i4sim/presentation/detail/world_view.h` (`force_color`, `aid_color`, `mover_color`, `producer_color`, `traffic_color`, `target_color`, `heatmap_color`) and `evo/presentation/presentation.h` (`brain_color`, `attractor_color`, `signed_color`); the draw calls use them. `labs/shared/tests/palette_tests.cpp` gets a case per set, the heatmap's lightness and the signed ramp.

Through `kinetra_capture --color-vision deutan`:

![i4sim's heatmap and producers, deutan](https://github.com/SMB-M87/Kinetra-Lab/blob/8d53a98ea91fbf52fd364fa21326587b436175a2/docs/media/2026-12-11-i4sim-heatmap-deutan.png?raw=true)
![Evo's tribes, deutan](https://github.com/SMB-M87/Kinetra-Lab/blob/0c8b3d19fb65d3dfd42148ce4c25fd93c41a5c4c/docs/media/2026-12-11-evo-tribes-deutan.png?raw=true)

## Verification

- `ctest --preset dev` on the impact targets (lab, guide, palette, the four explain suites): 82/82 passed.
- `ctest --preset graphics -L graphics` for the guide, Evo and i4sim: 59/59 after the fix; two i4sim tests pinned the old arrow colors in pixel checks and now read `force_color`.
- clang-format, `tidy_changed.py` (clean), `check_math.py` (nothing new), `check_docs.py`, `check_copies.py`.
- After the review rounds (head 8d53a98): palette, i4sim and Evo explain tests, and the Evo and i4sim graphics tests (58/58) green again; `cards.h` checked with `make_cards.py --check` and clang-format.
- Screenshots above (i4sim retaken at 8d53a98 with the new producer colors; neither shows AIDS, targets or attention): `kinetra_capture --color-vision deutan <dir> study-i4sim-grid-heatmap evo-preview`.

## Review notes

- `creature_color` turns a tribe's hue per body (`--body-drift`); only the tribe colors themselves are checked, as before.
- After the merge, for the user: `docs/media/i4sim-aids.png` and other i4sim captures still show the old AIDS, route, target and producer colors; captures are refreshed on request.
- For the next worker: `git submodule update --init` fails on a stale nested ref; check out Kinetra's pointer by hand (`git -C external/Kinetra checkout <sha>`). The palette test target links every lab's presentation library; Evo is added after it in `labs/CMakeLists.txt`, which CMake resolves. Graphics tests may pin colors as pixel thresholds: grep the lab's `presentation_tests.cpp` for the old values (`shows_color` in i4sim's now reads the palettes). A palette set must hold every color drawn around one object, not one layer; `make_cards.py` writes README card lines as they are, so a longer card line can break clang-format.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmD1s49M2C1A3h9wNF) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 103.2k tokens written (≈ 159 pages) · 42.2M read · $12.87 at 2026-12 prices, 09:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmD1s49M2C1A3h9wNF","role":"worker","written":103150,"read":42212618,"usd":12.87,"at":"2026-12-11T09:29:01Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
