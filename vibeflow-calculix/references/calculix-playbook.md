# CalculiX Playbook

## Official Resources

This section centralizes official documentation, manuals, tutorials, and source entry points; links are not repeated later.
- CalculiX website: http://www.calculix.de/
- CCX manual: http://www.dhondt.de/ccx_2.21.pdf
- CGX manual: http://www.dhondt.de/cgx_2.21.pdf
- Input deck format: https://web.mit.edu/calculix_v2.7/CalculiX/ccx_2.7/doc/ccx/node160.html

## 1. Backend Positioning

- Software category: structural FEM / thermo-structural / modal / contact.
- VibeCAE role: CalculiX is a lightweight structural FEM backend in VibeCAE. Its input style is similar to Abaqus and it is suitable for structural strength, thermal stress, modal analysis, buckling, and moderately complex contact.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software fits the physical problem, then generate input; do not force-fit a template simply because it exists.

### Suitable Uses
- Linear/nonlinear static analysis.
- Modal analysis, buckling, heat conduction, and thermal stress.
- Abaqus-style INP input.
- Fast structural-strength validation.

### Unsuitable or Use with Care
- Core platform for complex multiphysics.
- Explicit high-speed impact.
- Structural models without set/surface naming.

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
- `C-run/calculix/case-1/job.inp`
- `C-run/calculix/case-1/include/mesh.inp`
- `C-run/calculix/case-1/results/`
- `C-run/calculix/case-1/logs/`
- `D-post/calculix_postprocess.py`

### Source-of-Truth and Artifact Boundary
- `caseDict` is the source of truth for physics and workflow.
- Input files are executable sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and figures are run artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potential functions, or templates should be placed in `Ref/` or the current backend's `input/`/`imports/`.

## 4. Toolchain Probe

```bash
CCX="${VIBEFLOW_CCX:-ccx}"
"$CCX" -h || true
"$CCX" -i job
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `inp` | Keyword input deck. |
| `NSET/ELSET` | Node/element sets. |
| `SURFACE` | Contact or load surface. |
| `STEP` | Analysis step. |
| `frd` | Field results. |
| `dat` | Text results. |
| `sta` | Status. |

## 6. caseDict Mapping

| caseDict semantics | Backend expression |
|---|---|
| `materials` | MATERIAL/ELASTIC/PLASTIC |
| `regions` | ELSET/NSET |
| `loads` | CLOAD/DLOAD/DSLOAD |
| `constraints` | BOUNDARY/MPC |
| `analysis` | STATIC/FREQUENCY/BUCKLE |
| `outputs` | NODE FILE/EL FILE |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- Unsupported caseDict fields must not be silently ignored; write them into limitations.
- Derived parameters must state their formula and source.
- When multiple backends share the same case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Generate mesh/set include files.
2. Generate materials and sections.
3. Generate constraints and loads.
4. Generate steps.
5. Request outputs.
6. Run `ccx`.
7. Check `sta`/`dat`/`frd`.
8. Post-process reaction forces and stresses.
9. Record run artifacts, logs, errors, and validation status.
10. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
*INCLUDE, INPUT=include/mesh.inp
*MATERIAL, NAME=steel
*ELASTIC
210000., 0.3
*SOLID SECTION, ELSET=solid, MATERIAL=steel
*BOUNDARY
fixed, 1, 3, 0.0
*CLOAD
load_nodes, 2, -1000.0
*STEP
*STATIC
*NODE FILE
U
*EL FILE
S, E
*END STEP
```

This skeleton is only for smoke tests or as a template starting point. Before entering real engineering work, complete physics, boundaries, materials, and outputs according to `caseDict`.

## 9. Input File Writing Rules

