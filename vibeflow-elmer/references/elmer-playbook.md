# Elmer Playbook

## Official Resources

This section centralizes official documentation, manuals, tutorials, and source entry points; links are not repeated later.
- Documentation portal: https://www.elmerfem.org/blog/documentation/
- Solver Manual: https://www.nic.funet.fi/pub/sci/physics/elmer/doc/ElmerSolverManual.pdf
- Models Manual: https://www.nic.funet.fi/pub/sci/physics/elmer/doc/ElmerModelsManual.pdf
- GitHub: https://github.com/ElmerCSC/elmerfem

## 1. Backend Positioning

- Software category: FEM multiphysics / thermal / structural / electromagnetic / fluid.
- VibeCAE role: Elmer is VibeCAE's engineering multiphysics FEM backend, suitable for thermal, structural, electromagnetic, fluid, and coupled problems. The core tools and artifacts are ElmerGrid, `case.sif`, and ElmerSolver.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software fits the physical problem, then generate input; do not force-fit a template simply because it exists.

### Suitable Uses
- Heat conduction, structures, electromagnetics, Poisson, and Navier-Stokes.
- Multiphysics coupling and engineering FEM.
- Conversion from Gmsh/UNV/MED to Elmer mesh.

### Unsuitable or Use with Care
- Explicit impact and collision.
- Very small structural cases that only need a quick calculation.
- Custom weak-form research without an engineering solver need.

## 2. Agent Reading Order

1. User requirements and latest instructions.
2. `0-caseDict/caseDict`.
3. The current skill's `SKILL.md`.
4. This playbook.
5. Existing case directories and logs.
6. Upstream geometry/mesh manifests.
7. Relevant chapters of the official documentation.

## 3. VibeCAE Standard Directory

Recommended files and directories are listed below. Real projects may extend them, but should not change the boundary between sources of truth and run artifacts.
- `C-run/elmer/case-1/case.sif`
- `C-run/elmer/case-1/mesh/`
- `C-run/elmer/case-1/logs/`
- `C-run/elmer/case-1/results/`
- `D-post/elmer_postprocess.py`

### Source-of-Truth and Artifact Boundary
- `caseDict` is the source of truth for physics and workflow.
- Input files are executable sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and figures are run artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potential functions, or templates should be placed in `Ref/` or the current backend's `input/`/`imports/`.

## 4. Toolchain Probe

```bash
ElmerGrid -h
ElmerSolver -h
ElmerGrid 14 2 mesh.msh -out mesh
ElmerSolver case.sif
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `Header` | Mesh path. |
| `Simulation` | Global control. |
| `Body` | Binding from body to equation/material. |
| `Equation` | Activates solvers. |
| `Solver` | Equation solver. |
| `Material` | Material. |
| `Boundary Condition` | Boundary. |

## 6. caseDict Mapping

| caseDict semantics | Backend expression |
|---|---|
| `mesh` | ElmerGrid `mesh/` |
| `regions` | `Body` / `Target Bodies` |
| `boundaries` | `Boundary Condition` / `Target Boundaries` |
| `materials` | `Material` |
| `physics` | `Equation` / `Solver` |
| `outputs` | `ResultOutputSolver` / result |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- Unsupported caseDict fields must not be silently ignored; write them into limitations.
- Derived parameters must state their formula and source.
- When multiple backends share the same case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Convert the mesh.
2. Record body/boundary IDs.
3. Generate `case.sif`.
4. Set `Simulation`.
5. Define `Body`.
6. Define `Equation` and `Solver`.
7. Define `Material`.
8. Define boundary conditions.
9. Run ElmerSolver.
10. Post-process result/VTU files.
11. Record run artifacts, logs, errors, and validation status.
12. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
Header
  Mesh DB "." "mesh"
End

Simulation
  Max Output Level = 5
  Coordinate System = Cartesian
  Simulation Type = Steady state
  Output File = "case.result"
End

Body 1
  Target Bodies(1) = 1
  Equation = 1
  Material = 1
End
```

This skeleton is only for smoke tests or as a template starting point. Before entering real engineering work, complete physics, boundaries, materials, and outputs according to caseDict.

## 9. Input File Writing Rules

1. Write the smallest parseable input first, then add physical complexity.
2. Separate modules with clear comments.
3. Preserve field names from caseDict; avoid turning them into constants with no source.
4. Split complex inputs into include files or subfiles, but keep the main entry readable at a glance.
5. Paths must be relative to the current case or passed through environment variables.
6. Generators should be idempotent; repeated runs must not destroy user manual input.
7. Input files must contain output settings so the run does not finish without evidence.
8. Input files must contain enough logs or monitored quantities.
9. Write all approximations, defaults, and software limitations into comments or validation notes.
10. For version-dependent keywords, record the tool version in logs.

