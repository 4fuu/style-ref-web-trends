# Web Trends 2027

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

Four ways a landing page makes an entrance: a curtain that opens on a classical painting, a scroll that dives into a rainbow vortex, pixel clouds that pour into a serif headline, and a halftone guide who walks you through the work.

<p align="center">
  <a href="examples/media/overview.mp4"><img src="examples/media/overview.gif" width="720" alt="Four web design demos: Pear curtain reveal, Topology scroll zoom, Andreas scroll morph and Sebg scroll follow"></a>
</p>

<p align="center">
  <a href="examples/media/overview.mp4"><strong>Overview (MP4)</strong></a> · 6 seconds · 1280 × 800 · 30 fps · <a href="examples/media/preview.png">Key frames</a>
</p>

## What makes each style land?

**Pear — curtain reveal.** The first screen is a sky-blue painting with a classical figure behind heavy curtains. On load the curtains part to let him step out. On scroll the same curtain sweeps across the whole screen and opens on the next section. [Demo](pear.html) · [Clip (MP4)](examples/media/pear.mp4)

[![Pear: a curtain opens on a classical painting, then sweeps across the screen on scroll.](examples/media/pear.gif)](examples/media/pear.mp4)

**Topology — scroll zoom.** A WebGL fragment shader draws self-similar silver rings with an iridescent sheen around a dark eye. Scrolling zooms into the eye while the heading fades and "You jump." arrives. Because the rings repeat in log-radius, they stay crisp at every zoom level. [Demo](topology.html) · [Clip (MP4)](examples/media/topology.mp4)

[![Topology: scrolling dives into a rainbow ring vortex.](examples/media/topology.gif)](examples/media/topology.mp4)

**Andreas — scroll morph.** Sky-blue pixel clouds frame a centered italic serif headline. On scroll every cloud block flies to a sampled glyph point, and the text hands off to a pixel mosaic of itself. [Demo](andreas.html) · [Clip (MP4)](examples/media/andreas.mp4)

[![Andreas: pixel clouds fly into the headline and rebuild it as a pixel mosaic.](examples/media/andreas.gif)](examples/media/andreas.mp4)

**Sebg — scroll follow.** A halftone character waves beside a rounded blue hero. On scroll the background turns light, the character slides left and becomes a presenter, and project cards slide in one by one while his speech bubble changes. [Demo](sebg.html) · [Clip (MP4)](examples/media/sebg.mp4)

[![Sebg: a halftone character moves aside while project cards slide in.](examples/media/sebg.gif)](examples/media/sebg.mp4)

See the [style notes](STYLE.md) for the type, material and motion choices. This study takes inspiration from [浩辰 Alex(AI 版) on Douyin](https://v.douyin.com/sq4QvRrVRis/). All previews here come from the demos in this repository.

## Run the demos

Serve the repository root with any static file server:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/` for the index, or `pear.html`, `topology.html`, `andreas.html` and `sebg.html` directly. Every page is self-contained: styles and scripts are inline, fonts live in `fonts/` and the two images in `assets/`. The Topology vortex uses WebGL and falls back to CSS rings without it. The preview clips in `examples/media/` were captured at 1280 × 800 and 30 fps from these pages.

## License

Web Trends 2027 is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE), SPDX identifier `LicenseRef-MITNC-1.0`. This is a modified MIT license with the NO CLAUDE exclusion in Section 2, not the standard MIT license.
