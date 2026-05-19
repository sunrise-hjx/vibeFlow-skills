# Case Dict Field Guide

## Objective

This document is the operating guide for `0-caseDict/caseDict`. It does not replace
`StandardCase/0-caseDict/caseDict`; instead, it explains how an agent should read,
complete, validate, and hand off the unified VibeCAE case definition across stages.

The core principle of `caseDict` is to describe the physical/numerical problem first,
then let downstream tools convert it into inputs for OpenFOAM, Gmsh, CalculiX,
Code_Aster, Elmer, SU2, MOOSE, or other backends. Do not make the top-level
structure a configuration checklist for any one specific software package.

## Top-Level Section Responsibilities

- `caseMeta`: case identity, discipline, analysis type, dimensions, fidelity, execution profile, and units.
- `intent`: user intent, target outputs, acceptance criteria, primary assumptions, known limitations, open questions, and decision log.
- `physicalProblem`: problem class, temporal behavior, reference quantities, coupled physics, and governing models.
- `geometry`: geometry source, coordinate system, parameters, entities, features, sensor points, and geometry artifacts.
- `materials`: solver-neutral properties for fluids, solids, porous media, conductors, dielectrics, and other materials.
- `regions`: semantic binding among geometry entities, materials, physical models, and mesh regions.
- `interfaces`: contacts, periodic boundaries, overset interfaces, thermal coupling, FSI, electromagnetic coupling, acoustic coupling, and related interfaces.
- `boundariesLoadsInitials`: boundary sets, loads, initial conditions, and multi-condition combinations.
- `mesh`: mesh source, topology, element families, size targets, boundary layers, adaptivity, quality targets, and mesh artifacts.
- `numericalMethod`: discretization method, time control, linear/nonlinear solves, stabilization, parallelism, and convergence criteria.
- `execution`: preprocessing, solve steps, restart strategy, monitors, generated inputs, logs, and execution artifacts.
- `postProcessing`: metrics, data extraction, visualization, derived quantities, and post-processing artifacts.
- `report`: report language, output file, section switches, and section structure.
- `provenance`: sources, assumptions, decisions, and artifact trace.
- `errors`: error and risk records that determine whether the workflow may advance.
- `extensions`: project-specific fields that have not yet entered the stable schema.

## Stage Gates and Minimum Fields

### intent -> geometry

Must be clear:

- `caseMeta.caseName`, `caseMeta.discipline`, `caseMeta.analysisType`, `caseMeta.dimensions`
- `intent.userIntent`, `intent.targetOutputs`, `intent.acceptanceCriteria`
- `physicalProblem.problemClass`, `physicalProblem.timeBehavior`
- `physicalProblem.coupledPhysics` and `physicalProblem.governingModels` relevant to the current problem
- `geometry.sourceType`, `geometry.generator`, `geometry.topology`
- `geometry.coordinateSystem`, `geometry.parameters`, `geometry.entities`
- Names of geometry entities that affect downstream boundaries, regions, or sensor points

May be temporarily missing:

- Specific backend solver, final numerical discretization, detailed mesh sizes, and report-figure details.
- Missing items must be written into `intent.openQuestions` or the corresponding downstream-stage fields.

### geometry -> mesh

Must be clear:

- At least one usable geometry artifact or executable geometry script in `geometry.artifacts`
- Semantic descriptions of bodies, domains, features, and sensors in `geometry.entities`
- Mapping among geometry entities, materials, and region roles in `regions`
- Coupling interfaces that must be preserved or generated in `interfaces`
- Relationships between boundary sets and geometry entities in `boundariesLoadsInitials.boundarySets`
- `mesh.meshSource`, `mesh.topology`, `mesh.elementFamilies`, `mesh.qualityTargets`

Blocking conditions:

- Unknown geometry scale, unclear region/interface semantics, key boundaries without geometry sources, missing geometry artifacts, or unresolved blocking errors.

### mesh -> run

Must be clear:

- `mesh.artifacts.meshFile` or a mesh artifact that can be generated/converted
- `mesh.qualityTargets` and quality-report paths
- Enabled physical models in `physicalProblem` are sufficiently determined
- `materials.entries` supports the selected physical models
- `regions`, `interfaces`, `boundariesLoadsInitials.boundarySets`, `boundariesLoadsInitials.initialConditions`
- `numericalMethod.formulation`, `numericalMethod.timeControl`, `numericalMethod.convergenceCriteria`
- `execution.preprocessingSteps`, `execution.solveSteps`, `execution.monitoring`

Blocking conditions:

- Missing materials, missing boundaries/loads/initial conditions, fatal mesh quality issues, contradictions between physical models and numerical methods, or backend inputs that cannot be generated from unified fields.

### run -> post

Must be clear:

- Reviewable run logs exist in `execution.logs` or the target execution directory
- `execution.artifacts` points to readable results or backend outputs
- `execution.monitoring` contains no unexplained divergence or conservation problems
- `postProcessing.objectives.primaryMetrics`
- `postProcessing.dataExtraction`, `postProcessing.visualization`
- `postProcessing.artifacts`

Blocking conditions:

