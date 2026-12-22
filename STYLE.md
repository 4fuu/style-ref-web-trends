# Web Trends 2027

A visual style reference for four 2027 web design directions: classical painting blue behind a curtain reveal, a self-similar rainbow vortex driven by scroll zoom, sky-blue pixel clouds that morph into a serif headline, and a halftone character that follows the scroll.

This repository is a reference implementation, not a general-purpose library. Each style is a standalone HTML page with inline CSS and JavaScript; fonts and images are local, and preview clips are included.

## What to study

**Pear — curtain reveal**
- The palette is one saturated sky blue (#025FA8) with warm cream text and one oil-painting figure.
- Type is a high-contrast serif (Cormorant Garamond) at display size with a small sans-serif supporting layer.
- Curtains do two jobs: the hero curtains part on load, and a full-screen pair closes and opens on scroll to change scenes.
- The wipe is driven by scroll progress, so it can be scrubbed both ways.

**Topology — scroll zoom**
- Rings repeat in log-radius, so zooming slides the pattern without changing its density.
- The vortex is a single WebGL fragment shader; the scroll only changes one uniform, `u_zoom`.
- Colour stays mostly silver/white; iridescent rainbow sheen rides the ring crests and fades near the eye.
- The dark eye fades out as the zoom passes it, handing the screen to "You jump."

**Andreas — scroll morph**
- Three layers: a centered italic serif headline, a soft white-to-sky background, and blocky sky-blue pixel clouds at the edges.
- Every cloud block has a home position and a glyph target sampled from the headline text; scroll interpolates between them with a slight arc.
- The DOM headline fades as the pixel mosaic lands, so the words stay readable throughout.
- No images are needed for the clouds or the morph; both are drawn on canvas.

**Sebg — scroll follow**
- Rounded display type (Fredoka) on saturated blue, white pill buttons and a halftone character.
- The character is a generated 3D bust converted to dots on a canvas, which keeps the halftone look crisp at any size.
- Scroll pins the stage: the background lightens, the character moves from right to left, and cards enter in sequence.
- A speech bubble tracks the scroll state and repositions when the character becomes the presenter.

## Media

- [Overview](examples/media/overview.mp4) - the four styles side by side.
- [Pear clip](examples/media/pear.mp4) - curtain opens on load, then wipes across the screen on scroll.
- [Topology clip](examples/media/topology.mp4) - scroll dives into the vortex and lands on "You jump."
- [Andreas clip](examples/media/andreas.mp4) - cloud pixels fly into the headline.
- [Sebg clip](examples/media/sebg.mp4) - the halftone character moves aside and cards slide in.
- [Key frames](examples/media/preview.png) - one representative state from each style.

## Run

Serve the repository root:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/`.