1. Write the smallest parseable input first, then add physical complexity.
2. Separate modules with clear comments.
3. Preserve field names from `caseDict`; avoid turning them into constants with no source.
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
| `.dat` | Text results |
| `.frd` | Field results |
| `.sta` | Status |
| `.cvg` | Convergence |
| `logs/ccx.log` | Run output |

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
| singular matrix | Insufficient constraints or disconnected model | Check rigid-body motion. |
| too many increments | Nonlinear failure | Reduce load-step size. |
| reading error | Keyword format error | Inspect the input line. |
| stress singularity | Point load or sharp boundary corner | Perform mesh sensitivity. |
| no output | Missing output request | Add `NODE/EL FILE`. |

## 13. CalculiX Validation Matrix

This section is not a formal tick-box table; it is the evidence chain the agent must genuinely check before delivering a CalculiX case.

| Dimension | What to check in CalculiX | Handling on failure |
|---|---|---|
| Input entry | `ccx -i job` reads `job.inp`; the main file exists, and `*INCLUDE, INPUT=...` paths resolve relative to the case directory. | Fix directories, filenames, or includes; do not treat shell working-directory dependence as a stable workflow. |
| Keyword spelling | `.dat` or stdout must not contain parsing errors such as unknown keyword, too few parameters, or card image errors. | Locate the input line near the error and first compare it with the official keyword format. |
| Nodes and elements | IDs in `*NODE` and `*ELEMENT, TYPE=...` are unique; element types match the analysis type. | Return to mesh export or conversion scripts; avoid manually patching chaotic IDs in the main deck. |
| Set completeness | `*NSET`, `*ELSET`, and `*SURFACE` must be defined and nonempty before `*BOUNDARY`, `*CLOAD`, `*DSLOAD`, or `*SOLID SECTION` references them. | Return to mesh/set generation; do not temporarily replace a physical boundary with a global set. |
| Materials and sections | Every load-bearing `ELSET` has `*SOLID SECTION`, `*SHELL SECTION`, or `*BEAM SECTION` and binds an existing `*MATERIAL`. | Add section assignment; if multiple material regions are missing, return to caseDict/mesh regions. |
| Unit system | CalculiX has no built-in units; length, force, mass, time, and temperature must be self-consistent. For example, `mm-N-tonne-s` and `m-N-kg-s` cannot be mixed. | Unify units in `caseDict` and input comments; reconvert `E`, density, loads, and thermal parameters. |
| Constraint sufficiency | A static solid model must eliminate at least 6 rigid-body DOFs; plane/symmetry/periodic constraints must match the geometric assumptions. | Check fixed sets, MPC, and symmetry; do not hide a singular matrix with numerical damping. |
| Load application | Use `*CLOAD` for point forces, prefer `*DSLOAD` or surfaces for pressure/surface force, and use `*DLOAD` for body loads such as gravity or centrifugal loads. | If a stress peak is caused by a point load, convert to an area load or state the singularity in the report. |
| Reaction balance | For static problems, the sum of fixed-end reactions should balance external loads in direction and order of magnitude. | Add `*NODE PRINT, NSET=...` for RF, or check load direction, sets, and units. |
| Step settings | `*STATIC`, `*FREQUENCY`, `*BUCKLE`, `*HEAT TRANSFER`, etc. must match the user objective; nonlinear analysis needs reasonable increment control. | Change analysis step or split into preload and operating-load steps. |
| Nonlinear convergence | Increment, iteration, and residual data in `.sta` and `.cvg` must not show repeated cutback to the minimum increment followed by failure. | Reduce initial increment, load in stages, improve contact, and check plasticity parameters and mesh distortion. |
| Contact status | Contact surfaces, master/slave sides, normals, surface interaction, and friction parameters must be explainable, not just defaults. | Check surface definitions and normals; if necessary, first run a frictionless low-load smoke test. |
| Thermal analysis | Temperature DOFs, thermal boundaries, heat sources, and material thermal parameters must be complete; in thermo-structural coupling, the temperature-field source must be clear. | Run heat conduction separately first, then use temperature as structural load or coupled-step input. |
| Output requests | `.frd` is for field results and `.dat` for text quantities; output at least the user-targeted displacement, stress/strain, reaction force, or temperature. | Add `*NODE FILE`, `*EL FILE`, `*NODE PRINT`, and `*EL PRINT`. |
| Reproducible post-processing | Figures should be generated from `.dat`, `.frd`, or exported CSV; screenshots are explanatory, not sole evidence. | Write `D-post/calculix_postprocess.py` or a CGX/meshio conversion script. |

