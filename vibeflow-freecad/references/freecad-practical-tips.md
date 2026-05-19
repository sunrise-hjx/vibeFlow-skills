# FreeCAD Knowledge Base and Practical Tips

Positioning: a parametric CAD and geometry-preparation backend that serves editable VibeCAE geometry, STEP/STL export, and downstream meshing handoff.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Suitable for parametric parts, assembly simplification, CAD import repair, computational-domain construction, and STEP/STL asset output.
- FreeCADCmd batch processing is the main automation path; the GUI is mainly for manual editing and inspection.
- Not suitable for treating topology names as stable boundary IDs; an additional manifest is needed.

## Object and File Model

| Item | Description |
|---|---|
| Document/Object | FreeCAD document and object tree. |
| Part Shape | Geometry-kernel object, the basis for Booleans and export. |
| Sketch/Constraint | Parametric sketches and constraints. |
| FCStd | Editable native model. |
| STEP/STL | CAD/mesh handoff and preview formats. |

## Key Concepts and Terms

- FreeCAD topology naming can drift as parameters change, so named faces need an additional strategy.
- STEP is the CAD source of truth, while STL is a triangulated artifact.
- Boolean operations are sensitive to coplanarity, zero thickness, tiny edges, and tolerance.
- The order of `recompute()` affects object state and export results.
- Headless automation should avoid depending on `FreeCADGui`.
- Check bbox, volume, closure, and units before export.

## Modeling and Solve Judgment

- For complex geometry, validate features separately before the final fuse/cut.
- CFD computational domains should preferably name inlet/outlet/wall/farfield independently.
- FEM load and constraint faces should not rely only on visual selection; they should be recorded in the manifest.
- If a Boolean fails, save the minimal shapes involved in that Boolean.
- Do not directly overwrite user-imported FCStd/STEP files; save automatic artifacts separately.

## Common Failure Modes

| Item | Description |
|---|---|
| boolean result empty | Coplanarity, zero thickness, tolerance, or object-order issue. |
| shape invalid | Sketch constraints, Boolean operation, self-intersection, or degenerate edge. |
| wrong exported size | Unit or coordinate-transform error. |
| downstream boundary missing | Topology-name drift or missing manifest. |
| FreeCADCmd fails | Script depends on GUI or environment lacks a module. |

## Adapter / Generator Design Points

- Organize the modeler as a feature pipeline; each step outputs object name, bbox, volume, and status.
- The manifest records parameters, objects, exported files, named boundaries, units, and coordinate system.
- Automatically save the minimal failing FCStd/STEP when a Boolean fails.
- Isolate version differences behind an API compatibility layer.
- Manage preview assets separately from real CAD assets.

## Official Resources

- [FreeCAD documentation](https://wiki.freecad.org/Documentation)
- [Power users hub](https://wiki.freecad.org/Power_users_hub)
- [Part scripting](https://wiki.freecad.org/Part_scripting)
