# MOOSE Playbook

## Official Entries

This section centralizes official documentation, manuals, tutorials, and source-code entry points; links are not repeated later.
- MOOSE framework: https://mooseframework.inl.gov/
- Command line usage: https://mooseframework.inl.gov/application_usage/command_line_usage.html
- Input syntax: https://mooseframework.inl.gov/releases/moose/2024-11-11/application_usage/input_syntax.html
- Examples and tutorials: https://mooseframework.inl.gov/getting_started/examples_and_tutorials/index.html
- TestHarness: https://mooseframework.inl.gov/moose/python/TestHarness.html

## 1. Backend Positioning

- Software category: multiphysics FEM framework / C++ app / input-file ecosystem
- VibeCAE role: MOOSE is VibeCAE's multiphysics finite-element framework for long-term extensibility. It is suitable for organizing physical models as C++ objects and managing complex coupling with input files, tests, and MultiApps/Transfers.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software is suitable for the physical problem, then generate inputs; do not force a template just because one exists.

### Suitable Uses
- Thermo-solid coupling, phase field, reactive transport, materials, nuclear engineering, and porous media.
- Reusable C++ Kernel, Material, BC, and UserObject development.
- MultiApp/Transfer multiscale or multiphysics coupling.
- Serious regression tests.

### Unsuitable or Use with Caution
- One-off PDE prototypes; FEniCSx/FreeFEM are lighter.
- Standard structural or thermal analyses; CalculiX/Elmer/Code_Aster are more direct.
- When source-build capability is unavailable, do not promise new model development.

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
- `C-run/moose/case-1/case.i`
- `C-run/moose/case-1/results/`
- `C-run/moose/case-1/logs/`
- `UDF/moose-app/`
- `UDF/moose-app/src/`
- `UDF/moose-app/include/`
- `UDF/moose-app/test/`

### Source-of-Truth and Artifact Boundaries
- `caseDict` is the source of truth for physics and workflow.
- Input files are execution sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and charts are runtime artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potentials, or templates should be placed in `Ref/` or the current backend's `input/` / `imports/`.

## 4. Toolchain Probe

