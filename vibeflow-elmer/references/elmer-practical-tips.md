# Elmer Knowledge Base and Practical Tips

Positioning: a multiphysics FEM backend whose strength is SIF-configuration-driven thermal, structural, fluid, electromagnetic, and coupled solving.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Suitable for multiphysics coupling and ElmerGrid mesh-conversion workflows.
- SIF files contain many ID references, so adapters must maintain Body/Boundary/Material/Equation/Solver relationships.
- Not suitable for directly auto-generating complex cases without body/boundary ID mappings.

## Object and File Model

| Item | Description |
|---|---|
| `case.sif` | Core solver configuration file. |
| `mesh.header/nodes/elements/boundary` | Native Elmer mesh directory. |
| `Body` | Volume region that binds material and equation. |
| `Solver` | Physical-equation implementation module loaded through `Procedure`. |
| VTU/result | Field results and post-processing entry point. |

## Key Concepts and Terms

- SIF block ID references are more important than text order.
- `Equation` binds one or more Solvers to a Body.
- `Target Boundaries` must match IDs in `mesh.boundary`.
- Multiphysics coupling is essentially variable sharing or transfer among Solvers.
- MATC and user functions can extend expressions, but errors often surface only at runtime.
- ElmerGrid conversion logs are the source of boundary IDs and must be preserved.

## Modeling and Solve Judgment

- Start with single physics before coupling, so variable-transfer errors do not hide basic configuration problems.
- If module loading fails, check `Procedure` first instead of immediately tuning the linear solver.
- Configure transient output interval separately from time step to avoid huge VTU output.
- For thermo-structural cases, confirm the temperature-field range before examining structural stress.
- Run a serial smoke test before parallel execution to rule out SIF and mesh-mapping problems.

## Common Failure Modes

| Item | Description |
|---|---|
| Unknown solver/procedure | Incorrect Elmer module name, library, or Procedure configuration. |
| Boundary not found | IDs referenced by SIF do not match `mesh.boundary`. |
| Nonlinear not converged | Initial values, relaxation, coupling order, or material-parameter issue. |
| missing result variable | Solver did not output the target variable or `ResultOutputSolver` is underconfigured. |
| disordered MPI output | Parallel partitioning/file-naming strategy has not been handled. |

## Adapter / Generator Design Points

- The SIF generator should build a reference graph: Body -> Equation -> Solver/Material -> BC.
- After mesh conversion, generate a body/boundary ID inventory and write it back to the manifest.
- The result parser should read residuals, nonlinear iterations, and output-file paths.
- Split multiphysics templates into small single-solver templates plus coupling glue.
- Manage user-function source code, compilation/loading, and minimal tests separately.

## Official Resources

- [Elmer documentation directory](https://www.nic.funet.fi/pub/sci/physics/elmer/doc/)
- [Elmer source](https://github.com/ElmerCSC/elmerfem)
- [Elmer project page](https://www.csc.fi/web/elmer)
