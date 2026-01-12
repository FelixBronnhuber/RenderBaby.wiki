## Weekly 12/01/2026

### Control

- Rafael
  - iterative render
  - save as and save button

### Scene

- Michael
  - rotation and translation bug fix

- Jannis
  - rscn import
  - added functions for save as and save button
  - scene import bugfixes

### Engine

- Sven
  - iterative render
  - refactoring

- Paul
  - benchmarking planning

- Tom (absent)
  - added documentation structure

______________________________________________________________________

## Sprint 4 (extended) Weekly 02/01/2026 and 05/01/2026

### Control

- Rafael

### Scene

- Michael
  - Rendercontext updating and refactoring

- Jannis
  - JSON validation using Schema when importing
  - Scene export finished

### Engine

- Felix
  - texture mapping
  - added fixtures
  - updated material
  - increased performance

- Sven

- Paul
  - Point lights

- Tom
  - Introduced to shader
______________________________________________________________________

## Sprint 4 Weekly 22/12/2025

### Control

- Rafael (absent)
  - 

### Scene

- Michael
  - JSONable struct interface
  - Mesh geometries (replaces trie geometries)
  - Scene tests

- Jannis
  - Scene Import finished
  - Mesh geometries (replaces trie geometries)

### Render
- Felix (absent)
  -  

- Sven
  - Renderer uses Material on spheres and triangles
  - Metallic reflections

- Paul
  - Improved shadow generation
  - Pointlight: light generation
  - Light color and intensity impacts

