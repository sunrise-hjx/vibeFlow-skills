# Nektar++ Playbook

## Official Entry Points

This section centralizes official documentation, manuals, tutorials, and source-code entry points. Later sections do not repeat these links.

- Documentation: https://www.nektar.info/getting-started/documentation/
- User Guide: https://doc.nektar.info/userguide/latest/
- Tutorials: https://www.nektar.info/notebooks/
- FieldConvert tutorial: https://www.nektar.info/notebooks/tutorials/fieldconvert-01/
- NekMesh tutorial: https://www.nektar.info/notebooks/tutorials/nekmesh-01/

## 1. Backend Positioning

- Software category: spectral/hp high-order elements / high-accuracy CFD / PDE.
- VibeCAE role: Nektar++ is the spectral/hp element backend in VibeCAE, suitable for high-order flow, wave, stability, and research-grade PDE studies.
- Skill goal: allow the agent to generate runnable, diagnosable, reproducible, and reportable backend cases from `0-caseDict/caseDict`.
- Usage principle: first decide whether the software fits the physical problem, then generate inputs. Do not force a template only because it exists.

### Suitable Uses

- High-order incompressible or compressible flow.
- Vortex dynamics, stability, and wave problems.
- High-order mesh and error studies.
- FieldConvert/NekMesh post-processing pipelines.

### Unsuitable or Risky Uses

- Fast industrial RANS replacement on coarse meshes.
- Complex CAD without high-order mesh awareness.
- Cases that only need simple structural FEM.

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

- `C-run/nektar/case-1/mesh.xml`
- `C-run/nektar/case-1/session.xml`
- `C-run/nektar/case-1/results/`
- `C-run/nektar/case-1/logs/`
- `D-post/nektar_postprocess.py`

### Source-of-Truth and Artifact Boundary

- `caseDict` is the source of truth for physics and workflow intent.
- Input files are execution sources derived from `caseDict` and upstream artifacts.
- Logs, results, and plots are runtime artifacts and must be reproducible.
- User-provided geometry, mesh, materials, potential functions, or templates should be placed in `Ref/` or in this backend's `input/` / `imports/` directory.

## 4. Toolchain Probe

```bash
NekMesh input.msh mesh.xml
IncNavierStokesSolver mesh.xml session.xml
FieldConvert mesh.xml session.xml output.fld output.vtu
FieldConvert -m qualitymetric mesh.xml quality.vtu
```

If probing fails, do not continue writing result conclusions. Hand off to `vibeflow-toolchain` to fix the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `mesh.xml` | Mesh and composites. |
| `session.xml` | Physics and solver configuration. |
| `EXPANSIONS` | Order and basis. |
| `BOUNDARYREGIONS` | Boundary regions. |
| `FILTERS` | Outputs and monitoring. |
| `FieldConvert` | Conversion and post-processing. |
| `NekMesh` | Mesh conversion and high-order processing. |

## 6. caseDict Mapping

| caseDict meaning | Backend expression |
|---|---|
| `mesh` | Mesh XML/composites. |
| `variables` | `VARIABLES` / fields. |
| `parameters` | `PARAMETERS`. |
| `boundaries` | `BOUNDARYREGIONS` / `BOUNDARYCONDITIONS`. |
| `outputs` | `FILTERS`, `.fld`, `.chk`. |
| `postProcessing` | FieldConvert. |

### Mapping Principles

- Names must be stable. Boundaries, regions, and materials must not be renamed ad hoc.
- Unit conversion must be recorded explicitly.
- Backend-unsupported `caseDict` fields must not be silently ignored; record the limitation.
- Derived parameters must state the formula and source.
- When multiple backends share one case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Prepare mesh XML.
2. Prepare session XML.
3. Configure expansions.
4. Configure variables.
5. Configure parameters.
6. Configure boundary and initial conditions.
7. Run a short solver test.
8. Convert results to VTU with FieldConvert.
9. Check high-order mesh quality.
10. Post-process error or conservation metrics.
11. Record artifacts, logs, errors, and validation status.
12. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
<NEKTAR>
  <EXPANSIONS>
    <E COMPOSITE="C[0]" NUMMODES="5" TYPE="MODIFIED" FIELDS="u,v,p" />
  </EXPANSIONS>
  <CONDITIONS>
    <PARAMETERS>
      <P> TimeStep = 0.001 </P>
      <P> NumSteps = 100 </P>
    </PARAMETERS>
  </CONDITIONS>
