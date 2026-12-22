# Web Trends 2027

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

Four ways a landing page makes an entrance: a curtain that opens on a classical painting, a scroll that dives into a silver-and-rainbow vortex, pixel clouds that swallow a serif headline, and a dithered 3D mascot who walks you through the work.

<p align="center">
  <a href="examples/media/overview.mp4"><img src="examples/media/overview.gif" width="720" alt="Four web design demos: Pear curtain reveal, Topology scroll zoom, Andreas scroll morph and Sebg scroll follow"></a>
</p>

<p align="center">
  <a href="examples/media/overview.mp4"><strong>Overview (MP4)</strong></a> · 6 seconds · 1280 × 800 · 30 fps · <a href="examples/media/preview.png">Key frames</a>
</p>

## What makes each style land?

**Pear — curtain reveal.** A single-line serif headline sits on one saturated sky blue, framed by hairline grid marks, with a classical figure standing in front of a heavy curtain at the right. On load the curtain slides aside and he steps forward. On scroll a close-up of the fabric sweeps across the screen and opens on the next section. [Demo](pear.html) · [Clip (MP4)](examples/media/pear.mp4)

[![Pear: a curtain opens on a classical painting, then sweeps across the screen on scroll.](examples/media/pear.gif)](examples/media/pear.mp4)

**Topology — scroll zoom.** A WebGL fragment shader draws fine wavy silver rings with pastel rainbow grooves around a dark eye. Scrolling zooms into the funnel like a camera push: the heading leaves, "You jump..." arrives, then "We jump...". Ring spacing is linear in radius, so the rings visibly scale up instead of just sliding. [Demo](topology.html) · [Clip (MP4)](examples/media/topology.mp4)

[![Topology: scrolling dives into a silver and pastel ring vortex.](examples/media/topology.gif)](examples/media/topology.mp4)

**Andreas — scroll morph.** Blocky sky-blue pixel clouds frame a centered italic serif headline. On scroll the headline glitches in horizontal slices while the clouds press in, then everything converges into one compact pixel block — which lands inside the next headline: Design ▓ Engineer who ships growth. The clouds and the block are drawn on canvas; no images. [Demo](andreas.html) · [Clip (MP4)](examples/media/andreas.mp4)

[![Andreas: pixel clouds press in, glitch the headline and collapse into a pixel block inside the next headline.](examples/media/andreas.gif)](examples/media/andreas.mp4)

**Sebg — scroll follow.** A real 3D mascot, built from Three.js primitives, is rendered at 260 × 300 px and passed through a Bayer 4 × 4 dither shader in ink on paper — the same low-res dithered look as the original site. It waves in the hero, then stays fixed as a guide that points at the about text and the two project cards (Jaeger-LeCoultre, Respawwwn) while the sections scroll past. [Demo](sebg.html) · [Clip (MP4)](examples/media/sebg.mp4)

[![Sebg: a dithered 3D mascot waves, then points at project cards as the page scrolls.](examples/media/sebg.gif)](examples/media/sebg.mp4)

See the [style notes](STYLE.md) for the type, material and motion choices. This study takes inspiration from [浩辰 Alex(AI 版) on Douyin](https://v.douyin.com/sq4QvRrVRis/) and is calibrated against the original sites (pear.no, topology.vc, andreas.vision, sebg.ch). All previews here come from the demos in this repository.

## Run the demos

Serve the repository root with any static file server:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/` for the index, or `pear.html`, `topology.html`, `andreas.html` and `sebg.html` directly. Every page is self-contained: styles and scripts are inline, fonts live in `fonts/`, images in `assets/`, and the Sebg mascot loads a local copy of Three.js r170 (MIT, see `assets/vendor/THREE-LICENSE`). The Topology vortex uses WebGL and falls back to CSS rings without it. The preview clips in `examples/media/` were captured at 1280 × 800 and 30 fps from these pages.

## License

Web Trends 2027 is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE), SPDX identifier `LicenseRef-MITNC-1.0`. This is a modified MIT license with the NO CLAUDE exclusion in Section 2, not the standard MIT license.
