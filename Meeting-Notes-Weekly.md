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

---

## Sprint 1 Weekly 03/11/2025
### Control
* Proof of concept for different UI elements
    * scene graph
    * dark mode
    * setting sliders & input fields, ...
* First MVC concepts
### Scene
* Combination of prototypes
* first steps for obj-import
* next step: Interface design with gui team
### Render
* Refactored plane
* Integrated Sphere Visualization in refactored version

---

## Sprint 1 Weekly 10/11/2025
### Control
* Finalized new MVC structure
    * most importantly: ViewListener is different based on Event enums
    * works only with eframe for now
* Started coordination with Data-Plane
    * concepts for an interface that the Model part can use
### Scene
* Finished: First [working version of scene](https://github.com/users/FelixBronnhuber/projects/2/views/1?pane=issue&itemId=136615608&issue=FelixBronnhuber%7CRenderBaby%7C58), offering a first version of the interface
* started working on [Adaption to the render engine interface](https://github.com/FelixBronnhuber/RenderBaby/issues/56)
### Render
*

---

## Sprint 2 Weekly 17/11/2025
### Control
*
### Scene
* 
### Render
*

---

## Sprint X Weekly 00/00/2025
### Control
*
### Scene
* 
### Render
*
