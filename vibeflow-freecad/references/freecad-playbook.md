# FreeCAD Playbook

## Official Entries

This section centralizes official documentation, manuals, tutorials, and source-code entry points; links are not repeated later.
- FreeCAD scripting basics: https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/FreeCAD_Scripting_Basics.md
- Part scripting: https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Part_scripting.md
- Start up and configuration: https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Start_up_and_Configuration.md
- FreeCAD source: https://github.com/FreeCAD/FreeCAD
- Source API documentation: https://freecad.github.io/SourceDoc/

## 1. Backend Positioning

- Software category: geometry modeling / CAD exchange / visual editing
- VibeCAE role: FreeCAD is the geometry backend in VibeCAE for interactive CAD, parametric solids, import repair, and manual editing. It produces traceable CAD assets, but it is not responsible for final mesh quality control.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software is suitable for the physical problem, then generate inputs; do not force a template just because one exists.

### Suitable Uses
- Interactive part modeling, sketch constraints, and PartDesign feature trees.
- Lightweight repair, simplification, and re-export after importing STEP/IGES/BREP/STL.
- Providing STEP/BREP/STL to backends such as Gmsh, Code_Aster, CalculiX, and Elmer.
- Providing user-visible, editable, rebuildable CAD editing capability on the Studio Geometry side.

### Unsuitable or Use with Caution
- Highly reparameterized geometry that does not need interaction; prefer CadQuery.
- Complex industrial reverse-surfacing, assembly constraints, and advanced surface repair; state capability limits first.
- Direct physical-group and boundary-layer mesh generation; hand this to the Gmsh/mesh stage.

## 2. Agent Reading Order

1. User requirements and latest instructions
2. `0-caseDict/caseDict`
3. Current skill's `SKILL.md`
4. This playbook
5. Existing case directories and logs
6. Upstream geometry/mesh manifest
7. Relevant sections of the official documentation

## 3. VibeCAE Standard Directory

Recommended files and directories are listed below. Real projects may extend them, but must not blur the boundary between sources of truth and runtime artifacts.
- `A-geo/freecad.py`
- `A-geo/model.FCStd`
- `A-geo/imports/`
- `A-geo/exports/model.step`
- `A-geo/exports/model.brep`
- `A-geo/exports/model.stl`
- `A-geo/geometry_manifest.json`
- `A-geo/geometry_validation.md`
- `A-geo/logs/freecad.log`

### Source-of-Truth and Artifact Boundaries
- `caseDict` is the source of truth for physics and workflow.
- Input files are execution sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and charts are runtime artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potentials, or templates should be placed in `Ref/` or the current backend's `input/` / `imports/`.

## 4. Toolchain Probe

```bash
FREECAD_CMD="${VIBEFLOW_FREECAD_CMD:-FreeCADCmd}"
"$FREECAD_CMD" --version
"$FREECAD_CMD" A-geo/freecad.py --case "$PWD"
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `Document` | Object container inside FCStd; scripts must save it explicitly. |
| `App object` | Geometry and parameter definition; preferred for headless scripts. |
| `Gui object` | View and interaction state; headless runs must not depend on it. |
| `Part Shape` | OpenCascade BRep, suitable for STEP/BREP. |
| `Mesh Feature` | Triangulated surface, suitable for STL preview. |
| `PartDesign Body` | Single-solid feature tree, suitable for mechanical parts. |
| `Sketcher` | 2D constrained sketch, suitable for later manual editing. |

## 6. caseDict Mapping

| caseDict Semantics | Backend Expression |
|---|---|
| `geometry.parameters` | Script variables, Sketcher constraints, and Part/PartDesign feature parameters |
| `geometry.exports` | STEP/BREP/STL export list |
| `regions` | Object names and solid/shell/face naming records |
| `mesh.inputGeometry` | CAD files passed to Gmsh or other meshing backends |
| `workflowState` | Whether the geometry can enter the mesh stage |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- caseDict fields unsupported by the backend must not be silently ignored; limitations must be written down.
- Derived parameters must state formulas and sources.
- When multiple backends share one case, keep the same physical names.

## 7. Standard Usage Workflow

1. Read geometry intent and units from caseDict.
2. Decide whether FreeCAD is the correct backend.
3. Create a replayable `freecad.py`.
4. Create or open an FCStd document.
5. Manage CAD entities by object name and label.
6. Run recompute and check Shape validity.
7. Export STEP/BREP/STL.
8. Re-import exported files for a sanity check.
9. Write `geometry_manifest.json`.
10. Write `geometry_validation.md`.
11. Write errors and artifacts back to caseDict.
12. Record runtime artifacts, logs, errors, and validation status.
13. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
import argparse
from pathlib import Path
import FreeCAD as App
import Part

parser = argparse.ArgumentParser()
parser.add_argument("--case", default=".")
args, _ = parser.parse_known_args()
case_root = Path(args.case).resolve()
out_dir = case_root / "A-geo" / "exports"
out_dir.mkdir(parents=True, exist_ok=True)

doc = App.newDocument("VibeCAE")
solid = Part.makeBox(1.0, 0.5, 0.2)
obj = doc.addObject("Part::Feature", "solid_main")
obj.Shape = solid
doc.recompute()
assert obj.Shape.isValid()
doc.saveAs(str(case_root / "A-geo" / "model.FCStd"))
Part.export([obj], str(out_dir / "model.step"))
```

