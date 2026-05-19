# SU2 Playbook

## Official Entry Points

This section centralizes official documentation, manuals, tutorials, and source entry points. Links are not repeated later.
- Documentation home: https://su2code.github.io/docs_v7/home/
- Configuration file: https://su2code.github.io/docs_v7/Configuration-File/
- Markers and BC: https://su2code.github.io/docs_v7/Markers-and-BC/
- Mesh file: https://su2code.github.io/docs/Mesh-File/
- Custom output: https://su2code.github.io/docs_v7/Custom-Output/
- Execution: https://su2code.github.io/docs_v7/Execution/
- Tutorials: https://su2code.github.io/tutorials/home/

## 1. Backend Positioning

- Software category: CFD / aerodynamics / adjoint optimization / mesh deformation
- VibeCAE role: SU2 is the CFD backend in VibeCAE for aerodynamics, compressible flow, adjoint optimization, and design. Its core artifacts are `.cfg` configuration, SU2 mesh/CGNS files, markers, history, and restart files.
- Skill objective: enable the agent to generate runnable, diagnosable, reproducible, and reportable backend cases from `0-caseDict/caseDict`.
- Usage principle: first decide whether the software is suitable for the physical problem, then generate inputs; do not force an existing template onto the task just because it exists.

### Suitable Uses
- External aerodynamics, airfoils, wings, and aircraft.
- Euler/RANS/compressible/incompressible flow.
- Adjoint sensitivity and shape optimization.
- Mesh deformation and design loops.

### Unsuitable Or Use With Caution
- Complex multiphase flow, combustion, and the OpenFOAM functionObject ecosystem.
- Aerodynamic reports with unclear markers and reference quantities.
- Running adjoint directly from an unconverged primal solution.

## 2. Agent Reading Order

1. User requirements and latest instructions
2. `0-caseDict/caseDict`
3. The current skill's `SKILL.md`
4. This playbook
5. Existing case directories and logs
6. Upstream geometry/mesh manifests
7. Relevant sections of the official documentation

## 3. VibeCAE Standard Directory

Recommended files and directories are listed below. Real projects may extend them, but must not blur the boundary between sources of truth and runtime artifacts.
- `C-run/su2/case-1/config.cfg`
- `C-run/su2/case-1/mesh.su2`
- `C-run/su2/case-1/history.csv`
- `C-run/su2/case-1/restart_flow.dat`
- `C-run/su2/case-1/logs/`
- `D-post/su2_postprocess.py`

### Source-Of-Truth And Artifact Boundary
- `caseDict` is the source of truth for physics and workflow.
- Input files are execution sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and charts are runtime artifacts and must be reproducible.
- User-provided geometry, meshes, materials, potential functions, or templates should be placed under `Ref/` or the current backend's `input/` or `imports/`.

## 4. Toolchain Probe

```bash
SU2_CFD="${VIBEFLOW_SU2_CFD:-SU2_CFD}"
"$SU2_CFD" --help
"$SU2_CFD" -d config.cfg
"$SU2_CFD" config.cfg
```

If the probe fails, do not continue to write case-result conclusions. Switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `cfg` | Configuration file. |
| `marker` | Boundary label. |
| `history` | Residuals and target quantities. |
| `restart` | Continuation and adjoint prerequisite. |
| `SU2_DEF` | Mesh deformation. |
| `SU2_DOT` | Gradient/adjoint related command. |

## 6. caseDict Mapping