- Tom 
  - BVH implementation finished (with Sven's feedback)
______________________________________________________________________

## Sprint 4 Weekly 15/12/2025

### Control

- Rafael
  - Delete and archive remote branches (Script)
  - Enhance GitHooks and CI filter
  - CPLANE split in modes (CLI & GUI)
  - GUI startscreen (import scene, default scene,...)
  - GUI reconstruction (MVC --> MV)
  - FrameBuffer (and FrameProvider)

### Scene

- Michael
  - Structs/Functions for CPLANE (FrameBuffer)
  - Adjust Scene to scene-standard by committee (translations: FOV, ...)

- Jannis
  - Mesh data structure
  - Work on Scene Import

### Render
- Felix
  - Preparation steps: JSON validation (libs, examples) 

- Sven
  - ProgressiveFrameProvider (provides frames for itarable rendering)

- Paul
  - Implementing Point-Light for Engine Plane
  - Shadow generation function for light from Point-Light

- Tom (absent)
  - Work on BVH (Bounding volume hierarchy)
______________________________________________________________________

## Sprint 3 Weekly 08/12/2025

### Control

- Rafael
  - CLI implemented
  - Changes to Event Handling
  - Added synchronous and threaded call for Event Handler

- Tom 
  - FileDialog for the implemented Image Export

### Scene

- Felix
  - CRUD style Scene

- Michael
  - Access Camera
  - Geometrical Rotation, Translation, Transformation

- Paul
  - Implemented Image Export

- Jannis
  - .obj Parser implemented
  - .mtl Parser implemented

### Render

- Sven
  - Added diffuse shading
  - Added Ground Plane
  - completed moveable camera

### Other

- Felix
  - added obj objects
  - CargoDocs
  - Fixed CI

- Michael
  - Wiki Contribution Page

______________________________________________________________________

## Sprint 3 Weekly 1/12/2025

### Control
- Tom

  - Created .json Viewer GUI element

- Rafael

  - Isolated View out of the MVC
  - Logging is now being put into LogViewer in GUI

### Scene
- Jannis
  - First version of own .obj Parser is online
- Paul
  - Export .png function created
- Rafael
  - Command Stack implemented
- Michael
  - [Removed warnings](https://github.com/FelixBronnhuber/RenderBaby/issues/185)
  - [Refactor of Scene Plane](https://github.com/FelixBronnhuber/RenderBaby/issues/157)
  - [Doc Comments for Scene Module](https://github.com/FelixBronnhuber/RenderBaby/issues/158)
  - Started: [Logging in scene](https://github.com/FelixBronnhuber/RenderBaby/issues/159)

### Engine
- Sven
  - Prototype for how to adjust camera position and angle

### Other
- Felix
  - Overall Refactor
  - Fix master branch so CI works again
- Rafael
  - Fixed CI so that deleted files aren't being checked for formatting
  - Updated Git Hooks

## Sprint 2 Weekly 24/11/2025

### Control

-

### Scene

-

### Render

-

### Other

- Ci make...
- Ci git hooks

______________________________________________________________________

## Sprint 2 Weekly 17/11/2025

- sprint-01 branch closes on 18/11 15:00 or earlier if warranted

  - waiting for:
    - fov-slider
    - (cplane usage of dplane)

- Felix

  - made first poster design

- Rafael

  - removed team labels and added team tags
    - tasks can be ordered by team now

### Control

- Paul

  - auto sized image displaying
  - added panels to leave space for future GUI elements
    - log view toggle

- Tom

  - figma design
  - (fov slider, shortly after meeting)

- Rafael

  - added mutex pipeline between View and Controller
  - adapted render button to MVC pattern

### Scene

- Michael
  - [refactoring: Refactor into new, independent crates](https://github.com/FelixBronnhuber/RenderBaby/issues/101)
  - till wednesday:[Prepare scene model for scene file import](https://github.com/FelixBronnhuber/RenderBaby/issues/85)
- Jannis
  - obj parser
    - basic functionalities available
    - can read material

### Render

- Felix & Sven
  - refactoring
    - crate structure
      - engine-main and engine-config crates as interface for DPlane
    - builder pattern "RenderConfigBuilder"
      - builds "RenderConfig"
      - -> e.g. append spheres and camera
    - design pattern page on wiki

______________________________________________________________________

## Sprint 1 Weekly 10/11/2025

### Control

- Finalized new MVC structure
  - most importantly: ViewListener is different based on Event enums
  - works only with eframe for now
- Started coordination with Data-Plane
  - concepts for an interface that the Model part can use

### Scene

- Finished: First [working version of scene](https://github.com/users/FelixBronnhuber/projects/2/views/1?pane=issue&itemId=136615608&issue=FelixBronnhuber%7CRenderBaby%7C58), offering a first version of the interface
- started working on [Adaption to the render engine interface](https://github.com/FelixBronnhuber/RenderBaby/issues/56)

### Render

- Refactoring, Parametrization

______________________________________________________________________

## Sprint 1 Weekly 03/11/2025

### Control

- Proof of concept for different UI elements
  - scene graph
  - dark mode
  - setting sliders & input fields, ...
- First MVC concepts

### Scene

- Combination of prototypes
- first steps for obj-import
- next step: Interface design with gui team

### Render

- Refactored plane
- Integrated Sphere Visualization in refactored version

______________________________________________________________________

## Sprint 0 Weekly 23/10/2025

> [!Note]
> New Meeting on Mondays ~15:00 since Jannis can not attend on Thursdays

### Control Plane

- Paul
  - Tutorial: Start a Window with `egui` research
  - Prototype: pixelbuffer to display vec<u8> images
- Tom
  - Add `egui` as dependency
  - Created window (proof of concept hacked)
  - Example GUI Layout
  - Mock Objects like sphere
- Rafael
  - Suggested MVC Architecture for GUI
  - Proof of concept example for MVC with `egui` in Rust
  - Future: Add example project vor MVC / template documentation as Markdown and Mermaid for UML

> [!TODO]
> Add new git repo for markdown + mermaid documentations like sprint notes etc.

### Data(Scene)-Plane

- Michael
  - Sketch UML Class Model of Scene Strucuture
    - Command Pattern for `SceneActions` (uses `SceneObjects::translate` for example)
    - Allows for `UndoRedoStack`
    - Mock Objects like sphere

### Computational-Plane

- Fully integrated `wgpu`
- Able to execute compute shader and communicate via gpu-buffer
  - Example checkerboard shader with adjustable tile size at runtime
- Needs refactoring
- Next step: Render basic spheres

______________________________________________________________________

## Sprint X Weekly 00/00/2025

### Control

-

### Scene

-

### Render

-

______________________________________________________________________