```bash
APP="${VIBEFLOW_MOOSE_APP:-./myapp-opt}"
"$APP" --help
"$APP" -i case.i --check-input
"$APP" -i case.i
./run_tests -j 4
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `Mesh` | Mesh reading or generation. |
| `Variables` | Unknown fields. |
| `Kernels` | Volume-integral PDE terms. |
| `BCs` | Boundary conditions. |
| `Materials` | Material properties and state. |
| `Executioner` | Steady/transient/nonlinear controls. |
| `Outputs` | Exodus/CSV/console output. |
| `MultiApps` | Multi-application coupling. |
| `Transfers` | Variable transfer between applications. |

## 6. caseDict Mapping

| caseDict Semantics | Backend Expression |
|---|---|
| `regions` | Mesh blocks / boundary names |
| `variables` | Variables/AuxVariables |
| `equations` | Kernels/TimeKernels |
| `materials` | Materials |
| `boundaries` | BCs |
| `execution` | Executioner + PETSc options |
| `postProcessing` | Postprocessors/VectorPostprocessors |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- caseDict fields unsupported by the backend must not be silently ignored; limitations must be written down.
- Derived parameters must state formulas and sources.
- When multiple backends share one case, keep the same physical names.

## 7. Standard Usage Workflow

1. Decide whether to use an existing MOOSE app or develop a new app.
2. Read physical variables from caseDict.
3. Generate `case.i`.
4. Check with `--check-input`.
5. Run a small smoke test.
6. Output Exodus/CSV.
7. Read Postprocessors.
8. If developing a C++ object, write `validParams` first.
9. Register the object.
10. Write tests.
11. Validate with `run_tests`.
12. Record runtime artifacts, logs, errors, and validation status.
13. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
[Mesh]
  type = GeneratedMesh
  dim = 2
  nx = 20
  ny = 20
[]

[Variables]
  [u]
    family = LAGRANGE
    order = FIRST
  []
[]

[Kernels]
  [diffusion]
    type = Diffusion
    variable = u
  []
[]

[BCs]
  [left]
    type = DirichletBC
    variable = u
    boundary = left
    value = 0
  []
[]

[Executioner]
  type = Steady
[]

[Outputs]
  exodus = true
  csv = true
[]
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
| `out.e` | Exodus field results |
| `*.csv` | Postprocessor output |
| `logs/moose.log` | Run diagnostics |
| `tests` | Development validation |
| `case.i` | Auditable input |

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
| unknown object | App not registered or module not enabled | Check registration and dependencies. |
| required parameter missing | Missing input parameter | Use `--dump` to inspect syntax. |
| nonlinear fail | Initial-value, time-step, material, or BC issue | Reduce step size or change solver. |
| boundary not found | Mesh boundary mismatch | Inspect the mesh. |
| test fails | Gold file or tolerance issue | Check physical changes and output. |

## 13. MOOSE Validation Matrix

This section keeps only MOOSE-specific, executable checks; do not add generic "check logs or outputs" items.

| Dimension | Required Check | Handling on Failure |
|---|---|---|
| Input block structure | `[Mesh]`, `[Variables]`, `[Kernels]`, `[BCs]`, `[Materials]`, `[Executioner]`, and `[Outputs]` are complete. | Complete missing blocks or return to template selection. |
| Application executable | The app used contains the required Kernel, Material, BC, AuxKernel, and Postprocessor. | Switch to the correct app or develop/enable the module. |
| Variables and equations | Each variable has corresponding Kernels/BCs; residual terms and units are consistent with the PDE. | Return to equation mapping instead of only tuning Executioner. |
| Mesh and blocks | Block/boundary names or IDs are consistent with the mesh, and materials are assigned by block. | Fix mesh block naming or input references. |
| Material properties | Material output property names are consumed correctly by Kernels, and temperature/strain/phase-field dependencies are clear. | Fix property names and coupled variables. |
| Executioner | Steady/transient, linear/nonlinear, time step, adaptivity, and convergence tolerances are reasonable. | Adjust Newton, linear solver, dt, or continuation. |
| Multi-application coupling | Source/target variables, time synchronization, and mesh relationships in MultiApps/Transfers are clear. | Split into single-app validation first. |
| Output | Exodus/CSV contains variables, aux variables, and postprocessors. | Add Outputs or Postprocessors. |

### Validation Order

1. First verify that input files and paths can be read by command-line tools.
2. Then verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum number of steps or minimum time window to confirm there are no syntax, load, or initialization errors.
4. Then inspect the first fatal/error/warning in logs and decide whether it blocks delivery.
5. Finally check that target outputs exist, are non-empty, have clear units, and can be reproduced by post-processing scripts.

## 14. MOOSE Project Organization

Recommended directories and key files:

```text
C-run/moose/case-1/case.i
C-run/moose/case-1/mesh/
C-run/moose/case-1/logs/moose.log
C-run/moose/case-1/results/
D-post/moose_postprocess.py
```

Core input/output files:

- `case.i`
- `mesh.e`/`mesh.msh`
- `out.e`
- `out.csv`
- `logs/moose.log`

Recommended run commands:

- `./app-opt -i case.i`
- `mpiexec -n N ./app-opt -i case.i`

Organization principles:
- Keep the main entry file short and clear; split long meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user material during regeneration.
- Each run records the command, version, working directory, and core input files in logs or the manifest.

## 15. MOOSE Modeling Points

### Input File

- Block hierarchy and indentation are clear.
- Object names are unique.
- Parameters are traceable from caseDict.

### Solver

- Executioner type is correct.
- Linear/nonlinear tolerances are recorded.
- Time-step control does not hide divergence.

### Output

- Exodus can be opened.
- CSV contains Postprocessors.
- Multi-app output directories do not conflict.

## 16. Task Recipes

### 16.1 Diffusion Smoke Test

Purpose: confirm app, input blocks, and Exodus output.

Method:
1. Use a simple mesh.
2. Define variable `u` and a Diffusion Kernel.
3. Apply Dirichlet conditions on left and right boundaries.
4. Output Exodus and CSV.

Acceptance:
- Residual converges.
- The solution lies between the boundary values.

### 16.2 Heat Conduction

Purpose: solve steady or transient temperature.

Method:
1. Use temperature as the variable.
2. Define thermal-conductivity parameters in Materials.
3. Apply temperature/heat-flux boundaries.

Acceptance:
- Energy or temperature range is reasonable.

### 16.3 Solid Mechanics

Purpose: solve structural displacement and stress.

Method:
1. Use the tensor mechanics module or an existing Action in the application.
2. Define elastic/plastic parameters in Materials.
3. Specify boundaries and loads by block/boundary.

Acceptance:
- Displacement and reaction forces are reasonable.
- Stress output exists.

### 16.4 Phase Field / Reaction-Diffusion

Purpose: solve evolution equations and interfaces.

Method:
1. Define the order parameter.
2. Check free energy, mobility, and initial values.
3. Use a transient Executioner.

Acceptance:
- Energy trend or conserved quantities can be explained.

### 16.5 Multiphysics Coupling

Purpose: thermal-mechanical, flow-thermal, or phase-field coupling.

Method:
1. Validate each single-physics input first.
2. Then add CoupledKernel/Material.
3. Monitor coupled residuals and variable ranges.

Acceptance:
- Coupled quantities transfer correctly.
- Failures can be located to specific variables.

### 16.6 Adaptive Mesh

Purpose: improve local accuracy with AMR.

Method:
1. Define Indicator/Marker.
2. Set Adaptivity.
3. Compare target quantities and mesh changes.

Acceptance:
- Refined regions are reasonable.
- Target quantities stabilize.

### 16.7 Parameter Sweep

Purpose: use CLI overrides for input parameters.

Method:
1. Expose parameters as input variables.
2. Use an independent output directory for each case.
3. Aggregate Postprocessor CSV.

Acceptance:
- Failed cases are marked clearly.

### 16.8 Minimal Failure Reproduction

Purpose: locate missing objects, material properties, or nonlinear failures.

Method:
1. Trim the input to one variable and one Kernel.
2. Preserve the block and material that trigger the error.
3. Record the MOOSE error stack.

Acceptance:
- The error is reproducible and points to a specific object.

## 17. MOOSE Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnosers for MOOSE; it does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/`.
- Outputs include the current backend's main entry file, subfiles, run scripts, clean scripts, and metadata.
- The generator must be idempotent: repeated execution on the same caseDict must not change user-edited inputs.
- Unmapped fields must be written as warnings or errors and must not be silently dropped.

