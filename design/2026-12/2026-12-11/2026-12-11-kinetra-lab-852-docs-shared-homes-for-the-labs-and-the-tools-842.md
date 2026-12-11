# docs: shared homes for the labs and the tools (#842 step 3)

*Pull request [SMB-M87/Kinetra-Lab#852](https://github.com/SMB-M87/Kinetra-Lab/pull/852), merged 2026-12-11 from `docs/842-shared-homes`.*

## What and why

Part of #842: step 3 of the plan in #848, the shared homes and the tools. Each shared topic gets one home that the lab steps (4 to 7) can link to.

- **`labs/README.md`**: Evo in the diagram and the run commands. "Shared Lab code" is now a table (helper, header, purpose), with the test helpers in a second table. It is the home of four shared texts, written once from the fullest copy:
  - [explain cards](labs/README.md#explain-cards), with the generic `make_cards.py` command;
  - [touch controls](labs/README.md#touch-controls);
  - [its look is its theme](labs/README.md#its-look-is-its-theme);
  - [determinism](labs/README.md#determinism).
- **`launcher/README.md`**: Evo's nine rows (2,600 characters) are now two lines plus a link to [Evo, run it](labs/evo/README.md#run-it). The duplicate nav link is gone.
- **`tools/bench/README.md`**: Concepts comes first. New sections:
  - "The labs' adapters": one row per part of an experiment, one column per lab, linking each lab's full table;
  - "The verdict rule": the current rule as a table;
  - "Gates": one row per rule (`equivalent`, `not_worse`, `at_most`, `better`);
  - "Decisions": one line per dated rule;
  - "Metamorphic relations": the shared text.

  The dated reruns go to the wiki outbox, [docs/wiki/Bench-comparison-history.md](docs/wiki/Bench-comparison-history.md). Lines over 600 characters went from 23 to 12.
- **`tools/capture/README.md`**: "The tour video" opens with a pipeline diagram. Its bullets are grouped as script, voice and texts, and publishing, and the longest are split.
- **`tools/capture/shorts/README.md`**: a one-sentence opening. The 36-row v0.2.0 catalog and its measurements moved to [tools/capture/shorts/v0_2_0/README.md](tools/capture/shorts/v0_2_0/README.md), beside `catalog.py`.
- **`tools/capture/releases/v0_3_0/README.md`**: the two long cells are shortened; they link `shoot.sh`, which holds the parameters.
- **`tools/evo_observe/README.md`**: a table of contents.

**Anchors for the next steps:**
- `labs/README.md#shared-lab-code`, `#explain-cards`, `#touch-controls`, `#its-look-is-its-theme`, `#determinism`
- `tools/bench/README.md#the-labs-adapters`, `#the-verdict-rule`, `#gates`, `#decisions`, `#metamorphic-relations`

## Verification

Docs only, with no code or workflow change:

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve in 50 Markdown files.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: exit 0. It lists moved names as "removed", and each still has a home.
- `python3 tools/capture/shorts/v0_2_0/catalog.py`: passes.
- `origin/main` was merged in before the push.

## Review notes

- **Old anchors removed.** The bench's old gate anchors (`#a-one-sided-gate-not-worse`, `#an-absolute-gate-at-most`, `#a-gate-toward-a-gain-better`, `#several-gates-the-convergence-check`, `#the-gate-of-long-metamorphic-runs`) are gone. Their links in `labs/demo/README.md`, `labs/dotio/README.md` and `labs/i4sim/tests/README.md` now point to `#gates` and `#metamorphic-relations`. No other change touches the lab pages.
- **Determinism, generalized.** Demo and Dotio draw from a seeded `std::mt19937` and Evo from Kinetra's `random.h`, so the shared text says "draws from the seed". The math rule ("no `std::hypot`, `math.h` for `sin`…") holds for the logic of every lab.
- **A contradiction resolved.** The old bench page said both "Dotio refuses gates" and "Dotio compares only under gates" (`paths.json`). The new page keeps the second.

**For the next worker**

- **Copies to replace (steps 4 to 7).** The labs' copies of the card intro, touch, theme and determinism paragraphs still stand. Replace each with one sentence and a link to the anchors above, and keep only what is lab-specific: the controls' layout, the theme's accent, which generator the lab uses.
- **The make_cards command** in `labs/README.md#explain-cards` names `<page with the card blocks>`, so it stays true once the cards move to `labs/<lab>/docs/cards.md`.
- **What the lab steps keep.** Each lab page's own adapter table and metamorphic figures stay lab-specific. The bench now holds only the shape and the rules, so the lab steps should link `tools/bench/README.md#the-labs-adapters` and `#metamorphic-relations` instead of re-explaining them.
- **Moved text and `check_copies.py`.** `check_copies.py` treats text that moves into a new file as "removed" and still exits 0.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkediKp2uKj8kxATHp) · [manager](https://claude.ai/code/session_01PNJvEmpY3b6gPCuGTcqPKi)

Effort: 43.8k tokens written (≈ 67 pages) · 12.7M read · $4.55 at 2026-12 prices, 17:37 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkediKp2uKj8kxATHp","role":"worker","written":43751,"read":12704006,"usd":4.54555658,"at":"2026-12-11T17:37:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