</NEKTAR>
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
| `*.fld` | Field output. |
| `*.chk` | Checkpoint. |
| `*.vtu` | ParaView data. |
| `quality.vtu` | Mesh quality. |
| `logs` | Solver and FieldConvert logs. |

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
| XML parse error | XML formatting error. | Minimize and validate XML. |
| boundary missing | Region/composite mismatch. | Inspect mesh XML. |
| unstable | dt, aliasing, or BC issue. | Reduce dt and inspect numerics. |
| FieldConvert fail | Field mismatch. | Use the same mesh/session. |
| rough display | High-order result shown with low subdivision. | Increase FieldConvert subdivision. |

## 13. Nektar++ Validation Matrix

This section keeps only Nektar++-specific executable checks; do not replace it with generic "check logs or outputs" advice.

| Dimension | Required check | If it fails |
|---|---|---|
| Session XML | `PARAMETERS`, `SOLVERINFO`, `VARIABLES`, `BOUNDARYREGIONS`, `BOUNDARYCONDITIONS`, and `EXPANSIONS` are complete. | Fix the session; do not only swap the solver executable. |
| Mesh and boundaries | Composites and boundary regions in the mesh match XML references. | Return to NekMesh or mesh conversion. |
| Variable set | Variable names match the solver, such as `u,v,w,p` for common incompressible cases and an advected scalar for ADR. | Fix `VARIABLES` and boundary conditions. |
| Expansion order | Polynomial order, basis, and element type in `EXPANSIONS` fit the problem. | Adjust p-order or the mesh. |
| Time step/CFL | CFL, dt, and output frequency are reasonable for explicit or semi-implicit settings. | Reduce dt or adjust discretization. |
| Boundary conditions | Wall, inlet, outlet, periodic, or symmetry conditions match the solver type. | Fix `BOUNDARYCONDITIONS` and region IDs. |
| Checkpoints/results | `*.chk`/`*.fld` are generated and can be converted by FieldConvert. | Add output parameters or fix the run directory. |
| Spectral convergence | High-order methods include p/h sensitivity checks and are not judged with first-order mesh thinking only. | Run order or mesh convergence. |

### Validation Order

1. Verify that command-line tools can read input files and paths.
2. Verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Run the minimum number of steps or a minimal time window to catch syntax, loading, and initialization errors.
4. Inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are nonempty, have clear units, and can be reproduced by post-processing scripts.

## 14. Nektar++ Project Organization

Recommended directories and key files:

```text
C-run/nektar/case-1/session.xml
C-run/nektar/case-1/mesh.xml
C-run/nektar/case-1/logs/nektar.log
C-run/nektar/case-1/results/
D-post/nektar_postprocess.py
```

Core input/output files:

- `session.xml`
- `mesh.xml`
- `*.fld`
- `*.chk`
- `*.vtu`
- `logs/nektar.log`

Recommended commands:

- `IncNavierStokesSolver session.xml`
- `CompressibleFlowSolver session.xml`
- `ADRSolver session.xml`
- `FieldConvert session.xml output.fld output.vtu`

Organization principles:

- Keep the main entry short and clear; move long meshes, material libraries, functions, or data files to subdirectories.
- Use relative paths or environment variables; do not write local absolute paths.
- Manage generated files separately from user imports, so regeneration does not overwrite user material.
- Record commands, versions, working directories, and core input files in logs or manifests for every run.

## 15. Nektar++ Modeling Points

### XML

- Region IDs exist.
- Variables match the solver.
- Parameter units and nondimensionalization are explained.

### High-Order Discretization

- p-order and basis are explicit.
- CFL is conservative.
- Filtering and stabilization have a rationale.

### Output

- `.fld`/`.chk` can be converted to `.vtu`.
- Time series and averaged quantities are reproducible.

## 16. Task Recipes

### 16.1 Advection-Diffusion Smoke Test

Purpose: confirm XML, mesh, and FieldConvert.

Method:
1. Use a simple 2D mesh.
2. Define ADR variables and boundaries.
3. Run for a short time and convert to VTU.

Acceptance:
- Logs have no XML or region errors.
- VTU can be opened.

### 16.2 Incompressible Flow

Purpose: solve velocity, pressure, and vortex structures.

Method:
1. Select `IncNavierStokesSolver`.
2. Set inlet, wall, outlet, and Re.
3. Record CFL and residuals/energy.

Acceptance:
- Mass conservation and boundary velocities are reasonable.

### 16.3 Compressible Flow

Purpose: solve density, momentum, energy, and shocks/waves.

Method:
1. Select `CompressibleFlowSolver`.
2. Set initial conditions, gas constants, and boundaries.
3. Control CFL and limiter settings.

Acceptance:
- No nonphysical negative density or pressure.

### 16.4 p-Order Sensitivity

Purpose: evaluate spectral/hp accuracy.

Method:
1. Keep the mesh fixed.
2. Change polynomial order.
3. Compare drag, energy, or error.

Acceptance:
- Target quantities stabilize as p increases.

### 16.5 Mesh Conversion

