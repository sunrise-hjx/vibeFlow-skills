# LAMMPS Playbook

## Official Entries

This section centralizes official documentation, manuals, tutorials, and source-code entry points; links are not repeated later.
- Documentation: https://docs.lammps.org/
- Input scripts: https://docs.lammps.org/Commands_input.html
- Input structure: https://docs.lammps.org/Commands_structure.html
- Commands: https://docs.lammps.org/Commands.html
- Output howto: https://docs.lammps.org/latest/Howto_output.html
- Dump command: https://docs.lammps.org/dump.html
- Units: https://docs.lammps.org/units.html

## 1. Backend Positioning

- Software category: molecular dynamics / particles / material microscale simulation
- VibeCAE role: LAMMPS is the molecular-dynamics and particle-simulation backend in VibeCAE. It is driven by line-by-line input scripts, with core concepts including units, atom_style, potentials, fixes, computes, dumps, and restarts.
- Skill objective: enable the agent to generate backend cases from `0-caseDict/caseDict` that are runnable, diagnosable, reproducible, and reportable.
- Usage principle: first judge whether the software is suitable for the physical problem, then generate inputs; do not force a template just because one exists.

### Suitable Uses
- Atomic, molecular, coarse-grained, and granular simulations.
- Material heat transport, diffusion, tensile loading, shear, and structure analysis.
- Workflows that need trajectories, thermo output, per-atom quantities, and restarts.

### Unsuitable or Use with Caution
- Continuum engineering CFD/FEM.
- Material prediction with unclear potential sources.
- Cases that only need macroscopic fields but have no microscopic model.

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
- `C-run/lammps/case-1/in.case`
- `C-run/lammps/case-1/data.system`
- `C-run/lammps/case-1/potentials/`
- `C-run/lammps/case-1/dumps/`
- `C-run/lammps/case-1/restarts/`
- `C-run/lammps/case-1/logs/`
- `D-post/lammps_postprocess.py`

### Source-of-Truth and Artifact Boundaries
- `caseDict` is the source of truth for physics and workflow.
- Input files are execution sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and charts are runtime artifacts and must be reproducible.
- User-supplied geometry, meshes, materials, potentials, or templates should be placed in `Ref/` or the current backend's `input/` / `imports/`.

## 4. Toolchain Probe

```bash
LMP="${VIBEFLOW_LAMMPS:-lmp}"
"$LMP" -h
"$LMP" -skiprun -in in.case || true
"$LMP" -in in.case
```

If probing fails, do not continue writing case-result conclusions; switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `units` | Unit system. |
| `atom_style` | Particle properties and topology. |
| `pair_style` | Non-bonded interactions. |
| `fix` | Integration, thermostats, loading, and operations. |
| `compute` | Physical-quantity computation. |
| `dump` | Trajectory output. |
| `restart` | Continuation files. |

## 6. caseDict Mapping

| caseDict Semantics | Backend Expression |
|---|---|
| `materials` | mass, potential, pair_coeff |
| `domain` | region, box, boundary |
| `initials` | velocity, read_data, create_atoms |
| `execution` | run, timestep, thermo |
| `postProcessing` | compute, dump, fix ave/time |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed temporarily.
- Unit conversions must be recorded explicitly.
- caseDict fields unsupported by the backend must not be silently ignored; limitations must be written down.
- Derived parameters must state formulas and sources.
- When multiple backends share one case, keep the same physical names.

## 7. Standard Usage Workflow

1. Determine `units` and `atom_style`.
2. Read or create the data file.
3. Set boundaries and neighbor lists.
4. Define potentials and coefficients.
5. Define groups.
6. Define computes and fixes.
7. Set thermo and dump output.
8. First run `minimize` or `run 0`.
9. Run a short smoke test.
10. Run the production simulation.
11. Post-process logs and dumps.
12. Record runtime artifacts, logs, errors, and validation status.
13. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
units           metal
atom_style      atomic
boundary        p p p
read_data       data.system
pair_style      eam/alloy
pair_coeff      * * potentials/alloy.eam.alloy Al
neighbor        2.0 bin
neigh_modify    every 1 delay 0 check yes
timestep        0.001
thermo          100
thermo_style    custom step temp pe ke etotal press
dump            trj all custom 1000 dumps/traj.lammpstrj id type x y z
run             10000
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
| `log.lammps` | Thermo output and errors |
| `dumps/*.lammpstrj` | Trajectories |
| `restarts/*.restart` | Continuation |
| `thermo.csv` | Curves |
| `rdf/msd/stress.csv` | Dedicated analyses |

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
| Lost atoms | Time step too large or initial overlap | Reduce timestep and minimize. |
| Non-numeric coords | System blew up | Check potential and initial structure. |
| Unknown command | Package/style unavailable | Use `lmp -h` to inspect the build. |
| pair coeff missing | Incomplete type configuration | Complete `pair_coeff`. |
| dump too large | Output frequency too high | Change the output strategy. |