This skeleton is only for smoke tests or as a template starting point; before entering real engineering work, physics, boundaries, materials, and outputs must be completed according to caseDict.

## 9. Input-File Writing Rules

1. First write the minimal parseable input, then add physical complexity.
2. Separate modules with clear comments.
3. Preserve field names from caseDict and avoid source-free constants.
4. Split complex inputs into include files or subfiles, but the main entry must be readable at a glance.
5. All paths must be relative to the current case or passed through environment variables.
6. The generator should be idempotent; repeated runs must not damage user-edited inputs.
7. The input file must contain output settings, avoiding runs that finish with no evidence.
8. The input file must contain sufficient logs or monitored quantities.
9. All approximations, defaults, and software limitations must be written into comments or validation.
10. Version-dependent keywords must record the tool version in logs.

## 10. Files and Output

| File/Output | Purpose |
|---|---|
| `model.FCStd` | Manual editing and trace-back |
| `model.step` | Exact CAD exchange |
| `model.brep` | OpenCascade intermediate exchange |
| `model.stl` | Surface preview or CFD surface |
| `geometry_manifest.json` | Object, unit, export, and validation records |
| `geometry_validation.md` | Evidence for entering the meshing stage |

### Output Management Rules
- Always preserve original solver output.
- Place derived charts and CSV files in `D-post` or the current case's `results/`.
- Reference summaries of large files in reports instead of copying the full content.
- Restart files are for continuing runs and are not final-conclusion evidence.
- Post-processing scripts must be able to regenerate all charts from raw results.

## 11. Post-Processing Strategy

1. Parse logs first to confirm whether the run succeeded.
2. Then read structured outputs and generate key curves.
3. Then generate field visualizations or screenshots.
4. Finally generate summary tables and report evidence.
5. If results do not support the user question, return to the run or modeling stage instead of forcing conclusions.

## 12. Common Diagnostic Matrix

| Symptom | Common Cause | Handling |
|---|---|---|
| ImportError: FreeCAD | Not using FreeCAD's bundled Python or module paths are not configured | Switch to toolchain and locate FreeCADCmd. |
| Headless script fails when accessing FreeCADGui | GUI API was called in batch processing | Remove GUI dependency or switch to interactive mode. |
| STEP export is empty | Missing recompute or empty Shape | Run recompute and inspect the object. |
| Boolean failed | Tolerance, tiny edge, coplanarity, or non-solid geometry | Run Booleans step by step and simplify geometry. |
| Downstream boundary is lost | CAD did not save physical groups | Rebuild groups in the mesh stage and save the mapping. |

## 13. FreeCAD Validation Matrix

This section keeps only FreeCAD-specific, executable checks; do not add generic "check logs or outputs" items.

