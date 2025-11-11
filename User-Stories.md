This document was the product of the second planning meeting on: `17.10.25`

## User Stories

Meaning of User-Story checkboxes:
- [x] Listed as required or optional (nice to have) by customer
- [ ] Completely optional

### General Architecture (relevant for *tasks*):

- Control-Plane
    - GUI, TUI
- Data-Plane
    - Data-Structures
    - OBJ/MTL-Parsing
- Computational-Plane
    - Renderer

### Relevant for Milestone "MVP Foundation Established"

*With tasks as sub-items*

- [ ] As a user I want to start the app as a windowed application
    - Integrate `egui` as a dependency
    - Write an application loop for `egui`
    - Start a window with `egui`
    - Start and bind the internal layered architecture planes
    - Define interfaces for inter-layer communication
- [x] As a user I want to render speheres (no mesh)
    - Model a sphere and sphere generalization
    - Integrate `wgpu` as a dependency
    - Integrate `wgpu` into the application loop and computational-plane
- [x] As a user I want to view my rendered images
    - Add a pixel-buffer via `egui` to view the result of the renderer
    - (Add a render button which invokes the render and writes back the result
      into the texture buffer of `egiu`
- [x] As a user I want a preview of the scene render
    - Automatically invoke the renderer and write back the result into the
      texture-buffer of `egui`
- [x] As a user I want to natively run the app on Windows 10/11
    - Ensure that the application runs window and do necessary steps
- [x] As a user I want to easily set the cameras point of view
    - Add a slider to the `egui-window` for camera FOV control
    - Add FOV parameter to renderer in computational-plane
    - Model FOV parameter control in data-plane

### Relevant for MVP

- [x] As a user I want to render a SSF using a form of raytracing
- [x] As a user I want to import any common obj file (3d model) into the software
- [x] As a user I want to export the current rendered image as a common image format
- [x] As a user I want to import a standartized scene file (SSF)
- [ ] As a user I want to use the app in headless (no-gui cli) mode
- [ ] As a user I want to see the logs of the app for troubleshooting
- [x] As a user I want to add and configure one (ore more) light sources to illuminate my scene
- [ ] As a user I want to save the rendered image to a path
- [x] As a user I want the render to be somewhat hardware agnostic (external
   GPU not necessary, reasonable RAM usage <= 8GB)

### Not relevant for MVP

- [x] As a user I don't want to see sharp edges for the polygons (phong-shading)
- [ ] As a user I want a user friendly UI and UX
- [ ] As a user I want to manipulate scene objects translation and transformation
- [ ] As a user I want to undo and redo my actions in the app
- [ ] As a user I want to save my changes to the scene back to the SSF
- [ ] As a user I want to use the wasd-Keys etc. to move the camera around
- [ ] As a user I want short wait times between renders
- [x] As a user I want a fast preview that gets more detailed over time
- [ ] As a user I want to view all members of a scene in a hierarchical format (scene graph)
- [ ] As a user I want to be able to configure the resolution of the rendered image
- [ ] As a user I want to be able to configure the degree of detail to the renderer
- [ ] As a user I don't want to loose my progress in the case of an error (autosaved backups) 
- [ ] As a user I want to to move the UI panels around to my liking
- [ ] As a user I want to to swtich the UI between light and dark mode
- [ ] As a user I want to have keyboard shortcuts for common actions
- [ ] As a user I want to have a node based material compositor
- [ ] As a user I want to drag and drop files to import
- [ ] As a user I want to composit the rendered image and do basic color garding, contrast etc.
- [ ] As a user I want to switch the language of the app (localization)
- [ ] As a user I want to hide unused scene objects
- [ ] As a user I want to do batched rendering via the headless mode
  (for animations and automating rendering of multiple scenes)
- [ ] As a user I want to configure the log-level for the log-viewer
- [ ] As a user I want to reset the parameters for scene objects to their defaults
  (e.g. 0-origin coordinates)
- [ ] As a user I want to have a list of previously rendered images
- [x] As a user I want to render textured mtl objects
- [ ] As a user I want to easily install the software
- [ ] As a user I want good documentation for using the software
- [ ] As a user I want to natively run the app on Ubuntu24
- [ ] As a user I want to natively run the app on MacOS Tahoe
- [ ] As a user I want to run the app in a modern Browser via wasm/wgpu