## 13. LAMMPS Validation Matrix

This section keeps only LAMMPS-specific, executable checks; do not add generic "check logs or outputs" items.

| Dimension | Required Check | Handling on Failure |
|---|---|---|
| Unit system | `units real/metal/lj/si` determines all dimensions, and potentials, time step, temperature, and pressure must match. | Return to caseDict and potential sources to unify units. |
| Atom style | `atom_style` is consistent with data-file columns and topology information such as bonds, angles, and charge. | Fix the data file or atom_style. |
| Potential | `pair_style`, `pair_coeff`, potential file path, and element order are correct. | Check the potential file and element mapping; do not guess from the filename. |
| Boundary and box | `boundary`, region, and box size are consistent with the physical problem. | Fix the modeling script or data file. |
| Initial structure | Atom count, type count, density, and overlap checks are reasonable after read_data/create_atoms. | Minimize first or fix the configuration. |
| Integration and thermostats | `fix nve/nvt/npt` and thermostat/barostat parameters are consistent with the ensemble. | Do not apply conflicting fixes simultaneously. |
| Stability | Temperature, energy, and pressure in `log.lammps` have no NaN/Inf or unexplained severe drift. | Reduce timestep, minimize, or fix potential/boundaries. |
| Output | `thermo_style`, `dump`, and `compute` cover target quantities such as energy, temperature, pressure, MSD, and stress. | Add compute/dump and rerun. |

### Validation Order

1. First verify that input files and paths can be read by command-line tools.
2. Then verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum number of steps or minimum time window to confirm there are no syntax, load, or initialization errors.
4. Then inspect the first fatal/error/warning in logs and decide whether it blocks delivery.
5. Finally check that target outputs exist, are non-empty, have clear units, and can be reproduced by post-processing scripts.

## 14. LAMMPS Project Organization

Recommended directories and key files:

```text
C-run/lammps/case-1/in.case
C-run/lammps/case-1/data/
C-run/lammps/case-1/logs/log.lammps
C-run/lammps/case-1/dump/
D-post/lammps_postprocess.py
```

Core input/output files:

- `in.case`
- `data.*`
- `log.lammps`
- `dump.*`
- `restart.*`
- `thermo.csv`

Recommended run commands:

- `lmp -in in.case`
- `mpirun -np N lmp -in in.case`

Organization principles:
- Keep the main entry file short and clear; split long meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user material during regeneration.
- Each run records the command, version, working directory, and core input files in logs or the manifest.

## 15. LAMMPS Modeling Points

### Input Script

- `units` is consistent with potentials.
- `atom_style` is consistent with data.
- Fixes do not conflict.

### Physical Settings

- The ensemble matches the target quantities.
- The time step is conservative.
- The initial configuration has been minimized, or the reason is stated.

### Output

- Thermo output includes key quantities.
- Dump frequency is not excessive.
- The restart strategy is clear.

## 16. Task Recipes

### 16.1 Minimal LJ Smoke Test

Purpose: confirm that the LAMMPS executable, input, and dump output work.

Method:
1. Use `units lj` and a simple lattice.
2. Define `pair_style lj/cut`.
3. Run a short `run` and output thermo/dump.

Acceptance:
- The log has no ERROR.
- Atom count and energy output are normal.

### 16.2 Energy Minimization

Purpose: remove initial overlaps and high-energy structures.

Method:
1. Read data.
2. Set the potential.
3. Run `minimize`.
4. Save minimized data.

Acceptance:
- Potential energy decreases.
- Maximum force or convergence status can be reported.

### 16.3 NVT/NPT Equilibration

Purpose: obtain equilibrium at the target temperature/pressure.

Method:
1. First use NVT for heating or holding temperature.
2. Then use NPT to adjust pressure.
3. Record temperature, pressure, and volume.

Acceptance:
- Means are close to targets.
- Energy has no systematic drift.

### 16.4 Tension/Shear

Purpose: compute stress-strain response.

Method:
1. Define deformation direction and strain rate.
2. Use `fix deform` or moving boundaries.
3. Output stress, strain, and temperature.

Acceptance:
- The stress-strain curve is continuous.
- Strain rate and units are clear.

### 16.5 Diffusion/MSD

Purpose: compute the diffusion coefficient.

