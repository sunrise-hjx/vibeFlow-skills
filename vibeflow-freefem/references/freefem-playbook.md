# FreeFEM Playbook

## Official Entries

This section centralizes official documentation, manuals, tutorials, and source-code entry points; links are not repeated later.
- Documentation: https://doc.freefem.org/documentation/
- Home: https://doc.freefem.org/
- Finite element: https://doc.freefem.org/documentation/finite-element.html
- Examples: https://doc.freefem.org/examples/
- Language references: https://doc.freefem.org/references/

## 1. Backend Positioning

- Software category: PDE / FEM scripting / variational-form prototyping
- VibeCAE role: FreeFEM is the rapid PDE/FEM prototyping backend in VibeCAE, emphasizing scripted variational forms, meshes, adaptivity, and outputs.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software is suitable for the physical problem, then generate inputs; do not force a template just because one exists.

### Suitable Uses
- Rapid validation of PDE weak forms.
- Poisson, heat, elasticity, Stokes, and reaction-diffusion problems.
- Adaptive meshes, error studies, and algorithm research.

### Unsuitable or Use with Caution
- Fixed engineering black-box FEM.
- Complex CAD preprocessing.
- Engineering tasks without a variational form.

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
- `C-run/freefem/case-1/main.edp`
- `C-run/freefem/case-1/includes/`
- `C-run/freefem/case-1/meshes/`
- `C-run/freefem/case-1/results/`
- `C-run/freefem/case-1/logs/`

### Source-of-Truth and Artifact Boundaries
- `caseDict` is the source of truth for physics and workflow.
- Input files are execution sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and charts are runtime artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potentials, or templates should be placed in `Ref/` or the current backend's `input/` / `imports/`.

## 4. Toolchain Probe

