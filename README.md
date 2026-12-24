# math-visualizer

**Live site: https://mathvisualizer.madhermit.workers.dev/**

An interactive maths art visualizer that runs in the browser. Pick a visual from the menu, drag the sliders and the picture updates live. Each visual has a **Formula** tab showing its equations with the current values plugged in.

## Visuals

- **Twisting ellipses**: nested ellipses that get flatter and smaller, each turned clockwise or counter-clockwise until it touches the one outside it.
- **Twisting polygons**: the same idea with triangles, squares, pentagons and more. Each one shrinks and turns until a corner touches its parent's edge, with the corners tracing logarithmic spirals.
- **Spirograph**: a gear rolling inside or around a ring; the tooth counts decide how many loops it draws.
- **Rose curves**: r = cos(kθ) with k = n/d, drawn as a curve or as a Maurer rose.
- **Harmonograph**: four damped pendulums drawing fading Lissajous-style curves.
- **Fourier epicycles**: a chain of spinning circles tracing a heart, star, square and more; add circles to sharpen the outline.
- **Turing stripes**: a Gray–Scott reaction–diffusion simulation on the GPU. Thin lines ending in dots, an even maze, or radial rings and spokes, in two colours you choose.
- **Golden angle**: seeds, petals or leaves placed 137.5° apart (Vogel's sunflower model), with Fibonacci spirals highlighted.
- **Fractal tree**: an L-system tree with branch angle, length ratio, lean and randomness.
- **Chaos game**: random jumps towards corners that build the Sierpiński triangle and other fractals.
- **Voronoi cells**: every point belongs to its nearest seed; drag the seeds, relax them with Lloyd's method, or show the Delaunay triangles.
- **Mandelbrot set**: drag to pan, scroll or pinch to zoom, with presets.
- **Julia set**: pick c with sliders or presets, or let it orbit around a circle.
- **Lorenz attractor**: the butterfly of chaos, with a second path to show the butterfly effect.
- **Clifford attractor**: a million points from two lines of trigonometry, shaded by how often each pixel is hit.

## Running it

It is a single page, `public/index.html`, with no build step. Open it in a browser, or serve the `public` folder with any static host. On Cloudflare, `wrangler.jsonc` publishes that folder and nothing else. The Turing stripes and fractal visuals need WebGL2.

Each visual has its own link: add `#ellipses`, `#polygons`, `#spirograph`, `#rose`, `#harmonograph`, `#fourier`, `#stripes`, `#golden`, `#tree`, `#chaos`, `#voronoi`, `#mandelbrot`, `#julia`, `#lorenz` or `#clifford` to the end of the address, for example https://mathvisualizer.madhermit.workers.dev/#mandelbrot.
