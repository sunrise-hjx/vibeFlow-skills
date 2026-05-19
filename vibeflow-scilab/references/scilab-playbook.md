# Scilab Playbook

## Official Entry Points

This section centralizes official documentation, manuals, tutorials, and source entry points. Links are not repeated later.
- Online help: https://help.scilab.org/
- Command line options: https://help.scilab.org/docs/2024.0.0/en_US/scilab.html
- Scilab website: https://www.scilab.org/
- Xcos: https://www.scilab.org/software/xcos

## 1. Backend Positioning

- Software category: numerical computing / control / engineering scripting / Xcos
- VibeCAE role: Scilab is the engineering numerical scripting and control-system backend in VibeCAE. It is suitable for matrix computing, optimization, signal processing, control, Xcos, and lightweight data post-processing.
- Skill objective: enable the agent to generate runnable, diagnosable, reproducible, and reportable backend cases from `0-caseDict/caseDict`.
- Usage principle: first decide whether the software is suitable for the physical problem, then generate inputs; do not force an existing template onto the task just because it exists.

### Suitable Uses
- Control systems, transfer functions, state space, and frequency response.
- Optimization, parameter fitting, and reduced-order models.
- CSV/log data processing from solver results.
- Xcos dynamic-system block diagrams.

### Unsuitable Or Use With Caution
- Large field solvers.
- Post-processing that requires deep integration with the Python scientific ecosystem.
- Headless workflows whose scripts depend on interactive Xcos operations.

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
- `C-run/scilab/case-1/main.sce`
- `C-run/scilab/case-1/functions/*.sci`
- `C-run/scilab/case-1/data/`
- `C-run/scilab/case-1/results/`
- `C-run/scilab/case-1/logs/`

### Source-Of-Truth And Artifact Boundary
- `caseDict` is the source of truth for physics and workflow.
- Input files are execution sources of truth derived from `caseDict` and upstream artifacts.
- Logs, results, and charts are runtime artifacts and must be reproducible.
- User-provided geometry, meshes, materials, potential functions, or templates should be placed under `Ref/` or the current backend's `input/` or `imports/`.

## 4. Toolchain Probe

```bash
SCILAB="${VIBEFLOW_SCILAB:-scilab-cli}"
"$SCILAB" -version || true
"$SCILAB" -nw -f main.sce -quit
```

If the probe fails, do not continue to write case-result conclusions. Switch to `vibeflow-toolchain` to handle the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `sce` | Main script. |
| `sci` | Function file. |
| `csvRead/csvWrite` | Table input and output. |
| `Xcos` | Block-diagram dynamic system. |
| `sciargs` | Command-line arguments. |
| `mopen/mgetl/mclose` | Text IO. |

## 6. caseDict Mapping

| caseDict Semantics | Backend Expression |
|---|---|
| `parameters` | Script variables or JSON/CSV |
| `objective` | Function file |
| `postProcessing` | CSV/plot |
| `control` | State-space/transfer function |
| `xcos` | zcos + parameter table |

### Mapping Principles
- Names must be stable; boundaries, regions, and materials must not be renamed ad hoc.
- Unit conversions must be recorded explicitly.
- caseDict fields unsupported by the backend must not be ignored silently; write them into limitations.
- Derived parameters must include formulas and sources.
- When multiple backends share the same case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Create `caseDir`.
2. Create `logs` and `results`.
3. Load functions.
4. Read data.
5. Execute calculations or optimization.
6. Write CSV files.
7. Export charts.
8. Record logs.
9. Run sanity checks.
10. Record runtime artifacts, logs, errors, and validation status.
11. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
mode(-1);
caseDir = get_absolute_file_path("main.sce");
chdir(caseDir);
if ~isdir("results") then mkdir("results"); end
exec("functions/model.sci", -1);
data = csvRead("data/input.csv");
result = model(data);
csvWrite(result, "results/result.csv");
exit;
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
| `results/*.csv` | Numerical tables |
| `results/*.png` | Charts |
| `logs/scilab.log` | Log |
| `*.zcos` | Xcos model |
| `summary.json` | VibeCAE summary |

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
| unable to open display | GUI dependency | Switch to CLI or remove GUI usage. |
| Script does not exit | Missing `exit` or `-quit` | Add explicit exit handling. |
| Wrong CSV columns | Delimiter/header mismatch | Specify reading explicitly. |
| Path error | Depends on cwd | Use `caseDir`. |
| Plot not saved | Only `plot` was called | Export explicitly. |

