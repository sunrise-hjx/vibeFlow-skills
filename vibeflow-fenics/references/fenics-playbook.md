# FEniCSx Playbook

## Official Resources

This section centralizes official documentation, manuals, tutorials, and source entry points; links are not repeated later.
- FEniCSx docs: https://docs.fenicsproject.org/
- FEniCS documentation: https://fenicsproject.org/documentation/
- DOLFINx Python API: https://docs.fenicsproject.org/dolfinx/main/python/
- UFL docs: https://docs.fenicsproject.org/ufl/main/
- DOLFINx repository: https://github.com/FEniCS/dolfinx

## 1. Backend Positioning

- Software category: PDE / FEM weak form / Python algorithm prototype.
- VibeCAE role: FEniCSx is VibeCAE's Python backend for custom PDEs, weak forms, finite-element algorithms, optimization, and inverse problems. It is not a fixed engineering black-box solver; it directly translates mathematical forms into assembly and PETSc solves.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software fits the physical problem, then generate input; do not force-fit a template simply because it exists.

### Suitable Uses
- PDE prototypes such as Poisson, elasticity, Stokes/Navier-Stokes, heat conduction, and reaction-diffusion.
- Direct UFL expression of weak forms.
- Optimization, inverse problems, error estimation, and material-coefficient fields.
- Python combined with PETSc/MPI.

### Unsuitable or Use with Care
- For standard structural-engineering delivery, CalculiX/Code_Aster are more stable.
- For industrial CFD template cases, OpenFOAM/SU2 are more mature.
- If the user provides only geometry and loads without weak-form information, clarify through caseDict first.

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
- `C-run/fenics/case-1/solve.py`
- `C-run/fenics/case-1/parameters.json`
- `C-run/fenics/case-1/mesh/mesh.xdmf`
- `C-run/fenics/case-1/mesh/tags.xdmf`
- `C-run/fenics/case-1/results/`
- `C-run/fenics/case-1/logs/`
- `D-post/fenics_postprocess.py`

### Source-of-Truth and Artifact Boundary
- `caseDict` is the source of truth for physics and workflow.
- Input files are executable sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and figures are run artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potential functions, or templates should be placed in `Ref/` or the current backend's `input/`/`imports/`.

## 4. Toolchain Probe