| Dimension | Required Check | Handling on Failure |
|---|---|---|
| Parameter source of truth | Geometry dimensions, constraints, named faces, and export formats come from caseDict or user Ref, not anonymous hard-coding in the script. | Return to caseDict to complete parameters or default assumptions. |
| Document rebuild | The script can create objects from an empty document, recompute, and save FCStd. | Fix object dependencies and recompute order. |
| Topology validity | Before export, check that the shape is valid, closed, and has no obvious self-intersection or empty object. | Fix sketch constraints, Boolean order, or geometry tolerance. |
| Naming stability | Key entities, faces, boundaries, and exported object names are stable for meshing and report references. | Introduce a manifest; do not depend on temporary GUI tree names. |
| Export consistency | STEP is used for CAD/mesh geometry, STL for triangulated preview or surface mesh, with consistent units and coordinate system. | Re-export and record unit/coordinate transforms. |
| Boolean robustness | Boolean fuse/cut/common results are non-empty and have the correct order of magnitude. | Adjust modeling order, gaps, tolerances, or use partitioned export. |
| Mesh handoff | When CFD/FEM is needed, boundary faces or physical regions can be identified downstream. | Add face naming, split-body export, or an intermediate manifest. |
| No GUI dependency | Batch scripts do not depend on manual clicks, and logs show execution paths and errors. | Convert to a repeatable FreeCADCmd script. |

### Validation Order

1. First verify that input files and paths can be read by command-line tools.
2. Then verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum number of steps or minimum time window to confirm there are no syntax, load, or initialization errors.
4. Then inspect the first fatal/error/warning in logs and decide whether it blocks delivery.
5. Finally check that target outputs exist, are non-empty, have clear units, and can be reproduced by post-processing scripts.

## 14. FreeCAD Project Organization

Recommended directories and key files:

```text
A-geo/freecad/build_geometry.py
A-geo/freecad/model.FCStd
A-geo/freecad/exports/
A-geo/freecad/logs/freecad.log
A-geo/geometry_manifest.json
```

Core input/output files:

- `build_geometry.py`
- `model.FCStd`
- `exports/*.step`
- `exports/*.stl`
- `geometry_manifest.json`
- `logs/freecad.log`

Recommended run commands:

- `FreeCADCmd build_geometry.py`
- `python build_geometry.py` (only when FreeCAD Python modules are available)

Organization principles:
- Keep the main entry file short and clear; split long meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user material during regeneration.
- Each run records the command, version, working directory, and core input files in logs or the manifest.

## 15. FreeCAD Modeling Points

### Parameterization

- All user dimensions are centralized and editable.
- Defaults have sources.
- Repeated script runs produce consistent results.

### Geometry Quality

- Shape is valid.
- Boolean results are non-empty.
- Thin or tiny features do not break downstream meshing.

### Export

- STEP/STL/FCStd roles are clearly separated.
- Units and coordinate system are recorded.
- The manifest lists objects, boundaries, and files.

## 16. Task Recipes

### 16.1 Parametric Part Smoke Test

Purpose: confirm that FreeCADCmd, scripts, saving, and export are available.

Method:
1. Create a simple block/cylinder.
2. Save FCStd after recompute.
3. Export STEP and STL.

Acceptance:
- Files exist and are non-empty.
- Shape is valid.

### 16.2 Engineering Part Modeling

Purpose: generate editable CAD from caseDict.

Method:
1. Concentrate key dimensions in the parameter section.
2. Model with Sketcher/PartDesign or the Part API.
3. Name each major feature.

Acceptance:
- The model can rebuild after parameter changes.
- The manifest records dimensions and objects.

### 16.3 Assembly or Multi-Part Geometry

Purpose: generate multiple parts that can be exported independently.

Method:
1. Give each part an independent object and material/region label.
2. Check relative positions and interference.
3. Export assembly STEP and per-part STEP.

Acceptance:
- Downstream tools can identify parts.
- Interference or contact faces are clearly explained.

### 16.4 Boolean Repair

Purpose: handle cuts, fuses, and complex shapes.

Method:
1. Save intermediate shapes first.
2. Execute Booleans step by step and check results.
3. When failure occurs, reduce it to a single feature.

