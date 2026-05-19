# FDS Playbook

## Official Resources

This section centralizes official documentation, manuals, tutorials, and source entry points; links are not repeated later.
- FDS-SMV home: https://pages.nist.gov/fds-smv/
- Manuals: https://pages.nist.gov/fds/manuals.html
- NIST overview: https://www.nist.gov/services-resources/software/fds-and-smokeview
- FDS GitHub: https://github.com/firemodels/fds
- Smokeview GitHub: https://github.com/firemodels/smv

## 1. Backend Positioning

- Software category: fire dynamics / smoke / thermal hazards / Smokeview.
- VibeCAE role: FDS is VibeCAE's backend for fire-driven low-speed thermal flow. It emphasizes smoke and heat transfer and is not a general-purpose aerodynamic CFD backend.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software fits the physical problem, then generate input; do not force-fit a template simply because it exists.

### Suitable Uses
- Fire, smoke, ventilation, and heat release rate.
- Building/compartment temperature, visibility, heat flux, and probes.
- Sprinklers, material thermal response, and Smokeview visualization.

### Unsuitable or Use with Care
- Ordinary external/internal aerodynamic flow.
- Scenes without fire-source/material/ventilation definitions.
- Work that relies only on Smokeview screenshots without CSV evidence.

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
- `C-run/fds/case-1/case.fds`
- `C-run/fds/case-1/logs/`
- `C-run/fds/case-1/outputs/`
- `C-run/fds/case-1/*.smv`
- `D-post/fds_postprocess.py`

### Source-of-Truth and Artifact Boundary
- `caseDict` is the source of truth for physics and workflow.
- Input files are executable sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and figures are run artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potential functions, or templates should be placed in `Ref/` or the current backend's `input/`/`imports/`.

## 4. Toolchain Probe