Purpose: make a session-usable mesh from Gmsh/NekMesh.

Method:
1. Run NekMesh.
2. Check composites and boundary regions.
3. Update XML references.

Acceptance:
- Boundary IDs match conditions.

### 16.6 Restart Run

Purpose: continue from `.chk`/`.fld`.

Method:
1. Save checkpoints.
2. Set the initial condition from a file.
3. Check time and output continuity.

Acceptance:
- The continuation has no duplicate or skipped steps.

### 16.7 FieldConvert Post-Processing

Purpose: generate ParaView-readable results.

Method:
1. Convert `.fld`/`.chk` to `.vtu`.
2. Optionally extract boundaries, modal energy, or averaged quantities.
3. Generate a summary.

Acceptance:
- Conversion commands are reproducible.

### 16.8 Minimal Failure Reproduction

Purpose: locate XML, boundary, or CFL errors.

Method:
1. Reduce to the smallest mesh and one solver.
2. Keep the region/BC that triggers the error.
3. Record the first error.

Acceptance:
- The error is reproducible and the root cause is clear.

## 17. Nektar++ Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnostics for Nektar++; it does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/` files.
- Outputs include the current backend entry files, subfiles, run script, clean script, and metadata.
- The generator must be idempotent: repeating it with the same `caseDict` must not alter user-edited inputs.
- Unmapped fields must be written to warnings or errors, not silently dropped.

### 17.2 Run Wrapper

- `Allrun` or an equivalent script must use only relative paths inside the current case directory.
- Executable commands should be overridable through environment variables, such as `VIBEFLOW_NEKTAR_SOLVER`.
- stdout/stderr must go to `logs/`; long tasks must preserve start, finish, and failure status.
- Keep smoke-test parameters separate from formal run parameters, so long runs do not hide input errors.

### 17.3 Result Parser

- Identify existence, size, modification time, and purpose of `session.xml`.
- Identify existence, size, modification time, and purpose of `mesh.xml`.
- Identify existence, size, modification time, and purpose of `*.fld`.
- Identify existence, size, modification time, and purpose of `*.chk`.
- Identify existence, size, modification time, and purpose of `*.vtu`.
- Identify existence, size, modification time, and purpose of `logs/nektar.log`.
- Write key metrics to `D-post/nektar_summary.csv` or a same-purpose JSON file.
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
7. Decide whether Nektar++ fits the task before applying a template.
8. All Nektar++-specific defaults must state their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives are unclear: return to `vibeflow-case-dict`.
- Geometry or region naming is missing: return to the geometry skill.
- Mesh, boundary, marker, group, or set names are inconsistent: return to the mesh skill.
- Commands, libraries, license state, MPI, or runtime environment are unavailable: return to the toolchain skill.
- Nektar++ input parsing fails: stay in this skill and fix inputs; do not enter reporting.
- Solver fails or results are nonphysical: inspect physical model, boundaries, materials, time step, mesh, and numerical controls.
- The run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user question: return to the run or post-processing stage for evidence.

## 20. Nektar++ Review Checklist

### 20.1 XML

- Region IDs exist.
- Variables match the solver.
- Parameter units and nondimensionalization are explained.

### 20.2 High-Order Discretization

- p-order and basis are explicit.
- CFL is conservative.
- Filtering and stabilization have a rationale.

### 20.3 Output

- `.fld`/`.chk` can be converted to `.vtu`.
- Time series and averaged quantities are reproducible.

### 20.9 Run and Results

- Run commands can be copied and rerun.
- The first log error has been handled or recorded.
- Output files exist, are nonempty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended location | Purpose |
|---|---|---|
| Session | `session.xml` | Solver configuration. |
| Mesh | `mesh.xml` | High-order mesh. |
| Logs | `logs/nektar.log` | Runtime diagnostics. |
| Field results | `*.fld`/`*.chk` | Native Nektar++ results. |
| VTU | `*.vtu` | ParaView post-processing. |
| Run script | `Allrun` or equivalent | Reproducible commands. |
| Clean script | `Allclean` or equivalent | Clean artifacts while preserving sources of truth. |
| Post-processing script | `D-post/` | Regenerate plots and tables. |

## 22. Agent Self-Check Questions

- Why is this task suitable for Nektar++ rather than another backend?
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

- Explain why Nektar++ was selected and where its applicability ends.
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
- Do not force a problem unsuitable for Nektar++ into a template.

## 25. Nektar++ Delivery Gates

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

- Nektar++ inputs, commands, logs, results, and post-processing scripts are complete.
- Exceptions can be clearly routed back to `caseDict`, geometry, mesh, toolchain, run, or postprocess.
- The playbook can independently guide an agent through a minimal reproducible case.
- Delivery can be reviewed by the user without relying on oral explanation.
