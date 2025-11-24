```mermaid

---
config:
  theme: forest
  layout: dagre
---
flowchart TD
 subgraph CRATE_GUI["📦 gui (crate)<br>(Egui integration)"]
        GUI_APP["EguiApp<br>(ui panels, inputs, rendering)"]
  end
 subgraph CRATE_DATA["📦 data<br>(Data structs)"]
        DATA_PLANE["Data, Types"]
  end
 subgraph CRATE_COMMANDS["📦 engine_commands (crate)<br>(Top layer API)"]
        ENGINE_CMD["EngineCommand<br>(enum of actions)"]
  end
 subgraph CRATE_ENGINE["📦 engine (crate)"]
        ENGINE_IF["EngineInterface<br>(trait: execute_command, update_scene, render_frame)"]
        ENGINE["Engine<br>(core orchestrator)"]
  end
 subgraph CRATE_RAYTRACER["📦 raytracer (crate)"]
        RAYTRACER["RayTracer<br>(renderer + WgpuWrapper)<br>update_scene(), render()"]
  end
 subgraph CRATE_PATH["📦 pathtracer (crate)"]
        PATHTRACER["PathTracer<br>(renderer + WgpuWrapper)<br>update_scene(), render()"]
  end
 subgraph CRATE_HW["📦 hw (crate)"]
        WRAPPER["WgpuWrapper<br>(update_uniform(), update_storage(), dispatch_compute(), read_output())"]
  end
    GUI_APP --> ENGINE_CMD
    ENGINE_CMD --> ENGINE_IF
    ENGINE_IF --> ENGINE
    ENGINE --> RAYTRACER & PATHTRACER & DATA_PLANE
    RAYTRACER --> WRAPPER & DATA_PLANE
    PATHTRACER --> WRAPPER & DATA_PLANE
```
