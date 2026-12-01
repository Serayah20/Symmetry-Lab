# SymmetryLab

A single-file React app for unilateral (one-leg-at-a-time) lower-body training and left/right muscle balance.

Open `index.html` in a browser. There is no build step: React, Babel and Tailwind load from jsDelivr, and the font comes from Google Fonts.

## Sections

- **Split-body visualizer**: a lower-body wireframe that draws itself on load, plus a left/right dominance slider (−50% to +50%) that highlights the lagging muscle. The slider works with pointer or keyboard (arrow keys, Home, End, 0).
- **Imbalance protocols**: three cards (glute medius, quads, hamstrings). Picking one updates the protocol panel, the visualizer and the calculator.
- **Weak-side first set calculator**: works out the starting leg, the weak side's load and rep cap, and two unilateral exercises.
- **Tempo pacer**: a circle animation for a 3-1-1-0 tempo, with a rep counter.

## Motion

- On load, the dominance slider sweeps left, then right, and settles at a 24% left lag. Touching the slider stops the sweep straight away.
- Highlighted muscles breathe, and a grid with drifting waves sits behind the wireframe. The waves get taller as the gap grows.
- Sections, cards and SVG strokes glide in and draw as they scroll into view. A few layers move with a little parallax.
- Buttons and cards squash when pressed and spring back. On desktop they also lean gently toward the mouse.
- The header has a pill that slides to the section you're viewing. Numbers count up or roll when they change.
- If someone has reduced motion turned on in their system settings, the sweep, parallax and ambient loops are skipped.
