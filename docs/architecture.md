# Design notes

## Goal

A shared botanical growth engine, independent of its output mesh, with editable species genomes and deterministic stochastic variation. The current version uses prescribed architecture and an approximate mechanical model; full functional-structural growth is future work.

## Mathematical foundations

- Parametric developmental grammars and organ placement (L-systems, phyllotaxis).
- Semantic plant graph as a future intermediate representation.
- Resource competition and bud activation for emergent growth.
- Smooth minimum of approximate signed-distance fields for blended major wood junctions; marching tetrahedra for extraction.
- Tapered swept meshes for smaller axes; instanced parametric foliage.
- Beam-inspired sag, scaling approximately with distributed load times length to the fourth power divided by elastic stiffness and second moment of area. The current bounded approximation is not a structural solver.

## References

- Prusinkiewicz and Lindenmayer, *The Algorithmic Beauty of Plants*: https://algorithmicbotany.org/papers/
- Runions et al., *Modeling Trees with a Space Colonization Algorithm*: https://doi.org/10.2312/NPH/NPH07/063-070
- Pałubicki et al., *Self-Organizing Tree Models for Image Synthesis*: https://doi.org/10.1145/1531326.1531364
- Nauber et al., *Parametrization of Biological Assumptions to Simulate Growth of Tree Branching Architectures*: https://doi.org/10.1093/treephys/tpae045
- *Implicit Visualization and Inverse Modeling of Growing Trees*: https://doi.org/10.1111/j.1467-8659.2004.00766.x
- *Interactive Invigoration: Volumetric Modeling of Trees with Strands*: https://storage.googleapis.com/pirk.io/projects/invigoration/index.html
- *Stressful Tree Modeling: Breaking Branches with Strands*: https://storage.googleapis.com/pirk.io/projects/stressful/index.html
- Bailey, *A Generalized Framework for Procedural Generation of Plant Model Geometries*: https://arxiv.org/abs/2512.17966

## Roadmap

1. Preserve this baseline; split growth, genome, geometry, biomechanics, rendering and UI into modules with deterministic tests.
2. Improve bark, collars, knots, scars and age-dependent wood; use local adaptive junction extraction.
3. Introduce light competition, source-sink allocation, tropisms and bud state transitions.
4. Build shared leaf, petal, frond and grass primitives; add contrasting non-tree growth forms.
5. Add physically based materials, hierarchical wind, LOD, mesh optimisation and GLB export.
6. Calibrate species against botanical observations and benchmark morphology, visual fidelity and runtime.

The proposed architecture and parameterisation are an engineering synthesis, not a validated universal botanical model.
