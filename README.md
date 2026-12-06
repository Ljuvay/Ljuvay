# Dylan Kauffman

Computer science student at Clemson University (B.S., expected May 2027, minor in mathematics). I work primarily in C++ on computer graphics, real-time rendering, and physically based simulation, with particular interests in rendering systems, light transport, and physically based methods.

[Email](mailto:dckauff@clemson.edu) · [YouTube dev logs](https://www.youtube.com/@Luvayy/featured)

### What I'm Up To

- Building TEngine, a custom C++/OpenGL rendering and game engine
- Studying real-time rendering through an independent study
- Taking graduate coursework in computer graphics and physically based visual effects
- Undergraduate researcher at [DevLab@Clemson](https://clemsondevlab.com/), studying AI-assisted software development and developer tooling
- Teaching assistant for CPSC 1020

### Projects

#### TEngine: Real-Time Rendering Engine

<img width="500" alt="TEngine rendering textured terrain" src="resources/TEngine.gif" />

A personal project: a custom C++/OpenGL engine with a forward rendering pipeline, Blinn-Phong lighting, shadow mapping, and chunk-based terrain with height-based texture blending.

[Code](https://github.com/Ljuvay/TEngine) · [Dev logs](https://www.youtube.com/@Luvayy/featured)
<!--
#### Rain Engine: Physically Based Rendering

<img width="500" alt="Wet and dry lion statue rendering" src="resources/Lions.png" />

A C++/OpenGL rendering project focused on wet-surface materials. Implements Cook-Torrance PBR with GGX distribution, Smith geometry, Schlick Fresnel, normal mapping, ambient occlusion, and a real-time ImGui scene editor. Includes a thin-film approximation for wet surfaces.

[Code](https://github.com/Ljuvay/Rain-Engine)
-->
#### Pragma-Engine: Multithreaded SDF Ray Marcher

<a href="resources/MandelBulb.mp4">
  <img width="500" alt="Mandelbulb fractal rendered with Pragma-Engine" src="resources/MandelBulb.gif" />
</a>

A C++17 CPU ray marcher for signed distance field scenes, featuring procedural fractals, depth-based shading, and tiled multithreaded rendering. Explores CPU parallelization through dynamic work distribution across worker threads.

[Code](https://github.com/Ljuvay/Pragma-Engine) · [Mandelbulb video](resources/MandelBulb.mp4)

#### SDF & Level-Set Rendering (Graduate Coursework)

<img width="500" alt="Christmas volumetric scene rendered with PBVE ray marcher" src="resources/christmas.gif" />

A project from my graduate Physically Based Visual Effects course: a CPU ray marcher combining SDF primitives and mesh-derived level sets through CSG, with procedural noise, volumetric effects, and OpenMP parallelization.

[Code](https://github.com/Ljuvay/CPSC-8190-PBVE)

#### Physics Simulation (Coursework, Spring 2026)

<img width="500" alt="Flocking simulation" src="resources/flocking.gif" />

A collection of C++/OpenGL simulation projects developed for Clemson's CPSC 4190, Physical Modeling and Animation. I built my own engine and supporting infrastructure rather than relying on the provided starter framework. Projects explore particle motion, SPH, soft-body and rigid-body dynamics, flocking, and coupled rigid-soft-body simulation.

Some implementations contain physical inaccuracies and are best viewed as learning experiments rather than validated physical models.

[Code](https://github.com/Ljuvay/CPSC-4190-Physical-Modeling)