## 10. Files and Outputs

| File/output | Purpose |
|---|---|
| `case.result` | Elmer results |
| `*.vtu` | ParaView output |
| `logs/elmer.log` | Solver log |
| `mesh_mapping.md` | ID mapping |
| `SaveScalars` | Scalar output |

### Output Management Rules
- Always preserve raw solver output.
- Place derived figures and CSV files in `D-post` or the current case's `results/`.
- Reference summaries of large files in reports; do not copy them in full.
- Restart files are for continuing runs, not final conclusion evidence.
- Post-processing scripts must regenerate every figure from raw results.

## 11. Post-Processing Strategy

1. Parse logs first to confirm whether the run succeeded.
2. Then read structured outputs and generate key curves.
3. Then generate field visualizations or screenshots.
4. Finally generate summary tables and report evidence.
5. If results cannot answer the user's question, return to the run or modeling stage instead of forcing conclusions.

## 12. Common Diagnostic Matrix

| Symptom | Common cause | Handling |
|---|---|---|
| boundary not found | IDs changed | Check mesh files. |
| solver not found | Wrong `Procedure` name | Check the Models Manual. |
| linear fail | Constraint, material, or mesh issue | Check for singularity. |
| nonlinear fail | Step size too large or coupling too strong | Reduce step size. |
| missing output field | Insufficient ResultOutput configuration | Add output solver/settings. |

## 13. Elmer Validation Matrix

This section keeps only Elmer-specific executable checks; do not add vague "check logs or outputs" items here.

| Dimension | Required check | Handling on failure |
|---|---|---|
| SIF structure | `Header`, `Simulation`, `Constants`, `Body`, `Material`, `Equation`, `Solver`, and `Boundary Condition` relationships are complete in `case.sif`. | Add missing blocks; do not only change the Solver name. |
| mesh directory | `mesh.header/nodes/elements/boundary` exist, and Body/Boundary IDs match SIF references. | Return to ElmerGrid conversion or the mesh skill to fix IDs. |
| equation binding | Every Body binds the corresponding solver and material through `Equation = n` and `Material = n`. | Fix the Body block; avoid defining materials or equations that are never used. |
| boundary IDs | `Target Boundaries` in `Boundary Condition` match IDs in `mesh.boundary`. | Return to mesh boundary mapping; do not guess IDs. |
| solver modules | `Procedure`, variable names, DOFs, and linear/nonlinear settings correspond to the physical field. | Check procedure loading errors in ElmerSolver logs. |
| convergence | Residuals, nonlinear iterations, and linear iterations for every solver show reasonable decrease or completion marks. | Adjust nonlinear iterations, linear solver, relaxation, or time step. |
| coupling order | Solver order and variable transfer are clear for thermal-fluid-solid-electromagnetic multiphysics cases. | Validate single-physics subproblems first, then restore coupling. |
| output | VTU/result files contain target variables such as temperature, velocity, pressure, displacement, or electric potential. | Add `ResultOutputSolver` or save settings. |

### Validation Order

1. First verify that input files and paths can be read by the command-line tool.
2. Then verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum steps or minimum time window and confirm no syntax, loading, or initialization errors occur.
4. Then inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are nonempty, have clear units, and can be reproduced by post-processing scripts.

## 14. Elmer Project Organization

Recommended directories and key files:

```text
C-run/elmer/case-1/case.sif
C-run/elmer/case-1/mesh/
C-run/elmer/case-1/logs/elmer.log
C-run/elmer/case-1/results/
D-post/elmer_postprocess.py
```

Core input/output files:

- `case.sif`
- `mesh/mesh.header`
- `mesh/mesh.nodes`
- `mesh/mesh.elements`
- `mesh/mesh.boundary`
- `case.result`
- `*.vtu`

Recommended run commands:

- `ElmerSolver case.sif`
- `ElmerGrid <format> 2 input -out mesh`

Organization principles:
- Keep the main entry file short and clear; split large meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user material on regeneration.
- For every run, record the command, version, working directory, and core input files in logs or a manifest.

## 15. Elmer Modeling Points

### SIF File

- Block IDs are not duplicated.
- Body/Material/Equation/Solver references all exist.
- `Procedure` names match installed modules.

### Multiphysics Coupling

- Variable names are consistent.
- Solver order is explicit.
- Single-physics subproblems have been validated.

### Output

- VTU contains target variables.
- Time-series files can be read by scripts.
- ParaView can open results directly.

## 16. Task Recipes

### 16.1 Heat-Conduction Smoke Test

Purpose: validate SIF, mesh, and ElmerSolver.

