# Flora Forge

A research-driven procedural vegetation engine that transforms compact botanical growth rules into detailed, editable 3D assets. The long-term goal is to support trees, shrubs, flowers, grasses, ferns and other plant forms.

![Actual V2 procedural specimen renders](docs/specimens.jpg)

*Four generated specimens from the native OpenGL ES validation renderer: English oak, silver birch, Japanese maple and Norway spruce. This is a reduced-resolution render preview, not a browser UI screenshot.*

## Run locally

Open [index.html](index.html) in Chrome or Edge with WebGL 2 and hardware acceleration enabled. No npm install or build is required. Alternatively, serve the repository with `python -m http.server 8000` and visit http://localhost:8000.

Select a species, adjust its genome, change the seed, drag to orbit and scroll to zoom. Use Wood only and Trunk view to inspect junctions. Genome JSON import/export enables reproducible individuals. The optional photographic environment is Meadow 2 from [Poly Haven](https://polyhaven.com/a/meadow_2) (CC0); local HDR/photo loading and a neutral fallback are supported.

## Current prototype

- Four editable woody species presets and deterministic seeded variation.
- Continuous implicit major wood geometry, marching tetrahedra extraction and tapered fine branches.
- Irregular cross sections, buttress roots, persistent curvature and approximate load-induced sag.
- GPU-instanced foliage, procedural bark, leaf transmission, cached shadows and HDR environment support.
- Worker-based geometry generation, quality settings and on-demand rendering.

The UI still carries the original Canopy Studio V2 branding. The source is intentionally preserved as a standalone baseline before modularisation.

## Architecture and research

See [design notes](docs/architecture.md) for the mathematical foundations, limitations and roadmap.

## Status

Experimental prototype, not a production asset compiler. Geometry and shaders were validated in the previous development session, including native OpenGL ES renders. The current headless browser cannot initialise WebGL, so a fresh browser screenshot and browser FPS measurements could not be verified. The image above is an actual prior renderer output. No software license has been selected yet.
