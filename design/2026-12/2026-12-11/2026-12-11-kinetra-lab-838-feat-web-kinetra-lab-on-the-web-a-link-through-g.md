# feat(web): Kinetra-Lab on the web, a link through GitHub Pages

*Pull request [SMB-M87/Kinetra-Lab#838](https://github.com/SMB-M87/Kinetra-Lab/pull/838), merged 2026-12-11 from `feat/483-web-link`.*

## Problem

The user wants to show Kinetra-Lab on their own phone and on friends' phones, ready-made like the Windows zip, without hosting a server. Kinetra's web build (SMB-M87/Kinetra#218, merged in SMB-M87/Kinetra#354 at 943cd24) gives the `web` preset, `kinetra_web_executable()`, a page shell with one canvas and the AudioContext resume. Lab still needs: a web build of its launcher, the i4sim blueprints inside that build (today a folder beside the executable), Evo's school without a thread (a page without pthreads cannot start one), a CI job that builds and tests the page in a browser, a publish step in the release workflow, the "Add to home screen" files (decided 2026-12-05), and the link in the README.

The Kinetra pointer moves to 943cd24 in #837; this branch merges `origin/main` in once that lands.

### Plan

One pull request, in small commits, each pushed and read in CI (Emscripten may only build there):

1. **i4sim blueprints on the web** (57728a0): under Emscripten `kinetra_i4sim_bundle_blueprints()` embeds `labs/i4sim/blueprints` at `/i4sim-blueprints` in the page's in-memory file system, and `default_blueprint_directory()` returns that path. 76 KB.
2. **The `web` preset** in `CMakePresets.json`: like Kinetra's (Emscripten toolchain from `$EMSDK`, Release, `-fexceptions`, memory growth, 5 MB stack), runtime on, `BUILD_TESTING` off, Lab warnings as errors. `launcher/CMakeLists.txt` calls `kinetra_web_executable(kinetra)`. Only `kinetra` (the launcher) is built for the web; it starts every lab with `?arg=--variant&arg=dotio`.
3. **Evo's school on the web**: `SchoolRun` takes an `evo::school::Start` (`thread`, or `on_wait`: the job runs inside the first `wait()`), defaulting to `on_wait` with Emscripten without pthreads, as Kinetra's experiment runner does since #354 (decision 2 below). `SchoolWait` draws *PREPARING EVO* ("The page holds for a few seconds.") for two frames before the run starts, so the page shows it while it holds. Building for wasm32 also found two 64-to-32-bit index conversions (i4sim's traffic, Evo's stored brain layout), fixed with explicit, checked casts.
4. **CI `web` job** in `ci.yml`, beside `linux`, under the same `changes` filter, required by `checks`: the pinned Emscripten SDK (7.0.3, cached), `cmake --preset web` (builds `kinetra` only), then `tools/web/web_smoke.mjs` in headless Chromium (WebGL 2 on SwiftShader): the launcher alone, and each of Demo, Dotio, i4sim and Evo with the native smoke tests' seeds and `--frames 120`. On the web the loop never returns to `main()`, so there is no frames line: the script wraps `requestAnimationFrame`, counts the frames, waits until the loop asks for no more, and reports the longest frame (Evo's school). `tools/web/download_size.sh` writes the download size (raw and gzip) to the job summary. nlohmann_json is fetched for the web as for the Windows cross build, from the shared `cmake/FetchJson.cmake`.
5. **Packaging**: `tools/release/package_web.sh build-web dist/web` makes the site: `index.html` (the built `kinetra.html` with a manifest link, the Apple meta tags and the service worker's registration put in its head), `kinetra.js`, `kinetra.wasm`, `manifest.webmanifest` (name, `display: fullscreen`, landscape, icons), `sw.js` (caches the site under the version's name, so it runs offline and a new version replaces it) and the icons, drawn from the launcher's icon. The CI job smoke-tests this packaged site, not the raw build, so the published files are the tested ones.
6. **Publish**: `release.yml` gets a `web` job (build, package, smoke, `actions/upload-pages-artifact`) on the same triggers as the zip; on a tag `v*` (decision 1) a `pages-switch` job asks the API whether Pages is on with the source "GitHub Actions", and only then does the `pages` job (`actions/deploy-pages`, environment `github-pages`, `pages: write`, `id-token: write`) publish. While Pages is off, `pages-switch` writes a notice and `pages` is skipped, so a tag before the user's switch stays green and makes no `github-pages` environment. `workflow_dispatch` of Release from `main` with the input `tag` builds and publishes that version's page with main's workflow, for a tag whose own workflow had no web job; a tag from before this pull request stops with *Tag before the web page*, since its code has no web build.
7. **Docs**: the link in the README (`https://smb-m87.github.io/Kinetra-Lab/`), with "desktop now, phones with the touch controls of #802"; `tools/release/README.md` (the site, the switch, the smoke script); the build page's web section.

### The user's switch (SMB-M87/Kinetra#226)

After this pull request merges, two settings in the Kinetra-Lab repository, both by hand:

1. **Settings → Pages → Build and deployment → Source: "GitHub Actions"** (not "Deploy from a branch"). This creates the `github-pages` environment.
2. **Settings → Environments → `github-pages` → Deployment branches and tags → Add deployment branch or tag rule → Tag, pattern `v*`**, when that environment allows only selected branches (GitHub usually creates it allowing only the default branch). Without the rule a tag's deploy is refused with "Tag … is not allowed to deploy to github-pages due to environment protection rules".

Then the next `v*` tag publishes, or a `workflow_dispatch` of Release on an existing tag publishes that version again.

## Decisions

Decisions 1–4 were the user's, taken on 2026-12-11.

| Decision | Choice | Why |
| --- | --- | --- |
| 1. What publishes the page (open question of the issue) | **Every `v*` tag, previews included; a push to main and `workflow_dispatch` on a branch build and smoke-test the site and keep it as an artifact, but do not publish** (the user, 2026-12-11). Not chosen: only `x.y.0` tags; every push to main. | Follows the user's decision of 2026-12-05 for the zip: a release is a version, and the `main-build` pre-release no longer exists. Pages holds one site, so a preview tag replaces the page friends open; previews are published releases too, so they may. |
| 2. Evo on the web, without threads | **Evo in the web launcher; its school runs on the page's one thread, so the page holds while the founders learn (about 2 s native, measured in CI for the web), behind a visible "Preparing Evo…" state so the hold does not look frozen** (the user, 2026-12-11). Measured: 8.9 s on a CI runner; the user kept it as is, and a school that runs a few lessons per frame is the follow-up #841. Not chosen: Evo left out at first. | The same choice Kinetra made for its experiment runner in #354, with no change to Evo's results. A threaded build (pthreads) needs cross-origin isolation headers, which GitHub Pages cannot send. If CI measures more than about 5 s, I come back with the number before the merge. |
| 3. The size of the download (open question) | **Measure and report it in the job summary of CI and Release; no limit yet** (the user, 2026-12-11). Not chosen: a limit that fails the build. | There is no number to set a limit by yet; the first summary gives it. Pages serves the files compressed. |
| 4. Links that open one world | **Kinetra's shell already takes `?arg=--variant&arg=dotio&arg=--seed&arg=2026`; the README uses those. Short links such as `?lab=dotio&seed=2026` go to a follow-up issue in Kinetra's shell** (the user, 2026-12-11). Not chosen: map short names in Lab's packaging step now. | The short names belong to the shell (an engine mechanism); a rewrite in Lab's packaging would be a second parser of the same query. |
| Phones | The page goes out on desktop browsers (keyboard and mouse); phones follow with the touch controls of #802, without a change here. | The issue's open question; #802 is under way. |
| The page's files | Lab's packaging step puts the manifest link, the Apple tags and the service worker into the built page's head; Kinetra's shell stays as it is. | "Add to home screen" is a choice of the published site, not of every Kinetra page. |
| Blueprints | Embedded (`--embed-file`) in the page, not preloaded as a separate `.data` file. | 76 KB; one file fewer to fetch and to cache offline. |
| Lab's suites under Node | Not in this pull request: CI builds the launcher for the web and runs it in a browser. | Lab's suites are long and check fingerprints; running them under WebAssembly is its own question. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The native build is unchanged | `verify_impact.py` targets in `dev`, and `graphics` for the launcher and the labs | Targeted |
| i4sim finds its blueprints on the web | Smoke: `--variant i4sim --seed 42 --frames 120` in Chromium | CI `web` |
| Every lab starts on the web | Smoke: the launcher, Demo, Dotio, i4sim, Evo, each without a console error | CI `web` |
| Evo's school without a thread gives the same founders | The inline path calls the same job the thread calls; the existing school tests run natively, and the web smoke of Evo reaches its frames line | Targeted, CI `web` |
| The published files are the tested ones | The smoke test runs on `dist/web`, the packaged site | CI `web`, Release `web` |
| The page installs and runs offline | The smoke test checks that the manifest loads and that the service worker registers; a second load with the network off draws | CI `web` |
| A tag before the switch stays green | The `pages` job skips with a notice while Pages is off | Release, by reading the step and a `workflow_dispatch` on the branch |

## What and why

Closes #483

## Release video

- **Title card** Kinetra-Lab in your browser
- **Plain narration** A click on the link in the description, and the launcher runs in a browser tab: Dotio with seed 2026, then the page added to the home screen.
- **Programmer narration** The same C++ as the Windows zip, compiled to WebAssembly with Emscripten; the i4sim blueprints are embedded in the page, and a service worker keeps it for offline use.

## Verification

- **Web build, locally** (Emscripten 7.0.3, SDL2 port from a local clone because the port's zip download is refused in this container): `cmake --preset web && cmake --build --preset web` with Lab warnings as errors; `package_web.sh`; `web_smoke.mjs` on the build and on the site with `--site`: all five runs, manifest, service worker and offline reload pass.
- **CI `web` job, green on 86bd9ff**: launcher, Demo, Dotio, i4sim 120 frames in 3.6–3.8 s each; **Evo 120 frames in 13.1 s, its longest frame (the school) 8.9 s**; manifest, service worker, offline pass. Download: `kinetra.wasm` 6.5 MB (1.6 MB gzipped), the whole site 6.8 MB (1.7 MB gzipped).
- **Native `dev`**: full build (the impact table calls the CMake changes Full) and `ctest --preset dev-fast`: 1288 of 1288 pass, the new `SchoolRun` `on_wait` case included.
- **Native `graphics`**: `kinetra`, `kinetra_runtime_tests`, the launcher smoke runs (Evo's included, with its thread).
- clang-format 23.1.5 `--dry-run --Werror` on every changed `.h`/`.cpp`; `tidy_changed.py --base origin/main`: 7 runs clean; `check_math.py`: nothing new; Kinetra's `check_docs.py` and `check_copies.py --base origin/main`: clean.
- **After the review (c29901c)**: the site packaged again and `web_smoke.mjs --site` passes locally (all five runs, manifest, service worker with `cache: 'reload'`, offline reload); `check_docs.py` clean.
- Not run: the `pages` job, which runs only on a tag after the user's switch; `pages-switch` was read, not run.

## Review notes

- **Evo's hold is longer than planned:** 8.9 s on a CI runner (13.7–15.5 s in this container), against about 2 s natively with its thread. Reported; the user kept it, with the follow-up #841 for a school that runs a few lessons per frame.
- `checks` on 86bd9ff is red only because the next push cancelled that run's `linux` and `windows` (its log: `linux: cancelled, windows: cancelled, web: success`).
- `SchoolRun`'s start is a constructor argument, not only a build switch, so the `on_wait` path is tested natively.
- The service worker serves cache first and ignores the query (`?arg=…` selects a world, not a file); a new version's `sw.js` differs in its cache name, so it installs, drops the old cache and serves the new files at the next load.
- The icons in `tools/release/web/` are Kinetra's `kinetra-icon.png` (256 px) scaled with ImageMagick to 192 and 512 px, committed so the workflows need no image tool.

**For the next worker**

- Emscripten ports download from `github.com/.../archive/*.zip`, which this container's proxy refuses; clone the port's tag (`git clone --branch release-2.32.10 https://github.com/libsdl-org/sdl`) and set `EMCC_LOCAL_PORTS=sdl2=<clone>`.
- On the web `run_launcher()` never returns, so nothing after it in `main()` runs: test a page by its frames (`tools/web/web_smoke.mjs`), not by a line `main()` prints.
- `std::size_t` has 32 bits on wasm32: Lab's `-Wshorten-64-to-32` under `-Werror` catches 64-bit ids used as indices.
- Playwright's global install in the container resolves only from a folder with `node_modules/playwright` (a symlink to `/opt/node-tools/node_modules/playwright`), not from the repository.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnHgBjbQtkwnapLXKs) · [orchestrator](https://claude.ai/code/session_01PNJvEmMcnan2K2PXfbr5Y9)

Effort: 97.4k tokens written (≈ 150 pages) · 32.8M read · $10.58 at 2026-12 prices, 15:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnHgBjbQtkwnapLXKs","role":"worker","written":97416,"read":32835699,"usd":10.58,"at":"2026-12-11T15:32:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
