# IRIS Render Wiki

## Welcome to the IRIS documentation.

IRIS is a deterministic, physically based light simulator and software renderer written in Zig. It explores an alternative approach to light transport, prioritizing deterministic computation, reproducibility, and physical intuition while maintaining a flexible architecture for different rendering techniques.

This wiki documents the architecture, engineering decisions, mathematical foundations, rendering techniques, and development progress behind IRIS.

---

## What is IRIS?

IRIS is an attempt to rethink how light transport can be represented and simulated in software.

Traditional physically based renderers commonly rely on Monte Carlo integration and stochastic sampling to approximate light transport. IRIS takes a different direction: its primary approach is deterministic, using geometric relationships and mathematical operations to calculate light interactions.

Rather than making stochastic sampling the foundation of the renderer, IRIS aims to establish a deterministic rendering model first, with stochastic techniques remaining a possible complementary approach.

The goal is not simply to produce images, but to develop a rendering system whose underlying computation is understandable, reproducible, and physically motivated.

## Design Philosophy

IRIS is guided by several principles:

- Determinism First: Prioritize predictable and reproducible computation as the foundation of the rendering pipeline.
- Physical Foundation: Model light interactions using geometric and physical principles rather than relying exclusively on artistic approximations.
- Architectural Flexibility: Design subsystems with clear interfaces so that different geometry types, materials, and rendering techniques can coexist.
- Precision Through Representation: Choose representations that preserve the information necessary for the intended simulation.
- Extensibility: Keep the architecture open to future rendering techniques, including stochastic methods, volumetrics, and advanced material models.

## Project Architecture

IRIS is organized around independent subsystems that cooperate to construct and execute a rendering pipeline.

The architecture currently includes foundational components for:

- Mathematical operations and vector types.
- Camera configuration and ray generation.
- Scalar-energy ray representation.
- Scene and light organization.
- Runtime polymorphism through VTables.
- Framebuffer management and image export.
- Logging and subsystem initialization.
- IRIS Scene Descriptor development.

The architecture is being developed incrementally, with geometry intersection and the first complete rendering pipeline forming the immediate development focus.

## Rendering Direction

IRIS follows a deterministic-first development strategy.

The initial renderer focuses on geometric intersection, ray traversal, material interaction, and energy attenuation. This provides a foundation for understanding and testing the rendering model before introducing more advanced techniques.

Future development is expected to explore:

- Triangle and signed distance field (SDF) geometry.
- Projective Ray Tracing (PRT).
- Bézier surfaces and additional geometric representations.
- Reflection, refraction, and material interactions.
- Direct illumination and shadow computation.
- Stochastic path tracing and Monte Carlo sampling.
- Stylized and physically based material models.
- Volumetric light transport.

These are development directions, not claims that every feature is already implemented.

## Documentation

This wiki is organized to explain IRIS from its fundamental concepts to its implementation.

Section| Description
"Introduction" (Introduction)| Project overview, goals, and philosophy.
"Architecture" (Architecture)| Core architecture, subsystems, and interfaces.
"Mathematics" (Mathematics)| Mathematical foundations and geometric operations.
"Rendering Pipeline" (Rendering-Pipeline)| Ray generation, intersections, and rendering execution.
"Physics of Deterministic Light" (Physics-of-Deterministic-Light)| The underlying light transport philosophy.
"Geometry" (Geometry)| Geometric primitives, intersections, and surfaces.
"Materials and Lighting" (Materials-and-Lighting)| Material representation and light interactions.
"Scene Description" (Scene-Description)| IRIS scene representation and descriptor formats.
"Building IRIS" (Building-IRIS)| Development environment, build instructions, and testing.
"Roadmap" (Roadmap)| Development milestones and future directions.

Some documentation sections are still being developed.

## Development Status

Current Stage: Core Renderer Development

IRIS has established its foundational architecture and supporting systems. Development is now moving toward implementing and testing the actual rendering pipeline.

The immediate priorities are:

1. Geometry intersection and ray tracing.
2. Rasterization and Bézier surface experimentation.
3. Render-loop implementation.
4. Material and lighting foundations.
5. First complete scene rendering.

The project is under active development. APIs, architecture, and documentation may evolve as implementation progresses.

## Contributing and Supporting IRIS

IRIS is open source under the Apache License 2.0.

While core source-code contributions and pull requests are not currently being accepted, community participation is welcome.

You can help through:

- Reporting bugs and mathematical inconsistencies.
- Discussing architectural decisions and rendering concepts.
- Reviewing documentation.
- Sharing feedback and suggestions.
- Supporting continued development.

Financial support helps fund development resources, testing infrastructure, hardware upgrades, and the time required to advance the project.

## Support links:

- "GitHub Sponsors" (https://github.com/sponsors/ayndlr)
- Patreon: Coming soon.

About the Author

IRIS is independently developed by Ayn Dlr, with the goal of exploring deterministic light simulation and building a flexible rendering system from the ground up using Zig.

The project is developed through continuous experimentation, mathematical exploration, and incremental engineering.

---

IRIS Render — Exploring deterministic light transport.