## 13. Scilab Validation Matrix

This section keeps only Scilab-specific executable checks. Do not add generic "check logs or outputs" items here.

| Dimension | Required Check | Action On Failure |
|---|---|---|
| Script entry | `case.sce` can run from the CLI without a GUI, and paths are relative to the case directory. | Fix the working directory and `exec` paths. |
| Function loading | `.sci` functions are loaded through `exec`, and function names and file responsibilities are clear. | Split functions and complete the loading order. |
| Data input | CSV/MAT/text reading handles column names, units, and missing values. | Fix the data schema; do not let scripts guess columns. |
| Numerical algorithm | Parameters for linear algebra, ODE, optimization, or control algorithms are explicit; tolerances and iterations are recorded. | Add algorithm-selection notes and validation cases. |
| Dimension checks | Matrix sizes, sampling time, state vectors, and input/output dimensions are consistent. | Add assertions or dimension logs. |
| Randomness | If random numbers are used, the seed is fixed and recorded. | Add a seed to avoid non-reproducibility. |
| Output | CSV/PNG/logs contain target metrics, units, and data sources. | Add `csvWrite`, plotting, and summary output. |
| Error handling | When the script fails, logs and the error line are preserved; exceptions are not swallowed silently. | Enable diary/logging and explicit status checks. |

### Validation Order

1. First verify that input files and paths can be read by command-line tools.
2. Then verify that meshes, regions, boundaries, materials, or model entities are referenced correctly.
3. Then run the minimum step count or time window to confirm there are no syntax, loading, or initialization errors.
4. Then inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are non-empty, have clear units, and can be reproduced by post-processing scripts.

## 14. Scilab Project Organization

Recommended directories and key files:

```text
C-run/scilab/case-1/case.sce
C-run/scilab/case-1/functions/
C-run/scilab/case-1/data/
C-run/scilab/case-1/results/
D-post/scilab_postprocess.py
```

Core input/output files:

- `case.sce`
- `functions/*.sci`
- `data/*.csv`
- `results/*.csv`
- `figures/*.png`
- `logs/scilab.log`

Recommended run commands:

- `scilab-cli -nb -f case.sce`
- `scilab-adv-cli -nb -f case.sce`

Organization principles:
- Keep the main entry file short and clear; move long meshes, material libraries, functions, or data files into subdirectories.
- Use relative paths or environment variables for all paths; do not write machine-local absolute paths.
- Manage generated files separately from user-imported files to avoid overwriting user materials during regeneration.
- Record the command, version, working directory, and core input files in the log or manifest for every run.

## 15. Scilab Modeling Points

### Scripts

- Entry is headless.
- Paths are relative.
- Function loading order is clear.

### Numerics

- Matrix dimensions are checked.
- Tolerances and iterations are recorded.
- Random seed is fixed.

### Outputs

- CSV/PNG output is reproducible.
- Units and column names are complete.
- Logs are preserved.

## 16. Task Recipes

### 16.1 Minimal CLI Smoke Test

Purpose: confirm that Scilab can execute without a GUI.

Method:
1. Create `case.sce`.
2. Write a simple matrix calculation and CSV output.
3. Save the log.

Acceptance:
- The log has no error.
- The CSV values are correct.

### 16.2 Parameter Calculator

Purpose: derive dimensionless numbers or engineering parameters from caseDict.

Method:
1. Read parameter JSON/CSV.
2. Compute Re, Pr, damping ratio, stability margin, and similar quantities.
3. Output a summary CSV.

Acceptance:
- Formulas and units are written in script comments.

### 16.3 ODE / Dynamic System

Purpose: solve transient responses or control models.

Method:
1. Define state equations.
2. Set the time step and initial values.
3. Output state time series.

Acceptance:
- The time series is continuous.
- Simple limiting cases are verifiable.

### 16.4 Optimization

Purpose: perform parameter fitting or design-variable search.

Method:
1. Define the objective function and constraints.
2. Record initial values, bounds, and iterations.
3. Save the optimum and history.

Acceptance:
- The objective decreases.
- Constraints are satisfied.

### 16.5 Signal Processing

Purpose: process sensor or simulation time series.

Method:
1. Read sampled data.
2. Perform filtering, FFT, or statistical analysis.
3. Output charts and metrics.

Acceptance:
- Sampling frequency and window settings are clear.

### 16.6 Control Analysis

Purpose: transfer functions, state space, and stability.