### Validation Order

1. First run the minimal input and confirm `job.inp` can be parsed.
2. Then inspect the model summary, warnings, and first error in `.dat`.
3. Then check `.sta`/`.cvg` to confirm whether each step completed normally.
4. Then confirm target output files exist and are nonempty.
5. Finally check physical quantities: displacement scale, maximum-stress location, reaction balance, temperature range, or characteristic frequencies.

## 14. CalculiX Input Deck Organization

Keep the recommended main file short and readable, and split meshes and long sets into includes:

```text
job.inp
include/
  00_mesh_nodes_elements.inp
  10_sets_surfaces.inp
  20_materials_sections.inp
  30_boundary_loads.inp
  40_steps_outputs.inp
```

### Main File Template

```text
** VibeCAE CalculiX case
** Source: 0-caseDict/caseDict
** Unit system: mm, N, tonne, s, MPa
*INCLUDE, INPUT=include/00_mesh_nodes_elements.inp
*INCLUDE, INPUT=include/10_sets_surfaces.inp
*INCLUDE, INPUT=include/20_materials_sections.inp
*INCLUDE, INPUT=include/30_boundary_loads.inp
*INCLUDE, INPUT=include/40_steps_outputs.inp
```

### Writing Conventions

- Each include does only one kind of work; avoid mixing `*MATERIAL` into boundary files.
- `ELSET` names express physical regions, for example `EL_SOLID_HOUSING` and `EL_BOLT_STEEL`.
- `NSET` names express boundary intent, for example `NS_FIXED_BASE` and `NS_LOAD_TIP`.
- `SURFACE` names express surface-load or contact identity, for example `SF_PRESSURE_INLET` and `SF_CONTACT_MASTER`.
- Auto-generated file headers state the generation script, caseDict fields, and unit system.
- User manual templates live in `Ref/` or `imports/` and must not be overwritten by generators.

## 15. Elements, DOFs, and Output Variables

### Solid Elements

- `C3D8`: eight-node hexahedron, suitable for regular blocks; may have locking or shear issues and must be judged with mesh and physics.
- `C3D8R`: reduced-integration element, efficient but requires caution about hourglass or local zero-energy modes.
- `C3D10`: ten-node tetrahedron, suitable for automatic meshing of complex geometry and usually more robust than first-order tetrahedra.
- `C3D4`: four-node tetrahedron, usable for smoke tests but formal stress conclusions require caution.
- `C3D20`: twenty-node hexahedron, suitable for high-accuracy structural analysis but more costly to mesh.

### Shells, Beams, and Special Models

- Shell/beam models must define section thickness, direction, offset, and DOF meanings.
- If the user provides only solid geometry, do not turn thin plates into shells without confirming midsurfaces and thickness.
- For thin-walled structures, solid meshes need sufficient through-thickness resolution; otherwise consider shell modeling.

### DOFs

- Solid structural nodes commonly use DOFs 1, 2, and 3 for translations.
- Thermal analysis uses temperature DOFs; in mixed workflows, state how temperature fields are transferred into structural analysis.
- Symmetry boundaries cannot simply be fully fixed. For example, symmetry about the `x=0` plane usually constrains normal displacement, not all three directions.

### Common Outputs

| Objective | Recommended output |
|---|---|
| Displacement contour | Output `U` in `*NODE FILE` |
| Nodal reaction force | Output `RF` in `*NODE PRINT, NSET=...` |
| Stress contour | Output `S` in `*EL FILE` |
| Strain or plasticity | Output `E` or relevant plastic variables in `*EL FILE` |
| Text tables | `*NODE PRINT` / `*EL PRINT` |
| Field visualization | `.frd`, post-processed through CGX, a ParaView conversion chain, or meshio |

