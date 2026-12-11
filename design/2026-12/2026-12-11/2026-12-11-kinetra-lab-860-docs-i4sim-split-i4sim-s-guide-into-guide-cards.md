# docs(i4sim): split i4sim's guide into guide, cards page and test guide

*Pull request [SMB-M87/Kinetra-Lab#860](https://github.com/SMB-M87/Kinetra-Lab/pull/860), merged 2026-12-11 from `docs/842-i4sim`.*

## What and why

Part of #842, step 6 of the plan in #848: i4sim's guide follows the module template, as Demo's (#855) and Dotio's (#857) do.

- **Cards page.** The 109 card blocks moved unchanged to [`labs/i4sim/docs/cards.md`](labs/i4sim/docs/cards.md), with heading levels up by one (anchors kept), the debug-menu table (now with ZOOM and FRAME SCENE, `controller_menu.cpp:140,298`), the HUD's touch placement and the color-vision paragraph (its own `## Colors`). CI's "Explain cards are current" step reads the new page; `cards.h` is regenerated in its own commit.
- **Guide** (`labs/i4sim/README.md`, 1060 → 279 lines), in the outline's order: Purpose, Concepts (with the times-in-seconds rule), Run (build → root Quick start), Controls (inputs first, the SETTINGS/DEBUG rows in the table, one touch paragraph), On screen (short flow, links to `labs/README.md#explain-cards`, `#touch-controls`, `#shared-lab-code`), Structure (folders as a table), How it works (the motion tick as a flowchart; no result tables), Invariants (theme and determinism link `labs/README.md`), Changing, Tests, Provenance, Open points (the finished #244 fix moved out).
- **Test guide.** The departure-check figures moved in from the guide (`### Departure check`); the convergence, guarantee and mutation checks keep their definition and one latest result, their dated logs moved to the wiki outbox [`docs/wiki/i4sim-measurement-history.md`](docs/wiki/i4sim-measurement-history.md), where the 2026-12-03 table's tier labels now match the tier table (tier 1 = cuts in mover-seconds; ticks reported). The Controller and Graphics suites are split into paragraphs, the metamorphic intro links the tool, the stale open point on #244 is gone, and the blueprint guide's test detail moved to Demonstrations.
- **Blueprint guide.** Retitled "Blueprints" with a one-line purpose, "loadscreen" → "blueprint screen", short Shows cells for H crossing and make way (the full sentences, quoted by the v0.2.0 shorts, sit in a list below the table), the scenario format its own `##`.
- **Inbound links.** Root README `#build-and-run` → `#run`; `docs/launcher-overlays.md` names the Demo and i4sim cards pages for their debug-menu rows.

## Verification

Level: Docs, plus the card regeneration.

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve in 55 Markdown files.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: exit 0; it lists names of moved text as removed (expected).
- `python3 -B external/Kinetra/tools/make_cards.py --root . --out labs/i4sim/src/cards.h --namespace i4sim --function i4sim_cards labs/i4sim/docs/cards.md --check`: `cards.h matches 109 card(s)`.
- Card blocks moved unchanged: the 109 ` ```card ` blocks of the old README equal those of `docs/cards.md`, in order (script comparison); none left in the README.
- **`cards.h` normalized diff is empty:** `git show origin/main:labs/i4sim/src/cards.h | sed 's|labs/i4sim/README.md#|labs/i4sim/docs/cards.md#|' | diff - labs/i4sim/src/cards.h` prints nothing (exit 0); the regeneration commit is 109 lines changed, each a source string.
- `clang-format --dry-run --Werror labs/i4sim/src/cards.h`: clean (each source string grows by 4 characters).
- Every `quote=` of `tools/capture/shorts/v0_2_0/*.py` on `labs/i4sim/README.md` and `labs/i4sim/blueprints/README.md` is still a substring of its page (as `cut.py` asserts).

## Review notes

- Nothing reads a card's `source` at run time in i4sim (`grep` over `labs/i4sim/src`, `include`, `tests` and `labs/shared`): it is not shown to the player nor tested.
- Code comments still cite the old places, e.g. `hud.h:100` (`labs/i4sim/README.md, "The HUD"`), `session.cpp:53` ("The settings panel"), `world_view.cpp:363` and `world_view.h:111` ("The objects"), `blueprint_screen.h:64` ("The rest of the screen"). Changing them is a code change outside this step's allowance; a follow-up can point them at `labs/i4sim/docs/cards.md`. Those citing "On screen" still hold.
- The reviewer's narrow task: the card blocks moved unchanged, `cards.h` differs only in source strings, nothing that reads a card's source points at the old place.

**For the next worker (step 7, Evo):**

- Same pattern held: a script over line ranges of `git show HEAD:<file>`, asserting each range's first words, with a `relink()` that resolves relative links from the old file's directory (fragment-only links stay when the anchor exists in the new page, else get the old page's relative path). Rerun it from a clean checkout after each fix instead of patching outputs.
- Check the shorts' quotes before shortening any sentence: `tools/capture/shorts/v0_2_0/*.py` quotes Evo's README too (short01 and others); a quoted sentence can move within its file, not change.
- `check_docs.py` caught every link whose origin chunk was mislabeled (new text written for the target page must be labeled as new, not as moved).
- Code comments that cite a README section by name are not updated by this pattern; list them in Review notes.

Sessions: [worker](https://claude.ai/code/session_01PNJvEka4sToLhi85mR5knX) · [manager](https://claude.ai/code/session_01PNJvEmpY3b6gPCuGTcqPKi)

Effort: 46.9k tokens written (≈ 72 pages) · 12.0M read · $4.72 at 2026-12 prices, 19:18 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEka4sToLhi85mR5knX","role":"worker","written":46881,"read":11962257,"usd":4.71660158,"at":"2026-12-11T19:18:20Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