### 17.2 Run Wrapper

- `Allrun` or equivalent scripts use only relative paths inside the current case directory.
- Executable commands can be overridden through environment variables, for example `VIBEFLOW_MOOSE_APP`.
- stdout/stderr must go into `logs/`; long tasks must preserve start, finish, and failure status.
- Smoke-test parameters and production-run parameters are separated, so long jobs do not hide input errors.

### 17.3 Result Parser

- Identify existence, size, modification time, and purpose of `case.i`.
- Identify existence, size, modification time, and purpose of `mesh.e`/`mesh.msh`.
- Identify existence, size, modification time, and purpose of `out.e`.
- Identify existence, size, modification time, and purpose of `out.csv`.
- Identify existence, size, modification time, and purpose of `logs/moose.log`.
- Write key metrics to `D-post/moose_summary.csv` or a same-name JSON file.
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
7. First judge whether MOOSE is suitable for the task; do not force it just because a template exists.
8. All MOOSE-specific defaults must state their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives unclear: return to `vibeflow-case-dict`.
- Geometry or region naming missing: return to the geometry skill.
- Mesh, boundary, marker, group, or set inconsistent: return to the mesh skill.
- Command, library, license, MPI, or runtime environment unavailable: return to the toolchain skill.
- MOOSE input parse failure: stay in the current skill to fix the input; do not enter reporting.
- Solve failure or nonphysical results: check the physical model, boundaries, materials, time step, mesh, and numerical controls.
- Run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user question: return to run or post-processing to add evidence.

## 20. MOOSE-Specific Review Checklist

### 20.1 Input File

- Block hierarchy and indentation are clear.
- Object names are unique.
- Parameters are traceable from caseDict.

### 20.2 Solver

- Executioner type is correct.
- Linear/nonlinear tolerances are recorded.
- Time-step control does not hide divergence.

### 20.3 Output

- Exodus can be opened.
- CSV contains Postprocessors.
- Multi-app output directories do not conflict.

### 20.9 Run and Results

- The run command can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are non-empty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended Location | Purpose |
|---|---|---|
| Input | `case.i` | MOOSE configuration source of truth |
| Mesh | `mesh.*` | Block/boundary source |
| Log | `logs/moose.log` | Convergence and errors |
| Exodus | `out.e` | Field results |
| CSV | `out.csv` | Monitored quantities |
| Run script | `Allrun` or equivalent script | Reproducible command |
| Clean script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate charts and tables |

## 22. Agent Self-Check Questions

- Why is this task suitable for MOOSE rather than another backend?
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

- State why MOOSE was selected and what its applicability limits are.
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
- Do not force tasks unsuitable for MOOSE into a template.

## 25. MOOSE Delivery Gates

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

- MOOSE inputs, commands, logs, results, and post-processing scripts are complete.
- On exceptions, fallback to caseDict, geometry, mesh, toolchain, run, or postprocess is clear.
- The playbook can independently guide an agent through a minimal reproducible case.
- The delivery can be reviewed by the user instead of relying on verbal explanation.
