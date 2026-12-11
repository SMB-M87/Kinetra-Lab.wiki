# feat(progress): live progress page on GitHub Pages

*Pull request [SMB-M87/Kinetra-Lab#874](https://github.com/SMB-M87/Kinetra-Lab/pull/874), merged 2026-12-11 from `feat/503-progress-page`.*

## Problem

The user wants to see the project's progress online, close to real time (#503): a static page that GitHub Pages refreshes within minutes after every merge to `main`, at no cost. The first step is a workflow on a push to `main` that builds that page from the last merged pull requests and `docs/media/`, and publishes it. The user switches Pages on in the settings; this pull request does not.

One fact shapes the design: **GitHub Pages holds one site per repository, and every deploy replaces all of it.** Since #483, `release.yml` published the web build of the launcher at the root of `smb-m87.github.io/Kinetra-Lab/` on every version tag. A progress workflow that deployed only its page would take the game offline on the next merge, and the next tag would take the page offline. So one workflow now publishes the whole site: the game at the root, the progress page at `/progress/`.

```mermaid
flowchart LR
    Push["push to main"] --> Site["site.yml"]
    Tag["tag v* or Release's input tag<br/>(release.yml: web, web-asset)"] -->|calls| Site
    Site --> Page["build_page.py from main:<br/>merges + clips"] --> Dir["site/progress/"]
    Site --> Game["newest release's<br/>Kinetra-Lab-web.zip"] --> Root["site/ (game)"]
    Dir --> Deploy["deploy-pages<br/>(concurrency: pages)"]
    Root --> Deploy
```

*Takeaway:* one workflow assembles and deploys the whole site, on a push to `main` and from a version's release; the game comes from the newest release, so a merge never rebuilds it.

## Decisions

Decided with the user on 2026-12-11 (a form, all six as advised):

| Decision | Choice | Why |
| --- | --- | --- |
| One page for both repositories | One page in Lab; Kinetra's merges are read from the range of `external/Kinetra` that Lab's pointer moved over since the last version, each card marked *Kinetra* | Exactly the engine changes that reached Lab; Lab's pointer-only pull requests are left out, since their Kinetra pull requests stand there |
| Where the page lives | `smb-m87.github.io/Kinetra-Lab/progress/`, the game stays at the root, a link both ways | The game's link is already in README and the releases |
| How far back | Everything merged since the last version tag, and under it one line per earlier version (release link, date, number of pull requests) | |
| What is in progress | Not in this step: open pull requests and the `now` and `next` issues come with the milestone's progress in a later step | |
| Look and feel | One column, system fonts, light and dark by the browser, the launcher's slate blue `#264c66` as the only accent, a card per pull request, the clips as a GIF grid above the list, no scripts | |
| The game as a release asset | `release.yml` attaches the packaged web site as `Kinetra-Lab-web.zip` to every version (job `web-asset`); the user publishes `v0.2.2` again once after the merge (see below) | A push does not rebuild Emscripten (45 minutes); the Pages artifact of a release run expired after 14 days, a release asset does not |

Made in this pull request:

| Decision | Choice | Why |
| --- | --- | --- |
| Who deploys | Only the new `site.yml` (`push` to `main`, `workflow_dispatch`, `workflow_call`); `release.yml`'s `pages-switch` and `pages` jobs are replaced by `web-asset` and a `site` job that calls it | One place assembles the site, so neither trigger drops the other's part |
| Picking the game and deploying | One job, `site`, in the concurrency group `pages` (review round 1) | A push run that picked the previous version's game cannot deploy after the version's own run |
| Without a release that has the zip | `site.yml` builds the site and keeps it as an artifact, deploys nothing, writes a notice | A deploy without the game would take the published game offline |
| Before the user's switch | The same check `pages-switch` made, in a job of its own: Pages off → notice, nothing built, run green | As for the web page (SMB-M87/Kinetra#226); no run before the switch makes the `github-pages` environment |
| The page is built from `main` | Also when a version's run calls `site.yml` (`ref: main`) | So it always lists what merged since the newest version |
| The generator | `tools/progress/build_page.py`, standard library only, reads git for the merges, clips and versions and `gh api` for each pull request's title and description | No third-party library and no JavaScript build |
| Text per card | Title, merge date, and two or three sentences (at most about 420 characters) of *What and why*, else *Summary*, else the first paragraphs, without Markdown, comments or tables; a line of only references (`Closes #5`) is dropped, a `Part of #503: <prose>` line keeps its prose; identifiers keep their underscores | The issue's proposal; older pull requests use the old template |
| Clips | The 12 GIFs of Lab's and Kinetra's `docs/media/` changed last, newest first, those changed since the version marked *new*, copied into `progress/clips/` (about 9 MB now, loaded lazily) | Never empty, even right after a version |
| An unreadable pull request | Its card keeps its number and link; the run warns | One failed API call should not stop the page |
| The link from the game | `tools/release/web/head.html` adds *What is new* in the launcher's top-right corner (free in `docs/media/launcher.png`) until the first key, click or touch elsewhere; not when the query opens a lab (`?arg=`); by the page's full address | The labs use their corners for HUD and touch sticks; a downloaded zip has no `/progress/`; it shows from the next version's web build on |
| Tests | `tools/progress/tests/` as the CTest case `kinetra_progress_page`, with a row in the impact table | As the other Python tools (`coverage`, `math_check`) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A merged pull request becomes a card with title, two or three sentences, link and date | `test_build_writes_an_escaped_page_with_its_clips` | Targeted |
| Descriptions: *What and why*, the old *Summary*, none, template only, lists, code, long text | `Summary` tests | Targeted |
| Only merges since the version, Lab and Kinetra over the pointer's range, newest first; pointer pull requests left out | `test_merges_since_the_version_in_both_repositories_newest_first`, `test_pointer_pull_requests_are_left_out` (temporary Lab with a Kinetra submodule) | Targeted |
| Clips newest first across both repositories, *new* since the version, copied without name clashes | `test_clips_newest_first_with_what_is_new` | Targeted |
| Titles are escaped; no script on the page | `test_build_writes_an_escaped_page_with_its_clips` | Targeted |
| No version yet; an unreadable pull request | `test_without_a_version`, `test_an_unreadable_pull_request_keeps_its_card` | Targeted |
| The page on the real history | `build_page.py` on this checkout (unshallowed): 27 cards since `v0.2.2`, four earlier versions, 12 clips; light, dark and a 390 px phone width without horizontal scroll, in Chromium | Targeted |
| `site.yml` picks the newest release with the zip | Its `jq` query run against the real releases: none today (so no deploy), `v0.2.2` when asked for the Windows zip instead | Targeted |
| The workflows themselves | YAML parses; they run only on `main` and from a tag, so the first real run is after the merge (see below) | Docs |

## What and why

Part of #503: the issue's first step. A new workflow, `site.yml`, publishes the progress page at `/progress/` on every push to `main`, next to the game at the root, and `release.yml` now hands each version's game to it as `Kinetra-Lab-web.zip` on the release instead of deploying it alone. The milestone's progress, the videos and the in-progress list are later steps.

**What the user does after the merge, once:**

1. *Settings* → *Pages* → *Build and deployment* → *Source*: **GitHub Actions**, if it is not on yet; and in *Settings* → *Environments* → `github-pages`, the deployment rule for the tags `v*` if that environment allows only selected branches ([the web page](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/release/README.md#the-web-page)).
2. *Actions* → *Release* → *Run workflow* from `main`, input **tag** `v0.2.2`. It rebuilds that version's web page, attaches `Kinetra-Lab-web.zip` to the `v0.2.2` release and calls `site.yml`, which publishes the game at the root and the page at `/progress/`.

Until step 2, each push to `main` builds the page as an artifact and deploys nothing, with the notice *No game to publish*, so the published game stays.

## Release video

- **Title card** Watch it grow: the progress page.
- **Plain narration** Every change we merge shows up here within minutes: what changed, why, and the newest clips, for the engine and the labs together.
- **Programmer narration** One workflow publishes the whole Pages site on each merge: the newest version's game from its release, and a static page built from git history and each pull request's *What and why*.
- What to film: `smb-m87.github.io/Kinetra-Lab/progress/` scrolled from the clip grid to the cards, in dark mode, then *Play in your browser* opening the game. No seed.

## Verification

- `python3 -B -m unittest discover -s tools/progress/tests`: 17 tests OK, among them real descriptions' shapes (#872, this one); `summary()` checked by hand on #860, #870, #872 and #874 as merged or posted.
- `cmake --preset dev`, `ctest --preset dev -R '(^kinetra_progress_page$)|(^kinetra_verify_impact$)'`: 2 of 2 passed.
- `check_docs.py`: all links resolve; `check_copies.py --base origin/main` and `check_math.py --base origin/main`: nothing new.
- No C++ changed, so no clang-format or clang-tidy. `verify_impact.py` says Full, because the root `CMakeLists.txt` changed: CI's checks complete it.
- Not run: `actionlint` (installing it was refused here), the workflows themselves (they run only on `main` and tags), and the web build with the new `head.html` (CI's `web` job builds and smoke-tests it).

## Review notes

- Look first at `release.yml`'s new `web-asset` and `site` jobs and at `site.yml`'s `site` job (its *Publish the site* step and its `if`): the risk is a deploy that drops the game, or a run on a tag that is refused by the `github-pages` environment's rules.
- `site.yml` reads Kinetra's pull requests with `GITHUB_TOKEN`; Kinetra is public, so that works from Lab's workflow. From a cloud session the proxy refuses Kinetra's API, which is how the unreadable-pull-request path got its test.
- Review round 1 (all five points and the three nits fixed in a6bb59b4 and 5c6ea959): reference lines, underscores, time order, the badge on `?arg=` links, the game-pick race; nits: `core.quotePath=false` and `splitlines()` for clip names, `--out` keeps files it did not write, absolute link.
- For the next worker: test a tool that reads pull request descriptions on a few real ones, not only fixtures (the reviewer's proposed check).
- For the next worker: Pages holds one site and only `site.yml` deploys it; a later step (milestone, videos, in-progress list) changes `build_page.py` only, and needs the API's issues and milestones read with the same token. The local page needs the whole history (`git fetch --unshallow --tags`): a shallow clone shows one version with hundreds of pull requests.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpgerfVAxUaGxcEnZL) · [orchestrator](https://claude.ai/code/session_01PNJvEnwGdFbgM7yYvZGGaV)

Effort: 79.1k tokens written (≈ 122 pages) · 18.1M read · $6.55 at 2026-12 prices, 22:07 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpgerfVAxUaGxcEnZL","role":"worker","written":79144,"read":18065941,"usd":6.55349576,"at":"2026-12-11T22:07:29Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
