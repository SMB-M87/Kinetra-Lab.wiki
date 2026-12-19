# docs: Lab's explaining pages move to the wiki branch

*Pull request [SMB-M87/Kinetra-Lab#1078](https://github.com/SMB-M87/Kinetra-Lab/pull/1078), merged 2026-12-19 from `docs/1054-lab-wiki-branch`.*

## What and why

Part of #1054, step 3 of its [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/1054#issuecomment-7865522416): Lab's explaining pages leave `main` for an orphan `wiki` branch, as Kinetra's did in SMB-M87/Kinetra#473. The `external/Kinetra` pointer moves to Kinetra's `main` with SMB-M87/Kinetra#530 and SMB-M87/Kinetra#533, CI checks links with `--other-pages`, and Wiki history also publishes from `wiki`. The manager pushes the `wiki` branch from the newest `main` right before this merges.

## Decisions
- `external/Kinetra` records Kinetra `main` c865349a (steps 1 and 2; also brings Kinetra's touch-controls change in `runtime/ui`). Every Lab call of `check_docs.py --wiki` passes Lab's checkout as the root.
- The 49 pages `wiki_publish.py` moves for Lab leave `main` (choice 3); `CONTRIBUTING.md` stays as a three-line pointer, as in Kinetra. The 16 pages that stay link them as `https://github.com/SMB-M87/Kinetra-Lab/wiki/<Page>` (anchors kept); `AGENTS.md` sends Lab's pages to the `wiki` branch and the writer there.
- Lab's `wiki` branch (orphan, one commit): `export` of `main`, the 8 history logs of Lab's wiki in `history/` with a History sidebar section (choice 5; `Review-lessons` stays wiki-only), and `.docs-baseline` with today's 16 diagram and table failures (choice 6, `Evo-findings: mermaid-parse` among them). The 9 links into Kinetra's wiki that export wrote to Kinetra's main-only pages (`Skill-*-steps`, `Skill-pr-review-checklist`, `Project-overview`, `LICENSE`) are blob/main URLs on the branch.
- CI's link check (both the build-free job and `linux (build)`) fetches Lab's `wiki` (a warning when origin has none) and Kinetra's `wiki` through the submodule, and passes `--other-pages`. `wiki-history.yml` also runs on a green *Docs check* of a push to `wiki`, checking out `main` (as Kinetra's, choice 2).
- Code that linked or read a moved page now links the wiki: the Windows watch's issue text (`wiki/Windows#continuous-integration`; its heading test reads `Windows.md` from `origin/wiki`), the experiment page and the `bench-data` README.

## Verification
- `Risk level: Full (python3 tools/verify/verify_impact.py: Level: Full, rows of more than one area: ci, capture, kinetra, evo, i4sim, bench, ci-watch, verify, runtime, public headers)`
- `cmake --preset dev`; `cmake --build --preset dev --target <the 16 targets verify_impact.py names>` plus `kinetra_i4sim_explain_tests kinetra_i4sim_control_tests kinetra_evo_explain_tests`: built. `ctest --preset dev -LE 'soak|slow' -R '<verify_impact.py regex>' -j4`: 963 of 987 passed; the 21 `kinetra_i4sim_pressure` cases failed only because a local `CCACHE_BASEDIR` turned the fixture macro into a relative path (run from `build-dev`, `./kinetra_i4sim_pressure_tests`: 21 of 21 passed); the 3 `*_NOT_BUILT` were then built and run: all passed.
- Kinetra submodule (the pointer brings Kinetra's touch-controls C++): `(cd external/Kinetra && cmake --preset dev && cmake --build --preset dev --target kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_sound_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests && ctest --preset dev -R '^kinetra_(launcher|presentation|settings_view|sound|ui_explain|ui_touch_controls|ui_widgets):' -j4)`: 363 of 363 passed. The graphics preset (optional) not run.
- `python3 -B -m unittest discover -s tools/<area>/tests` for every Lab tool area: OK (capture 2 skipped, verify 1 skipped); `kinetra_ci_windows_watch` and `kinetra_verify_impact` in ctest: passed. `python3 -B -m unittest discover -s tools/tests` in the submodule: OK.
- `python3 external/Kinetra/tools/check_docs.py .`: all links resolve in 19 Markdown files; with `origin/wiki` (fetched from /home/user/lab-wiki-branch) and `--other-pages <Kinetra origin/wiki>`: same; the CI step's script run locally: exit 0.
- `python3 -B external/Kinetra/tools/check_docs.py --wiki /home/user/lab-wiki-branch --other-pages <Kinetra origin/wiki> .`: all links resolve in 59 wiki pages (25 before: 9 links fixed, 16 baselined).
- `python3 -B external/Kinetra/tools/check_docs.py --pages /home/user/lab-wiki-branch --other-pages <Kinetra origin/wiki> .`: all links resolve in 19 files.
- Wiki-history dry run, no page lost: `wiki_publish.py publish --repo SMB-M87/Kinetra-Lab --wiki <copy of Lab wiki abf7bdb> --other SMB-M87/Kinetra --docs /home/user/lab-wiki-branch --root . --dry-run`: 74 pages written and 0 removed of 111 published.
- `make_cards.py --check` for the four labs: cards.h matches (81, 111, 111, 156 cards); `check_comments.py --root . --base origin/main`: exit 0; `check_math.py --base origin/main`: nothing new; no `*.h`/`*.cpp` changed (no clang-format or tidy).
- `check_copies.py --base origin/main`: 409 places name 3179 removed names, all names of pages that moved to the branch (no rename); expected for this move.
- Decision 1, grep of Kinetra `origin/main` and `origin/wiki` for `Kinetra-Lab/(blob|tree)/main/<a page that leaves>`: 4 on main (`.agents/skills/pr-review/checklist.md:101`, `.agents/skills/verify/SKILL.md:20` → Agent-guide; `README.md:96` → External; `tools/verify/impact.md:3` → Tools-verify) and 5 on wiki (`way-of-working/Work-releases.md` x3 → Releases; `way-of-working/Work.md` x2 → Agents, Releases). Fixed on Kinetra branches `docs/1054-lab-links` (5b71276e, off origin/main) and `docs/1054-lab-links-wiki` (6b9ee058, off origin/wiki), pushed, no pull requests; both clean with `check_docs.py` (main: 26 files; wiki: 63 pages). With `--other-pages /home/user/lab-wiki-branch` they report 2 links to Lab's `Media` (Engine-media:41, Work-agent-guide:96): a false alarm, `Media` stays on Lab's main and is published from there.

## Review notes

### For the next worker
- Push order: Kinetra `docs/1054-lab-links` and `docs/1054-lab-links-wiki` pull requests may merge any time (they link wiki pages that exist on the live wiki now). Lab's `wiki` branch must be on origin before this pull request merges, else Wiki history publishes `main` alone and removes the 49 pages from the live wiki.
- Right before the merge: `git -C /home/user/wt-1054-3 fetch -q origin main && git -C /home/user/wt-1054-3 diff --stat 7f7474d origin/main -- '*.md'`. If a page that moves changed, run `bash /home/user/lab-wiki-tools/rebuild.sh`, copy its output over the branch (`rsync -a --delete --exclude .git <out>/ /home/user/lab-wiki-branch/`), `git -C /home/user/lab-wiki-branch commit -qa --amend --no-edit`, merge origin/main into the Lab branch, and run `python3 -I /home/user/lab-wiki-tools/rewrite_main.py /home/user/wt-1054-3` again (it rewrites the staying pages' links and `git rm`s the pages that move; CONTRIBUTING.md is left as it is).
- Push command (the manager, from /home/user/lab-wiki-branch): `git -C /home/user/lab-wiki-branch -c push.negotiate=true push origin wiki:refs/heads/wiki`
- The first *Docs check* run on `wiki` fails until this merges (Lab main's old pointer has no `--other-pages`); re-run its jobs after the merge, then Wiki history follows. Then the ruleset (comment below).
- After the merge: check that no page commit landed on Lab main in between (decision 2) and carry it to `wiki` as a pull request.
- #1074 and #1073 change `labs/evo/README.md` and `labs/dotio/README.md` (moved) and their `cards.md` (staying; link lines rewritten here: a conflict to resolve).
- Step 4 (themes) renames pages: the Kinetra links fixed here (Agent-guide, External, Tools-verify, Releases, Agents) and `tools/ci/tests/test_windows_watch.py` (finds `Windows.md` anywhere outside `moved/`) follow; the `Windows` URL in `windows_watch.py` then lands on a stub.
- Follow-ups for issues: `OtherWiki` should know the other repository's main pages and `wiki_publish` should keep blob URLs for the other's staying files; the v0.2.0 shorts' quote check reads moved pages from main.

Check: Full, tester and reviewer sessions follow.

Sessions: [manager](https://claude.ai/code/session_01PNJvEmPxRycsePo9wkkfMs) · [orchestrator](https://claude.ai/code/session_01PNJvEow41bq5n3Wrq5J7Wv)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