| caseDict Semantics | Backend Expression |
|---|---|
| `boundaries` | MARKER_* |
| `solver` | SOLVER |
| `turbulence` | KIND_TURB_MODEL |
| `reference` | REF_AREA/REF_LENGTH/AOA |
| `outputs` | OUTPUT_FILES/HISTORY_OUTPUT |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed ad hoc.
- Unit conversions must be recorded explicitly.
- caseDict fields unsupported by the backend must not be ignored silently; write them into limitations.
- Derived parameters must include formulas and sources.
- When multiple backends share the same case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Check mesh markers.
2. Generate `config.cfg`.
3. Set the solver and physical quantities.
4. Set reference quantities.
5. Set boundary markers.
6. Set CFL and iterations.
7. Run a dry-run check.
8. Run a short-iteration smoke test.
9. Run the production case.
10. Read history.
11. Post-process surface/volume output.
12. Record runtime artifacts, logs, errors, and validation status.
13. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
SOLVER= RANS
KIND_TURB_MODEL= SA
MATH_PROBLEM= DIRECT
MACH_NUMBER= 0.15
REYNOLDS_NUMBER= 1.0E6
REYNOLDS_LENGTH= 1.0
AOA= 0.0
MESH_FILENAME= mesh.su2
MARKER_FAR= ( farfield )
MARKER_HEATFLUX= ( wall, 0.0 )
MARKER_MONITORING= ( wall )
ITER= 1000
CFL_NUMBER= 5.0
OUTPUT_FILES= (RESTART, PARAVIEW, SURFACE_CSV)
```

The skeleton is only for smoke tests or as a template starting point. Before entering real engineering work, complete physics, boundaries, materials, and outputs from caseDict.

## 9. Input File Writing Rules

1. Write the smallest parseable input first, then add physical complexity.
2. Separate modules with clear comments.
3. Preserve field names from caseDict instead of turning them into constants with no source.
4. Split complex inputs into include or child files, but keep the main entry readable at a glance.
5. Use paths relative to the current case or passed through environment variables.
6. Generators should be idempotent; repeated runs must not damage user-provided input.
7. Input files must include output settings so the run does not finish without evidence.
8. Input files must include sufficient logs or monitors.
9. Write all approximations, defaults, and software limitations into comments or validation records.
10. Record the tool version in the log for version-dependent keywords.

## 10. Files And Outputs

| File/Output | Purpose |
|---|---|
| `history.csv` | Convergence and force coefficients |
| `surface_flow.csv` | Surface distribution |
| `restart_flow.dat` | Continuation |
| `flow.vtu` | Field visualization |
| `forces_breakdown.dat` | Force components |

### Output Management Rules
- Always preserve raw solver output.
- Put derived charts and CSV files under `D-post` or the current case's `results/`.
- Reference summaries of large files in reports instead of copying them in full.
- Restart files are for continuation and are not final-conclusion evidence.
- Post-processing scripts must be able to regenerate all charts from raw results.

## 11. Post-Processing Strategy

1. Parse logs first and confirm whether the run succeeded.
2. Then read structured outputs and generate key curves.
3. Then generate field visualizations or screenshots.
4. Finally generate summary tables and report evidence.
5. If results do not support the user's question, return to the run or modeling stage instead of forcing a conclusion.

## 12. Common Diagnostic Matrix

| Symptom | Common Cause | Action |
|---|---|---|
| unknown option | Version/configuration-item mismatch | Check the config template. |
| marker not found | Wrong mesh marker | Check the `.su2` file. |
| Rapid divergence | CFL/boundary/mesh issue | Reduce CFL and check BCs. |
| Abnormal CL/CD | Wrong reference quantities or markers | Check REF values and monitoring. |
| adjoint failure | Primal has not converged | Fix the direct run first. |

## 13. SU2 Validation Matrix

This section keeps only SU2-specific executable checks. Do not add generic "check logs or outputs" items here.

| Dimension | Required Check | Action On Failure |
|---|---|---|
| Configuration entry | `SOLVER`, `MATH_PROBLEM`, `MESH_FILENAME`, `OUTPUT_FILES`, and iteration controls are complete in `config.cfg`. | Complete the config; do not only copy a tutorial. |
| Mesh markers | SU2 mesh markers are consistent with `MARKER_*` configuration; inlet, outlet, wall, farfield, and monitoring surfaces are non-empty. | Return to mesh conversion and fix marker names. |
| Physical model | Euler/RANS/laminar/heat-transfer/compressible settings are consistent with Mach, Reynolds number, and turbulence model. | Reselect the solver and material parameters. |
| Boundary conditions | Farfield, inlet, outlet, wall, symmetry, heatflux/isothermal, and similar marker types are correct. | Fix marker classification and freestream parameters. |
| Numerical controls | CFL, linear solver, limiter, time advancement, and convergence criteria are reasonable. | Start with conservative CFL and accelerate gradually. |
| Convergence history | Residuals, CL/CD, mass flow, or objective function in `history.csv` are stable, or non-convergence is explained. | Adjust mesh, CFL, turbulence model, or boundaries. |
| Restart | `RESTART_SOL` and restart files match the version and mesh. | Do not mix restart files from different meshes. |
| Output | Volume/surface/restart/history files contain the user's target quantities. | Add `OUTPUT_FILES` and marker monitoring. |

### Validation Order

1. First verify that input files and paths can be read by command-line tools.
2. Then verify that meshes, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum step count or time window to confirm there are no syntax, loading, or initialization errors.
4. Then inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are non-empty, have clear units, and can be reproduced by post-processing scripts.

## 14. SU2 Project Organization

Recommended directories and key files:

```text
C-run/su2/case-1/config.cfg
C-run/su2/case-1/mesh.su2
C-run/su2/case-1/logs/su2.log
C-run/su2/case-1/results/
D-post/su2_postprocess.py
```

Core input/output files:

- `config.cfg`
- `mesh.su2`
- `history.csv`
- `surface_flow.csv`
- `restart_flow.dat`
- `flow.vtu`

Recommended run commands:

- `SU2_CFD config.cfg`
- `SU2_SOL config.cfg`
- `SU2_DEF config.cfg`
- `SU2_DOT config.cfg`

Organization principles:
- Keep the main entry file short and clear; move long meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write machine-local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user materials during regeneration.
- Record the command, version, working directory, and core input files in the log or manifest for every run.

## 15. SU2 Modeling Points

### Configuration

- `SOLVER` is consistent with the physical objective.
- `MARKER` names match the mesh exactly.
- Freestream parameter units and nondimensionalization are explicit.

### Convergence

- Both residuals and objective functions are checked.
- Unconverged conclusions are not treated as final results.
- The CFL strategy is recorded.

### Outputs

- History, surface, volume, and restart outputs each have a purpose.
- Aerodynamic-force monitoring markers are clear.
- Post-processing scripts read CSV files.

## 16. Task Recipes

### 16.1 Euler External-Flow Smoke Test

Purpose: confirm `SU2_CFD`, mesh markers, and history output.

Method:
1. Use a simple airfoil or cylinder mesh.
2. Set an Euler solver and farfield.
3. Run a short iteration case.

Acceptance:
- `history.csv` is generated.
- Residuals decrease and CL/CD are non-empty.

### 16.2 RANS External Flow

Purpose: compute aerodynamic forces and wall quantities.

Method:
1. Set `KIND_TURB_MODEL`.
2. Specify Mach/Re/AoA.
3. Match wall markers and farfield markers.

Acceptance:
- CL/CD are stable.
- y+ or near-wall assumptions are explained.

### 16.3 Internal Flow

Purpose: compute pressure drop and mass flow.

Method:
1. Set inlet total pressure/velocity or mass flow.
2. Set outlet pressure.
3. Set no-slip walls.

Acceptance:
- Inlet and outlet mass flow are balanced.
- Pressure drop is reasonable.

### 16.4 Conjugate / Thermal Boundary

Purpose: handle wall heat flux or isothermal boundaries.

Method:
1. Set `MARKER_HEATFLUX` or `MARKER_ISOTHERMAL`.
2. Output temperature and heat flux.
3. Check the energy trend.

Acceptance:
- Temperature ranges and heat-flux directions are reasonable.

### 16.5 Adjoint Optimization

Purpose: compute objective-function gradients.

Method:
1. First complete a steady primal run.
2. Set `MATH_PROBLEM=DISCRETE_ADJOINT` or the corresponding adjoint mode.
3. Define the objective and design markers.

Acceptance:
- Adjoint residuals decrease.
- Gradient files are produced.

### 16.6 Mesh Deformation

Purpose: use `SU2_DEF` or deformation configuration to test geometry perturbations.

Method:
1. Define design variables or displacements.
2. Run deformation.
3. Check mesh quality and marker preservation.

Acceptance:
- The deformed mesh can be read by the CFD solver.

### 16.7 Restart Continuation

Purpose: continue from an unconverged or long-running case.

Method:
1. Save restart files.
2. Enable `RESTART_SOL`.
3. Keep mesh and config consistent.

Acceptance:
- History is continuous.
- There are no restart-read errors.

### 16.8 Minimal Failure Reproduction

Purpose: locate marker, CFL, or physical-setting errors.

Method:
1. Preserve the minimal mesh and config.
2. Reduce CFL and iteration count.
3. Record the first SU2 error.

Acceptance:
- The error is reproducible and the root cause is clear.

## 17. SU2 Development Mode

Development mode here refers to VibeCAE input generators, run wrappers, result parsers, and diagnostics for SU2. It does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/`.
- Outputs are the current backend's main entry files, child files, run scripts, cleanup scripts, and metadata.
- The generator must be idempotent: repeated execution from the same caseDict must not change user-provided input.
- Unmapped fields must be written to warnings or errors and must not be dropped silently.

