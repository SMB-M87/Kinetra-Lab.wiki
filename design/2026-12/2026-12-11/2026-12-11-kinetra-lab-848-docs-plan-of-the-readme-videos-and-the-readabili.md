# docs: plan of the README videos and the readability pass (#842)

*Pull request [SMB-M87/Kinetra-Lab#848](https://github.com/SMB-M87/Kinetra-Lab/pull/848), merged 2026-12-11 from `docs/842-plan`.*

## Problem

The root README shows only the newest of three YouTube videos, and its Evo section describes colors and a phone limit that v0.2.2 changed (#847). Beyond the README, Kinetra-Lab's documentation, and the wiki built from it, has grown hard to read: the four lab READMEs are 1,060 to 1,530 lines each, of which 50 to 75 % are explain-card blocks; dated measurement logs bury the commands; the same text (touch controls, the settings panel, Evo's LEARN/PLAY rows, the version process) lives in up to four places; and several guides still describe three labs. The wiki's Home opens with "Design explanations live here" and a diagram without Evo.

This pull request holds the plan: an inventory of every page, then one pull request per area. A fresh session runs each step and reads only its own section plus the Decisions. The last step runs on this branch and closes #842.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Order | Step 1 is the README videos plus #847, as decided with the user; then the shared homes (guides, `labs/README.md`), then one lab at a time, and the wiki check last | The lab steps link to the shared homes, so those must exist first |
| Explain-card blocks | Move each lab's card blocks out of its README into `labs/<lab>/docs/cards.md`. Change the path in `ci.yml`'s "Explain cards are current" step and in the README's make_cards command. Each README keeps one sentence and a link to its cards page (approved by the orchestrator) | They are 50 to 75 % of each lab page and are source data for `cards.h`, not reading. `make_cards.py` takes any Markdown path. **Corrected at step 4:** `make_cards.py` writes each card's source page into `cards.h` (`<page>#<heading>`), so the move changes every source string. Decided by the orchestrator: regenerate `cards.h` in its own commit, and show in the description that its diff with `README.md#` → `docs/cards.md#` normalized is empty. Such a step is code: full CI and a reviewer |
| Dated measurement logs | Move them to the wiki outbox `docs/wiki/<Page>.md`, which `wiki_history.py` moves to the wiki's `history/` at the merge. The current page keeps the latest result and a link | A log is history: the reader wants the current state and the command to measure again |
| Duplicated text | One home per topic (table below). Every other page keeps one sentence and a link | Explain once, link afterwards (Kinetra's [writing to teach](https://github.com/SMB-M87/Kinetra/blob/main/docs/documentation.md#writing-to-teach)) |
| Wiki Home and sidebar | Home stays `docs/README.md`. Rewrite it for a newcomer: what Lab is, then "start with the Project overview, then one lab", with Evo in the diagram. The sidebar's grouping comes from Kinetra's `wiki_publish.py` (`section_of`), so it is a Kinetra change, reported to the orchestrator rather than made here | Lab has no wiki config of its own. A Lab session cannot push to Kinetra |
| Reviews | No reviewer for docs-only steps (user's limit). Steps 4 to 7 regenerate `cards.h`, so their session starts a reviewer (`create_session`, model `opus`, effort `medium`) with a narrow task: the card blocks moved unchanged, `cards.h` differs only in source strings, nothing that reads a card's source points at the old place. The manager merges each one | Docs-only; CI checks the links and the cards |
| Sessions | One step session at a time, each `create_session` with model `opus` and effort `high` | User's limits: another worker runs beside this one |

**One home per duplicated topic**

| Topic | Home | Now also in |
| --- | --- | --- |
| Settings panel "back" paths, generic debug-menu rows, SYSTEMS | `docs/launcher-overlays.md` | README.md:34, architecture.md:103, launcher/README.md:60, demo:54/76, dotio:52/71, i4sim:962 |
| Evo's LEARN/PLAY launcher rows | `labs/evo/README.md#run-it` | README.md:90, launcher/README.md:64, docs/media/README.md:20-22 |
| Explain cards, touch bindings, "its look is its theme", math.h determinism | `labs/README.md#shared-lab-code` | demo:59/80-85/776-777, dotio:56/75-79/907-908, i4sim:73/81-86/1011 |
| Metamorphic tests, adapter tables, verdict rule | `tools/bench/README.md` | demo:830/848-856, dotio:950-966, i4sim/tests:98/171-206 |
| The version process | `docs/releases/README.md` | tools/release/README.md:96-197, docs/agents.md:29 |
| The tour video | `tools/capture/README.md#the-tour-video` | docs/media/README.md:121-139 |
| CI, test presets, cloud setup | `.agents/README.md` and Kinetra's development guide | README.md:156/174/228-262, windows.md:124 |
| Build commands | Root Quick start and `labs/README.md` | i4sim:32-37, per-lab ctest blocks |
| What Evo's window draws | `labs/evo/reference.md#what-the-window-draws` | evo README:74-88, the cards |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every link and anchor still resolves after a move | `python3 -B external/Kinetra/tools/check_docs.py` | Docs, every step |
| No page still names a removed name | `python3 -B external/Kinetra/tools/check_copies.py --base origin/main` | Docs, every step |
| A card move changes no explain text | `make_cards.py ... --check` per lab as in `ci.yml`; the diff of `labs/<lab>/src/cards.h` with source paths normalized is empty | Full CI and a reviewer, steps 4 to 7 |
| The README opens all three videos, oldest first | Each thumbnail's link is `https://youtu.be/<id>` of [the videos list](../blob/main/docs/releases/README.md#videos) | Docs, step 1 |
| A newcomer reads Home and one lab without getting lost | A fresh read in the wiki's order, each page with a short opening | Docs, step 9 |

## Inventory

Line numbers are from `main` at 27c7fc1. A step checks its rows off in this description when its pull request merges.

### Root, media and release (step 1)

- [x] **README.md** (272): one video. Old Evo colors at :87-98 (red/blue/gold, now orange Demo, sky-blue Dotio, green i4sim). Phone sentence :104 predates touch. Developer reference (cloud setup :156, CI :174, tests :228-262) buries the newcomer path. Layout tree :120-136 lacks release, web, coverage, tidy, evo_observe. "loadscreen" at :34 and :69. → three thumbnails, fix #847, move the developer reference to links, update the tree, say "blueprint screen".
- [x] **docs/media/README.md** (139): table cells are paragraphs; old colors :41-42; thumbnail rows :46-47 assume one video; :121-139 repeat the tour section. → fix, three thumbnails, link the tour home.
- [x] **tools/release/README.md** (236): phone bullet :93; the video step adds only one README video. → fix the bullet with #847; a new video appends a thumbnail. (Its version-process part moves in step 2.)

### Guides and the wiki Home (step 2)

- [x] **docs/README.md** (70, the wiki Home): opens with "Design explanations live here"; diagram :19-30 lacks Evo and the tools; FAQ rows :42/:46 are paragraphs. → newcomer opening and path, Evo in the diagram, one line per row.
- [x] **docs/architecture.md** (145): :67 says Evo is not in the launcher and that `kinetra_lab` has three presentations; :107-139 (drawing between ticks, arrows, aids, themes) is buried in "Session ownership". → fix :67; own section "Drawing and debug layers".
- [x] **docs/launcher-overlays.md** (119): Evo missing at :19-27, :41, :66-70, :83; "six rows" at :32 (now nine); :5 precedes the TOC; :64 is 1,700 characters. → add Evo, fix the count, move :5, split :64.
- [x] **docs/factory-simulation-architecture.md** (334): "Execution" :124-266 is 140 lines without subheadings; the opening promises every traffic policy, but three live in the i4sim README. → a subheading per policy (parking, junction, corridor, recovery, routing, loader), small lifecycle diagrams, correct the promise.
- [x] **docs/performance.md** (142): baseline tables of 2026-11-23 beside later hotspot numbers; ~900-character bullets; no word on Evo. → three-line current state first, label the baseline as history, say whether Evo is measured.
- [x] **docs/windows.md** (139): :112 "four application executables" leaves out `kinetra_evo`. → fix.
- [x] **docs/releases/README.md** (51): one long opening sentence. → shorten; becomes the home of the version process (from tools/release :96-197 and docs/agents.md :29).
- [x] **docs/agents.md** (38), **docs/releases/newcomer-test.md** (47): GitHub-address caveats now false. Fixed in this branch's first commit.
- [x] CONTRIBUTING.md, SECURITY.md, docs/releases/v0.*.md (historical): ok.

### Shared homes and tools (step 3)

- [x] **labs/README.md** (64): diagram :20-31 and run commands :44-50 lack Evo; "Shared Lab code" :37 is one 4,000-character bullet. → add Evo; split :37 into a table (helper, header, purpose); become the home for cards, touch, theme and determinism text.
- [x] **launcher/README.md** (103): :64 is 2,600 characters on Evo's nine rows; nav line :14 links ../README.md twice. → two lines plus a link; drop the duplicate.
- [x] **tools/bench/README.md** (279): "The comparison" :57-111 is a log of dated decisions; Concepts comes late (:178); 23 lines over 600 characters. → Concepts first; dated decisions to a Decisions table or the wiki outbox; one line per gate rule; become the home of the metamorphic text.
- [x] **tools/capture/README.md** (176): bullet walls in "How it works" and "The tour video". → a tour pipeline diagram first, shorter bullets.
- [x] **tools/capture/shorts/README.md** (159): two paragraphs before the TOC; the 36-row v0.2.0 catalog :77-127 sits in the generic page. → one-sentence opening; catalog to a v0_2_0 page beside catalog.py.
- [x] **tools/capture/releases/v0_3_0/README.md** (52): cells :29-30 of ~750 characters. → shorten, link shoot.sh.
- [x] **tools/evo_observe/README.md** (107): no TOC. → add one.
- [x] tools/coverage, math_check, tidy, verify (+ impact.md), web, capture/releases/v0_2_0, evo_observe/examples/v0_3_0: ok.

### Demo (step 4)

- [x] **labs/demo/README.md** (1141): "On screen" :78-647 is 77 card blocks; the key prose :87 is one 199-word paragraph. Concepts :648 comes after 570 lines that use its terms. Controls :45-77 mixes inputs, touch internals, inspector CLI, debug menu, tuning, SYSTEMS. Script classes at :43 sit in Scenarios. Lifecycle :757-764 is a process in a table. Tests :800-1128 hold 280 lines of dated logs (:846-1128). Open points :1135 split by a blank line. → outline below.

  ```
  # Demo  (intro + demo-clip.gif)    ## Purpose and scope ("Demo owns" / "Kinetra gives")
  ## Concepts (from :648)            ## Scenarios (table only)
  ## Controls (inputs + 1 touch line; shared rows → docs/launcher-overlays.md)
  ## On screen (explain, tour, hint flowchart; cards → docs/cards.md)
  ## Structure (one-sentence takeaway; folders as a table)
  ## How it works: A frame / Streaming (flowchart) / A tick (flowchart) /
     Agent lifecycle (stateDiagram) / Showcases (from :43) / Passing and rules in seconds
  ## Invariants and contracts (shared bullets → labs/README.md)
  ## Changing this module (numbered steps)   ## Tests (summary + commands → tests/README.md)
  ## Open points (one list)
  labs/demo/docs/cards.md   ← :78-647 card blocks, debug-menu table and tuning :63-77
  labs/demo/tests/README.md ← suites, metamorphic, experiments (:800-887), like i4sim/tests
  docs/wiki outbox          ← dated measurements :888-1128
  ```

### Dotio (step 5)

- [x] **labs/dotio/README.md** (1124): "On screen" :73-793 is 98 cards; the key teaching (state colors and glyphs, :125) hides among them. "Launch and controls" :41-72 mixes flags, inputs, bindings, menu, tuning, SYSTEMS. AI-state transitions :844-852 are a table. Tests :926-1109 hold ~150 lines of dated #247/#248 results. Open points split at :1113. → outline below.

  ```
  # Dotio (intro + dotio-clip.gif)   ## Purpose and scope   ## Concepts (shorten Legacy pixels)
  ## Start (flags, difficulty, seed)  ## Controls (inputs + 1 touch line)
  ## On screen (short flow; cards → docs/cards.md)   ## Structure (keep)
  ## How it works: A frame and its ticks / Residency and population /
     AI states (stateDiagram + colors and glyphs from :125) / Navigation, passing, wander /
     Pursuit search (flowchart + level table) / Combat and difficulty / Seeds
  ## Invariants and contracts (shared → labs/README.md)  ## Changing this module (keep)
  ## Tests (summary + commands → tests/README.md)  ## Open points (one list)  ## Provenance
  labs/dotio/docs/cards.md   ← :73-793, menu and tuning :58-71
  labs/dotio/tests/README.md ← :926-1109; dated #247/#248 results → docs/wiki outbox
  ```

### i4sim (step 6)

- [x] **labs/i4sim/README.md** (1060): "On screen" :79-876 is 109 cards. Concepts :877 comes after them. Build :28-47 repeats the root commands. Controls :48-78: menu before inputs, 178-word touch paragraph :73, time units :75 and color vision :77 off-topic; the menu table :50-56 leaves out "ZOOM, FRAME SCENE" (`controller_menu.cpp:140,298`). Motion tick :951-958 is a table; a measurement table :1001-1004 sits mid-explanation. Open point :1059 is a finished fix. → outline below.
- [x] **labs/i4sim/blueprints/README.md** (92): no opening line; title leaves out the showcase and the scenario format; "loadscreen" at :19/:39/:91; cells of 40+ words :45-46; :55 is test detail. → one-line purpose, retitle "Blueprints", "blueprint screen", short cells, :55 → tests/README, the format as its own `##`.
- [x] **labs/i4sim/tests/README.md** (370): Experiments :171-344 mostly a dated log (:239-344); tier labels :245 contradict the tier table :200-202; Controller and Graphics suites are one paragraph each; open point :366 names closed #244. → logs to the wiki outbox, fix the tiers, split the paragraphs, drop :366.

  ```
  # i4sim (intro + i4sim-clip.gif)   ## Purpose and scope
  ## Concepts (from :877, + times in seconds from :75)
  ## Run (examples + options table; build → root Quick start)
  ## Controls (inputs first + 1 touch line)
  ## On screen (short flow; cards → docs/cards.md)   ## Structure (folders as a table)
  ## How it works: A frame / A tick / A motion tick (flowchart) / Steering profiles /
     Safety stop / Traffic policies (no result tables)
  ## Invariants and contracts   ## Changing this module (keep)   ## Tests (keep, the model)
  ## Provenance and differences  ## Open points
  labs/i4sim/docs/cards.md ← :79-876, menu table :50-56 (+ ZOOM, FRAME SCENE), colors :77
  tests/README or the outbox ← table :1001-1004, :1059
  ```

### Evo README (step 7)

- [x] **labs/evo/README.md** (1532): the intro is one 787-character paragraph without a picture. Run it :28-88 has a 2,003-character paragraph (:30) and a 794-character touch paragraph (:72); "What you see", Hand and Names :74-88 repeat the Controls and the cards. "On screen" :90-1049 is 132 cards (63 % of the page). Concepts :1051-1091 has 30 rows with formulas. "How it works" :1149-1421 follows three good overviews with 17 option subsections that repeat reference.md (:1361 is 1,350 characters). Invariants :1423-1451: nine bullets say "X off ⇒ fingerprints stand". Recipes :1453-1471 over 1,000 characters. Tests :1473-1499 repeat tests/README.md, and the command :1495 omits `kinetra_evo_explain_tests`. Open points :1501-1532: 30 unordered bullets; :1503 (22×) contradicts :1532 (36×, matches findings.md); :1515 is stale (the AT SCHOOL wait screen exists). → outline below.

  ```
  # Evo (2 sentences + evo-camps clip)
  ## Purpose and scope (+ the side-page links from :20)
  ## Run it (launcher: 3 bullets + screenshot; 4 commands)   ### Controls (table; touch 2 lines)
  ## What you see (1 paragraph + labeled screenshot → reference.md#what-the-window-draws)
  ## Concepts (~10 core terms, one example creature first)
  ## Structure (diagram; file table grouped by its targets, or → reference.md#files)
  ## How it works: The layers of a world / The life of a creature / Where each rule lives /
     School and tribes (shortened) / A tick in the world (shortened) /
     Options at a glance, one line + link each:
       hunters, calls, habitats, patches            → labs/evo/docs/habitats.md
       minds, learning in a life                    → labs/evo/docs/minds.md
       bodies, ecology (flow)                       → labs/evo/docs/bodies-and-ecology.md
       settling, crafts, industry, diligence        → labs/evo/docs/settling.md
       codes, duels, habitat schools, release world → labs/evo/docs/schools-and-duels.md
       observing, storing                           → reference.md (already there)
  ## Invariants and contracts (one rule "an option that is off changes nothing" + its list)
  ## Changing this module (short recipes)   ## Tests (commands, fixed + link tests/README.md)
  ## Open points (grouped; stale and duplicate items out)
  labs/evo/docs/cards.md ← the 132 card blocks
  ```

### Evo side pages (step 8)

- [x] **labs/evo/decisions.md** (211): one 199-row chronological table; rows up to 1,819 characters; superseded rows stay (:203 vs :204). → topic sections (school, brain, world, hunters and calls, settling, formats, v0.3.0 options, window and explain); "Why" about two sentences; superseded rows out.
- [x] **labs/evo/findings.md** (352): historical order; the "before bodies" caveat buried at the end of Speed; three near-identical speed tables :306-349. → five headline results and the caveat first; by topic; the latest speed table only, older ones to the outbox.
- [x] **labs/evo/reference.md** (152): :109 is one ~4,000-character paragraph on every drawn shape; option cells to ~800 characters; Examples :20-48 repeat README :36-46; a mind's slow-unit frame "green" at :109, "teal" in README :82 and the tests. → sub-headings (creatures, terrain, camps, panels, brain panel) with a screenshot; short cells linking the step 7 sub-pages; teal.
- [x] **labs/evo/docs/ui-study.md** (201): describes v0.2.1 in the present tense; :42/:113/:115 (yellow text rows, now the census panel), :46/:112/:117 stale. → open with "Snapshot of v0.2.1; what landed" (#629 census, legend, #631 map), or move to the outbox.
- [x] **labs/evo/tests/README.md** (50): :28 is one 24,882-character paragraph; :46 and :50 over 3,000. → one subsection per test file, a case per line; the Commands section is the one home.

### The wiki check (step 9, this branch)

- [x] A newcomer reads the wiki's Home, the Project overview and one lab page in order, and every link from the sidebar lands on a page with a short opening. Report the sidebar change for Kinetra (below).

## Steps

Every step: branch from a fresh `origin/main`, verify docs (`python3 -B external/Kinetra/tools/check_docs.py`, `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`, and for a card move `python3 external/Kinetra/tools/make_cards.py ... --check` as in `ci.yml`), follow the outline and the rows of its inventory section, keep the content (move it, do not drop it, unless the row says stale), and add "For the next worker" to the Review notes. The `ci.yml` card paths and the regenerated `labs/<lab>/src/cards.h` (steps 4 to 7) are the only non-Markdown edits allowed: a step that needs any other code or workflow change stops and reports to the manager. Merge `origin/main` in before the final push (code fixes #845 and #846 may touch `labs/dotio` and `labs/evo` meanwhile). The pull request says `Part of #842`, apart from the exceptions named. The manager merges.

### Step 1: the videos and Evo's text in the root README

- **Branch** `docs/842-readme-videos`. **Says** `Closes #847` and `Part of #842`.
- **Files:** `README.md`, `docs/media/README.md`, `tools/release/README.md`, two new thumbnails in `docs/media/`.
- **Videos**, oldest first, from [docs/releases/README.md#videos](../blob/main/docs/releases/README.md#videos): *Kinetra-Lab tour* (2026-11, `jkPwx831MOU`), *v0.1.0: the full tour* (`ou5pp4i-V_s`), *v0.2.0* (`CdoDxhUaR70`). Each is `[[title](docs/media/<thumbnail>)](https://youtu.be/<id>)` with a one-line caption (version, what it shows). The v0.2.0 thumbnail exists (`kinetra-lab-v0.2.0-thumbnail.png`). Add the other two with the same naming; YouTube's own thumbnail (`https://i.ytimg.com/vi/<id>/maxresdefault.jpg`) is fine. If the network refuses that host, do not block: land the rest and name what is missing under Review notes.
- **Rule:** the media guide (rows :46-47) and the release tool's video step now say a new upload appends its thumbnail to the README's list.
- **#847:** the tribe colors are orange (Demo), sky blue (Dotio) and green (i4sim) (`labs/evo/src/presentation/presentation.cpp:83`, theme categories). Fix README :87-98 (text and alt text: hunters' rings are orange), docs/media/README.md :41-42, and the phone sentence in README :104 and tools/release/README.md :93: v0.2.2 brings touch controls to every lab (docs/releases/v0.2.2.md), so say what a phone can do with the web page now. The five Evo clips (`docs/media/evo-*-clip.gif`) show the old look: re-record them with the media guide's own recipe if it runs here headless; otherwise do not block: land the rest and name what is missing under Review notes, and the manager reports it to the orchestrator.
- **Readability:** the rest of the README's inventory row (developer reference to links, the layout tree, "blueprint screen", the settings-panel sentence :34 → a link to `docs/launcher-overlays.md`).
- **Next step must know:** the new README anchors, if any changed.

### Step 2: the guides and the wiki Home

- **Branch** `docs/842-guides`. **Files:** the "Guides and the wiki Home" rows, plus `tools/release/README.md` (its version process :96-197 moves to `docs/releases/README.md`, the tool page keeps the scripts and a link) and `docs/agents.md` :29 (one line and a link).
- Check the incoming links to every moved anchor (`grep -rn 'release/README.md#'`), also in `.agents/`, `.claude/`, `.github/` and Kinetra's pages that link Lab.
- **From step 1 (#849):** no README anchor changed; the README now links `docs/launcher-overlays.md` and `.agents/README.md#verification-in-lab`, so keep those anchors. The agent guide's "Verification in Lab" grew by five bullets (graphics and smoke runs, sanitizers, selecting tests, `tools/build.sh`, cloud setup): move them to a developer page if the guide must stay short, and fix the README's link with them. `docs/media/README.md`'s table cells are still long paragraphs apart from the rows step 1 touched: shorten them here. Old media is reachable through `gh api repos/<repo>/contents/<path>?ref=<sha>` with `Accept: application/vnd.github.raw`; `i.ytimg.com` is refused.
- **Next step must know:** the new anchors of the launcher overlays and the version process.

### Step 3: the shared homes and the tools

- **Branch** `docs/842-shared-homes`. **Files:** the "Shared homes and tools" rows.
- `labs/README.md#shared-lab-code` becomes the home for the explain cards (with the make_cards command), touch bindings, "its look is its theme" and the math.h determinism rule; `tools/bench/README.md` for the metamorphic tests, the adapter tables and the verdict rule. Write each once, from the fullest of the copies named in the "One home" table; leave the lab pages for steps 4 to 7, which replace their copies with links.
- **From step 2 (#850):** `docs/launcher-overlays.md` is the home of the settings panel's back paths (HABITATS included) and the generic debug-menu rows: link `#navigation`, `#settings-policy` and `#debug-menu`. New anchors: `docs/releases/README.md#the-version-process`, `docs/architecture.md#drawing-and-debug-layers` (with `#a-labs-look`), `docs/launcher-overlays.md#tick-and-frame-rates`, `docs/performance.md#current-state`. `check_copies.py` lists moved text as "removed" names and still exits 0: read its list rather than chase it. A diff touching `docs/media/README.md` makes CI build in full.
- **Next step must know:** the exact anchors of these homes.

### Step 4: Demo

- **Branch** `docs/842-demo`. **Files:** `labs/demo/README.md`, new `labs/demo/docs/cards.md`, new `labs/demo/tests/README.md`, a `docs/wiki/` outbox page for the logs, `.github/workflows/ci.yml` (the demo make_cards path), and any page that links the moved anchors (`grep -rn 'demo/README.md#'`).
- Move the card blocks unchanged, then regenerate `cards.h` with `make_cards.py` in its own commit, and show that its diff with `README.md#` → `docs/cards.md#` normalized is empty. If a card's source is shown to the player or tested, say so in Review notes. Each card heading's anchor is linked from code comments and other pages: grep for them.
- `docs/releases/newcomer-test.md` names the `labs/<lab>/docs/cards.md` pages as an allowed source for its answers (this step is the first to move cards).
- **From steps 2 and 3 (#850, #852), for steps 4 to 7:** replace the lab's copies of the card intro, touch, theme and determinism paragraphs with one sentence and a link to `labs/README.md#explain-cards`, `#touch-controls`, `#its-look-is-its-theme` and `#determinism`; keep only what is lab-specific (the controls' layout, the theme's accent, the lab's generator). The make_cards command there names `<page with the card blocks>`, so it holds after the move. Each lab keeps its own adapter table and metamorphic figures, and links `tools/bench/README.md#the-labs-adapters`, `#gates` and `#metamorphic-relations` instead of re-explaining them. Shared settings-panel and debug-menu rows link `docs/launcher-overlays.md#navigation`, `#settings-policy` and `#debug-menu`. `check_copies.py` lists moved text as "removed" and still exits 0.
- This step sets the pattern for steps 5 to 7: write the pattern (file names, outbox page name, what moved where) into "For the next worker".

### Step 5: Dotio

- **Branch** `docs/842-dotio`. Same pattern as step 4 for `labs/dotio/`, with its outline.
- **The pattern from step 4 (#855), for steps 5 to 7:**
  - Card blocks go to `labs/<lab>/docs/cards.md`, with the lab's debug-menu table, tuning and SYSTEMS text under "The debug menu"; heading levels go up by one (`###` → `##`), which keeps the anchors. Regenerate `cards.h` in its own commit; every `source` string becomes `labs/<lab>/docs/cards.md#<heading>`; show the normalized diff in Verification. Start a reviewer (`create_session`, model `opus`, effort `medium`) with the narrow task from the Decisions.
  - Tests, metamorphic relations and experiments go to `labs/<lab>/tests/README.md`, one latest result per experiment; dated logs go to `docs/wiki/<Lab>-measurement-history.md`.
  - Grep `<lab>/README.md#` for inbound links and redirect moved anchors (mostly `tools/bench/README.md`, `.agents/README.md`, the root README).
  - Links in moved text need their depth fixed (`../` → `../../` under `tests/`); a plain `../shared/` link is easy to miss, `check_docs.py` catches it.

### Step 6: i4sim

- **Branch** `docs/842-i4sim`. Same pattern for `labs/i4sim/`, with its outline, plus `blueprints/README.md` and `tests/README.md`.
- **From step 5 (#857), for steps 6 and 7:** script the split: build `docs/cards.md` from the card line range, rebuild the guide from line ranges of the old README, and relink moved text with `os.path.relpath` from the old directory to the new one; assert each source line's first words to catch drifting line numbers. Grep inbound anchors in `<lab>/README.md#`, `docs/launcher-overlays.md` (its "rows of each application" sentence; Demo's link there still points at its README rather than its cards page: fix it too) and `tools/capture/shorts/*/short*.py` (quotes checked at render time; a quote change there is code: stop and report). Run `clang-format --dry-run --Werror` on the regenerated `cards.h`: each source string grows by 4 characters.

### Step 7: the Evo README

- **Branch** `docs/842-evo`. Same pattern for `labs/evo/README.md` with its outline, and the five new sub-pages under `labs/evo/docs/`. Each sub-page opens with what it is for and links back. Evo's sub-page names must give free wiki names (`check_docs.py` fails otherwise).
- `labs/shared/include/kinetra_lab/session.h:55` still says the cards come "from the card blocks of its README" (reviewer's nit on #855): fix that comment here, the last card move; it is the only code edit besides `cards.h`.
- **From step 6 (#860):** script the split over line ranges of `git show HEAD:<file>`, asserting each range's first words, with a `relink()` that resolves relative links from the old file's directory (a fragment-only link stays when its anchor exists in the new page, else gets the old page's relative path); rerun the script from a clean checkout after each fix rather than patching its output. `tools/capture/shorts/v0_2_0/*.py` quotes Evo's README (short01 and others): a quoted sentence may move within its file, not change. Label text written new for a target page as new, not moved. List code comments that cite a moved README section by name in Review notes (do not change them, apart from `session.h:55`).
- The 132 cards include Evo's explain text for options: keep their text unchanged, so `cards.h` changes only in its source strings.
- The newcomer test (`docs/releases/newcomer-test.md`) just scored 15/15 from `labs/evo/README.md`: for each of its questions, keep the answer on the README or link the page it moved to. List the questions and where each answer now stands under Review notes.

### Step 8: Evo's side pages

- **Branch** `docs/842-evo-pages`. **Files:** the "Evo side pages" rows; link the sub-pages from step 7 (`labs/evo/docs/habitats.md`, `minds.md`, `bodies-and-ecology.md`, `settling.md`, `schools-and-duels.md`, `cards.md`).
- **From step 7 (#862):** `reference.md#what-the-window-draws` now opens with "In short" (the README's old bullets, the hand and names) above its own "In full" paragraphs; they overlap, so merge them there. `tools/capture/shorts/v0_2_0/*.py` quotes thirteen sentences from `labs/evo/README.md` (Concepts, School, A tick, Settling, The world of the release): leave the README alone. The newcomer test's answers now point at the README, `docs/cards.md`, `docs/habitats.md`, `docs/settling.md` and `reference.md#what-the-window-draws` (table in #862's Review notes): keep those anchors. Markdown only in this step.

### Step 9: the wiki check (this branch)

- **Branch** `docs/842-plan` (this pull request): fetch it, merge `origin/main` in first (the branch is behind steps 1 to 8), then work there. The manager edits this description (checkboxes, `Closes #842`); you only report.
- **From step 8 (#863):** the outbox pages `Evo-decision-log` and `Evo-speed-history` (and `Demo-`, `Dotio-` measurement histories) move to the wiki's `history/` after their merge: check they are there and linked. Markdown only; a code or workflow change stops and is reported.
- Read `docs/README.md`, the root README and `labs/evo/README.md` as a newcomer would, in the wiki's order (the publisher's `--dry-run` or the published wiki), and fix what still trips. Check every inventory row off.
- Report to the manager the sidebar change for Kinetra's `wiki_publish.py` `section_of()`: CONTRIBUTING and SECURITY under Overview, labs apart from tools (tools folded), `docs/releases/` in its own folded section. Add the Lab code comments that still cite moved README sections (from steps 4 to 7's Review notes, i4sim `hud.h:100`, `session.cpp:53`, `world_view.cpp:363`, `world_view.h:111`, `blueprint_screen.h:64`; Evo `src/presentation/session.cpp:43`, `src/application.cpp:439`, `include/evo/presentation/presentation.h:400`, `include/evo/configuration.h:51`, `tests/explain_tests.cpp:1` ("On screen"), `src/main.cpp:378` (imitation rate, now `docs/minds.md`); and any Demo or Dotio ones from #855 and #857) as one follow-up. Add every place in Kinetra that says cards live in the module README (`docs/documentation.md#card-blocks`, the doc-module template and skill). The manager passes it to the orchestrator as a Kinetra issue.

## What and why

The plan of #842 (and #847): an inventory of Kinetra-Lab's documentation and the steps of its readability pass. This branch's first commit fixes two stale submodule caveats (`docs/agents.md`, `docs/releases/newcomer-test.md`); step 9 (c7572ad) landed here: the wiki read in order as a newcomer, Home's process rows moved to a "How we work" section, the README's dangling Kinetra link fixed, the Evo UI study and the bench README opened with what they are, and the history pages checked in the wiki's `history/`.

The steps: #849 (step 1, closed #847), #850, #852, #855, #857, #860, #862 and #863. Every inventory row is checked off. Left as follow-ups for the orchestrator: an issue in Kinetra (cards pages in its docs, skills and `make_cards.py`/`explain.h` examples; the Lab sidebar grouping in `wiki_publish.py`), an issue in Lab (code comments citing moved README sections), and the launcher's Evo still `docs/media/evo-preview.png` in the old colors.

Closes #842

## Verification

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: 0 places.
- Step 9 on c7572ad: the diff against `main` is Markdown only; full CI green (the merge of `main` brought steps 4 to 8 in).

## Review notes

The inventory came from three read-only surveys (root and guides with tools; Evo; Demo, Dotio and i4sim) against Kinetra's writing-to-teach and wiki rules. Line numbers are from `main` at 27c7fc1 and drift as steps merge; a step session greps rather than trusts them.

Sessions: [manager](https://claude.ai/code/session_01PNJvEmpY3b6gPCuGTcqPKi) · [step 9](https://claude.ai/code/session_01PNJvEmR894j2TnhmK18oL6) · orchestrators [1](https://claude.ai/code/session_01PNJvEm3CWgJ8cvGYiJfqY2), [2](https://claude.ai/code/session_01PNJvEoEpZjN6zrC4hFizej), [3](https://claude.ai/code/session_01PNJvEm9djAxUXTaRV54rei)

Effort: 60.5k tokens written (≈ 93 pages) · 17.4M read · $7.64 at 2026-12 prices, 16:41 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmpY3b6gPCuGTcqPKi","role":"worker","written":60506,"read":17417479,"usd":7.64431904,"at":"2026-12-11T16:41:06Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