Method:
1. Use a simple block mesh.
2. Prescribe temperature on one boundary and heat flux or convection on another.
3. Use HeatSolver and output VTU.

Acceptance:
- Temperature stays within the boundary range.
- Logs contain no procedure or boundary errors.

### 16.2 Incompressible Flow

Purpose: compute velocity, pressure, and pressure drop.

Method:
1. Define the Navier-Stokes solver.
2. Set inlet velocity, outlet pressure, and no-slip walls.
3. Configure steady/transient control and the linear solver.

Acceptance:
- Mass flow rate is approximately conserved.
- Pressure and velocity fields have no obvious nonphysical oscillation.

### 16.3 Linear-Elastic Structure

Purpose: compute displacement and stress.

Method:
1. Bind the Body to the Elasticity solver and material.
2. Fix support boundaries and apply loads or displacements.
3. Output displacement and stress-related variables.

Acceptance:
- Displacement direction is reasonable.
- Support reaction and external load are of the same order.

### 16.4 Thermo-Structural Coupling

Purpose: temperature-driven thermal expansion.

Method:
1. Validate HeatSolver independently first.
2. Then pass the temperature variable to the structural solver.
3. Add thermal-expansion parameters to materials.

Acceptance:
- Free expansion has low stress; constrained expansion produces reaction force.

### 16.5 Electric Potential/Current

Purpose: compute electric potential, field strength, or Joule-heating preprocessing.

Method:
1. Define electrical-conductivity material.
2. Prescribe electric potential or current at electrode boundaries.
3. Output potential and derived quantities.

Acceptance:
- Potential range is consistent with boundaries.
- Total-current direction is reasonable.

### 16.6 Transient Analysis

Purpose: compute time response.

Method:
1. Set Simulation to transient.
2. Configure TimeStep Sizes and Intervals.
3. Output time series.

Acceptance:
- Time steps cover the target time window.
- Key quantities vary continuously.

### 16.7 Mesh Conversion

Purpose: convert from Gmsh/UNV to Elmer mesh.

Method:
1. Run ElmerGrid conversion.
2. Check the boundary ID table.
3. Write ID mapping back to case notes.

Acceptance:
- IDs referenced by SIF match `mesh.boundary`.

### 16.8 Minimal Failure Reproduction

Purpose: localize SIF, boundary ID, or solver-setting errors.

Method:
1. Keep one Body, one Solver, and the fewest boundaries.
2. Preserve the mesh that triggers the same log error.
3. Record the first ElmerSolver error.

Acceptance:
- The error is reproducible and root-cause class is clear.

## 17. Elmer Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnosers for Elmer, not modifying the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/` files.
- Outputs are the backend main entry file, subfiles, run script, clean script, and metadata.
- The generator must be idempotent: repeated execution with the same caseDict does not change user manual input.
- Unmapped fields must be written into warnings or errors and must not be silently dropped.

### 17.2 Run Wrapper

- `Allrun` or an equivalent script uses only relative paths inside the current case directory.
- Executable commands can be overridden through environment variables, for example `VIBEFLOW_ELMER_SOLVER`.
- stdout/stderr must go to `logs/`; long tasks should preserve start, end, and failure status.
- Smoke-test and formal-run parameters are separated so long tasks do not hide input errors.

### 17.3 Result Parser

- Identify the existence, size, modification time, and purpose of `case.sif`.
- Identify the existence, size, modification time, and purpose of `mesh/mesh.header`.
- Identify the existence, size, modification time, and purpose of `mesh/mesh.nodes`.
- Identify the existence, size, modification time, and purpose of `mesh/mesh.elements`.
- Identify the existence, size, modification time, and purpose of `mesh/mesh.boundary`.
- Identify the existence, size, modification time, and purpose of `case.result`.
- Write key metrics to `D-post/elmer_summary.csv` or a same-name JSON file.
- On parsing failure, record missing files, empty files, format errors, and version incompatibility.

### 17.4 Diagnostic Classes

- `toolchain.commandMissing`
- `input.syntax`
- `input.reference`
- `meshOrGeometry.mapping`
- `physics.model`
- `numerics.convergence`
- `postprocess.missingOutput`

## 18. Agent Execution Rules

1. Every auto-generated file must trace to `0-caseDict/caseDict`, an upstream manifest, or a user-provided `Ref/` file.
2. Run commands must be written into `Allrun` or an equivalent script, not only preserved in one-off terminal history.
3. stdout/stderr, versions, run directory, and input-file snapshots must be preserved.
4. On failure, locate the first fatal/error first; do not infer the root cause from the last log line.
5. Post-processing scripts must regenerate figures from raw output; manual screenshots are not sole evidence.
6. Do not overwrite user manual input; generators write only to the current backend case directory or an explicit generated directory.
7. First judge whether Elmer fits the task; do not force-fit only because a template exists.
8. Every Elmer-specific default must state its source, applicability, and risk.

