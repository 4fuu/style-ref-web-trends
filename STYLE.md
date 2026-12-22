# Web Trends 2027

A visual style reference for four 2027 web design directions: classical painting blue behind a curtain reveal, a silver WebGL field with an iridescent ring, sky-blue pixel clouds around an italic serif headline, and a halftone 3D mascot that follows the scroll.

This repository is a curated reference, not an implementation. Each style links to the original site and ships a scroll recording plus hero and scroll screenshots captured from it. All designs remain the property of their authors.

## What to study

**01 Pear — curtain reveal**
- One saturated sky blue (#0d64a9) with warm cream text, hairline grid marks and a single classical oil-painting figure.
- Type is a high-contrast display serif (Flecha) at a single-line display size, with a small sans-serif supporting layer.
- The curtain sits at the right and opens as the figure steps out; on scroll a full-screen close-up of the woven fabric (cream trim on dark cloth) sweeps across to change scenes.
- The wipe is driven by scroll progress, so it can be scrubbed both ways.

**02 Topology — scroll zoom**
- A silver-white WebGL field with a fine gradient, a soft ribbon and an iridescent ring object; the heading sits large and thin at the lower left.
- Type is a light grotesk (Lazare Grotesk) with generous scale and tight leading, plus a small mono supporting layer.
- Scroll pushes the camera deeper into the 3D scene instead of moving the page; the canvas fades in slowly after load.
- Keep the palette near monochrome and let the rainbow appear only on the ring.

**03 Andreas — scroll morph**
- Three layers: a centered italic serif headline (TRJN DaVinci), a soft off-white background, and blocky sky-blue pixel clouds around the edges with checker-dither cells.
- The nav is a white pill with a pixel mark on the left and a black pill plus circular arrow button on the right.
- Scroll presses the clouds inward, glitches the headline in horizontal slices and hands off to the next section ("Design Engineer who ships growth") with project cards below.
- The clouds use a narrow four-tone blue palette, so the motion stays playful without getting loud.

**04 Sebg — scroll follow**
- A Three.js mascot rendered at low resolution and passed through a Bayer 4 × 4 dither shader in ink on paper; the canvas is pixelated and the figure is a clean bust with cap, headphones and sweater.
- It waves in the blue hero, then stays fixed as a guide that moves left and right, switches to a pointing pose and changes speech bubbles as the about and project sections scroll past.
- Type is Funnel Display for headings and Space Grotesk for body, on saturated blue (#2660e6), light paper-grey about section and teal / lavender project sections.
- Project sections pair a browser mockup with a phone mockup rather than flat screenshots.

## Media

- [Overview](examples/media/overview.mp4) - the four original sites side by side.
- [Pear recording](examples/media/pear.mp4) · [hero](examples/media/pear-hero.jpg) · [scroll](examples/media/pear-scroll.jpg)
- [Topology recording](examples/media/topology.mp4) · [hero](examples/media/topology-hero.jpg) · [scroll](examples/media/topology-scroll.jpg)
- [Andreas recording](examples/media/andreas.mp4) · [hero](examples/media/andreas-hero.jpg) · [scroll](examples/media/andreas-scroll.jpg)
- [Sebg recording](examples/media/sebg.mp4) · [hero](examples/media/sebg-hero.jpg) · [scroll](examples/media/sebg-scroll.jpg)
- [Key frames](examples/media/preview.png) - one representative state from each original site.

## View

Serve the repository root:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/`.
