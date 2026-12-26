<div align="center">
  <img src="public/favicon.svg" alt="trefoil logo" width="96" />
  <h1>trefoil</h1>
  <p>
    <a href="#quick-start">Quick start</a> &middot;
    <a href="#how-it-works">How it works</a> &middot;
    <a href="#license">License</a>
  </p>
  <img src="docs/social.png" alt="Rainbow trefoil in the white studio" width="800" />
</div>

[Live demo](https://manaiakalani.github.io/trefoil/) · [MIT](LICENSE)

**A live 3D rainbow trefoil studio: drag the knot, recast it as a word or a logo, and export a frame, GLB, or STL.** One loop, three crossings, same candy studio.

[![Live demo](https://img.shields.io/badge/demo-manaiakalani.github.io%2Ftrefoil-ff4d6a)](https://manaiakalani.github.io/trefoil/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?logo=threedotjs&logoColor=white)](https://threejs.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

![Studio demo](docs/demo.webp)

![Word recast as candy letters](docs/word.png)

![Mark recast as a candy logo](docs/mark.png)

## Features

- **Three knot families**: the classic trefoil, the figure-eight knot, and the (2, 5) cinquefoil, all built as rainbow vertex-colored tubes in Three.js.
- **Knot, word, or mark**: recast the curve as extruded candy letters or trace a logo silhouette into the same tube diameter. Drop an image or type a word in the browser.
- **Playback and color controls**: play/pause, scrub the animation, shift the spectrum, change speed, and hide the chrome.
- **Export anything**: save a PNG frame, a GLB model, or an STL file for 3D printing straight from the Save menu.
- **Shareable views**: the knot, subject, word, hue, speed, and time persist in the URL; `L` copies a link.
- **Keyboard and accessibility**: shortcuts for every control, a keys sheet on `?`, and a responsive studio layout.
- **No backend**: static Vite site, no accounts, no uploads, no tracking.

## Tech stack

Plain JavaScript, [Three.js](https://threejs.org/) (tubes, extrusions, custom geometry), [Vite](https://vite.dev/) for dev/build, and Playwright for the headless smoke test. Deployed to GitHub Pages from `main`.

## Quick start

```bash
git clone https://github.com/Manaiakalani/trefoil.git
cd trefoil
npm install
npm run dev
```

Open http://localhost:5173/

```bash
npm run build
npm run preview
npm run smoke
```

Needs Node 22+.

## How it works

The knot is a tube along the Wikipedia trefoil curve, then a `TubeGeometry` in [Three.js](https://threejs.org/):

```
x = sin t + 2 sin 2t
y = cos t − 2 cos 2t
z = −sin 3t
```

Eight uses `(2 + cos 2t) · (cos 3t, sin 3t)` with `z = sin 4t`. Cinq is the `(2, 5)` torus knot. Vertex colors walk the candy spectrum; Word and Mark trace a silhouette and extrude it to the same tube diameter.

[Trefoil knot](https://en.wikipedia.org/wiki/Trefoil_knot) · [Figure-eight knot](https://en.wikipedia.org/wiki/Figure-eight_knot_%28mathematics%29) · [Cinquefoil knot](https://en.wikipedia.org/wiki/Cinquefoil_knot) · [TubeGeometry](https://threejs.org/docs/#api/en/geometries/TubeGeometry)

## Controls

| Action | |
| --- | --- |
| Play / pause | Space, or the round button |
| Scrub | Rainbow strip, or ← → |
| Spectrum | Top-right slider, or `[` `]` |
| Knot / word / mark | `K` / `W` / `M` |
| Trefoil / eight / cinq | `T` / `E` / `C` |
| Speed | `1` `2` `3` for ½×, 1×, 1½× |
| Copy link | `L` |
| Save frame, GLB, or STL | Save menu, or `S` for a frame |
| Reset camera | `0` or double-click |
| Hide chrome | `H` |
| Keys | `?` |

URL query `t`, `hue`, `speed`, `subject`, `knot`, and `text` persist the view.

## Deploy

Static Vite app. GitHub Pages builds from `main`.

```bash
npm run build
```

## Rights

This repository is original WebGL. It does not include third-party video, rips, or stills from anyone else’s clip. Poster, Open Graph, and demo frames are captured from the live studio. Keep reference media of your own off this tree.

## Security

No server, no accounts, no stored uploads. See [SECURITY.md](SECURITY.md).

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, project shape, and the media-rights rule, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community expectations. Please do not add analytics, accounts, or third-party media.

## License

[MIT](LICENSE) for the code and original assets in this repository.
