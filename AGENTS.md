# Notes for coding agents

## Commits

- **Do not add `Co-Authored-By:` lines (or any other AI attribution trailer) to commit messages or pull request descriptions.**

## Project

- Trivia Showdown is a static single-page app: everything is in `index.html`, PeerJS and the font are bundled in `vendor/`, and there is no build step.
- GitHub Pages serves `main` from the repo root at https://crueber.github.io/decisiv-jeopardy/. `.nojekyll` stops Jekyll from processing the site.
- To run it locally, use `python3 -m http.server 8000`. A game needs separate browser contexts for the host (plus its display window, which must share the host's browser) and for each player. Each browser keeps a single player identity in localStorage.
- Test changes with a real multi-browser game, ideally a mix of Chromium, Firefox and WebKit. Playwright's WebKit can't open WebRTC links to another Playwright WebKit on the same machine (it offers only mDNS ICE candidates), so don't read WebKit↔WebKit failures in local tests as app bugs.