### 17.2 Run Wrapper

- `Allrun` or equivalent scripts use only relative paths inside the current case directory.
- Executable commands are overrideable through environment variables, for example `VIBEFLOW_SU2_CFD`.
- stdout/stderr must go into `logs/`; long jobs must preserve start, end, and failure status.
- Smoke-test and production-run parameters are separate so long jobs do not hide input errors.

### 17.3 Result Parser

- Identify the existence, size, modification time, and purpose of `config.cfg`.
- Identify the existence, size, modification time, and purpose of `mesh.su2`.
- Identify the existence, size, modification time, and purpose of `history.csv`.
- Identify the existence, size, modification time, and purpose of `surface_flow.csv`.
- Identify the existence, size, modification time, and purpose of `restart_flow.dat`.
- Identify the existence, size, modification time, and purpose of `flow.vtu`.
- Write key metrics to `D-post/su2_summary.csv` or a same-named JSON file.
- On parse failure, record missing files, empty files, format errors, and version incompatibilities.

### 17.4 Diagnostic Categories

- `toolchain.commandMissing`
- `input.syntax`
- `input.reference`
- `meshOrGeometry.mapping`
- `physics.model`
- `numerics.convergence`
- `postprocess.missingOutput`

## 18. Agent Execution Rules

1. Every automatically generated file must be traceable to `0-caseDict/caseDict`, an upstream manifest, or a user-provided `Ref/` file.
2. Run commands must be written into `Allrun` or an equivalent script, not kept only as one-off terminal history.
3. stdout/stderr, versions, run directories, and input-file snapshots must be preserved.
4. On failure, locate the first fatal/error; do not infer the root cause from the final log line.
5. Post-processing scripts must regenerate charts from raw output and must not treat manual screenshots as the only evidence.
6. Do not overwrite user-provided input; generators only write into the current backend case directory or an explicit generated directory.
7. First decide whether SU2 is suitable for the task; do not force a template just because one exists.
8. All SU2-specific defaults must include their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives unclear: return to `vibeflow-case-dict`.
- Geometry or region naming missing: return to the geometry skill.
- Meshes, boundaries, markers, groups, or sets inconsistent: return to the mesh skill.
- Commands, libraries, licenses, MPI, or runtime environment unavailable: return to the toolchain skill.
- SU2 input parsing fails: stay in the current skill and fix the input; do not enter reporting.
- Solve fails or results are nonphysical: inspect physical models, boundaries, materials, time step, mesh, and numerical controls.
- Run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user's question: return to run or post-processing to add evidence.

