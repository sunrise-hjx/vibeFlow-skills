# OpenLB Playbook

## Official Entry Points

This section centralizes official documentation, manuals, tutorials, and source-code entry points. Later sections do not repeat these links.

- OpenLB website: https://www.openlb.net/
- User Guide: https://www.openlb.net/user-guide/
- Download: https://www.openlb.net/download/
- Forum: https://www.openlb.net/forum/

## 1. Backend Positioning

- Software category: lattice Boltzmann / C++ LBM / multiphysics transport.
- VibeCAE role: OpenLB is the LBM C++ framework backend in VibeCAE, suitable for lattice Boltzmann flow, heat transfer, porous media, particles, and complex-boundary research.
- Skill goal: allow the agent to generate runnable, diagnosable, reproducible, and reportable backend cases from `0-caseDict/caseDict`.
- Usage principle: first decide whether the software fits the physical problem, then generate inputs. Do not force a template only because it exists.

### Suitable Uses

- LBM flow and heat transfer.
- Porous media, particles, and complex boundaries.
- C++ applications derived from examples.
- Lattice-unit conversion.

### Unsuitable or Risky Uses

- Default first choice for ordinary industrial CFD.
- Missing source-build environment.
- Operating conditions where Mach number or relaxation time is not checked.

## 2. Agent Reading Order

1. User request and latest instructions.
2. `0-caseDict/caseDict`.
3. The current skill `SKILL.md`.
4. This playbook.
5. Existing case directories and logs.
6. Upstream geometry/mesh manifests.
7. Relevant official documentation sections.

## 3. VibeCAE Standard Directory

Recommended files and directories are listed below. Real projects may extend them, but the boundary between sources of truth and runtime artifacts must not be changed.

- `C-run/openlb/case-1/src/case.cpp`
- `C-run/openlb/case-1/input/`
- `C-run/openlb/case-1/build/`
- `C-run/openlb/case-1/results/`
- `C-run/openlb/case-1/logs/`

### Source-of-Truth and Artifact Boundary

- `caseDict` is the source of truth for physics and workflow intent.
- Input files are execution sources derived from `caseDict` and upstream artifacts.
- Logs, results, and plots are runtime artifacts and must be reproducible.
- User-provided geometry, mesh, materials, potential functions, or templates should be placed in `Ref/` or in this backend's `input/` / `imports/` directory.

## 4. Toolchain Probe

```bash
test -n "$VIBEFLOW_OPENLB_ROOT"
find "$VIBEFLOW_OPENLB_ROOT/examples" -maxdepth 2 -name "*.cpp" | head
make --version
command -v g++ || command -v mpic++
```

If probing fails, do not continue writing result conclusions. Hand off to `vibeflow-toolchain` to fix the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `converter` | Physical units to lattice units. |
| `superGeometry` | Material numbers and geometry. |
| `indicator` | Geometry function. |
| `dynamics` | Lattice dynamics. |
| `boundary condition` | Assigned by material number. |
| `collideAndStream` | Time integration. |
| `VTK writer` | Output writer. |

## 6. caseDict Mapping

| caseDict meaning | Backend expression |
|---|---|
| `domain` | Indicator/cuboid geometry. |
| `geometry` | STL reader or material number. |
| `properties` | Converter. |
| `boundaries` | Material-specific BCs. |
| `execution` | Time loop. |
| `outputs` | VTK, statistics, probes. |

### Mapping Principles