## 16. Task Recipes

### 16.1 Minimal Smoke Test

Purpose: confirm that the toolchain, input deck, output requests, and post-processing entry points work; do not judge real engineering strength.

Method:
1. Use a small cube or cantilever mesh and fix one end-node set `NS_FIXED`.
2. Apply a small clearly directed `*CLOAD` to the other end `NS_LOAD`.
3. Use linear-elastic `*MATERIAL` and one `*STATIC` step.
4. Request `U`, `RF`, and `S`, then run `ccx -i job`.
5. Check that `.dat` has no parsing errors, `.frd` is generated, and fixed-end reaction force is of the same order as the load.

Acceptance:
- Core files such as `logs/ccx.log`, `job.dat`, `job.frd`, and `job.sta` exist.
- Maximum displacement is nonzero and has a reasonable direction.
- Fixed-end reaction force and external load do not differ by several orders of magnitude.

### 16.2 Linear Static Strength Analysis

Purpose: answer maximum displacement, maximum equivalent stress, reaction force, and safety margin.

Method:
1. Read material elastic modulus, Poisson ratio, density, and allowable stress from caseDict.
2. Generate `*SOLID SECTION` or the corresponding section for each structural region.
3. Map fixed, pinned, symmetric, or remote constraints into explicit DOF ranges separately.
4. Prefer converting pressure loads into `*DSLOAD` on surfaces to avoid point-force stress singularities.
5. Output displacement, stress, and reaction force; post-process maxima and locations.

Acceptance:
- Resultant reaction force balances external load.
- The maximum-stress location is not only a point-load or sharp-corner singularity.
- At least one order-of-magnitude check is stated, such as a cantilever-tip displacement estimate or average-stress estimate.

### 16.3 Cantilever Beam Benchmark

Purpose: validate the structural static workflow in a new template or new mesh-conversion chain.

Method:
1. Build a beam with clear length, width, and thickness, using a linear-elastic material.
2. Fix DOFs 1-3 on the root `NS_ROOT`.
3. Apply a vertical total force on `NS_TIP`, preferably distributed over nodes rather than concentrated at one node.
4. Compare tip displacement with the order of magnitude from Euler-Bernoulli beam theory.
5. Use at least two mesh densities and compare trends in tip displacement and maximum stress.

Acceptance:
- Displacement tends to stabilize as the mesh is refined.
- Stress-concentration regions are explainable; if nominal stress is the concern, avoid the fixed-end singularity and use section averages or path values away from the root.

### 16.4 Heat Conduction

Purpose: compute temperature distribution, heat flux, and steady/transient thermal response.

Method:
1. Define thermal conductivity, specific heat, density, and related thermal parameters.
2. Convert temperature boundaries, heat flux, convection, or volumetric heat sources into CalculiX-supported thermal-analysis input.
3. Use a `*HEAT TRANSFER` step and distinguish steady from transient analysis.
4. Output the temperature field and required heat flux or nodal temperature history.
5. For a simple one-dimensional conduction problem, check the analytical slope.

Acceptance:
- Temperature range stays within boundary-condition bounds unless volumetric heating or transient overshoot exists.
- Heat-flux direction is consistent with the temperature gradient.
- Before thermo-structural coupling, confirm that the thermal field itself is credible.

### 16.5 Thermal Stress Analysis

Purpose: convert temperature change into structural expansion, constraint reaction force, and thermal stress.

Method:
1. Materials must include thermal expansion coefficients and a clear reference temperature.
2. Temperature fields may come from a previous thermal analysis, or from distributions/constants given in caseDict.
3. Constraints should represent actual installation conditions; full constraint amplifies thermal stress and requires engineering explanation.
4. Output displacement, stress, reaction force, and temperature.

Acceptance:
- A free-expansion model should produce near-zero thermal stress.
- Fully or locally constrained models should produce explainable reaction forces.
- The report must state the reference temperature and temperature-difference source.

### 16.6 Modal Analysis

Purpose: compute natural frequencies and mode shapes.

