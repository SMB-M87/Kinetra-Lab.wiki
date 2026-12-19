# docs(agents): the writer in Lab (#1068)

*Pull request [SMB-M87/Kinetra-Lab#1069](https://github.com/SMB-M87/Kinetra-Lab/pull/1069), merged 2026-12-19 from `docs/1068-writer`.*

## Problem

Kinetra has a writer since SMB-M87/Kinetra#501: a subagent that brings the explaining pages up to date after a merge, so a worker never reads the documentation guide. Lab uses Kinetra's skills, but the writer as merged assumes Kinetra's layout (a `wiki` branch), and nothing says who writes for a change across both repositories. Step 3 of the plan in SMB-M87/Kinetra#501.

## Decisions

Reused from SMB-M87/Kinetra#501 unchanged: the `writer` skill (D1), every merged worker pull request with the cheap exit `nothing to explain: <why>` (D2), started by the worker at the merge as a background `Agent` with a 20-minute timer and its line posted on the code pull request (D3), one writer per merged step of a manager (D4), the orchestrator archives a worker only after the writer's line (already in Kinetra's `orchestrate`, which Lab runs). What differs for Lab was settled with the manager on 2026-12-19: L1 to L6 as recommended, with two additions (below in L1 and L3).

| Decision | Options | Choice | Why |
| --- | --- | --- | --- |
| L1. Base of Lab's writer pull request | (a) `main`; (b) a Lab docs branch like Kinetra's `wiki` first (SMB-M87/Kinetra#436) | **(a) `main`**; the skill says in one line that the base moves to Lab's docs branch once #1054 adds it | Lab's pages are files on `main` and `wiki-history.yml` already publishes them to Lab's wiki after a merge; a docs branch is its own change with its own publishing |
| L2. Where Lab's difference is written | (a) in Kinetra's `writer` skill and writer prompt, a small Kinetra pull request; (b) only in Lab's agent guide | **(a)**, plus a pointer here from Lab's guide | The writer reads its skill, not Lab's guide: today it would run `git fetch origin wiki` in Lab and stop. The skill is shared, so the base per repository and the two-PR form belong in it |
| L3. Merge of Lab's writer pull request | (a) the skill's own rule by `rules/branches/<base>`: Lab's `main` requires `checks`, so auto-merge; (b) `merge_pr.py` after green, as a docs-only worker pull request | **(a)**, with `merge_pr.py` as the fallback when auto-merge is refused; where the branch rules cannot be read, the writer never merges and returns its pull request for the worker's `merge_pr.py` | A subagent cannot wait for events (SMB-M87/Kinetra#501 D5); generalising `wiki` to `<base>` keeps one rule. Lab's `main` rule has `require_extra_approval_for_unattributed_changes`, so the first run is the proof |
| L4. Pages above Docs | (a) the writer leaves the root `README.md`, `docs/media/`, `labs/i4sim/blueprints/` and `labs/evo/docs/ui-study.md` alone and names them as a follow-up; (b) a row in `tools/verify/impact.md` makes them Docs; (c) the writer may change them and waits for the full gate | **(a)** | Tests read those files, so they are Full or Targeted by `verify_impact.py` for a reason; (b) would hide that, (c) makes a subagent wait on a full CI. Every other writer path is Docs today (checked below), so **no new row** |
| L5. One writer across both repositories | Who starts it and with what | **The worker (or manager) that merged last**, with both pull requests in one prompt: `Run the writer skill for SMB-M87/Kinetra#<k> and SMB-M87/Kinetra-Lab#<l>`; one pull request per repository whose pages change (Kinetra against `wiki`, Lab against `main`); Lab's pointer-only pull request is no change of its own, the writer reads the Kinetra range it records | One reading of the guide and of both diffs, as the issue asks; the Lab pull request merges after its Kinetra one by the submodule rule, so "last" is usually Lab's |
| L6. The pointer | Bump `external/Kinetra` here, or not | **Not here** | The range to Kinetra `main` holds engine code (Full CI), and Kinetra's `lab-pointer` workflow opens the pointer pull request on its own ([docs/agents.md](docs/agents.md)); Lab sessions get the skill with that pointer. Lab's pages link the wiki page `Skill-writer`, which resolves without the pointer |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Lab's guide and kernel link and stay in budget | `python3 external/Kinetra/tools/check_docs.py` (AGENTS.md budget 6144) | Docs |
| No stale copy of a changed wording | `python3 external/Kinetra/tools/check_copies.py --base origin/main` | Docs |
| A writer's paths are Docs in Lab | `verify_impact.py --files` on `launcher/README.md`, `labs/evo/README.md`, `labs/shared/README.md`, `docs/architecture.md`, `.agents/README.md`, `AGENTS.md`, `tools/verify/README.md`, `tools/capture/README.md`: all `Level: Docs`; `README.md` Full, `labs/i4sim/blueprints/README.md` Targeted, `labs/evo/docs/ui-study.md` Full (L4) | Docs |
| Kinetra's skill change | `python3 -B tools/check_docs.py`, `python3 -B -m unittest discover -s tools/tests`, `check_copies.py` in Kinetra; worker skill under its 22016 bytes | Docs |
| One writer across both repositories | The next change across both repositories: one `Writer:` line, a pull request in each repository with a changed page, or one "nothing to explain" | Proof |

## What and why

Closes #1068.

**Lab, this pull request:**
- `.agents/README.md`, *Documentation in Lab*: a *The writer* bullet: where Lab's pages live, the base `main` until #1054, Docs level and the merge, the pages it leaves alone, one writer across both repositories, the cheap exit.
- `AGENTS.md`, the *Docs* rule: one clause that Kinetra's writer updates the pages on `main` after a merge, one writer for a change across both repositories (4372 of 6144 bytes).
- `tools/verify/impact.md`: no row (L4), checked below.

**Kinetra, SMB-M87/Kinetra#503** (merges first): `writer/SKILL.md` gets the base per repository, the two-PR form and the merge by the base's rules; the writer prompt and the worker's *The writer* bullet name "whoever merged last". This pull request links the wiki page `Skill-writer`, not the pointer, so it does not depend on #503's merge to pass its checks.

## Verification

Risk level: Docs (`verify_impact.py`: only `.agents/README.md` and `AGENTS.md`).

- `python3 external/Kinetra/tools/check_docs.py`: all links resolve in 68 Markdown files; the budget holds (no `origin/wiki` in Lab, so the wiki checks are skipped).
- `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places name a removed name.
- `check_comments.py --root . --base origin/main`: clean.
- `verify_impact.py --files` on the writer's paths: as in the test plan; Docs for every path but the four of L4.

## Review notes

### For the next worker

- Lab has no `tools/merge_pr.py`; it is `external/Kinetra/tools/merge_pr.py`.
- Lab's pointer is at a Kinetra commit before SMB-M87/Kinetra#501, so Lab sessions have no `writer` skill until the `lab-pointer` pull request merges; its range holds engine code.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpwHRjP1BfJgTzfse7) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: 30.7k tokens written (≈ 47 pages) · 5.6M read · $2.41 at 2026-12 prices, 01:22 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpwHRjP1BfJgTzfse7","role":"worker","written":30685,"read":5556845,"usd":2.40822638,"model":"opus","at":"2026-12-19T01:22:47Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