Acceptance:
- The failing feature can be located.
- The final shape is non-empty and boundaries are reasonable.

### 16.5 CFD External-Flow Domain

Purpose: generate a computational domain and fluid region from solid geometry.

Method:
1. Construct the enclosing domain.
2. Cut the solid out of the domain.
3. Name inlet/outlet/wall/symmetry.

Acceptance:
- The fluid domain is closed.
- Boundary names are entered into the manifest.

### 16.6 FEM Geometry Handoff

Purpose: preserve solids, load faces, and constraint faces for structural meshing.

Method:
1. Export high-quality STEP.
2. Write face/body names to the manifest.
3. Simplify small fillets or holes when necessary.

Acceptance:
- The meshing tool can locate load and constraint faces.

### 16.7 Preview Assets

Purpose: generate lightweight STL/PNG for Studio preview.

Method:
1. Record linear/angular deviation when exporting STL.
2. Optionally generate thumbnails.
3. Do not treat low-precision STL as the CAD source of truth.

Acceptance:
- Preview dimensions are consistent with STEP.

### 16.8 Minimal Failure Reproduction

Purpose: locate sketch, Boolean, or export errors.

Method:
1. Keep minimal parameters and the fewest objects.
2. Record the FreeCAD traceback.
3. Save the intermediate FCStd before failure.

Acceptance:
- The same failure is reproduced.
- The cause can be classified as geometry condition, tolerance, or API usage.

## 17. FreeCAD Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnosers for FreeCAD; it does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/`.
- Outputs include the current backend's main entry file, subfiles, run scripts, clean scripts, and metadata.
- The generator must be idempotent: repeated execution on the same caseDict must not change user-edited inputs.
- Unmapped fields must be written as warnings or errors and must not be silently dropped.

### 17.2 Run Wrapper

- `Allrun` or equivalent scripts use only relative paths inside the current case directory.
- Executable commands can be overridden through environment variables, for example `VIBEFLOW_FREECAD_CMD`.
- stdout/stderr must go into `logs/`; long tasks must preserve start, finish, and failure status.
- Smoke-test parameters and production-run parameters are separated, so long jobs do not hide input errors.

### 17.3 Result Parser

- Identify existence, size, modification time, and purpose of `build_geometry.py`.
- Identify existence, size, modification time, and purpose of `model.FCStd`.
- Identify existence, size, modification time, and purpose of `exports/*.step`.
- Identify existence, size, modification time, and purpose of `exports/*.stl`.
- Identify existence, size, modification time, and purpose of `geometry_manifest.json`.
- Identify existence, size, modification time, and purpose of `logs/freecad.log`.
- Write key metrics to `D-post/freecad_summary.csv` or a same-name JSON file.
- On parse failure, record missing files, empty files, format errors, and version incompatibilities.

### 17.4 Diagnostic Classification

- `toolchain.commandMissing`
- `input.syntax`
- `input.reference`
- `meshOrGeometry.mapping`
- `physics.model`
- `numerics.convergence`
- `postprocess.missingOutput`

## 18. Agent Execution Rules

1. Every automatically generated file must be traceable to `0-caseDict/caseDict`, an upstream manifest, or a user-provided `Ref/` file.
2. Run commands must be written into `Allrun` or an equivalent script, not kept only in one-off terminal history.
3. stdout/stderr, versions, run directories, and input-file snapshots must be preserved.
4. On failure, locate the first fatal/error before inferring the root cause from the last log line.
5. Post-processing scripts must regenerate charts from raw output and must not treat manual screenshots as the only evidence.
6. Do not overwrite user-edited inputs; generators write only into the current backend case directory or an explicit generated directory.
7. First judge whether FreeCAD is suitable for the task; do not force it just because a template exists.
8. All FreeCAD-specific defaults must state their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives unclear: return to `vibeflow-case-dict`.
- Geometry or region naming missing: return to the geometry skill.
- Mesh, boundary, marker, group, or set inconsistent: return to the mesh skill.
- Command, library, license, MPI, or runtime environment unavailable: return to the toolchain skill.
- FreeCAD input parse failure: stay in the current skill to fix the input; do not enter reporting.
- Solve failure or nonphysical results: check the physical model, boundaries, materials, time step, mesh, and numerical controls.
- Run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user question: return to run or post-processing to add evidence.