- Names must be stable. Boundaries, regions, and materials must not be renamed ad hoc.
- Unit conversion must be recorded explicitly.
- Backend-unsupported `caseDict` fields must not be silently ignored; record the limitation.
- Derived parameters must state the formula and source.
- When multiple backends share one case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Select an example.
2. Copy the C++ application.
3. Configure the converter.
4. Build the geometry.
5. Assign material numbers.
6. Configure dynamics.
7. Configure boundaries.
8. Initialize `rho` and `u`.
9. Compile.
10. Run a short test.
11. Output VTK/statistics.
12. Record artifacts, logs, errors, and validation status.
13. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
// 1. include OpenLB headers
// 2. define converter
// 3. build geometry and material numbers
// 4. prepare lattice dynamics
// 5. set boundary conditions
// 6. initialize fields
// 7. time loop: collideAndStream, statistics, VTK output
```

The skeleton is only a smoke-test or template starting point. Before real engineering use, complete physics, boundaries, materials, and outputs according to `caseDict`.

## 9. Input File Writing Rules

1. Write the smallest parseable input first, then add physical complexity.
2. Separate modules with clear comments.
3. Preserve field names from `caseDict` instead of introducing source-less constants.
4. Split complex inputs into includes or subfiles when useful, but keep the main entry readable.
5. Use paths relative to the current case or passed by environment variables.
6. Generators should be idempotent; repeated runs must not destroy user-edited inputs.
7. Input files must contain output settings, so runs do not finish without evidence.
8. Input files must include enough logs or monitored quantities.
9. All approximations, defaults, and software limitations must be recorded in comments or validation notes.
10. Version-sensitive keywords must be logged together with the tool version.

## 10. Files and Outputs

| File/output | Purpose |
|---|---|
| `results/*.vti/vtm` | VTK fields. |
| `logs/build.log` | Build log. |
| `logs/run.log` | Run log. |
| `statistics.csv` | Convergence and target metrics. |
| `geometry.vti` | Material-number check. |

### Output Management Rules

- Always preserve raw solver outputs.
- Put derived plots and CSV files under `D-post` or the current case `results/` directory.
- Reference summaries of large files in reports; do not copy the full content.
- Restart files are for continuation runs, not final evidence by themselves.
- Post-processing scripts must regenerate all plots from raw results.

## 11. Post-Processing Strategy

1. Parse logs first and confirm the run succeeded.
2. Read structured outputs and generate key curves.
3. Generate field visualizations or screenshots.
4. Generate summary tables and report evidence last.
5. If the results cannot answer the user's question, return to the run or modeling stage rather than forcing a conclusion.

## 12. Common Diagnostic Matrix

| Symptom | Common cause | Action |
|---|---|---|
| Compile failure | Version/Makefile mismatch. | Copy from an example of the same version. |
| Blow-up | Unreasonable lattice parameters. | Adjust the converter. |
| Invalid boundary | Wrong material number. | Output geometry VTK. |
| STL error | Geometry is not closed or has wrong scale. | Return to geometry. |
| Too slow | Resolution or output frequency too high. | Adjust resolution. |

## 13. OpenLB Validation Matrix

This section keeps only OpenLB-specific executable checks; do not replace it with generic "check logs or outputs" advice.

| Dimension | Required check | If it fails |
|---|---|---|
| Unit conversion | `UnitConverter` physical length, velocity, viscosity, density, and lattice resolution match `caseDict`. | Recompute lattice parameters and Re/Ma. |
| Descriptor/dynamics | D2Q9/D3Q19, BGK/MRT/Smagorinsky/thermal descriptors match the physics objective. | Re-select the model; do not force a cavity template. |
| Geometry indicator | `SuperGeometry` material numbers represent fluid, walls, inlet, outlet, and other regions, with nonzero counts. | Fix indicator or STL/geometry mapping. |
| Boundary conditions | Inlet velocity, outlet pressure, walls, periodic boundaries, or bounce-back match material numbers. | Fix material numbers and boundary setup. |
| Initialization | Density, velocity, temperature, and equilibrium initialization are complete. | Add `defineRhoU` / `iniEquilibrium`. |
| Stability | Lattice velocity, Mach, omega/tau, and residual/error in logs are reasonable. | Adjust resolution, time step, relaxation time, or inlet velocity. |
| Output | VTK/VTI, images, statistics, and monitored quantities cover objectives. | Add `SuperVTMwriter` or data output. |
| Parallel | Load balancer, cuboids, and halo communication run without MPI errors. | Smoke-test serial first, then enable parallel. |

### Validation Order

1. Verify that command-line tools can read input files and paths.
2. Verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Run the minimum number of steps or a minimal time window to catch syntax, loading, and initialization errors.
4. Inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are nonempty, have clear units, and can be reproduced by post-processing scripts.

## 14. OpenLB Project Organization

Recommended directories and key files:

```text
C-run/openlb/case-1/case.cpp
C-run/openlb/case-1/Makefile
C-run/openlb/case-1/tmp/
C-run/openlb/case-1/logs/openlb.log
D-post/openlb_postprocess.py
```

Core input/output files:

- `case.cpp`
- `Makefile`
- `tmp/vtkData/*.vti`
- `tmp/imageData/`
- `logs/openlb.log`

Recommended commands:

- `make`
- `./case`
- `mpirun -np N ./case` when built for parallel execution

Organization principles:

- Keep the main entry short and clear; move long meshes, material libraries, functions, or data files to subdirectories.
- Use relative paths or environment variables; do not write local absolute paths.
- Manage generated files separately from user imports, so regeneration does not overwrite user material.
- Record commands, versions, working directories, and core input files in logs or manifests for every run.

## 15. OpenLB Modeling Points

### C++ Source

- Parameters are centralized in the `caseDict` mapping section.
- `UnitConverter` output is saved.
- Material numbers are clearly commented.

### LBM Stability

- Mach number is conservative.
- tau/omega is reasonable.
- Initial conditions and boundaries do not conflict.

### Output

- VTK/VTI can be opened.
- Statistics include physical-unit conversion.
- Large-file output frequency is controlled.

## 16. Task Recipes

### 16.1 Cavity Smoke Test

Purpose: confirm OpenLB compilation, execution, and VTK output.

Method:
1. Start from a minimal lid-driven cavity example.
2. Configure `UnitConverter` and D2Q9.
3. Run a short case and output VTK.

Acceptance:
- Compilation succeeds.
- The velocity field is nonzero and has no NaN.

### 16.2 Poiseuille / Pipe Flow

Purpose: validate inlet/outlet and viscous flow.

Method:
1. Define channel geometry.
2. Apply inlet velocity or pressure gradient.
3. Compare the velocity profile with the analytical solution.

Acceptance:
- Profile error can be reported.

### 16.3 External Flow Around an Object

Purpose: compute drag, lift, and wake vortices.

Method:
1. Import or construct the obstacle.
2. Set inlet, outlet, wall/far-field boundaries.
3. Monitor force coefficients.

Acceptance:
- Re/Ma are reasonable.
- The drag curve stabilizes.

### 16.4 Porous Media

Purpose: compute permeability or pressure drop.

Method:
1. Use material numbers to distinguish solid and fluid.
2. Apply pressure difference or body force.
3. Compute volume-averaged velocity.

Acceptance:
- Darcy relation is reasonable in magnitude.

### 16.5 Thermal LBM

Purpose: compute temperature field or natural convection.

Method:
1. Select thermal dynamics.
2. Set temperature boundaries and buoyancy terms.
3. Output temperature and velocity.

Acceptance:
- Temperature range is reasonable.

### 16.6 Mesh / Resolution Sensitivity

Purpose: check lattice-resolution effects.

Method:
1. Change resolution.
2. Keep physical Re and geometry dimensions fixed.
3. Compare force, pressure drop, or error.

Acceptance:
- Target quantities approach stability.

### 16.7 Performance / Parallel Run

Purpose: evaluate large-case efficiency.

Method:
1. Record cuboid count and MPI process count.
2. Compare wall time and output volume.

Acceptance:
- Parallel outputs do not conflict.

### 16.8 Minimal Failure Reproduction

Purpose: locate compile, material-number, or stability errors.

Method:
1. Keep the minimal geometry and boundary.
2. Shorten the run.
3. Record the first compile or runtime error.

Acceptance:
- The failure is reproducible and the root-cause category is clear.

## 17. OpenLB Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnostics for OpenLB; it does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/` files.
- Outputs include the current backend entry files, subfiles, run script, clean script, and metadata.
- The generator must be idempotent: repeating it with the same `caseDict` must not alter user-edited inputs.
- Unmapped fields must be written to warnings or errors, not silently dropped.

### 17.2 Run Wrapper

- `Allrun` or an equivalent script must use only relative paths inside the current case directory.
- Executable commands should be overridable through environment variables, such as `VIBEFLOW_OPENLB_CASE_CMD`.
- stdout/stderr must go to `logs/`; long tasks must preserve start, finish, and failure status.
- Keep smoke-test parameters separate from formal run parameters, so long runs do not hide input errors.

### 17.3 Result Parser

- Identify existence, size, modification time, and purpose of `case.cpp`.
- Identify existence, size, modification time, and purpose of `Makefile`.
- Identify existence, size, modification time, and purpose of `tmp/vtkData/*.vti`.
- Identify existence, size, modification time, and purpose of `tmp/imageData/`.
- Identify existence, size, modification time, and purpose of `logs/openlb.log`.
- Write key metrics to `D-post/openlb_summary.csv` or a same-purpose JSON file.
- On parse failure, record missing files, empty files, format errors, and version incompatibility.

### 17.4 Diagnostic Categories

- `toolchain.commandMissing`
- `input.syntax`
- `input.reference`
- `meshOrGeometry.mapping`
- `physics.model`
- `numerics.convergence`
- `postprocess.missingOutput`

## 18. Agent Execution Rules

1. Every generated file must be traceable to `0-caseDict/caseDict`, an upstream manifest, or user-provided `Ref/` files.
2. Run commands must be written to `Allrun` or an equivalent script, not kept only as one-off terminal history.
3. stdout/stderr, versions, working directories, and input snapshots must be preserved.
4. On failure, locate the first fatal/error; do not infer the root cause from only the last log line.
5. Post-processing scripts must regenerate plots from raw outputs; manual screenshots are not the only evidence.
6. Do not overwrite user-edited inputs; generators write only to the current backend case directory or an explicit generated directory.
7. Decide whether OpenLB fits the task before applying a template.
8. All OpenLB-specific defaults must state their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives are unclear: return to `vibeflow-case-dict`.
- Geometry or region naming is missing: return to the geometry skill.
- Mesh, boundary, marker, group, or set names are inconsistent: return to the mesh skill.
- Commands, libraries, license state, MPI, or runtime environment are unavailable: return to the toolchain skill.
- OpenLB input parsing fails: stay in this skill and fix inputs; do not enter reporting.
- Solver fails or results are nonphysical: inspect physical model, boundaries, materials, time step, mesh, and numerical controls.
- The run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user question: return to the run or post-processing stage for evidence.

## 20. OpenLB Review Checklist

### 20.1 C++ Source

- Parameters are centralized in the `caseDict` mapping section.
- `UnitConverter` output is saved.
- Material numbers are clearly commented.

### 20.2 LBM Stability

- Mach number is conservative.
- tau/omega is reasonable.
- Initial conditions and boundaries do not conflict.

### 20.3 Output

- VTK/VTI can be opened.
- Statistics include physical-unit conversion.
- Large-file output frequency is controlled.

### 20.9 Run and Results

- Run commands can be copied and rerun.
- The first log error has been handled or recorded.
- Output files exist, are nonempty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended location | Purpose |
|---|---|---|
| Source | `case.cpp` | OpenLB source of truth. |
| Build | `Makefile` / build logs | Build evidence. |
| Run log | `logs/openlb.log` | Stability and parameters. |
| VTK | `tmp/vtkData/` | Field results. |
| Statistics CSV | `D-post/openlb_summary.csv` | Metrics. |
| Run script | `Allrun` or equivalent | Reproducible commands. |
| Clean script | `Allclean` or equivalent | Clean artifacts while preserving sources of truth. |
| Post-processing script | `D-post/` | Regenerate plots and tables. |

## 22. Agent Self-Check Questions

- Why is this task suitable for OpenLB rather than another backend?
- Are the unit system, coordinate system, time scale, or nondimensionalization clear?
- Which parameters come from the user, and which come from defaults or public sources?
- Can input files be rebuilt from `caseDict` and manifests?
- Are boundaries, regions, materials, markers, sets, or groups nonempty and stably named?
- What is the first error/warning in the run log, and does it block delivery?
- Do result files contain the quantities the user actually cares about?
- Was a minimal smoke test, order-of-magnitude check, or benchmark performed?
- Can post-processing plots be regenerated from raw outputs by script?
- Do report conclusions go beyond the current evidence?

## 23. Report Delivery Requirements

- Explain why OpenLB was selected and where its applicability ends.
- List input files, versions, commands, and run directories.
- List materials, models, boundaries, initial conditions, units, and mesh/geometry sources.
- Explain solver settings, time-step/iteration controls, and convergence or stability evidence.
- Provide key outputs, plots, tables, and post-processing script paths.
- List failures, warnings, limitations, assumptions, and unverified items.
- Provide reproducible commands.

## 24. Prohibited Practices

- Do not invent keywords, cards, command-line options, or output formats from memory.
- Do not generate formal conclusions when the unit system and boundary meanings are unclear.
- Do not treat a tutorial default as a user-confirmed engineering parameter.
- Do not overwrite user-imported files.
- Do not ignore the first fatal/error.
- Do not treat successful visualization as numerical credibility.
- Do not hide nonconvergence, divergence, NaN, negative volume, empty markers, or missing outputs.
- Do not force a problem unsuitable for OpenLB into a template.

## 25. OpenLB Delivery Gates

### 25.1 Before Formal Run

- Objectives, units, materials, boundaries, and output goals are clear in `caseDict`.
- Main input files and all includes/imports resolve from the current case directory.
- Toolchain probing passed, or the unavailable reason is recorded.
- Geometry/mesh/region/boundary mapping has been checked.
- Output requests cover the quantities needed to answer the user question.

### 25.2 Before Post-Processing

- Run logs exist and the first error has been checked.
- Raw result files exist and are nonempty.
- Key monitored quantities, residuals, energy, reaction forces, flow rates, temperature, or objective functions can be read.
- Failed or divergent runs have not been packaged as successful plots.

### 25.3 Before Reporting

- Plots and tables have units and data sources.
- Conclusions cite input, log, or result evidence.
- Limitations, warnings, and unverified items are listed.
- Reproducible commands are written clearly.
- `caseDict` artifacts and errors are traceable.

### 25.4 Completion Conditions

- OpenLB inputs, commands, logs, results, and post-processing scripts are complete.
- Exceptions can be clearly routed back to `caseDict`, geometry, mesh, toolchain, run, or postprocess.
- The playbook can independently guide an agent through a minimal reproducible case.
- Delivery can be reviewed by the user without relying on oral explanation.
