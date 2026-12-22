# Web Trends 2027

A visual style reference for four 2027 web design directions: classical painting blue behind a curtain reveal, a silver vortex with pastel rainbow grooves driven by scroll zoom, sky-blue pixel clouds that collapse into a serif headline, and a dithered 3D mascot that follows the scroll.

This repository is a reference implementation, not a general-purpose library. Each style is a standalone HTML page with inline CSS and JavaScript; fonts and images are local, and preview clips are included.

## What to study

**Pear — curtain reveal**
- One saturated sky blue (#0d64a9) with warm cream text, hairline grid marks and a single classical oil-painting figure.
- Type is a high-contrast display serif (Fraunces, standing in for Flecha) at a single-line display size, with a small sans-serif supporting layer.
- The hero curtain sits at the right and slides aside on load; a full-screen close-up of the woven fabric (cream trim on dark cloth) sweeps across on scroll to change scenes.
- The wipe is driven by scroll progress, so it can be scrubbed both ways.

**Topology — scroll zoom**
- Rings are spaced linearly in radius, so zooming scales them up like a camera push instead of merely sliding a texture.
- The vortex is one WebGL fragment shader; the scroll changes two uniforms, `u_zoom` and `u_color`.
- Colour stays mostly silver and white; pastel rainbow rides the shadow grooves and grows stronger as the dive goes deeper. The dark eye fades out early.
- Three beats of copy carry the story: "Meet us at the edge." leaves, "You jump..." arrives, then "We jump...".

**Andreas — scroll morph**
- Three layers: a centered italic serif headline, a soft off-white background, and blocky sky-blue pixel clouds around the edges with checker-dither cells.
- Scroll runs three phases: the clouds press inward while the headline glitches in horizontal slices, then everything converges into a compact pixel block, then the block lands inside the next headline (Design ▓ Engineer who ships growth).
- Both the clouds and the compact block are drawn on canvas; no images are needed for the morph.
- The nav is a white pill with a pixel mark on the left and a black pill plus circular arrow button on the right.

**Sebg — scroll follow**
- The mascot is a simple Three.js model (spheres, capsules and cylinders) rendered at 260 × 300 px, then passed through a fullscreen Bayer 4 × 4 dither shader that maps luminance to two tones: ink (#10142b) and paper (#f5f1e8). The canvas uses `image-rendering: pixelated`.
- It waves in the hero, then becomes a fixed guide that slides between left and right, switches to a pointing pose, mirrors on the right, and changes speech bubbles as the about and project sections scroll past.
- Type is Funnel Display for headings and Space Grotesk for body, on saturated blue (#2660e6) and light paper-grey sections with rounded top corners.
- Project sections carry CSS-built browser and phone mockups rather than screenshots.

## Media

- [Overview](examples/media/overview.mp4) - the four styles side by side.
- [Pear clip](examples/media/pear.mp4) - curtain opens on load, then sweeps across the screen on scroll.
- [Topology clip](examples/media/topology.mp4) - scroll dives into the vortex: You jump... then We jump...
- [Andreas clip](examples/media/andreas.mp4) - clouds press in, the headline glitches and collapses into a pixel block.
- [Sebg clip](examples/media/sebg.mp4) - the dithered 3D mascot waves, then points at project cards.
- [Key frames](examples/media/preview.png) - one representative state from each style.

## Run

Serve the repository root:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/`.