Method:
1. Materials must include density, and the unit system must give the correct mass dimension.
2. Boundary constraints must match the operating state; free-free, fixed, and simply supported results differ strongly.
3. Use a `*FREQUENCY` step and request enough low-order modes.
4. Output mode shapes to `.frd` and post-process a frequency table.

Acceptance:
- Frequencies are positive and have a reasonable order of magnitude.
- The number of rigid-body modes matches the constraint state.
- If used for vibration avoidance, state the excitation-frequency range and safety separation.

### 16.7 Linear Buckling

Purpose: estimate critical load factor and buckling modes.

Method:
1. Build a preload static step or directly define the reference load.
2. Use `*BUCKLE` to compute eigenvalue buckling factors.
3. Strictly review load direction, compressed regions, and boundary conditions.
4. Post-process the first several buckling modes.

Acceptance:
- Critical load factor multiplied by reference load gives the critical load.
- Mode shapes are consistent with structural intuition.
- State that linear buckling is not nonlinear post-buckling capacity.

### 16.8 Static Contact

Purpose: model clamping, support, assembly, or contact force transfer between two parts.

Method:
1. First run a no-contact or tie/bonded version to confirm materials, constraints, and loads.
2. Define master/slave surfaces and check normal directions and contact regions.
3. Start frictionless or with low friction, then add friction if needed.
4. Use a small initial load increment and load in stages.
5. Inspect `.cvg` and `.sta` to locate cutbacks caused by contact opening/closing.

Acceptance:
- Contact-pressure region is reasonable and not on the wrong face.
- No severe penetration or unexplained singular reaction force appears.
- If convergence repeatedly fails, record whether the cause is contact definition, constraints, loads, or mesh.

### 16.9 Parameter Sweep

Purpose: compare the effects of material, thickness, load, geometric size, or constraint scheme on target metrics.

Method:
1. Place every combination under `C-run/calculix/case-<tag>/`.
2. Keep `job.inp` generation logic consistent; only parameter files or caseDict entries vary.
3. Extract the same fields for every case: maximum displacement, maximum stress, reaction force, mass, and convergence status.
4. Generate `D-post/calculix_sweep_summary.csv` and figures.

Acceptance:
- The table contains parameters, run status, and key metrics.
- Failed cases are not silently removed from trend plots; mark them in the status column.

### 16.10 Mesh Sensitivity

Purpose: judge whether structural response is controlled by coarse mesh or element type.

Method:
1. Keep material, loads, constraints, and steps fixed; change only mesh size or element order.
2. Compare maximum displacement, reaction balance, path stress, or regional average stress.
3. Do not use single-point maximum stress as the only metric at sharp corners, point loads, or fixed-end singularities.
4. Record node count, element count, element type, and runtime.

Acceptance:
- Displacement or the engineering metric of interest tends to stabilize.
- If stress does not converge, explain whether the cause is physical singularity or insufficient mesh.

### 16.11 Minimal Failure Reproduction

Purpose: reduce a complex case to the smallest input that reproduces the same CalculiX error.

Method:
1. Keep the smallest `*NODE`, `*ELEMENT`, set, material, section, and step that trigger the error.
2. Remove unrelated outputs and other loads without changing the boundary that triggers the error.
3. Put the original error and reduced-case error into `logs/failure_min_case.md`.
4. If the error comes from mesh conversion, preserve the conversion script and smallest source mesh.

Acceptance:
- The first fatal/error in the reduced case is of the same class as the original.
- The next step can be identified as fixing input, mesh, physical model, or toolchain.

### 16.12 Report Delivery

Purpose: make structural-simulation conclusions reviewable, rerunnable, and traceable.

Deliverables:
- `job.inp` and include-file list.
- Run command, CalculiX version or executable path, and run directory.
- Existence and purpose of `.dat`, `.sta`, `.cvg`, and `.frd`.
- Maximum displacement, maximum stress, reaction balance, key temperature, or frequency table.
- Mesh counts, element types, material table, boundary table, and load table.
- Limitations: linear/nonlinear, whether contact is considered, whether mesh sensitivity was performed, and whether stress singularities exist.