```bash
FREEFEM="${VIBEFLOW_FREEFEM:-FreeFem++}"
"$FREEFEM" -h
"$FREEFEM" -nw main.edp
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `mesh` | Mesh. |
| `fespace` | Finite-element space. |
| `problem/solve` | Solve definition. |
| `varf` | Explicit matrix form. |
| `int2d/int1d` | Domain and boundary integrals. |
| `on` | Dirichlet boundary. |
| `adaptmesh` | Adaptivity. |

## 6. caseDict Mapping

| caseDict Semantics | Backend Expression |
|---|---|
| `geometry` | border/buildmesh/import |
| `variables` | fespace + functions |
| `equations` | problem/varf |
| `boundaries` | label + on/int1d |
| `outputs` | savevtk/CSV |
| `verification` | Error norms |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- caseDict fields unsupported by the backend must not be silently ignored; limitations must be written down.
- Derived parameters must state formulas and sources.
- When multiple backends share one case, keep the same physical names.

## 7. Standard Usage Workflow

1. Define the mesh.
2. Define the finite-element space.
3. Define unknowns and test functions.
4. Write the weak form.
5. Apply boundary conditions.
6. Solve.
7. Output VTU/CSV.
8. Compute errors or conservation checks.
9. Record runtime artifacts, logs, errors, and validation status.
10. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
mesh Th = square(40, 40);
fespace Vh(Th, P1);
Vh u, v;
macro Grad(u) [dx(u), dy(u)] //
problem Poisson(u, v, solver=UMFPACK)
  = int2d(Th)( Grad(u)' * Grad(v) )
  - int2d(Th)( 1.0 * v )
  + on(1, 2, 3, 4, u=0);
Poisson;
savevtk("results/u.vtu", Th, u, dataname="u");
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
| `results/*.vtu` | Field results |
| `results/*.csv` | Curves |
| `logs/freefem.log` | Log |
| `error.csv` | Error |
| `mesh.msh` | Mesh |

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
| Boundary condition ineffective | Label mismatch | Print boundary labels. |
| Singular matrix | Insufficient constraints | Add constraints or handle the nullspace. |
| Oscillatory result | Insufficient stabilization | Refine or add stabilization. |
| Nonlinear divergence | Initial-value or algorithm issue | Use continuation. |
| Import failed | Mesh-format issue | Convert through Gmsh/meshio. |

## 13. FreeFEM Validation Matrix

This section keeps only FreeFEM-specific, executable checks; do not add generic "check logs or outputs" items.

| Dimension | Required Check | Handling on Failure |
|---|---|---|
| Script syntax | The `.edp` contains complete mesh, fespace, problem/solve, and output statements. | First run a minimal script and locate syntax/plugin errors. |
| Boundary labels | Labels from border/buildmesh/readmesh match Dirichlet/Neumann boundaries. | Fix mesh labels; do not guess from numbers. |
| Finite-element space | `P1/P2/RT/mixed spaces` match PDE stability requirements. | Re-select spaces, for example avoiding unstable velocity-pressure combinations for Stokes. |
| Weak form | Integration domains `int2d/int3d/int1d/on` match equations and boundary terms. | Return to equation derivation and check signs and units. |
| Linear/nonlinear solve | Solver, tolerance, iteration count, and residual output are traceable. | Adjust solver, scale, initial values, or continuation. |
| Adaptive mesh | Boundary labels and region information are not lost after `adaptmesh`. | Rebuild labels or preserve the original mesh for comparison. |
| Output | VTK/TXT/CSV contains target variables, errors, and monitored quantities. | Add `savevtk` or file output. |
| Numerical validation | Poisson/elasticity/flow cases have at least analytical, literature, or conservation checks. | Add benchmarks before reporting. |

### Validation Order

1. First verify that input files and paths can be read by command-line tools.
2. Then verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum number of steps or minimum time window to confirm there are no syntax, load, or initialization errors.
4. Then inspect the first fatal/error/warning in logs and decide whether it blocks delivery.
5. Finally check that target outputs exist, are non-empty, have clear units, and can be reproduced by post-processing scripts.

## 14. FreeFEM Project Organization

Recommended directories and key files:

```text
C-run/freefem/case-1/case.edp
C-run/freefem/case-1/results/
C-run/freefem/case-1/logs/freefem.log
D-post/freefem_postprocess.py
```

Core input/output files:

- `case.edp`
- `mesh.msh`
- `results/*.vtk`
- `results/*.txt`
- `logs/freefem.log`

Recommended run commands:

- `FreeFem++ case.edp`
- `FreeFem++-mpi case.edp`

Organization principles:
- Keep the main entry file short and clear; split long meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user material during regeneration.
- Each run records the command, version, working directory, and core input files in logs or the manifest.

## 15. FreeFEM Modeling Points

### EDP Script

- Parameters are concentrated at the beginning.
- Mesh and label sources are clear.
- Output filenames will not overwrite each other.

### Weak Form

- Bilinear/linear term signs are correct.
- Boundary conditions are not applied repeatedly.
- Unit system is consistent.

### Results

- VTK/TXT outputs are reproducible.
- Error or conservation checks exist.
- Metrics before and after adaptivity can be compared.

## 16. Task Recipes

### 16.1 Poisson Smoke Test

Purpose: verify FreeFEM execution, mesh, and output.

Method:
1. Construct a unit-square mesh.
2. Define a P1 space and Poisson weak form.
3. Apply Dirichlet boundaries and output VTK.

Acceptance:
- Error or residual can be computed.
- VTK can be opened.

### 16.2 Linear Elasticity

Purpose: solve displacement and stress.

Method:
1. Define a 2D/3D elasticity weak form.
2. Set fixed and loaded boundaries.
3. Output displacement and derived stress quantities.

Acceptance:
- Displacement direction is reasonable.
- Reaction-force or energy magnitude can be explained.

### 16.3 Stokes/Navier-Stokes

Purpose: solve incompressible velocity and pressure.

Method:
1. Select a stable mixed space.
2. Make inlet/outlet/wall labels clear.
3. Check divergence or mass conservation.

Acceptance:
- Pressure reference is clear.
- Velocity field has no obvious nonphysical oscillation.

### 16.4 Transient Heat Conduction

Purpose: solve time-dependent temperature response.

Method:
1. Define the time loop and mass term.
2. Save monitored quantities at each step.
3. Output VTK at key times.

Acceptance:
- Temperature range and time scale are reasonable.

### 16.5 Eigenvalue Problem

Purpose: solve modal or stability eigenvalues.

Method:
1. Assemble stiffness/mass matrices.
2. Call the eigen solver.
3. Output the first few eigenfunctions.

Acceptance:
- Eigenvalue signs are consistent with boundary conditions.

### 16.6 Adaptive Mesh

Purpose: improve local accuracy through error indicators.

Method:
1. Solve on a coarse mesh first.
2. Refine with `adaptmesh`.
3. Compare target error or functional.

Acceptance:
- Error decreases.
- Boundary labels are not lost.

### 16.7 MPI/PETSc

Purpose: handle larger linear systems.

Method:
1. Use the parallel version and PETSc options.
2. Record core count and solver parameters.
3. Write summary from rank 0.

Acceptance:
- Parallel results are consistent with a small serial example.

### 16.8 Minimal Failure Reproduction

Purpose: locate script, label, or solver errors.

Method:
1. Trim to the minimal mesh and one equation.
2. Keep the space/boundary that triggers the error.
3. Record the FreeFEM error line.

Acceptance:
- The error is reproducible and the line number is clear.

## 17. FreeFEM Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnosers for FreeFEM; it does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/`.
- Outputs include the current backend's main entry file, subfiles, run scripts, clean scripts, and metadata.
- The generator must be idempotent: repeated execution on the same caseDict must not change user-edited inputs.
- Unmapped fields must be written as warnings or errors and must not be silently dropped.

### 17.2 Run Wrapper

- `Allrun` or equivalent scripts use only relative paths inside the current case directory.
- Executable commands can be overridden through environment variables, for example `VIBEFLOW_FREEFEM_CMD`.
- stdout/stderr must go into `logs/`; long tasks must preserve start, finish, and failure status.
- Smoke-test parameters and production-run parameters are separated, so long jobs do not hide input errors.

### 17.3 Result Parser

- Identify existence, size, modification time, and purpose of `case.edp`.
- Identify existence, size, modification time, and purpose of `mesh.msh`.
- Identify existence, size, modification time, and purpose of `results/*.vtk`.
- Identify existence, size, modification time, and purpose of `results/*.txt`.
- Identify existence, size, modification time, and purpose of `logs/freefem.log`.
- Write key metrics to `D-post/freefem_summary.csv` or a same-name JSON file.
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
7. First judge whether FreeFEM is suitable for the task; do not force it just because a template exists.
8. All FreeFEM-specific defaults must state their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives unclear: return to `vibeflow-case-dict`.
- Geometry or region naming missing: return to the geometry skill.
- Mesh, boundary, marker, group, or set inconsistent: return to the mesh skill.
- Command, library, license, MPI, or runtime environment unavailable: return to the toolchain skill.
- FreeFEM input parse failure: stay in the current skill to fix the input; do not enter reporting.
- Solve failure or nonphysical results: check the physical model, boundaries, materials, time step, mesh, and numerical controls.
- Run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user question: return to run or post-processing to add evidence.

## 20. FreeFEM-Specific Review Checklist

### 20.1 EDP Script

- Parameters are concentrated at the beginning.
- Mesh and label sources are clear.
- Output filenames will not overwrite each other.

### 20.2 Weak Form

- Bilinear/linear term signs are correct.
- Boundary conditions are not applied repeatedly.
- Unit system is consistent.

### 20.3 Results

- VTK/TXT outputs are reproducible.
- Error or conservation checks exist.
- Metrics before and after adaptivity can be compared.

### 20.9 Run and Results

- The run command can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are non-empty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended Location | Purpose |
|---|---|---|
| Script | `case.edp` | PDE source of truth |
| Log | `logs/freefem.log` | Run diagnostics |
| VTK | `results/*.vtk` | Field results |
| Text output | `results/*.txt` | Errors and monitored quantities |
| Summary | `D-post/freefem_summary.csv` | Report metrics |
| Run script | `Allrun` or equivalent script | Reproducible command |
| Clean script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate charts and tables |

## 22. Agent Self-Check Questions

- Why is this task suitable for FreeFEM rather than another backend?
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

- State why FreeFEM was selected and what its applicability limits are.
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
- Do not force tasks unsuitable for FreeFEM into a template.

## 25. FreeFEM Delivery Gates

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

- FreeFEM inputs, commands, logs, results, and post-processing scripts are complete.
- On exceptions, fallback to caseDict, geometry, mesh, toolchain, run, or postprocess is clear.
- The playbook can independently guide an agent through a minimal reproducible case.
- The delivery can be reviewed by the user instead of relying on verbal explanation.
