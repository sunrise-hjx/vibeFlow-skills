# Code_Aster Playbook

## Official Resources

This section centralizes official documentation, manuals, tutorials, and source entry points; links are not repeated later.
- Documentation portal: https://code-aster.org/doc/default/en/index.php
- U4 command documentation: https://code-aster.org/doc/default/en/index.php?man=commande
- run_aster docs: https://codeaster.readthedocs.io/en/latest/devguide/run_aster/run_aster.html
- Developer docs: https://codeaster.readthedocs.io/

## 1. Backend Positioning

- Software category: structural / thermal / thermo-mechanical / high-confidence FEM.
- VibeCAE role: Code_Aster is VibeCAE's backend for relatively high-confidence engineering finite-element analysis. It is suitable for structural, thermal, thermo-mechanical, contact, modal, and civil/mechanical engineering problems. Its core artifacts are `.comm`, `.export`, MED mesh, and MED results.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software fits the physical problem, then generate input; do not force-fit a template simply because it exists.

### Suitable Uses
- Linear/nonlinear statics, heat conduction, and thermo-mechanical coupling.
- Modal, buckling, contact, fracture, and fatigue-related workflows.
- MED mesh and SALOME/ParaView result handoff.
- Complete command-file auditability and engineering traceability.

### Unsuitable or Use with Care
- CalculiX is lighter when only simple structural quick calculation is needed.
- OpenRadioss is more suitable for explicit high-speed impact and collision.
- FEniCSx/FreeFEM are more suitable for algorithm prototypes and weak-form research.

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
- `C-run/code-aster/case-1/case.comm`
- `C-run/code-aster/case-1/case.export`
- `C-run/code-aster/case-1/mesh.med`
- `C-run/code-aster/case-1/result.med`
- `C-run/code-aster/case-1/case.mess`
- `C-run/code-aster/case-1/tables/`
- `D-post/code_aster_postprocess.py`

### Source-of-Truth and Artifact Boundary
- `caseDict` is the source of truth for physics and workflow.
- Input files are executable sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and figures are run artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potential functions, or templates should be placed in `Ref/` or the current backend's `input/`/`imports/`.

## 4. Toolchain Probe