Method:
1. Define `compute msd` after equilibration.
2. Sample for sufficient time.
3. Fit the linear MSD region.

Acceptance:
- The fit window is clearly explained.
- Diffusion-coefficient units are correct.

### 16.6 Thermal Conductivity or Heat Flux

Purpose: evaluate heat transport.

Method:
1. Choose the Green-Kubo or NEMD method.
2. Record heat flux, autocorrelation, or temperature gradient.
3. Perform time averaging.

Acceptance:
- Method, sampling length, and error bars are explained.

### 16.7 Restart Continuation

Purpose: resume a long simulation from restart.

Method:
1. Write restarts periodically.
2. Change only necessary parameters in the continuation script.
3. Compare thermo continuity before and after continuation.

Acceptance:
- No duplicate timing or overwriting.
- Results continue seamlessly.

### 16.8 Minimal Failure Reproduction

Purpose: locate ERROR, lost atoms, or NaN.

Method:
1. Keep the minimal data, potential, and triggering fix.
2. Shorten the number of run steps.
3. Record the first LAMMPS ERROR.

Acceptance:
- The error is reproducible.
- The cause can be distinguished as potential, time step, boundary, or configuration.

## 17. LAMMPS Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnosers for LAMMPS; it does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/`.
- Outputs include the current backend's main entry file, subfiles, run scripts, clean scripts, and metadata.
- The generator must be idempotent: repeated execution on the same caseDict must not change user-edited inputs.
- Unmapped fields must be written as warnings or errors and must not be silently dropped.

### 17.2 Run Wrapper

- `Allrun` or equivalent scripts use only relative paths inside the current case directory.
- Executable commands can be overridden through environment variables, for example `VIBEFLOW_LAMMPS_CMD`.
- stdout/stderr must go into `logs/`; long tasks must preserve start, finish, and failure status.
- Smoke-test parameters and production-run parameters are separated, so long jobs do not hide input errors.

### 17.3 Result Parser

- Identify existence, size, modification time, and purpose of `in.case`.
- Identify existence, size, modification time, and purpose of `data.*`.
- Identify existence, size, modification time, and purpose of `log.lammps`.
- Identify existence, size, modification time, and purpose of `dump.*`.
- Identify existence, size, modification time, and purpose of `restart.*`.
- Identify existence, size, modification time, and purpose of `thermo.csv`.
- Write key metrics to `D-post/lammps_summary.csv` or a same-name JSON file.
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
7. First judge whether LAMMPS is suitable for the task; do not force it just because a template exists.
8. All LAMMPS-specific defaults must state their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives unclear: return to `vibeflow-case-dict`.
- Geometry or region naming missing: return to the geometry skill.
- Mesh, boundary, marker, group, or set inconsistent: return to the mesh skill.
- Command, library, license, MPI, or runtime environment unavailable: return to the toolchain skill.
- LAMMPS input parse failure: stay in the current skill to fix the input; do not enter reporting.
- Solve failure or nonphysical results: check the physical model, boundaries, materials, time step, mesh, and numerical controls.
- Run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user question: return to run or post-processing to add evidence.

## 20. LAMMPS-Specific Review Checklist

### 20.1 Input Script

- `units` is consistent with potentials.
- `atom_style` is consistent with data.
- Fixes do not conflict.

### 20.2 Physical Settings

- The ensemble matches the target quantities.
- The time step is conservative.
- The initial configuration has been minimized, or the reason is stated.

### 20.3 Output

- Thermo output includes key quantities.
- Dump frequency is not excessive.
- The restart strategy is clear.

### 20.9 Run and Results

- The run command can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are non-empty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended Location | Purpose |
|---|---|---|
| Input | `in.case` | MD workflow |
| Data | `data.*` | Initial configuration |
| Log | `log.lammps` | Thermo output and errors |
| Trajectory | `dump.*` | Structural evolution |
| Restart | `restart.*` | Continuation evidence |
| Run script | `Allrun` or equivalent script | Reproducible command |
| Clean script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate charts and tables |

## 22. Agent Self-Check Questions

- Why is this task suitable for LAMMPS rather than another backend?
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

- State why LAMMPS was selected and what its applicability limits are.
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
- Do not force tasks unsuitable for LAMMPS into a template.

## 25. LAMMPS Delivery Gates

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

- LAMMPS inputs, commands, logs, results, and post-processing scripts are complete.
- On exceptions, fallback to caseDict, geometry, mesh, toolchain, run, or postprocess is clear.
- The playbook can independently guide an agent through a minimal reproducible case.
- The delivery can be reviewed by the user instead of relying on verbal explanation.
