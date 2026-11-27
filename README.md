# The Venus Flower

An interactive 3D visualization of the **Pentagramma Veneris**: the five-petalled rose that Venus traces as seen from Earth.

Venus orbits the Sun 13 times in almost exactly the time Earth orbits it 8 times. Because of that near-perfect 13 : 8 ratio, the two planets come together in the same five places in the sky over 8 years and draw a flower. This project animates that pattern from the real orbital periods and distances, so the flower comes out of the physics rather than being drawn by hand.

## Features

- **Two views**
  - **Dance**: Earth and Venus circle a glowing Sun. A line is drawn between them every few days, and roughly 900 lines weave into a five-lobed flower.
  - **Rose**: Venus's path as seen from Earth, a glowing curve with five inner loops.
- **Three shapes** that morph smoothly into one another
  - **Flat**: the classic 2D pattern, which you can still rotate in space.
  - **Bloom**: the flower rises into 3D. In Dance the lines arch into a woven dome; in Rose the petals lift into a lotus-like cup.
  - **Time**: the eight years stack from bottom to top. Seen from above it's the flat flower; tilted, it's a spiral tower that shifts from rose to gold.
- **Interactive camera**: drag to orbit, scroll or pinch to zoom, double-click to reset, arrow keys to rotate. It turns slowly on its own when left idle.
- **Live counters** for years and Earth and Venus orbits, adjustable speed, replay, and **Save** to export the current view as a PNG.
- Respects `prefers-reduced-motion` by showing the finished flower straight away.

## Running it

There's no build step and nothing to install. Open `index.html` in any modern browser:

```bash
xdg-open index.html      # Linux
open index.html          # macOS
start index.html         # Windows
```

Everything runs offline. Only the two web fonts (Cormorant Garamond and Inter) load from Google Fonts, with system fonts used as the fallback.

## How it works

The whole project is a single `index.html` file of plain HTML, CSS and JavaScript, drawn on a `<canvas>` with no libraries.

- **Orbits**: Earth (365.256 days, 1 AU) and Venus (224.701 days, 0.723 AU) follow circular orbits. The geocentric path is Venus's position minus Earth's.
- **3D**: a small hand-written renderer rotates each point by the camera's yaw and pitch and applies a perspective divide. Depth fog dims far lines, and additive blending makes overlapping strokes glow.
- **Morphing**: each shape is a height function (an arch for Bloom, elapsed time for Time). Their weights ease toward the selected shape every frame, which produces the smooth transitions.

## Controls

| Action | Input |
| --- | --- |
| Rotate | Drag, or use the arrow keys |
| Zoom | Scroll wheel or pinch |
| Reset camera | Double-click |
| Switch view | Dance / Rose |
| Switch shape | Flat / Bloom / Time |
| Export image | Save |
