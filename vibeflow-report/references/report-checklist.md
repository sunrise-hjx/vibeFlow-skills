# Report Checklist

## Recommended Structure

A Chinese report may use:

1. Problem definition and research objectives
2. Case scope, assumptions, and acceptance criteria
3. Geometry model and computational domain
4. Mesh strategy and quality checks
5. Physical models, material parameters, and boundary conditions
6. Numerical methods and solve settings
7. Convergence and monitored quantities
8. Post-processing method and result analysis
9. Limitations, uncertainties, and risks
10. Conclusions and next-step recommendations

An English report may map to:

- Problem Definition
- Objectives and Acceptance Criteria
- Assumptions and Scope
- Geometry Definition
- Mesh Strategy and Quality
- Physics Models and Boundary Conditions
- Numerical Setup
- Convergence and Monitoring
- Results and Discussion
- Limitations and Risks
- Conclusions

## Evidence Source Mapping

| Report Content | Primary Source | Auxiliary Source |
| --- | --- | --- |
| Problem definition | `intent.userIntent` | User dialogue, `Ref/` |
| Target outputs | `intent.targetOutputs`, `postProcessing.objectives`, `report.sections` | `D-post/summary.md` |
| Assumptions and scope | `intent.primaryAssumptions`, `intent.knownLimitations`, `provenance.assumptions` | `errors`, user decisions |
| Physical problem | `physicalProblem`, `materials`, `regions`, `interfaces` | Generated backend dictionaries/configurations |
| Geometry | `geometry.parameters/entities/artifacts` | `A-geo/*.py`, preview |
| Mesh | `mesh.*`, `mesh.artifacts`, checkMesh log | `B-mesh/quality_report.md` |
| Boundaries/loads/initial values | `boundariesLoadsInitials` | OpenFOAM `0/` or other backend inputs |
| Numerical settings | `numericalMethod`, `execution` | `system/controlDict`, `fvSchemes`, `fvSolution`, or other backend files |
| Results | `postProcessing.artifacts`, `execution.artifacts` | `D-post/data`, `D-post/figures` |
| Limitations | `errors`, unresolved assumptions | Logs, warnings |
| Conclusions | Result evidence + objectives | Acceptance criteria |

## Writing Requirements

- Write from the author's perspective, objectively, thoroughly, scientifically, professionally, and academically.
- Establish the problem and method before explaining results; transitions should be natural.
- Key terms, units, and coordinate directions must be consistent with `caseDict`.
- Do not use expressions that exceed the evidence, such as "obviously" or "certainly".
- Formulas use the project Markdown convention:

```markdown
$$C_D = \\frac{F_D}{0.5\\rho U_{ref}^2 A_{ref}}$$
```

Display equations must start at the beginning of a line and stand alone.

## Figure and Table Requirements

- Each figure explains: field, time, slice/location, units, and color-map meaning.
- Curve plots explain: horizontal axis, vertical axis, averaging window, final value, or stability judgment.
- Mesh figures explain: near-wall layers, local refinement, and key quality metrics.
- Tables summarize parameters, boundary conditions, mesh quality, and main results.
- Image paths use relative paths suitable for opening from `E-report/report.md`.

## Required Checklist

- Whether `report.outputFile` is `E-report/report.md` or a user-specified path.
- Whether report language is consistent with `report.language` or the user's language.
- Whether every key conclusion is supported by data, figures, tables, or logs.
- Whether every figure has a physical explanation and answers the target question.
- Whether every limitation is stated, and whether it affects conclusion credibility.
- Whether report configuration is consistent with `caseDict`.
- Whether result filenames, units, directions, and time are consistent with upstream artifacts.
- When unresolved blocking errors exist, the report must not be marked completed.

## Common Problems

- The report only piles up figures and does not explain physical meaning.
- Mesh and numerical settings are omitted, making the case non-reviewable.
- Only favorable results are reported, while failed attempts, warnings, and limitations are omitted.
- The final-step result is treated as converged without monitored-quantity evidence.
- Reference area, length, and velocity in coefficient formulas are inconsistent with `caseDict.physicalProblem`.
- Conclusions exceed the support range of the case itself.

## Fallback Decisions

- Figure missing but data exists: return to `vibeflow-postprocess` to add figures.
- Data missing but solve results exist: return to `vibeflow-postprocess` to add metrics.
- Solve results are not credible: return to `vibeflow-openfoam`.
- Mesh quality cannot support conclusions: return to `vibeflow-mesh`.
- Parameters or assumptions are unclear: return to `vibeflow-case-dict`.
