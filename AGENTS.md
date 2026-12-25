# AGENTS.md

## What this is

Trefoil: a live 3D rainbow trefoil studio (Three.js tube along the trefoil/eight/cinque knots, recast as words or logos). Plain JavaScript + Vite (no framework, no TypeScript). Node >= 22.

## Commands

```bash
npm install
npm run dev       # vite, http://localhost:5173
npm run build     # vite build
npm run preview   # vite preview --host 127.0.0.1 --port 4173 --strictPort
npm run smoke     # Playwright headless smoke against http://127.0.0.1:4173
```

The smoke script asserts no page/console errors and checks the stage canvas and subject switching; start a preview server (`npm run preview &`) before `npm run smoke`. There is no lint/typecheck script.

## CI / Deploy

`.github/workflows/pages.yml` (push to main): `npm audit --audit-level=high`, build, then Playwright Chromium against a `vite preview` server running `npm run smoke`, then a final build with `GITHUB_PAGES=1` and deploy to **GitHub Pages** (`dist/` via `actions/deploy-pages`).

## Architecture & pitfalls

- `src/main.js` is the app entry; `src/scene.js` owns the Three.js scene; `src/contours.js` traces silhouettes for Word/Mark subjects; `src/fit.json` holds fit data. Single-page static app.
- View state persists through URL query params (`t`, `hue`, `speed`, `subject`, `knot`, `text`) — keep links working when touching state.
- `GITHUB_PAGES=1` build is set in CI; respect any base-path handling it implies.
- **Rights rule**: this repo is original WebGL only — no third-party video, rips, or stills from anyone else's clips, and keep reference media of your own off the tree. Posters/OG/demo frames are captured from the live studio (`scripts/record-demo.mjs` and friends).
- No server, accounts, or uploads (see `SECURITY.md`).