## 20. SU2-Specific Review Checklist

### 20.1 Configuration

- `SOLVER` is consistent with the physical objective.
- `MARKER` names match the mesh exactly.
- Freestream parameter units and nondimensionalization are explicit.

### 20.2 Convergence

- Both residuals and objective functions are checked.
- Unconverged conclusions are not treated as final results.
- The CFL strategy is recorded.

### 20.3 Outputs

- History, surface, volume, and restart outputs each have a purpose.
- Aerodynamic-force monitoring markers are clear.
- Post-processing scripts read CSV files.

### 20.9 Run And Results

- Run commands can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are non-empty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended Location | Purpose |
|---|---|---|
| Configuration | `config.cfg` | SU2 source of truth |
| Mesh | `mesh.su2` | Marker source |
| Log | `logs/su2.log` | Runtime diagnostics |
| History | `history.csv` | Residuals and aerodynamic forces |
| Field results | `flow.vtu`/`restart_flow.dat` | Fields and continuation |
| Run script | `Allrun` or equivalent script | Reproducible command |
| Cleanup script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate charts and tables |

## 22. Agent Self-Check Questions

- Why is SU2 suitable for this task instead of another backend?
- Are the unit system, coordinate system, time scale, or nondimensionalization clear?
- Which parameters come from the user, and which come from default assumptions or public sources?
- Can input files be rebuilt from caseDict and manifests?
- Are boundaries, regions, materials, markers, sets, or groups non-empty and stably named?
- What is the first error/warning in the run log, and does it block delivery?
- Do result files contain the target quantity the user actually cares about?
- Was a minimal smoke test, order-of-magnitude check, or benchmark performed?
- Can post-processing charts be rebuilt by scripts from raw output?
- Do report conclusions exceed the current evidence?

