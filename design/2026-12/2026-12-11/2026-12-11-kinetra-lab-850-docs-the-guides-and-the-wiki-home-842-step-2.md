# docs: the guides and the wiki Home (#842 step 2)

*Pull request [SMB-M87/Kinetra-Lab#850](https://github.com/SMB-M87/Kinetra-Lab/pull/850), merged 2026-12-11 from `docs/842-guides`.*

## What and why

Part of #842: step 2 of the plan in #848, the guides and the wiki Home.

- **Wiki Home** (`docs/README.md`): opens for a newcomer (what Lab is, then "start with the project overview, then one lab"), a diagram with all four labs, Evo and the tools, and one line per question row. A row for the version process.
- **The version process** moves from `tools/release/README.md` to `docs/releases/README.md#the-version-process` (*When a version is made*, *Previews*, *Making a version*), and the releases page's opening is three short sentences. The tool page keeps `## Versions`, `### Previews` and `### Making a version`, now only what the scripts and workflows publish and do, so the comments in `release.yml`, `tour.yml`, `shorts.yml`, `release_text.sh` and Kinetra's `workflow.md`/`github.md` still land on the right page. `docs/agents.md` :29 is one line and a link.
- **System architecture:** Evo runs from the bundled launcher too, and `kinetra_lab` serves four presentations. Drawing between ticks, routes, debug arrows, motion aids, the inspector's lock and a lab's look get their own section, *Drawing and debug layers*, one subheading each; the links from Demo, Dotio and the overlays page point at the subheadings.
- **Launcher and overlays:** Evo in the composition diagram, the window titles, the navigation table (HABITATS), the zoom table and the debug-menu shape; nine habitats instead of "six rows", with a link to Evo's *Run it* for the rows. The inspector paragraph moves from above the table of contents into *Debug menu*; the 1,700-character tick-and-frame-rates paragraph becomes *Tick and frame rates*, four bullets.
- **Factory simulation architecture:** *Execution* has a subheading per part (tick, occupancy and steering, parking, junction, corridor, corridor recovery, routing and departures, route recovery, loader), a lifecycle diagram for junction admission and for corridor recovery, and the opening no longer promises every traffic policy: make way, the departure check and right of way point to the i4sim guide. A sentence fragment ("traffic still uses local avoidance") gets back its "Other moving".
- **Performance:** a *Current state* first (one line per lab, with the hotspot each number comes from), Evo's own measurement (`--speed-table`), and the baseline of 2026-11-23 labelled as history; its long bullets and the hotspot paragraph are lists.
- **Windows:** five executables with the icon, `kinetra_evo` included.
- **Media guide:** the long table cells that step 1 did not touch are short.

## Verification

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: exit 0; its 21 names "removed from" `tools/release/README.md`, `docs/README.md` and `docs/agents.md` are the moved text, now in `docs/releases/README.md` (and `origin/main`, `tools/agent_maps.sh`, `release.yml` stay named elsewhere on purpose).
- A local scan of every `](file.md#anchor)` and `](#anchor)` in Lab's Markdown: none dangles. Whole-address links into the changed pages from Kinetra and `.github/` name anchors that still exist.
- `origin/main` merged in before the push.

## Review notes

- Only Markdown changed.
- **Not done here, on purpose:** the five bullets that step 1 added to `.agents/README.md#verification-in-lab` (graphics and smoke runs, sanitizers, selecting tests, `tools/build.sh`, cloud setup) stay: the plan's "One home" table makes the agent guide the home of CI, test presets and cloud setup, and the guide is 126 lines. The duplicates the table lists in other pages (lab READMEs, `launcher/README.md`, the root README) are for the later steps.
- Evo's new facts come from the code: `launcher::EvoHabitat` (nine), Evo's `make_settings` (HABITATS, six controls lines), `application.cpp` (zoom from half the fitted zoom to 120; RUNNING to ZOOM, then LAYERS and OVERLAYS, no SYSTEMS) and `labs/evo/CMakeLists.txt` (the icon).

### For the next worker

- New anchors: `docs/releases/README.md#the-version-process`, `#when-a-version-is-made`, `#previews`, `#making-a-version`; `docs/launcher-overlays.md#tick-and-frame-rates`; `docs/architecture.md#drawing-and-debug-layers` with `#drawing-between-ticks`, `#routes-under-bodies-arrows-over-them`, `#debug-arrows`, `#motion-aids`, `#the-inspectors-lock`, `#a-labs-look`; `docs/factory-simulation-architecture.md`'s Execution subheadings; `docs/performance.md#current-state` and `#the-baseline-of-2026-11-23` (`#summary` is gone; nothing linked it). `tools/release/README.md#versions`, `#previews` and `#making-a-version` still exist, for the workflow comments.
- The launcher overlays page is the home of the settings panel's back paths (HABITATS included now) and the generic debug-menu rows: step 3 and the lab steps can link `docs/launcher-overlays.md#navigation`, `#settings-policy` and `#debug-menu`.
- `check_copies.py` lists moved text as "removed" names; it exits 0, so read its list rather than chase it.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmgEjGY4dsY4byL14c) · [manager](https://claude.ai/code/session_01PNJvEmpY3b6gPCuGTcqPKi)

Effort: 42.5k tokens written (≈ 65 pages) · 11.7M read · $4.26 at 2026-12 prices, 17:26 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmgEjGY4dsY4byL14c","role":"worker","written":42471,"read":11695882,"usd":4.25720818,"at":"2026-12-11T17:26:46Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
