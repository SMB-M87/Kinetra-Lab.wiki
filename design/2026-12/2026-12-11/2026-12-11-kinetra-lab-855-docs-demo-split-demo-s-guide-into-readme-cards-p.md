# docs(demo): split Demo's guide into README, cards page, test guide and measurement history

*Pull request [SMB-M87/Kinetra-Lab#855](https://github.com/SMB-M87/Kinetra-Lab/pull/855), merged 2026-12-11 from `docs/842-demo`.*

## What and why

Part of #842: step 4 of the plan in #848, Demo. Demo's guide went from 1,141 lines to about 330, and follows the module outline:

- **`labs/demo/README.md`** now runs in this order: purpose ("Demo owns" / "Kinetra gives"), concepts first, scenarios, controls and On screen. Controls holds the inputs, Demo's own bindings, and links to the shared settings and debug-menu rows. On screen holds the tour, the hints and memory, with a flowchart. Then come structure (with a folder table) and how it works: a frame, streaming and a tick each with a flowchart, the agent lifecycle as a state diagram, showcases (moved from Scenarios), and passing and the rules in seconds. Invariants and contracts link the Lab's [theme](labs/README.md#its-look-is-its-theme) and [determinism](labs/README.md#determinism) rules. "Changing this module" is now numbered steps. Open points are one list.
- **`labs/demo/docs/cards.md`** (new) holds the 77 card blocks, moved unchanged, together with the debug menu's rows, tuning and SYSTEMS text. CI's "Explain cards are current" step reads it.
- **`labs/demo/tests/README.md`** (new) holds the suites, the metamorphic relations and the experiments. Each experiment keeps what it checks, its gates, and its **latest result** in one paragraph. It links the harness for what is shared ([adapters](tools/bench/README.md#the-labs-adapters), [metamorphic relations](tools/bench/README.md#metamorphic-relations)).
- **`docs/wiki/Demo-measurement-history.md`** (new, wiki outbox) holds the dated measurement logs: convergence, paths, flow fields, formation slots, the comparison, the guarantee and tuning.
- **Updated links:** `tools/bench/README.md`, `.agents/README.md` and the root README now point to the test guide. `docs/releases/newcomer-test.md` names the `labs/<lab>/docs/cards.md` pages as a source for its answers.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| `cards.h` | Regenerated in its own commit (65da46c). The orchestrator chose option (a) | `make_cards.py` writes each card's page into the header as its `source`, so moving the blocks changes all 77 source strings. The plan assumed it would stay byte-identical. Ids, titles and text are unchanged |

## Verification

The proof that `cards.h` differs only in its source strings:

```sh
$ diff <(git show origin/main:labs/demo/src/cards.h | sed 's#labs/demo/README.md\##labs/demo/docs/cards.md\##') labs/demo/src/cards.h && echo "identical after normalizing"
identical after normalizing
```

- `make_cards.py --check` passes for all four labs (Demo 77 cards from `labs/demo/docs/cards.md`; i4sim, Dotio and Evo unchanged).
- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: exits 0. It lists the moved text as "removed", as the plan expects.
- `clang-format --dry-run --Werror labs/demo/src/cards.h` passes.
- Merged `origin/main` before the push. CI builds the header change.

## Review notes

- **Who reads a card's `source`:** nothing in Lab or Kinetra shows it to the player or tests it. `kinetra::ExplainCard::source` is only stored; the Lab tests in `labs/shared/tests/guide_tests.cpp` and `guide_graphics_tests.cpp` set it to `{}`, and no `.cpp` reads it. Kinetra's `explain.h` comment still gives `labs/demo/README.md#layers` as an example of a source. That text lives in the Kinetra submodule, so it is not changed here.
- No page linked the old card-section anchors (`#the-objects`, `#layers`, `#the-debug-menu`, …) apart from `cards.h`.
- **Reviewer's narrow task:** check that the card blocks moved unchanged, that `cards.h` differs only in its source strings, and that nothing that reads a card's source points at the old place.

**For the next worker** (steps 5 to 7 follow this pattern):

- **The `cards.h` source strings.** Moving card blocks changes `cards.h`: every `source` string becomes `labs/<lab>/docs/cards.md#<heading>`. That makes the pull request a code PR. Regenerate in a separate commit and show the normalized diff above in Verification.
- **Where things moved:**
  - The card blocks go to `labs/<lab>/docs/cards.md`, with the lab's debug-menu table, tuning and SYSTEMS text under "The debug menu". Heading levels go up by one (`###` to `##`), which keeps the anchors.
  - The tests, metamorphic relations and experiments go to `labs/<lab>/tests/README.md`, with one latest result per experiment.
  - The dated logs go to `docs/wiki/<Lab>-measurement-history.md`.
- **Inbound links.** Grep for `<lab>/README.md#` and redirect the moved anchors. They mostly sit in `tools/bench/README.md`, `.agents/README.md` and the root README.
- **Links in moved text** need their depth fixed: `../` becomes `../../` in `tests/`. A plain `../shared/` link is easy to miss; `check_docs.py` catches it.

Sessions: [worker](https://claude.ai/code/session_01PNJvEonPrqswBKH9ScQ1sf) · [manager](https://claude.ai/code/session_01PNJvEmpY3b6gPCuGTcqPKi)

Effort: 46.5k tokens written (≈ 71 pages) · 13.3M read · $4.69 at 2026-12 prices, 17:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEonPrqswBKH9ScQ1sf","role":"worker","written":46456,"read":13271352,"usd":4.69451902,"at":"2026-12-11T17:59:20Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