## 17. Development Mode Guide

Development mode for the CalculiX skill mainly means developing VibeCAE-to-CalculiX input generation, result parsing, template libraries, and diagnosers, not modifying CalculiX source code.

### 17.1 Input Generator

- Inputs: `0-caseDict/caseDict`, upstream mesh manifest, material library, and boundary naming table.
- Outputs: `job.inp`, include files, `Allrun`, `Allclean`, and metadata JSON.
- Must support idempotent runs: the same caseDict generates the same deck.
- Must preserve user-imported files: write only to `generated/` or an explicit CalculiX case directory.
- Every unmapped field must be reported; caseDict information must not be silently dropped.

### 17.2 Mesh Converter

- Support conversion from Gmsh, Abaqus inp, UNV, or internal mesh manifest to a CalculiX deck.
- Preserve physical-group mappings to `NSET`, `ELSET`, and `SURFACE`.
- Record conversion limitations for second-order elements, shell elements, and beam elements.
- After conversion, generate a set/surface summary: node count, element count, and purpose for each set.

### 17.3 Result Parser

- `.dat`: parse reaction forces, node prints, element prints, frequency tables, and error messages.
- `.sta`: parse step, increment, time, and completion state.
- `.cvg`: parse nonlinear residuals and cutback clues.
- `.frd`: use for field-data conversion or visualization; when needed, generate VTK/CSV through CGX, meshio, or a custom parser.

### 17.4 Diagnoser

The diagnoser should classify failures as:
- `input.syntax`: keyword, comma, or parameter-format errors.
- `input.reference`: nonexistent set, surface, material, or elset referenced.
- `mesh.quality`: negative volume, distortion, or wrong element type.
- `physics.constraint`: rigid-body DOFs unconstrained or over-constrained.
- `physics.load`: wrong load direction, unit, or location.
- `numerics.nonlinear`: contact, plasticity, or geometric nonlinearity causing non-convergence.
- `postprocess.missingOutput`: run succeeded but target output is missing.

## 18. Agent Execution Rules

1. First use caseDict to decide whether CalculiX is appropriate; do not force high-speed impact or strongly coupled multiphysics into it.
2. Know the unit system before generating input, especially `E`, density, force, length, and temperature.
3. Manage complex meshes through includes and keep the main `job.inp` readable.
4. Every `*BOUNDARY`, `*CLOAD`, and `*DSLOAD` must reference a physically meaningful set/surface.
5. Formal stress conclusions must not rely only on a single node or sharp-corner maximum.
6. For contact, plasticity, and large deformation, first run a linear/low-load version to confirm the base model.
7. Save stdout/stderr from every run to `logs/ccx.log`.
8. The first fatal/error has highest priority; later derived errors are not root causes.
9. Successful visualization does not prove numerical credibility; logs and numerical quantities are required.
10. Do not modify system-installed CalculiX; develop input generators, templates, and post-processing scripts inside the project.

## 19. Stage Fallback Rules

- Unclear requirements, missing unit system, or missing material parameters: return to `vibeflow-case-dict`.
- Missing geometry, undefined thickness/midsurface/contact surfaces: return to the geometry skill.
- Mesh lacks sets/surfaces, unsupported element type, or empty sets: return to the mesh skill.
- `ccx` or `cgx` missing or unusable version: return to the toolchain skill.
- Input parsing failure: stay in this CalculiX skill and fix `job.inp` or includes.
- Singular matrix: check constraints and connections first, then mesh disconnects.
- Nonlinear non-convergence: check load increments, contact surfaces, plasticity curves, mesh, and constraints.
- Run succeeded but target quantities are missing: add output requests and rerun.
- Results cannot answer the user's question: return to run or post-processing to add evidence.

## 20. CalculiX-Specific Review Checklist

### 20.1 `job.inp`

