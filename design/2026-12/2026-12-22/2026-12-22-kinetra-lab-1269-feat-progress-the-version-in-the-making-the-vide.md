# feat(progress): the version in the making, the videos and the changes by day

*Pull request [SMB-M87/Kinetra-Lab#1269](https://github.com/SMB-M87/Kinetra-Lab/pull/1269), merged 2026-12-22 from `feat/503-version-in-the-making`.*

## Problem

#874 already published the progress page's first step, and #879 the coverage report; since Pages was switched on, both go online after every merge. What #503 still asked for was missing: how far the next version is, what comes after it, what is being worked on, and the videos. The list of merges has also grown to 222 cards since v0.2.3, one long wall.

## Decisions

The page was sketched three ways with real data. The worker chose A and built it, for the user's review afterwards:

| A, one column (chosen) | B, two columns | C, a road of versions |
| --- | --- | --- |
| ![A](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/6ccf93daf1701505101174eafeb707a083579c7c/docs/sketches/503/a-one-column.png) | ![B](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/6ccf93daf1701505101174eafeb707a083579c7c/docs/sketches/503/b-two-columns.png) | ![C](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/6ccf93daf1701505101174eafeb707a083579c7c/docs/sketches/503/c-version-road.png) |
| Keeps the look the user chose for #874 and reads the same on a phone; the version comes first | More on a wide screen, but on a phone the side column pushes the merges far down | Tells the history well, but buries the videos and clips inside versions, and most versions have neither |

As built:

| Light | Dark | Phone |
| --- | --- | --- |
| ![light](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/6ccf93daf1701505101174eafeb707a083579c7c/docs/sketches/503/built-light.png) | ![dark](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/6ccf93daf1701505101174eafeb707a083579c7c/docs/sketches/503/built-dark.png) | ![phone](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/6ccf93daf1701505101174eafeb707a083579c7c/docs/sketches/503/built-phone.png) |

| Decision | Choice | Why |
| --- | --- | --- |
| The version in the making | The lowest open milestone above the last tag: the first sentence of its description, a bar and *n of m issues done*, counted over the milestones of that name in both repositories | The milestone is where the plan lives; nothing is kept by hand |
| After it | One line per later open milestone: its version and first sentence | Same source |
| What is in progress | Open issues labelled `now` in both repositories, without parents that have sub-issues and without the sprint log. No open pull requests | A parent repeats its steps, and an open pull request becomes a card within hours |
| How far back | Unchanged: everything since the last version tag, then one line per earlier version | The user's choice for #874 |
| 222 merges | Grouped by UTC day, only the newest day open (`<details>`, no script); the top line links to the list | The page stays short, and nothing is left out |
| The videos | Read from the README's row of videos (a `docs/media/` picture that links to `youtu.be`), newest first, the pictures copied to `progress/videos/` | One place to add a video; the page asks YouTube for nothing |
| GitHub does not answer | The run warns; a repository that cannot be read is left out of the counts, and without any data the block is left out | As for an unreadable pull request |
| `site.yml` | Unchanged | The root, `/coverage/` and `/bench/` keep their paths; the generator writes only inside `/progress/` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Next version, both repositories counted, later versions in number order, old and unversioned milestones left out | `test_the_next_version_counts_both_repositories_and_later_ones_follow_in_order` | Targeted |
| Work in progress without parents, pull requests and the sprint log | `test_work_in_progress_leaves_out_parents_pull_requests_and_the_sprint_log` | Targeted |
| GitHub unreadable; text escaped | `test_an_unreadable_plan_leaves_the_block_out`, `test_the_block_is_escaped_and_shows_the_share_done` | Targeted |
| Videos from the README, and this README still has them | `test_the_readmes_videos_newest_first_with_their_pictures`, `test_this_repositorys_readme_has_its_videos` | Targeted |
| Merges by UTC day, newest open | `test_changes_are_grouped_by_utc_day_with_only_the_newest_open` | Targeted |
| The page on the real history | `build_page.py` on this repository; light, dark and 390 px in Chromium, no horizontal scroll | Targeted |
| The deployed paths | The file list in the first Site run after the merge | After the merge |

## What and why

Closes #503

The [progress page](https://smb-m87.github.io/Kinetra-Lab/progress/) now opens with the version in the making: what it is about, how many of its issues are done, what is being worked on now and which version comes after it. Under it stand the videos and the newest clips. The merged changes are grouped by day, so the page no longer is one wall of 222 cards.

## Release video

- **Title card** Watch the next version grow.
- **Plain narration** This page tells you how far the next version is and what we are building today.
- **Programmer narration** A static page without scripts, rebuilt after every merge from milestones, issues, pull requests and git history.
- What to film: the top of the progress page, then one day of changes opening.

## Verification

Risk level: Targeted (`verify_impact.py`)

- `python3 -B -m unittest discover -s tools/progress/tests`, `-s tools/bench/history/tests` and `-s tools/ci/tests`: pass; the check added 7 tests, 42 in the progress suite. The first two are what the CTest cases `kinetra_progress_page` and `kinetra_bench_history` run; CTest itself did not run locally.
- `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `check_math.py --base origin/main`, `check_logic_io.py --base origin/main`: pass.
- Not verified here: Kinetra's milestones and issues, because this session cannot read Kinetra's API (the screenshots count Lab alone), and the live site, whose host is blocked from here. The Site run after the merge shows both.

## Review notes

- Found on the way, not changed: when the first CI run of a merge is red and a rerun turns it green, `pages_gate.py` skips the rerun, so the site's root keeps the older web build until the next merge. It happened on 2026-12-21: CI run 50922048224 went green on its second attempt at 23:40, and the root stayed at 2f3df14d.

- Check: Targeted, 124k tokens (Agent total), 1 finding (a nit).

### For the next worker

- A run of the generator takes about 80 seconds: one API call per merged pull request.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkf1mvAFPnvRFHNEQM) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 55.7k tokens written (≈ 86 pages) · 16.8M read · $6.48 at 2026-12 prices, 00:51 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkf1mvAFPnvRFHNEQM","role":"manager","written":55705,"read":16777852,"usd":6.48,"model":"opus","at":"2026-12-22T00:51:10Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
