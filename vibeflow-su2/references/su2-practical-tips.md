# SU2 Knowledge Base And Practical Tips

Positioning: a CFD, heat-transfer, adjoint-optimization, and mesh-deformation backend centered on `.cfg` configuration, SU2 mesh markers, and convergence/objective-function history.

This document only contains software knowledge, key concepts, failure interpretation, and adapter design points. Standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundary Notes

- Suitable for external aerodynamics, internal flow, compressible/incompressible flow, RANS, thermal boundaries, adjoint optimization, and mesh deformation.
- Markers and reference quantities are the most error-prone parts of SU2 automation.
- Not suitable for drawing adjoint conclusions directly when the primal solution has not converged.

## Object And File Model

| Item | Description |
|---|---|
| `config.cfg` | Solver, physics, boundary, numerics, and output configuration. |
| `mesh.su2` | Mesh containing markers. |
| `MARKER_*` | Boundary-condition and monitoring-surface references. |
| `history.csv` | Residual, coefficient, and objective-function history. |
| restart/surface/volume | Continuation, surface distribution, and field output. |

## Key Concepts And Terms

- SU2 marker names must match the mesh exactly.
- Reference area, reference length, Mach, Reynolds number, and angle of attack are the basis for aerodynamic-force interpretation.
- CFL is the key control between acceleration and divergence.
- RANS requires not only setting the model but also ensuring the near-wall mesh and wall markers are appropriate.
- Adjoint depends on a credible primal solution.
- After mesh deformation, recheck markers and cell quality.

## Modeling And Solution Judgment

- Run a short-iteration marker check before a long convergence run.
- For internal flow, use mass-flow balance to check boundaries.
- For external flow, inspect not only residuals but also whether CL/CD is stable.
- When divergence occurs, reduce CFL and check boundaries first instead of simply increasing iterations.
- Restart files cannot be reused across mismatched mesh/config combinations.

## Common Failure Modes

| Item | Description |
|---|---|
| marker not found | Mesh marker and config names are inconsistent. |
| divergence/NaN | CFL, boundary, mesh-quality, or initial-value issue. |
| Unstable CL/CD | Non-convergence, separation, mesh, or time-advancing setup issue. |
| adjoint fail | Unstable primal solution or wrong objective/marker configuration. |
| restart read error | Restart file does not match the mesh/config. |

## Adapter / Generator Design Points

- The configuration generator is organized by solver, freestream, markers, numerics, convergence, and output blocks.
- The marker mapper reads marker lists from the mesh and checks them against caseDict in both directions.
- The post-processor parses history, surface CSV, and SU2 logs instead of relying on screenshots.
- The optimization driver saves design variables, objectives, constraints, gradients, and mesh-deformation state.
- Template tests include Euler, RANS, internal flow, thermal boundary, and adjoint smoke cases.

## Official Documentation Entry Points

- [SU2 documentation](https://su2code.github.io/docs_v7/Home/)
- [Configuration file](https://su2code.github.io/docs_v7/Configuration-File/)
- [SU2 tutorials](https://su2code.github.io/tutorials/home/)