## 20. FreeCAD-Specific Review Checklist

### 20.1 Parameterization

- All user dimensions are centralized and editable.
- Defaults have sources.
- Repeated script runs produce consistent results.

### 20.2 Geometry Quality

- Shape is valid.
- Boolean results are non-empty.
- Thin or tiny features do not break downstream meshing.

### 20.3 Export

- STEP/STL/FCStd roles are clearly separated.
- Units and coordinate system are recorded.
- The manifest lists objects, boundaries, and files.

### 20.9 Run and Results

- The run command can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are non-empty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended Location | Purpose |
|---|---|---|
| Modeling script | `build_geometry.py` | Geometry source of truth |
| Native model | `model.FCStd` | Editable CAD |
| STEP | `exports/*.step` | Downstream CAD/mesh |
| STL | `exports/*.stl` | Preview or surface mesh |
| manifest | `geometry_manifest.json` | Naming and parameter evidence |
| Run script | `Allrun` or equivalent script | Reproducible command |
| Clean script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate charts and tables |

## 22. Agent Self-Check Questions

- Why is this task suitable for FreeCAD rather than another backend?
- Are the unit system, coordinate system, time scale, or nondimensionalization clear?
- Which parameters come from the user, and which come from default assumptions or public sources?
- Can input files be rebuilt from caseDict and the manifest?
- Are boundaries, regions, materials, markers, sets, or groups non-empty and stably named?
- What is the first error/warning in the run log? Does it block delivery?
- Do result files contain the target quantities the user actually cares about?
- Has a minimal smoke test, order-of-magnitude check, or benchmark been run?
- Can post-processing charts be rebuilt by script from raw output?
- Do report conclusions exceed the current evidence?

## 23. Report Delivery Requirements

- State why FreeCAD was selected and what its applicability limits are.
- List input files, versions, commands, and run directories.
- List materials, models, boundaries, initial conditions, units, and mesh/geometry sources.
- Explain solve settings, time-step/iteration controls, and convergence or stability evidence.
- Provide key outputs, charts, tables, and post-processing script paths.
- List failures, warnings, limitations, assumptions, and unverified items.
- Provide reproducible commands.

## 24. Prohibited Actions

- Do not invent keywords, cards, command-line options, or output formats from memory.
- Do not generate formal conclusions without unit systems and boundary meaning.
- Do not treat defaults from a tutorial as engineering parameters already confirmed by the user.
- Do not overwrite user-imported files.
- Do not ignore the first fatal/error.
- Do not treat successful visualization as numerical credibility.
- Do not hide non-convergence, divergence, NaN, negative volume, empty markers, or missing outputs.
- Do not force tasks unsuitable for FreeCAD into a template.

## 25. FreeCAD Delivery Gates

### 25.1 Before Entering Production Run

- Objectives, units, materials, boundaries, and output goals are clear in caseDict.
- The main input file and all include/import files can be resolved from the current case directory.
- Toolchain probing passed, or the unavailable reason has been recorded.
- Geometry/mesh/region/boundary mapping has been checked.
- Output requests cover the quantities needed by the user question.

### 25.2 Before Entering Post-Processing

- The run log exists and the first error has been checked.
- Raw result files exist and are non-empty.
- Key monitored quantities, residuals, energy, reaction forces, flow rates, temperatures, or objective functions can be read.
- Failure or divergence has not been packaged as successful charts.

### 25.3 Before Entering Report

- Charts and tables have units and data sources.
- Conclusions cite input, log, or result evidence.
- Limitations, warnings, and unverified items have been listed.
- Reproducible commands are clear.
- caseDict artifacts and errors are traceable.

### 25.4 Completion Conditions

- FreeCAD inputs, commands, logs, results, and post-processing scripts are complete.
- On exceptions, fallback to caseDict, geometry, mesh, toolchain, run, or postprocess is clear.
- The playbook can independently guide an agent through a minimal reproducible case.
- The delivery can be reviewed by the user instead of relying on verbal explanation.
