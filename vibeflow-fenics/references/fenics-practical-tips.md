# FEniCSx Knowledge Base and Practical Tips

Positioning: a Python-driven weak-form FEM/PDE backend suitable for research PDEs, custom weak forms, and rapid numerical prototypes.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Suitable for Poisson, elasticity, heat conduction, Stokes/Navier-Stokes, reaction-diffusion, and custom variational problems.
- Core assets are UFL weak forms, mesh tags, function spaces, and PETSc solver settings.
- Not suitable for pure black-box engineering templates without equation weak forms or mathematical boundary definitions.

## Object and File Model

| Item | Description |
|---|---|
| UFL form | Weak-form expression that defines the PDE itself. |
| FunctionSpace | Discrete space that determines variable continuity, order, and dimension. |
| cell/facet tags | Material-region and boundary-condition mapping. |
| PETSc KSP/SNES | Linear/nonlinear solver. |
| XDMF/BP/VTK | Parallel output and visualization entry point. |

## Key Concepts and Terms

- DOLFINx and legacy FEniCS APIs are incompatible, so adapters must state the version explicitly.
- Boundary-condition errors often come from missing facet tags or dimension mismatches.
- Space choice in mixed problems affects stability; for example, Stokes commonly uses Taylor-Hood.
- Nonlinear problems should explicitly define the residual and Jacobian.
- Under MPI, IO and ghost updates are common pitfalls.
- Error verification should prioritize manufactured solutions, analytical solutions, or conserved quantities.

## Modeling and Solve Judgment

- Write the minimal weak form and benchmark first, then connect the `caseDict` generator.
- PETSc non-convergence is not always a solver issue; first check weak-form signs, boundaries, and scaling.
- Output functions must be named, otherwise post-processing is hard to read.
- Do not apply Dirichlet/Neumann/Robin conditions redundantly in both BCs and the weak form.
- In parallel, only rank 0 should write summaries, while field files should use parallel-safe formats.

## Common Failure Modes

| Item | Description |
|---|---|
| UFL shape mismatch | Scalar/vector/tensor dimensions are inconsistent. |
| BC cannot find dofs | Facet-tag reading or boundary dimension is wrong. |
| KSP diverged | Scaling, boundary, preconditioner, or singular-matrix issue. |
| SNES non-convergence | Jacobian, initial value, nonlinear scaling, or continuation issue. |
| empty/corrupt output | MPI IO, unnamed function, or incorrect time-writing logic. |

## Adapter / Generator Design Points

- The mesh loader should return mesh, cell_tags, facet_tags, and tag-name mappings.
- Weak-form modules should return forms, BCs, and outputs; they should not solve directly in the global script.
- PETSc options should be configured independently and written to logs.
- The generator should distinguish scalar, vector, and mixed problems.
- The test set should keep Poisson, elasticity, transient heat, and mixed Stokes cases.

## Official Resources

- [FEniCS documentation](https://docs.fenicsproject.org/)
- [DOLFINx API](https://docs.fenicsproject.org/dolfinx/main/python/)
- [DOLFINx demos](https://docs.fenicsproject.org/dolfinx/main/python/demos.html)
