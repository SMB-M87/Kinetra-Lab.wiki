<!-- wiki_publish: tools/web/README.md -->
# Web page tests

*Published from [`tools/web/README.md`](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/web/README.md). Edit it there: this page is rewritten after every merge to `main`.*

The checks of Kinetra-Lab's [web page](Tools-release#the-web-page): the launcher built with Emscripten (the `web` CMake preset) and packaged as the site GitHub Pages serves (`tools/release/package_web.sh`). CI's `web` job and the Release workflow's `web` job run both scripts on the packaged site.

## Table of contents

- [web_smoke.mjs](#web_smokemjs)
- [download_size.sh](#download_sizesh)

[Release tool](Tools-release) · [Project overview](Project-overview) · [Documentation index](Home)

## web_smoke.mjs

Serves a folder and opens the launcher's page in headless Chromium, with WebGL 2 on SwiftShader, so no GPU is needed: once for the launcher's menu and once for each lab (Demo, Dotio, i4sim and Evo), each with the seeds of the native smoke tests and `--frames 120`. A run passes when the page drew its 120 frames and its loop ended, without a console error.

On the web the launcher's loop never returns to `main()` (Kinetra's `detail::run_frames`), so `kinetra` prints no frames line there. The script counts the frames itself: before the page's scripts run, it wraps `requestAnimationFrame`, which the loop asks for once per frame, and a loop that asked for none in 1.5 s after its 120th frame has ended. The same wrapper times each frame; the longest is reported, which for Evo is its school on the page's one thread.

Then a key check (SMB-M87/Kinetra-Lab#728): Demo's Crossing runs on, the script presses Space, T, V and Space again, and passes when the middle of the view changes between frames before the first Space, stays the same after it, changes again after the second, the page has not scrolled and no error was logged. So the shared time keys reach the application in the browser, and Space does not scroll the page.

With `--site` the folder is a packaged site, served from `index.html`, and three more checks follow: the manifest the page links loads with a name and icons, a service worker becomes active, and a reload with the network off draws its frames from the worker's cache.

```sh
node tools/web/web_smoke.mjs build-web            # the build: kinetra.html
node tools/web/web_smoke.mjs dist/web --site      # the packaged site
```

It imports `playwright`, which CI installs at a pinned version next to a copy of the script; locally, run a copy from a folder where `playwright` resolves. With `GITHUB_STEP_SUMMARY` set it adds a table of the runs to the job summary.

## download_size.sh

Prints a Markdown table of the site's files, each as stored and gzipped (as Pages serves them), with the totals: `tools/web/download_size.sh dist/web`. No limit fails the build; the size is reported (the user's decision of 2026-12-11).