## 19. Stage Fallback Rules

- Unclear requirements, units, materials, or physical objectives: return to `vibeflow-case-dict`.
- Missing geometry or region naming: return to the geometry skill.
- Inconsistent mesh, boundaries, markers, groups, or sets: return to the mesh skill.
- Commands, libraries, licenses, MPI, or runtime environment unavailable: return to the toolchain skill.
- Elmer input parsing failed: stay in this skill and fix input; do not enter reporting.
- Solve failure or nonphysical results: check physical model, boundaries, materials, time step, mesh, and numerical control.
- Run succeeded but target outputs are missing: add output requests and rerun.
- Results cannot answer the user's question: return to run or post-processing for evidence.

## 20. Elmer-Specific Review Checklist

### 20.1 SIF File

- Block IDs are not duplicated.
- Body/Material/Equation/Solver references all exist.
- `Procedure` names match installed modules.

### 20.2 Multiphysics Coupling

- Variable names are consistent.
- Solver order is explicit.
- Single-physics subproblems have been validated.

### 20.3 Output

- VTU contains target variables.
- Time-series files can be read by scripts.
- ParaView can open results directly.

### 20.9 Run and Results

- The run command can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are nonempty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended location | Purpose |
|---|---|---|
| SIF | `case.sif` | Solver configuration |
| Elmer mesh | `mesh/` | Mesh and boundary IDs |
| Log | `logs/elmer.log` | Convergence and errors |
| VTU | `*.vtu` | Field results |
| Summary CSV | `D-post/elmer_summary.csv` | Report metrics |
| Run script | `Allrun` or equivalent script | Reproduce the command |
| Clean script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate figures and tables |

## 22. Agent Self-Check Questions

- Why is this task suitable for Elmer rather than another backend?
- Are the unit system, coordinate system, time scale, or nondimensionalization clear?
- Which parameters come from the user, and which from default assumptions or public sources?
- Can input files be rebuilt from caseDict and manifests?
- Are boundaries, regions, materials, markers, sets, or groups nonempty and stably named?
- What is the first error/warning in the run log? Does it block delivery?
- Do result files contain the target quantities the user actually cares about?
- Was a minimal smoke test, order-of-magnitude check, or benchmark performed?
- Can post-processing figures be rebuilt by script from raw output?
- Do report conclusions go beyond the current evidence?

## 23. Report Delivery Requirements

- Explain why Elmer was chosen and its applicability boundary.
- List input files, version, commands, and run directory.
- List materials, models, boundaries, initial conditions, units, and mesh/geometry sources.
- Explain solve settings, time-step/iteration control, and convergence or stability evidence.
- Provide key outputs, figures, tables, and post-processing script paths.
- List failures, warnings, limitations, assumptions, and unverified items.
- Provide reproducible commands.

## 24. Prohibited Practices

- Do not invent keywords, cards, command-line options, or output formats from memory.
- Do not generate formal conclusions without unit-system and boundary semantics.
- Do not treat a tutorial default as a user-confirmed engineering parameter.
- Do not overwrite user-imported files.
- Do not ignore the first fatal/error.
- Do not treat successful visualization as numerical credibility.
- Do not hide non-convergence, divergence, NaN, negative volume, empty marker, or missing output.
- Do not force a problem Elmer is unsuitable for into a template.

## 25. Elmer Delivery Gates

### 25.1 Before Formal Run

- Objectives, units, materials, boundaries, and output targets are clear in caseDict.
- Main input files and all includes/imports resolve from the current case directory.
- Toolchain probing has passed, or the unavailable reason has been recorded.
- Geometry/mesh/region/boundary mappings have been checked.
- Output requests cover quantities needed for the user question.

### 25.2 Before Post-Processing

- Run logs exist and the first error has been checked.
- Raw result files exist and are nonempty.
- Key monitored quantities, residuals, energy, reaction force, flow rate, temperature, or objective functions are readable.
- Failure or divergence has not been wrapped into successful figures.

### 25.3 Before Report

- Figures and tables have units and data sources.
- Conclusions cite input, log, or result evidence.
- Limitations, warnings, and unverified items have been listed.
- Reproducible commands are clear.
- caseDict artifacts and errors are traceable.

### 25.4 Completion Conditions

- Elmer inputs, commands, logs, results, and post-processing scripts are complete.
- On exceptions, the workflow can clearly fall back to caseDict, geometry, mesh, toolchain, run, or postprocess.
- The playbook can independently guide the agent through one minimal reproducible case.
- The deliverable can be reviewed by the user without relying on verbal explanation.