- Results are insufficient to support target outputs, run logs contain unresolved fatal errors, or key monitored quantities are unstable while the report intends to state final conclusions.

### post -> report

Must be clear:

- Evidence such as figures, tables, CSV files, scenes, or summaries exists in `D-post/` or the corresponding post-processing directory
- `report.title`, `report.language`, `report.outputFile`, `report.sections`
- `errors.summary.open=0`, or unresolved issues have been written as limitations and do not block conclusions
- Key conclusions are traceable to `caseDict`, logs, figures/tables, or data files

## Key Follow-Up Question Sets

### Requirements and Objectives

- What engineering or scientific question should this case answer?
- Are the target outputs force, pressure drop, displacement, stress, temperature, frequency, sound pressure, electromagnetic quantities, efficiency, or safety margin?
- Are the acceptance criteria convergence, conservation, error, stability, mesh independence, or completeness of report evidence?

### Physical Problem

- Discipline: fluid, solid, thermal, electromagnetic, acoustic, multiphysics coupling, or custom?
- Steady, transient, periodic, frequency-domain, static, dynamic, modal, optimization, or UQ?
- Does it involve turbulence, heat transfer, free surface, phase change, particles, contact, plasticity, radiation, FSI, or electro-thermal coupling?
- Where do the reference length, area, velocity, density, pressure, and temperature come from?

### Geometry and Regions

- Geometry source: parametric CAD, imported CAD, imported mesh, primitives, scan data, or external system?
- What are the coordinate system, units, primary direction, gravity direction, and symmetry/periodic conditions?
- Which bodies, domains, features, and sensors exist?
- Which entities correspond to materials, regions, boundaries, interfaces, or post-processing sampling locations?

### Materials, Boundaries, Loads, and Initial Conditions

- What is the material in each region, what is the source of its properties, and has it been confirmed?
- Are boundary-set physical types velocity, pressure, displacement, force, heat flux, temperature, voltage, current, or impedance?
- Are loads and boundaries constant, tabulated, functional, harmonic, ramped, or pulsed?
- Do initial conditions come from uniform, mapped, restart, analytical, or measurement data?

### Mesh and Numerical Method

- Is the mesh generated, imported, backend-native, or an external artifact?
- What are the mesh topology and element families: structured/unstructured/hybrid, line/tri/quad/tet/hex/prism/poly/shell/beam?
- What are the quality targets, size targets, boundary-layer requirements, adaptivity, and mesh-independence needs?
- Is the numerical formulation finiteVolume, finiteElement, finiteDifference, boundaryElement, spectral, particle, or meshless?
- What are the time control, linear/nonlinear solve settings, stabilization, parallelism, and convergence criteria?

### Execution, Post-Processing, and Report

- What are the preprocessing, solve, restart, and monitoring steps?
- Which `primaryMetrics`, `secondaryMetrics`, and `comparisonTargets` need to be extracted?
- Are point, line, surface, volume, modal, or spectral data needed?
- What are the report language, sections, and key evidence?

## Writing `errors`

Use incrementing names for error IDs, such as `error_0001`. Recommended categories:

- `missingInput`: blocking parameters are missing from the user or reference material.
- `geometry`: CAD construction, geometry validation, scale, or topology failure.
- `meshQuality`: mesh generation, quality, naming, or conversion issue.
- `conversion`: failure while converting the unified definition into backend input.
- `solver`: backend solve, discretization, boundary, initial-condition, or divergence issue.
- `postprocess`: data extraction, visualization, or metric-computation failure.
- `report`: insufficient evidence or untraceable conclusions.
- `environment`: toolchain, path, module, or environment-variable issue.

Recommended status flow:

`open -> investigating -> fixProposed -> fixed -> verified`

The related stage may be ready only when the status is `verified`, or when it is explicitly `wontFix` and non-blocking.

## Writing Principles

- Prefer preserving OpenFOAM dictionary style and template comments; do not turn fields into JSON/YAML style.
- Top-level fields must describe the physical/numerical problem, not group content by specific software.
- Backend-specific details should be written into generated backend files; if they must be recorded temporarily, use `execution.generatedInputs`, `provenance.decisions`, or `extensions`.
- Place new fields in stable semantic sections whenever possible; do not overuse `extensions`.
- Keep field names stable for automation scripts; put descriptive text in `description/note`.
- Values with units must state units explicitly or be constrained by `caseMeta.units`.
- After modification, check that braces, semicolons, and comments remain readable.

## Common Gaps and Handling

- User only provides geometry: ask for `intent`, `physicalProblem`, `materials`, `boundariesLoadsInitials`, and `postProcessing`.
- User only says multiphysics: ask about coupled physics, regions, interfaces, materials, and coupling method.
- User only says structural/thermal/electromagnetic: ask about governing model, materials, loads, boundaries, solve type, and target outputs.
- Geometry entity names differ from boundary names: first establish semantic mappings in `geometry.entities` and `boundariesLoadsInitials.boundarySets`.
- Post-processing objectives do not match result data: realign `intent.targetOutputs`, `postProcessing.objectives`, and `execution.artifacts`.