Method:
1. Define system matrices.
2. Compute poles, step response, or frequency response.
3. Output stability margins.

Acceptance:
- Matrix dimensions are consistent.
- Chart units are complete.

### 16.7 Post-Processing Reproduction

Purpose: generate charts from another backend's results.

Method:
1. Read CSV.
2. Compute derived quantities.
3. Generate PNG and summary output.

Acceptance:
- The script does not depend on a GUI.

### 16.8 Minimal Failure Reproduction

Purpose: locate data, matrix-dimension, or algorithm failures.

Method:
1. Preserve the minimal input data.
2. Reduce the case to a single function.
3. Record the Scilab error.

Acceptance:
- The error is reproducible and the dimension/data root cause is clear.

## 17. Scilab Development Mode

Development mode here refers to VibeCAE input generators, run wrappers, result parsers, and diagnostics for Scilab. It does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/`.
- Outputs are the current backend's main entry files, child files, run scripts, cleanup scripts, and metadata.
- The generator must be idempotent: repeated execution from the same caseDict must not change user-provided input.
- Unmapped fields must be written to warnings or errors and must not be dropped silently.

### 17.2 Run Wrapper

- `Allrun` or equivalent scripts use only relative paths inside the current case directory.
- Executable commands are overrideable through environment variables, for example `VIBEFLOW_SCILAB_CMD`.
- stdout/stderr must go into `logs/`; long jobs must preserve start, end, and failure status.
- Smoke-test and production-run parameters are separate so long jobs do not hide input errors.

### 17.3 Result Parser

- Identify the existence, size, modification time, and purpose of `case.sce`.
- Identify the existence, size, modification time, and purpose of `functions/*.sci`.
- Identify the existence, size, modification time, and purpose of `data/*.csv`.
- Identify the existence, size, modification time, and purpose of `results/*.csv`.
- Identify the existence, size, modification time, and purpose of `figures/*.png`.
- Identify the existence, size, modification time, and purpose of `logs/scilab.log`.
- Write key metrics to `D-post/scilab_summary.csv` or a same-named JSON file.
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
7. First decide whether Scilab is suitable for the task; do not force a template just because one exists.
8. All Scilab-specific defaults must include their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives unclear: return to `vibeflow-case-dict`.
- Geometry or region naming missing: return to the geometry skill.
- Meshes, boundaries, markers, groups, or sets inconsistent: return to the mesh skill.
- Commands, libraries, licenses, MPI, or runtime environment unavailable: return to the toolchain skill.
- Scilab input parsing fails: stay in the current skill and fix the input; do not enter reporting.
- Solve fails or results are nonphysical: inspect physical models, boundaries, materials, time step, mesh, and numerical controls.
- Run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user's question: return to run or post-processing to add evidence.

## 20. Scilab-Specific Review Checklist

### 20.1 Scripts

- Entry is headless.
- Paths are relative.
- Function loading order is clear.

### 20.2 Numerics

- Matrix dimensions are checked.
- Tolerances and iterations are recorded.
- Random seed is fixed.

### 20.3 Outputs

- CSV/PNG output is reproducible.
- Units and column names are complete.
- Logs are preserved.

### 20.9 Run And Results

- Run commands can be copied and rerun.
- The first error in the log has been handled or recorded.
- Output files exist, are non-empty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended Location | Purpose |
|---|---|---|
| Entry script | `case.sce` | Calculation workflow |
| Functions | `functions/*.sci` | Algorithm implementation |
| Data | `data/*.csv` | Input |
| Log | `logs/scilab.log` | Runtime diagnostics |
| Results | `results/*.csv`/`figures/*.png` | Report evidence |
| Run script | `Allrun` or equivalent script | Reproducible command |
| Cleanup script | `Allclean` or equivalent script | Clean artifacts while preserving sources of truth |
| Post-processing script | `D-post/` | Regenerate charts and tables |

## 22. Agent Self-Check Questions

- Why is Scilab suitable for this task instead of another backend?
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

- Explain why Scilab was selected and what its applicability boundary is.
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
- Do not force unsuitable problems into a Scilab template.

## 25. Scilab Delivery Gates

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

- Scilab inputs, commands, logs, results, and post-processing scripts are complete.
- Exceptions can be clearly routed back to caseDict, geometry, mesh, toolchain, run, or post-processing.
- The playbook can independently guide an agent through a minimal reproducible case.
- The delivery can be reviewed by the user without relying on verbal explanation.