## 23. Report Delivery Requirements

- Explain why SU2 was selected and what its applicability boundary is.
- List input files, versions, commands, and run directories.
- List materials, models, boundaries, initial conditions, units, and mesh/geometry sources.
- Explain solve settings, time-step/iteration controls, and convergence or stability evidence.
- Provide key outputs, charts, tables, and post-processing script paths.
- List failures, warnings, limitations, assumptions, and unverified items.
- Provide reproducible commands.

## 24. Prohibited Actions

- Do not invent keywords, cards, command-line options, or output formats from memory.
- Do not generate formal conclusions without a unit system and boundary meanings.
- Do not treat a tutorial default as a user-confirmed engineering parameter.
- Do not overwrite user-imported files.
- Do not ignore the first fatal/error.
- Do not treat successful visualization as numerical credibility.
- Do not hide non-convergence, divergence, NaN, negative volumes, empty markers, or missing outputs.
- Do not force unsuitable problems into an SU2 template.

## 25. SU2 Delivery Gates

### 25.1 Before Entering A Production Run

- Objectives, units, materials, boundaries, and output targets are clear in caseDict.
- The main input file and all includes/imports can be resolved from the current case directory.
- Toolchain probing passes, or the unavailable reason is recorded.
- Geometry/mesh/region/boundary mapping has been checked.
- Output requests cover the quantities needed to answer the user's question.

### 25.2 Before Entering Post-Processing

- The run log exists and the first error has been checked.
- Raw result files exist and are non-empty.
- Key monitors, residuals, energy, reaction forces, flow rates, temperatures, or objective functions can be read.
- Failures or divergence have not been wrapped as successful charts.

### 25.3 Before Entering Reporting

- Charts and tables have units and data sources.
- Conclusions cite input, log, or result evidence.
- Limitations, warnings, and unverified items have been listed.
- Reproducible commands are clear.
- `caseDict` artifacts and errors are traceable.

### 25.4 Completion Conditions

- SU2 inputs, commands, logs, results, and post-processing scripts are complete.
- Exceptions can be clearly routed back to caseDict, geometry, mesh, toolchain, run, or post-processing.
- The playbook can independently guide an agent through a minimal reproducible case.
- The delivery can be reviewed by the user without relying on verbal explanation.