```bash
FDS="${VIBEFLOW_FDS:-fds}"
"$FDS" -help || true
"$FDS" case.fds
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `HEAD` | `CHID` and title. |
| `MESH` | Mesh block. |
| `TIME` | Time control. |
| `REAC` | Combustion reaction. |
| `MATL` | Material. |
| `SURF` | Surface. |
| `OBST` | Obstruction. |
| `VENT` | Opening/fire-source surface. |
| `DEVC` | Probe. |
| `SLCF` | Slice. |

## 6. caseDict Mapping

| caseDict semantics | Backend expression |
|---|---|
| `domain` | `MESH XB/IJK` |
| `fire` | `SURF HRRPUA` + `VENT` |
| `materials` | `MATL/SURF` |
| `ventilation` | `VENT` |
| `probes` | `DEVC` |
| `visualization` | `SLCF/BNDF/SMV` |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- Unsupported caseDict fields must not be silently ignored; write them into limitations.
- Derived parameters must state their formula and source.
- When multiple backends share the same case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Define `CHID`.
2. Set `MESH`.
3. Set `TIME`.
4. Define `REAC`/`MATL`/`SURF`.
5. Place `OBST`/`VENT`.
6. Place `DEVC`.
7. Define `SLCF`/`BNDF`.
8. Run a short case.
9. Read HRR/DEVC CSV files.
10. Visualize with Smokeview or ParaView.
11. Record run artifacts, logs, errors, and validation status.
12. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
&HEAD CHID="case", TITLE="VibeCAE FDS case" /
&MESH IJK=40,40,20, XB=0,4,0,4,0,2 /
&TIME T_END=10.0 /
&REAC FUEL="PROPANE" /
&SURF ID="fire", HRRPUA=500.0 /
&VENT XB=1.5,2.5,1.5,2.5,0.0,0.0, SURF_ID="fire" /
&DEVC ID="temp_mid", XYZ=2,2,1.5, QUANTITY="TEMPERATURE" /
&SLCF PBY=2.0, QUANTITY="TEMPERATURE" /
&TAIL /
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
| `*_hrr.csv` | Heat release rate |
| `*_devc.csv` | Probes |
| `*.smv` | Smokeview scene |
| `slice files` | Slice fields |
| `.out` | Logs and warnings |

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
| namelist error | Syntax, comma, or slash error | Check the first error in `.out`. |
| geometry rejected | Illegal `XB` | Check mesh alignment. |
| wrong HRR | Area/RAMP/HRRPUA error | Check HRR CSV. |
| huge files | Output too frequent | Reduce output frequency. |
| poor parallel efficiency | Unreasonable mesh partitioning | Repartition. |

## 13. FDS Validation Matrix

This section keeps only FDS-specific executable checks; do not add vague "check logs or outputs" items here.

| Dimension | Required check | Handling on failure |
|---|---|---|
| namelist structure | `&HEAD`, `&TIME`, `&MESH`, and `&TAIL` must be complete, and every line must end with `/`. | Fix syntax; FDS is sensitive to commas, quotes, and namelist terminators. |
| mesh partitioning | `IJK` and `XB` in `&MESH` cover the computational domain, and multi-mesh boundaries align. | Recompute mesh and MPI partitioning; do not leave gaps or overlaps between meshes. |
| combustion model | `&REAC`, fuel, heat release, or pyrolysis settings match the problem type. | Return to caseDict to clarify fuel, HRR, ventilation, or material data. |
| geometry obstructions | `XB` coordinates of `&OBST`, `&VENT`, and `&HOLE` are inside the MESH domain, and vents are not blocked by obstructions. | Fix geometry mapping and coordinate units. |
| boundary materials | `&MATL` and `&SURF` bindings are clear; walls, fire sources, openings, and sprinkler surfaces do not reuse unnamed defaults. | Add materials and surfaces; avoid unnamed defaults. |
| device output | `&DEVC`, `&SLCF`, `&BNDF`, and `&DUMP` cover target quantities such as temperature, velocity, smoke, and HRR. | Add probes and slices, then rerun. |
| CFL and stability | `case.out` must not show persistent high CFL, divergence, or unexplained early stop. | Reduce time step, fix mesh, or adjust fire growth and ventilation. |
| conservation and fire source | `*_hrr.csv` is consistent with specified HRR/fuel-consumption trends, and mass/energy anomalies are explained. | Check `REAC`, `SURF`, `VENT`, fire-source area, and units. |

### Validation Order

1. First verify that input files and paths can be read by the command-line tool.
2. Then verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum steps or minimum time window and confirm no syntax, loading, or initialization errors occur.
4. Then inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are nonempty, have clear units, and can be reproduced by post-processing scripts.

## 14. FDS Project Organization

Recommended directories and key files:

```text
C-run/fds/case-1/case.fds
C-run/fds/case-1/logs/fds.log
C-run/fds/case-1/results/
D-post/fds_postprocess.py
```

Core input/output files:

- `case.fds`
- `case.out`
- `case.smv`
- `*_devc.csv`
- `*_hrr.csv`
- `*_slcf*`
- `*_bndf*`

Recommended run commands:

- `fds case.fds`
- `mpiexec -n N fds case.fds`

Organization principles:
- Keep the main entry file short and clear; split large meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user material on regeneration.
- For every run, record the command, version, working directory, and core input files in logs or a manifest.

## 15. FDS Modeling Points

### Input File

- Namelist terminator `/` is complete.
- All ID references exist.
- `XB` coordinates lie inside the computational domain.

### Fire Physics

- Fuel and HRR sources are clear.
- Wall thermal properties do not use unsourced defaults.
- Ventilation boundaries and pressure directions are clear.

### Output

- `DEVC` covers user-facing metrics.
- `SLCF`/`BNDF` do not generate useless massive files.
- CSV files can be parsed by post-processing scripts.

## 16. Task Recipes

### 16.1 Minimal Combustion Smoke Test

Purpose: confirm FDS can run and generate Smokeview files.

Method:
1. Use a small box with a single `MESH`.
2. Add a simple burner `SURF` or HRRPUA.
3. Set a short `T_END` and a small number of `SLCF`/`DEVC` outputs.

Acceptance:
- `.out`, `.smv`, and CSV are generated.
- The HRR curve is nonempty.

### 16.2 Room Fire

Purpose: simulate temperature and smoke layer in an enclosed or semi-enclosed space.

Method:
1. Define room `OBST` and opening `VENT`.
2. Set fire growth, fuel, and wall materials.
3. Place temperature, velocity, visibility, or oxygen-concentration probes.

Acceptance:
- Temperature-probe time series is reasonable.
- Smoke layer and ventilation direction are explainable.

### 16.3 Ventilation/Smoke Exhaust

Purpose: evaluate the effect of openings, fans, or exhaust flow rate.

Method:
1. Set opening, velocity, or pressure boundary on `VENT`.
2. Monitor mass flow and key-section velocity.
3. Compare different ventilation schemes.

Acceptance:
- Flow direction agrees with pressure difference.
- Temperature/smoke metrics vary reasonably with the scheme.

### 16.4 Sprinkler or Suppression

Purpose: preserve evidence when adding water sprinklers or suppression models.

Method:
1. First run the no-sprinkler baseline.
2. Define sprinkler, activation temperature, and water-flow parameters.
3. Compare HRR and temperature changes.

Acceptance:
- Sprinkler activation time is traceable.
- Suppression effect does not contradict fire-source settings.

### 16.5 Mesh Sensitivity

Purpose: check whether fire-source resolution and smoke flow are mesh-controlled.

Method:
1. Keep fire source and geometry fixed.
2. Change MESH size or partitioning.
3. Compare HRR, temperature peak, and smoke-layer height.

Acceptance:
- Key curve trends are stable.
- `D*/dx` or mesh-scale basis is explained.

### 16.6 MPI Partitioning

Purpose: make multi-mesh parallel results reproducible.

Method:
1. Assign reasonable processes to each mesh.
2. Check mesh-boundary alignment.
3. Save the run command and core count.

Acceptance:
- Parallel run has no mesh communication error.
- Output names are not overwritten.

### 16.7 Post-Processing Reproduction

Purpose: generate report figures from CSV and Smokeview data.

Method:
1. Parse `_devc.csv` and `_hrr.csv`.
2. Extract slices or boundary quantities at key times.
3. Generate temperature/HRR/visibility plots.

Acceptance:
- The script is rerunnable.
- Figure units and probe locations are clear.

### 16.8 Minimal Failure Reproduction

Purpose: localize namelist, mesh, or physical-setting errors.

Method:
1. Keep the smallest `HEAD/TIME/MESH/TAIL` plus the object that triggers the error.
2. Add back `REAC`, `SURF`, `OBST`, and `VENT` step by step.
3. Record the first ERROR in `.out`.

Acceptance:
- The minimal case triggers the same class of error.
- It is clear whether fallback is to geometry, mesh, materials, or run control.

## 17. FDS Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnosers for FDS, not modifying the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/` files.
- Outputs are the backend main entry file, subfiles, run script, clean script, and metadata.
- The generator must be idempotent: repeated execution with the same caseDict does not change user manual input.
- Unmapped fields must be written into warnings or errors and must not be silently dropped.

