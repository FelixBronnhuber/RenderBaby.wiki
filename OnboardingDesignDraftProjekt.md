## Worauf legen wir unseren Schwerpunkt?

- Performance
  - Massiv Parallel / horizontal skalierbar
    - Rayon crate (CPU)
    - WGPU crate (GPU)
  - (Echtzeit Preview mit Denoiser)
  - Im Browser via WASM (lokale demo oder Deploy via thu webserver (Traub fragen oder selber hosten))
    - https://github.com/emilk/eframe_template
- Blender like UI
  - mit Scene editing
    - Transformation / Translation
    - Material Color Picker / Slider
- RayTracer Features:
  - Texturen
  - Pathtracing
  - Animationen

______________________________________________________________________

## Grobe Architektur skizzieren (Wo sind die größten Building Blöcke und Entkopplungen) als Paketdiagramm o.ä.

!\[[software_projekt_architektur_skizze]\]

______________________________________________________________________

## Welche Dependencies (Rust Cross Plattform Crates)

### Cross Plattform GUI

- `egui`
  - `egui` is an immediate mode GUI library written in Rust. `egui` runs both on the web and natively on Mac, Linux and windows. On the web it is compiled to WebAssembly and rendered with WebGL. Everything you see is rendered as textured triangles. There is no DOM, HTML, JS or CSS. Just Rust. `egui` is designed to be easy to use, portable, and fast.
  - https://www.egui.rs

### (Optional) .obj/.mtl parser

- Selber schreiben, da so effiziente Überführung in unsere eigenen Datenstrukturen möglich
- Zudem kann Herr Lunde alles bewerten was wir selber schreiben

### Image export

- `image-rs/image`
  - https://github.com/image-rs/image

### Logging

- use the native `log` crate in addition with `env-logger`
  - also used already with the `egui` crate
  - extensive logging shouldn't be necessary for this type of program so this will suffice

### Math-Library

- `glam-rs`
  - for 3D/2D game development and Computer Graphics
  - https://docs.rs/glam/latest/glam/#features
- `nalgebra`
  - most likely too complicated and mainly for scientific computing
  - https://nalgebra.rs/docs/user_guide/getting_started

### Crates für gewählten Schwerpunkt (Bspw. für GPU / OpenGL bindings oder MP Rayon etc.)

- `egui` for cross platform GUI with `WASM` support
- `glam-rs` for SIMD parallelism
- `rayon` for multithreaded parallelism

_Pathtracer:_

- Can be added as an additional engine (implement decoupling for render engine) if there is time in the end
- Is not too different from the raytracer implementation so lots of code can be reused
- See: \[[Architectural Evolution of a Renderer - From Whitted-Style Ray Tracing to Physically-Based Path Tracing in Rust]\]

______________________________________________________________________

## Vorüberlegung zum Testen und GitHub CI und Dokumentation

## CI

- Follow this repo / copy their pipeline skripts
  - https://github.com/Nicolas-Ferre/rust-example

### Testing & Docs

- Unit-Tests
  - https://doc.rust-lang.org/rust-by-example/testing.html
- Documentation
  - https://doc.rust-lang.org/rust-by-example/meta/doc.html

______________________________________________________________________

## Vorschläge zu Expert-Teams (Bspw. GUI-Team, CI-Team, etc.)

Zum Start, dann flexibles Wechseln nach Bedarf:

- Control-Plane (GUI)
  - Rafael
  - Paul
  - Tom
- Data-Plane & Integration
  - Michael
  - Jannis
  - Raghad
- Computational-Plane
  - Sven
  - Felix

______________________________________________________________________

## Gute Quellen

- Bücher Reihe:
  - Ray Tracing in One Weekend / The Next Week / The Rest of your Life
  - https://raytracing.github.io
- Game Math (Linear Algebra for CG and Game Engines)
  - https://gamemath.com
- Youtube CS Raytracer / Pathtracer Kurs
  - https://www.cg.tuwien.ac.at/courses/Rendering/VU.SS2019.html
