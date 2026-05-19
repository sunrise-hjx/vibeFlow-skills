# FreeFEM Knowledge Base and Practical Tips

Positioning: a scriptable FEM/PDE backend suitable for rapid weak-form experiments, 2D/3D PDEs, adaptive meshes, and teaching/research-oriented solves.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Suitable for Poisson, elasticity, Stokes/Navier-Stokes, heat conduction, eigenvalue, and adaptive-mesh prototypes.
- Core assets are `.edp`, mesh labels, fespace, weak forms, and output scripts.
- Not suitable for black-box engineering automation without a mathematical weak form, boundary labels, or validation metrics.

## Object and File Model

| Item | Description |
|---|---|
| `.edp` | FreeFEM script entry point. |
| `mesh/border/label` | Geometry and boundary semantics. |
| `fespace` | Finite-element space definition. |
| `problem/solve/varf` | Equations and assembly method. |
| `savevtk/text output` | Field and scalar results. |

## Key Concepts and Terms

- `label` is the key for boundary conditions and boundary integrals.
- `on(label, ...)` is the common way to impose strong Dirichlet conditions.
- Mixed problems such as Stokes require stable spaces.
- After `adaptmesh`, confirm that boundary labels are preserved.
- FreeFEM scripts are strongly order-dependent, so parameters should be concentrated near the front.
- PETSc/MPI templates and serial templates should be separated.

## Modeling and Solve Judgment

- A Poisson manufactured solution is the best minimal regression test.
- For nonlinear problems, use continuation first, then real parameters.
- Use VTK for fields and CSV/TXT for report scalars.
- Adaptive workflows record node count, error, and target quantities for each round.
- After importing from Gmsh, first verify region IDs and boundary labels.

## Common Failure Modes

| Item | Description |
|---|---|
| boundary conditions ineffective | Wrong label or label lost after `adaptmesh`. |
| pressure oscillation | Unstable mixed space. |
| singular matrix | Insufficient constraints or missing weak-form term. |
| output has no variable names | VTK post-processing is unreadable. |
| MPI script fails | Serial syntax mixed into a parallel/PETSc workflow. |

## Adapter / Generator Design Points

- Split the EDP generator into parameter, mesh, fespace, weak-form, and output blocks.
- Use a boundary-label inventory as a pre-generation check.
- The post-processor reads TXT/CSV/VTK and saves the command line plus script version.
- The adaptive adapter saves each round's mesh and error table.
- Group templates by Poisson, elasticity, Stokes, transient heat, and eigen problems.

## Official Resources

- [FreeFEM documentation](https://doc.freefem.org/)
- [FreeFEM examples](https://doc.freefem.org/examples/)
- [FreeFEM references](https://doc.freefem.org/references/)