```bash
ASTER="${VIBEFLOW_CODE_ASTER:-run_aster}"
"$ASTER" --version || true
"$ASTER" case.export
rg -n "ERROR|FATAL|<F>|EXCEPTION|ALARM|NOOK" case.mess
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `case.comm` | Python-style command file. |
| `case.export` | Study input/output and resource description. |
| `UNITE` | Unit number that binds files inside `.comm`. |
| `MED mesh` | Recommended mesh format that preserves groups. |
| `mess` | Main log and diagnostic entry point. |
| `result.med` | Field results. |
| `table` | Tables for reaction forces, curves, extrema, and related quantities. |

## 6. caseDict Mapping

| caseDict semantics | Backend expression |
|---|---|
| `materials` | `DEFI_MATERIAU` + `AFFE_MATERIAU` |
| `regions` | mesh groups + `AFFE_MODELE` |
| `boundariesLoadsInitials` | `AFFE_CHAR_MECA` / `AFFE_CHAR_THER` / `AFFE_CHAR_CINE` |
| `numericalMethod.analysisType` | `MECA_STATIQUE` / `STAT_NON_LINE` / `THER_LINEAIRE` / `CALC_MODES` |
| `postProcessing` | `CALC_CHAMP` / `POST_RELEVE_T` / `IMPR_RESU` |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- Unsupported caseDict fields must not be silently ignored; write them into limitations.
- Derived parameters must state their formula and source.
- When multiple backends share the same case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Read the MED group mapping.
2. Generate `.export` and bind units.
3. Generate the `.comm` command chain.
4. Read the mesh with `LIRE_MAILLAGE`.
5. Assign the model with `AFFE_MODELE`.
6. Define materials with `DEFI_MATERIAU`.
7. Assign materials with `AFFE_MATERIAU`.
8. Apply boundaries and loads with `AFFE_CHAR_*`.
9. Select `MECA_STATIQUE`, `STAT_NON_LINE`, or a thermal-analysis command.
10. Compute derived fields with `CALC_CHAMP`.
11. Write MED results with `IMPR_RESU`.
12. Check `.mess` for fatal errors.
13. Post-process `result.med` and tables.
14. Record run artifacts, logs, errors, and validation status.
15. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
DEBUT(LANG="EN")

mesh = LIRE_MAILLAGE(FORMAT="MED", UNITE=20)
model = AFFE_MODELE(MAILLAGE=mesh, AFFE=_F(TOUT="OUI", PHENOMENE="MECANIQUE", MODELISATION="3D"))
mat = DEFI_MATERIAU(ELAS=_F(E=210e9, NU=0.3, RHO=7850.0))
fieldmat = AFFE_MATERIAU(MAILLAGE=mesh, AFFE=_F(TOUT="OUI", MATER=mat))
bc = AFFE_CHAR_MECA(MODELE=model, DDL_IMPO=_F(GROUP_MA="fixed", DX=0, DY=0, DZ=0))
resu = MECA_STATIQUE(MODELE=model, CHAM_MATER=fieldmat, EXCIT=_F(CHARGE=bc))
resu = CALC_CHAMP(reuse=resu, RESULTAT=resu, CONTRAINTE=("SIEF_ELGA", "SIGM_ELNO"), CRITERES=("SIEQ_ELNO",))
IMPR_RESU(FORMAT="MED", UNITE=80, RESU=_F(RESULTAT=resu))
FIN()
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
| `case.mess` | Primary diagnostic file |
| `result.med` | ParaView/SALOME field results |
| `tables/*.csv` | Curves, reaction forces, extrema |
| `case.export` | Evidence of resources and file bindings |
| `case.comm` | Auditable solve workflow |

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
| missing MED group | Mesh physical group or conversion was lost | Return to the mesh stage and fix groups. |
| `.mess` fatal | Command semantics or model failure | Locate the first `<F>`. |
| rigid-body motion | Insufficient constraints | Check fixed faces and connections. |
| nonlinear non-convergence | Load step, contact, or material-curve problem | Reduce step size and simplify the model. |
| empty results | `IMPR_RESU` unit or command did not execute | Check `.export` and `UNITE`. |

## 13. Code_Aster Validation Matrix

This section keeps only Code_Aster-specific executable checks; do not add vague "check logs or outputs" items here.

| Dimension | Required check | Handling on failure |
|---|---|---|
| export file | Paths for `F comm`, `F mmed/mail`, `R mess`, and `R rmed` in `case.export` must resolve relative to the case directory. | Fix the export file; do not let the command depend on an accidental shell working directory. |
| command file | `.comm` must contain `DEBUT`/`FIN`, and core concepts must appear in order: read mesh, assign model, material, load, solve, output. | Return to the input generator; avoid patching half-commands after solve failure. |
| mesh groups | `GROUP_MA` and `GROUP_NO` must exist before `AFFE_MODELE`, `AFFE_CHAR_MECA`, or `AFFE_MATERIAU` references them. | Return to mesh conversion and repair MED/MAIL group mapping. |
| model assignment | `PHENOMENE` and `MODELISATION` in `AFFE_MODELE` must match solid, shell, beam, thermal, acoustic, and related problems. | Choose the modeling approach again; do not apply a 3D solid template to shells/beams. |
| materials and regions | `DEFI_MATERIAU` and `AFFE_MATERIAU` cover all load-bearing elements, with consistent units for thermal and mechanical parameters. | Add material tables or return to caseDict to clarify material sources. |
| loads and constraints | Boundary groups, directions, dimensions, and caseDict must agree in `AFFE_CHAR_MECA`/`AFFE_CHAR_THER`. | Fix groups, coordinate directions, or unit conversions. |
| solve status | `case.mess` must not contain unexplained `<F>` fatal errors; `<A>` warnings must be judged for credibility impact. | Use the first `<F>` to locate keyword, mesh, or physics errors. |
| result fields | `CALC_CHAMP` and `IMPR_RESU` output displacement, stress, reaction force, temperature, or user-target quantities. | Add result computation and MED/text output, then rerun. |

### Validation Order

1. First verify that input files and paths can be read by the command-line tool.
2. Then verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum steps or minimum time window and confirm no syntax, loading, or initialization errors occur.
4. Then inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are nonempty, have clear units, and can be reproduced by post-processing scripts.

## 14. Code_Aster Project Organization

Recommended directories and key files:

```text
C-run/code-aster/case-1/case.comm
C-run/code-aster/case-1/mesh/mesh.med
C-run/code-aster/case-1/case.export
C-run/code-aster/case-1/logs/run_aster.log
D-post/code_aster_postprocess.py
```

Core input/output files:

- `case.comm`
- `case.mail` or `mesh.med`
- `case.export`
- `case.mess`
- `case.resu`
- `case.rmed`

Recommended run commands:

- `run_aster case.export`
- `as_run case.export` (older environments may still use this)

Organization principles:
- Keep the main entry file short and clear; split large meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user material on regeneration.
- For every run, record the command, version, working directory, and core input files in logs or a manifest.

## 15. Code_Aster Modeling Points

### Command File

- `DEBUT`/`FIN` are complete pairs.
- `LIRE_MAILLAGE` format matches the actual mesh.
- `AFFE_MODELE` does not miss regions.
- `CALC_CHAMP` covers report target quantities.

### Mesh Groups

- MED/MAIL group names are stable.
- Referenced `GROUP_MA`/`GROUP_NO` are nonempty.
- Shell, beam, and solid entities do not use the wrong modeling approach.

### Result Diagnostics

- The first `<F>` in `.mess` has been handled.
- `<A>` warnings have been classified.
- MED results can be read by ParaView/post-processing scripts.

## 16. Task Recipes

### 16.1 Minimal Linear-Elastic Smoke Test

Purpose: validate `run_aster`, export, MED/MAIL mesh, and `.comm` syntax.

Method:
1. Read a small beam or cube mesh.
2. Use `AFFE_MODELE` with `MECANIQUE/3D`, and define a linear-elastic material with `DEFI_MATERIAU`.
3. Fix one end group and apply pressure or nodal force at the other end.
4. Run `MECA_STATIQUE` and `IMPR_RESU` to MED.

Acceptance:
- `.mess` has no `<F>` fatal.
- Result MED or text files exist, and displacement is nonzero with a reasonable direction.

### 16.2 Linear Static Strength Analysis

Purpose: compute maximum displacement, stress, and reaction-force balance.

Method:
1. Map regions from caseDict to `GROUP_MA`.
2. Assign materials by region and apply constraints/loads by boundary group.
3. Use `MECA_STATIQUE`, then `CALC_CHAMP` to compute `SIEF_ELGA`, `SIGM_ELNO`, or equivalent stress.
4. Parse reaction forces and displacement peaks.

Acceptance:
- External loads and support reactions are of the same order.
- Maximum-stress location is explainable; point-load singularities are stated.

### 16.3 Heat Conduction

Purpose: compute steady or transient temperature fields.

Method:
1. Use `THER_LINEAIRE` or the corresponding thermal-analysis command.
2. Add thermal conductivity, specific heat, density, and related thermal parameters to materials.
3. Use explicit groups for temperature, heat flux, and convection boundaries.
4. Output temperature fields and key sensor points.

Acceptance:
- Temperature range is consistent with boundaries/heat sources.
- A simple one-dimensional conduction case can use analytical-slope checking.

### 16.4 Thermo-Structural Stress

Purpose: convert a temperature field into thermal expansion and thermal stress.

Method:
1. Validate the thermal field first.
2. Define thermal expansion coefficient and reference temperature in materials.
3. Read the temperature field or specify temperature loads in the structural step.
4. Output displacement, stress, and reaction force.

Acceptance:
- A free-expansion model should have near-zero thermal stress.
- Constrained-model reaction direction and magnitude are explainable.

### 16.5 Modal Analysis

Purpose: compute natural frequencies and mode shapes.

Method:
1. Materials must have density.
2. Boundary constraints must match the real installation.
3. Use the modal-solve workflow and output frequency tables plus mode fields.

Acceptance:
- Rigid-body mode count matches constraint state.
- Frequencies are positive and units are correct.

### 16.6 Nonlinearity/Contact

Purpose: handle contact, plasticity, or large deformation.

Method:
1. First run a linear low-load version.
2. Define contact-surface groups, material nonlinearity, and load increments.
3. Inspect convergence, step cutting, and contact warnings in `.mess`.

Acceptance:
- Convergence failure can be classified as contact definition, material curve, constraint, or mesh issue.

### 16.7 Mesh Sensitivity

Purpose: confirm displacement, reaction forces, and engineering stress are not controlled by mesh accidents.

Method:
1. Keep materials and loads unchanged.
2. Compare different mesh densities or element orders.
3. For singular points, use path/regional averages instead of single-point maxima.

Acceptance:
- Key metrics tend to stabilize under refinement.
- Non-convergent stress peaks have physical or geometric explanation.

### 16.8 Minimal Failure Reproduction

Purpose: reduce the case to the smallest input that still triggers the same `<F>`.

Method:
1. Keep the smallest `.comm`, mesh groups, and export file.
2. Remove unrelated output and extra loads.
3. Record original and reduced errors.

Acceptance:
- The first fatal type is consistent.
- It is clear whether fallback is to commands, mesh, materials, or toolchain.

## 17. Code_Aster Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnosers for Code_Aster, not modifying the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/` files.
- Outputs are the backend main entry file, subfiles, run script, clean script, and metadata.
- The generator must be idempotent: repeated execution with the same caseDict does not change user manual input.
- Unmapped fields must be written into warnings or errors and must not be silently dropped.

### 17.2 Run Wrapper

- `Allrun` or an equivalent script uses only relative paths inside the current case directory.
- Executable commands can be overridden through environment variables, for example `VIBEFLOW_CODE_ASTER_CMD`.
- stdout/stderr must go to `logs/`; long tasks should preserve start, end, and failure status.
- Smoke-test and formal-run parameters are separated so long tasks do not hide input errors.

### 17.3 Result Parser

- Identify the existence, size, modification time, and purpose of `case.comm`.
- Identify the existence, size, modification time, and purpose of `case.mail` or `mesh.med`.
- Identify the existence, size, modification time, and purpose of `case.export`.
- Identify the existence, size, modification time, and purpose of `case.mess`.
- Identify the existence, size, modification time, and purpose of `case.resu`.
- Identify the existence, size, modification time, and purpose of `case.rmed`.
- Write key metrics to `D-post/code_aster_summary.csv` or a same-name JSON file.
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
7. First judge whether Code_Aster fits the task; do not force-fit only because a template exists.
8. Every Code_Aster-specific default must state its source, applicability, and risk.

## 19. Stage Fallback Rules

- Unclear requirements, units, materials, or physical objectives: return to `vibeflow-case-dict`.
- Missing geometry or region naming: return to the geometry skill.
- Inconsistent mesh, boundaries, markers, groups, or sets: return to the mesh skill.
- Commands, libraries, licenses, MPI, or runtime environment unavailable: return to the toolchain skill.
- Code_Aster input parsing failed: stay in this skill and fix input; do not enter reporting.
- Solve failure or nonphysical results: check physical model, boundaries, materials, time step, mesh, and numerical control.
- Run succeeded but target outputs are missing: add output requests and rerun.
- Results cannot answer the user's question: return to run or post-processing for evidence.

## 20. Code_Aster-Specific Review Checklist

### 20.1 Command File

- `DEBUT`/`FIN` are complete pairs.
- `LIRE_MAILLAGE` format matches the actual mesh.
- `AFFE_MODELE` does not miss regions.
- `CALC_CHAMP` covers report target quantities.

### 20.2 Mesh Groups

- MED/MAIL group names are stable.
- Referenced `GROUP_MA`/`GROUP_NO` are nonempty.
- Shell, beam, and solid entities do not use the wrong modeling approach.

### 20.3 Result Diagnostics

- The first `<F>` in `.mess` has been handled.
- `<A>` warnings have been classified.
- MED results can be read by ParaView/post-processing scripts.

### 20.9 Run and Results

- The run command can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are nonempty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended location | Purpose |
|---|---|---|
| Command file | `case.comm` | Source of truth for the calculation workflow |
| export | `case.export` | Run entry point |
| Main log | `case.mess` or `logs/run_aster.log` | Error and convergence diagnostics |
| Result MED | `case.rmed` | Field results |
| Text results | `case.resu` | Table quantities and reaction forces |
| Run script | `Allrun` or equivalent script | Reproduce the command |
| Clean script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate figures and tables |

## 22. Agent Self-Check Questions

- Why is this task suitable for Code_Aster rather than another backend?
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

- Explain why Code_Aster was chosen and its applicability boundary.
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
- Do not force a problem Code_Aster is unsuitable for into a template.

## 25. Code_Aster Delivery Gates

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

- Code_Aster inputs, commands, logs, results, and post-processing scripts are complete.
- On exceptions, the workflow can clearly fall back to caseDict, geometry, mesh, toolchain, run, or postprocess.
- The playbook can independently guide the agent through one minimal reproducible case.
- The deliverable can be reviewed by the user without relying on verbal explanation.