### 17.2 Run Wrapper

- `Allrun` or an equivalent script uses only relative paths inside the current case directory.
- Executable commands can be overridden through environment variables, for example `VIBEFLOW_FDS_CMD`.
- stdout/stderr must go to `logs/`; long tasks should preserve start, end, and failure status.
- Smoke-test and formal-run parameters are separated so long tasks do not hide input errors.

### 17.3 Result Parser

- Identify the existence, size, modification time, and purpose of `case.fds`.
- Identify the existence, size, modification time, and purpose of `case.out`.
- Identify the existence, size, modification time, and purpose of `case.smv`.
- Identify the existence, size, modification time, and purpose of `*_devc.csv`.
- Identify the existence, size, modification time, and purpose of `*_hrr.csv`.
- Identify the existence, size, modification time, and purpose of `*_slcf*`.
- Write key metrics to `D-post/fds_summary.csv` or a same-name JSON file.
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
7. First judge whether FDS fits the task; do not force-fit only because a template exists.
8. Every FDS-specific default must state its source, applicability, and risk.

## 19. Stage Fallback Rules

- Unclear requirements, units, materials, or physical objectives: return to `vibeflow-case-dict`.
- Missing geometry or region naming: return to the geometry skill.
- Inconsistent mesh, boundaries, markers, groups, or sets: return to the mesh skill.
- Commands, libraries, licenses, MPI, or runtime environment unavailable: return to the toolchain skill.
- FDS input parsing failed: stay in this skill and fix input; do not enter reporting.
- Solve failure or nonphysical results: check physical model, boundaries, materials, time step, mesh, and numerical control.
- Run succeeded but target outputs are missing: add output requests and rerun.
- Results cannot answer the user's question: return to run or post-processing for evidence.

## 20. FDS-Specific Review Checklist

### 20.1 Input File

- Namelist terminator `/` is complete.
- All ID references exist.
- `XB` coordinates lie inside the computational domain.

### 20.2 Fire Physics

- Fuel and HRR sources are clear.
- Wall thermal properties do not use unsourced defaults.
- Ventilation boundaries and pressure directions are clear.

### 20.3 Output

- `DEVC` covers user-facing metrics.
- `SLCF`/`BNDF` do not generate useless massive files.
- CSV files can be parsed by post-processing scripts.

### 20.9 Run and Results

- The run command can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are nonempty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended location | Purpose |
|---|---|---|
| Input | `case.fds` | FDS source of truth |
| Main log | `case.out`/`logs/fds.log` | Errors and stability |
| Smokeview | `case.smv` | Visualization entry point |
| Device CSV | `*_devc.csv` | Probe time series |
| HRR CSV | `*_hrr.csv` | Combustion-power evidence |
| Run script | `Allrun` or equivalent script | Reproduce the command |
| Clean script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate figures and tables |

## 22. Agent Self-Check Questions

- Why is this task suitable for FDS rather than another backend?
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

- Explain why FDS was chosen and its applicability boundary.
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
- Do not force a problem FDS is unsuitable for into a template.

## 25. FDS Delivery Gates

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

- FDS inputs, commands, logs, results, and post-processing scripts are complete.
- On exceptions, the workflow can clearly fall back to caseDict, geometry, mesh, toolchain, run, or postprocess.
- The playbook can independently guide the agent through one minimal reproducible case.
- The deliverable can be reviewed by the user without relying on verbal explanation.
