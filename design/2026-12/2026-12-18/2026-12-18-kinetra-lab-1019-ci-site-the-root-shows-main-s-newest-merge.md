# ci(site): the root shows main's newest merge

*Pull request [SMB-M87/Kinetra-Lab#1019](https://github.com/SMB-M87/Kinetra-Lab/pull/1019), merged 2026-12-18 from `ci/1013-main-page`.*

## What and why

Closes #1013

The site's root showed the newest version, which on 2026-12-18 is v0.2.3 while much has merged since. Now the root, [smb-m87.github.io/Kinetra-Lab](https://smb-m87.github.io/Kinetra-Lab/), shows the web build of CI's newest green run of a push to `main`, so the user judges new work in a browser on the day it merges. This started as a second page under `main/`; during its review the user changed the scope (see *Decisions*), so `main/` is gone and the root is `main`.

- `site.yml`, step *Unpack main's newest web build*: the `kinetra-lab-web` artifact of the newest green CI run of a push to `main` in this repository that still has one, unzipped into `site/` as data. It replaces the step that took the newest release's `Kinetra-Lab-web.zip`. A build that fails to download or stamp is cleared and an older run tried; without any usable build, the newest release's zip stands in, so the site never freezes; without that either, the run deploys nothing and the published site stays. Since #1016 `after-ci.yml` is the one path that publishes after a merge, so the root rides that publication; `release.yml` still calls `site.yml`, so the progress page counts from a new tag.
- `tools/progress/main_page.py`: checks the run's commit and time and writes them into the root's title (*Kinetra-Lab main 0123456*) and a badge (*main at 0123456, built … UTC · versions*).
- `tools/release/web/sw.js`: answers only the page's own files, network first with `no-cache`, the cache only offline, so a reload after a publication shows the new build; the rest of the site passes untouched.
- Docs: `tools/progress/README.md` (section *The root shows main*, the publishing diagram, the first deploy) and `tools/release/README.md` (*The web page*) say the root is `main`'s newest merge and a version keeps its page as a zip on its release; `release.yml` and `site.yml` comments likewise.
- The `orchestrate` skill's request for judgement: SMB-M87/Kinetra#457 named `…/main/`, SMB-M87/Kinetra#459 changed it to the root; both merged before this pull request.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What the root shows | `main`'s newest green web build; the newest version's page is no longer published | The user on 2026-12-18, during the review: "Als de main github page er is heb ik geen behoeften meer aan de pre release page want die is dan nutteloos denk ik; kunnen we dan gewoon van https://smb-m87.github.io/Kinetra-Lab/ de main maken?" A version keeps its page as `Kinetra-Lab-web.zip` on its release. |
| `main/` | Dropped, no redirect | Nothing was published there yet, so no link to keep. |
| No older build after a publication | `sw.js` network first with `no-cache`, cache fallback offline; it answers only the page's own files, so redirects and `Range` requests of the rest of the site pass untouched | Cache first served the old `index.html` until the next version; `no-cache` also revalidates the browser's ten-minute HTTP cache. Each build's worker names its cache after the commit, so the old cache is dropped. |
| Which run | Newest run with conclusion `success` that has an unexpired `kinetra-lab-web` | A docs-only push builds no web page, so the root keeps the newest merge that changed the game. |
| Time on the page | The run's `updated_at` (when it ended) | The time its build was finished, in GitHub's UTC form, checked before use. |
| No usable build | Clear it and try an older run; without any, the newest release's `Kinetra-Lab-web.zip`, unstamped, with a warning | A build expires after 14 days and a docs-only merge builds none; the release zip never expires, so the progress page, coverage and bench keep being published. |

The earlier review points on `main/` (the root link's reach, `localStorage` shared between `main/` and the root, #1023) no longer apply: there is one page. #1023 can close as not needed.

## Verification

- `python3 -B -m unittest discover -s tools/progress/tests`: OK (10 tests in `test_main_page.py`, the tester's contract tests moved to the root).
- `ctest --preset dev -R '^kinetra_(progress_page|bench_history)$'` (from `verify_impact.py`): 2/2 passed; `tools/ci/tests` (with the 10 tests of one publication per merge): OK.
- `actionlint` on all workflows: clean.
- The service worker in headless Chromium, on a local server: build A loads and the worker controls the page; after publishing build B, a plain reload shows B (title and script); offline, the reload shows B from the cache.
- The game step's script run with a fake `gh`: a newest build that fails to stamp is cleared and the older one published; with no runs, the release zip stands in with the warning.
- The service worker again in Chromium: a slash-less `/progress` follows the server's redirect to `/progress/` (200).
- `check_docs.py`: OK; `check_copies.py --base origin/main` names only generic names (`/progress/`, `v*`) still used correctly. No C++ changed.
- The proof is the Site run on `main` after the merge.

## Review notes

### For the next worker

- The web smoke test (`web_smoke.mjs --site`) checks the worker and an offline reload; CI's `web` job runs it on this `sw.js`.
- With the root following `main`, a merge that breaks the web page is live for everyone about 20 minutes later; only a green CI run is published.
- `release-review` and a newcomer following the root `README.md` now play `main`, not the version under review; a version's page is its release's `Kinetra-Lab-web.zip`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmTZynbdUVUi7VEjyZ) · [tester](https://claude.ai/code/session_01PNJvEkwWhswoNEdoqpGA4w) · [orchestrator](https://claude.ai/code/session_01PNJvEojP37MZK4wuksDkZP)

Effort: 80.2k tokens written (≈ 123 pages) · 34.4M read · $10.24 at 2026-12 prices, 14:35 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmTZynbdUVUi7VEjyZ","role":"worker","written":80212,"read":34410087,"usd":10.23720758,"model":"opus","at":"2026-12-18T14:35:12Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
