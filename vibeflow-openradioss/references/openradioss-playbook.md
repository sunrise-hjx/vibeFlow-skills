# OpenRadioss Playbook

## Official Entry Points

This section centralizes official documentation, manuals, tutorials, and source-code entry points. Later sections do not repeat these links.

- OpenRadioss docs: https://openradioss.atlassian.net/wiki/spaces/OPENRADIOSS/overview
- GitHub: https://github.com/OpenRadioss/OpenRadioss
- Altair Radioss docs: https://help.altair.com/hwsolvers/rad/index.htm

## 1. Backend Positioning

- Software category: explicit dynamics / impact / crash / drop.
- VibeCAE role: OpenRadioss is the explicit-dynamics backend in VibeCAE, suitable for impact, crash, drop, blast, forming, large deformation, and strong contact.
- Skill goal: allow the agent to generate runnable, diagnosable, reproducible, and reportable backend cases from `0-caseDict/caseDict`.
- Usage principle: first decide whether the software fits the physical problem, then generate inputs. Do not force a template only because it exists.

### Suitable Uses

- Crash, impact, and drop tests.
- Large deformation, strong contact, and explicit transient response.
- Safety analysis driven by energy and time-history curves.

### Unsuitable or Risky Uses

- Linear static analysis.
- High-speed operating conditions without dynamic material parameters.
- Reports that do not check energy balance.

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

- `C-run/openradioss/case-1/case_0000.rad`
- `C-run/openradioss/case-1/case_0001.rad`
- `C-run/openradioss/case-1/include/`
- `C-run/openradioss/case-1/results/`
- `C-run/openradioss/case-1/logs/`

### Source-of-Truth and Artifact Boundary

- `caseDict` is the source of truth for physics and workflow intent.
- Input files are execution sources derived from `caseDict` and upstream artifacts.
- Logs, results, and plots are runtime artifacts and must be reproducible.
- User-provided geometry, mesh, materials, potential functions, or templates should be placed in `Ref/` or in this backend's `input/` / `imports/` directory.

## 4. Toolchain Probe

```bash
STARTER="${VIBEFLOW_RADIOSS_STARTER:-starter_linux64_gf}"
ENGINE="${VIBEFLOW_RADIOSS_ENGINE:-engine_linux64_gf}"
"$STARTER" -i case_0000.rad
"$ENGINE" -i case_0001.rad
```

If probing fails, do not continue writing result conclusions. Hand off to `vibeflow-toolchain` to fix the environment.

## 5. Core Concepts

| Concept | Meaning |
|---|---|
| `Starter` | Model checking and initialization. |
| `Engine` | Time integration. |
| `part` | Part. |
| `property` | Element property. |
| `material` | Material LAW. |
| `interface` | Contact. |
| `time history` | Sensor curves. |

## 6. caseDict Mapping

| caseDict meaning | Backend expression |
|---|---|
| `parts` | Part/property/material. |
| `contacts` | Interface. |
| `loads` | Imposed velocity, force, or pressure. |
| `initials` | Initial velocity. |
| `execution` | Engine time and output controls. |
| `postProcessing` | Time history, energy, and animation. |

### Mapping Principles

- Names must be stable. Boundaries, regions, and materials must not be renamed ad hoc.
- Unit conversion must be recorded explicitly.
- Backend-unsupported `caseDict` fields must not be silently ignored; record the limitation.
- Derived parameters must state the formula and source.
- When multiple backends share one case, keep the same physical naming.

## 7. Standard Usage Workflow

1. Generate the Starter deck.
2. Generate the Engine deck.
3. Check units.
4. Check parts/materials/properties.
5. Check contacts.
6. Run Starter.
7. Read Starter output.
8. Run a short Engine test.
9. Check energy.
10. Run the formal case.
11. Post-process time history.
12. Record artifacts, logs, errors, and validation status.
13. Write the corresponding workflow state, artifacts, and errors back to `caseDict`.

## 8. Minimal Input Skeleton

