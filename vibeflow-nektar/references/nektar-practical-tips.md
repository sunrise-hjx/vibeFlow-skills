# Nektar++ Knowledge Base and Practical Tips

Positioning: a spectral/hp high-order numerical framework suitable for high-order CFD, waves, transport, and problems that require p-order convergence analysis.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design notes. Standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundary Quick Notes

- Suitable for high-order incompressible/compressible flow, ADR, waves, and spectral/hp accuracy studies.
- Core assets are session XML, mesh/composites, expansions, and FieldConvert.
- Not suitable for cases handled only with low-order finite-volume assumptions.

## Object and File Model

| Item | Description |
|---|---|
| `session.xml` | Parameters, variables, boundaries, solver info, and expansions. |
| mesh/composites | Geometry and boundary regions. |
| `EXPANSIONS` | Polynomial order and basis. |
| `.fld/.chk` | Native Nektar++ field/checkpoint data. |
| `FieldConvert` | Tool for result conversion, extraction, and post-processing. |

## Key Concepts and Terms

- `VARIABLES` must match the selected solver.
- `BOUNDARYREGIONS` and `BOUNDARYCONDITIONS` are linked by region IDs.
- Both p-order and h-mesh resolution matter; spectral/hp work needs order sensitivity checks.
- High-order curved mesh quality affects results, not only the linear mesh quality.
- Filters, dealiasing, and stabilization modify numerical dissipation.
- FieldConvert is the standard route from native results to VTU files or extracted quantities.

## Modeling and Solve Judgement

- Run a short low-order case first, then increase order and numerical complexity.
- For divergence, check CFL/dt and boundary regions before changing the physical model.
- Restart runs require checking checkpoint time and output naming.
- Compressible runs require special attention to nonphysical negative density or pressure.
- High-order validation should include p-order sensitivity.

## Common Failure Modes

| Item | Description |
|---|---|
| XML region error | Boundary region or composite IDs do not match. |
| variable mismatch | Variable list is inconsistent with the solver. |
| CFL blow-up | Time step, velocity scale, or stabilization problem. |
| FieldConvert failed | `.fld`/`.chk` does not match the mesh/session. |
| Curved-boundary anomaly | High-order mesh conversion or boundary-geometry problem. |

## Adapter / Generator Design Notes

- The XML generator should maintain the reference graph among parameters, variables, regions, and expansions.
- NekMesh and FieldConvert wrappers should preserve the full command line.
- Result parsers should identify `.fld`, `.chk`, `.vtu`, and CFL/step information in logs.
- Keep separate templates for ADR, IncNavierStokes, and CompressibleFlow.
- High-order benchmarks should preserve h/p convergence tables.

## Official Resource Entry Points

- [Nektar++ documentation](https://doc.nektar.info/)
- [User guide](https://doc.nektar.info/userguide/latest/user-guidese1.html)
- [Tutorials](https://www.nektar.info/community/tutorials/)