```bash
PYTHON="${VIBEFLOW_FENICS_PYTHON:-python3}"
"$PYTHON" -c "import dolfinx, ufl, basix, petsc4py"
"$PYTHON" C-run/fenics/case-1/solve.py
mpirun -np 4 "$PYTHON" C-run/fenics/case-1/solve.py
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `UFL` | Weak-form symbolic language. |
| `DOLFINx` | Mesh, function spaces, assembly, and IO. |
| `Basix` | Finite-element basis functions. |
| `FFCx` | Form compiler. |
| `PETSc` | Linear/nonlinear solvers. |
| `FunctionSpace` | Discrete space for variables. |
| `MeshTags` | Region and boundary tags. |

## 6. caseDict Mapping

| caseDict semantics | Backend expression |
|---|---|
| `regions` | cell tags + `dx(tag)` |
| `boundaries` | facet tags + `ds(tag)` |
| `materials` | `Constant`, `Function`, or cell-wise coefficient |
| `equations` | UFL forms |
| `solverSettings` | PETSc options |
| `outputs` | XDMF/VTU/CSV/JSON |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- Unsupported caseDict fields must not be silently ignored; write them into limitations.
- Derived parameters must state their formula and source.
- When multiple backends share the same case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Confirm the PDE and weak form.
2. Read or generate an XDMF mesh.
3. Read cell/facet tags.
4. Build a FunctionSpace or mixed space.
5. Define Trial/Test/Function objects.
6. Define UFL forms.
7. Construct boundary conditions.
8. Select LinearProblem or NonlinearProblem.
9. Configure PETSc options.
10. Run a smoke test.
11. Output XDMF/VTU/CSV.
12. Compute error, conservation, or objective functions.
13. Record run artifacts, logs, errors, and validation status.
14. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
from mpi4py import MPI
from petsc4py import PETSc
import ufl
from dolfinx import fem, io

comm = MPI.COMM_WORLD
with io.XDMFFile(comm, "mesh/mesh.xdmf", "r") as xdmf:
    mesh = xdmf.read_mesh(name="Grid")

V = fem.functionspace(mesh, ("Lagrange", 1))
u = ufl.TrialFunction(V)
v = ufl.TestFunction(V)
a = ufl.inner(ufl.grad(u), ufl.grad(v)) * ufl.dx
L = fem.Constant(mesh, PETSc.ScalarType(1.0)) * v * ufl.dx
problem = fem.petsc.LinearProblem(a, L, bcs=[], petsc_options={"ksp_type":"preonly", "pc_type":"lu"})
uh = problem.solve()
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
| `results/*.xdmf` | Field results |
| `results/*.vtu` | ParaView visualization |
| `results/summary.json` | Error, conservation, and solver information |
| `logs/petsc.log` | Solver diagnostics |
| `results/probes.csv` | Sampling curves |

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
| `ModuleNotFoundError` | Python environment lacks dolfinx | Switch to toolchain. |
| facet tag ineffective | Mesh-tag dimension or name is wrong | Check Gmsh/XDMF conversion. |
| PETSc diverged | Missing BC or singular system | Check nullspace and constraints. |
| shape mismatch | UFL tensor dimension error | Check scalar/vector/mixed spaces. |
| parallel IO failure | Rank-0-only IO | Use MPI-aware IO. |

## 13. FEniCSx Validation Matrix

This section keeps only FEniCSx-specific executable checks; do not add vague "check logs or outputs" items here.

| Dimension | Required check | Handling on failure |
|---|---|---|
| weak form | Trial/test/function, integration domains, boundary integrals, and governing equation in UFL are consistent. | Return to equation derivation; do not only tune PETSc parameters. |
| mesh tags | cell tags and facet tags map to boundary conditions and material regions, and are distributed correctly under MPI. | Fix meshio/gmsh conversion and tag reading. |
| function spaces | Element order, continuity, mixed space, and variable dimensions match the PDE. | Choose `functionspace`/mixed element again. |
| boundary conditions | Dirichlet/Neumann/Robin boundaries use correct tags, and strong/weak imposition is explained. | Fix facet tags or BC definitions. |
| solver | Linear/nonlinear problems choose PETSc KSP/SNES parameters, and residuals/tolerances are recorded. | Adjust preconditioner, scaling, initial value, or nonlinear step size. |
| parallel consistency | Inputs, outputs, and reduction metrics are consistent under MPI; only rank 0 writes summaries. | Fix parallel IO and ghost updates. |
| output fields | XDMF/BP contains target functions, and time series can be reread. | Add write logic and function names. |
| numerical check | Simple PDEs have MMS/analytical-solution/conservation or residual checks. | Add a benchmark; do not replace validation with pretty pictures. |

### Validation Order

1. First verify that input files and paths can be read by the command-line tool.
2. Then verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum steps or minimum time window and confirm no syntax, loading, or initialization errors occur.
4. Then inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are nonempty, have clear units, and can be reproduced by post-processing scripts.

## 14. FEniCSx Project Organization

Recommended directories and key files:

```text
C-run/fenics/case-1/solve.py
C-run/fenics/case-1/mesh/
C-run/fenics/case-1/results/
C-run/fenics/case-1/logs/solve.log
D-post/fenics_postprocess.py
```

Core input/output files:

- `solve.py`
- `mesh.xdmf`/`mesh.msh`
- `results/*.xdmf`
- `results/*.bp`
- `logs/solve.log`

Recommended run commands:

- `python solve.py`
- `mpirun -n N python solve.py`

Organization principles:
- Keep the main entry file short and clear; split large meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user material on regeneration.
- For every run, record the command, version, working directory, and core input files in logs or a manifest.

## 15. FEniCSx Modeling Points

### Python Solver Script

- No hard-coded user-local absolute paths.
- Rank logic is clear under MPI.
- Physical parameters are read from caseDict or a parameter file.

### Weak Form and Boundaries

- UFL symbols and units are consistent.
- Boundary tags are nonempty.
- Natural and essential boundaries are not applied redundantly.

### Results

- XDMF/BP can be reread.
- Summary CSV contains residuals and target quantities.
- Error or conservation checks exist.

## 16. Task Recipes

### 16.1 Poisson Smoke Test

Purpose: confirm mesh, tags, FEniCSx, PETSc, and output chain.

Method:
1. Build or read a simple 2D/3D mesh.
2. Define `V`, `u`, `v`, source term, and Dirichlet boundary.
3. Solve the linear system and output XDMF.

Acceptance:
- L2 error or residual can be computed.
- Boundary values satisfy the setting.

### 16.2 Linear Elasticity

Purpose: compute structural displacement and stress post-processing quantities.

Method:
1. Define a vector function space.
2. Write strain, stress, and weak form.
3. Fix boundaries and apply load or body force.
4. Project/interpolate stress or export displacement.

Acceptance:
- Reaction force or energy has a reasonable order of magnitude.
- Stress post-processing method is documented.

### 16.3 Transient Heat Conduction

Purpose: compute temperature evolution over time.

Method:
1. Define time discretization.
2. Set initial values, heat source, and boundaries.
3. Write results at each step and record monitor points.

Acceptance:
- Time-step convergence trend is reasonable.
- Temperature range is explainable.

### 16.4 Stokes/Navier-Stokes

Purpose: compute velocity-pressure coupling.

Method:
1. Use a mixed space or splitting scheme.
2. Set inlet, outlet, and wall boundaries.
3. Check zero-mean pressure or a reference point.

Acceptance:
- Mass-conservation error can be reported.
- Pressure field has no unconstrained drift.

### 16.5 Nonlinear PDE

Purpose: handle material nonlinearity, reaction-diffusion, or large-deformation prototypes.

Method:
1. Define residual and Jacobian.
2. Use SNES/Newton parameters.
3. Record iterations and failure reasons.

Acceptance:
- Initial value and continuation strategy are clear.
- Nonlinear residual decreases.

### 16.6 Mesh/Order Sensitivity

Purpose: evaluate h/p convergence.

Method:
1. Keep the physical problem fixed.
2. Change mesh size or element order.
3. Compute error, target functional, or conservation error.

Acceptance:
- Convergence trend is consistent with theory or experience.

### 16.7 Parameter Sweep

Purpose: compare materials, source terms, boundaries, or geometry parameters.

Method:
1. Use an independent directory for every parameter combination.
2. Summary CSV records parameters, residuals, and target quantities.
3. Failed samples preserve logs.

Acceptance:
- Trend plots do not hide failed cases.

### 16.8 Minimal Failure Reproduction

Purpose: localize UFL, tag, PETSc, or parallel-IO problems.

Method:
1. Reduce to the smallest mesh and one equation.
2. Preserve the function space and BC that trigger the error.
3. Record Python traceback and PETSc error.

Acceptance:
- The error is reproducible and root cause is clear.

## 17. FEniCSx Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnosers for FEniCSx, not modifying the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/` files.
- Outputs are the backend main entry file, subfiles, run script, clean script, and metadata.
- The generator must be idempotent: repeated execution with the same caseDict does not change user manual input.
- Unmapped fields must be written into warnings or errors and must not be silently dropped.

### 17.2 Run Wrapper

- `Allrun` or an equivalent script uses only relative paths inside the current case directory.
- Executable commands can be overridden through environment variables, for example `VIBEFLOW_FENICS_PYTHON`.
- stdout/stderr must go to `logs/`; long tasks should preserve start, end, and failure status.
- Smoke-test and formal-run parameters are separated so long tasks do not hide input errors.

### 17.3 Result Parser

- Identify the existence, size, modification time, and purpose of `solve.py`.
- Identify the existence, size, modification time, and purpose of `mesh.xdmf`/`mesh.msh`.
- Identify the existence, size, modification time, and purpose of `results/*.xdmf`.
- Identify the existence, size, modification time, and purpose of `results/*.bp`.
- Identify the existence, size, modification time, and purpose of `logs/solve.log`.
- Write key metrics to `D-post/fenics_summary.csv` or a same-name JSON file.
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
7. First judge whether FEniCSx fits the task; do not force-fit only because a template exists.
8. Every FEniCSx-specific default must state its source, applicability, and risk.

## 19. Stage Fallback Rules

- Unclear requirements, units, materials, or physical objectives: return to `vibeflow-case-dict`.
- Missing geometry or region naming: return to the geometry skill.
- Inconsistent mesh, boundaries, markers, groups, or sets: return to the mesh skill.
- Commands, libraries, licenses, MPI, or runtime environment unavailable: return to the toolchain skill.
- FEniCSx input parsing failed: stay in this skill and fix input; do not enter reporting.
- Solve failure or nonphysical results: check physical model, boundaries, materials, time step, mesh, and numerical control.
- Run succeeded but target outputs are missing: add output requests and rerun.
- Results cannot answer the user's question: return to run or post-processing for evidence.

## 20. FEniCSx-Specific Review Checklist

### 20.1 Python Solver Script

- No hard-coded user-local absolute paths.
- Rank logic is clear under MPI.
- Physical parameters are read from caseDict or a parameter file.

### 20.2 Weak Form and Boundaries

- UFL symbols and units are consistent.
- Boundary tags are nonempty.
- Natural and essential boundaries are not applied redundantly.

### 20.3 Results

- XDMF/BP can be reread.
- Summary CSV contains residuals and target quantities.
- Error or conservation checks exist.

### 20.9 Run and Results

- The run command can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are nonempty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended location | Purpose |
|---|---|---|
| Solver script | `solve.py` | PDE source of truth |
| Mesh | `mesh.xdmf`/`mesh.msh` | Discrete domain |
| Log | `logs/solve.log` | Solver diagnostics |
| Results | `results/*.xdmf` or `*.bp` | Field output |
| Summary | `D-post/fenics_summary.csv` | Metrics and errors |
| Run script | `Allrun` or equivalent script | Reproduce the command |
| Clean script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate figures and tables |

## 22. Agent Self-Check Questions

- Why is this task suitable for FEniCSx rather than another backend?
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

- Explain why FEniCSx was chosen and its applicability boundary.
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
- Do not force a problem FEniCSx is unsuitable for into a template.

## 25. FEniCSx Delivery Gates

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

- FEniCSx inputs, commands, logs, results, and post-processing scripts are complete.
- On exceptions, the workflow can clearly fall back to caseDict, geometry, mesh, toolchain, run, or postprocess.
- The playbook can independently guide the agent through one minimal reproducible case.
- The deliverable can be reviewed by the user without relying on verbal explanation.