```text
# case_0000.rad: Starter deck
# mesh, parts, materials, contacts, BCs
# case_0001.rad: Engine deck
# termination time, time step, outputs, restart
# Always run Starter before Engine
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
| `Starter .out` | Model checks. |
| `Engine .out` | Runtime diagnostics. |
| `time history` | Force, displacement, and energy curves. |
| `animation` | Field results. |
| `restart` | Continuation run. |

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
| Starter fails | Missing card, ID, or material. | Inspect the first error. |
| Engine crash | Contact, units, or time-step issue. | Check energy and contact. |
| High hourglass energy | Element-control problem. | Adjust element type or control. |
| Energy drift | Contact or mass scaling. | Check energy curves. |
| Missing time history | Output request missing. | Add output cards. |

## 13. OpenRadioss Validation Matrix

This section keeps only OpenRadioss-specific executable checks; do not replace it with generic "check logs or outputs" advice.

| Dimension | Required check | If it fails |
|---|---|---|
| Starter/Engine separation | `case_0000.rad` contains model, materials, properties, and contacts; `case_0001.rad` contains termination time, output, time step, and run controls. | Split the decks again; do not put everything into one file. |
| Unit system | `/UNIT` or project notes clearly define length, mass, time, and force units; materials, velocities, and loads are consistent. | Return to `caseDict` and unify units. |
| Nodes/elements | `/NODE`, `/SHELL`, `/BRICK`, and similar IDs are unique; element quality and normals are reasonable. | Return to mesh conversion or preprocessing. |
| Part/property/material | `/PART` correctly binds `/PROP` and `/MAT`; shell thickness, solid properties, and material LAW parameters are complete. | Add property/material mappings. |
| Contact interface | `/INTER/TYPE...`, surfaces, master/slave sides, gap, friction, and deletion logic are clear. | Start from a no-contact or low-speed version, then tune contact. |
| Boundaries/loads | `/BCS`, `/CLOAD`, initial velocity, gravity, or imposed motion references node groups. | Fix groups and directions. |
| Time-step stability | Engine logs make time step, mass scaling, negative volume, and energy errors traceable. | Adjust mesh, material wave speed, mass scaling, or contact. |
| Energy balance | Kinetic, internal, contact, hourglass, and total energy trends are reasonable. | Check element type, hourglass, contact, and time step. |

### Validation Order

1. Verify that command-line tools can read input files and paths.
2. Verify that mesh, regions, boundaries, materials, or model entities are referenced correctly.
3. Run the minimum number of steps or a minimal time window to catch syntax, loading, and initialization errors.
4. Inspect the first fatal/error/warning in the log and decide whether it blocks delivery.
5. Finally check that target outputs exist, are nonempty, have clear units, and can be reproduced by post-processing scripts.

## 14. OpenRadioss Project Organization

Recommended directories and key files:

```text
C-run/openradioss/case-1/case_0000.rad
C-run/openradioss/case-1/case_0001.rad
C-run/openradioss/case-1/logs/
C-run/openradioss/case-1/results/
D-post/openradioss_postprocess.py
```

Core input/output files:

- `case_0000.rad`
- `case_0001.rad`
- `*.out`
- `*.sta`
- `*.h3d`
- `T01` / time-history files

Recommended commands:

- `starter_linux64_gf -i case_0000.rad`
- `engine_linux64_gf -i case_0001.rad`

Organization principles:

- Keep the main entry short and clear; move long meshes, material libraries, functions, or data files to subdirectories.
- Use relative paths or environment variables; do not write local absolute paths.
- Manage generated files separately from user imports, so regeneration does not overwrite user material.
- Record commands, versions, working directories, and core input files in logs or manifests for every run.

## 15. OpenRadioss Modeling Points

### Deck

- Starter and Engine responsibilities are clear.
- IDs do not conflict.
- Include paths are relative.

### Explicit Stability

- The time-step source is clear.
- Hourglass, negative volume, and mass scaling have been checked.
- Energy balance can be reported.

### Output

- Both animation and TH are available.
- Output frequency is not excessive.
- Post-processing scripts can read key curves.

## 16. Task Recipes

### 16.1 Starter Smoke Test

Purpose: validate deck syntax and model reading.

Method:
1. Use minimal nodes/elements/material/part.
2. Run Starter.
3. Check Starter output and status.

Acceptance:
- Starter has no fatal error.
- Model statistics are correct.

### 16.2 Explicit Impact

Purpose: simulate crash, drop, or impact response.

Method:
1. Define initial velocity or the impactor.
2. Set contacts and materials.
3. Use Engine controls for termination time and output.

Acceptance:
- Energy conversion is reasonable.
- Contact force and deformation histories are explainable.

### 16.3 Quasi-Static Explicit

Purpose: approximate slow loading with an explicit method.

Method:
1. Use slow loading or mass scaling.
2. Monitor kinetic/internal energy ratio.
3. Output reaction force and displacement.

Acceptance:
- Kinetic-energy fraction is low enough.
- Load-displacement curve is smooth.

### 16.4 Contact Debugging

Purpose: locate penetration, explosion, or instability.

Method:
1. Start from frictionless contact.
2. Check normals, gap, and stiffness.
3. Increase complexity gradually.

Acceptance:
- Penetration and contact energy are controlled.

### 16.5 Material LAW Validation

Purpose: confirm elastic-plastic, foam, or rubber parameters.

Method:
1. Use a single-element tension/compression coupon.
2. Compare against the material curve.
3. Confirm strain-rate and failure parameters.

Acceptance:
- Stress-strain response matches the input.

### 16.6 Time Step / Mass Scaling

Purpose: stabilize high-cost explicit models.

Method:
1. Record the location of the minimum time step.
2. Use `/DT` carefully.
3. Compare mass increase and dynamic response.

Acceptance:
- Mass-scaling ratio is recorded.
- Target response is not obviously changed.

### 16.7 Output Configuration

Purpose: generate animation and time-history results.

Method:
1. Configure `/ANIM`, `/TFILE`, or TH requests.
2. Select nodes, elements, contact forces, and energy outputs.
3. Control output frequency.

Acceptance:
- Result files are readable and not excessively large.

### 16.8 Minimal Failure Reproduction

Purpose: locate Starter fatal errors or Engine blow-up.

Method:
1. Keep the minimal part/material/contact.
2. Shorten termination time.
3. Record the first warning/fatal and energy abnormality.

Acceptance:
- The error is reproducible and the fallback stage is clear.

## 17. OpenRadioss Development Mode

Development mode here means VibeCAE input generators, run wrappers, result parsers, and diagnostics for OpenRadioss; it does not modify the software itself by default.

### 17.1 Input Generator

- Inputs come from `0-caseDict/caseDict`, upstream geometry/mesh manifests, and user `Ref/` files.
- Outputs include the current backend entry files, subfiles, run script, clean script, and metadata.
- The generator must be idempotent: repeating it with the same `caseDict` must not alter user-edited inputs.
- Unmapped fields must be written to warnings or errors, not silently dropped.

### 17.2 Run Wrapper

- `Allrun` or an equivalent script must use only relative paths inside the current case directory.
- Executable commands should be overridable through environment variables, such as `VIBEFLOW_OPENRADIOSS_STARTER`.
- stdout/stderr must go to `logs/`; long tasks must preserve start, finish, and failure status.
- Keep smoke-test parameters separate from formal run parameters, so long runs do not hide input errors.

### 17.3 Result Parser

- Identify existence, size, modification time, and purpose of `case_0000.rad`.
- Identify existence, size, modification time, and purpose of `case_0001.rad`.
- Identify existence, size, modification time, and purpose of `*.out`.
- Identify existence, size, modification time, and purpose of `*.sta`.
- Identify existence, size, modification time, and purpose of `*.h3d`.
- Identify existence, size, modification time, and purpose of `T01` / time-history files.
- Write key metrics to `D-post/openradioss_summary.csv` or a same-purpose JSON file.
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
7. Decide whether OpenRadioss fits the task before applying a template.
8. All OpenRadioss-specific defaults must state their source, applicability, and risk.

## 19. Stage Fallback Rules

- Requirements, units, materials, or physical objectives are unclear: return to `vibeflow-case-dict`.
- Geometry or region naming is missing: return to the geometry skill.
- Mesh, boundary, marker, group, or set names are inconsistent: return to the mesh skill.
- Commands, libraries, license state, MPI, or runtime environment are unavailable: return to the toolchain skill.
- OpenRadioss input parsing fails: stay in this skill and fix inputs; do not enter reporting.
- Solver fails or results are nonphysical: inspect physical model, boundaries, materials, time step, mesh, and numerical controls.
- The run succeeds but target output is missing: add output requests and rerun.
- Results cannot answer the user question: return to the run or post-processing stage for evidence.

## 20. OpenRadioss Review Checklist

### 20.1 Deck

- Starter and Engine responsibilities are clear.
- IDs do not conflict.
- Include paths are relative.

### 20.2 Explicit Stability

- The time-step source is clear.
- Hourglass, negative volume, and mass scaling have been checked.
- Energy balance can be reported.

### 20.3 Output

- Both animation and TH are available.
- Output frequency is not excessive.
- Post-processing scripts can read key curves.

### 20.9 Run and Results

- Run commands can be copied and rerun.
- The first log error has been handled or recorded.
- Output files exist, are nonempty, and have clear units.
- Post-processing scripts do not depend on manual GUI operations.

## 21. Evidence Package

| Evidence | Recommended location | Purpose |
|---|---|---|
| Starter deck | `case_0000.rad` | Model source of truth. |
| Engine deck | `case_0001.rad` | Run control. |
| Starter log | `logs/starter.out` | Model checks. |
| Engine log | `logs/engine.out` / `.sta` | Stability and energy. |
| Results | `*.h3d` / time-history files | Fields and curves. |
| Run script | `Allrun` or equivalent | Reproducible commands. |
| Clean script | `Allclean` or equivalent | Clean artifacts while preserving sources of truth. |
| Post-processing script | `D-post/` | Regenerate plots and tables. |

## 22. Agent Self-Check Questions

- Why is this task suitable for OpenRadioss rather than another backend?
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

- Explain why OpenRadioss was selected and where its applicability ends.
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
- Do not force a problem unsuitable for OpenRadioss into a template.

## 25. OpenRadioss Delivery Gates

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

- OpenRadioss inputs, commands, logs, results, and post-processing scripts are complete.
- Exceptions can be clearly routed back to `caseDict`, geometry, mesh, toolchain, run, or postprocess.
- The playbook can independently guide an agent through a minimal reproducible case.
- Delivery can be reviewed by the user without relying on oral explanation.