- Does the main entry contain only relative includes?
- Does the file header record unit system and source?
- Can `ccx -i job` run directly from the case directory?
- Are smoke-test and production-run parameters clearly separated?

### 20.2 Mesh and Sets

- Are `*NODE` IDs unique and coordinate units correct?
- Does `*ELEMENT` use an element type supported by the current analysis?
- Does `ELSET` cover every element that needs material assignment?
- Does `NSET` cover every constraint and nodal load?
- Does `SURFACE` cover every pressure load and contact surface?
- Are set names consistent with caseDict/mesh manifest?

### 20.3 Materials and Sections

- Is each `*MATERIAL, NAME=...` referenced by a section?
- Are elastic modulus and Poisson ratio in `*ELASTIC` unit-consistent?
- Is density used only when inertia, modal analysis, dynamics, or gravity requires it, and is its dimension correct?
- Is the plasticity curve monotonic, with clear stress/strain definitions?
- Are thermal expansion, conductivity, specific heat, and other thermal parameters consistent with the thermal-analysis objective?

### 20.4 Constraints and Loads

- Do fixed constraints constrain only necessary DOFs?
- Do symmetry planes constrain only normal displacement?
- Are concentrated forces distributed over nodes or accompanied by a singularity note?
- Is surface-pressure direction consistent with surface-normal convention?
- Is gravity direction consistent with the coordinate system?
- Are multiple load steps organized in the user's operating-condition order?

### 20.5 Steps and Nonlinearity

- Does `*STATIC` contain suitable initial increment, total time, and minimum/maximum increments?
- Do large-deformation problems require geometric-nonlinearity-related options?
- Are contact and plasticity loaded in stages?
- Do modal/buckling analyses have correct boundaries and reference loads?
- Does the thermo-structural workflow validate the thermal field before structural response?

### 20.6 Output and Post-Processing

- Does `.frd` contain the target field variables?
- Does `.dat` contain reaction forces, frequencies, or table quantities?
- Does `.sta` prove that the step completed?
- Is `.cvg` used to explain nonlinear failure or convergence quality?
- Can the post-processing script regenerate figures and CSV from raw outputs?

## 21. Evidence Package

At delivery, keep at least the following files or state why they are missing:

| Evidence | Recommended location | Purpose |
|---|---|---|
| Input deck | `C-run/calculix/case-1/job.inp` and `include/` | Reproduce the model. |
| Run script | `C-run/calculix/case-1/Allrun` | Reproduce the command. |
| Clean script | `C-run/calculix/case-1/Allclean` | Clean artifacts while preserving sources of truth. |
| Run log | `C-run/calculix/case-1/logs/ccx.log` | Diagnostics and version record. |
| Text results | `job.dat` | Reaction forces, print output, frequency tables, and errors. |
| Field results | `job.frd` | Contours and field-data post-processing. |
| Status file | `job.sta` | Step/increment completion. |
| Convergence file | `job.cvg` | Nonlinear convergence diagnostics. |
| Post-processing script | `D-post/calculix_postprocess.py` | Regenerate figures and tables. |
| Summary table | `D-post/calculix_summary.csv` | Report-citable metrics. |

### `Allrun` Recommendation

```bash
#!/usr/bin/env bash
set -euo pipefail
CCX="${VIBEFLOW_CCX:-ccx}"
mkdir -p logs
"$CCX" -i job > logs/ccx.log 2>&1
```

### `Allclean` Recommendation

```bash
#!/usr/bin/env bash
set -euo pipefail
rm -f job.dat job.frd job.sta job.cvg job.eig
rm -rf results
```

`Allclean` must not delete `job.inp`, `include/`, `Allrun`, `Allclean`, user-imported meshes, or caseDict.

## 22. Agent Self-Check Questions

Before delivery, answer each item and point to a concrete file or field:

- Why is this operating condition suitable for CalculiX rather than OpenFOAM, Code_Aster, Elmer, or OpenRadioss?
- What is the current unit system? Are `E`, density, loads, and length in one consistent system?
- Which material parameters come from the user, and which from default assumptions or public sources?
- Does every `ELSET` have a section and material?
- Is every `NSET`/`SURFACE` referenced by loads and constraints nonempty?
- Do fixed-end or support reactions balance external loads?
- Is maximum stress located at a sharp corner, point load, fixed end, or contact edge?
- For nonlinear cases, do `.sta` and `.cvg` show normal completion?
- For modal cases, is density correct and is the number of rigid-body modes reasonable?
- For thermal stress, what are the source of reference temperature and temperature difference?
- Can post-processing figures be regenerated by script from raw results?
- Which conclusions still lack mesh sensitivity, material tests, or experimental validation?

## 23. Report Delivery Requirements

The report should include:

- Problem definition: structural component, operating condition, and target metrics.
- Backend rationale: why CalculiX was used and what its applicability boundary is.
- Unit system: length, force, mass, time, and temperature.
- Mesh description: node count, element count, element type, and set/surface source.
- Material table: elasticity, density, plasticity, thermal parameters, and sources.
- Boundary and load table: corresponding `NSET`/`SURFACE` and keyword for each item.
- Solve settings: step type, nonlinear control, contact/plasticity/thermal-coupling notes.
- Convergence and quality: `.sta`, `.cvg`, reaction balance, and order-of-magnitude checks.
- Results: displacement, stress, reaction force, frequency, temperature, or buckling factor.
- Limitations: stress singularity, unconverged mesh, material simplification, contact assumptions, linearization assumptions.
- Reproduction: directories, commands, input files, and post-processing scripts.

## 24. Prohibited Practices

- Do not copy Abaqus keywords into CalculiX without checking support.
- Do not generate formal structural conclusions without a unit system.
- Do not let `*BOUNDARY` or `*CLOAD` reference temporary hand-written IDs; use stable sets.
- Do not use maximum stress from a point load as a strength criterion.
- Do not ignore a singular matrix as an acceptable warning.
- Do not reduce contact non-convergence to "mesh too coarse"; check surfaces, normals, load steps, and friction.
- Do not treat `.frd` contours as the only deliverable; numerical summaries are required.
- Do not overwrite user-imported `.inp` or mesh files.
- Do not force a problem CalculiX is poor at into a template.

## 25. CalculiX Delivery Gates

### 25.1 Before Formal Run

- Objectives, units, materials, boundaries, loads, and output targets are clear in `caseDict`.
- Main `job.inp` and includes can run directly from the current case directory.
- Toolchain command can be overridden by `VIBEFLOW_CCX`.
- Mesh set/surface summary has been checked and has no empty sets.
- Every load-bearing element has material and section assignment.
- Constraints remove rigid-body motion without obvious over-constraint.
- Output requests cover the field and table quantities needed for the user question.

### 25.2 Before Post-Processing

- The first error/warning in `logs/ccx.log` has been checked.
- `.sta` shows the target step completed, or a failure reason has been recorded.
- The existence and purpose of `.dat`, `.frd`, and `.cvg` have been confirmed.
- At least one order-of-magnitude check exists for reaction force, displacement, stress, temperature, or frequency.
- Nonlinear/contact cases have been checked for increment cutback and residual information.
- Result files have not been overwritten by another case.

### 25.3 Before Report

- Figures and tables have units, sources, and case identifiers.
- Conclusions are not based only on screenshots; they must cite `.dat`, CSV, or parsed results.
- Key limitations have been stated: mesh, material, contact, linearization, temperature, and load simplifications.
- User-facing metrics have direct answers.
- If results are insufficient, the workflow has returned to run or post-processing for evidence.
- Artifacts/errors in caseDict can trace this CalculiX workflow.

### 25.4 Completion Conditions

- Inputs, commands, logs, results, and post-processing scripts are complete.
- On failure, the cause can be localized to input, mesh, constraints, loads, nonlinearity, or toolchain.
- The playbook can guide the agent from caseDict to one reproducible CalculiX case.
- The deliverable can be reviewed directly by the user, without relying on verbal explanation.
